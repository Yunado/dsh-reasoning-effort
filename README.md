# DSH reasoning effort / thinking budget patch 包

把 Yunado 的 DSH 本地改动（reasoning effort 全链）快速套到你自己的 `deepseek-harness` checkout 上。

## 基础版本

- 补丁基于 `dd6322d604`（**0.1.2-alpha.3**，tag `dsh-v0.1.2-alpha.3`，master 线）。
- 你就在这个 commit 上：直接 `git apply`。在别的 commit 上：`git apply --3way`（冲突手工解）。
- 旧 rc.2（`b150a551`）版 = 0002/0003/0004 三个包，仍在本仓 git 历史里（commit `e9a413b`）。
- 环境：Node `^22.19 || >=24`、pnpm。

## 使用方法

```sh
git status          # 确认工作区干净（或先 stash）
git apply 0001-reasoning-effort-0.1.2.diff
pnpm install        # 必须：带 pnpm patchfile（pi-ai 0.84.2）
pnpm run build
pnpm dsh web        # 起 Web UI，默认 http://127.0.0.1:3080
```

## 0001 包内容（13 文件，基线 0.1.2-alpha.1）

per-effort thinking budget 端到端 + 逐轮 thinking 显示 + web fetch 开关，一个包打齐：

1. yaml `thinkingBudgets` 解锁 xhigh / max 两档（`llm-pi-ai/config.ts`）
2. adapter 暴露每个 effort 的 `budgetTokens`（`llm-pi-ai/adapter.ts`）
3. dsh-llm 服务层校验 + 透传 `budgetTokens`（`llm/index.ts` + `llm/types.ts`——原先丢字段的就是这一跳：
   类型/zod/客户端各层都有，唯独服务层漏传，编译单测均不报错）
4. GUI `ModelSelect.tsx` + 测试：0.1.2 上游类型已把 budgetTokens 从 UI 面砍掉，本包沿用裸名显示
   （trigger/一级行/展开列表均只显示 effort 名，无 (tokens) 后缀）；功能透传不受显示影响
5. `llm-pi-ai/stream.ts` 1 行：mapUsage 透传 `reasoningTokens` → GUI 逐轮 thinking tokens 显示
6. pi-ai **0.84.2** patchfile（`patches/` + pnpm-workspace + pnpm-lock，`pnpm install` 生效，3 hunk）：
   - qwen 方言分支：NInfer 顶层 `reasoning_effort` / llama.cpp `chat_template_kwargs`
   - 选中档软 effort 经 `thinkingLevelMap` 转发，硬 budget 以顶层 `reasoning_budget_tokens` 转发
     llama.cpp（per-request 覆盖 CLI `--reasoning-budget`；耗尽强制 end-think 收尾，本轮必有真实进展）
   - else 分支（上游 issue #1198）reasoning content 透传
   - `ReasoningEffort` 类型补 xhigh/max
7. `cordis.patch.yml` web fetch opt-in（匿名 HTTP(S) provider，无 key，+8 行；部署级开关，
   不要 web fetch 就跳过这一段）
8. THIRD_PARTY_NOTICES 登记 pi-ai patchfile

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

注意：patchfile 针对 pi-ai **0.84.2**（0.1.2 自带版本）。你的 pi-ai 版本不同的话，
patchfile 与 lock hunk 需要重做（`pnpm patch @earendil-works/pi-ai`）。

## llama-reasoning-usage.diff（伴侣，可选）

llama.cpp 服务端 7 文件 +27：reasoning budget 倒计时（consumed = budget − remaining）、
sampler 访问器、结果结构体 `n_reasoning_tokens` 字段、`usage_json_oaicompat` 输出
`completion_tokens_details.reasoning_tokens`。只在「本地 llama.cpp + Qwen thinking 模型」
且想要第 5 条（逐轮 thinking 显示）数字时需要。API 模型 provider 返回该字段即显示。

## 验证

```sh
pnpm vitest run packages/llm/llm/tests/service.spec.ts \
  packages/client/ui-model-selection/tests/model-select.client.spec.tsx
```

本 diff 即 Yunado 已验证合并树（0.1.2-alpha.3 + 本地改动）的内容：定向
46 文件 / 1106 测试全绿（含 compaction 全 spec、llm service、model-select、
llm-pi-ai adapter）；干净基线 `dd6322d604` worktree `git apply --check` 13/13
通过已复核。

行为级验证（本地 llama.cpp）：server 控制台可见逐轮 budget 消耗；budget 耗尽时
日志出现强制 end-think，且该轮以真实答案/工具调用收尾而非 max-tokens 截断。

## 相关包 / 上游

- compaction 修复（本地模型长上下文）在 **`dsh-compaction-fix`** 仓（同一旧基线，后续一并挪 0.1.2）。
- 上游仓（deepseek-harness）已关闭 PR（404），分享走 Discussion；0.1.2 合并前本包与上游
  compaction 改动（region.ts）零文件交集。
- repo AGENTS.md 要点：非平凡改动同一 PR 必须带 Agent Note（`.agents/notes/`）；
  model-visible 行为变更需要 keyless snapshot 测试；PR 标签一个 `kind/*` + 相关 `area/*`；
  commit/push 由人操作（agent 未经逐次批准不得 push）。

## 清单

| 文件 | 大小 | 内容 |
|---|---|---|
| 0001-reasoning-effort-0.1.2.diff | 16.6KB | reasoning effort 全链（13 文件，基线 0.1.2-alpha.1） |
| llama-reasoning-usage.diff | 4.8KB | llama.cpp 服务端伴侣补丁（7 文件 +27） |
