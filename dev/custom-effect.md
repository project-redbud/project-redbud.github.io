# 自定义特效

基于官方示例 `Library/Module/Example/ExampleSkill.cs` 和 `ExampleItem.cs`。

::: info 上下文参数与结构体回读
所有特效钩子接收单一**参数上下文对象**（如 `SkillCastContext`、`DamageContext`），主角色从 `ctx.Trigger` 获取；上下文属性通常仅有 getter 或 internal setter，模组通过返回值干预结算；需要回读的钩子返回**结果结构体**（如 `AlterHardnessTimeResult`、`BeforeHealToTargetResult`），由框架聚合后写回。详见 [HookContext 参数上下文族](../api/HookContext.md) 与 [EffectResult](../api/EffectResult.md)。
:::

---

## 伤害特效（带等级成长）

最常见的特效类型，数值随技能等级动态计算：

```csharp
public class ExampleDamageBasedOnATKWithBasicDamage : Effect
{
    public override long Id => Skill.Id;
    public override string Name => Skill.Name;

    // 动态描述
    public override string Description =>
        $"对{Skill.TargetDescription()}造成 {BaseDamage:0.##} + " +
        $"{ATKCoefficient * 100:0.##}% 攻击力 [ {Damage:0.##} ] 点" +
        $"{CharacterSet.GetDamageTypeName(DamageType, MagicType)}。";

    // 数值随等级成长
    private double BaseDamage =>
        Skill.Level > 0
            ? BaseNumericDamage + BaseNumericDamageLevelGrowth * (Skill.Level - 1)
            : BaseNumericDamage;

    private double ATKCoefficient =>
        Skill.Level > 0
            ? BaseATKCoefficient + BaseATKCoefficientLevelGrowth * (Skill.Level - 1)
            : BaseATKCoefficient;

    private double Damage => BaseDamage + ATKCoefficient * (Skill.Character?.ATK ?? 0);

    // 可配置参数（通过构造函数传入）
    private double BaseNumericDamage { get; set; } = 100;
    private double BaseNumericDamageLevelGrowth { get; set; } = 50;
    private double BaseATKCoefficient { get; set; } = 0.2;
    private double BaseATKCoefficientLevelGrowth { get; set; } = 0.2;
    private DamageType DamageType { get; set; } = DamageType.Magical;

    public ExampleDamageBasedOnATKWithBasicDamage(
        Skill skill,
        double baseNumericDamage,
        double baseNumericDamageLevelGrowth,
        double baseATKCoefficient,
        double baseATKCoefficientLevelGrowth,
        DamageType damageType = DamageType.Magical,
        MagicType magicType = MagicType.None) : base(skill)
    {
        GamingQueue = skill.GamingQueue;
        BaseNumericDamage = baseNumericDamage;
        BaseNumericDamageLevelGrowth = baseNumericDamageLevelGrowth;
        BaseATKCoefficient = baseATKCoefficient;
        BaseATKCoefficientLevelGrowth = baseATKCoefficientLevelGrowth;
        DamageType = damageType;
        MagicType = magicType;
    }

    public override void OnSkillCasted(SkillCastContext ctx)
    {
        if (ctx.Trigger is Character caster)
        {
            foreach (Character enemy in ctx.Targets)
            {
                DamageToEnemy(caster, enemy, DamageType, MagicType, Damage);
            }
        }
    }
}
```

---

## 打断施法特效（含豁免检定）

```csharp
public class ExampleInterruptCastingEffect : Effect
{
    public override long Id => Skill.Id;
    public override string Name => Skill.Name;
    public override string Description =>
        $"对{Skill.TargetDescription()}施加打断施法效果：中断其正在进行的吟唱。";
    public override EffectType EffectType => EffectType.InterruptCasting;

    public ExampleInterruptCastingEffect(Skill skill) : base(skill)
    {
        GamingQueue = skill.GamingQueue;
    }

    public override void OnSkillCasted(SkillCastContext ctx)
    {
        if (ctx.Trigger is Character caster)
        {
            foreach (Character target in ctx.Targets)
            {
                // 手动调用豁免检定——只对该特效有效；适合先做概率判定、命中后再检定的特效
                if (!CheckExemption(caster, target, this))
                {
                    InterruptCasting(target, caster);
                }
            }
        }
    }
}
```

