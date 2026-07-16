# B1 Agent运行与消息管理模块 README

---

## 1. 模块概述

### 1.1 模块名称

`B1 — Agent运行与消息管理模块`

### 1.2 模块说明

本模块是整个Agent系统的中枢编排与状态管理核心，负责接收用户输入，调用Memory（B5）、Tool（B3）和LLM（B4）模块的标准接口，维护完整的消息序列（SystemMessage、HumanMessage、AIMessage、ToolMessage），并控制一次Agent任务从用户输入到最终回答的完整运行流程。

**核心职责：**

- 解析用户输入配置文件（`runtime_input.json`），提取任务参数
- 调用B5加载历史记忆，调用B3获取工具说明（`tools_schema`）
- 构造并维护完整的`messages`数组，贯穿整个Agent生命周期
- 执行Agent Loop（循环调用B4进行决策，调用B3执行工具）
- 控制`max_turns`轮次限制，防止死循环
- 持久化运行产物（`messages.json`、`trace.json`、`final_answer.md`）
- 触发B5保存对话记忆

**设计原则：** B1不执行具体工具函数，也不进行模型推理，只负责任务编排和状态管理。

### 1.3 完成情况概览

| 类型 | 完成情况 |
|---|---|
| 基础要求 | 全部完成（输入解析、记忆注入、工具绑定、Agent Loop、轮次控制、消息序列管理、结果持久化） |
| 进阶要求 | 全部完成（多轮用户输入、断点续跑、批量任务运行、消息历史压缩摘要） |
| 可独立运行的演示 | Fixture模式（无需B3/B4/B5真实调用，使用预设数据独立验证） |
| 与团队系统集成情况 | 已与B3/B4/B5模块完成接口联调，支持完整系统集成运行 |


## 2. 环境、模型与数据依赖

### 2.1 运行环境

| 项目 | 要求 |
|---|---|
| Python 版本 | 3.10 |
| 必要依赖 | 见 `requirements.txt`（PyTorch、Transformers、PyYAML等） |
| 是否需要模型 | 是（通过B4模块间接调用Qwen3.5-4B） |
| 是否需要 GPU | 是（模型推理需要，Fixture模式不需要） |
| 是否需要外部数据集 | 否（使用本地文件系统） |

### 2.2 模型依赖

本模块通过B4模块间接依赖Qwen3.5-4B模型，模型文件由B4模块负责加载和管理。

| 模型 | 来源 | 项目内相对路径 | 用途 |
|---|---|---|---|
| Qwen3.5-4B | ModelScope | `/root/siton-pub/assignment_B/Qwen3.5-4B` | Agent决策的LLM底座 |

### 2.3 数据集或样例数据依赖

| 数据或文件 | 来源 | 项目内相对路径 | 用途 |
|---|---|---|---|
| `b1_fixture_input.json` | 项目自带 | `data/b1_fixtures/b1_fixture_input.json` | Fixture模式输入样例 |
| `runtime_input.json` | 项目自带 | `data/runtime_input.json` | 集成模式输入样例 |
| `local_tool_agent.txt` | 项目自带 | `prompts/local_tool_agent.txt` | System Prompt模板 |
| Fixture预设数据 | 项目自带 | `data/b1_fixtures/*.json` | 模拟B3/B4/B5返回数据 |

### 2.4 安装步骤

```bash
# 创建并激活conda环境
conda create -n agent python=3.10 -y
conda activate agent

# 安装项目依赖
cd /root/siton-pub/assignment_B/agent
pip install -r requirements.txt
```


## 3. 文件结构与接口边界

### 3.1 文件结构

```
/home/agent/
├── code/
│   └── b1_agent_runtime.py          # 核心主程序
├── configs/
│   ├── model.yaml                    # 模型配置（B4使用）
│   ├── tools.yaml                    # 工具配置（B3使用）
│   └── memory.yaml                   # 记忆配置（B5使用）
├── data/
│   ├── runtime_input.json            # 集成模式输入样例
│   ├── b1_fixtures/                  # Fixture模式测试数据
│   │   └── b1_fixture_input.json     # Fixture模式输入样例
│   └── b1_advanced/                  # 进阶功能测试数据
├── prompts/
│   └── local_tool_agent.txt          # System Prompt模板
├── outputs/                          # 运行输出目录
└── README.md                         # 本模块说明文档
```

