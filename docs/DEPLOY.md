# 从零部署

> 目标：一台 8GB 显卡 + 32GB 内存的 Windows 机器，跑起 35B MoE 模型并接到 OpenAI 兼容客户端。
> 本机实测路径用 `<MODELS>`（模型盘）和 `<PACKS>` 占位，照抄时替换成你自己的目录。

---

## 1. 硬件门槛（先自我评估）

| 项 | 最低 | 本机 | 说明 |
|---|---|---|---|
| 显存 | 8 GB | RTX 5060 8GB | 6GB 也能跑，但专家槽太少，速度会掉到 10 以下 |
| 内存 | **32 GB** | 32GB DDR4-3000 | **这是真瓶颈**。PLE 表就吃 11.5 GB |
| 硬盘 | NVMe SSD | — | 专家流式读取，SATA 盘会慢一半以上 |
| 系统 | Windows 11 / Linux | Win11 | Windows 有约 14.5 GiB 页锁上限，需要额外参数绕过 |

> **内存比显卡重要。** 同样 8GB 卡，32GB 内存 83 tok/s，62GB 内存能上 150+。
> 如果你只有 16GB 内存，这套配置跑不起来——先在 `HEADROOM_GIB=1` 试，速度会很慢。

---

## 2. 准备模型文件

需要三类文件（**本仓库不提供，需自行获取**）：

| 文件 | 说明 | 本机大小 |
|---|---|---|
| 主干 GGUF | 模型主体，UD-IQ4_XS 量化 | 19 GB |
| PLE 表 GGUF | n-gram 表，**必须与主干行数配对** | 11 GB |
| 草稿头目录 `mtp-rt` | 投机解码用，含 `dense.bin` / `experts.bin` / `draft_vocab.bin` | 498 MB |
| `expert-profile-40x256.bin` | 专家路由档案 | 84 KB |
| 视觉投影 `mmproj-BF16.gguf` | 可选，读图才需要 | 861 MB |

### PLE 表必须配对

PLE 表有两种行数（160,003,086 与 160,003,584），**跟量化包必须一致**。配错不会报错，只会莫名变慢（索引错位）。

检查方法：看 pack 的 `index.txt` 里的行数，和 PLE 表 GGUF 的元数据对上。

---

## 3. 准备专家包（pack）

Strata 需要把专家从 GGUF 里拆出来单独放，这样才好做「按需进显存」。

```
<PACKS>\qwen4-35b-a3b-custom-<suffix>\
├─ dense.bin              稠密层
├─ index.txt              专家索引
├─ native_experts.txt     原生专家表
├─ tokenizer\             分词器
├─ compat-bf16.json       兼容配置
└─ conversions.json       量化转换记录
```

用引擎自带的 pack 工具从 GGUF 生成。整个过程约 20–40 分钟，产出约 783 MB。

---

## 4. 引擎

**版本锁定 0.1.77**。本记录的所有参数与它绑定，升级前先备份配置。

```
<ENGINE>\shapes\q4_lite\engine\0.1.77-windows-x86_64-cuda-cuda13\strata.exe
<ENGINE>\shapes\q4_lite\engine\0.1.77-windows-x86_64-cuda-cuda13\strata-vision.exe
```

需要 CUDA 13.0 运行时。引擎目录里自带，不用额外装。

### serve 层

引擎本身只提供推理，`/v1` OpenAI 兼容接口由 `engine_host\serve\server.py` 提供（Python）。启动器会自己拉起。

手动起的话：

```bash
python -m serve.server \
  --engine-bin <ENGINE>\strata.exe \
  --config runtime\config-<id>.json \
  --port 8080
```

健康检查：

```bash
curl http://127.0.0.1:8080/health
# {"status":"loaded", ...}
```

---

## 5. 配置

### 5.1 环境变量（**关键：只能走 env，写进 args 无效**）

```
STRATA_RESIDENT_HEADROOM_GIB=3
STRATA_RESIDENT_PIN=0
```

### 5.2 启动参数

完整列表见 [`configs/runtime-config.json`](../configs/runtime-config.json)。核心：

