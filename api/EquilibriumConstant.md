# EquilibriumConstant

游戏平衡常数，位于 `FunGame.Core.Model.Framework`。

所有数值完全可配置。默认值可通过 `General.GameplayEquilibriumConstant` 获取。

## 使用方法

```csharp
var eq = new EquilibriumConstant
{
    InitialHP = 100,
    MaxLevel = 60,
    InGameTime = "秒",
    InGameCurrency = "金币",
};

var queue = new MixGamingQueue(characters, Console.WriteLine)
{
    GameplayEquilibriumConstant = eq
};
```

## 术语与基础

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `InGameCurrency` | `string` | `"金币"` | 游戏货币名称 |
| `InGameMaterial` | `string` | `"材料"` | 第二货币名称 |
| `InGameTime` | `string` | `"时间"` | 时间单位名称 |
| `UseMagicType` | `HashSet<MagicType>` | 全部 9 种 | 启用的魔法类型 |

## 角色属性（初始值）

| 属性 | 类型 | 默认值 | 相关公式 |
|---|---|---|---|
| `InitialHP` | `double` | 60 | `BaseHP = InitialHP + (Lv-1)×(LevelToHPFactor + HPGrowthFactor×InitialHP) + BaseSTR×STRtoHPFactor` |
| `InitialMP` | `double` | 10 | `BaseMP = InitialMP + (Lv-1)×(LevelToMPFactor + MPGrowthFactor×InitialMP) + BaseINT×INTtoMPFactor` |
| `InitialATK` | `double` | 15 | `BaseATK = InitialATK + (Lv-1)×(LevelToATKFactor + ATKGrowthFactor×InitialATK) + BasePrimaryAttribute` |
| `InitialDEF` | `double` | 5 | `BaseDEF = InitialDEF + BaseSTR×STRtoDEFFactor` |
| `MaxEP` | `double` | 200 | 爆发能量上限 |

## 等级与成长

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `MaxLevel` | `int` | 60 | 角色最高等级 |
| `EXPUpperLimit` | `Dictionary<int, double>` | 1级1000... | 每级经验上限 |
| `UseLevelBreak` | `bool` | true | 启用等级突破 |
| `LevelBreakList` | `HashSet<int>` | [10,20,30,40,50,60] | 突破等级节点 |
| `STRGrowth` | `double` | 0 | 每级力量成长 |
| `AGIGrowth` | `double` | 0 | 每级敏捷成长 |
| `INTGrowth` | `double` | 0 | 每级智力成长 |

## 等级成长因子

| 属性 | 默认值 | 公式用途 |
|---|---|---|
| `LevelToHPFactor` | 17 | `(Lv-1) × 17` |
| `HPGrowthFactor` | 0.68 | `(Lv-1) × 0.68 × InitialHP` |
| `LevelToATKFactor` | 0.95 | `(Lv-1) × 0.95` |
| `ATKGrowthFactor` | 0.045 | `(Lv-1) × 0.045 × InitialATK` |
| `LevelToMPFactor` | 1.5 | `(Lv-1) × 1.5` |
| `MPGrowthFactor` | 0.14 | `(Lv-1) × 0.14 × InitialMP` |
| `DEFReductionFactor` | 240 | 护甲减免 = `DEF / (DEF + 240)`；叠加 `ExPDR` 后得到 `PDR` |

## 核心属性系数

| 属性 | 默认值 | 公式 |
|---|---|---|
| `STRtoHPFactor` | 13 | 每 1 力量 + 13 HP |
| `STRtoHRFactor` | 0.15 | 每 1 力量 + 0.15 生命回复 |
| `STRtoDEFFactor` | 0.75 | 每 1 力量 + 0.75 DEF |
| `STRtoCritDMGMultiplier` | 0.00575 | 每 1 力量 + 0.575% 暴击伤害 |
| `STRtoExemptionRateMultiplier` | 0.001 | 每 1 力量 + 0.1% 力量豁免率 |
| `INTtoMPFactor` | 8 | 每 1 智力 + 8 MP |
| `INTtoCDRMultiplier` | 0.0025 | 每 1 智力 + 0.25% 冷却缩减 |
| `INTtoMRFactor` | 0.1 | 每 1 智力 + 0.1 魔法回复 |
| `INTtoCastMPReduce` | 0.00125 | 每 1 智力 - 0.125% 魔法消耗 |
| `INTtoCastEPReduce` | 0.00075 | 每 1 智力 - 0.075% EP 消耗 |
| `INTtoAccelerationCoefficientMultiplier` | 0.00125 | 每 1 智力 + 0.125% 加速系数 |
| `INTtoExemptionRateMultiplier` | 0.001 | 每 1 智力 + 0.1% 智力豁免率 |
| `AGItoSPDMultiplier` | 0.65 | 每 1 敏捷 + 0.65 SPD |
| `AGItoCritRateMultiplier` | 0.0025 | 每 1 敏捷 + 0.25% 暴击率 |
| `AGItoEvadeRateMultiplier` | 0.00175 | 每 1 敏捷 + 0.175% 闪避率 |
| `AGItoExemptionRateMultiplier` | 0.001 | 每 1 敏捷 + 0.1% 敏捷豁免率 |

