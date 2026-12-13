> 本文档为原仓库 [README.md](./README.md) 的中文使用说明（仅新增 `README_CN.md`，未修改原英文 `README.md`，避免后续同步上游产生冲突）。

# Superpowers（面向 AI 编程 Agent 的完整工程研发工作流）

**Superpowers** 是一套为 AI 编程助手设计的完整软件开发方法论，由一组可组合的 Agent Skills 和引导指令构成，让你的编程 Agent 在写代码前先对齐需求、做设计、拆计划、严格执行 TDD 并自动做代码审查。

---

## 它是如何工作的？

从你启动编程 Agent 的那一刻起，Superpowers 就会改变它“一上来就盲写代码”的习惯：

1. **先澄清意图，不盲动**：当 Agent 发现你要开发新功能时，会先退后一步通过提问理清你真正想做什么、为什么做，并分段展示设计方案便于你逐段审阅确认。
2. **输出可执行级实施计划**：设计确认后，Agent 会把任务拆解成极其清晰的步骤（包含精确文件路径和验证方法），强调真正的红/绿 TDD、YAGNI（不过度设计）和 DRY（消除重复）。
3. **Subagent 驱动自主开发**：你批准开干后，它会启动 *subagent-driven-development* 流程，按任务派发子代理实现、检查并评审每一步工作，让 Agent 能够长时间自主推进而不偏离原定计划。

所有技能均会自动按阶段触发，安装好之后直接像平时一样对话即可。

---

## 安装方式（按你使用的 AI 编程工具选择）

> 如果你同时使用多个 AI 编程工具，需要分别为每个工具单独安装。

### Antigravity（推荐）
```bash
# 从官方仓库安装
agy plugin install https://github.com/obra/superpowers

# 或从你自己的 Fork 仓库安装
agy plugin install https://github.com/qianyuFang-K/superpowers
```
Antigravity 会加载已安装技能的描述，`using-superpowers` 技能会在对话开始时引导模型启用整套流程。如需更新，重新运行同一命令即可。

### Claude Code
- **方式 A（官方插件市场）**：
  ```bash
  /plugin install superpowers@claude-plugins-official
  ```
- **方式 B（Superpowers 独立市场）**：
  ```bash
  /plugin marketplace add obra/superpowers-marketplace
  /plugin install superpowers@superpowers-marketplace
  ```

### Cursor
在 Cursor Agent 对话框中输入：
```text
/add-plugin superpowers
```
或在插件市场中搜索 `superpowers` 安装。

### Codex App / Codex CLI
- **Codex App**：点击左侧栏 **Plugins** → 在 Coding 分类找到 `Superpowers` → 点击 `+` 按提示安装。
- **Codex CLI**：运行 `/plugins` → 搜索 `superpowers` → 选择 `Install Plugin`。

### Gemini CLI
```bash
gemini extensions install https://github.com/obra/superpowers
# 后续更新：
gemini extensions update superpowers
```

### GitHub Copilot CLI
```bash
copilot plugin marketplace add obra/superpowers-marketplace
copilot plugin install superpowers@superpowers-marketplace
```

### 其他支持的工具速查
- **Devin CLI**：`devin plugins install obra/superpowers`（更新：`devin plugins update superpowers`）
- **Factory Droid**：`droid plugin marketplace add https://github.com/obra/superpowers` → `droid plugin install superpowers@superpowers`
- **Grok Build CLI**：`grok plugin install superpowers@xai-official --trust`（或在 TUI 运行 `/marketplace`）
- **Kimi Code**：`/plugins install https://github.com/obra/superpowers`（详见 [docs/README.kimi.md](./docs/README.kimi.md)）
- **OpenCode**：直接让 OpenCode 执行 `Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md`（详见 [docs/README.opencode.md](./docs/README.opencode.md)）
- **Pi**：`pi install git:github.com/obra/superpowers`
- **Qwen Code**：`qwen extensions install obra/superpowers`（更新：`qwen extensions update superpowers`）
- **Hermes Agent**：`hermes plugins install obra/superpowers --enable`（安装后重启会话）
- **Muse**：克隆后执行 `muse plugins install ./superpowers && muse plugins approve superpowers`

---

## 核心研发工作流（7 步闭环）

