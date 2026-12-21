# 战斗规则与引擎契约 / BATTLE RULES

> 面向 `engine-dev`、UI 与测试。类型定义见 `src/core/types.ts`。
> 引擎必须**纯 TypeScript、无 DOM 依赖、可确定性复现**，供 Node 测试与浏览器共用。

## 1. 队伍与回合

- 我方：`hero`（云烬，玩家操作）、`companion`（青黛，玩家操作）、可选 `beast`（脉兽，召唤后出现，AI 自动行动）。敌方：1–4 个 `enemy`，ID 分别为 `enemy_0`、`enemy_1`……（`view.actors` 中）。敌人可以重复（同一 `EnemyDef` 出现多次）。
- 每轮开始时，所有存活单位按**有效速度**降序排成行动顺序（并列时：我方优先，然后按 id）。`view.order` 为当前轮完整顺序（含已行动者亦可，UI 自行按 currentActorId 高亮；建议保留整轮顺序）。
- 每个单位每轮行动一次。玩家单位（hero / companion）轮到行动时，引擎暂停并设置 `view.phase='awaiting'`、`view.awaitingActorId`、`view.currentActorId`。其他单位（beast、enemy）由引擎自动选择并执行行动，直到下一个玩家回合或战斗结束。
- 若场上有任一我方存活，战斗继续。**失败条件：hero 与 companion 均阵亡**（即使 beast 还活着）。**胜利条件：所有敌人阵亡**。脉兽阵亡不导致失败，但本场不可再召唤。
- 轮数 `round` 从 1 开始。`start()` 执行战斗开始事件，进入第一轮并自动推进到玩家输入或战斗结束。

## 2. 行动与 API

```ts
const engine = new BattleEngine(setup);
const events1 = engine.start();      // 战斗开始 → 可能自动敌方回合 → 停在玩家输入或结束
const events2 = engine.act(action);  // 玩家行动 → 结算 → 自动推进 → 停在玩家输入或结束
```

- `BattleAction` 见 `types.ts`：`basic | skill | summon | guard | item | flee | resonance`。
- `act()` 只能由当前 `awaitingActorId` 调用；不合法行动应 `throw new Error('...中文原因...')`（UI 会捕获并提示）。不要静默忽略。
- `events` 中每个事件都带 `view: BattleView`（**该事件结算后的完整快照**，由引擎深拷贝/新建对象）。UI 按顺序播放事件、用 `event.view` 更新画面；全部播完后可再取 `getView()`。
- `getResult()`：战斗结束后返回 `{ outcome, rounds, rewards?, items }`，否则返回 `null`。
- `getInventory()`：返回最新的消耗品数量（引擎入参 `setup.items` 为可修改对象；测试与 UI 都通过它同步）。`BattleSetup.items` 只包含消耗品；使用成功后立刻 `--`。失败或逃跑也保留已消耗数量（是否回滚由外层决定）。
- `getView()`：返回当前战斗视图。
- 随机：使用内部可种子化 PRNG（建议 mulberry32）。未传 `seed` 时用随机种子。测试固定 seed。
- 战斗事件序列：`battleStart` →（`roundStart` → 各 `turnStart` → `action` → 各类效果事件 → 可能 `enrage`/`thorns` → …）→ `battleEnd`。每个 `damage`/`heal`/`status` 等都带 `view` 快照。
- `BattleView.order`、`actor.skills` 等格式见 `types.ts`；`actors` 顺序建议：`hero, companion, enemy_0..., beast`（beast 未召唤时也可不出现，或 `alive:false` 占位——建议只在召唤后加入，避免 UI 提前渲染；但 `summon` 之后必须出现在 `actors` 中）。
- `view.awaitingActorId` 非空时，玩家可以操作该单位。`phase`：`'awaiting' | 'victory' | 'defeat' | 'fled'`。战斗结束后 `awaitingActorId=null`。
- `view.canSummon` / `summonDisabledReason`：只有 hero 能召唤。召唤需要 `setup.hero.canSummon === true` 且 `setup.beast` 存在且本场未召唤过。召唤消耗 20 MP、占用 hero 的本次行动；成功后 `beastSummoned=true`，从**下一轮**开始参加行动顺序（本轮剩余顺序不加它）。已召唤的脉兽阵亡后不可再次召唤。若不足 20 MP 或未满足，`summon` 抛错，`summonDisabledReason` 给出中文原因。
- 每个玩家单位可见技能：
  - `hero`：`setup.hero.skills` 中列出的**已装备脉术**（source `'learned'`，来自 `setup` 传入列表，一般 ≤6）+ 其已装备纹耀/战器赋予的器技（source `'granted'`）。需要在 `setup.hero` 上区分两类，建议在 `BattleSetup` 内约定：`hero.learnedSkillIds` 与 `hero.grantedSkillIds`（若你选择扁平 `skills`，则通过 `SkillDef.grantedBy` 判断 source；请与 Lead 的实现对齐——建议直接以 `skills` + `grantedBy?.length` 判断为 granted）。
  - `companion`：`setup.companion.skills`（source `'companion'`）。
  - 每个 `BattleSkillView` 包含 `disabled` 原因（MP 不足、冷却中、被封脉等）；被封脉时所有 `skill` 禁用（`basic`、`guard`、`item`、`summon` 仍可用）。冷却显示 `remaining`。
  - 敌方技能不做成 `actor.skills`（可省略），只显示 traits 与 weakness/resist。
