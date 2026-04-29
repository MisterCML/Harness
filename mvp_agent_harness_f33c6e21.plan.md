---
name: MVP Agent Harness
overview: 基于 4 层分层架构，使用 TypeScript + React/Ink 构建一个通用 Agent Harness MVP。支持 Ask/Agent 双模式、Qwen 3.5（OpenAI 兼容 API）、3 个内置工具、MCP、Skill 和全链路结构化日志。所有层的接口预留完整扩展点，便于后续迭代吸收优秀 Agent 的设计精华。
todos:
  - id: phase1-scaffold
    content: "Phase 1: 项目脚手架 + 核心类型定义 + 日志系统（pino 结构化日志 + 6 个分类 + turnId 关联 ID）"
    status: pending
  - id: phase2-infra
    content: "Phase 2: 基础设施层 -- 设置系统（两层配置）+ LLM 查询引擎（OpenAI 兼容流式）+ 权限管线（两阶段 MVP）"
    status: pending
  - id: phase3-capability
    content: "Phase 3: 能力层 -- buildTool 工厂函数 + Tool 五要素接口 + 三个内置工具（read_file, write_file, shell_exec）+ 工具注册中心"
    status: pending
  - id: phase4-orchestration
    content: "Phase 4: 编排层 -- 不可变状态存储 + AsyncGenerator 对话主循环（Ask/Agent 双模式、依赖注入、3 种 Terminal、next_turn Continue）+ 基础上下文管理"
    status: pending
  - id: phase5-presentation
    content: "Phase 5: 表现层 -- Commander.js CLI 入口 + Ink REPL（StreamText + ToolCall + PermissionPrompt 组件）+ 集成验证"
    status: pending
  - id: phase6-extensions
    content: "Phase 6: 扩展能力 -- MCP 客户端（stdio 传输 + 工具发现/执行）+ 技能系统（SKILL.md 解析 + 斜杠命令注册）+ 端到端测试"
    status: pending
isProject: false
---

# MVP Agent Harness 开发计划

## 技术选型

- **运行时**: Node.js 20+ (LTS) + `tsx`（用于直接运行 .ts 文件，免编译开发循环）
- **构建**: `tsup`（生产构建为 JS 产物，支持 tree-shaking 和 bundle）
- **终端 UI**: React + Ink（与 Claude Code 一致）
- **CLI**: Commander.js
- **Schema 验证**: Zod
- **LLM SDK**: `openai` npm 包（OpenAI 兼容格式，支持 Qwen/Ollama/vLLM/Gemini 切换）
- **MCP**: `@modelcontextprotocol/sdk`（官方 SDK）
- **日志**: `pino`（结构化 JSON 日志，Node.js 生态最快的日志库）

> **运行时说明**: 选择 Node.js 而非 Bun，因为 Node.js 生态成熟度最高、企业部署最广泛，且与 Claude Code / OpenAI 的 SDK 兼容性最好。开发阶段用 `tsx` 直接运行 TypeScript，生产阶段用 `tsup` 编译为 JS。

---

## 项目结构