## 豁免减免

| 属性 | 默认值 | 说明 |
|---|---|---|
| `ExemptionDurationReduceMinPercent` | 5 | 持续型豁免成功时减少持续时间的最小百分比（含端点） |
| `ExemptionDurationReduceMaxPercent` | 20 | 持续型豁免成功时减少持续时间的最大百分比（含端点） |
| `ExemptionTurnReduce` | 1 | 回合型豁免成功时减少的持续回合数 |

> Effect 上的同名虚拟属性在构造时取这些默认值，可逐特效覆盖。

## 战斗基础值

| 属性 | 默认值 | 说明 |
|---|---|---|
| `CritRate` | 0.05 | 初始暴击率 (5%) |
| `CritDMG` | 1.25 | 初始暴击伤害 (125%) |
| `EvadeRate` | 0.05 | 初始闪避率 (5%) |
| `SPDUpperLimit` | 1500 | 行动速度上限 |
| `DamageGetEPFactor` | 0.03 | 造成伤害获 EP 系数 |
| `DamageGetEPMax` | 30 | 造成伤害获 EP 上限 |
| `TakenDamageGetEPFactor` | 0.015 | 受到伤害获 EP 系数 |
| `TakenDamageGetEPMax` | 15 | 受到伤害获 EP 上限 |

## 技能等级上限

| 属性 | 默认值 | 说明 |
|---|---|---|
| `MaxNormalAttackLevel` | 8 | 普通攻击 |
| `MaxMagicLevel` | 8 | 魔法 |
| `MaxSkillLevel` | 6 | 战技 |
| `MaxSuperSkillLevel` | 6 | 爆发技 |
| `MaxPassiveSkillLevel` | 6 | 被动 |

## 决策点

| 属性 | 默认值 | 说明 |
|---|---|---|
| `InitialDecisionPoints` | 1 | 初始决策点 |
| `MaxDecisionPoints` | 7 | 决策点上限 |
| `RecoverDecisionPointsPerRound` | 0 | 每回合额外回复点数，作为角色决策点预算的初始加成 |
| `DecisionPointsCostNormalAttack` | 1 | 普攻消耗 |
| `DecisionPointsCostSkill` | 2 | 战技消耗 |
| `DecisionPointsCostSuperSkill` | 2 | 爆发技（回合内）消耗 |
| `DecisionPointsCostSuperSkillOutOfTurn` | 3 | 爆发技（回合外）消耗 |
| `DecisionPointsCostMagic` | 2 | 魔法消耗 |
| `DecisionPointsCostItem` | 1 | 物品消耗 |
| `DecisionPointsCostChainAction` | 1 | 协同确认者的决策点消耗 |
| `ChainActionHardnessTime` | 3 | 协同确认的固定硬直贡献 |
| `CastFailureHardnessTime` | 3 | 吟唱失败尝试的补偿硬直 |

