# 死亡机制

## 死亡触发

角色生命值降至 **0** 时：

- 无法继续参与战斗
- 爆发能量归零
- 移除吟唱态，取消施法
- 被行动顺序表**移出队列**

死亡会清普通/协同吟唱、预释放爆发技和已顺延的被动奖励。主动移出行动顺序表也会结束这部分施法生命周期；复活或重新加入不会释放旧的残留技能。

## 复活

角色复活后加入行动顺序表，并获得硬直时间，默认 **5** 个单位（`RespawnHardnessTime`）。

复活倒计时由配置项控制：

| 属性 | 默认值 | 说明 |
|---|---|---|
| `RespawnTimeMax` | 30 | 复活时间上限 |
| `RespawnTimeLevelFactor` | 0.15 | 角色等级系数 |
| `RespawnTimeTimesFactor` | 0.87 | 每次已复活次数系数 |
| `RespawnTimeExtraPerKillStreak` | 1 | 死亡前连杀数大于 1 时，每多 1 次连杀增加的复活时间 |
| `InitialRespawnTime` | 5 | 开局时已死亡角色的复活倒计时 |
| `RespawnHardnessTime` | 5 | 复活后的硬直时间 |

死亡结算时按以下公式计算复活时间（保留两位小数，上限为 `RespawnTimeMax`）：

```
Min(RespawnTimeMax, 等级 × RespawnTimeLevelFactor + 已复活次数 × RespawnTimeTimesFactor + Max(0, 死亡前连杀数 - 1) × RespawnTimeExtraPerKillStreak)
```

死亡前的连杀数在计算完成后才清除，因此连杀惩罚仍会计入本次复活时间。

> 复活相关的具体机制由技能/特效实现，框架提供基础支持。

## 击杀奖励

击杀奖励参数同样来自 `EquilibriumConstant`：

| 属性 | 默认值 | 说明 |
|---|---|---|
| `KillRewardBase` | 300 | 基础奖金池 |
| `KillRewardTotalMax` | 425 | 总池上限 |
| `AssistRewardMax` | 320 | 单个获得者分得奖励上限 |
| `AssistMinContribution` | 0.1 | 非伤害辅助的最低贡献占比 |
| `AssistDamageWindow` | 30 | 伤害助攻的计入时间窗口 |
| `AssistNonDamageWindow` | 20 | 非伤害辅助的计入时间窗口 |
| `LevelDifferenceRewardPerLevel` | 10 | 与死者的每级等级差补偿 |
| `EarnedMoneyDifferenceRewardRate` | 0.25 | 死者已赚金币高于获得者时按差额计算的补偿比例 |
| `EarnedMoneyDifferenceRewardMax` | 300 | 经济差补偿上限 |
| `ShutdownRewardPerStreak` | 60 | 终结连杀目标时每层连杀系数增加的奖励 |
| `FirstBloodBonus` | 200 | 第一滴血额外奖励 |
| `TeammateKillPenalty` | 200 | 击杀队友的惩罚金额 |

- 击杀奖励以基础奖金池按伤害贡献分配，助攻需在对应时间窗口内；非伤害辅助贡献不足 `AssistMinContribution` 时按下限计算；总池不超过 `KillRewardTotalMax`，单个获得者不超过 `AssistRewardMax`。
- 击杀者与助攻者分别获得等级差与经济差补偿；击杀连杀数大于 1 的目标会额外获得终结奖励，全场首次击杀额外发放第一滴血奖励。
- 击杀队友（反补）扣除 `TeammateKillPenalty`：从已赚金币记录扣全额，并同步扣减 `User.Inventory.Credits`，最低扣到 0；击杀者连杀计数减少 1。

击杀与连杀播报、第一滴血与反补播报可通过 `GamingQueue` 的 `AnnounceKill` / `AnnounceKillStreak` / `AnnounceFirstBlood` / `AnnounceTeammateKill` 重写，见 [GamingQueue](../api/GamingQueue.md#击杀播报)。
