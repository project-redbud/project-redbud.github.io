# Character

角色实体，位于 `FunGame.Core.Entity`。

- **编码定义**：继承 `Character` 类，在构造函数中设置属性
- **工厂创建**：通过 `Factory.OpenFactory.GetInstance<Character>(id, name, args)`
- **复制**：调用 `Copy()` 创建新对象，保留原 Guid；需要新身份时显式赋新的 Guid

## 构造函数

```csharp
public Character()
```

## 身份与归属

| 属性 | 类型 | 说明 |
|---|---|---|
| `Id` | `long` | 唯一标识符 |
| `Guid` | `Guid` | 全局唯一标识（默认新生成；进入对局时由所属队列按本局 `Seed` 与分配序号派生） |
| `Name` / `FirstName` / `NickName` | `string` | 姓 / 名 / 昵称 |
| `User` | `User` | 所属玩家 |
| `Profile` | `CharacterProfile` | 角色档案 |
| `EquipSlot` | `EquipSlot` | 装备栏 |
| `MagicType` | `MagicType` | 魔法属性 |
| `PrimaryRoleType` | `RoleType` | **主要定位**：当前生效战斗天赋所属定位；未激活为 `None` |
| `SecondaryRoleTypes` | `List<RoleType>` | **次要定位**：由流派自动推导，至多 2 个 |
| `Promotion` | `int` | 段位（默认 100） |
| `RoleRating` | `RoleRating` | 评级（由 Promotion 计算，只读） |
| `PrimaryAttribute` | `PrimaryAttribute` | 核心属性（STR/AGI/INT） |
| `AttributeLimit` | `ClassAttributeLimit?` | 角色模板核心属性分配上下限（与职业模板取交集，约束 1 级初始分配） |
| `Class` | `CharacterClass` | 职业计划（职业规划系统挂载点，见 [ClassPlanner](./ClassPlanner.md)） |