```
my-agent/
├── src/
│   ├── presentation/                  # 第一层：表现层
│   │   ├── cli.ts                     # Commander.js 入口
│   │   ├── app.tsx                    # Ink 根组件
│   │   └── components/
│   │       ├── StreamText.tsx         # 流式文本渲染
│   │       ├── ToolCall.tsx           # 工具调用展示
│   │       ├── PermissionPrompt.tsx   # 权限确认对话框
│   │       └── StatusBar.tsx          # 状态栏（token 用量等）
│   │
│   ├── orchestration/                 # 第二层：编排层
│   │   ├── loop.ts                    # AsyncGenerator 对话主循环
│   │   ├── state.ts                   # 不可变状态存储（Zustand-like）
│   │   ├── types.ts                   # 核心类型定义（Message, StreamEvent, Terminal, Continue）
│   │   ├── modes.ts                   # [MVP] Ask/Agent 模式切换逻辑
│   │   ├── context/                   # 上下文管理
│   │   │   ├── manager.ts            # [MVP] 基础 token 计数 + snip 截断
│   │   │   ├── strategies.ts          # [占位] 多级压缩策略接口
│   │   │   └── token-counter.ts       # token 计数工具（tiktoken 或简易估算）
│   │   └── coordinator/               # [占位] 多智能体编排接口
│   │       └── types.ts
│   │
│   ├── capability/                    # 第三层：能力层
│   │   ├── tools/
│   │   │   ├── registry.ts            # 工具注册中心
│   │   │   ├── build-tool.ts          # buildTool 工厂函数
│   │   │   ├── types.ts               # Tool 接口定义（五要素协议）
│   │   │   ├── read-file.ts           # [MVP] 文件读取
│   │   │   ├── write-file.ts          # [MVP] 文件写入
│   │   │   └── shell.ts              # [MVP] Shell 执行
│   │   ├── skills/
│   │   │   ├── loader.ts             # [MVP] 技能加载引擎（解析 SKILL.md）
│   │   │   ├── types.ts              # 技能类型定义
│   │   │   └── registry.ts           # 技能注册表
│   │   └── subagent/                  # [占位] 子智能体接口
│   │       └── types.ts
│   │
│   ├── infrastructure/                # 第四层：基础设施层
│   │   ├── llm/
│   │   │   ├── engine.ts             # [MVP] QueryEngine（OpenAI 兼容 API 调用 + 流式）
│   │   │   ├── providers.ts           # 模型提供商配置（Qwen/Ollama/Gemini 切换）
│   │   │   └── types.ts              # LLM 相关类型
│   │   ├── permissions/
│   │   │   ├── pipeline.ts           # [MVP] 两阶段权限管线（validateInput + 用户确认）
│   │   │   ├── types.ts              # 权限类型（四阶段接口预留）
│   │   │   └── rules.ts             # [占位] 规则匹配引擎
│   │   ├── logger/
│   │   │   ├── index.ts              # [MVP] pino 结构化日志核心
│   │   │   ├── categories.ts         # 日志分类（llm/tool/decision/loop/mcp/skill）
│   │   │   └── correlation.ts        # 关联 ID 管理（per-turn 追踪）
│   │   ├── mcp/
│   │   │   ├── client.ts             # [MVP] MCP 客户端（stdio 传输 + 工具发现）
│   │   │   ├── adapter.ts            # MCP 工具到内部 Tool 接口的适配
│   │   │   └── types.ts
│   │   ├── memory/                    # [占位] 记忆系统接口
│   │   │   └── types.ts              # 记忆系统接口预留
│   │   ├── hooks/                     # [占位] 钩子系统接口
│   │   │   └── types.ts              # PreToolUse/PostToolUse 生命周期接口
│   │   └── settings/
│   │       ├── loader.ts             # [MVP] 配置加载（用户级 + 项目级两层）
│   │       ├── schema.ts             # 配置 Zod schema
│   │       └── types.ts              # 多层配置接口预留
│   │
│   └── index.ts                       # 总入口
│
├── skills/                            # 用户技能目录示例
│   └── example/
│       └── SKILL.md
├── config/
│   └── default.json                   # 默认配置
├── package.json
├── tsconfig.json
├── tsup.config.ts                     # 生产构建配置
└── README.md
```

---

## 各层 MVP 实现细节与扩展设计

> **扩展性核心原则**: 每一层围绕接口编程，而非围绕具体实现。MVP 只实现接口的最小子集，后续迭代时只需新增实现类、不改骨架。这是一个通用 Agent Harness，不绑定特定领域（编程、运维、客服等），工具和技能决定它的用途。

### 双模式设计：Ask 模式与 Agent 模式

MVP 支持两种交互模式，通过 CLI 参数 `--mode` 或运行时 `/mode` 命令切换：

- **Ask 模式**：只读问答，不执行任何工具调用。LLM 直接回答用户问题，适合信息查询、知识问答场景。对话主循环收到模型响应后直接返回，跳过工具执行分支。
- **Agent 模式**（默认）：完整的工具调用循环。LLM 可自主决定调用工具、执行操作、回填结果、继续推理，直到任务完成。