- `view.resonance`（0–100 共享“脉势”）与 `resonanceReady = resonance >= 100`。只有 hero 可用 `resonance` 行动，消耗全部 100 点脉势。
  - 攒势：hero 使用 basic +15；hero 使用 skill +20；companion 行动 +8；我方英雄/同伴/脉兽每次受到伤害 +5（每次命中）；命中弱点额外 +5；暴击额外 +3；guard +15。封顶 100。
  - 效果：对所有敌人造成 `atk × (0.80 + 0.12 × (meridians + bonusMeridians))` 的 `none` 属性伤害（无视 30% 防御，每个敌人独立计算暴击/浮动）；并为我方全体（存活）添加 `atk × 0.6` 的护盾（吃 shieldBoost），消耗 100 脉势。发出 `resonance` 事件，再走正常的 damage / shield 事件。不消耗 MP、不属于脉术、不受封脉影响。
- 逃跑：`encounter.canFlee === false` 则不可逃跑；未指定时，`kind === 'boss'` 不可逃，其余可逃。`canFlee` 反映在 view。`flee` 直接成功，`phase='fled'`，无奖励。
- 召唤、道具、防御、逃跑、脉门全开都占用当前单位的一次行动。

## 3. 属性、加成与伤害公式

- `Stats = { hp, mp, atk, def, spd, crit, critDmg }`；`crit` 为 0–1 小数（0.05 = 5%），`critDmg` 为倍率（1.5 = 150%）。
- `BattleUnitInput` 已由外层完成装备/脉门/等级加成；引擎仍需处理临时 buff/debuff、`normalBoost`、`skillBoost`、`elementBoost`、`healBoost`、`shieldBoost`、`resistMods`、`startShieldPct`、`mpRegen`。
- 有效属性：
  - `atk = base.atk × clamp(1 + Σ buff/debuff atk + statusΣ, 0.2, 3.0)`（empower +0.25；weaken −0.20）。
  - `def` 同理（armorDown −0.25）；`spd`（haste +0.30）；`crit` 同理但下限 0。
  - 建议所有 buff 数值相加后乘到基础属性。