### 3.2 接口边界

| 类型 | 来源/去向 | 数据格式 | 说明 |
|---|---|---|---|
| 输入 | 用户/入口脚本 | `runtime_input.json` | 包含conversation_id、user_input、system_prompt_path、toolset、max_turns、save_memory等 |
| 输出-消息历史 | 保存至文件 | `messages.json` | 完整消息序列（System/Human/AI/Tool） |
| 输出-运行轨迹 | 保存至文件 | `trace.json` | 每轮耗时、状态、错误信息 |
| 输出-最终回答 | 保存至文件 | `final_answer.md` | Markdown格式的最终回答 |
| 下游调用-B3 | 函数调用 | `tools_schema` (JSON) | 获取工具说明；执行工具并返回ToolMessage |
| 下游调用-B4 | 函数调用 | `AIMessage` (JSON) | 传入messages和tools_schema，获得AIMessage |
| 下游调用-B5 | 函数调用 | `selected_memory` (dict) | 查找记忆；保存当前对话为记忆 |


## 4. 基础要求实现与演示

### 4.1 基础功能说明

本模块实现了Agent系统的核心运行管理功能，具体包括：

1. **输入解析**：读取`runtime_input.json`，提取并校验所有任务参数
2. **记忆注入**：调用B5加载指定记忆ID的文档，拼接至System Prompt
3. **工具绑定**：调用B3获取`tools_schema`，供B4进行Function Calling
4. **初始消息构造**：按顺序构造SystemMessage + HumanMessage
5. **Agent Loop**：循环调用B4生成AIMessage，根据`tool_calls`决定是否调用工具
6. **工具执行与消息写回**：调用B3执行工具，将ToolMessage追加至messages
7. **轮次控制**：通过`max_turns`限制最大工具调用次数，防止死循环
8. **结果持久化**：保存`messages.json`、`trace.json`、`final_answer.md`
9. **记忆保存**：根据`save_memory`参数调用B5保存对话记忆

**四种消息类型在B1中的作用：**

| 消息类型 | 角色 | B1中的使用方式 |
|---|---|---|
| SystemMessage | 设定模型身份、行为规则和工具约束 | 在初始化时通过`system_prompt_path`读取并插入messages数组首位 |
| HumanMessage | 用户的问题输入 | 从`user_input`字段读取，拼接记忆上下文后插入messages |
| AIMessage | 模型的决策输出 | 调用B4获得，检查`tool_calls`字段决定是否继续循环 |
| ToolMessage | 工具执行后的结果反馈 | 调用B3执行工具获得，追加至messages供下一轮LLM决策使用 |

### 4.2 基础功能实现路径

| 文件/函数 | 作用 |
|---|---|
| `b1_agent_runtime.py::_validate_runtime_input` | 输入参数校验（必填字段、类型检查、边界值） |
| `b1_agent_runtime.py::_load_system_prompt` | 读取System Prompt文件，支持模板追加 |
| `b1_agent_runtime.py::_memory_context` | 将B5返回的记忆文档格式化为XML标签注入 |
| `b1_agent_runtime.py::run_agent` | 核心Agent Loop实现 |
| `b1_agent_runtime.py::main` | CLI入口，支持单任务、批量、恢复运行 |

**流程示意：**

```
runtime_input.json → 参数校验 → 调用B5加载记忆 → 调用B3获取tools_schema
→ 构造初始messages → [Agent Loop入口] → 调用B4生成AIMessage
→ 检查tool_calls → [有] 调用B3执行工具 → 追加ToolMessage → 继续循环
→ [无] 提取final_answer → 跳出循环 → 保存messages/trace/answer → 调用B5保存记忆
```

### 4.3 基础功能输入格式与样例

`runtime_input.json` 字段说明：

