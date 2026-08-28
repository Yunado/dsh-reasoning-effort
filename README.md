# DSH 本地改动 patch 包

把 Yunado 的 DSH 本地改动快速套到你自己的 `deepseek-harness` checkout 上，便于直接使用和继续改进/上游。

## 基础版本

- 补丁基于 `b150a551b8`（0.1.1-rc.2，2026-08-21）。
- 你就在这个 commit 上：直接 `git apply`。在别的 commit 上：`git apply --3way`（冲突手工解）。
- 环境：Node `^22.19 || >=24`、pnpm。

## 使用方法

```sh
git status          # 确认工作区干净（或先 stash）
git apply 0001-compaction-summary-fix.diff
git apply 0002-thinking-budget-chain.diff
git apply 0003-reasoning-usage-passthrough.diff
git apply 0004-web-fetch-optin.diff     # 可选：web fetch 部署开关
pnpm install        # 必须：0002 带 pnpm patchfile（pi-ai 0.82.1）
pnpm run build
pnpm dsh web        # 起 Web UI，默认 http://127.0.0.1:3080
```

## 每个 patch 是什么

### 0001 compaction 修复（8 文件，compaction-basic）

问题：长会话压缩（compaction）时，摘要请求与 thinking 共用 maxTokens 帽（默认 8192），
长会话 thinking 吃满帽 → `finish=max-tokens` → 压缩失败（"truncated at the token cap"）。

修复：摘要请求 `reasoningEffort=off` + `prepareMessagesForSummary`（剥图片、只留近 5 轮
reasoning、tool 结果截 2000 字）——砍输入 + 关 thinking，不收紧帽。

上游状态：内容与 PR `deepseek-ai/deepseek-harness#3465` 一致（Yunado/deepseek-harness
分支 `fix/compaction-local-model`，本 patch 与其仅差 git 头 6 字节）。想上游就从那个
PR 接手迭代。

### 0002 thinking budget 全链（13 文件，核心）

per-effort thinking budget 端到端：

1. yaml `thinkingBudgets` 解锁 xhigh / max 两档（`llm-pi-ai/config.ts`；low/medium/high 原有）
2. adapter 暴露每个 effort 的 `budgetTokens`（`llm-pi-ai/adapter.ts`）
3. dsh-llm 服务层校验 + 透传 `budgetTokens`（`llm/index.ts` —— 原先丢字段的就是这一跳：
   类型/apiproxy/zod/客户端四层都有，唯独服务层漏传，编译单测均不报错）
4. wire schema + catalog（`apiproxy` sessions.schema.ts / sessions.ts / api-proxy.ts）
5. GUI：reasoning 等级展开列表显示 `Medium (8192)`（trigger 与一级行只显示名称，
   `ModelSelect.tsx` + 新测试用例）
6. pi-ai 0.82.1 patchfile（`patches/` + pnpm-workspace + pnpm-lock，`pnpm install` 生效）：
   - 选中档的软 `reasoning_effort` 经 `chat_template_kwargs` 转发（过 `thinkingLevelMap`，
     xhigh 等档位原样送达 Qwen 模板的分级 steering 指令）
   - 选中档的硬 budget 以顶层 `reasoning_budget_tokens` 转发 llama.cpp（per-request 值
     覆盖 CLI `--reasoning-budget`；耗尽时 server 强制 end-think 收尾，本轮必有真实进展）
   - `enable_thinking` 改走 `chat_template_kwargs`（该 llama.cpp build 忽略顶层字段）
     → GUI "off" 真的关 thinking

yaml 示例（Yunado 生产实跑配置，3 档）：

```yaml
llm-pi-ai:
  providers:
    your-provider:
      reasoning: medium
      thinkingBudgets:
        low: 4096
        medium: 8192
        xhigh: 16384
```

注意：0002 的 patchfile 针对 pi-ai **0.82.1**。你的 pi-ai 版本不同的话，patchfile 与
lock hunk 需要重做（`pnpm patch @earendil-works/pi-ai`）。

### 0003 逐轮 thinking token 显示（1 文件，1 行）

`llm-pi-ai/stream.ts` mapUsage 透传 `reasoningTokens` → GUI 能显示逐轮 thinking tokens。

前提：API 返回 `completion_tokens_details.reasoning_tokens`（OpenAI-compat usage）。
本地 llama.cpp：把 `llama-reasoning-usage.diff` 套到 llama.cpp 构建树重编译（见下）。
API 模型：provider 返回该字段才显示。

### 0004 web fetch 开关（1 文件，+11 行）

`cordis.patch.yml` 启用 web fetch 工具（匿名 HTTP(S) provider，无 key）。部署级开关、
非代码改动——要 web fetch 就 apply，不要就跳。

### llama-reasoning-usage.diff（伴侣，可选）

llama.cpp 服务端 7 文件 +27：reasoning budget 倒计时（consumed = budget − remaining）、
sampler 访问器、结果结构体 `n_reasoning_tokens` 字段、`usage_json_oaicompat` 输出
`completion_tokens_details.reasoning_tokens`。只在「本地 llama.cpp + Qwen thinking 模型」
且想要 0003 显示数字时需要。

## 验证

```sh
# 三个测试文件：service.spec 87/87（含 2 条新 budget 断言）、
# model-select 含新增"budget 显示"用例、compaction 包 131/131
pnpm vitest run packages/llm/llm/tests/service.spec.ts \
  packages/client/ui-model-selection/tests/model-select.client.spec.tsx \
  packages/compaction/compaction-basic

# 或全量单测
pnpm run test
```

行为级验证（本地 llama.cpp）：server 控制台可见逐轮 budget 消耗；budget 耗尽时
日志出现强制 end-think，且该轮以真实答案/工具调用收尾而非 max-tokens 截断。

## 改进 / 上游（repo AGENTS.md 要点）

- 非平凡改动同一 PR 必须带 Agent Note（`.agents/notes/`）；model-visible 行为变更需要
  keyless snapshot 测试（真实 runnable example 回放，package 单测不能替代）
- PR 标签：一个 `kind/*` + 全部相关 `area/*`
- commit/push 由人操作（repo 规矩：agent 未经逐次批准不得 push）
- 建议顺序：0001 已有 PR #3465 → 先接手迭代；0002 最重（跨四层 + patchfile），上游可拆
  "服务层透传"与"pi-ai qwen 转发"两块；0003 一行，顺手搭车
- 上游 0002 前建议先在 pi-ai 上游提 `thinkingBudgets` xhigh/max + 透传，消掉 patchfile

## 清单

| 文件 | 大小 | 内容 |
|---|---|---|
| 0001-compaction-summary-fix.diff | 50.5KB | compaction 修复（= PR #3465） |
| 0002-thinking-budget-chain.diff | 15.8KB | thinking budget 全链（13 文件） |
| 0003-reasoning-usage-passthrough.diff | 584B | reasoningTokens 透传（1 行） |
| 0004-web-fetch-optin.diff | 1KB | web fetch 部署开关（+11 行） |
| llama-reasoning-usage.diff | 4.8KB | llama.cpp 服务端伴侣补丁（7 文件 +27） |