- 伤害（每个 hit 单独）：`power` 为倍率（basic = 1.0）。
  - `raw = atk × power × rand(0.95, 1.05)`
  - 防御：`defFactor = 60 / (60 + max(0, def × (1 - pierce)))`；`raw ×= defFactor`
  - 脉术（skill）：`raw ×= (1 + skillBoost + elementBoost[element] + skill.element?)`；元素加成按**伤害效果上的 element** 取（若效果未写 element 用技能 element；建议统一以效果 element 为准）。
  - 兵击（basic，特效 `normalBoost`，不吃 `skillBoost`/`elementBoost`）：`raw ×= 1 + normalBoost`。
  - 敌人 trait `manaBarrier`（脉障）：受到**脉术**伤害 ×0.70；受到**兵击**伤害 ×1.20。它不减免脉兽/敌人技能？简化：所有 `skill` 类型伤害 ×0.70（含脉兽技能与敌人技能），`basic` ×1.20；`resonance` 视作普通技能伤害（×0.70）还是不吃？为清晰：**仅玩家/脉兽的脉术技能**受脉障影响（即 `isSkill && !isBasic` 全部 ×0.70，包括脉兽与 resonance；basic ×1.20）。写明并在测试覆盖。
  - 元素：目标 `weak` 含该元素 → ×1.25；`resist` 含该元素 → ×0.75；训练/无属性 `none` 通常无克制。若同时 weak/resist 则按 weak 优先（数据避免同时出现）。
  - `curse`（脉乱）：受到伤害 ×1.20。
  - 防御姿态 `guard`：受到伤害 ×0.50（持续到该单位下一次回合开始；期间所有命中减半）。
  - 难度：`story` 我方造成的伤害 ×1.25、敌方造成伤害 ×0.75、敌方最大生命 ×0.85；`standard` ×1；`challenge` 敌方造成伤害 ×1.25、敌方最大生命 ×1.15。敌我双方 HP/MP 在初始化时按难度计算 maxHp（保留回合中 buff 对 atk 等的影响）。
  - 暴击：命中时以 `crit` 概率触发，伤害 ×`critDmg`；治疗不暴击。
  - 先扣护盾，再扣 HP；`amount` 为最终扣减的 HP 数值，`absorbed` 为护盾吸收量。`hpAfter`/`shieldAfter` 为结算后的值。护盾不设上限（或上限 99999）。伤害不能低于 0，HP 不能低于 0。
  - 事件中的 `element` 是伤害元素；`weak/crit/resist` 反映本次命中。
  - `hits`：逐次结算并逐个发出 `damage` 事件（每次单独判定暴击/浮动/元素/护盾）；不要把多段合成一次。`drain`/`mpDrain` 按实际造成的 HP 伤害比例回复（每段或合计均可，建议每段即时结算并发出 heal/mp 事件）。
  - `thorns`：当带 `thorns` 的单位受到 `basic` 伤害后，攻击者受到该次实际 HP 伤害 ×0.15 的无属性伤害（不吃防御/暴击/护盾可按正常护盾逻辑扣，发出 `thorns` 事件；thorns 反伤不再触发 thorns）。只有 basic 触发。
- 治疗：`amount = round(atk × power × (1 + healBoost))`；`scale='flat'` 时 `= round(power)`；`scale='maxHp'` 时 `= round(maxHp × power)`；不超过 maxHp。发出 `heal`。
- 护盾：`amount = round(atk × power × (1 + shieldBoost))`；scale 同上（默认 atk）；加到现有护盾。发出 `shield`。
- 状态/属性 buff：
  - `status` 效果：`chance` 默认 1（每次目标单独判定）。`burn`: 每回合开始受到 `applierAtk × 0.25`（按施加者施加瞬间的 atk 记）的 `fire` 伤害（无视防御、吃护盾，不吃元素克制）；`poison`: `applierAtk × 0.20` 的 `wind`；`bleed`: `applierAtk × 0.20` 的 `none`；`regen`: 回复 `applierAtk × 0.25`；`stun`: 跳过行动（不执行默认 basic；仍会 tick 状态）。`armorDown` def −25%；`weaken` atk −20%；`seal` 不可用脉术（不能 `skill`，但仍可 basic/guard/item/summon/resonance）；`curse` 受伤 +20%；`haste` spd +30%；`empower` atk +25%。
  - 同名 status 覆盖/刷新：刷新 turns 为较大值，并更新 dot 的来源 atk。`sealImmune`/`stunImmune` 对应状态直接 `applied:false`。`applied:false` 也在 `status` 事件中体现。
  - `buff` / `debuff` 效果：`stat` ∈ atk/def/spd/crit（crit 为小数加成，如 0.10），`amount` 为比例，`turns` 持续该目标回合数；同名同类（相同 stat+sign+label 可合并）叠加或刷新；发出 `buff` 事件；`view` 里反映为 `buffs`。UI 的 BuffView：`{label, stat, amount, turns, kind}`；label 中文如 `攻击↑`、`防御↓`、`暴击↑`、`速度↑`。`status` 的显示见 `view.statuses`（good/bad 与中文名、说明由你定义并导出，如 `STATUS_INFO`，供 UI 复用）。
  - 回合结束：在该单位行动结束后，其所有 status/buff 的 turns −1，到 0 移除（发出 status 的移除事件？可只更新 view；建议对到期状态发出 `message` 或不再发 status 事件，UI 以快照为准）。**stun 的 turns 在其被跳过的回合结束时 −1**。DoT/regen 在目标回合开始时先结算，再决定是否跳过行动。
  - `cleanse`：移除目标身上最多 `count`（默认 99）个负面 status 与负面 buff（优先移除剩余回合最多的？顺序：stun/seal/curse/burn/poison/bleed/armorDown/weaken 然后负 buff）；`dispel`：移除敌方目标最多 `count` 个正面 status/buff。发出 `message` 或 `status` 事件示意即可（不强制逐条事件，但 view 必须正确）。