```typescript
// orchestration/types.ts
export type AgentMode = 'ask' | 'agent'
// [扩展点] 未来可增加更多模式，如:
// | 'plan'       -- 只读探索 + 规划，不执行写操作
// | 'auto'       -- 全自动执行，跳过用户确认
// | string       -- 自定义模式（通过插件注册）
```

模式切换的影响：
- Ask 模式下，工具列表不发送给 LLM（模型看不到工具，不会尝试调用）
- Agent 模式下，工具列表随请求发送，权限管线正常工作

### 第一层：表现层

**MVP 范围**:

- Commander.js 解析 CLI 参数（`--model`, `--api-base`, `--permission-mode`, `--log-level`）
- Ink REPL 组件：用户输入框、流式文本输出、工具调用展示、权限确认交互
- 通过 `for await...of` 消费编排层的 AsyncGenerator 事件流

**关键代码结构** (`cli.ts`):

```typescript
import { Command } from 'commander'
const program = new Command()
  .name('my-agent')
  .option('--model <model>', 'Model name', 'qwen3.5')
  .option('--api-base <url>', 'OpenAI-compatible API base URL')
  .option('--mode <mode>', 'ask | agent', 'agent')
  .option('--permission-mode <mode>', 'ask | auto', 'ask')
  .option('--log-level <level>', 'debug | info | warn | error', 'info')
  .option('--mcp-config <path>', 'MCP servers config file')
  .parse()
```

**扩展性设计 -- 表现层适配器接口**:

表现层通过 `Renderer` 接口与编排层解耦。MVP 只实现 `InkRenderer`，但接口设计支持未来多种渲染器（Web UI、IDE 插件、无头 SDK）：

```typescript
// presentation/renderer.ts -- 渲染器抽象接口
export interface Renderer {
  renderStream(event: StreamEvent): void
  promptPermission(request: PermissionRequest): Promise<PermissionResponse>
  renderToolCall(tool: string, input: unknown): void
  renderToolResult(tool: string, output: unknown, isError: boolean): void
  renderStatus(status: StatusInfo): void
  // [扩展点] 未来增加:
  // renderProgress(progress: ToolProgress): void
  // renderCustomView(view: CustomView): void
}

// MVP 实现: InkRenderer（React + Ink 终端渲染）
// 未来扩展: WebRenderer / HeadlessRenderer / IDEBridgeRenderer
```

**占位接口**:
- `ToolProgress` 组件 -- 工具执行进度条
- `HeadlessRenderer` -- 无头 SDK 模式（供外部程序调用）
- `WebRenderer` -- 未来 Web UI 渲染

### 第二层：编排层

**MVP 范围**:

- `async function* agentLoop()` 核心循环，参照第 15 章的 Step 1 实现
- 依赖注入接口 `AgentDeps { callModel, uuid }`
- 不可变 `LoopState` 对象，每次 turn 整体替换
- 3 种 Terminal 状态：`completed`, `model_error`, `max_turns`
- 1 种 Continue 路径：`next_turn`
- 基础 token 计数 + snip 截断（超过阈值时裁剪最早的消息）

**扩展性设计 -- 依赖注入和管线接口**:

编排层所有外部依赖通过 `AgentDeps` 注入，所有处理步骤通过管线接口定义。MVP 只填充最小实现，类型签名预留完整扩展空间：