| 字段 | 类型 | 是否必需 | 说明 |
|---|---|---|---|
| `conversation_id` | string | 是 | 对话唯一标识 |
| `user_input` | string | 是 | 用户问题内容 |
| `system_prompt_path` | string | 是 | System Prompt文件路径（相对于输入文件） |
| `toolset` | string | 是 | 工具集名称（对应tools.yaml中的key） |
| `max_turns` | integer | 是 | 最大工具调用轮次（必须≥1） |
| `save_memory` | string | 是 | 记忆保存类型：`none`/`conversation`/`global` |
| `selected_memory_ids` | list[string] | 否 | 用户指定的记忆文档ID列表（集成模式必需） |
| `use_global_memory` | boolean | 否 | 是否注入全局记忆，默认false |
| `execution_mode` | string | 否 | `integrated`或`fixture`，默认`integrated` |

**样例输入：**

| 样例文件 | 用途 |
|---|---|
| `data/b1_fixtures/b1_fixture_input.json` | Fixture模式测试（不依赖B3/B4/B5） |
| `data/runtime_input.json` | 集成模式测试（真实调用各模块） |

### 4.4 基础功能演示命令

```bash
# 进入代码目录
cd /root/siton-pub/assignment_B/agent/code

# Fixture模式（个人演示，无需GPU）
python b1_agent_runtime.py \
    --input ../data/b1_fixtures/b1_fixture_input.json \
    --outdir ../outputs/B1_fixture

# 集成模式（完整系统运行，需要GPU和模型）
python b1_agent_runtime.py \
    --input ../data/runtime_input.json \
    --tools_config ../configs/tools.yaml \
    --memory_config ../configs/memory.yaml \
    --model_config ../configs/model.yaml \
    --llm_mode integrated \
    --outdir ../outputs/B1_runtime
```

**观察点：**

- 终端输出`user_input`内容，确认任务开始
- 观察`final_answer.md`是否正确生成并包含最终回答
- 检查`messages.json`是否包含System/Human/AI/Tool四种类型消息
- 检查`trace.json`中的`turns`数组是否记录了每轮耗时和状态
- 确认`tool_rounds_used`不超过`max_turns`

### 4.5 基础功能输出格式

| 输出文件 | 格式 | 说明 |
|---|---|---|
| `messages.json` | JSON数组 | 完整消息历史，每条含`role`、`content`、`tool_calls`（可选） |
| `trace.json` | JSON对象 | 运行轨迹，含`status`、`turns`数组、`error`字段、`tool_rounds_used`等 |
| `final_answer.md` | Markdown文本 | 最终回答的自然语言输出 |
| `runtime_log.jsonl` | JSONL | 运行日志，每条记录含时间戳、状态、耗时等（仅集成模式） |

### 4.6 基础功能结果截图

Fixture模式运行成功后，`final_answer.md`内容示例：

```
根据文件 docs/agent_intro.txt 的内容，我总结出以下三条要点：
1. Agent是一个能够自主规划、调用工具并完成任务的智能体系统。
2. ReAct范式通过交替进行推理和行动，使LLM能够动态调整决策策略。
3. 本地Agent系统降低了API调用成本，同时保护了数据隐私。
```

`trace.json`中`turns`数组记录示例：

```json
{
  "turns": [
    {
      "turn_index": 1,
      "user_input": "帮我阅读 docs/agent_intro.txt，总结三条中文要点。",
      "llm_status": "success",
      "latency_ms": 1234.5,
      "tool_messages": [{"role": "tool", "name": "file_reader"}]
    },
    {
      "turn_index": 2,
      "llm_status": "success",
      "latency_ms": 892.3,
      "tool_messages": []
    }
  ]
}
```


## 5. 进阶要求实现与演示

### 5.1 选择的进阶要求

