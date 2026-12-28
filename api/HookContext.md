# HookContext 参数上下文族

统一参数上下文基类，位于 `FunGame.Core.Model.EffectContext`。

特效钩子与 GamingQueue 的上下文事件在管线节点接收上下文，同一实例依次流经事件、技能分发与特效钩子。`SelectChainActionEvent` 使用 `(Character, IReadOnlyList<ChainActionRequest>)` 两个参数，其他事件的具体类型见[事件模式](../dev/events-overview.md)。

## 基类 HookContext

```csharp
public class HookContext(IGamingQueue? queue, Character? trigger)
```

| 属性 | 类型 | 说明 |
|---|---|---|
| `Queue` | `IGamingQueue?` | 当前的行动顺序表实例；局外场景（如局外对目标触发技能效果）为 `null`（只读） |
| `Trigger` | `Character?` | 触发钩子/事件的主角色（只读） |
| `Frame` | `ActionFrame?` | 事件发生时的动作帧只读快照；队列为 `null` 时为 `null`，有队列但没有当前操作时动作字段为默认值 |

## 动作帧与扩展快照类型

`ActionFrame` 位于 `FunGame.Core.Model.EffectContext`，在上下文构造时由队列当前状态生成，之后不随操作记录推进变化：

| 属性 | 类型 | 说明 |
|---|---|---|
| `Round` | `int` | 当前回合号（`TotalRound`） |
| `TotalTime` | `double` | 当前总时间 |
| `TurnActor` | `Character?` | 回合归属角色；普通行动为行动者，协同行动为回合归属角色，无当前操作时为 `null` |
| `ActionType` | `CharacterActionType` | 当前操作记录的实际动作类型；无当前操作时为 `None` |
| `Skill` / `Item` | `Skill?` / `Item?` | 当前操作记录的技能 / 物品 |
| `Targets` | `IReadOnlyList<Character>` | 当前操作记录的目标快照（构造时复制） |
| `ChainActionRequestId` | `Guid?` | 协同申请 ID；非协同行动时为 `null` |
| `ActionIndex` | `int` | 当前操作在回合内的序号；无当前操作时为 `0` |

- 协同行动开始时由申请快照填充 `TurnActor` / `Skill` / `Item` / `Targets` / `ChainActionRequestId` / `ActionIndex`；
- `OnCharacterDecisionCompleted` 回填本回合该角色最近一条操作记录；主动结束回合或放弃行动会补 `ActionType` 并按角色填充 `TurnActor`，没有对应记录时 `ActionIndex = 0`；
- `Frame.ActionType` 取实际操作记录的类型（例如战技为 `CastSkill`），`ActionContext.ActionType` 保留决策动作类型。

`SkillCastStage` 用于标注 `SkillCastContext.Stage`：

| 值 | 对应节点 |
|---|---|
| `Unknown` | 未显式标注阶段 |
| `PreCast` | `OnCharacterPreCastSkillEvent`（预施法 / 进入吟唱） |
| `Casting` | `OnSkillCasting`、`AfterCharacterStartCasting` |
| `BeforeCasted` | `BeforeSkillCasted` |
| `OnCasted` | `OnSkillCasted`、`OnCharacterCastSkillEvent`、`OnCharacterCastItemSkillEvent` |
| `AfterCasted` | `AfterSkillCasted`、`AfterCharacterCastSkill` |
| `Interrupted` | `BeforeSkillCastWillBeInterrupted`、`OnSkillCastInterrupted` |
| `OutsideActivate` | `Effect.Activate` 二次触发、`Skill.OnSkillCasted(User, ...)` |

`HealSourceKind` 用于标注 `HealContext.SourceKind`：`Unknown`、`Skill`、`Item`、`Lifesteal`、`Regeneration`、`Effect`、`Respawn`、`Other`。Core 自动推断的路径为：生命偷取标 `Lifesteal`；有技能时按 `skill.Item` 区分 `Skill` / `Item`；无技能但有来源特效时标 `Effect`；无技能与特效来源的复活治疗标 `Respawn`；`Regeneration` 与 `Other` 不由 Core 自动推断。