```typescript
// orchestration/types.ts

// 依赖注入接口 -- MVP 实现 callModel + uuid，其余为可选
export interface AgentDeps {
  callModel: (messages: Message[], tools: ToolDef[], signal: AbortSignal)
    => AsyncGenerator<ContentBlock>
  uuid: () => string
  // [扩展点] 压缩相关依赖:
  microcompact?: (messages: Message[]) => Promise<Message[]>
  autocompact?: (messages: Message[], prompt: string) => Promise<Message[]>
}

// Terminal -- MVP 实现 3 种，类型可按需扩展
export type TerminalReason =
  | 'completed'              // [MVP] 正常完成
  | 'model_error'            // [MVP] 模型调用异常
  | 'max_turns'              // [MVP] 达到最大轮次
  | 'aborted_streaming'      // [占位] 用户 Ctrl+C
  | 'aborted_tools'          // [占位] 工具执行时中断
  | 'blocking_limit'         // [占位] Token 硬性上限
  | 'prompt_too_long'        // [占位] 上下文过长
  | 'hook_stopped'           // [占位] 钩子阻止继续

// Continue -- MVP 实现 1 种，类型可按需扩展
export type ContinueReason =
  | 'next_turn'                      // [MVP] 正常工具调用后继续
  | 'max_output_tokens_recovery'     // [占位] 输出截断恢复
  | 'reactive_compact_retry'         // [占位] 上下文压缩后重试
  | 'token_budget_continuation'      // [占位] 预算提醒后继续

// 预处理管线接口 -- MVP 只实现 snip，接口支持插入更多步骤
export interface PreprocessStep {
  name: string
  order: number
  shouldRun: (ctx: PreprocessContext) => boolean
  execute: (messages: Message[], ctx: PreprocessContext) => Promise<Message[]>
}
```

**对话主循环核心签名**:

```typescript
export async function* agentLoop(
  params: {
    messages: Message[]
    tools: Tool[]
    systemPrompt: string
    mode: AgentMode                        // ask 或 agent
    maxTurns?: number
    preprocessPipeline?: PreprocessStep[]  // 可插拔预处理管线
    deps: AgentDeps
  }
): AsyncGenerator<StreamEvent, Terminal> {
  // while(true) + state 解构 + yield 事件
}
```

**占位接口**:
- `Coordinator` 接口 -- 多智能体编排（未来需要时实现）
- `ModePlugin` 接口 -- 自定义模式注册（按需扩展新的交互模式）

### 第三层：能力层

**MVP 范围**:

(a) **三个内置工具** 均通过 `buildTool()` 工厂创建：


| 工具         | isReadOnly | isConcurrencySafe | isDestructive |
| ---------- | ---------- | ----------------- | ------------- |
| read_file  | true       | true              | false         |
| write_file | false      | false             | true          |
| shell_exec | false      | false             | true          |


每个工具的 Zod schema 同时用于运行时验证和生成发给 LLM 的 JSON Schema。

`write_file` 和 `shell_exec` 在 `ask` 模式下需要用户确认（通过 `checkPermissions` 返回 `ask`）。

(b) **技能系统** MVP 实现：

- 从 `~/.my-agent/skills/` 和 `./.my-agent/skills/` 两个目录加载
- 解析 `SKILL.md` 的 YAML frontmatter（name, description, allowed-tools）
- 注册为 `/skill-name` 斜杠命令
- 调用时将 SKILL.md 的 prompt 内容注入系统提示

(c) **MCP 工具自动注册**：MCP 发现的工具通过 adapter 转为内部 `Tool` 接口，合并到工具注册表

**扩展性设计 -- Tool 五要素完整接口**:

MVP 只实现 `execute` + `inputSchema` + `checkPermissions`，但接口预留完整五要素，便于后续迭代：

```typescript
// capability/tools/types.ts -- 完整 Tool 接口
export interface Tool<TInput = any, TOutput = any, TProgress = any> {
  // 要素一：名称与别名
  name: string
  aliases?: string[]

  // 要素二：Zod Schema（运行时验证 + LLM JSON Schema 生成）
  inputSchema: z.ZodType<TInput>
  description: string

  // 要素三：权限模型
  validateInput?: (input: TInput) => { valid: boolean; message?: string }
  checkPermissions: (input: TInput) => Promise<PermissionResult>
  isReadOnly: (input: TInput) => boolean
  isConcurrencySafe: (input: TInput) => boolean
  isDestructive: (input: TInput) => boolean
  isEnabled: () => boolean

  // 要素四：执行逻辑
  execute: (input: TInput, ctx: ToolContext) => Promise<ToolResult<TOutput>>
  onAbort?: () => void                     // [扩展点] Ctrl+C 中断处理
  contextModifier?: (ctx: AgentContext) => AgentContext  // [扩展点] 修改下一轮上下文

  // 要素五：UI 渲染（全部为占位，未来按需实现）
  renderToolUseMessage?: (input: TInput) => React.ReactNode
  renderToolResultMessage?: (output: TOutput) => React.ReactNode
  renderCompactView?: (input: TInput, output: TOutput) => React.ReactNode
  renderDiffView?: (input: TInput, output: TOutput) => React.ReactNode
  renderErrorView?: (error: Error) => React.ReactNode
  renderInChat?: (input: TInput, output: TOutput) => React.ReactNode
}

// 工具执行器接口 -- MVP 用串行执行，未来支持并发分区
export interface ToolExecutor {
  execute(calls: ToolCall[], tools: Tool[], ctx: ExecutionContext):
    AsyncGenerator<ToolResultEvent>
}
// MVP: SerialToolExecutor（串行执行，简单可靠）
// 未来: StreamingToolExecutor（并发分区 + 状态机）
```