| 进阶要求 | 是否完成 | 对应文件/函数 | 简要说明 |
|---|---|---|---|
| 多轮用户输入（`conversation_turns`） | 是 | `b1_agent_runtime.py::_runtime_turns`、`run_agent`外层循环 | 支持一次启动处理多个用户问题，保持上下文连续 |
| 断点续跑（Checkpoint + Resume） | 是 | `_write_checkpoint`、`_load_checkpoint`、`--resume`参数 | 支持从任意检查点恢复任务执行 |
| 批量任务运行（`run_batch`） | 是 | `run_batch`、`--batch_input`参数 | 支持批量执行多个独立Agent任务 |
| 消息历史压缩摘要 | 是 | `_summarize_messages` | 超出长度阈值时自动压缩历史消息 |

### 5.2 进阶功能1：多轮用户输入（`conversation_turns`）

#### 功能说明

在基础版本中，一次任务只处理一个用户问题。本进阶功能支持在单个`runtime_input.json`中配置多个用户输入（`conversation_turns`数组），B1会依次处理每个问题，并保持`messages`历史在轮次间连续传递，实现多轮对话。每一轮可单独指定`system_prompt_path`和`prompt_template_paths`，实现动态切换系统提示词。

#### 实现路径

| 文件/函数 | 作用 |
|---|---|
| `_runtime_turns()` | 从runtime配置中提取用户轮次列表 |
| `run_agent`中的外层`while`循环 | 遍历`user_turns`，每轮构造HumanMessage |
| `_load_system_prompt()` | 支持从当前轮次读取`system_prompt_path` |

**流程示意：**

```
runtime_input.json (含conversation_turns数组) → 遍历每一轮
→ [首轮] 构造SystemMessage + HumanMessage
→ 执行Agent Loop（内层循环）
→ [后续轮次] 追加SystemMessage（如有新模板）+ HumanMessage
→ messages保持连续 → 继续执行Agent Loop
→ 所有轮次完成后输出最终结果
```

#### 输入格式与样例

在`runtime_input.json`中增加`conversation_turns`字段：

```json
{
  "conversation_id": "conv_multi_turn",
  "conversation_turns": [
    {
      "user_input": "你好，请告诉我当前目录下有哪些文件？",
      "system_prompt_path": "../prompts/local_tool_agent.txt"
    },
    {
      "user_input": "请读取第一个文件的内容。",
      "system_prompt_path": "../prompts/local_tool_agent_verbose.txt"
    }
  ],
  "toolset": "basic_tools",
  "max_turns": 3,
  "save_memory": "conversation"
}
```

#### 演示命令

```bash
python b1_agent_runtime.py \
    --input ../data/b1_advanced/multi_turn_input.json \
    --tools_config ../configs/tools.yaml \
    --memory_config ../configs/memory.yaml \
    --model_config ../configs/model.yaml \
    --outdir ../outputs/B1_multi_turn
```

#### 输出格式

`messages.json`中包含连续的多轮对话消息：

```json
[
  {"role": "system", "content": "..."},
  {"role": "user", "content": "你好，请告诉我当前目录下有哪些文件？"},
  {"role": "assistant", "content": "...", "tool_calls": [...]},
  {"role": "tool", "content": "..."},
  {"role": "assistant", "content": "当前目录下有：file1.txt, file2.md..."},
  {"role": "user", "content": "请读取第一个文件的内容。"},
  {"role": "assistant", "content": "...", "tool_calls": [...]},
  ...
]
```

### 5.3 进阶功能2：断点续跑（Checkpoint + Resume）

#### 功能说明

Agent任务可能因服务器重启、网络中断等原因意外终止。本功能通过定期保存检查点（Checkpoint），支持从任意中断点恢复执行，避免已消耗的算力浪费。检查点精确记录了`messages`、轮次计数、挂起的工具调用（`pending_tool_calls`）等完整状态。

#### 实现路径

| 文件/函数 | 作用 |
|---|---|
| `_write_checkpoint()` | 将当前完整状态写入`checkpoint.json` |
| `_load_checkpoint()` | 从检查点文件恢复状态 |
| `save_state()` | 内嵌在`run_agent`中，在每次状态变更后自动保存 |
| `run_agent`的`resume`分支 | 处理恢复逻辑，跳过已完成步骤 |

**关键设计：检查点精确到“B4决策后、B3执行前”的原子边界**