`KillingBlow` 是 `DeathContext.KillingBlow` 的致死伤害来源快照（记录角色最近一次有效伤害，死亡处理后清除，复活时也清除）：

| 属性 | 类型 | 说明 |
|---|---|---|
| `Attacker` | `Character?` | 造成伤害的角色 |
| `Skill` / `Item` / `Effect` | `Skill?` / `Item?` / `Effect?` | 来源技能、物品与发起伤害的特效；对应来源不存在时为 `null` |
| `DamageType` / `MagicType` | `DamageType` / `MagicType` | 伤害类型与魔法类型 |
| `ActualDamage` | `double` | 实际造成的伤害 |
| `IsNormalAttack` | `bool` | 是否为普通攻击 |

::: warning 上下文属性的写入权限
上下文属性通常只有 getter，或使用 `{ get; internal set; }`——**模组代码不能直接写 `ctx.X = y`**。需要修改结算行为时，通过钩子的**返回值结构体**（见 [EffectResult](./EffectResult.md)）声明干预意图，由框架聚合后写回上下文。唯一例外：`InquiryContext.Response` 为 public set（in-out 契约）。
:::

## 可变语义约定

| 干预方式 | 说明 |
|---|---|
| 结果结构体 | 使用 `AlterActualDamageResult.IsEvaded`、`OnExemptionCheckResult.ThrowingBonusDelta` 等字段声明干预；框架聚合后写回上下文，后续特效读取当前值 |
| `double` 返回值 | `AlterExpectedDamageBeforeCalculation` 的增量累计进 `ctx.TotalDamageBonus` |
| 肯定动作字段 | `BeforeHealToTarget` 返回 `new() { CancelHeal = true }` 表示取消治疗 |
| `ctx.TotalDamageBonus` | 记录各特效的伤害贡献，可读取其他特效的加成 |

## 上下文类族一览

所有派生类位于 `FunGame.Core.Model.EffectContext`，按业务域分组：