```bash
--pack <PACKS>\qwen4-35b-a3b-custom-<suffix>
--native <MODELS>\trunk40-UD-IQ4_XS.gguf
--native-dense-gguf <MODELS>\trunk40-UD-IQ4_XS.gguf
--ple-gguf <MODELS>\Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf
--expert-profile <MODELS>\expert-profile-40x256.bin
--expert-cache auto
--kv int8
--max-context 262144
--kv-grow
--ple-io mmap
--prefill auto
--mtp <MODELS>\mtp-rt
--spec 5
--spec-min-p 0.65
--pool-workers 6
--adapt-async 1
--vram-reserve-mib 384
```

### 5.3 每一项为什么在这

| 参数 | 作用 | 去掉会怎样 |
|---|---|---|
| `--ple-io mmap` | PLE 表走页缓存 | **每次查表砸 SSD，速度腰斩** |
| `--kv int8` | KV 约 11.8 KB/token | 128K 上下文装不下 |
| `--kv-grow` | KV 按需增长 | 短请求也吃满显存 |
| `--prefill auto` | 批大小自适应 | 长 prompt 明显变慢 |
| `--spec 5 --spec-min-p 0.65` | 投机解码 | 掉 25% 速度 |
| `--spec-min-p 0.65` | 草稿阈值 | 太低会瞎猜，反而慢 |
| `--pool-workers 6` | 匹配 6 物理核 | 超线程会争抢 |
| `--vram-reserve-mib 384` | 给系统留显存 | 太小会掉进慢模式 |
| `--adapt-async 1` + `PIN=0` | 绕开页锁上限 | **单开等于没开** |
| `HEADROOM_GIB=3` | 常驻专家量 | 默认 8 只装 3.7 GiB |

---

## 6. 启动器（可选）

官方便携启动器负责：下载/更新引擎、图形化改参数、看实时监控（速度/显存/温度/上下文占用）。

流程：双击图标 → 浏览器打开 `127.0.0.1:9100` → 点「启动」→ 等 40–60 秒。

**几个坑**：

1. **关窗口不会停引擎。** 要停必须点顶栏「停止」。
2. **改参数要重启引擎才生效。**
3. **「检查更新」需要直连 GitHub。** 系统代理会让它报 HTTP 403，需要在启动器里对 GitHub / 镜像域名设 `NO_PROXY`。
4. **更新前先停引擎**，忙时更新器会拒绝（设计如此）。

---

## 7. 接到客户端

任何支持 OpenAI 兼容接口的客户端都行：

```yaml
base_url: http://127.0.0.1:8080/v1
api_key: 任意（引擎不校验）
model: qwen4-35b-a3b-custom-<suffix>
```

### 上下文窗口要跟引擎对齐

引擎开 256K 不代表客户端该用 256K。**日常用 128K**：

```yaml
defaultContextWindow: 131072
defaultMaxTokens: 32768
```

**128K 与 256K 的差距**：

| 档位 | 13 万 token 内 | 13–18 万 | 压缩触发 |
|---|---|---|---|
| 128K | 70–100 tok/s | — | 97,792 |
| 256K | 70–100 tok/s | 腰斩到 42 | 209,715 |

长文档一次性通读时才切 256K，读完切回。

### 自动压缩的 headroom

如果你的客户端有自动压缩，**给本地路由单独设小一点的 headroom**（如 512 token）和摘要 `maxTokens`（如 8192）。默认 65536 在 128K 窗口会算出负数预算，**自动压缩永久失效**——这是最隐蔽的坑之一。

---

## 8. 验证部署成功

```bash
# 1. 服务活着
curl http://127.0.0.1:8080/health

# 2. 模型列表
curl http://127.0.0.1:8080/v1/models

# 3. 真实推理
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"<你的 model id>","messages":[{"role":"user","content":"用一句话解释 MoE"}],"max_tokens":100}'
```

`usage` 里能看到 `prompt_tokens` / `completion_tokens`，用这个算速度才准（见 [bench.md](../configs/bench.md)）。

---

## 9. 启动耗时参考

| 阶段 | 时间 |
|---|---|
| 进程起来到响应 `/health` | 5–10 s |
| 专家缓存预热完（`loaded: true`） | **40–60 s** |
| 第一条请求首字 | +1–3 s |

超过 2 分钟还不行，看引擎日志。

---

## 10. 卸载 / 回滚

- **回滚配置**：启动器「预设」页存着多套参数，改坏了从预设恢复。
- **回滚引擎**：更新器会把旧版留在旁边，直接改路径指回去。
- **彻底删除**：删参数配置、pack、模型文件三个目录，删启动器即可。引擎不写注册表。