1. **`brainstorming`（需求与设计头脑风暴）**：动手前先激活，通过提问明确真实需求与目标，将理解回传给你确认，并产出设计文档。
2. **`writing-plans`（编写实施计划）**：设计通过后激活，将工程拆分为小粒度任务，每项明确给出文件路径与验证步骤。
3. **`using-git-worktrees`（隔离开发分支）**：开始执行前激活，在新分支创建隔离 worktree 工作区、初始化环境并确认测试基线通过。
4. **`subagent-driven-development` 或 `executing-plans`（按计划开发）**：可为每个任务派发独立子代理并在每步后做评审（最严谨），也可在当前会话顺序执行后统一做一次整分支评审（更省 Token）。
5. **`test-driven-development`（严格 TDD）**：开发阶段强制遵循 **RED → GREEN → REFACTOR**（先写失败测试 → 亲眼看到失败 → 写最少代码通过 → 重构提交；会删除先于测试写出的业务代码）。
6. **`requesting-code-review`（代码审查）**：在里程碑或合并前激活，对照计划逐项审查并按严重度分级报告，严重问题会阻止继续推进。
7. **`finishing-a-development-branch`（收尾与合并）**：全部任务完成后激活，核验测试结果，提供合并 / 提 PR / 保留等选项并清理 worktree。

> **重要特性**：Agent 在执行任何任务前都会自动检查是否有适用技能——这是一套**强制工作流**，而非可有可无的建议。

---

## 遇到异常如何排查？

如果某次会话中出现技能该触发没触发、不该触发却乱触发、Agent 忽略计划、重复干活或 Token 消耗异常，直接对你的编程 Agent 说：
> “figure out what went wrong with superpowers in this session”（或中文让它调用 **`diagnosing-superpowers`** 技能排查当前会话 / 指定会话 `<id>`）。

该技能会读取会话记录、给出逐行证据分析原因，必要时还可打包脱敏后的诊断包用于提 Issue。

---

## 内置技能库一览

- **测试类**
  - `test-driven-development`：红-绿-重构 TDD 循环（含 `writing-good-tests.md` 指南）
- **调试与验证类**
  - `systematic-debugging`：4 阶段根因定位流程（含根因追踪、纵深防御、条件等待技巧）
  - `verification-before-completion`：交付前实证检查，确保问题真的修好
  - `diagnosing-superpowers`：带证据诊断 Superpowers 会话异常
- **协作与研发流程类**
  - `brainstorming`：动手前澄清需求与设计
  - `writing-plans`：编写详细实施计划
  - `executing-plans`：单上下文顺次执行计划 + 最终统一审查
  - `subagent-driven-development`：子代理逐任务开发 + 规范符合度与代码质量审查
  - `dispatching-parallel-agents`：并发子代理协作流程
  - `requesting-code-review`：提交审查前检查清单
  - `receiving-code-review`：响应与落实审查意见
  - `using-git-worktrees`：用 Git Worktree 并行维护开发分支
  - `finishing-a-development-branch`：收尾、合并与 PR 决策流程
- **元技能类**
  - `writing-skills`：按最佳实践编写与测试新 Skill
  - `using-superpowers`：Superpowers 技能系统引导入口

---

## 核心理念

- **测试驱动开发（TDD）**：永远先写测试。
- **系统化胜过拍脑袋**：靠严谨流程而非猜测解决问题。
- **降低复杂度**：把简洁作为首要目标。
- **证据胜过口头宣称**：声明完成前必须拿出真实运行验证结果。

---

## 可选遥测关闭方式

`brainstorming` 的可选可视化伴侣（Visual Companion）默认加载 Prime Radiant 图标时会附带 Superpowers 版本号用于统计活跃版本（不包含你的项目、提示词或代码细节）。如需完全关闭，设置以下任一环境变量为真值即可：
- `SUPERPOWERS_DISABLE_TELEMETRY=1`
- 同时兼容 Claude Code 的 `DISABLE_TELEMETRY` 与 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`

---

## 社区与许可

- 社区 Discord：[加入讨论](https://discord.gg/35wsABTejz) | 问题反馈：[GitHub Issues](https://github.com/obra/superpowers/issues)
- 许可证：MIT License（详见 [LICENSE](./LICENSE)）