```python
# 在B4返回AIMessage后，执行B3之前保存检查点
pending_tool_calls = tool_calls
pending_turn = turn
save_state()  # 检查点1：B4已完成，B3待执行

# 执行B3工具调用
tool_messages = execute_tool_calls(...)

# B3执行完成后清理挂起状态
pending_tool_calls = []
pending_turn = None
save_state()  # 检查点2：B3已完成，进入下一轮
```

#### 演示命令

```bash
# 首次运行（中途可Ctrl+C中断）
python b1_agent_runtime.py \
    --input ../data/runtime_input.json \
    --tools_config ../configs/tools.yaml \
    --memory_config ../configs/memory.yaml \
    --model_config ../configs/model.yaml \
    --outdir ../outputs/B1_resume_demo

# 查看生成的检查点文件
ls -la ../outputs/B1_resume_demo/checkpoint.json

# 从检查点恢复执行
python b1_agent_runtime.py \
    --input ../data/runtime_input.json \
    --tools_config ../configs/tools.yaml \
    --memory_config ../configs/memory.yaml \
    --model_config ../configs/model.yaml \
    --outdir ../outputs/B1_resume_demo \
    --resume ../outputs/B1_resume_demo/checkpoint.json
```

### 5.4 进阶功能3：批量任务运行（`run_batch`）

#### 功能说明

为评估模块性能和验证正确性，需要批量测试多组输入数据。本功能通过`--batch_input`参数读取包含多个任务配置的JSON数组，循环调用`run_agent`执行每个任务，各任务独立输出到子目录，最终生成汇总报告。

#### 实现路径

| 文件/函数 | 作用 |
|---|---|
| `run_batch()` | 批量任务调度主函数 |
| `_normalize_batch_task_paths()` | 将相对路径转换为绝对路径 |
| `--batch_input` CLI参数 | 接收批量任务输入文件 |

#### 输入格式与样例

```json
{
  "tasks": [
    {
      "conversation_id": "batch_001",
      "user_input": "计算 123 * 456 等于多少？",
      "system_prompt_path": "../prompts/local_tool_agent.txt",
      "toolset": "basic_tools",
      "max_turns": 1,
      "save_memory": "none"
    },
    {
      "conversation_id": "batch_002",
      "user_input": "请读取 docs/sample.txt 并总结前10行。",
      "system_prompt_path": "../prompts/local_tool_agent.txt",
      "toolset": "basic_tools",
      "max_turns": 2,
      "save_memory": "none"
    }
  ]
}
```

#### 演示命令

```bash
python b1_agent_runtime.py \
    --batch_input ../data/b1_advanced/batch_input.json \
    --tools_config ../configs/tools.yaml \
    --memory_config ../configs/memory.yaml \
    --model_config ../configs/model.yaml \
    --outdir ../outputs/B1_batch
```

#### 输出格式

```json
{
  "status": "success",
  "task_count": 2,
  "success_count": 2,
  "results": [
    {
      "task_index": 1,
      "conversation_id": "batch_001",
      "status": "success",
      "final_answer_path": "task_001_batch_001/final_answer.md"
    },
    {
      "task_index": 2,
      "conversation_id": "batch_002",
      "status": "success",
      "final_answer_path": "task_002_batch_002/final_answer.md"
    }
  ]
}
```

### 5.5 进阶功能4：消息历史压缩摘要

#### 功能说明

长对话场景下，消息历史累积可能导致超出模型上下文窗口限制（4K-8K tokens）。本功能在`messages`总字符数超过`history_summary_max_chars`阈值时自动触发压缩，采用“保护头部（System Prompt）、保留尾部（最近N条）、压缩中间（决策过程摘要）”的三段式策略。

#### 实现路径

| 文件/函数 | 作用 |
|---|---|
| `_summarize_messages()` | 消息压缩核心函数 |
| `history_summary_max_chars`配置 | 触发压缩的字符数阈值 |
| `history_summary_keep_last`配置 | 保留的最近消息数量，默认4条 |

**压缩策略：**