| 上下文类 | 关键属性 | 服务的特效钩子 | 服务的 GamingQueue 事件 |
|---|---|---|---|
| `HookContext`（基类直用） | Queue、Trigger | `OnEffectGained`、`OnEffectLost`、`OnGameStart`、`OnAttributeChanged` | `GameStartEvent`、`GameEndEvent`（Trigger 为胜者） |
| `TurnContext` | DP、Enemys、Teammates、Skills、Items、ChainActions | `OnTurnStart`、`OnTurnEnd` | `TurnStartEvent`、`TurnEndEvent`、`DecideActionEvent` |
| `DecisionContext` | DP、State、CanUseItem / CanCastSkill / PUseItem / PCastSkill / PNormalAttack / ForceAction | `AlterActionTypeBeforeAction` | — |
| `SelectionContext` | Skill、NormalAttack、Skills、Items、AllEnemys、AllTeammates、Enemys、Teammates、CastRange、Map、MoveRange、ContinuousKilling、EarnedMoney、**DP、Item、IsNormalAttack** | `AlterSelectListBeforeAction`、`AlterSelectListBeforeSelection`、`BeforeSelectTargetGrid` | 全部 6 个选择型事件 |
| `DamageContext` | Enemy、Damage、ActualDamage、IsNormalAttack、DamageType、MagicType、DamageResult、IsEvaded、ShieldMessage、OriginalMessage、TotalDamageBonus、BaseEP、Dice、ThrowingBonus、**SourceSkill、SourceItem、SourceEffect、IsMagicSkill、TriggerEffectsEnabled、NestedDepth、HitIndex、HitCount、Record** | 伤害计算前后修改、伤害应用、免疫/闪避/暴击检定、能量获取修改（共 13 个钩子） | `DamageToEnemyEvent` |
| `ShieldContext` | Attacker、DamageType、MagicType、Damage、Message、ShieldType、ShieldEffect、OverFlowing、**SourceSkill、SourceItem、SourceEffect、IsNormalAttack** | `BeforeShieldCalculation`、`OnShieldNeutralizeDamage`、`OnShieldBroken` | — |
| `SkillCastContext` | User（局外）、Skill、Item、DP、SkillTarget、Targets、Grids、Others、MPCost、EPCost、Cost、Interrupter、**Stage、IsChainCast、TurnActor、ChainActionRequestId、RemainingCastTime** | 吟唱 / 打断 / 释放前后共 10 个钩子 | `CharacterPreCastSkillEvent`、`CharacterCastSkillEvent`、`CharacterCastItemSkillEvent`、`InterruptCastingEvent` |
| `HardnessContext` | Skill、BaseHardnessTime、IsCheckProtected、**NormalAttack、IsNormalAttack** | `AlterHardnessTimeAfterNormalAttack`、`AlterHardnessTimeAfterCastSkill` | — |
| `HealContext` | Target、Heal、CanRespawn、IsRespawn、TotalHealBonus、**SourceSkill、SourceItem、SourceEffect、SourceKind** | `BeforeHealToTarget`、`AlterHealValueBeforeHealToTarget` | `HealToTargetEvent` |
| `LifestealContext` | Enemy、Damage、Steal、**SourceSkill、SourceItem、SourceEffect、IsNormalAttack、DamageType、MagicType** | `BeforeLifesteal`、`AfterLifesteal` | — |
| `DeathContext` | Killer、HasMaster、ContinuousKilling、EarnedMoney、Assists、**DeathGrid、DeathTime、KillingBlow** | `AfterDeathCalculation` | `DeathCalculationEvent`、`DeathCalculationByTeammateEvent`、`CharacterDeathEvent` |
| `DispelContext` | Target、Effect、DispellerEffect、IsEnemy、**SourceSkill、SourceEffect** | `OnDispellingEffect`、`OnEffectIsBeingDispelled` | — |
| `TimeLapseContext` | Grid、Elapsed、HR、MR、ER | `BeforeApplyRecoveryAtTimeLapsing`、`OnTimeElapsed` | — |
| `InquiryContext` | DP、Options、**Response（public set）** | `OnCharacterInquiry` | `CharacterInquiryEvent` |
| `ImmuneContext` | Target、Source、Skill、Item、Effect、IsEvade、ThrowingBonus | `OnImmuneCheck`、`OnExemptionCheck` | `CharacterImmunedEvent`、`CharacterExemptionEvent` |
| `ActionContext` | DP、ActionType、Record、**Skill、Item、Targets、TurnActor、ChainActionRequestId、ActionIndex** | `OnCharacterActionStart`、`OnCharacterActionTaken`、`OnCharacterDecisionCompleted` | `CharacterActionTakenEvent`、`CharacterDecisionCompletedEvent`、`CharacterDoNothingEvent`、`CharacterGiveUpEvent` |
| `MoveContext` | DP、Target、**OriginGrid** | `AfterCharacterMove` | `CharacterMoveEvent` |
| `NormalAttackContext` | DP、NormalAttack、Targets | `AfterCharacterNormalAttack` | `CharacterNormalAttackEvent` |
| `ItemUseContext` | DP、Item、Skill、Targets、**MPCost、EPCost、RemainUseTimes** | `AfterCharacterUseItem` | `CharacterUseItemEvent` |
| `RoundRewardContext` | Binding、TurnKey、Skills、Thief、From、IsCarryOver | `OnRoundRewardGained`、`OnRoundRewardLost`、`OnRoundRewardStolen` | 回合奖励的 6 个前后事件（见 [回合奖励](../guide/round-bonus.md#事件与钩子)） |
| `LevelUpContext` | Level | `OnSkillLevelUp`、`OnOwnerLevelUp` | — |
| `QueueUpdatedContext` | Characters、DP、HardnessTime、Reason、Message | — | `QueueUpdatedEvent` |

`TurnContext.ChainActions` 的类型为 `IReadOnlyList<ChainActionRequest>`，提供当前可确认的协同请求。请求的提交、撤回与确认应通过队列 API 完成，接入方式见 [协同行动](../dev/chain-action.md)。

::: tip 同域共享
参数形状相同的钩子与事件共享同一个上下文类。例如 `TurnContext` 同时服务 `Effect.OnTurnStart` 钩子与 `TurnStartEvent` 事件；事件处理器修改的上下文与特效钩子收到的是同一实例。

**修改类列表属性例外**：`TurnContext` 与 `SelectionContext` 的列表字段（如 `Enemys`、`Skills`、`CastRange`）是普通可变集合，事件处理器与特效钩子可以**就地修改**（Add/Remove/Clear）——这是唯一的直接修改途径。
:::

## 进阶上下文字段语义

新增字段均为事件时刻的只读快照（`internal set`），未显式声明或无法取得时为 `null` / `0`，Core 不伪造推断值。

### 伤害域

| 字段 | 语义 |
|---|---|
| `DamageContext.NestedDepth` | 伤害结算嵌套层数：顶层为 `0`，在伤害钩子内新发起的伤害逐层加 1；同一次结算的计算与应用阶段共享同一层数，物理与魔法互相改写的递归属于同一次结算，不额外加层 |
| `DamageCalculationOptions.HitIndex` / `HitCount` | 多段技能当前段索引（从 0 开始）与总段数，由调用方显式声明，未声明为 `null`；Core 不按调用次数自动累加 |
| `DamageContext.HitIndex` / `HitCount` | 从 `DamageCalculationOptions` 透传 |
| `DamageContext.Record` | 伤害应用阶段完成后的 `DamageRecord` 拆解快照；计算阶段与未经过队列的上下文为 `null`；与 `DamageCalculationOptions.GetDamageRecord` 同源，按只读使用 |

伤害、护盾、生命偷取、治疗与死亡上下文的来源字段：

| 上下文 | 字段 | 填充来源 |
|---|---|---|
| `DamageContext` | `SourceSkill`、`SourceItem`、`SourceEffect`、`IsMagicSkill`、`TriggerEffectsEnabled` | 每次 `GetDamageContext` 与伤害事件上下文刷新；`Effect.DamageToEnemy` 写 `SourceEffect = this` 与 `SourceItem = Skill?.Item` |
| `ShieldContext` | `SourceSkill`、`SourceItem`、`SourceEffect`、`IsNormalAttack` | `DamageToEnemy` 的各护盾结算点 |
| `LifestealContext` | `SourceSkill`、`SourceItem`、`SourceEffect`、`IsNormalAttack`、`DamageType`、`MagicType` | 伤害应用阶段 |
| `HealContext` | `SourceSkill`、`SourceItem`、`SourceEffect`、`SourceKind` | `HealToTarget` 的 `skill` 形参与特效入口；路径分类见 `HealSourceKind` |
| `DeathContext` | `DeathGrid`、`DeathTime`、`KillingBlow` | 死亡结算与同队反补事件上下文；`KillingBlow` 取死亡前最近一次有效伤害 |
| `ActionContext` | `Skill`、`Item`、`Targets`、`TurnActor`、`ChainActionRequestId`、`ActionIndex` | 按操作记录回填；没有对应记录时 `ActionIndex = 0` |

### 施法域

`SkillCastContext` 的 `Stage`、`IsChainCast`、`TurnActor`、`ChainActionRequestId`、`RemainingCastTime`：

- 所有 Core 创建点均填入 `Skill`，包含 `OnSkillCasting`、`BeforeSkillCasted`、`AfterSkillCasted`；
- 协同申请开始吟唱、协同即时施放与协同吟唱结算的上下文 `IsChainCast = true`，`ChainActionRequestId` 贯穿同一申请全程；`TurnActor` 普通施放为施法者，协同施放为确认回合角色；
- `RemainingCastTime` 仅在吟唱类阶段（`PreCast`、`Casting`、`Interrupted`）有值，`0` 表示吟唱已走完；非吟唱施放与其他阶段为 `null`；
- `PreCast` 与 `Casting` 时成本（`Cost` / `MPCost` / `EPCost`）尚未结算，保持 `0`。

### 低频上下文

| 上下文 | 字段 | 语义 |
|---|---|---|
| `HardnessContext` | `NormalAttack`、`IsNormalAttack` | 普通攻击硬直填 `actor.NormalAttack` 且 `IsNormalAttack = true`；技能硬直为 `null` / `false` |
| `SelectionContext` | `DP`、`Item`、`IsNormalAttack` | 本次选择时行动角色的决策点（只读）与关联物品；物品主动技能选择填对应物品；普攻选择 `IsNormalAttack = true` |
| `ItemUseContext` | `MPCost`、`EPCost`、`RemainUseTimes` | 本次使用实际扣除的 MP / EP（免费或无消耗为 0），以及使用结算后的剩余次数 |
| `DispelContext` | `SourceSkill`、`SourceEffect` | 执行驱散的来源技能与特效；`SourceEffect` 与 `DispellerEffect` 同值 |
| `MoveContext` | `OriginGrid` | 移动前起始格快照；无地图或无法确定起点时为 `null` |
| `TimeLapseContext` | `HR`、`MR`、`ER` | 本回合生命 / 魔法 / 能量回复量（按上限钳制后的请求量）；`BeforeApplyRecoveryAtTimeLapsing` 可经 `HROverride` / `MROverride` / `EROverride` 覆盖 |

## RoundRewardContext

回合奖励域上下文：发放（获得）、移除、夺取。框架在奖励管线的每个节点构造一次实例，同一实例依次流经 [ 队列事件 → 特效钩子 ]，并写入回合日志事件流（见 [RoundRewardRecord](./RoundRewardRecord.md)）。

| 属性 | 类型 | 说明 |
|---|---|---|
| `Binding` | `RoundRewardBinding` | 本次涉及的奖励绑定方式（回合 / 角色） |
| `TurnKey` | `int` | 奖励键：回合绑定时为全局回合；角色绑定时为该角色的行动回合序号 |
| `Skills` | `IReadOnlyList<Skill>` | 涉及的全部奖励（夺取时为全部被夺取项） |
| `Thief` | `Character?` | 夺取者（仅 `OnRoundRewardStolen` 有值） |
| `From` | `Character?` | 原持有者（仅 `OnRoundRewardStolen` 有值） |
| `IsCarryOver` | `bool` | 是否为「吟唱回合顺延到结算回合」的被动奖励 |

各钩子触发时 `ctx.Trigger` 的含义：`OnRoundRewardGained` / `OnRoundRewardLost` 为获得/失去奖励的角色；`OnRoundRewardStolen` 为**原持有者**（夺取者的特效同样会被触发，通过 `ctx.Thief` 判定归属）。

## 钩子入口与上下文使用

| 钩子 | 返回值 / 上下文 |
|---|---|
| `OnSkillCastedOutside(SkillCastContext)` | 局外技能效果，用户从 ctx.User 获取 |
| `BeforeSkillCastedOnStatus(SkillCastContext)` | 状态栏特效过滤目标，返回 BeforeSkillCastedOnStatusResult；技能组入口为 BeforeSkillCasted |
| `OnShieldBroken(ShieldContext)` | 返回 OnShieldBrokenResult，ShieldType / ShieldEffect 区分分桶与绑定特效护盾 |
| `OnTimeElapsed(TimeLapseContext)` | Trigger / Grid 区分角色与地图格场景 |

## 干预结算示例

```csharp
public override AlterActionTypeResult AlterActionTypeBeforeAction(DecisionContext ctx)
{
    return new() { PNormalAttack = ctx.PNormalAttack + 0.1 };
}
```

```csharp
public override AlterHardnessTimeResult AlterHardnessTimeAfterNormalAttack(HardnessContext ctx)
{
    return new() { Factor = -0.2 };
}
```

```csharp
public override BeforeHealToTargetResult BeforeHealToTarget(HealContext ctx)
    => new() { CancelHeal = true };
```

## 关联

- 全部钩子清单 → [Effect](./Effect.md)
- 返回值结构体 → [EffectResult](./EffectResult.md)
- 全部事件签名 → [GamingQueue 事件模式](../dev/events-overview.md)
- 自定义特效实战 → [自定义特效](../dev/custom-effect.md)
