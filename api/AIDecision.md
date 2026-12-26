# AIDecision

AI 决策数据，位于 `FunGame.Core.Model.Framework`。由 `AIController.DecideAIAction()` 返回，描述 AI 角色的完整行动方案。

## 属性

| 属性 | 类型 | 说明 |
|---|---|---|
| `ActionType` | `CharacterActionType` | 决策的行动类型（默认 `EndTurn`） |
| `TargetMoveGrid` | `Grid?` | 目标移动格子 |
| `SkillToUse` | `ISkill?` | 要使用的技能 |
| `ItemToUse` | `Item?` | 要使用的物品 |
| `Targets` | `List<Character>` | 目标角色列表 |
| `TargetGrids` | `List<Grid>` | 目标格子列表（非指向性技能） |
| `CastCenter` | `Grid?` | 非指向性技能选择中心或方向参考格，与实际影响格 `TargetGrids` 区分 |
| `RequiresValidation` | `bool` | 执行前需要重验目标、资源与位置；策略及新规划器的输出启用此标记 |
| `RuleId` | `string?` | 命中的规则 ID，用于本次尝试失效后的跳过与诊断 |
| `Score` | `double` | 决策评分 |
| `ProbabilityWeight` | `double` | 概率权重 |
| `IsPureMove` | `bool` | 是否纯移动行动 |
| `HasCandidate` | `bool` | AI 是否评估出了可行行动；false 表示只有 EndTurn 占位，宿主应回退到事件与概率决策 |

## 协同决策

`AIController.SelectChainAction(Character actor)` 返回首个有效申请的 `Guid?`，没有申请时返回 null。每次正常行动决策前，队列调度连续同队区间内符合资格的 AI 协作方，使用该协作方自己的预算、敌我列表和策略评估原地动作。已有有效申请保持，不为协作移动。

申请在 `DecideActionEvent` 前准备，与回合角色是否由 AI 控制无关；手动协作方不被 AI 代选。手动回合由玩家主动选择并确认申请。宿主 `DecideActionEvent` 优先，AI 回合未指定动作时依次尝试协同确认、自身 AI 行动与概率回退。接入见 [协同行动](../dev/chain-action.md)。

## 模式与策略

角色策略先求值，未命中后回退到默认 AI；默认 `Legacy`，可切换 `Deterministic` 或 `WeightedNearBest`。下面的随机评分与候选并行说明针对 Legacy；新模式使用有界目标驱动规划，规则与新模式均在单次决策内串行评估。

配置、语义估值和预算见 [AI 规划](../dev/ai-planning.md)，完整调用签名见 [AIController](./AIController.md#决策入口)。

## 确定性

AI 决策完全由 `GamingQueue.Seed` 驱动，同种子 + 同局面下决策序列可复现：

- 队列与 AI 的随机源统一为 SplitMix64（`SplitMix64Random`）；每个候选移动格使用独立的派生随机源，由 `Seed` + 决策评估序号 + 格子标识（FNV 哈希）派生，结果不依赖并行任务的调度顺序
- 候选决策同分时按固定次级排序决胜：Legacy 依次比较行动类型、移动格、技能、物品、目标数、目标入场序号序列、目标格序列与施法中心；规划路径目标排序优先 `QueueEntryOrder`，再以 `Guid` 兜底（`ConcurrentBag` 枚举顺序不确定，必须显式 tie-break）
- 目标选择的随机排序以角色稳定入场序号 `QueueEntryOrder` 为主序，再按角色 `Guid` 兜底，保证结果确定
- 角色进入对局时的 `Guid` 同样由 `Seed` 与分配序号派生，运行期新角色首次进入地图/队列时自动绑定，详见 [GamingQueue - 角色身份与稳定入场序号](./GamingQueue.md#角色身份与稳定入场序号)

配合 [RoundRecord.Seed](./RoundRecord.md#回合信息) 的逐回合持久化，可用同一份种子复现整局（含 AI 行为）。

## 使用示例

```csharp
// AIController 决策（AIController 在 FunGame.Core.Controller 命名空间）
// map 可空（支持非战棋模式）；startGrid 可空
AIDecision decision = aiController.DecideAIAction(
    character, dp, startGrid, allPossibleMoveGrids, skills, items, ...);

// AI 决策顺序（GamingQueue 内部）：模组 DecideActionEvent 优先 → AI 控制器 → 概率决策
// 仅当 decision.HasCandidate 时才采纳 AI 结果

if (decision.ActionType == CharacterActionType.Move)
{
    // 执行移动
    map.CharacterMove(character, startGrid, decision.TargetMoveGrid);
}
```

## 关联

- AI 控制器 → [GamingQueue API](./GamingQueue.md)
- AI 决策事件 → [GamingQueue 事件模式](../dev/events-overview.md)