::: info 相等语义
`Equals` / `GetHashCode` 基于 **`Guid`**。不同对象具有相同 Guid 时仍然相等；`Character.Copy()` 保留 Guid，且不继承“已分配对局身份”标记；副本与原角色会被 Dictionary / HashSet 视为同一个键。战斗初始化默认按种子派生新的参战 Guid；运行期新角色首次进入地图或行动顺序表时由队列自动分配身份，详见 [GamingQueue](./GamingQueue.md#角色身份与稳定入场序号)。
:::

## 决策策略

| 属性 | 类型 | 说明 |
|---|---|---|
| `DecisionTableId` | `string?` | 持久化策略 ID；更改后清除旧运行时绑定 |
| `DecisionPolicy` | `IDecisionPolicy?` | 运行时策略，外部只读，通过 `DecisionTableLoader.Bind` 设置；不参与 JSON 持久化 |

角色复制、`CharacterBuilder` 与模板恢复继承 ID 及可共享策略，JSON 读回后需重新 Bind。队列初始化会复制模板，推荐先绑定模板；队列已创建时绑定实际参战实例。配置与加载方式见 [编写决策表](../dev/decision-tables.md#角色复制与持久化)。

## 等级与经验

| 属性 | 类型 | 说明 |
|---|---|---|
| `Level` | `int` | 有效等级；setter 限制在平衡常数的 1 至 MaxLevel，getter 加 ExLevel 后应用正的自定义 MaxLevel 上界，下限 0 |
| `ExLevel` | `int` | 额外等级 |
| `MaxLevel` | `int` | 自定义有效等级上界；0 表示 getter 不额外设上界 |
| `EXP` | `double` | 经验值 |
| `LevelBreak` | `int` | 等级突破（默认 -1） |

## 战斗状态

| 属性 | 类型 | 说明 |
|---|---|---|
| `CharacterState` | `CharacterState` | 当前角色状态（默认 `Actionable`） |
| `CharacterEffectStates` | `Dictionary<Effect, List<CharacterState>>` | 特效施加的角色状态 |
| `CharacterEffectTypes` | `Dictionary<Effect, List<EffectType>>` | 特效施加的特效类型 |
| `CharacterImmuneTypes` | `Dictionary<Effect, List<ImmuneType>>` | 特效施加的免疫类型 |
| `IsNeutral` | `bool` | 是否中立 |
| `IsUnselectable` | `bool` | 是否不可选中 |
| `ImmuneType` | `ImmuneType` | 免疫类型（位标志） |

## 生命值体系

| 属性 | 类型 | 说明 |
|---|---|---|
| `InitialHP` | `double` | 初始生命值（可设置） |
| `BaseHP` | `double` | 基础最大生命值（只读）：`InitialHP + (Level-1) × (17 + 0.68 × InitialHP) + BaseSTR × 13` |
| `ExHP` | `double` | 额外生命值聚合（只读）：`ExHPFromExSTR + ExHP2 + ExHP3` |
| `ExHPFromExSTR` | `double` | 核心属性提供的生命值（只读）：`ExSTR × GameplayEquilibriumConstant.STRtoHPFactor` |
| `ExHP2` | `double` | 额外生命值（固定值） |
| `ExHP3` | `double` | 额外生命值（只读）：`BaseHP × ExHPPercentage` |
| `ExHPPercentage` | `double` | 额外生命值百分比 |
| `MaxHP` | `double` | 最大生命值（只读，至少 1）：`Math.Max(1, BaseHP + ExHP)` |
| `HP` | `double` | 当前生命值 |

## 魔法值体系

| 属性 | 类型 | 说明 |
|---|---|---|
| `HasMP` | `bool` | 是否有魔法值（默认 true） |
| `InitialMP` | `double` | 初始魔法值（可设置） |
| `BaseMP` | `double` | 基础最大魔法值（只读）：`InitialMP + (Level-1) × (1.5 + 0.14 × InitialMP) + BaseINT × 8` |
| `ExMP` | `double` | 额外魔法值聚合（只读）：`ExMPFromExINT + ExMP2 + ExMP3` |
| `ExMPFromExINT` | `double` | 核心属性提供的魔法值（只读）：`ExINT × GameplayEquilibriumConstant.INTtoMPFactor` |
| `ExMP2` | `double` | 额外魔法值（固定值） |
| `ExMP3` | `double` | 额外魔法值（只读）：`BaseMP × ExMPPercentage` |
| `ExMPPercentage` | `double` | 额外魔法值百分比 |
| `MaxMP` | `double` | 最大魔法值（只读）：`Math.Max(1, BaseMP + ExMP)` |
| `MP` | `double` | 当前魔法值 |

## 爆发能量

| 属性 | 类型 | 说明 |
|---|---|---|
| `EP` | `double` | 当前爆发能量（战技/爆发技消耗，最大 200） |

## 攻击力体系

| 属性 | 类型 | 说明 |
|---|---|---|
| `InitialATK` | `double` | 初始攻击力（可设置） |
| `BaseATK` | `double` | 基础攻击力（只读）：`InitialATK + (Level-1) × (0.95 + 0.045 × InitialATK) + BasePrimaryAttributeValue` |
| `ExATK` | `double` | 额外攻击力聚合（只读）：`ExATKFromExPrimaryAttribute + ExATK2 + ExATK3` |
| `ExATKFromExPrimaryAttribute` | `double` | 核心属性提供的攻击力（只读）：`ExPrimaryAttributeValue` |
| `ExATK2` | `double` | 额外攻击力（固定值） |
| `ExATK3` | `double` | 额外攻击力（只读）：`BaseATK × ExATKPercentage` |
| `ExATKPercentage` | `double` | 额外攻击力百分比 |
| `ATK` | `double` | 总攻击力（只读）：`BaseATK + ExATK` |

## 防御体系

| 属性 | 类型 | 说明 |
|---|---|---|
| `InitialDEF` | `double` | 初始物理护甲（可设置） |
| `BaseDEF` | `double` | 基础护甲（只读）：`InitialDEF + BaseSTR × 0.75` |
| `ExDEF` | `double` | 额外护甲聚合（只读）：`ExDEFFromExSTR + ExDEF2 + ExDEF3` |
| `ExDEFFromExSTR` | `double` | 核心属性提供的护甲（只读）：`ExSTR × GameplayEquilibriumConstant.STRtoDEFFactor` |
| `ExDEF2` | `double` | 额外护甲（固定值） |
| `ExDEF3` | `double` | 额外护甲（只读）：`BaseDEF × ExDEFPercentage` |
| `ExDEFPercentage` | `double` | 额外护甲百分比 |
| `DEF` | `double` | 总护甲（只读）：`BaseDEF + ExDEF` |
| `PDR` | `double` | 物理伤害减免（只读）：`Min(1, DEF / (DEF + DEFReductionFactor) + ExPDR)`，允许负值 |
| `ExPDR` | `double` | 额外物理伤害减免，允许负值 |
| `FPDR` | `double` | 固定物理伤害减免，在百分比减伤后扣除；允许负值，负值增加受到的物理伤害 |
| `FMDR` | `double` | 固定魔法伤害减免，在抗性减伤后扣除；允许负值，负值增加受到的魔法伤害 |
| `MDF` | `MagicResistance` | 魔法抗性（按魔法属性区分），允许负值 |
| `DEFPenetration` | `double` | 固定物理护甲穿透，不允许负值 |
| `DEFPenetrationPercentage` | `double` | 百分比物理护甲穿透，限制在 0 至 1 |

## 回复体系

| 属性 | 类型 | 说明 |
|---|---|---|
| `InitialHR` | `double` | 初始生命回复（可设置） |
| `HR` | `double` | 生命回复（只读）：`Math.Max(0, InitialHR + STR × 0.15 + ExHR)` |
| `ExHR` | `double` | 额外生命回复 |
| `InitialMR` | `double` | 初始魔法回复（可设置） |
| `MR` | `double` | 魔法回复（只读）：`Math.Max(0, InitialMR + INT × 0.1 + ExMR)` |
| `ExMR` | `double` | 额外魔法回复 |
| `ER` | `double` | 能量回复速率（无基础值，由技能或物品提供）；时间流逝按 `ER × elapsed` 回复 EP |

## 核心属性

| 属性 | 类型 | 说明 |
|---|---|---|
| `InitialSTR` / `InitialAGI` / `InitialINT` | `double` | 初始力量 / 敏捷 / 智力 |
| `BaseSTR` / `BaseAGI` / `BaseINT` | `double` | 基础属性（只读）：`Initial + Growth × (Level-1)` |
| `STR` / `AGI` / `INT` | `double` | 总属性（只读）：`Base + Ex` |
| `ExSTR` / `ExAGI` / `ExINT` | `double` | 额外属性聚合（只读）：`Ex2 + Ex3` |
| `ExSTR2` / `ExAGI2` / `ExINT2` | `double` | 额外属性固定点数（可读写） |
| `ExSTR3` / `ExAGI3` / `ExINT3` | `double` | 百分比派生值（只读）：`Base × ExPercentage` |
| `ExSTRPercentage` / `ExAGIPercentage` / `ExINTPercentage` | `double` | 额外属性百分比 |
| `STRGrowth` / `AGIGrowth` / `INTGrowth` | `double` | 每级属性成长 |
| `STRExemption` / `AGIExemption` / `INTExemption` | `double` | 豁免率（只读，由核心属性计算） |

### 主属性取值

| 属性 | 类型 | 说明 |
|---|---|---|
| `PrimaryAttributeValue` | `double` | 当前主属性的总值（只读） |
| `BasePrimaryAttributeValue` | `double` | 当前主属性的基础值（只读） |
| `ExPrimaryAttributeValue` | `double` | 当前主属性的额外聚合值（只读）；`None` 按力量计算 |

### 属性持久化

Character 与 Unit 使用相同的可写属性字段。JSON 保存 `Initial*`、成长值、固定点数 `Ex*2`、比例 `Ex*Percentage`、额外减伤与穿透等属性（含 `ExPDR`、`FPDR`、`FMDR`、`DEFPenetration`、`DEFPenetrationPercentage`）、`ER` 及当前 HP / MP / EP。
`Base*`、聚合 `Ex*`、派生 `Ex*3` 和 `FromEx*` 来源属性由配置实时计算。
Unit 类型入口读取为 Unit；Character 类型入口读取为 Character。
当前资源在配置读完后回填，提高资源上限不会自动补满当前资源。

角色与 Unit 的属性面板在 `ER > 0` 时会在「魔法回复」后换行显示「能量回复」。

公式中的数值采用默认平衡常数；运行时以角色的 `GameplayEquilibriumConstant` 配置为准。

## 速度与行动

| 属性 | 类型 | 说明 |
|---|---|---|
| `InitialSPD` | `double` | 初始行动速度（可设置） |
| `SPD` | `double` | 行动速度（只读）：`Math.Max(0, InitialSPD + AGI × 0.65 + ExSPD)` |
| `ExSPD` | `double` | 额外行动速度 |
| `ActionCoefficient` | `double` | 行动系数（只读，减少硬直时间） |
| `ExActionCoefficient` | `double` | 额外行动系数 |
| `AccelerationCoefficient` | `double` | 加速系数（只读，减少吟唱时间） |
| `ExAccelerationCoefficient` | `double` | 额外加速系数 |

## 其他战斗属性

| 属性 | 类型 | 说明 |
|---|---|---|
| `CDR` | `double` | 冷却缩减（只读） |
| `ExCDR` | `double` | 额外冷却缩减 |
| `ExATR` | `int` | 额外攻击距离 |
| `ExMOV` | `int` | 额外移动距离 |
| `ExCritRate` | `double` | 额外暴击率 |
| `ExCritDMG` | `double` | 额外暴击伤害 |
| `ExEvadeRate` | `double` | 额外闪避率 |
| `Lifesteal` | `double` | 生命偷取 |
| `PhysicalPenetration` | `double` | 物理穿透（可读写，限制在 0 至 1；直接穿透含 `ExPDR` 的物理伤害减免） |
| `MagicalPenetration` | `double` | 魔法穿透（可读写，限制在 0 至 1；直接作用于魔法抗性） |
| `CritRate` / `EvadeRate` | `double` | 暴击率 / 闪避率，只读，限制在 0 至 1 |
| `CritDMG` | `double` | 暴击伤害倍率，只读，不统一钳制 |
| `Shield` | `Shield` | 护盾 |
| `IsUnit` | `bool` | 是否为召唤单位（virtual，默认 false） |
| `Master` | `Character?` | 召唤主（Unit 的主人） |

## 装备与技能

| 属性 | 类型 | 说明 |
|---|---|---|
| `Class` | `CharacterClass` | 角色职业 |
| `NormalAttack` | `NormalAttack` | 普通攻击（只读） |
| `Skills` | `HashSet<Skill>` | 技能集合 |
| `Effects` | `HashSet<Effect>` | 特效集合（状态栏） |
| `Items` | `HashSet<Item>` | 物品集合 |

## 主要方法

### 生命恢复

| 方法 | 说明 |
|---|---|
| `Recovery(double EP = -1)` | 回满 HP / MP；EP = -1 时保持当前能量，传入其他值时设置能量 |
| `Recovery(int time, double EP = -1)` | 按时间流逝恢复：`HP += HR × time`、`MP += MR × time`、`EP += ER × time`；传入 `EP` 时最后覆盖能量 |
| `Recovery(double pastHP, double pastMP, double pastMaxHP, double pastMaxMP)` | 对应旧资源与旧上限均大于 0 时，按原比例回填到当前上限；否则不修改该资源 |

### 装备

| 方法 | 说明 |
|---|---|
| `Equip(Item item, EquipSlotType slot, out Item? previous)` | 装备到指定栏位（返回被替换的物品） |
| `Equip(Item item)` | 自动装备到合适栏位 |
| `Equip(Item item, out Item? previous)` | 自动装备（返回被替换的物品） |
| `UnEquip(EquipSlotType type)` | 卸下指定栏位的物品 |

### 等级

| 方法 | 说明 |
|---|---|
| `SetLevel(int level, bool recovery = true)` | 默认等级变化时回满 HP / MP；recovery: false 对正的旧资源按比例回填，不保证保留绝对数值或零资源状态 |
| `OnLevelUp(int level = 0, bool checkLevelBreak = true)` | 升级回调 |
| `OnLevelBreak()` | 等级突破回调 |
| `OnAttributeChanged()` | 属性变化回调（通知技能/特效刷新） |

### 状态

| 方法 | 说明 |
|---|---|
| `UpdateCharacterState()` | 根据特效重新计算角色状态，返回新状态 |

### 复制与复活

| 方法 | 说明 |
|---|---|
| `Copy(bool copyEx = false, bool copyMagic = false, bool copyItem = false)` | 创建新对象，保留 Guid，回满 HP / MP；参数控制额外属性、魔法和背包物品的复制 |
| `Respawn(Character original)` | 按原角色复活还原 |

### 文本输出

| 方法 | 说明 |
|---|---|
| `GetName(bool full = true)` | 角色名 |
| `GetInfo(...)` / `GetSimpleInfo(...)` | 角色信息 |
| `GetInBattleInfo(double hardnessTimes, bool simpleStatusBar)` | 战斗 HUD |
| `GetSkillInfo(bool showUser)` | 技能信息 |
| `GetItemInfo(...)` | 物品信息 |
| `GetAttributeInfo(...)` / `GetSimpleAttributeInfo(...)` | 属性信息 |
| `GetAttributeValues()` | 全部属性的展示值（`Dictionary<string, string>`，检查点快照 `Attributes` 的数据来源） |
| `GetStatusInfo()` | 状态信息 |
| `GetEquipSlotInfo()` | 装备栏信息 |
| `GetBackpackItemsInfo()` | 背包信息 |
| `GetMagicResistanceInfo()` | 魔法抗性信息 |
| `ToString()` 系列 | 多种文本输出（含用户/等级等变体） |

## 继承示例

```csharp
public class MyWarrior : Character
{
    public MyWarrior() : base()
    {
        Id = 1;
        Name = "MyGame";
        FirstName = "Warrior";
        PrimaryAttribute = PrimaryAttribute.STR;

        InitialHP = 85;
        InitialMP = 10;
        InitialATK = 25;
        InitialDEF = 8;
        InitialSPD = 300;
        InitialHR = 4;
        InitialMR = 2;

        InitialSTR = 30;  STRGrowth = 3;
        PrimaryRoleType = RoleType.Guardian;
        Level = 1;
    }
}
```

## 关联

- 角色规则 → [角色概述](../guide/characters.md) / [能力值详解](../guide/characters-stats.md)
- 自定义角色 → [自定义角色](../dev/custom-character.md)
- 工厂创建 → [Factory](./Factory.md)
