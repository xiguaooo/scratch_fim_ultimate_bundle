# IDE 端侧接入开发指南（Scratch FIM 0.5B）

面向：IDE / 编辑器前端与本地推理服务工程师
模型：`Qwen2.5-Coder-0.5B` 微调后的 **FIM 代码补全模型**
数据：`scratch_fim_full_162k.jsonl`（162,421 条）

一句话：**这不是聊天模型**。它只做一件事——看到光标前（prefix）和光标后（suffix）的积木代码，吐出中间缺失的那几行。

---

## 1. 输入 / 输出契约

| 项目 | 说明 |
|---|---|
| 输入 | 一段纯文本 prompt，由「特殊标记 + 代码」拼成，**不走 chat template** |
| 输出 | 纯文本，即缺失的积木行（1~8 行），**不要**输出解释、markdown 围栏、前后缀 |
| 语言 | 标准英文 scratchblocks（`=== Sprite: [X] ===`、4 空格缩进、`end` 闭合） |
| 上下文 | 训练时序列长度 4096 tokens，建议 IDE 侧控制在 2048~3072 |
| 生成长度 | 建议 `max_new_tokens = 160`（复杂块最多 8 行，约 120 tokens） |

模型是在 **base 模型**上用原始 FIM 文本训练的，所以推理时**不要**套 `<|im_start|>user...` 的 chat 模板，直接喂原始字符串。

---

## 2. 特殊 Token 清单（必须逐字符一致）

> 这些标记在训练语料里是**普通文本**，不是 tokenizer 的 added special tokens。
> 不要在后处理里 `skip_special_tokens` 掉它们（它们不是 special id），也不要在推理前临时 `add_special_tokens`——训练/推理必须保持同一种编码方式。

| 标记 | 准确字符串 | 含义 | 出现位置 |
|---|---|---|---|
| FIM 前缀标记 | `<|fim_prefix|>` | 光标前代码开始 | prompt 最外层，第 1 行 |
| FIM 后缀标记 | `<|fim_suffix|>` | 光标后代码开始 | prefix 结束处，独占一行 |
| FIM 中间标记 | `<|fim_middle|>` | 要求模型补全的位置 | suffix 结束处，独占一行，**之后立即生成** |
| 序列结束 | `<|endoftext|>` | Qwen 的 EOS | 训练样本末尾；推理时作为 stop |
| Chat 起止（**FIM 不用**） | `<|im_start|>` / `<|im_end|>` | 对话模板 | 仅当改用 instruct 模型做对话式调用时才出现 |
| 环境声明标记 | `// [ENV_EXTENSIONS]` | 扩展积木说明书头 | prefix 的**最顶部**（在 `=== Sprite:` 之前） |

### 拼装顺序（严格）

```
<|fim_prefix|>\n
[可选] // [ENV_EXTENSIONS]\n
[可选] // ext_id: sig1 | sig2 ...\n
光标前的完整代码（含 Sprite 头、Variables 声明、define 块）
<|fim_suffix|>\n
光标后的代码
<|fim_middle|>\n
        ← 从这里开始让模型生成
```

注意三个细节：

1. `<|fim_prefix|>` 后面必须有一个换行，再放代码；
2. `<|fim_suffix|>`、`<|fim_middle|>` 都**独占一行**（标记前是换行，标记后是换行）；
3. `// [ENV_EXTENSIONS]` 块放在 `<|fim_prefix|>\n` 之后、`=== Sprite:` 之前，与训练数据完全一致。

---

## 3. 完整拼接示例

### 3.1 基础 FIM（无扩展）

用户光标在 `change [vy v] by (-1)` 之前，想补全重力更新：

```
<|fim_prefix|>
=== Sprite: [Stage] ===
Variables: [vy], [on_ground]
Lists: []

=== Sprite: [Player] ===
when green flag clicked
    set [vy v] to (0)
    forever
        change y by (vy)
<|fim_suffix|>
        if <touching [Ground v]?> then
            set [vy v] to (0)
        end
    end
<|fim_middle|>
```

模型应输出：

```
        change [vy v] by (-1)
```

### 3.2 带扩展说明书

用户在 Pen 扩展下画图，IDE 已加载 `pen` 扩展：

