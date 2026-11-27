# OpenSpec 场景化工作流

本文按常见工作场景说明 OpenSpec 工作流的选择方式。先判断当前工作处于需求探索、
方案调整、实现、验证还是代码回写阶段，再沿流程图选择对应路径。图中的步骤越多，
通常意味着需要补充或更新的制品越多，整体工作量也越大。

本文用阶段名（`explore` / `propose` / `apply` 等）描述流程；Cursor 与 Codex 均从
`.agents/skills/` 发现唯一一份 `$openspec-*` skills，不再维护 Cursor command。
图中的 `from-code` 也是 Cursor / Codex 共用的
`openspec-update-change-from-code` Agent Skill，唯一源位于 `.agents/skills/`。

## 各个场景工作量

下图展示七类场景的推荐路径。其中 `explore` 用于澄清问题，`propose` 用于建立
change，`update` 用于调整已有规划，`apply` 用于实施任务，`verify` 用于核验实现，
`archive` 用于结束 change，`sync` 用于在不归档的情况下将 delta specs 合并到
main specs。手动执行 `sync` 是可选步骤；若归档前尚未同步，`archive` 会提示先同步
delta specs，再完成归档。图中的 `from-code` 是 skill
`openspec-update-change-from-code` 的简称，用于从代码回写已有 active change，
或在没有 active change 且只有一份对应 main spec 时回写该 spec；目标有歧义时先请用户选择。

```mermaid
flowchart TD
    Start{当前场景}

    Start -->|1. 新需求，需要先探索| Explore[explore]
    Explore --> Propose[propose]

    Start -->|2. 已有方案，需要更新| ProposeUpdate[propose<br/>待更新]
    ProposeUpdate --> Update[update]

    Start -->|3. 实施中发现偏差| ApplyDrift[apply<br/>发现偏差]
    ApplyDrift --> Update

    Start -->|4. 验证中发现问题| VerifyFailed[verify<br/>发现问题]
    VerifyFailed --> ProblemType{问题类型}
    ProblemType -->|实现缺陷| Apply
    ProblemType -->|规划错误或制品矛盾| Update
    ProblemType -->|验证证据不足| AddEvidence[补充验证检查]
    AddEvidence --> Verify

    Start -->|5 / 6 / 7. 已有代码| ActiveChange{是否存在对应的<br/>active change?}
    ActiveChange -->|是：场景 5| FromCode[from-code<br/>回写 change]
    FromCode --> Verify
    ActiveChange -->|否| HasSpec{是否存在对应的<br/>main spec?}
    HasSpec -->|是：场景 6| FromCodeSpec[from-code<br/>回写 spec]
    HasSpec -->|否：场景 7| ProposeFromCode[propose<br/>基于代码事实]
    FromCodeSpec --> SpecDone([main spec 已按代码回写])
    Start -->|独立同步 delta specs，不归档| Sync[sync]
    Sync --> Synced([main specs 已同步<br/>change 保持 active])

    Propose --> Apply[apply]
    ProposeFromCode --> Apply
    Update --> Apply
    Apply --> Verify[verify]
    Verify -->|通过后建议归档| Archive[archive]
    Archive --> SyncCheck{delta specs<br/>是否已同步?}
    SyncCheck -->|否：archive 提示同步| ArchiveSync[归档前同步<br/>delta specs]
    SyncCheck -->|是| Done([change 已结束])
    ArchiveSync --> Done
```

## 场景说明

### 场景 1：新需求，需要先探索

当需求目标、范围或实现方向尚不明确时，先通过 `explore` 梳理问题、约束和可选方案。
OpenSpec 2.2.0 的官方 `explore` 会在提出事实性问题前只读检查相关 OpenSpec 制品、
源码、测试、文档与配置，并通过 `openspec list --specs` 盘点持久能力、先读筛选概览再
完整读取相关规范及场景；它按决策依赖一次聚焦一个问题，开放式讨论不强制变成访谈或产物。
结论明确后使用 `propose` 建立 change，再依次完成实现与验证。
官方 `propose` 会先以 `openspec context --json` 解析权威根；若没有 OpenSpec 根则停止并
等待用户明确请求初始化。解析成功后，它在探索与规划前读取配置中的项目 `context`，并按需
只读检查实现、测试、配置与文档，以实际发现确定 scope、approach 和 tasks；若规划根与代码
项目分离或源码不可用，应明确目标或说明限制，而不是留下泛化的“探索代码库”实施任务。
推荐路径：`explore → propose → apply → verify → archive`。

该场景步骤最多，但能在实施前消除关键歧义，适合影响范围较大、存在多种实现方案，
或需要先确认边界的新需求。

### 场景 2：已有方案，需要更新

当 change 已经建立，但 proposal、specs、design、tasks 或 verification 与最新决策
不一致时，使用 `update` 更新规划，再继续实施和验证。

推荐路径：`propose（待更新）→ update → apply → verify → archive`。

更新时应说明变化原因及受影响的制品，确保任务、设计和验证计划仍然相互一致。

### 场景 3：实施中发现偏差

在 `apply` 过程中，如果发现原方案遗漏边界、任务拆分不合理或实现约束发生变化，
应暂停实施并通过 `update` 回写规划，然后基于更新后的 change 继续工作。

推荐路径：`apply（发现偏差）→ update → apply → verify → archive`。

如果偏差来自实现缺陷，应直接修复代码；只有确认规划本身需要变化时，才更新 change，
避免为了迁就错误实现而修改规格。

### 场景 4：验证中发现问题

在 `verify` 阶段发现问题时，应先判断问题类型，再选择处理路径：