**占位接口**:
- `SubAgentRunner` -- 子智能体 / Fork 模式
- `Plugin` 生命周期接口 -- 插件系统
- `StreamingToolExecutor` -- 并发分区调度器

### 第四层：基础设施层

**(a) LLM 查询引擎** (核心)

```typescript
import OpenAI from 'openai'

class QueryEngine {
  private client: OpenAI
  constructor(config: { apiBase: string; apiKey: string; model: string }) {
    this.client = new OpenAI({ baseURL: config.apiBase, apiKey: config.apiKey })
  }
  async *streamChat(messages, tools, signal): AsyncGenerator<ContentBlock> {
    const stream = await this.client.chat.completions.create({
      model: this.model,
      messages,
      tools,     // OpenAI function calling 格式
      stream: true,
    })
    for await (const chunk of stream) { /* 解析并 yield */ }
  }
}
```

关键设计：将 `openai` SDK 作为唯一 LLM 依赖，所有模型差异收敛在 `providers.ts` 的配置层。切换模型只需改 `apiBase` + `model` 字段。

**扩展性设计 -- LLM 提供商抽象层**:

```typescript
// infrastructure/llm/types.ts -- 模型提供商抽象

export interface LLMProvider {
  name: string
  streamChat(req: ChatRequest, signal: AbortSignal): AsyncGenerator<ChatChunk>
  countTokens(messages: Message[]): Promise<number>
  // [扩展点] 按需增加模型能力声明:
  // supportsCaching?: boolean
  // supportsVision?: boolean
  // maxContextWindow?: number
  // maxOutputTokens?: number
}

// providers.ts -- 模型配置注册表
export interface ProviderConfig {
  apiBase: string
  apiKey: string
  model: string
  provider: 'openai-compatible'  // MVP 只支持 OpenAI 兼容格式
  // [扩展点] 未来新增原生 SDK provider:
  // | 'anthropic' | 'google-genai' | 'azure-openai'
}
```

切换模型只需改 `apiBase` + `model`。当某个模型的独有能力无法通过 OpenAI 兼容格式获取时，新增一个 `LLMProvider` 实现即可，不改动编排层和能力层。

**(b) 权限管线** MVP 实现两阶段：

```
阶段 1: validateInput（Zod schema 验证）→ 失败则拒绝
阶段 2: 用户确认（isReadOnly = true 的工具自动放行，否则弹出 Ink 确认框）
```

**扩展性设计 -- 四阶段管线完整接口**:

```typescript
// infrastructure/permissions/types.ts
export interface PermissionStage {
  name: string
  order: number
  check(req: PermissionRequest, ctx: PermissionContext):
    Promise<'allow' | 'deny' | 'ask' | 'passthrough'>
}
// MVP 注册 2 个 stage，接口支持动态注册更多 stage
// 未来可扩展: 规则匹配 → 分类器自动审批 → Hook 拦截 等
```

**(c) MCP 客户端** MVP 实现：

- stdio 传输（启动子进程运行 MCP 服务器）
- `tools/list` 发现工具
- `tools/call` 执行工具
- 配置文件格式兼容 Claude Code 的 `.claude/mcp.json`

**扩展性设计 -- MCP 传输抽象**:

```typescript
// infrastructure/mcp/types.ts
export interface MCPTransport {
  type: 'stdio' | 'sse' | 'websocket' | 'sdk'
  connect(): Promise<void>
  disconnect(): Promise<void>
  send(message: MCPMessage): Promise<MCPResponse>
}
// MVP: StdioTransport
// 未来按需增加: SSETransport / WebSocketTransport
```