- System Prompt（`messages[0]`）完全保留，永不压缩
- 最近`keep_last`条消息完整保留（默认4条）
- 中间轮次消息压缩为摘要，每条摘要格式为：`序号. 角色: 内容摘要（截断至180字符）`
- 对于包含`tool_calls`的消息，仅记录调用的工具名称列表，不保留完整JSON

#### 配置方式

在`runtime_input.json`中添加：

```json
{
  "history_summary_max_chars": 4000,
  "history_summary_keep_last": 4
}
```


## 6. 与团队系统的集成说明

### 6.1 调用关系

B1模块在团队系统中被入口脚本调用（`run_full_demo.py`或直接命令行调用），依次调用B3、B4、B5模块完成完整任务链路。

**调用链路：**

```
用户输入 → B1 (本模块) → B5 (load_memory) → 获取记忆
                       → B3 (get_tools_schema) → 获取工具说明
                       → [Agent Loop] → B4 (generate_ai_message) → 获取AIMessage
                                     → B3 (execute_tool_calls) → 执行工具，返回ToolMessage
                       → B5 (save_memory) → 保存对话记忆
                       → 输出messages.json / trace.json / final_answer.md
```

### 6.2 接口约定

| 被调用模块 | 接口函数 | 传入参数 | 返回格式 |
|---|---|---|---|
| B3 | `get_tools_schema(tools_config, toolset, outdir)` | 配置文件路径、工具集名称、输出目录 | `tools_schema` (OpenAI Function Calling格式JSON数组) |
| B3 | `execute_tool_calls(tool_calls, tools_config, toolset, outdir)` | 工具调用列表、配置路径、工具集名称、输出目录 | `ToolMessage`列表（含tool_call_id、name、content） |
| B4 | `generate_ai_message(model_config, messages, tools_schema, mode, outdir, prefix)` | 模型配置、消息数组、工具说明、运行模式、输出目录、文件名前缀 | `{"ai_message": {...}, "status": "success", "error": null}` |
| B5 | `load_memory(memory_config, memory_ids, use_global, query, outdir, auto_recall, top_k, conversation_id)` | 配置路径、记忆ID列表、是否使用全局记忆、查询文本、输出目录、自动召回标志、Top-K、会话ID | `selected_memory` (含`selected_memory_docs`数组) |
| B5 | `save_memory(memory_config, conversation_id, save_type, messages_path, trace_path, answer_path, outdir)` | 配置路径、会话ID、保存类型、各文件路径、输出目录 | 保存结果（含`memory_id`） |

### 6.3 联调注意事项

- B1对B3/B4/B5的返回值进行严格的类型和字段校验，不合规时记录错误并降级，不直接崩溃
- B5加载记忆失败时，B1打印Warning并继续执行（降级策略）
- 接口字段名称变更时，需同步更新B1中的字段引用（如`tool_calls`中的`arguments`字段）

### 6.4 集成演示命令

```bash
cd /root/siton-pub/assignment_B/agent/code

python b1_agent_runtime.py \
    --input ../data/runtime_input.json \
    --tools_config ../configs/tools.yaml \
    --memory_config ../configs/memory.yaml \
    --model_config ../configs/model.yaml \
    --llm_mode integrated \
    --outdir ../outputs/B1_runtime
```


## 7. 已知问题与后续改进

| 问题 | 当前原因 | 后续改进 |
|---|---|---|
| 不支持并发执行多个Agent任务 | 检查点文件为单进程写入，未实现文件锁 | 引入`fcntl.flock`或Redis分布式锁，支持多进程安全写入 |
| 工具执行失败时不会重试 | B1设计为“编排层”，重试策略由B3负责 | 在B3层增加可配置的重试机制（指数退避） |
| 长对话压缩仅基于字符数，未考虑语义重要性 | 当前压缩策略为固定保留最近N条，未评估每条消息的信息量 | 引入基于语义相似度的消息重要性评估，优先保留信息量高的消息 |
| 批量任务的单个任务失败不影响整体报告 | 已实现`try-except`捕获单任务异常，继续执行后续任务 | 支持配置`fail_fast`模式，可在首个任务失败时立即终止 |