- 消耗与冷却：
  - 技能 `cost` 为脉能；使用后扣 MP，发出 `mp` 事件（delta 为负）。冷却：使用后 `cooldowns[skillId] = cooldown ?? 0`；每个单位回合开始时所有 cooldown −1（不低于 0）。若 cooldown=2：使用回合后，下一回合剩余 1（不可用），再下一回合剩余 0（可用）。
  - 被封脉时不能使用带 `learn` 或 `grantedBy` 的脉术技能（`Action.skill` 一律判定为脉术并禁用）；`basic` 不受影响。`sealImmune` 的单位不会被施加 seal。
  - `mpRegen`：单位回合开始时回复对应 MP（不超过上限，发出 mp 事件）；`startShieldPct`：战斗开始时获得 `maxHp × pct` 护盾。
  - `guard`：进入防御 → 本回合不再行动，+12 MP（发出 mp），+15 脉势，`guarding=true`，发出 message；在其下一回合开始时清除 guard。
  - `item`：查看 `setup.itemDefs[action.itemId].use`；不可用/数量 0 抛错。按 `use.target` 与 `use.effects` 结算（复用效果结算，来源视为当前行动者，非脉术、不触发 manaBarrier 加成/减免；治疗吃 healBoost 吗？道具不吃 healBoost/atk，只按 `flat`/`maxHp` 计算；如果 effects 里给了 atk 缩放则照常）。数量 −1。`revive`：只能选 `deadAlly`，把目标复活到 `maxHp × power`（至少 1），发出 `revive`，纳入后续回合（若当前轮已过，则下一轮行动）。未行动的阵亡单位复活后正常参与。发出 `action` + 效果事件。若物品无 `use`，不可在战斗中使用。
- 让引擎导出的可复用常量：`STATUS_INFO: Record<StatusId, {name, kind, desc}>`、`TRAIT_INFO: Record<EnemyTrait, {label, desc}>`、`ELEMENT_LABEL`（若 UI 需要）。UI 会在 `src/core/…` 导入。

## 4. 召唤与脉兽 AI

- hero 的 `summon`：见 §2。召唤时以 `setup.beast` 为模板创建 beast 单位（已将 `beastBoost` 乘入其 stats；外层负责）。初始 `hp = maxHp`，`mp = maxMp`，出现在 `view.actors` 末尾。发出 `summon` 事件。初始轮中不行动；下一轮按速度排入。`view.beastSummoned` 置 true。`canSummon` 之后为 false（已召唤过）。
- 脉兽 AI（自动）：轮到它时，优先：若任一存活我方单位 HP% < 45%，且有可用的治疗技能（`effects` 含 heal 且目标为 ally/allAllies/self），使用它；否则从可用技能（MP 足够、未冷却）中选择伤害期望最高者（power × hits，多目标可乘目标数）；若都不满足，则 basic（`atk × 1.0`）。治疗技能目标选 HP% 最低的存活我方。脉兽可以对自己用治疗/护盾。不要让 AI 使用 `revive` 之类不存在的技能。
- 脉兽阵亡后发出 `defeat`，不再行动；不可再次召唤。
- hero 阵亡后脉兽仍可继续行动；companion 阵亡同理；只要 hero+companion 不全灭。

## 5. 敌方 AI 与技能选择

