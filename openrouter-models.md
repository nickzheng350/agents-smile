# OpenRouter 模型列表 - Nick 的 OpenClaw 配置

> 生成时间：2026-04-27 20:26 GMT+8

## 当前活跃模型
| 模型 ID | 备注 |
|--------|------|
| `openrouter/nvidia/nemotron-3-nano-30b-a3b:free` | 当前使用中 |

## Fallback 链（按优先级）
| 优先级 | 模型 ID | 备注 |
|-------|--------|------|
| 1 | `minimax-portal/MiniMax-M2-7` | MiniMax 主力 |
| 2 | `minimax-portal/MiniMax-M2-7-highspeed` | MiniMax 高速 |
| 3 | `minimax/m2.7` | MiniMax 基础 |
| 4 | `openrouter/free` | OpenRouter free tier |
| 5 | `openrouter/google/gemma-4-26b-a4b-it:free` | Google Gemma |
| 6 | `openrouter/google/gemma-4-31b-it:free` | Google Gemma 大杯 |
| 7 | `openrouter/inclusionai/ling-2.6-1t:free` | Ling 2.6 1T |
| 8 | `openrouter/inclusionai/ling-2.6-flash:free` | Ling 2.6 Flash |
| 9 | `openrouter/meta-llama/llama-3.3-70b-instruct:free` | Llama 3.3 70B |
| 10 | `openrouter/minimax/minimax-m2.5:free` | MiniMax M2.5 free |
| 11 | `openrouter/nvidia/nemotron-3-nano-30b-a3b:free` | 当前活跃 |
| 12 | `openrouter/nvidia/nemotron-3-super-120b-a12b:free` | Nemotron Super |
| 13 | `openrouter/nvidia/nemotron-nano-12b-v2-vl:free` | Nemotron Nano VL |
| 14 | `openrouter/nvidia/nemotron-nano-9b-v2:free` | Nemotron Nano |
| 15 | `openrouter/openai/gpt-oss-120b:free` | GPT OSS 120B |
| 16 | `openrouter/openai/gpt-oss-20b:free` | GPT OSS 20B |
| 17 | `openrouter/qwen/qwen3-coder:free` | Qwen3 Coder |
| 18 | `openrouter/qwen/qwen3-next-80b-a3b-instruct:free` | Qwen3 Next |
| 19 | `openrouter/tencent/hy3-preview:free` | Tencent Hy3 |
| 20 | `openrouter/z-ai/glm-4.5-air:free` | Z-AI GLM 4.5 |

## 模型别名说明
| 别名 | 对应模型 |
|------|---------|
| `minimax-m2.7` | `minimax-portal/MiniMax-M2-7` |
| `minimax-m2.7-highspeed` | `minimax-portal/MiniMax-M2-7-highspeed` |
| `OpenRouter` | `openrouter/auto` |

## 当前模型状态
- **运行时模型**: `openrouter/nvidia/nemotron-3-nano-30b-a3b:free`
- **默认模型**: `openrouter/auto`
- **主提供商**: minimax (env: MINIMAX_API_KEY) + openrouter

---

> 如需更新模型列表，编辑 `E:\openclaw\openclaw.json` 中的 `agents.defaults.fallbackModels` 字段
