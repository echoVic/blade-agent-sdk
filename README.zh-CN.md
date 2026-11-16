# Blade Agent SDK

[English](./README.md)

同时面向本地 Node.js 进程与 Node.js 服务端的 Session-first TypeScript Agent SDK。一套 API 覆盖多轮会话、流式工具执行、MCP、子 Agent、Skills、权限、Hooks、沙箱策略、结构化输出和可观测性。

## 环境要求

- Node.js 22.14.0 或更高版本
- ESM 项目或支持 ESM 的构建工具；本包仅提供 ESM，不支持 CommonJS `require()`。

## 快速开始

```bash
npm install @blade-ai/agent-sdk
```

创建 `agent.mjs`：

```js
import { createAgent } from '@blade-ai/agent-sdk';

const agent = await createAgent({
  model: 'gpt-4o-mini',
  apiKey: process.env.OPENAI_API_KEY,
  filesystem: { roots: [process.cwd()], cwd: process.cwd() },
});

const response = await agent.send(
  'Read package.json and summarize this project in three bullets',
);

for await (const chunk of response.textStream()) process.stdout.write(chunk);

await agent.close();
```

```bash
OPENAI_API_KEY=your-key node agent.mjs
```

`createAgent()` 默认使用 OpenAI，换 Provider 时设置 `provider` 和 `baseUrl`。传入 `filesystem` 会自动选择 local 运行配置，不传则使用 server；也可以显式指定 `profile: 'local' | 'server'`。常用选项放在顶层，基础设施和策略选项放在 `advanced` 下（`permission`、`tokenBudget`、`skills`、`hooks`）。

每次 `send()` 返回一个 `AgentResponse`：`text()` 取完整文本，`textStream()` 取增量，`on(type, listener)` 订阅指定事件，`stream()` 拿到全部类型化事件。几种视图共享同一次执行，可以重放另一个视图已经看到的事件。

## 项目脚手架

```bash
npm exec --yes --package=@blade-ai/agent-sdk@latest -- create-blade-agent my-agent --preset local --verify
npm exec --yes --package=@blade-ai/agent-sdk@latest -- create-blade-agent my-agent --preset web
npm exec --yes --package=@blade-ai/agent-sdk@latest -- create-blade-agent my-agent --preset production --verify
```

`local` 不需要 PostgreSQL 或 Docker；`web` 增加 Browser + AgentServer 应用，会话在 `.blade/` 下重启后仍在；`production` 则包含 PostgreSQL、Worker、Docker、审批与恢复的完整拓扑。加 `--no-start` 不自动打开浏览器，加 `--skip-install` 只写文件。

## 核心能力

- **会话**：`createAgent()` facade，以及底层的 `createSession()`、`resumeSession()`、`forkSession()` 和 `prompt()`。
- **转向与恢复**：持久化的 `now`、`next`、`later` 输入，支持取消；带 fencing 的执行租约、worker handoff 和可重连的 cursor。
- **流式事件**：17 种类型化事件，覆盖轮次、内容、思维、工具、usage、转向、结果和错误。
- **Provider 与工具**：OpenAI、Anthropic、Azure OpenAI、Gemini、DeepSeek 和 OpenAI-compatible API；async 工具、TypeBox schema、MCP 工具、按能力分组的内置工具和 `blade-tool-*` 包约定。
- **扩展与协作**：洋葱式模型 / 工具 middleware、声明式插件、前台和后台子 Agent、任务工具与项目级 Skills。
- **安全与运行时**：有界的模型、工具和 hook 执行，权限模式、策略回调、路径检查、可选 OS 沙箱，以及 workspace、结构化输出、崩溃安全的本地记录、上下文压缩、token 预算和 trace。

## 权限与 Hooks

```ts
const agent = await createAgent({
  model: 'gpt-4o-mini',
  apiKey,
  advanced: {
    permission: async (request) =>
      request.kind === 'readonly' ? 'allow' : 'ask',
    hooks: {
      PreToolUse: [
        async (event) => ({ action: 'continue' }),
      ],
    },
  },
});
```

`advanced.hooks` 是进程内的 TypeScript 回调，覆盖 8 个 Session hook 事件；底层集成仍可使用 `permissionMode` 和 `permissionHandler`。

## 包入口

```ts
import { createAgent, defineTool } from '@blade-ai/agent-sdk';
import { AgentClient } from '@blade-ai/agent-sdk/browser';
import { createSession, createServerSession } from '@blade-ai/agent-sdk/advanced';
```

根入口导出 `createAgent`、`defineTool`、middleware 和公共类型；`/browser` 是浏览器可用的客户端与协议契约；`/advanced` 放底层 local / server Session；`/server/infra` 放服务端和 worker 运行时；`/server/postgres` 是可选的 PostgreSQL 适配器。

## 文档

- [中文文档](./docs/index.md) · [English documentation](./docs/en/index.md)
- [Middleware 与插件](./docs/middleware.md)
- [Server Runtime](./docs/server-runtime.md) · [Worker Runtime](./docs/worker-runtime.md)
- [可运行 Golden Paths](./examples/README.md) · [Runtime 基准](./docs/runtime-benchmarks.md)
- [中文更新日志](./CHANGELOG.zh-CN.md) · [Changelog](./CHANGELOG.md)

## 仓库开发

```bash
pnpm install
pnpm run lint
pnpm run type-check
pnpm run test
pnpm run build
pnpm run docs:build
```

## 发布流程

版本号来自 Git tag，不来自提交类型。每个可发布的改动都要在 `.changes/` 下加一个双语 JSON 片段，由 `pnpm run changelog:check` 校验。在 `main` 上打 tag 并推送后，发布工作流会把版本写进 `package.json`、检查包和文档、带 provenance 发布到 npm、记录 changelog 并创建 GitHub Release。更多约定见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 许可证

[MIT](./LICENSE)