- 实现不满足需求：若修复安全、在当前 change 范围内且无需用户决策，由当前 Agent
  直接修复并复验；否则返回 `apply` 修复实现，再重新验证。
- 规划错误或制品之间存在矛盾：使用 `update` 修正规划，再通过 `apply` 完成必要
  修改并重新验证。
- 验证证据不足：补充并执行缺失的检查，再重新验证；不要仅为补证据而修改规划。

重新验证时应覆盖受影响的需求与场景，并保留失败原因、处理结果和剩余风险。

### 场景 5：已有代码，且存在 active change

当代码已经发生变化，同时存在对应的 active change 时，使用
`openspec-update-change-from-code` skill 比较代码事实与现有制品，将确认需要保留的实现回写
到 change，再执行验证。

推荐路径：`openspec-update-change-from-code → verify → archive`。

该路径适用于“实现领先于规划”的情况，不用于把缺陷合理化。若代码行为不正确，
仍应修复代码，而不是将错误行为写入 change。

### 场景 6：已有代码，无 active change，但存在对应 main spec

当代码已经发生变化，没有可更新的 active change，但 `openspec list --specs`
中已有与实现明确对应的 main spec 时，使用 `openspec-update-change-from-code`
直接把确认需要保留的行为回写到该 spec。不要新建空 change，也不要创建缺失的
capability 或 `spec.md`。

推荐路径：`openspec-update-change-from-code`（回写已有 spec）。

该路径只修改已存在的 main spec，不走官方 `$openspec-sync`（sync 是把 change 内
delta specs 合并到 main specs）。不要把错误实现写进规范：代码行为不正确时应
先修代码。若实现引入了新能力、删除了能力，或无法唯一匹配现有 spec，应请用户
选择要回写的已有 spec，或改走场景 7；不要在 from-code 中创建规范，也不要在
未询问时一次回写多份 spec。

### 场景 7：已有代码，无 active change，也无对应 spec

当代码已经存在，却没有可更新的 active change，也没有可匹配的现有 main spec
时，应直接基于可确认的代码事实使用 `propose` 建立完整 change，记录目标、范围
和验证方式，再通过 `apply` 补齐任务或调整实现，最后执行验证。不要先建立空
change 再调用 `openspec-update-change-from-code`：该 skill 只更新已有 change 制品或
已有 main spec，不负责创建缺失制品。
推荐路径：`propose（基于代码事实）→ apply → verify → archive`。

新建 change 时应以可确认的代码事实为依据，同时区分“当前已经实现的行为”和
“仍需完成的工作”，避免把现状直接当作正确需求。

## 独立旁路：同步 delta specs

需要将 active change 内的 delta specs 合并到 main specs、但暂不归档时，可独立使用
官方 `$openspec-sync`。该命令只同步规格，不会结束 change。手动执行 sync 是可选步骤；
若直接运行 `$openspec-archive`，archive 会在发现 delta specs 尚未同步时提示先同步，
然后再完成归档。是否需要先执行 `verify`，以及后续何时归档，遵循目标项目当前官方
生成物。
安装 V2 门禁后，sync 只复核验证状态为通过且阻塞项为无，不重复实现验证。

## 使用原则

- 不确定需求或方案时先 `explore`，不要在关键问题未澄清时直接实施。
- 已有 active change 时优先更新该 change，避免为同一工作重复建立规划。
- 实现或验证阶段发现规划偏差时，通过 `update` 保持制品与最新决策一致。
- `openspec-update-change-from-code` 按已确认的代码事实回写：有唯一对应的 active
  change 时只改该 change；没有 change 且只有一份对应 main spec 时只改该 spec。
  归档 change、change 与 spec 冲突、或多份 spec 都能对上时，先请用户选择，不要
  自动执行。不能建立 change、不能创建缺失 spec，也不能替代缺陷修复。
- 编写 delta spec 时，新增能力按持久系统行为命名，一次只写一个文件。新需求说明
  （`### Requirement:` 到第一个场景之间）不超过 500 个字符，否则 `--strict` 失败；
  MODIFIED 不得仅为满足长度改写既有块。
- 编写 `tasks.md` 时，每项任务必须在 `- [ ]` 说明中写明如何验证完成。
  复选框只含 `x`（大小写与空格不限）算完成；`- [~]`、`- [-]`、空 `- []` 和无复选框的行不算完成。
  每个任务组必须落地本组工作所要求的测试和文档，不要把它们集中到最后一组；
  最后一组只做集成检查。归档及必须以已归档为前提的步骤写成 `## Workflow follow-up`
  普通项目符号，不进入被跟踪任务。
- 定位或修改主规范时：有 change 则使用 `openspec instructions apply --change "<name>" --json`
  或 `openspec status --change "<name>" --json` 中的 `planningHome.root`；无 change 的
  spec 回写使用 `openspec list --specs --json` 或 `openspec context --json` 的
  `root.path`。路径为 `<root>/openspec/specs/<capability-path>/spec.md`，不要假设仓库相对路径。
- 实现完成后建议核验。安装 `AI_TOOLS_VERIFY_GATE_V2` 后，apply 与单独
  `$openspec-verify` 均由当前 Agent 串行执行，并通过 Verify 门禁与
  结构化验证结论约束 sync/archive。未安装增强规则时，
  `verify`、`sync`、`archive` 的具体条件与行为
  遵循目标项目当前 OpenSpec 官方生成物（2.2.0 官方 verify 仅为会话记分卡，官方
  archive 允许确认绕过；写入主规范前若归档目标已存在则停止）。