**(d) 设置系统** MVP 实现两层：

- 用户级: `~/.my-agent/settings.json`
- 项目级: `./.my-agent/settings.json`

**扩展性设计 -- 多层配置接口**:

```typescript
// infrastructure/settings/types.ts
export interface ConfigSource {
  name: string
  priority: number  // 数值越大优先级越高
  load(): Promise<Partial<AgentConfig>>
}
// MVP: UserConfigSource(priority=2) + ProjectConfigSource(priority=3)
// 未来按需增加: PluginConfig / LocalConfig / FlagConfig / PolicyConfig
```

**(e) 占位接口（未来按需实现）**:

```typescript
// infrastructure/memory/types.ts -- 记忆系统接口
export interface MemoryStore {
  discover(cwd: string): Promise<MemoryEntry[]>
  inject(entries: MemoryEntry[], systemPrompt: string): string
  save(entry: MemoryEntry): Promise<void>
}

// infrastructure/hooks/types.ts -- 钩子系统接口
export interface HookRegistry {
  register(event: LifecycleEvent, hook: Hook): void
  emit(event: LifecycleEvent, ctx: HookContext): Promise<HookResult>
}
export type LifecycleEvent =
  | 'PreToolUse' | 'PostToolUse'
  | 'PreUserMessage' | 'PostUserMessage'
  | 'SessionStart' | 'SessionEnd'
  | 'PreCompact' | 'PostCompact'
  | 'Stop'
```

---

## 日志系统设计（全链路）

日志是 MVP 中最重要的基础设施之一，采用 pino 结构化 JSON 日志。

### 日志分类


| 分类         | 记录内容          | 典型字段                                                                                            |
| ---------- | ------------- | ----------------------------------------------------------------------------------------------- |
| `loop`     | 每个 turn 的状态转换 | turnId, transition, tokenUsage, duration                                                        |
| `llm`      | 所有模型交互        | turnId, model, promptTokens, completionTokens, latency, requestBody(debug), responseBody(debug) |
| `tool`     | 工具执行全过程       | turnId, toolName, input, output, duration, isError                                              |
| `decision` | 权限决策          | turnId, toolName, stage, decision, reason                                                       |
| `mcp`      | MCP 协议消息      | serverId, method, params, result                                                                |
| `skill`    | 技能加载和执行       | skillName, source, parseResult                                                                  |


### 日志实现

```typescript
import pino from 'pino'

const logger = pino({
  level: config.logLevel,
  transport: {
    targets: [
      { target: 'pino/file', options: { destination: '~/.my-agent/logs/agent.log' } },
      { target: 'pino-pretty', options: { destination: 1 } }  // 开发时 stdout 美化输出
    ]
  }
})

// 每个 turn 创建子 logger，自动附带 turnId
const turnLogger = logger.child({ turnId, category: 'loop' })
```

### 日志最佳实践

- 每条日志**必须包含** `turnId`（关联 ID），可以追踪单次 turn 的完整处理链路
- LLM 交互在 `debug` 级别记录完整的 request/response body，`info` 级别只记录 token 数和延迟
- 工具执行记录输入、输出、耗时和是否出错
- 权限决策记录每个阶段的判定结果和原因
- 日志文件按日期轮转，保留最近 7 天
- 所有日志为 JSON Lines 格式，便于用 `jq` 过滤分析

### 日志注入点（对应架构各层）

```
表现层:   用户输入/输出事件
编排层:   turn 开始/结束、状态转换、Continue/Terminal 决策
能力层:   工具执行前后、技能加载、MCP 工具调用
基础设施层: LLM API 请求/响应、权限判定、配置加载
```

---

## 实现顺序（渐进构建）

严格按依赖关系从底层到上层构建，每一步完成后可独立验证：