> 若特效本身不需要前置概率判定，也可以把 `ExemptOnApply` 设为 `true`，由 `Skill.OnSkillCasted` 在技能命中后按特效逐个目标自动检定；两种方式都只抵消当前特效，不会让整个技能失效。详见 [自定义技能 - 两种豁免检定方式对比](./custom-skill.md#两种豁免检定方式对比)。

---

## 地图传送特效（非指向性技能用）

```csharp
public class ExampleNonDirectionalSkill1Effect(Skill skill) : Effect(skill)
{
    public override long Id => Skill.Id;
    public override string Name => Skill.Name;
    public override string Description =>
        $"立即将角色传送到范围内的任意{Skill.TargetDescription()}。";

    public override void OnSkillCasted(SkillCastContext ctx)
    {
        // 只有地图模式才有效
        if (ctx.Trigger is Character caster && GamingQueue?.Map is GameMap map && ctx.Grids.Count > 0)
        {
            map.CharacterMove(caster,
                map.GetCharacterCurrentGrid(caster), ctx.Grids[0]);
        }
    }
}
```

---

## 被动特效（普攻额外触发 + CD + 乘区钩子）

```csharp
public class ExamplePassiveSkillEffect(Skill skill) : Effect(skill)
{
    public override long Id => Skill.Id;
    public override string Name => Skill.Name;
    public override string Description =>
        $"普通攻击硬直时间减少 20%。冷却 {CD:0.##} {GameplayEquilibriumConstant.InGameTime}。" +
        (CurrentCD > 0 ? $"（冷却剩余 {CurrentCD:0.##}）" : "");

    public double CurrentCD { get; set; } = 0;
    public double CD { get; set; } = 10;
    private bool IsNested = false;

    // 乘区2钩子：调整伤害计算后的实际伤害
    public override AlterActualDamageResult AlterActualDamageAfterCalculation(DamageContext ctx)
    {
        // 嵌套普攻伤害折半（DamageDelta 为 SUM 聚合，负值即削减）
        if (ctx.Trigger == Skill.Character && IsNested && ctx.IsNormalAttack && ctx.Damage > 0)
            return new AlterActualDamageResult { DamageDelta = -(ctx.Damage / 2) };
        return default;
    }

    // 伤害计算后钩子：额外发动一次普通攻击
    public override void AfterDamageCalculation(DamageContext ctx)
    {
        if (ctx.Trigger is Character character && ctx.Enemy is Character enemy
            && character == Skill.Character && ctx.IsNormalAttack
            && CurrentCD == 0 && !IsNested && GamingQueue is IGamingQueue queue && enemy.HP > 0)
        {
            CurrentCD = CD;
            IsNested = true;
            try
            {
                character.NormalAttack.Attack(queue, character, null, enemy);
            }
            finally
            {
                IsNested = false;
            }
        }
    }

    // 时间流逝时冷却
    public override void OnTimeElapsed(TimeLapseContext ctx)
    {
        if (CurrentCD > 0)
        {
            CurrentCD -= ctx.Elapsed;
            if (CurrentCD <= 0) CurrentCD = 0;
        }
    }

    // 普攻后硬直时间减免（Factor 连乘聚合：最终硬直 = 基础 × (1 + Factor)）
    public override AlterHardnessTimeResult AlterHardnessTimeAfterNormalAttack(HardnessContext ctx)
    {
        return new AlterHardnessTimeResult { Factor = -0.2 };  // 即 × 0.8
    }
}
```

---

## 爆发技增益特效（叠加属性 + 联动技能 + AI 偏好）

```csharp
public class ExampleSuperSkillEffect(Skill skill) : Effect(skill)
{
    public override long Id => Skill.Id;
    public override string Name => Skill.Name;
    public override string Description =>
        $"{Duration:0.##} {GameplayEquilibriumConstant.InGameTime}内，增加" +
        $"{ATKMultiplier * 100:0.##}% 攻击力、{PhysicalPenetrationBonus * 100:0.##}% 物理穿透、" +
        $"{EvadeRateBonus * 100:0.##}% 闪避率，普攻硬直时间额外减少 20%。";

    public override bool Durative => true;
    public override double Duration => 30;
    public override DispelledType DispelledType => DispelledType.CannotBeDispelled;

    private double Coefficient => 1.2 * (1 + 0.5 * (Skill.Level - 1));
    private double ATKMultiplier =>
        Skill.Level > 0 ? 0.15 + 0.03 * (Skill.Level - 1) : 0.15;
    private double ATKBonus => ATKMultiplier * (Skill.Character?.BaseATK ?? 0);
    private double PhysicalPenetrationBonus =>
        Skill.Level > 0 ? 0.1 + 0.03 * (Skill.Level - 1) : 0.1;
    private double EvadeRateBonus =>
        Skill.Level > 0 ? 0.1 + 0.02 * (Skill.Level - 1) : 0.1;

    // 保存实际加成值以便恢复
    private bool BonusApplied = false;
    private double ActualATKBonus = 0;
    private double ActualPhysicalPenetrationBonus = 0;
    private double ActualEvadeRateBonus = 0;

    // 特效施加：修改角色属性
    public override void OnEffectGained(HookContext ctx)
    {
        if (ctx.Trigger is not Character character || BonusApplied) return;
        BonusApplied = true;
        ActualATKBonus = ATKBonus;
        double previousPenetration = character.PhysicalPenetration;
        character.PhysicalPenetration += PhysicalPenetrationBonus;
        ActualPhysicalPenetrationBonus = character.PhysicalPenetration - previousPenetration;
        ActualEvadeRateBonus = EvadeRateBonus;
        character.ExATK2 += ActualATKBonus;
        character.ExEvadeRate += ActualEvadeRateBonus;

        // 联动其他技能：修改 ExamplePassiveSkillEffect 的冷却
        if (character.Effects.FirstOrDefault(
            e => e is ExamplePassiveSkillEffect && e.Skill.Character == character)
            is ExamplePassiveSkillEffect e)
        {
            e.CD = 3;
            if (e.CurrentCD > e.CD) e.CurrentCD = e.CD;
        }
    }

    // 特效移除：恢复角色属性
    public override void OnEffectLost(HookContext ctx)
    {
        if (ctx.Trigger is not Character character || !BonusApplied) return;
        BonusApplied = false;
        character.ExATK2 -= ActualATKBonus;
        character.PhysicalPenetration -= ActualPhysicalPenetrationBonus;
        character.ExEvadeRate -= ActualEvadeRateBonus;
        ActualATKBonus = 0;
        ActualPhysicalPenetrationBonus = 0;
        ActualEvadeRateBonus = 0;

        if (character.Effects.FirstOrDefault(
            e => e is ExamplePassiveSkillEffect && e.Skill.Character == character)
            is ExamplePassiveSkillEffect e)
        {
            e.CD = 10;
        }
    }

    // AI 决策偏好：提高普攻积极性
    public override AlterActionTypeResult AlterActionTypeBeforeAction(DecisionContext ctx)
    {
        return new AlterActionTypeResult
        {
            ActionType = CharacterActionType.None,
            PNormalAttack = ctx.PNormalAttack + 0.1  // 覆盖后者胜：基于 ctx 最新值链式叠加
        };
    }

    // 乘区1钩子：普攻伤害加成（基于敏捷）
    public override double AlterExpectedDamageBeforeCalculation(DamageContext ctx)
    {
        if (ctx.Trigger == Skill.Character && ctx.IsNormalAttack)
            return Coefficient * (Skill.Character?.AGI ?? 0);
        return 0;
    }

    // 普攻后硬直时间减免
    public override AlterHardnessTimeResult AlterHardnessTimeAfterNormalAttack(HardnessContext ctx)
    {
        return new AlterHardnessTimeResult { Factor = -0.2 };
    }

    // 技能释放时：不叠加效果刷新持续时间
    public override void OnSkillCasted(SkillCastContext ctx)
    {
        if (ctx.Trigger is not Character caster) return;
        RemainDuration = Duration;
        AddToCharacter(caster);
        RecordCharacterApplyEffects(caster, EffectType.DamageBoost, EffectType.PenetrationBoost);
    }
}
```

---

## 开放特效（从 Dictionary 读取参数，支持动态创建）

```csharp
public class ExampleOpenEffectExATK2 : Effect
{
    public override long Id => 1001;
    public override string Name { get; set; } = "攻击力加成";
    public override string Description =>
        $"{(ActualBonus >= 0 ? "增加" : "减少")}角色 " +
        $"{Math.Abs(BonusFactor) * 100:0.##}% " +
        $"[ {(ActualBonus == 0 ? "基于基础攻击力" : $"{Math.Abs(ActualBonus):0.##}")} ] 点攻击力。";

    private readonly double BonusFactor = 0;
    private double ActualBonus = 0;
    private bool BonusApplied = false;
    private double AppliedBonusFactor = 0;

    // 特效施加
    public override void OnEffectGained(HookContext ctx)
    {
        if (ctx.Trigger is not Character character || BonusApplied) return;
        if (Durative && RemainDuration == 0)
            RemainDuration = Duration;
        else if (RemainDurationTurn == 0)
            RemainDurationTurn = DurationTurn;

        ActualBonus = character.BaseATK * BonusFactor;
        AppliedBonusFactor = BonusFactor;
        character.ExATKPercentage += AppliedBonusFactor;
        BonusApplied = true;
    }

    // 特效移除
    public override void OnEffectLost(HookContext ctx)
    {
        if (ctx.Trigger is not Character character || !BonusApplied) return;
        character.ExATKPercentage -= AppliedBonusFactor;
        AppliedBonusFactor = 0;
        ActualBonus = 0;
        BonusApplied = false;
    }

    // 属性变化时刷新（等级提升、装备更换等引起的基础属性变化）
    public override void OnAttributeChanged(HookContext ctx)
    {
        if (ctx.Trigger is Character character && BonusApplied)
            ActualBonus = character.BaseATK * AppliedBonusFactor;
    }

    // 从 Dictionary 读取参数
    public ExampleOpenEffectExATK2(Skill skill, Dictionary<string, object> args,
        Character? source = null) : base(skill, args)
    {
        EffectType = EffectType.Item;
        GamingQueue = skill.GamingQueue;
        Source = source;
        if (Values.Count > 0)
        {
            string key = Values.Keys.FirstOrDefault(
                s => s.Equals("exatk", StringComparison.CurrentCultureIgnoreCase)) ?? "";
            if (key.Length > 0 && double.TryParse(Values[key].ToString(), out double v))
                BonusFactor = v;
        }
    }
}
```

---

## 真实 Effect 方法速查

以下方法均来自官方示例的实际 `override`，没有虚构：

| 方法签名 | 用途 | 来自 |
|---|---|---|
| `OnEffectGained(HookContext)` | 特效施加到角色 | `ExampleSuperSkillEffect`, `ExATK2` |
| `OnEffectLost(HookContext)` | 特效从角色移除 | `ExampleSuperSkillEffect`, `ExATK2` |
| `OnSkillCasted(SkillCastContext)` | 技能释放时执行 | 所有技能特效 |
| `OnTimeElapsed(TimeLapseContext)` | 时间流逝 | `ExamplePassiveSkillEffect` |
| `OnAttributeChanged(HookContext)` | 属性变化时刷新 | `ExATK2` |
| `AfterDamageCalculation(DamageContext)` | 伤害计算后 | `ExamplePassiveSkillEffect` |
| `AlterActualDamageAfterCalculation(DamageContext)` | 乘区2调整（返回 `AlterActualDamageResult`） | `ExamplePassiveSkillEffect` |
| `AlterExpectedDamageBeforeCalculation(DamageContext)` | 乘区1调整（返回加值） | `ExampleSuperSkillEffect` |
| `AlterHardnessTimeAfterNormalAttack(HardnessContext)` | 普攻后调整硬直（返回 `AlterHardnessTimeResult`，Factor 连乘） | `ExamplePassiveSkillEffect`, `ExampleSuperSkillEffect` |
| `AlterActionTypeBeforeAction(DecisionContext)` | AI 决策偏好调整（返回 `AlterActionTypeResult`） | `ExampleSuperSkillEffect` |
| `BeforeSkillCasted(SkillCastContext)` | 技能释放前（读取 `ctx.MPCost`/`ctx.EPCost`） | `SoulboundEffect` |
| `AfterSkillCasted(SkillCastContext)` | 技能释放后 | `SoulboundEffect` |

## 特效内部可用方法

| 方法 | 说明 |
|---|---|
| `DamageToEnemy(caster, enemy, DamageType, MagicType, damage)` | 造成伤害 |
| `CheckExemption(caster, target, this)` | 豁免检定（返回 true = 豁免成功） |
| `InterruptCasting(target, interrupter)` | 打断目标施法 |
| `RecordCharacterApplyEffects(caster, params EffectType[])` | 记录特效施加到回合日志 |
| `WriteLine(string)` | 输出日志 |