```
<|fim_prefix|>
// [ENV_EXTENSIONS]
// pen: erase all | stamp | pen down | pen up | set pen color to (#ff0000) | change pen size by (1)

=== Sprite: [Stage] ===
Variables: [i]
Lists: []

=== Sprite: [Painter] ===
when green flag clicked
    erase all
    set pen color to [#1f77b4]
    repeat (36)
<|fim_suffix|>
        turn cw (170) degrees
    end
<|fim_middle|>
```

期望输出（模型从顶部说明书学到 `pen down` / `move ... steps` 的写法）：

```
        pen down
        move (120) steps
```

### 3.3 自定义积木：签名就在上文

```
<|fim_prefix|>
=== Sprite: [Stage] ===
Variables: [result]
Lists: []

=== Sprite: [MathKit] ===
define clamp (value) (low) (high)
    if <(value) < (low)> then
        set [result v] to (low)
    else
        if <(value) > (high)> then
            set [result v] to (high)
        else
            set [result v] to (value)
        end
    end

when green flag clicked
    set [result v] to (0)
<|fim_suffix|>
    say (result) for (2) seconds
<|fim_middle|>
```

期望输出（参数个数、括号类型必须匹配上面的 `define`）：

```
    clamp (120) (-150) (150)
```

> 这就是为什么 IDE 必须把**当前 sprite 的 `define` 块放进 prefix**。模型靠读签名来决定调用形式，而不是猜积木名。

---

## 4. 推理参数与 Stop Tokens

### 4.1 推荐参数

| 参数 | 值 | 说明 |
|---|---|---|
| `do_sample` | `true` | 纯贪心容易重复；采样更自然 |
| `temperature` | `0.2` | 补全要稳，不要发散 |
| `top_p` | `0.95` | |
| `top_k` | `40` | |
| `repetition_penalty` | `1.05` | 防止重复整行 |
| `max_new_tokens` | `160` | 8 行积木足够 |
| `num_return_sequences` | `1` | 需要多候选时再调大 |

### 4.2 Stop Tokens / Stop Strings

```python
stop_strings = [
    "<|endoftext|>",     # EOS
    "<|fim_prefix|>",    # 模型开始复读上下文
    "<|fim_suffix|>",
    "<|fim_middle|>",
    "<|im_end|>",
    "\n=== Sprite:",     # 防止漂移到下一个角色
]
```

HuggingFace：

```python
out = model.generate(
    input_ids,
    max_new_tokens=160,
    do_sample=True,
    temperature=0.2,
    top_p=0.95,
    repetition_penalty=1.05,
    eos_token_id=tokenizer.eos_token_id,
    pad_token_id=tokenizer.pad_token_id or tokenizer.eos_token_id,
    stop_strings=stop_strings,
    tokenizer=tokenizer,
)
```

llama.cpp / GGUF：

```
--stop "<|endoftext|>" --stop "<|fim_prefix|>" --stop "<|fim_suffix|>" \
--stop "<|fim_middle|>" --stop "\n=== Sprite:" -n 160 --temp 0.2 --top-p 0.95
```

### 4.3 输出清洗

```python
middle = tokenizer.decode(out[0][input_ids.shape[1]:], skip_special_tokens=False)
middle = middle.split("<|endoftext|>")[0]
middle = middle.split("<|fim_")[0]
# 只保留缩进合法的行；去掉 markdown 围栏（正常不会出现）
middle = middle.replace("```", "")
```

---

## 5. 上下文预算与截断

训练序列长度 4096。IDE 里 prefix + suffix 建议 ≤ 3072 tokens，给生成留 160。

超长时的截断优先级（从高到低保留）：

1. `// [ENV_EXTENSIONS]` 头（**绝不截断**，否则扩展积木失效）
2. 当前 sprite 的 `=== Sprite: [X] ===` 与 `Variables:/Lists:` 声明
3. 当前 sprite 的所有 `define` 块
4. 光标前最近 40 行
5. 光标后最近 20 行

```python
def clip_prefix(prefix, max_lines=120):
    lines = prefix.split("\n")
    if len(lines) <= max_lines:
        return prefix
    head = lines[:12]          # Sprite 头 + 声明 + define 开头
    tail = lines[-(max_lines - 12):]
    return "\n".join(head + ["// ... truncated ..."] + tail)
```