```
Phase 1: 基础骨架
  ├─ 1.1 项目脚手架
  │     npm init + 安装依赖（openai, zod, ink, react, commander, pino,
  │     @modelcontextprotocol/sdk, tsx, tsup, pino-pretty）
  │     tsconfig.json 配置（target: ES2022, module: Node16, jsx: react-jsx）
  │     package.json scripts:
  │       "dev": "tsx src/index.ts"        ← 开发（直接运行 TS）
  │       "build": "tsup src/index.ts"     ← 生产构建
  │       "start": "node dist/index.js"    ← 生产运行
  ├─ 1.2 全部扩展接口和核心类型定义（先写接口，后填实现）
  │     编排层: Message, ContentBlock, StreamEvent, AgentMode,
  │            Terminal, Continue, PreprocessStep
  │     能力层: Tool 五要素完整接口, ToolExecutor, SkillDef
  │     基础设施层: LLMProvider, PermissionStage, ConfigSource,
  │               MemoryStore, HookRegistry, MCPTransport, Renderer
  └─ 1.3 日志系统（pino 配置 + 6 个分类 + turnId 关联 ID + 日期轮转）

Phase 2: 基础设施层
  ├─ 2.1 设置系统（UserConfigSource + ProjectConfigSource）
  ├─ 2.2 LLM 查询引擎（OpenAICompatibleProvider + 流式 AsyncGenerator）
  └─ 2.3 权限管线（ValidateInputStage + UserConfirmStage）

Phase 3: 能力层
  ├─ 3.1 buildTool 工厂函数（fail-closed 默认值）+ 工具注册中心
  ├─ 3.2 三个内置工具（read_file, write_file, shell_exec）
  └─ 3.3 SerialToolExecutor（串行执行，未来替换为 StreamingToolExecutor）

Phase 4: 编排层
  ├─ 4.1 不可变状态存储（Zustand-like store）
  ├─ 4.2 AsyncGenerator 对话主循环（依赖注入、Ask/Agent 双模式、next_turn Continue）
  └─ 4.3 基础上下文管理（SnipPreprocessStep + token 计数）

Phase 5: 表现层
  ├─ 5.1 Commander.js CLI 入口
  ├─ 5.2 InkRenderer（StreamText + ToolCall + PermissionPrompt 组件）
  └─ 5.3 集成验证（手动对话测试完整链路）

Phase 6: 扩展能力
  ├─ 6.1 MCP 客户端（StdioTransport + 工具发现 + adapter 适配到 Tool 接口）
  ├─ 6.2 技能系统（SKILL.md 加载 + frontmatter 解析 + 斜杠命令注册）
  └─ 6.3 端到端测试 + README 文档
```

---

## MVP 完成后的扩展路线图

MVP 中每个占位接口对应未来的一个扩展点。迭代时根据实际需求选择优先级，吸收各家优秀 Agent 的设计中真正有价值的部分：

| 优先级 | 扩展项 | 对齐接口 | 解决的问题 |
|--------|-------|---------|-----------|
| P0 | 上下文多级压缩策略 | `PreprocessStep` | 长对话 token 溢出 |
| P0 | 权限管线完整实现 | `PermissionStage` | 精细化安全控制 |
| P1 | 记忆系统 | `MemoryStore` | 跨会话知识持久化 |
| P1 | 钩子系统 | `HookRegistry` | 生命周期扩展点 |
| P1 | 多层配置合并 | `ConfigSource` | 多环境配置管理 |
| P1 | 新增 LLM Provider | `LLMProvider` | 接入更多模型原生能力 |
| P2 | 子智能体 / Fork | `SubAgentRunner` | 复杂任务并行分解 |
| P2 | 并发工具执行器 | `ToolExecutor` | 工具调用性能优化 |
| P2 | MCP 更多传输方式 | `MCPTransport` | 远程工具服务接入 |
| P2 | 自定义交互模式 | `AgentMode` | 按场景定制 Agent 行为 |
| P3 | 多智能体编排 | `Coordinator` | 大规模任务协作 |
| P3 | 插件系统 | `Plugin` | 第三方生态扩展 |
| P3 | Web/IDE 渲染器 | `Renderer` | 多端交互支持 |

> **扩展时的操作方式**: 找到对应的占位接口，新增一个实现类，在配置中注册。核心循环和其他层无需改动。