这三个协同与失败常数独立配置。回合内目标丢失使用补偿上限，回合外目标丢失与主动打断的规则见 [魔法](../guide/skills-magic.md#吟唱终止)。

## 复活与硬直

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `RespawnTimeMax` | `double` | 30 | 复活倒计时上限 |
| `RespawnTimeLevelFactor` | `double` | 0.15 | 复活倒计时的角色等级系数 |
| `RespawnTimeTimesFactor` | `double` | 0.87 | 每次已复活次数增加的复活时间 |
| `RespawnTimeExtraPerKillStreak` | `double` | 1 | 死者连杀数大于 1 时，每多 1 次连杀增加的复活时间 |
| `InitialRespawnTime` | `double` | 5 | 开局时已死亡角色的复活倒计时 |
| `RespawnHardnessTime` | `double` | 5 | 复活后获得的硬直时间 |

复活公式与结算顺序见 [死亡机制](../guide/characters-death.md)。

## 击杀奖励

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `KillRewardBase` | `int` | 300 | 击杀奖励基础奖金池 |
| `KillRewardTotalMax` | `int` | 425 | 击杀奖励总池上限 |
| `AssistRewardMax` | `int` | 320 | 单个助攻者或击杀者分得的奖励上限 |
| `AssistMinContribution` | `double` | 0.1 | 非伤害辅助的最低贡献占比 |
| `AssistDamageWindow` | `double` | 30 | 伤害助攻的计入时间窗口 |
| `AssistNonDamageWindow` | `double` | 20 | 非伤害辅助的计入时间窗口 |
| `LevelDifferenceRewardPerLevel` | `int` | 10 | 击杀者/助攻者与死者的每级等级差奖励 |
| `EarnedMoneyDifferenceRewardRate` | `double` | 0.25 | 死者已赚金币高于获得者时按差额计算的补偿比例 |
| `EarnedMoneyDifferenceRewardMax` | `int` | 300 | 经济差补偿上限 |
| `ShutdownRewardPerStreak` | `int` | 60 | 终结连杀目标时每层连杀系数增加的奖励 |
| `FirstBloodBonus` | `int` | 200 | 第一滴血额外奖励 |
| `TeammateKillPenalty` | `int` | 200 | 击杀队友的惩罚金额 |

奖励分配与反补规则见 [死亡机制](../guide/characters-death.md)，播报重写见 [GamingQueue](./GamingQueue.md#击杀播报)。

## 武器属性速查

| 武器 | 倍率 | 倍率成长 | 硬直 | 距离 |
|---|---|---|---|---|
| 单手剑 | 1.00 | 0.05 | 8 | 1 |
| 双手剑 | 1.20 | 0.06 | 12 | 2 |
| 弓 | 0.90 | 0.04 | 9 | 4 |
| 手枪 | 0.90 | 0.03 | 6 | 3 |
| 步枪 | 1.10 | 0.05 | 11 | 5 |
| 双持短刀 | 0.85 | 0.04 | 7 | 1 |
| 法器 | 1.00 | 0.05 | 10 | 5 |
| 法杖 | 1.15 | 0.04 | 12 | 3 |
| 长柄 | 0.95 | 0.05 | 10 | 2 |
| 拳套 | 1.05 | 0.05 | 8 | 1 |
| 暗器 | 0.90 | 0.05 | 7 | 4 |

## 职业系统

| 属性 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `MaxClassLevel` | `int` | 10 | 职业等级上限 |
| `MaxClassCount` | `int` | 0（不限） | 兼职最多职业数 |
| `MinCharacterLevelForMulticlass` | `int` | 1 | 兼职所需最低角色等级 |
| `MinLevelCanModifyDefaultClass` | `int` | 20 | 修改默认职业/洗点完全重选的最低角色等级 |
| `InitialAllocationOnlyForFirstClass` | `bool` | true | 仅首个职业发放 1 级初始分配权 |
| `ClassPointsGetterList` | `HashSet<int>` | `[1,5,10,...,55]` | 角色升级获得职业点数的等级表 |
| `ClassLevelUpRewards` | `Dictionary<int, ClassLevelUpReward>` | 默认路线图 | 职业 1–10 级升级奖励 |
| `InitialAttributeBudget` | `ClassAttributeBudget` | 30 点 + 3.0 成长（受限） | 1 级初始分配额度 |
| `NumericBoostBudget` | `ClassAttributeBudget` | 9 点 + 0.9 成长（不限） | 数值提升单次额度 |
| `RoleMOV_Core` / `Vanguard` / `Guardian` / `Support` / `Medic` | `int` | 3 / 6 / 5 / 4 / 3 | 各定位的移动距离（主要定位决定取值） |

详见 [职业规划系统](../guide/class-plan.md)。

## 一次性应用到实体

```csharp
eq.SetEquilibriumConstant(character1, character2, skill1, effect1);
```

所有实体共享同一套平衡常数，保证数值一致性。
