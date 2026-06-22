
### VLLM引擎参数

#### --model

| 类型 | 示例 | 说明 |
|------|------|------|
| 本地绝对路径 | `/data/models/llama-7b` | 直接加载本地模型，不联网 |
| 本地相对路径 | `./models/llama-7b` | 相对于启动命令所在目录 |
| HuggingFace模型名 | `meta-llama/Llama-2-7b-chat-hf` | 自动从HF Hub下载并缓存 |

#### --dtype

| 精度 | 说明 | 显存占用 |
|------|------|----------|
| fp32 | 32位浮点全精度 | 最高 |
| fp16 | 16位浮点半精度 | 较高 |
| bf16 | BF16，8位指数+7位尾数 | 较高，比fp16更稳定 |
| fp8 | 8位浮点 | 较低 |
| int8 | 8位整数 | 低 |
| int4 | 4位整数 | 最低 |

作用：指定模型推理时的计算精度，不改变已量化模型的权重

#### --max-model-len

| 类型 | 示例 | 说明 |
|------|------|------|
| 数值 | `4096` | 模型最大支持上下文token数 |

影响因素：
- 显存大小：决定能缓存多少KV
- 模型架构：滑动窗口注意力等限制
- 训练长度：预训练确定的最大上下文
- RoPE扩展：NTK等方法可突破训练长度

#### --gpu-memory-utilization

| 类型 | 示例 | 说明 |
|------|------|------|
| 比例 | `0.9` | 占GPU总显存的90% |

作用：预分配显存放KV Cache，使用PagedAttention按block动态管理，非线性分配

#### --tensor-parallel-size

| 类型 | 示例 | 说明 |
|------|------|------|
| 数值 | `4` | 跨4卡并行 |

原理：将模型层内权重按张量维度横向切分到多GPU，每层需AllReduce同步，高通信带宽

#### --pipeline-parallel-size

| 类型 | 示例 | 说明 |
|------|------|------|
| 数值 | `2` | 分2个流水线阶段 |

原理：按层纵向切分，GPU串行执行各层，通信频率低，可与TP组合（TP×PP=总GPU数）

#### --quantization

| 方法 | 说明 | 适用精度 |
|------|------|----------|
| awq | AWQ量化，激活感知 | int4 |
| gptq | GPTQ量化，权重_only | int8/int4 |
| squeezellm | SqueezeLLM，查找表 | int8 |
| fp8 | FP8量化 | fp8 |

与dtype关系：quantization改变权重精度，dtype指定计算时精度

VLLM支持模型：AWQ/GPTQ/SqueezeLLM/FP8量化模型，不支持GGUF格式

#### --max-num-seqs

最大并发序列数


claude --resume 54d66601-80c3-4b36-afec-3e7da01a80db