- 每个 `EnemySkillSlot`：`minHpPct` / `maxHpPct` 是**自身当前 HP 百分比门槛**（0–100；例如 `maxHpPct: 40` 表示只有自身 HP ≤40% 时才可用）。`weight` 默认 1；`once` 每场战斗仅一次。冷却按技能自身 `cooldown` 处理（敌人回合开始时递减）。
- 每回合筛选可用的技能槽（HP 门槛、未冷却、未用过、MP 足够——敌人 MP 默认 0 且技能建议 cost=0；若 cost>0 且 mp 不足则跳过），按权重随机选一个；若没有可用技能，使用 basic（`atk × 1.0`，无元素、无消耗）。**不要**让敌人连续两次使用同一个带 `cooldown` 的技能。
- 目标选择（从施法者视角）：
  - `enemy`：随机选择一个存活的对立单位（base weight 均等即可；可让 boss 20% 概率优先打最低 HP% 的单位，非必需）。
  - `allEnemies`：所有存活对立单位。
  - `ally`：己方存活单位中 HP% 最低者（若技能是增益且非治疗，可选 atk 最高者；简单起见选 HP% 最低者）。
  - `allAllies`：己方所有存活单位（血量最低者优先排序）。
  - `self`：自身；`deadAlly`：己方阵亡单位（无则不可用/跳过）。
  - 技能 `target` 用于主效果；每个 `SkillEffect.target` 若提供则覆盖（如 `self`、`allAllies`）。effect 里的 `heal` 默认 target = 技能 target；若技能 target 是敌人却 heal，则 writers 应显式写 `target:'self'` 等。引擎不要猜测。
- 敌方技能不消耗玩家脉势；敌人施加的 burn/poison 来源 atk 为敌人 atk；`thorns` 反伤来源为带 trait 的单位。
- 敌方 buff/debuff 对玩家单位同样生效；玩家对敌人施加的 status 也生效（除非免疫 trait）。

## 6. 奖励与结算

- 胜利：`exp = Σ enemies.exp + encounter.bonus.exp`，`silver`、`crystals` 同理；掉落 = 每个敌人的 `drops` 各自按 chance 掷一次（`qty` 默认 1）+ `encounter.drops`。返回 `{ exp, silver, crystals, drops: [{itemId, qty}] }`（相同 itemId 合并）。
- 失败/逃跑：无奖励。`battleEnd` 事件带 `outcome` 与 `rewards?`；`getResult()` 的 `items` 为当前剩余消耗品。
- `rounds` 为结束时已进行的轮数。若在第 1 轮胜利则 rounds=1。
- 奖励数值在事件与 result 中一致；测试覆盖。

## 7. 必须覆盖的测试（建议 `tests/battle.test.ts`）

- 初始化、按速度排序、敌方先手、胜负判定、回合推进、轮数。
- basic 伤害/暴击/浮动/防御公式、skill 的 skillBoost、basic 的 normalBoost、护盾吸收、guard 减伤、元素弱点/抵抗、manaBarrier（skill 0.7 / basic 1.2）。
- 多段伤害、drain、mpDrain、治疗/护盾、buff/debuff、dot、stun、seal（技能禁用但 basic 可用）、cleanse/dispel、revive。
- 冷却（cd=2 的可用时机）、mp 消耗与回复、mpRegen。
- telegraphed 行动：`start()` 停在玩家输入/自动推进；`act` 非法行动抛错；事件 view 快照正确（伤害后 HP/护盾、阵亡等）。
- summon（6 脉门才可、占行动、下场加入顺序、不可重复召唤、阵亡不可再召）、脉兽自动治疗/攻击、逃跑可用性、resonance（100 才可用、造成伤害、给护盾、清空脉势）。
- AI：HP 门槛、once、权重、冷却、无技能时 basic。
- 奖励：固定 seed 下掉落与数值；失败/逃跑无奖励。
- 用 `node --test tests/*.test.ts` 能直接运行（Node 26 原生 TS；导入路径写 `.ts` 后缀）。不要依赖 DOM。测试可自建最小 fixture（不必等完整内容目录）。

## 8. 交付

- 主文件：`src/core/battle.ts`（可再拆 `battle-ai.ts`、`battle-utils.ts`，但须导出 `BattleEngine`、`STATUS_INFO`、`TRAIT_INFO` 等）。
- 测试：`tests/battle.test.ts`（以及必要的辅助文件）。要求 `npm run test` 全绿、`npm run typecheck` 通过。
- 不要修改 `src/core/types.ts` 的既有字段语义；如确有必要新增字段，请先消息告知 Lead，并保证向后兼容。
- 用 `send_message({agent:'lead', ...})` 汇报：已实现范围、测试结果、任何与上述规则不一致或未完成之处。