> 截断点不要落在 `define` 块中间；宁可少保留几行循环体。

---

## 6. IDE 集成流程

```
用户输入 / 光标移动
        │
        ▼
[1] 取当前项目 AST 或文本
        │  prefix = 光标前文本
        │  suffix = 光标后文本
        ▼
[2] 收集已加载扩展 → buildEnvHeader()
        │  （pen / music / video / text2speech / translate / 第三方）
        ▼
[3] 拼 prompt（第 2 节顺序）
        │
        ▼
[4] 本地推理（KV cache 复用，见第 9 节）
        │
        ▼
[5] 清洗 + 结构校验（可选）
        │
        ▼
[6] 以 ghost text 展示，Tab 接受
```

触发策略建议：

- 用户停止输入 **250~400ms** 后再请求（防抖）；
- 光标在 `define` 体内、注释行、字符串内时不触发；
- 每次只请求 1 条，用户按 `Alt+]` 再要下一条；
- 请求带 `request_id`，取消旧请求，避免结果乱序覆盖。

---

## 7. 动态注入 `// [ENV_EXTENSIONS]`

### 7.1 格式规范

```
// [ENV_EXTENSIONS]
// {extension_id}: {签名1} | {签名2} | {签名3}
// {extension_id}: ...
```

规则：

- 第一行固定 `// [ENV_EXTENSIONS]`；
- 每个扩展一行，`// ` 开头，`id: ` 后接签名，签名之间用 ` | ` 分隔；
- 签名必须与 IDE 里积木的真实文本一致（数字用 `(1)`，颜色用 `(#ff0000)`，下拉用 `[on v]`）；
- 最多 8 个扩展、每个最多 8 条签名（超出会让 prefix 变长且稀释注意力）；
- 只列**当前项目已加载**的扩展，不要全量塞。

### 7.2 JavaScript 实现

```js
function buildEnvHeader(extensions) {
  if (!extensions || extensions.length === 0) return "";
  const lines = ["// [ENV_EXTENSIONS]"];
  for (const ext of extensions.slice(0, 8)) {
    const sigs = ext.blocks.slice(0, 8).map(b => b.template).join(" | ");
    lines.push(`// ${ext.id}: ${sigs}`);
  }
  return lines.join("\n") + "\n";
}

function buildFimPrompt({ prefix, suffix, extensions }) {
  const env = buildEnvHeader(extensions);
  return `<|fim_prefix|>\n${env}${prefix}<|fim_suffix|>\n${suffix}<|fim_middle|>\n`;
}
```

### 7.3 Python 实现

```python
def build_env_header(extensions, max_ext=8, max_sigs=8):
    if not extensions:
        return ""
    lines = ["// [ENV_EXTENSIONS]"]
    for ext in extensions[:max_ext]:
        sigs = " | ".join(b["template"] for b in ext["blocks"][:max_sigs])
        lines.append(f"// {ext['id']}: {sigs}")
    return "\n".join(lines) + "\n"


def build_prompt(prefix, suffix, extensions=None):
    env = build_env_header(extensions or [])
    return f"<|fim_prefix|>\n{env}{prefix}<|fim_suffix|>\n{suffix}<|fim_middle|>\n"
```

### 7.4 扩展定义从哪来

直接用 `blocks_manifest.json`：

```json
{
  "id": "laser_cutter",
  "kind": "third_party_fictional",
  "blocks": [
    { "template": "connect laser to port (1)", "count": 312 },
    { "template": "set laser power to (80)%", "count": 298 }
  ]
}
```

IDE 加载新插件时，把插件导出的积木签名按同样结构塞进 `extensions` 数组即可——**不需要重新训练模型**。模型已经学会了「先读说明书，再按说明书语法写代码」这个模式。

### 7.5 自定义扩展的签名怎么写

- 有参数的积木：参数位置用 `(1)` / `(text)` / `[mode v]` 占位，和 Scratch 官方写法一致；
- 帽子积木：`when xxx`，放在签名列表里也可以，模型会学到它是 hat；
- 不要写实现细节，只写**调用形态**。

---

## 8. 返回结果的后处理

1. 去掉首尾空行；
2. 如果首行缩进为 0 但光标处缩进是 4/8，按光标缩进补齐；
3. 括号/`end` 配平检查（可直接复用工程里的 `validator.py` 逻辑）；
4. 校验失败时：丢弃该候选，或降 temperature 重试一次；
5. 绝不自动执行用户未确认的补全。

```python
def normalize(middle, indent):
    lines = [l for l in middle.split("\n") if l.strip()]
    if not lines:
        return ""
    base = len(lines[0]) - len(lines[0].lstrip(" "))
    out = []
    for l in lines:
        cur = len(l) - len(l.lstrip(" "))
        out.append(" " * max(0, indent + cur - base) + l.lstrip(" "))
    return "\n".join(out)
