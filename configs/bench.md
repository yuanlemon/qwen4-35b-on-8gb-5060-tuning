# 怎么测才准

> 本仓库所有数字都按这套方法测。换测法结果不可比。

---

## 一、测 decode（生成速度）

### 别这么测（我第一版就是这么错的）

```
发请求 → 掐表到第一个字 → 掐表到最后一个字 → 算总时长
```

**错在哪**：Strata 是**整段生成完才把内容块发出来**的。你掐到的「首 chunk」其实是「生成完的那一刻」，算出来虚空高约 2.5 倍。

### 正确做法

**首选：读引擎日志。** 引擎自己会打 `decode tok/s`，这是唯一权威值。

**次选：从 `usage` 反算。**

```python
import time, requests

t0 = time.perf_counter()
r = requests.post("http://127.0.0.1:8080/v1/chat/completions", json={
    "model": "<model id>",
    "messages": [{"role": "user", "content": PROMPT}],
    "max_tokens": 1000,
    "stream": False,
})
dt = time.perf_counter() - t0
u = r.json()["usage"]
# 粗略：扣掉首字开销
print("decode ~", u["completion_tokens"] / dt)
```

> 这个算法仍然包含 prefill 时间。**prompt 越短越准**（prefill 占比小）。严格对比时统一用短 prompt + 长输出。

---

## 二、测 prefill

**必须用长 prompt**，短 prompt 的数字被固定开销主导，没有意义。

```python
def filler(chars):
    unit = "本地推理引擎的显存只有八 GB，专家权重必须按需从内存和固态硬盘流进来。"
    return (unit * (chars // len(unit) + 1))[:chars]

for chars in (4000, 16000, 48000, 100000):
    # 发请求，max_tokens 设小（如 24），让 prefill 占比最大
    # 记录 TTFT（首字延迟）和 usage.prompt_tokens
    # prefill tok/s = prompt_tokens / TTFT
```

**为什么要 `max_tokens 24`**：让总时长几乎全由 prefill 决定，TTFT 就是 prefill 时间。

`--prefill auto` 下的典型值（本机）：

| 提示 | token | prefill tok/s | TTFT |
|---|---:|---:|---:|
| 4,000 字 | 2,338 | 1,549 | 1.51 s |
| 16,000 字 | 9,254 | 2,327 | 3.98 s |
| 48,000 字 | 27,694 | 2,132 | 12.99 s |
| 100,000 字 | 57,660 | 4,052 | 14.23 s |

> prefill 在长 prompt 上反而更快（4,052 > 1,549），因为批处理效率随长度上升。

---

## 三、测试纪律（比代码重要）

1. **关掉所有吃显存的东西**：浏览器要关硬件加速、别放视频、别开游戏。8GB 卡上这能差 10 tok/s。
2. **每档跑 3 轮以上取中位**。单次结果在 ±10% 波动内不可信。
3. **一次只改一个变量**。
4. **每轮之间重启引擎**（如果改了 args 或 env）。
5. **记录完整命令行 + 时刻 + 结果**。不然一周后你不记得哪套是好的。

---

## 四、口径说明

| 指标 | 含义 |
|---|---|
| decode tok/s | 生成阶段，每秒输出 token 数（官方 API 同义） |
| prefill tok/s | 预填充阶段，每秒处理的 prompt token 数 |
| TTFT | Time To First Token，首字延迟（秒） |
| 接受率 | 投机解码中草稿被接受的比例（**不要用它判断速度**） |

**别混用「字符/秒」和「token/秒」**。中文约 1.8 字符/token，英文约 4 字符/token。本仓库全部用 token/s。