```

---

## 9. 性能建议

| 场景 | 做法 |
|---|---|
| 连续补全 | 复用 KV cache，只增量喂新增 token |
| 大项目 | prefix 只取当前 sprite + 光标附近，不要整文件 |
| 低配机器 | GGUF `Q4_K_M` + llama.cpp，0.5B 在 CPU 上约 20~40 tok/s |
| 批量离线 | vLLM / TGI，`max_model_len=4096`，开启 prefix caching |
| 首 token 延迟 | 预填 `// [ENV_EXTENSIONS]` 头的 KV，扩展不变时复用 |

---

## 10. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 输出重复 prefix | 没有设 stop string | 加 `<|fim_prefix|>` 停止符 |
| 输出 markdown ``` | 采样温度过高 | `temperature ≤ 0.3`，清洗围栏 |
| 扩展积木写成普通积木 | 没注入 ENV 头，或头被截断 | 头必须在 prefix 最顶部且不截断 |
| 自定义积木参数个数错 | `define` 不在 prefix 里 | 把当前 sprite 的 define 块纳入上下文 |
| 中文输出 | 训练数据全英文 | 后处理过滤 CJK，重试 |
| 生成到下一个 sprite | 没有 `\n=== Sprite:` 停止符 | 加入 stop strings |
| 首行缩进错 | 模型按训练分布输出 | 用 `normalize()` 按光标缩进对齐 |

---

## 11. 版本与兼容

- 数据版本：`scratch_fim_full_162k`（162,421 条，含 50,000 条增量）
- 积木清单：`blocks_manifest.json`（137 个原生积木 + 5 个官方扩展 + 12 个虚构扩展模板）
- 训练脚本：`train_suite/`（FIM / NL2Scratch / SVG 三任务）
- 若后续更换底座（如 1.5B），**特殊标记与拼装顺序保持不变**，只需重新训练并在 IDE 侧改模型路径。

---

## 12. 最小可用示例（Python）

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "your-org/scratch-fim-0.5b"
tok = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, torch_dtype=torch.bfloat16).cuda().eval()

STOPS = ["<|endoftext|>", "<|fim_prefix|>", "<|fim_suffix|>",
         "<|fim_middle|>", "<|im_end|>", "\n=== Sprite:"]

def complete(prefix, suffix, extensions=None):
    env = build_env_header(extensions or [])
    prompt = f"<|fim_prefix|>\n{env}{prefix}<|fim_suffix|>\n{suffix}<|fim_middle|>\n"
    ids = tok(prompt, return_tensors="pt").input_ids.cuda()
    with torch.no_grad():
        out = model.generate(
            ids, max_new_tokens=160, do_sample=True, temperature=0.2,
            top_p=0.95, repetition_penalty=1.05,
            eos_token_id=tok.eos_token_id, pad_token_id=tok.eos_token_id,
            stop_strings=STOPS, tokenizer=tok,
        )
    text = tok.decode(out[0][ids.shape[1]:], skip_special_tokens=False)
    for s in STOPS:
        text = text.split(s)[0]
    return text.strip("\n")
```

调用：

```python
print(complete(
    prefix="=== Sprite: [Stage] ===\nVariables: [vy]\n\n=== Sprite: [Player] ===\nwhen green flag clicked\n    forever\n        change y by (vy)\n",
    suffix="        if <touching [Ground v]?> then\n            set [vy v] to (0)\n        end\n    end\n",
))
```

预期：

```
        change [vy v] by (-1)
```