# 《魁拔：长夜将明》DLC 开发指南

> 适用版本：v1.0（`formatVersion: 1`）  
> 数据契约：`src/core/types.ts` · 校验：`src/core/dlc.ts` / `src/core/catalog.ts` · 示例：`src/content/dlc/starsea.ts`、`dlc/边陲烽火.kuiba.json`
>
> DLC 是**纯数据扩展包**：不改主程序、不执行脚本，只通过内容数组（章节、地图、敌人、脉术、装备、脉兽、事件……）叠加新故事与新构筑。  
> 两条路线：**外部 `.kuiba.json`**（放进 `dlc/`，在游戏内【DLC 篇章 → 导入 DLC 包】导入，即装即用）；**内置 DLC**（写 `src/content/dlc/*.ts`，随游戏一起构建，全新环境默认启用）。

---

## 0. 一分钟上手

```powershell
# 1) 复制 docs/_previews/dlc/minimal.kuiba.json，改 meta.id / 章节 / 地图 / 地点 ID
# 2) 校验（会顺带校验内置 starsea、外部 边陲烽火 与最小示例）
node --no-warnings docs/_previews/dlc/validate-dlc.mjs
# 3) 启动游戏（或复用已有服务）→ 标题页【DLC 篇章】→「导入 DLC 包（.kuiba.json）」
#    选择你的文件 → 满足 entryRequires（如 ch1_complete）后即可进入
```

当前仓库自带的三个“活样本”：

| 文件 | 类型 | 说明 |
|---|---|---|
| `src/content/dlc/starsea.ts` | 内置 DLC | 「星移之海·潮生」：3 步主线、3 场主线战斗（杂兵/精英/小 Boss）+ 1 场可重复悬赏、2 个奇遇、纹耀/战器/护具/佩饰/脉兽/可研习脉术 |
| `dlc/边陲烽火.kuiba.json` | 外部 DLC | 独立短篇章 `dlc_bianfeng`：2 步、2 场战斗、2 件装备、1 个新物品、1 个奇遇 |
| `docs/_previews/dlc/minimal.kuiba.json` | 最小示例 | 1 张地图、1 个地点、1 场战斗、1 份奖励，可整份复制改成自己的包 |

配套脚本（都在 `docs/_previews/dlc/`，不参与构建）：

| 脚本 | 作用 |
|---|---|
| `validate-dlc.mjs` | 内置包 `buildCatalog+validateCatalog`、外部包 `validateDlcText`、`getActiveCatalog()` 可查性、进入/停用/读档恢复、文本量统计；结果写入 `validate-report.txt` |
| `simulate-dlc.mjs` | 用**真实 `BattleEngine` 自动战斗**把两个 DLC 从进入到通关完整跑一遍（含奇遇、悬赏、研习、装备、读档回退）；结果写入 `simulate-report.txt` |
| `e2e-dlc.mjs` | Playwright + Edge 浏览器冒烟：DLC 面板、导入外部包、进入章节、地图/地点热点、离开篇章、脉兽面板显示「星鳐」；截图 `e2e_*.png`、报告 `e2e-report.txt`（需要 4173 端口有最新 `dist`） |

---

## 1. 架构与数据流

### 1.1 相关文件

| 文件 | 职责 |
|---|---|
| `src/core/types.ts` | 唯一数据契约：`ContentPack` / `DlcFile` / `ChapterDef` / `Scene` / `Condition` / `Action` / 敌人·脉术·装备·脉兽等 |
| `src/core/catalog.ts` | `buildCatalog(packs)` 合并目录（同类别 ID 冲突直接抛错）；`validateCatalog(catalog)` 引用完整性校验（`error` / `warning`） |
| `src/core/dlc.ts` | 启用状态、外部包存取、`validateDlcText`、`installDlcFromText`、`removeExternalDlc`、`setDlcEnabled`、`getActiveCatalog`、`activateDlcFromSave` |
| `src/core/progression.ts` | `startDlcChapter` / `completeCurrentStep` / `leaveDlcChapter` / `getDlcEntries` / `evaluateCondition` / `applyActions` / `learnOrUpgradeSkill` 等 |
| `src/core/save.ts` | 存档读写；`repairLoadedState` 让旧档/缺 DLC 的档安全回退 |
| `src/ui/app.ts` | `enterDlcChapter`、`leaveCurrentDlc`、`loadSlot`（读档恢复 DLC）、`finishStoryStep`（通关展示与自动回主线） |
| `src/ui/panels-meta.ts` | `openDlc`（DLC 管理/导入/启停/进入）、`openAtlas`（行旅舆图里的 DLC 卡片） |
| `src/content/dlc/index.ts` | `BUILTIN_DLC_PACKS`：内置 DLC 注册表 |
| `src/content/dlc/starsea.ts` | 内置示例包 |
| `dlc/*.kuiba.json` | 外部示例（`npm run build` 会把 `dlc/` 原样复制进 `dist/dlc/`，随完整版分发） |
| `docs/_previews/dlc/` | 校验 / 模拟 / E2E 脚本与报告、截图、最小示例 |

### 1.2 两条加载链路

```
外部包：.kuiba.json 文本
  → validateDlcText(text)            # 解析 → 结构检查 → 依赖检查 → 合并全目录校验
  → installDlcFromText(text)         # 写入 localStorage：kuiba:dlc:external / kuiba:dlc:enabled
  → getActiveCatalog() = buildCatalog(getEnabledPacks())   # BASE_PACK + 已启用 DLC
  → app.catalog（界面、存档、战斗全部读它）

内置包：src/content/dlc/*.ts
  → BUILTIN_DLC_PACKS
  → 全新环境 getEnabledDlcIds() 默认返回全部内置 id
  → getActiveCatalog() 同上
```

启用状态（`src/core/dlc.ts`）：

- `kuiba:dlc:external`：`{ [meta.id]: DlcFile }`，已安装的外部包（**未启用也会留在里面**）。
- `kuiba:dlc:enabled`：`string[]`，全局启用列表。**没有这个 key 时**（全新环境）默认启用全部内置 DLC；一旦写入（启用/停用/导入都会写），就以写入的列表为准。
- 存档里另有一份 `state.enabledDlc`，供 `getDlcEntries`（能否进入）与读档恢复使用；DLC 面板每次启停后会 `app.state.enabledDlc = getEnabledDlcIds()` 并立即存档。
- 没有 `localStorage`（如 Node 脚本）时，`dlc.ts` / `save.ts` 自动退回进程内 `Map`，所以同一份代码可以在 Node 里校验与模拟；脚本里用 `_resetDlcStateForTests()` 清空。

### 1.3 一章 DLC 的一生

```
getDlcEntries(state, catalog)          # 已启用 + 当前不在别的 DLC 中 + entryRequires 满足 → available
  → startDlcChapter(state, chapterId, catalog)
        current = { chapterId, stepIndex: 0, returnTo: { 进入前的章节/步 } }
        执行 chapter.onEnter
  → 每个 StoryStep：播放 scenes → 完成时 completeCurrentStep(state, catalog)
        step.onComplete → stepIndex + 1；最后一步：
        flags['ch:<id>:done']=true；completedChapters.push(id)；chapter.onComplete；
        kind='dlcCleared'，current 自动恢复到 returnTo（或 state.main）
  → UI：播 chapter.ending.lines → 章节结算卡「返回主线」→ 回到主线地图
```

- 进入入口：标题页/顶栏【DLC】→ 面板里的「进入篇章」；【行旅舆图】里的 DLC 卡片；通关结局页的「DLC 篇章」入口。
- 当前正在 DLC 中时：`getAccessibleChapters` 只返回这一个 DLC 章节，避免中途传回主线；DLC 面板显示「正在此篇章中 / 离开篇章」。
- `leaveDlcChapter`（离开篇章）**不保留**该 DLC 的当前步进度：回到主线后再次进入会从第 0 步开始（`completedChapters` 已记录的通关状态保留）。
- 通关后 DLC 面板显示「已了结 · 可重温」；可再次进入。

---

## 2. `.kuiba.json` 完整格式

### 2.1 顶层

```json
{
  "format": "kuiba-dlc",
  "formatVersion": 1,
  "meta": {
    "id": "your_dlc_id",
    "name": "你的 DLC 名称",
    "version": "1.0.0",
    "author": "作者名",
    "description": "一句话简介（显示在 DLC 面板卡片上）",
    "requiresDlc": ["dlc_starsea"],
    "requiresGame": "1.0.0"
  },
  "content": {
    "characters": [], "skills": [], "equipment": [], "items": [], "beasts": [],
    "enemies": [], "encounters": [], "shops": [], "maps": [], "locations": [],
    "events": [], "chapters": [], "codex": []
  }
}
```

硬性约束（`validateDlcText`）：

| 项 | 规则 | 不满足时 |
|---|---|---|
| 文件大小 | 文本 ≤ 2,500,000 字符（约 2.5 MB） | `DLC 文件过大（上限约 2.5 MB）` |
| 编码 | UTF-8、**不要 BOM**；标准 JSON（无注释、无尾逗号） | `不是合法的 JSON 文件` |
| `format` | 必须 `"kuiba-dlc"` | `format 必须为 "kuiba-dlc"` |
| `formatVersion` | 必须 `1` | `formatVersion 必须为 1` |
| `meta.id` | 2–40 位 `[a-zA-Z0-9_-]`；不能是 `base`、不能与**内置 DLC** 或**已安装外部 DLC** 重名 | `meta.id 必须是 2–40 位…` / `DLC id「…」已存在` |
| `meta.name` / `meta.version` | 非空字符串 | 对应报错 |
| `content` | 对象，且 `chapters` 至少 1 项 | `缺少 content` / `DLC 必须至少包含一个 chapters 条目` |
| 各内容数组 | 出现时必须是数组（`characters, skills, equipment, items, beasts, enemies, encounters, shops, maps, locations, events, codex`） | `content.xxx 必须是数组` |
| `meta.requiresDlc` | 数组；每项必须是已安装的 DLC id（内置或已导入外部） | `缺少前置 DLC：xxx` |

- `meta.requiresDlc`：校验时要求依赖**已安装**（不要求已启用）；导入/启用时自动把依赖一并启用；若已有启用的 DLC 依赖某包，`setDlcEnabled(id,false)` 会被拒绝（`以下 DLC 依赖它，无法停用…`）。
- `meta.requiresGame`：**仅保存与展示**，当前版本不参与校验（写在指南里只为兼容未来）。
- **更新外部 DLC**：同 id 已安装时 `validateDlcText` 会报「已存在」。先在 DLC 面板「卸载」旧包，再导入新版本（或 `removeExternalDlc(id)` 后 `installDlcFromText`）。卸载不会抹掉存档里的 flags / 物品。
- 外部包不能覆盖内置包 id（如 `dlc_starsea`）；要改内置内容，请直接改 `src/content/dlc/*.ts`。

### 2.2 `content.chapters`（核心）

```json
{
  "id": "dlc_my_story",
  "order": 102,
  "episodeLabel": "DLC 篇章",
  "title": "我的篇章",
  "subtitle": "副标题（地点/副题）",
  "tagline": "一句话点题（地图页 / 卡片上显示）",
  "description": "两三句简介（DLC 面板、地图页、回望旧卷时显示）",
  "mapId": "map_dlc_my_story",
  "startLocationId": "loc_dlc_my_story",
  "entryRequires": { "flag": "ch3_complete" },
  "onEnter": [{ "type": "flag", "key": "dlc_my_started" }],
  "onComplete": [{ "type": "flag", "key": "dlc_my_cleared" }],
  "steps": [ /* 见 2.3 */ ],
  "ending": {
    "title": "结算卡标题",
    "quote": "“结算卡引语”",
    "lines": [
      { "speaker": "narrator", "text": "通关后、结算卡之前播放的收尾对白。" }
    ]
  }
}
```

- **`kind` / `dlcId` 不用手写**：外部包 `fileToPack` 会把 `chapters[].kind` 归一为 `'dlc'`、`dlcId` 填成 `meta.id`；内置包 `normalizeDlcPack` 同样处理（TS 类型要求内置包写 `kind: 'dlc'`，`dlcId` 可写可不写——示例里显式写了）。**手写的 `kind` / `dlcId` 会被覆盖**。若外部想写 `kind`，写 `"dlc"` 即可。
- **不要设 `next`**：DLC 章节不串章。即使写了，`next` 也会被清空（`fileToPack` / `normalizeDlcPack`）；完成最后一个步骤直接返回进入前的主线位置。一个 DLC 想讲多章：在 `chapters` 里放多个条目（各有自己的 `mapId` / `startLocationId` / `order`），它们会作为独立篇章出现在 DLC 面板/舆图，玩家逐篇进入。
- `order`：DLC 列表与舆图卡片的排序（主线为 1–5；示例内置 101、外部 102）。缺省为 100。
- `episodeLabel`：章节卡与顶栏的卷名标签，缺省 `'DLC 篇章'`；示例统一用 `'DLC 篇章'`。
- `entryRequires`：`Condition`（见 §3.1）。主线章节完成时系统自动写入 `ch1_complete` … `ch5_complete` 与 `ch:<id>:done`；**DLC 完成不会自动写 `dlc_xxx_complete`**（只有 `ch:dlc_xxx:done` 与 `completedChapters`），需要自己的 flag 就写在 `onComplete`。
  - 常用：`{ "flag": "ch3_complete" }`（需先通第三章）、`{ "flag": "ch2_complete" }`。
  - 未满足时 DLC 面板/舆图显示锁定提示：`chN_complete` 有内置话术；其它 `flag` 显示「满足条件后开启（你的 flag）」。
  - 不想要门槛就整个省略 `entryRequires`。
- `onEnter`：**每次进入都执行**（含「重温此卷」）。只放幂等的 flag 设置；不要在这里发一次性奖励（会重复发）。
- `onComplete`：章节最后一步完成时执行（`completeCurrentStep` 内，先于返回主线）。
- `ending`：通关时先播 `ending.lines`（对白层，底图为该章地图 `art`），再显示章节结算卡（`title` / `quote`），按钮为「返回主线」。
- `mapId` / `startLocationId` 必填且必须存在；`startLocationId` 建议放在 `map.nodes` 里第一个节点，方便进入后直接看到「当前主线」标记。
- 章节 `id` 全局唯一（与主线及所有 DLC 的任意章节不重名，建议 `dlc_` 前缀）。

### 2.3 `steps` 与 `StoryStep`

```json
{
  "id": "dlc_my_story_s1",
  "title": "第一步标题",
  "hint": "左侧「当前主线」卡片上的可执行提示（写具体动作）",
  "locationId": "loc_dlc_my_story",
  "gate": { "condition": { "minMeridians": 6 }, "text": "需要先开启第六脉门", "action": "meridians" },
  "onComplete": [{ "type": "flag", "key": "dlc_my_scouted" }],
  "scenes": [ /* 见 §2.4 */ ]
}
```

- 步骤线性推进，不能跳步；`scenes` 全部播完才算这一步完成（战斗逃跑/中途返回标题不算）。
- `locationId` 决定「当前主线」标记与「前往」按钮去哪个地点；**必须是本章地图上的地点**（否则 `STEP_MAP` warning）。
- `gate`：可选。条件不满足时「进入主线」按钮变成「备」并引导；`action` ∈ `'meridians' | 'skills' | 'equipment' | 'beasts' | 'none'` 决定点击后打开哪个面板。DLC 里一般不需要 gate。
- `onComplete`：这一步完成时执行（如 `dlc_starsea_s1` 设置 `dlc_starsea_arrived` 解锁回澜礁节点；`dlc_bianfeng_s1` 设置 `dlc_bianfeng_scouted` 解锁断烽台节点）。
- 步骤 `id` 在章节内唯一。
- 常见写法：每步的 `scenes` = 对白 →（可选 `choice`）→ `battle` → 战后对白 → `reward`。`battle` 的 `intro` / `winLines` 已经把战前战后台词包了，不需要再拆。

### 2.4 `Scene` 六种场景

| `type` | 字段 | 说明 |
|---|---|---|
| `dialogue` | `lines: DialogueLine[]`、`bg?`、`title?` | 对白/旁白。`bg` 会切换当前底图（`bg/ch4_sea.svg` 这类相对 `assets/art/` 的路径）；**`title` 当前 UI 不渲染**，仅存数据（要标题卡请用 `title` 场景） |
| `choice` | `prompt`、`options: ChoiceOption[]` | 选项。`options[].requires` 不满足时该项**隐藏**；若全部不满足，会退化为显示全部（所以**永远留至少一个无条件选项**） |
| `battle` | `encounterId`、`intro?: DialogueLine[]`、`winLines?: DialogueLine[]` | 战前对白 → 进入战斗 → 胜利后对白。`canFlee` 字段**不生效**（见下方「坑」） |
| `reward` | `title?`、`text`（`\n\n` 分段）、`effects: Action[]` | 奖励展示 + 执行 Action。`effects` 为空会得到 `REWARD_EMPTY` warning |
| `title` | `kicker?`、`title`、`subtitle?`、`quote?`、`bg?` | 电影感标题卡（点击/空格继续） |
| `effects` | `effects: Action[]` | 静默执行 Action（toast 提示结果），无对话框 |

**DialogueLine**

```json
{ "speaker": "yunjin", "text": "台词。", "name": "覆盖显示名", "if": { "flag": "x" }, "side": "left", "portrait": "portraits/yunjin.svg" }
```

- `speaker` 必须是 `catalog.characters` 里登记过的 id（或 `narrator`）。**未登记只会得到 warning（不会中断）**，但面板名/头像会缺失，强烈建议登记。可以复用基础角色：`narrator, yunjin, qingdai, lujiu, lihan, wenxi, qiuluomu, qiheng, youmi, haixiang, baguta, milin, qinghe, peixuan, baiheng` 及无头像称谓 `villager, soldier, elder, child, healer, merchant, sailor, guard, prisoner, attendant, hermit`。
- `name` 可覆盖显示名（如 `sailor` 演「船家·阿屿」）；`side` 可把反派/特定角色放到右侧（默认只有 `lihan, peixuan, baiheng, soldier` 在右；DLC 里给 `dlc_cenyao / dlc_mingzhu` 的台词写 `"side": "right"`）。
- `if` 条件不满足时整行跳过。
- `portrait` 是相对 `assets/art/` 的路径（`portraits/xxx.svg`）；省略则用角色自己的 `portrait`，没有头像则显示文字 fallback。

**ChoiceOption**

```json
{
  "text": "选项文案",
  "requires": { "beast": "xingyao" },
  "effects": [{ "type": "flag", "key": "dlc_choice_a" }],
  "reply": [{ "speaker": "qingdai", "text": "选完之后的回应。" }],
  "hint": "小字补充（可选）"
}
```

- `effects` 在选完立刻执行；`reply` 是选完追加的对白。
- 典型用法：`requires: { "beast": "xingyao" }` 让「已契约星鳐」的玩家看到专属选项（见 `ev_dlc_shore_lamp`）；选不同选项只改 flag / 少量奖励 / 对白，不改变主线走向。

**战斗场景的结算规则**

- 胜利：继续播 `winLines` → 后续场景；战斗奖励（经验/银/脉晶/掉落/羁绊）由战斗界面自动入账。
- 逃跑：`outcome='fled'` → 整个步骤立即中止（返回地点页），不推进、无奖励 → 主线战斗请把 `encounter.canFlee` 设为 `false`。
- 失败：由战斗界面处理（重试/返回标题），不会推进。
- 未写 `encounter.canFlee` 时：`kind === 'boss'` 不可逃，其余可逃（引擎默认规则）。

**背景资源**（`bg` 与 `map.art` / `location.art` / `encounter.background` 都写相对路径 `bg/xxx.svg`）：

`bg/ch1_river.svg`、`bg/ch1_road.svg`、`bg/ch1_camp.svg`、`bg/ch2_cliff.svg`、`bg/ch2_ford.svg`、`bg/ch3_fort.svg`、`bg/ch3_city.svg`、`bg/ch3_prison.svg`、`bg/ch4_sea.svg`、`bg/ch4_village.svg`、`bg/ch5_valley.svg`、`bg/ch5_tower.svg`、`bg/ch5_stones.svg`、`bg/title.svg`、`bg/ending.svg`、`bg/emblem.svg`。  
DLC 示例全部复用现有背景（海/礁/窟用 `bg/ch4_sea.svg`，滩/村用 `bg/ch4_village.svg`；外部示例用 `bg/ch1_road.svg` / `bg/ch1_camp.svg` / `bg/ch2_cliff.svg`）。

### 2.5 `maps`（地图）

```json
{
  "id": "map_dlc_starsea",
  "chapterId": "dlc_starsea",
  "name": "星移之海",
  "subtitle": "落星滩 · 回澜礁 · 观星窟",
  "art": "bg/ch4_sea.svg",
  "desc": "地图底部的一句氛围文案。",
  "nodes": [
    { "id": "node_dlc_shore", "name": "落星滩", "subtitle": "灯还亮着的岸", "x": 22, "y": 68, "kind": "village", "locationId": "loc_dlc_shore" },
    { "id": "node_dlc_reef", "name": "回澜礁", "subtitle": "诗碑的字库", "x": 50, "y": 46, "kind": "sea", "locationId": "loc_dlc_reef", "requires": { "flag": "dlc_starsea_arrived" } }
  ],
  "paths": [["node_dlc_shore", "node_dlc_reef"]]
}
```

- **`chapterId` 必须等于 DLC 章节 id**：地图页/地点页靠它找章节，写错会显示错章节甚至回标题。
- `nodes[].x/y` 是 0–100 的百分比坐标（建议 x 15–85、y 22–82）；`kind` ∈ `village | camp | ruin | port | fort | cliff | city | sea | forge | tower | stones | hidden | road`（只影响图标）。
- `nodes[].requires`：不满足时**整个节点不显示**（`app.renderMap` 过滤）。用 flag 按步骤解锁节点很常见（例：`dlc_starsea_arrived` 解锁回澜礁、`dlc_starsea_reef_cleared` 解锁观星窟；外部示例 `dlc_bianfeng_scouted` 解锁断烽台）。
- 节点解锁前，玩家仍可通过左侧「当前主线 → 前往」或 `data-go-main` 直接进入当前步骤地点（前提是该步地点存在）；所以**即使节点被 requires 隐藏，流程也不会卡住**。
- `paths`：节点 id 对，画连线；不写则按 `nodes` 顺序串起来。写了不存在的 id 只是 `MAP_PATH` warning。
- 一张地图对应一个 `chapterId`；一个 DLC 章节建议只放一张地图（可放多张，但 `getAccessibleMaps` 以章节 `mapId` 为准）。

### 2.6 `locations`（地点）与 `hotspots`

```json
{
  "id": "loc_dlc_shore",
  "mapId": "map_dlc_starsea",
  "name": "落星滩",
  "subtitle": "灯还亮着的岸",
  "art": "bg/ch4_village.svg",
  "desc": "地点页正文。",
  "hotspots": [
    { "id": "hs_dlc_shore_forge", "name": "守碑人的旧炉", "desc": "……", "service": "forge" },
    { "id": "hs_dlc_shore_shop", "name": "旧货棚", "desc": "……", "service": "shop", "shopId": "shop_dlc_shore" },
    { "id": "hs_dlc_shore_rest", "name": "守碑人的小屋", "desc": "……", "service": "rest", "restCost": 18 },
    { "id": "hs_dlc_shore_lamp", "name": "落星滩的灯", "desc": "……", "eventId": "ev_dlc_shore_lamp", "requires": { "flag": "dlc_starsea_started" }, "repeatable": false }
  ]
}
```

- `mapId` 必须是已定义的 `maps[].id`；地点的 `art` 决定地点页底图（可与地图不同）。
- `hotspots` 每项四种形态：
  - **事件**：`eventId`（必须存在）。事件的 `requires` 与 hotspot 的 `requires` 都要满足才显示；一次性事件完成后卡片隐藏（`repeatable` 的还会显示，标「已完成 · 可再访」）。
  - **商店**：`service: 'shop'` + `shopId`（必须存在）。
  - **休息**：`service: 'rest'` + `restCost`（缺省 20；0 = 免费）。休整后下一场战斗开局给全队 20% 生命上限护盾（flag `rest_blessing`）。
  - **铸炉**：`service: 'forge'`。打开强化面板（需有 `state.silver`、`mat_iron`、`mat_ember` 与已拥有装备）。
- **热点的 `repeatable`**：可让一次性事件通过热点重复接取（`ev_dlc_starsea_hunt` 用的是事件自身 `repeatable: true`，两者任一为真即可重复；注意重复的判定与「已完成」角标都看这两个字段）。
- 没被任何 hotspot 引用、且 `hidden !== true`、`category !== '主线'` 的事件，会在其 `locationId` 地点**自动补一张热点卡**（名字取 `title`、描述取 `summary`）。所以事件必须写对 `locationId`；想要自定义卡片名/描述/前置条件，就显式写 hotspot。
- 主线步骤所在地点会**自动**出现「当前主线」入口，不要把主线步骤写成 hotspot。
- 每个地点建议 2–5 个热点；DLC 至少提供 1 处休息、1 处商店（示例还给了铸炉）。

### 2.7 `events`（支线 / 悬赏 / 奇遇 / 羁绊）

```json
{
  "id": "ev_dlc_shore_lamp",
  "title": "落星滩的灯",
  "category": "奇遇",
  "locationId": "loc_dlc_shore",
  "summary": "地图侧栏与热点上的一句话简介。",
  "requires": { "flag": "dlc_starsea_started" },
  "repeatable": false,
  "hidden": false,
  "rewardText": "兽粮 ×2、星露 ×1、脉晶 ×6、纹银 ×30、修为 ×12",
  "scenes": [ /* 同 §2.4 的 Scene 数组 */ ]
}
```

- `category` ∈ `支线 | 悬赏 | 奇遇 | 羁绊 | 主线`（DLC 里不要用「主线」；`主线` 不在地图侧栏/自动热点出现）。
- 完成时（`app.startEvent`）：非 `repeatable` 的事件写 `state.eventsDone[id] = true`、`state.flags['ev:' + id] = true`、`state.stats.sideDone += 1`；`repeatable` 不写。`rewardText` 仅用于「见闻」面板展示。
- 事件中也可以放 `battle`；逃跑/失败不会标记完成，可再次接取；完成才发奖。
- `hidden: true` 的事件不出现在地图侧栏「此卷见闻」，只能通过 hotspot 进入（适合暗线/彩蛋）。
- DLC 的「此卷见闻」列表只统计 `locationId` 落在本章地图地点上的事件（`sideEventsForChapter`），按 支线 → 悬赏 → 奇遇 → 羁绊 排序。
- 冷却/一次性：非 repeatable 事件完成后 hotspot 消失；想做可反复刷的「悬赏」，写 `repeatable: true` 并在 `reward` 里放少量奖励（示例 `ev_dlc_starsea_hunt`）。

### 2.8 `shops`（商店）

```json
{
  "id": "shop_dlc_shore",
  "name": "阿汐的旧货棚",
  "keeper": "守碑人·阿汐",
  "greeting": "店主开场白。",
  "stock": [
    { "itemId": "it_herb" },
    { "itemId": "it_dlc_xinglu" },
    { "itemId": "t_ranxi", "price": 320, "requires": { "flag": "dlc_starsea_arrived" } }
  ]
}
```

- `stock[].itemId` 可以来自 `items` 或 `equipment`（`goods` 双表）；`price` 缺省取 `item.price` / `equipment.price`（都没有则 0）。
- 一次性装备：`kind: 'equipment'` 的 item 或 `equipment` 表里的装备，买过之后对应商品会隐藏/禁用（`state.purchased['shopId:itemId']` + 已拥有检查）；消耗品/材料可重复买。
- `stock[].requires` 不满足时该商品不显示（实现上由面板过滤）。
- 商店由 `locations[].hotspots` 的 `service: 'shop'` + `shopId` 挂出。

### 2.9 `characters`（角色）与 `codex`（图鉴）

```json
{ "id": "dlc_axi", "name": "阿汐", "title": "落星滩守碑人", "faction": "星移之海", "color": "#d9b98a", "bio": "小传。" }
```

- `portrait` 可省略（省略则无头像，对话显示文字 fallback；图鉴「人物」里只要 `portrait` 或 `bio` 有其一就会作为小传卡出现；`narrator` 不进人物图鉴）。有头像时写相对路径 `portraits/xxx.svg`。
- 新角色请登记，避免 `SPEAKER` warning。`color` 用于对话名条与立绘光晕。
- 图鉴条目：

```json
{ "id": "cx_dlc_starsea", "category": "地理", "title": "星移之海", "order": 51, "requires": { "flag": "dlc_starsea_arrived" }, "text": "第一段。\n\n第二段。" }
```

  `category` ∈ `世界观 | 人物 | 地理 | 纪事`；`requires` 不满足时显示「尚未知晓」；`text` 用 `\n\n` 分段；`order` 决定排序（默认 999）。
- **`meridians` 目前不支持 DLC 新增**：`src/core/progression.ts` 直接 `import { MERIDIANS } from '../content/base/meridians.ts'`（固定十二脉门、`MeridianId` 是字面量联合类型）。DLC 的 `skills[].learn.meridians` 只能引用基础十二脉门（`lunquan, xuangu, zhaoyingfeng, kunhai, huanxue, muhuansong, linque, chengan, shenpoxu, biyuan, qiming, xinduankong`）。`ContentPack` 里虽有 `meridians?` 字段，但不要用。

---

## 3. 条件与效果

### 3.1 `Condition`

```json
{ "flag": "ch3_complete", "notFlag": "x", "minMeridians": 6, "minLevel": 10, "hasItem": "key_tidepearl", "skill": "xingchao", "beast": "xingyao", "all": [ ... ], "any": [ ... ] }
```

各字段同时出现时取**与**（全部满足）。`all` / `any` 可嵌套。任何字段都可省略；`{}` 或省略 = 恒真。

| 字段 | 判断 |
|---|---|
| `flag` / `notFlag` | `state.flags[flag]` 为真 / 为假 |
| `minMeridians` | 已开启脉门数 ≥ N（真实脉门，不含冲天槊的器脉门） |
| `minLevel` | 队伍等级 ≥ N |
| `hasItem` | `state.inventory[id] > 0`。**校验时只认 `items` 表**：`COND_ITEM` 会拒绝写在 `equipment` 表里的装备 id（即便运行期 inventory 里能查到）。装备条件请改用 flag（如奖励时设置 `dlc_xxx_has_xinghui`）。 |
| `skill` | 已学会该脉术（`state.learnedSkills`） |
| `beast` | 已契约该脉兽（`state.beasts`） |
| `all` / `any` | 全部 / 任一子条件 |

用在哪：章节 `entryRequires`、步骤 `gate.condition`、地图节点 `requires`、热点 `requires`、事件 `requires`、选项 `requires`、对白 `if`、商店条目 `requires`、图鉴 `requires`。

常用 flag 约定：

| flag | 谁设置 |
|---|---|
| `ch1_complete` … `ch5_complete` | 主线章节完成时系统自动（`completeCurrentStep`） |
| `ch:<chapterId>:done` | 任意章节（含 DLC）完成时系统自动 |
| `ev:<eventId>` | 一次性事件完成时系统自动（`app.startEvent`） |
| `dlc_starsea_started` / `dlc_starsea_arrived` / `dlc_starsea_reef_cleared` / `dlc_starsea_cleared` | 示例包的 `onEnter` / `onComplete` / 步骤 `onComplete` |
| `dlc_bianfeng_started` / `dlc_bianfeng_scouted` / `dlc_bianfeng_fire_lit` / `dlc_bianfeng_cleared` | 外部示例 |
| `rest_blessing` | 休整后系统设置，下一场战斗消耗 |

> 命名建议：flag 统一 `dlc_<id>_...` 前缀，避免与主线/其它 DLC 撞名。`flag` 的值可为 `boolean | number`；`evaluateCondition` 按真值判断。

### 3.2 `Action`（`effects` / `onEnter` / `onComplete` / `reward.effects`）

| `type` | 字段 | 效果 |
|---|---|---|
| `flag` | `key`, `value?` | 写 `state.flags[key] = value ?? true` |
| `item` | `itemId`, `qty?` | 发物品或装备。**装备**：`inventory[id] = max(1, 已有 + qty)`；若该槽位为空且原先没有，则自动装备并提示；否则只进背包。普通物品：`inventory += qty` |
| `silver` | `amount` | 纹银增减（下限 0） |
| `crystals` | `amount` | 脉晶增减（下限 0；正数计入 `crystalsEarned`） |
| `exp` | `amount` | 队伍经验，可能连升多级（`MAX_LEVEL = 20`） |
| `learnSkill` | `skillId` | 直接授技（无视研习条件，等级 1）；若脉术栏有空位会自动编入，否则提示去【脉术】编成。授予的器技不需要 `learnSkill`（装备即生效） |
| `equip` | `itemId` | 直接穿上（会先确保 `inventory[id] ≥ 1`）。适合剧情强制换装（如冲天槊） |
| `giftBeast` | `beastId` | 缔结兽契（已拥有则无事）；若当前没有出战脉兽则自动设为出战 |
| `bond` | `beastId`, `amount` | 给**已拥有**的脉兽加羁绊经验（0/30/80/150/240 → Lv.1–5；满级不再加） |
| `unlockMap` | `mapId` | 仅写 `flags['map_unlocked:<mapId>']`；当前地图可见性靠章节/节点 `requires`，一般不需要用它 |
| `note` | `text` | 弹一条提示消息 |

- 所有 `item` / `equip` / `learnSkill` / `giftBeast` / `bond` / `unlockMap` 引用的 id 都会被 `validateCatalog` 检查：不存在 → error（`ACTION_*` / `GRANT_*` / `BEAST_SKILL` …）。
- `reward` 场景的 `effects` 在玩家点「收下」时执行；`effects` 场景立即执行；`choice.options[].effects` 在选完执行；`onEnter` / `onComplete` / `step.onComplete` 由进度系统执行。
- 想「按条件发奖」：目前没有带条件的 `reward`；可用 `choice` + `requires` 隐藏某选项（见 `ev_dlc_shore_lamp` 的星鳐专属选项），或把一次性奖励拆到不同事件里。

---

## 4. 内容目录字段速查

> 完整类型见 `src/core/types.ts`；这里列出写 DLC 最常用的字段与硬约束。

### 4.1 `skills`（脉术 / 器技 / 敌方技能 / 脉兽技能）

```json
{
  "id": "xingchao", "name": "星潮引", "owner": "hero", "category": "攻击", "element": "tide",
  "cost": 26, "cooldown": 3, "target": "allEnemies", "power": 0.9,
  "desc": "显示在技能面板的说明。", "flavor": "风味引语（可选）。",
  "effects": [
    { "kind": "damage", "target": "allEnemies", "element": "tide", "power": 0.9 },
    { "kind": "status", "target": "allEnemies", "status": "weaken", "turns": 2, "chance": 0.5 },
    { "kind": "shield", "target": "allAllies", "scale": "atk", "power": 0.35 }
  ],
  "learn": { "method": "自悟", "sourceName": "引潮星纹·潮诗", "cost": 34, "meridians": ["kunhai"], "minMeridians": 6, "flag": "dlc_starsea_tidepoem", "hint": "在回澜礁听全潮诗后研习" }
}
```

- `owner`：`hero`（云烬）/ `qingdai`（青黛，一般不改）/ `beast`（脉兽技能）/ `enemy`（敌方技能）。
- `category`：`攻击 | 治疗 | 护盾 | 增益 | 削弱 | 控制 | 绝技`（仅作展示与分类）。
- `element`：`fire | tide | wind | shadow | none`；`target`：`enemy | allEnemies | ally | allAllies | self | deadAlly`；`cost` 为脉能；`cooldown` 为回合数（0 表示无冷却）。
- `effects[].kind`：`damage | heal | shield | buff | debuff | status | cleanse | dispel | mp | revive`。
  - `damage`：`power`（倍率）、`hits`（多段）、`element`、`pierce`（0–1 无视防御）、`drain`（伤害转生命比例）、`mpDrain`。
  - `heal` / `shield`：`power` + `scale`（`atk`（默认）| `def` | `maxHp` | `flat`；道具治疗通常 `flat`）。
  - `buff` / `debuff`：`stat` ∈ `atk | def | spd | crit`，`power` 为比例（0.25 = 25%），`turns`。
  - `status`：`status` ∈ `burn | poison | bleed | stun | armorDown | weaken | seal | curse | regen | haste | empower`，`turns`、`chance`（0–1，缺省 1）。
  - `cleanse` / `dispel`：`count`（最多移除几个）。
  - `mp`：`power` 为固定回复值；`revive`：`power` 为复活血量比例。
  - 每个 effect 的 `target` 可覆盖技能 `target`（如攻击技能给全队加盾，示例 `xingchao`；已支持）。
- **可研习脉术**：写 `learn`（`method` 选 `师承` / `秘卷` / `自悟` / `共鸣` / `剧情` 等，别用 `器技`）。研习门槛由 `getSkillLearnInfo` 判定：`meridians`（全部已开）+ `minMeridians` + `minLevel` + `flag` + 脉晶 `cost`。示例 `xingchao`：`meridians: ['kunhai']` + `minMeridians: 6` + `flag: 'dlc_starsea_tidepoem'` + `cost: 34`——玩家在回澜礁通关 s2 后，于【脉术】面板即可研习、编入脉术栏（最多 6 个栏位），可再花脉晶参悟到 Lv.2/Lv.3。
- **器技**（装备赋予，不占脉术栏）：`learn: { method: '器技', sourceName: '装备名', cost: 0 }` + `grantedBy: ['t_xinghui']`，同时装备的 `grantsSkills` 要包含它。装备后自动出现在战斗技能列表（source `granted`）。`grantsSkills` 与 `grantedBy` 必须互相指向，否则 `GRANT_BACKREF` warning。
- **脉兽技能**：`owner: 'beast'`，在 `beasts[].skills` 里按 `{ skillId, bond }` 引用；未被引用的脉兽技能会得到 `UNUSED_BEAST_SKILL` warning。
- **敌方技能**：`owner: 'enemy'`、`cost: 0`、`cooldown` 按需。别在敌方技能上写 `learn`。

### 4.2 `equipment`（纹耀 / 战器 / 护具 / 佩饰）

```json
{
  "id": "t_xinghui", "name": "星纹耀·引潮", "slot": "trump", "category": "纹耀", "rarity": 4, "element": "tide",
  "stats": { "atk": 8, "mp": 18, "def": 4, "spd": 2 },
  "mods": { "elementBoost": { "tide": 0.25 }, "resist": { "tide": 0.1 }, "beastBoost": 0.12 },
  "grantsSkills": ["xinghui"],
  "desc": "一段说明。", "lore": "一句引语。", "price": 0, "maxEnhance": 5
}
```

- `slot`：`trump`（纹耀）/ `weapon`（战器）/ `armor`（护具）/ `accessory`（佩饰）。
- 口径沿用主线：`category` ∈ `凡兵 | 脉器 | 纹耀战器 | 纹耀 | 凡甲 | 脉甲 | 佩饰`；`rarity` 1–5。
- `stats` 是**白值**（`hp, mp, atk, def, spd, crit` 小数, `critDmg` 倍率），强化时按 `1 + 0.1×强化等级` 放大（默认上限 5）。
- `mods` 可用键：`hpPct, mpPct, atkPct, defPct, spdPct, crit, critDmg, elementBoost{el:比例}, resist{el:比例}, skillBoost, normalBoost, healBoost, shieldBoost, mpRegen, startShield, extraMeridians, beastBoost`。
  - 例：`t_xinghui` 的 `beastBoost: 0.12` → 出战脉兽全属性 +12%；`elementBoost.tide: 0.25` → 潮属性脉术伤害 +25%；`resist.tide: 0.1` → 潮伤减免 10%。
- 新增装备**只放 `equipment` 表**（不要放 `items` 再写 `kind:'equipment'`，见 §7 坑）。`price` 用于商店标价；`price: 0` 的奖励装备可以标 0。
- 单套示例：`t_xinghui`（纹耀，s2 奖励）、`w_xingcha`（脉器·战器，s2 奖励）、`a_xing`（脉甲，s3 奖励）、`c_xingsha`（佩饰，s1 奖励）。

### 4.3 `items`（消耗品 / 材料 / 关键物品）

```json
{
  "id": "it_dlc_xinglu", "name": "星露", "kind": "consumable", "rarity": 3, "price": 92,
  "desc": "战斗中为一名同伴回复 80 点脉能。", "tag": "药品",
  "use": { "target": "ally", "effects": [{ "kind": "mp", "target": "ally", "power": 80 }], "desc": "回复 80 点脉能" }
}
```

- `kind`：`consumable | material | equipment | treasure | key`。能带进战斗用的必须有 `use`（`target` + `effects`）。`tag: '兽粮'` 的物品才能喂脉兽（喂食量按 `it_feed` 8 / `it_fruit` 24 / `it_dewbeast` 50 硬编码，新增兽粮 id 默认按 8 计算，见 `BEAST_FEED_GAIN`）。
- 装备**不要**写成 `items` 里的 `kind:'equipment'`（`item` 动作不会入账；见 §7）；`items` 表只放消耗品/材料/关键物品。

### 4.4 `beasts`（脉兽）

```json
{
  "id": "xingyao", "name": "星鳐", "epithet": "一翼引星河", "element": "tide", "role": "强攻",
  "art": "sprites/shuangxian.svg", "palette": "#8bd3c7",
  "evolved": { "name": "星穹鳐", "epithet": "双翼垂星幕", "art": "sprites/shuangxian.svg" }, "evolveBond": 4,
  "desc": "……", "lore": "……",
  "base": { "hp": 112, "mp": 56, "atk": 31, "def": 8, "spd": 19, "crit": 0.08, "critDmg": 1.55 },
  "growth": { "hp": 8.5, "mp": 3.6, "atk": 3.2, "def": 0.9, "spd": 1.0 },
  "skills": [
    { "skillId": "beast_xingyao_wing", "bond": 1 },
    { "skillId": "beast_xingyao_tide", "bond": 2 },
    { "skillId": "beast_xingyao_curtain", "bond": 3 },
    { "skillId": "beast_xingyao_ult", "bond": 5 }
  ],
  "passive": { "bond": 4, "name": "星穹", "desc": "进化为「星穹鳐」：全属性 +10%。" },
  "feedItemId": "it_feed", "maxBond": 5
}
```

- **`art` / `evolved.art` 是相对 `assets/art/` 的路径**（`sprites/xxx.svg`），与敌人 `sprite`（只写 key）不同。`evolved` 存在时必须有 `art`（否则 `BEAST_EVOLVED` error）。美工尚未产出的图可用现有图复用并在 `desc`/`lore` 说明（示例：星鳐复用 `sprites/shuangxian.svg`，以“白鹤之形”的意象写进文本）。
- 数值：`deriveBeast` 用 `base + growth × (等级 - 1)`，再乘羁绊加成（每级 +4%）、进化 ×1.1、装备 `beastBoost`。示例星鳐 5 个羁绊等级：Lv.1 基础 → Lv.2 解锁技能 2 → Lv.3 技能 3 → Lv.4 进化（+10%，并显示 passive）→ Lv.5 绝技。
- `role` ∈ `强攻 | 守护 | 治疗 | 控场`（展示用；战斗 AI 按技能效果自动决策：队友血量 <45% 且有治疗技能→治疗；否则挑伤害期望最高的技能；否则普攻）。
- `passive` **只是展示文案**：真正的机械效果只有「达到 `evolveBond` 后进化：全属性 +10%」；不要在 `passive.desc` 里承诺未实现的额外效果。
- 获得：`giftBeast`（示例在 `dlc_starsea_s1` 的奖励里）+ 可选 `bond` 追加减羁绊经验。`giftBeast` 只会在当前没有出战脉兽时自动设为出战；玩家已有出战兽时会保留原出战兽——想展示新兽，引导玩家去【脉兽】面板切换（或在剧情中自行体现）。
- 出战时需第六脉门「暮还松」开启；`xingyao` 已按 Lead 要求解除主线面板过滤：【脉兽】面板与【图鉴·脉兽】都会显示它。

### 4.5 `enemies`（敌人）

```json
{
  "id": "en_dlc_star_warden", "name": "观星使·司星 明烛", "title": "执盘之人", "element": "shadow",
  "sprite": "e_seal", "size": "elite",
  "hp": 570, "atk": 74, "def": 26, "spd": 34, "crit": 0.06, "critDmg": 1.55,
  "weakness": ["tide", "fire"], "resist": ["shadow", "tide"], "traits": ["sealImmune"],
  "skills": [
    { "skillId": "esk_dlc_star_ray", "weight": 3 },
    { "skillId": "esk_dlc_star_mark", "weight": 2 },
    { "skillId": "esk_dlc_star_shield", "weight": 2, "maxHpPct": 75 }
  ],
  "exp": 88, "silver": 62, "crystals": 8,
  "drops": [{ "itemId": "mat_iron", "chance": 0.3 }],
  "lore": "图鉴/战斗资料里的风味文字（可选）。"
}
```

- **`sprite` 只写 key**，不写路径、不带 `.svg`。现有 key：`e_blade`（刀卒）、`e_bolt`（弩手）、`e_seal`（术士）、`e_hound`（锁脉犬）、`e_shield`（重盾卫）、`e_lihan`、`e_shichong`、`e_pei`、`e_baiheng`、`e_sea`（潮魇/海兽）、`e_guardian`（阵眼傀）。未知 key 会走 `imgWithFallback` 的文字兜底（不会崩，但难看）。
- `size`：`normal | elite | boss`；`traits`：`manaBarrier`（脉障：受脉术 −30% / 受兵击 +20%）、`enrage`（残血狂暴加攻）、`regen`、`thorns`（反伤）、`sealImmune`、`stunImmune`。
- `weakness` / `resist` 是 `Element[]`；弱点伤害 ×1.25，抗性 ×0.75。
- `skills[].weight` 缺省 1；`minHpPct` / `maxHpPct` 是**自身当前 HP 百分比**门槛（0–100，如 `maxHpPct: 60` 表示自身 HP ≤60% 才可用）；`once: true` 每场一次；技能冷却按技能 `cooldown`。敌方技能 `cost` 写 0。
- 单只敌人奖励参考（DESIGN_BRIEF §5.5）：DLC 示例按「第三章末–第四章初」档位设计（见 §8 数值表）。
- `drops[].itemId` 可以是 `items` 或 `equipment`；`chance` 0–1；`qty` 缺省 1。

### 4.6 `encounters`（遭遇）

```json
{
  "id": "enc_dlc_starsea_boss", "name": "观星台·吞星", "kind": "boss",
  "enemies": ["en_dlc_star_priest", "en_dlc_tide_leviathan", "en_dlc_star_blade"],
  "background": "bg/ch4_sea.svg",
  "bonus": { "exp": 16, "silver": 20, "crystals": 5 },
  "drops": [{ "itemId": "mat_ember", "chance": 0.5 }],
  "canFlee": false, "music": "boss"
}
```

- `kind`：`story | elite | boss | hunt | trial`（影响战斗界面标签与默认音乐/可逃规则）；`enemies` 1–4 个 id（可重复）；`background` 是战斗底图（**优先于**当前场景 bg）；`bonus` 为叠加奖励；`music: 'battle' | 'boss'`。
- `canFlee` 写在这里才生效（`false` 强制不可逃；缺省时 boss 不可逃、其余可逃）。**`battle` 场景上的 `canFlee` 不被读取。**
- `intro` 字段当前 UI **不显示**；战前台词请写 `battle` 场景的 `intro`。

### 4.7 其他

- **`rarity`**：1–5 星；装备/物品图标无独立资源，UI 用字形（耀/兵/甲/佩）渲染。
- **`icon`**：类型里存在但当前 UI 未使用，可忽略。
- **`codex`** 见 §2.9；**`shops`** 见 §2.8；**`maps` / `locations`** 见 §2.5 / §2.6。

---

## 5. 校验与错误处理

### 5.1 `validateDlcText(text)` 做什么

`src/core/dlc.ts`：

1. 大小 ≤ 2,500,000 字符；`JSON.parse`；顶层必须是对象。
2. `format === 'kuiba-dlc'`、`formatVersion === 1`。
3. `meta`：`id` 正则 + 唯一性（不能 `base`、不能是内置 id、不能已安装外部 id）；`name` / `version` 非空。
4. `content` 对象、`chapters` 非空数组、其它内容字段若出现必须是数组。
5. `requiresDlc` 每一项必须已安装。
6. 章节结构：有 `steps`、有 `mapId`、有 `startLocationId`。
7. `buildCatalog([BASE_PACK, ...内置, ...已安装外部, 新包])`：
   - 同类别 ID 冲突会抛 `内容 ID 冲突：<类别>:<id> 同时出现在「A」与「B」` → 记为 error；
   - 注意合并的是**整个目录**（含所有已安装外部包，即使未启用），所以任何一个已安装包有错都会在这里被报出来。
8. `validateCatalog(catalog)` 的**全部 `error`** 都算导入失败（取前 12 条消息）；`warning` 只在无 error 时、且 `ref` 命中 `/dlc_/` 时回传（当前实现中 warning 基本不会回传，但**内置包校验请直接看 `validateCatalog` 全量结果**）。
9. 通过 → 返回 `{ ok: true, file（规范化后的 DlcFile）, pack, errors: [], warnings }`。

`installDlcFromText(text)` = `validateDlcText` + 写入 `kuiba:dlc:external` + 启用（含自动启用 `requiresDlc`）+ `invalidateDlcCatalog()`；返回 `{ ok, error?, descriptor?, warnings? }`，`error` 为最多 6 条错误用「；」拼接。UI（`openDlc` 的文件选择框）调用的就是它。

**常见错误 → 原因 → 处理**

| 报错 / 现象 | 原因 | 处理 |
|---|---|---|
| `不是合法的 JSON 文件` | 语法错误 / BOM / 注释 / 尾逗号 | 用严格 JSON；UTF-8 无 BOM；可 `node -e "JSON.parse(require('fs').readFileSync('dlc/x.kuiba.json','utf8'))"` 自检 |
| `DLC 必须至少包含一个 chapters 条目` | `content.chapters` 缺失或为空 | 至少 1 个章节 |
| `DLC id「x」已存在` | 与内置/已安装外部包重名 | 换 id；更新旧包先卸载 |
| `缺少前置 DLC：x` | `requiresDlc` 里的包没装 | 先安装/内置该前置，或去掉依赖 |
| `内容 ID 冲突：skills:xxx 同时出现在…` | 与主线/其它 DLC 撞 id | 改名（带 `dlc_` / `esk_dlc_` 前缀） |
| `遭遇 enc_x 引用了不存在的敌人 en_y` | 拼写/漏定义 | 补定义或改引用（`ENCOUNTER_ENEMY`） |
| `地点 loc_x 引用了不存在的地图 map_y` / `地图 map_x 节点 … 引用了不存在的地点` | map/location 没对齐 | 检查 `locations[].mapId`、`maps[].nodes[].locationId` 与 `map.chapterId` |
| `章节 dlc_x 引用了不存在的地图/起始地点` | `mapId` / `startLocationId` 写错 | 对应补上 / 改对 |
| `章节 dlc_x 的下一章 y 不存在` | 写了 `next` 指向不存在的章节 | DLC 不写 `next` |
| `DLC 章节 x 缺少 dlcId` | 手工构造的内置包缺 `dlc` meta 导致归一化失败 | 确保内置 pack 有 `dlc.id`；用 `normalizeDlcPack` 路径 |
| `… 使用了未登记的角色 xxx`（warning） | speaker 没在 `characters` 登记 | 在 `content.characters` 里加一条，或改用已有 id / `narrator` |
| `脉术 x 引用了不存在的脉门 y` / `装备 x 引用了不存在的技能 s` / `敌人 x 引用了不存在的技能 s` | 引用缺失 | 补定义或修正（一般由 `buildCatalog` 合并后校验） |
| `装备 x 授予 s，但该技能 grantedBy 未包含它`（warning） | `grantsSkills` 与 `grantedBy` 没对齐 | 两边互相写上 |
| `奖励场景没有任何效果`（warning） | `reward.effects` 为空 | 至少放一个 Action |
| `步骤…的地点…不在本章地图上`（warning） | `step.locationId` 不在 `chapter.mapId` 的地图里 | 改为本章地点（或检查 mapId） |
| `章节 … 没有 steps` / `步骤 ID 重复` | 结构问题 | 补齐 / 改 id |

### 5.2 内置包校验（开发期）

```js
// docs/_previews/dlc/validate-dlc.mjs 里的核心逻辑
import { BASE_PACK } from './src/content/base/index.ts';
import starseaPack from './src/content/dlc/starsea.ts';
import { buildCatalog, validateCatalog } from './src/core/catalog.ts';
import { getActiveCatalog, getEnabledDlcIds } from './src/core/dlc.ts';

const catalog = buildCatalog([BASE_PACK, starseaPack]);
const issues = validateCatalog(catalog);
const errors = issues.filter((i) => i.level === 'error');
const warnings = issues.filter((i) => i.level === 'warning');
// 目标：errors.length === 0；warning 若明显可修就修

const active = getActiveCatalog(true);   // 全新环境：内置 DLC 默认启用
// active.chapters['dlc_starsea'] / active.maps['map_dlc_starsea'] / active.beasts['xingyao'] ...
```

- 内置包不需要走 `validateDlcText`（那是外部文本导入用的）；上面的「目录合并 + 引用校验」是等价的完整校验。
- 建议同时在 Node 里跑一遍 `getActiveCatalog()` 的查表（脚本里逐项断言章节/地图/地点/敌人/遭遇/装备/脉兽/脉术/事件/商店/角色/图鉴）。
- 修改后务必 `npx tsc --noEmit`：`src/content/dlc/starsea.ts` 被 `src/content/dlc/index.ts` 引入 → 被 `core/dlc.ts` → `ui` 打包，类型错误会挡住构建。

### 5.3 命令一览

```powershell
npm run test:dlc                                         # 主项目 DLC 回归（tests/dlc-sim.mjs）：真实引擎跑内置 DLC 三步并回主线
node --no-warnings docs/_previews/dlc/validate-dlc.mjs   # 校验三包 + 查表 + 状态 + 字数；期望 ALL CHECKS PASSED
node --no-warnings docs/_previews/dlc/simulate-dlc.mjs   # 真实引擎通关模拟；期望 SIMULATION PASSED
node node_modules/typescript/bin/tsc --noEmit            # 0 错
npm run build                                            # 产出 dist（含 dlc/ 示例与 docs/）；构建前勿用旧 dist 做 E2E
node docs/_previews/dlc/e2e-dlc.mjs                      # 需 4173 端口有最新 dist；期望 E2E PASSED
```

> Node 26 访问 `localStorage` 全局会打一条 `ExperimentalWarning`，`--no-warnings` 可静音；`dlc.ts` 会自动退回内存存储，不影响结果。  
> E2E 需要 Edge（`C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe`）与已启动的 4173 服务（`npm start` / `scripts/serve.mjs`）；脚本已把 Playwright 临时目录指到 `.tmp/pw-tmp-dlc`（本机默认 Temp 可能不可写）。

---

## 6. 存档兼容与回退规则

### 6.1 存档里与 DLC 有关的字段

- `state.enabledDlc: string[]`：这份存档认可的已启用 DLC（`getDlcEntries` 用它过滤；新游戏 = `getEnabledDlcIds()`；DLC 面板启停后同步）。
- `state.current: { chapterId, stepIndex, returnTo? }`：在 DLC 中时就是 DLC 章节；`returnTo` 是进入前的位置。
- `state.completedChapters`：通关记录（含 DLC id）。`state.flags['ch:<id>:done']` 也由系统写入。
- `state.flags` / `state.inventory` / `state.learnedSkills` / `state.beasts` / `state.equipment`：DLC 发放的内容与 flag 都在这里，卸载 DLC 不会删除它们（再次装上即可继续用）。

### 6.2 读档流程（`app.loadSlot`）

```ts
const loaded = loadGame(slot);                       // normalizeState：旧档缺字段补默认（enabledDlc 缺省 []）
const warnings = activateDlcFromSave(loaded.enabledDlc ?? []).warnings;
this.catalog = getActiveCatalog();                   // 依据当前全局启用状态重建
const repaired = repairLoadedState(loaded, this.catalog,
  [...new Set([...getEnabledDlcIds(), ...(loaded.enabledDlc ?? [])])]);
this.state = repaired.state;
this.state.enabledDlc = getEnabledDlcIds();          // 以当前全局启用状态为准
```

- `activateDlcFromSave(savedIds)`：存档记录的 DLC 若**本机已安装**（内置或外部已导入），就把它加进全局启用列表；未安装的给出 warning（`存档引用的 DLC「x」未安装，相关内容已跳过。`），不报错。
- `repairLoadedState(state, catalog, installedDlcIds)`：
  1. `state.enabledDlc` 只保留 `installedDlcIds` 里有的；
  2. `main` 章节不存在时退回 `ch1`，`stepIndex` 夹到 `[0, steps.length]`；
  3. 当前章节 `catalog.chapters[current.chapterId]` 不存在 → warning `存档所在的 DLC 篇章当前未启用或未安装，已返回主线。`，`current` 退回 `main`；
  4. 当前是 DLC 但 `enabledDlc` 没包含它：若已安装 → 自动补回 `enabledDlc`（避免卡死）；否则 warning `该 DLC 篇章已不可用，已返回主线。` 并退回 `main`；
  5. `current.stepIndex` 夹到合法范围；`returnTo` 指向的章节不存在则清空，存在则夹紧；
  6. `completedChapters` 非数组则重置为 `[]`。
- 结论：**在 DLC 进行中存档 → 读档仍停在原步骤**（只要 DLC 还安装且启用）；**停用/卸载后读档 → 自动回到主线当前位置**（以 `state.main` 为准），并弹 warning toast；不会损坏存档。

### 6.3 典型场景

| 场景 | 行为 |
|---|---|
| 全新环境，从未动过 DLC 设置 | 所有内置 DLC 默认启用；外部包未安装 |
| 用户停用了某内置 DLC（或曾启用/停用任意包） | `kuiba:dlc:enabled` 已写入列表；**之后新增的内置 DLC 不会自动出现在老用户的启用列表里**（需要用户手动启用，或清掉该 key） |
| 导入外部包 | 写入已安装 + 启用（并启用 `requiresDlc`）；`app.catalog` 立即重建 |
| 外部包已安装但「停用」 | 目录里不含它（`getActiveCatalog` 只合并启用的）；DLC 面板仍显示（可再启用/卸载）；`getDlcEntries` 会把它过滤掉 |
| 在 DLC 中停用/卸载该包 | UI 禁止（`当前正在该 DLC 篇章中…`）；若通过代码强行卸载后读档，走 §6.2 回退主线 |
| 离开篇章（`leaveDlcChapter`） | 回到进入前的主线位置；本次 DLC 进度丢弃（再进从第 0 步）；已完成的章节仍记在 `completedChapters` |
| DLC 通关 | `completedChapters` 记录、`ch:<id>:done`；`current` 回 `returnTo`（主线步不变）；DLC 面板显示「已了结 · 可重温」 |
| 重温已通关 DLC | 允许；`current` 回到该 DLC 第 0 步，`returnTo` 重新记录；**步骤里的奖励会再发一次**（见 §7） |
| 旧存档（没有 `enabledDlc` 字段） | `normalizeState` 补 `[]`；`repairLoadedState` 按已安装列表恢复；不会崩 |
| 卸载被别的 DLC 依赖的包 | `removeExternalDlc` 没有强制检查依赖；请先卸载/停用依赖它的包（`setDlcEnabled(false)` 有依赖保护，`removeExternalDlc` 没有） |
| 存档引用了不存在的 skill/item/beast（如 DLC 卸载后） | 这些条目留在 `flags/inventory/learnedSkills/beasts` 中但不会出现在目录里；UI 多数按目录查找，不会崩；重新安装后恢复可用 |

### 6.4 修读/提交数据时的注意

- 不要改 `state.current.returnTo` 的语义；DLC 回主线靠它。
- 读档恢复只认已安装：**外部 DLC 换机器/换浏览器后需要重新导入**，否则读档时该 DLC 内容会跳过并 warning。
- 版本号 `meta.version` 不与存档比对；目前没有「升级迁移」钩子——更新 DLC 时请保持旧 flag / 物品 id / 章节 id 兼容（或卸载旧包重装并在新版本里做兼容逻辑，例如用 `notFlag` 做迁移判断）。
- `activateDlcFromSave` 只会「加」，不会停用任何东西。

---

## 7. 内置 vs 外部：流程与常见坑

### 7.1 两种方式对比

| | 外部导入（`.kuiba.json`） | 内置（`src/content/dlc/*.ts`） |
|---|---|---|
| 写在哪 | `dlc/你的包.kuiba.json`（构建时被复制到 `dist/dlc/`） | `src/content/dlc/你的包.ts` + 在 `index.ts` 的 `BUILTIN_DLC_PACKS` 里注册 |
| 生效方式 | 游戏内【DLC 篇章 → 导入 DLC 包】（`installDlcFromText`） | 随构建打包；全新环境默认启用 |
| 默认状态 | 未安装；导入后自动启用 | 默认启用（除非用户停用） |
| 能否卸载 | 能（DLC 面板「卸载」） | 不能卸载，可停用 |
| 存储 | `localStorage`（`kuiba:dlc:external`） | 代码/bundle |
| 校验 | `validateDlcText`（导入时自动；也可脚本调用） | `buildCatalog([BASE_PACK, ...]) + validateCatalog` |
| 类型检查 | JSON 无编译期检查 | TS 强类型 + `npx tsc --noEmit` |
| 适合 | 玩家/第三方扩展、不重编译就加内容 | 官方示例、随完整版分发、需要类型安全 |

### 7.2 新增一个内置 DLC

1. 新建 `src/content/dlc/<name>.ts`，`const pack: ContentPack = { id: 'pack_dlc_<id>', name, version, dlc: { id: '<dlc_id>', name, version, author, description }, characters?, skills?, ..., chapters: [ ... ] }; export default pack;`
   - `pack.dlc.id` 必须存在且全局唯一（不能是 `base` / 其它内置 / 已安装外部 id）。
   - 章节写 `kind: 'dlc'`（类型要求），`order`（建议 ≥ 101）、`episodeLabel: 'DLC 篇章'`、`entryRequires`，**不要 `next`**；`dlcId` 可省略（自动填 `pack.dlc.id`，示例里显式写了）。
2. 在 `src/content/dlc/index.ts` 里 `import` 并加入 `BUILTIN_DLC_PACKS`（数组顺序 = 安装/启用顺序 = DLC 面板排序）。
3. 跑 `node --no-warnings docs/_previews/dlc/validate-dlc.mjs`、`npx tsc --noEmit`；把 `starsea` 换成你的包跑一遍 `buildCatalog([BASE_PACK, pack]) + validateCatalog`。
4. 若需要把 `dlc/` 下的外部示例一起打包，确保 `npm run build` 正常（`scripts/build.mjs` 会复制 `dlc/` 与 `docs/` 到 `dist/`）。
5. 注意：**已经在浏览器里玩过的用户**若之前写过 `kuiba:dlc:enabled`，新内置 DLC 不会自动启用（见 §6.3）——发布新内置包时可提示玩家在【DLC 篇章】手动启用，或让用户在全新环境/清 key。

### 7.3 外部包导入流程（游戏内）

1. 标题页【DLC 篇章】或游戏内顶栏【DLC】打开面板 → 右上「导入 DLC 包（.kuiba.json）」→ 选择文件。
2. UI 读取文本（>2.5 MB 先拒）→ `installDlcFromText(text)`：
   - 失败：面板红字显示 `导入失败：…`（最多 6 条错误），不安装。
   - 成功：绿字 `已安装并启用「…」v…。满足进入条件后，可在【行旅舆图】或本页进入篇章。`；toast「DLC 已安装」；面板立即刷新出新卡片。
3. 卡片：`内置/导入` 徽标、名称、版本、作者/篇章数/前置依赖、启用状态、简介；章节行显示「可进入 / 尚未满足进入条件 / 正在此篇章中 / 已了结 · 可重温」；右上「停用/启用」（内置不可卸载；外部有「卸载」）。
4. 导入即写入浏览器本地存储；换浏览器/清缓存需重新导入（可把 `.kuiba.json` 文件分发给别人）。

### 7.4 常见坑（务必过一遍）

**资源路径**

- 敌人 `sprite`：**只写 key**（`"e_sea"`），不要 `"sprites/e_sea.svg"`，不要带扩展名；现有 key 见 §4.5。写错不会报错但会走文字兜底。
- 背景 `bg` / `map.art` / `location.art` / `encounter.background` / 对白 `bg` / `title.bg`：**写相对路径**（`"bg/ch4_sea.svg"`），相对于 `assets/art/`。
- 脉兽 `art` / `evolved.art`、角色 `portrait`：相对路径（`"sprites/shuangxian.svg"` / `"portraits/yunjin.svg"`）。
- 示例复用：`sprites/shuangxian.svg`（星鳐）、`sprites/e_sea.svg`、`e_seal`、`e_blade`、`e_bolt`、`e_shield`、`e_hound`；背景 `bg/ch4_sea.svg`、`bg/ch4_village.svg`、`bg/ch1_road.svg`、`bg/ch1_camp.svg`、`bg/ch2_cliff.svg`。

**章节 / 流程**

- **DLC 章节不能设 `next`**（会被清空）；`kind` / `dlcId` 会被归一化；`map.chapterId` 必须等于章节 id；`step.locationId` 必须在本章地图的地点里。
- 一个 DLC 多章 = `chapters` 多个条目，不是 `next` 串起来；各自要 `mapId` / `startLocationId` / `entryRequires`。
- 章节的 `order` 决定 DLC 列表顺序（不是数组顺序）；`episodeLabel` 不写就默认「DLC 篇章」。
- DLC 完成**不会**自动写 `dlc_xxx_complete`；需要 flag 就用 `onComplete` / `step.onComplete`。
- `entryRequires` 用主线 flag：`ch1_complete` ~ `ch5_complete`（系统写）。
- DLC 章节的 `ending.lines` 在结算卡之前播；`ending.quote/title` 显示在结算卡；按钮固定「返回主线」。
- 节点 `requires` 不满足会隐藏节点，但「当前主线 → 前往」仍可进入当前步骤地点；解锁节点常见写法：`s1.onComplete` 设 flagA → 节点 2 `requires: flagA`；`s2.onComplete` 设 flagB → 节点 3。
- 热点/事件 `requires` 用 `dlc_starsea_started`（`onEnter` 设置）这种“已进入本篇”的 flag，避免在别的章节误显示（虽然其他章节也不会列出本图地点的事件）。
- **重温已通关的 DLC**：从第 0 步重走，步骤里的 `reward` / `onComplete` 的 `item` / `exp` / `crystals` 会**再次发放**；一次性事件不会（`eventsDone` 保留）。如果担心刷奖励：把一次性大额奖励放到一次性事件；或把奖励包在 `choice` 里用 `requires: { notFlag: 'dlc_xxx_rewarded' }`（并留一个无奖励的兜底选项）。示例 `starsea` 的步骤奖励未做防重（属已知行为）。
- 主线战斗请 `canFlee: false`；`battle` 场景的 `canFlee` 不生效（见下）。
- `EncounterDef.intro` 不显示（写 `battle.intro`）；`dialogue.title` 不显示（用 `title` 场景）。
- 选项全部被 `requires` 隐藏时 UI 会退化为显示全部 → 至少留一个无条件选项。
- 战斗逃跑/失败不会完成当前 step，也不会触发 `onComplete`；玩家可重新进入该步。

**数据引用**

- **ID 全局唯一**（按类别）：`characters / skills / equipment / items / beasts / enemies / encounters / shops / maps / locations / events / chapters / codex` 各自一个命名空间；同类别跨包撞 id → `buildCatalog` 抛错，导入失败 / 校验 error。建议前缀：`dlc_`、`ev_dlc_`、`enc_dlc_`、`en_dlc_`、`esk_dlc_`、`map_dlc_`、`loc_dlc_`、`node_dlc_`、`hs_dlc_`、`shop_dlc_`、`cx_dlc_`；共享新装备/脉兽/脉术按 DESIGN_BRIEF 约定（`t_xinghui`、`w_xingcha`、`a_xing`、`c_xingsha`、`xingyao`、`xinghui`、`xingchao`）。
- **items / equipment 双表**：`item` 动作、商店、`drops`、`hasItem` 校验的 `goods()` 都同时认 `items` 与 `equipment`；但：① 新装备请只写 `equipment`；② `items` 里写 `kind: 'equipment'` 的条目不建议（`applyActions` 的 `item` 分支对 `item.kind === 'equipment'` 只提示「获得」而不写入 `inventory`，等于发了个寂寞）；③ `hasItem` 条件校验**只认 `items` 表**（写装备 id 会 `COND_ITEM` error）——用 flag 表达装备条件。
- `equip` 动作只认 `equipment`；`learnSkill` 只认 `skills`；`giftBeast` / `bond` 只认 `beasts`。
- `equipment.grantsSkills` ↔ `skills[].grantedBy` 必须双向；`grantsSkills` 引用的技能要存在。
- 脉兽的 4 个技能都要在 `beasts[].skills` 里按 `bond` 引用（否则 `UNUSED_BEAST_SKILL` warning）；`evolved` 必须带 `art`。
- `enemies[].skills`、`encounters[].enemies`、`events[].locationId`、`maps[].nodes[].locationId`、`locations[].mapId`、`locations[].hotspots[].eventId/shopId`、`choices[].effects`、`steps[].onComplete`、`chapters[].onEnter/onComplete`、`codex` 的 `requires` 全部会被校验。
- 条件 `hasItem` 只认 `items`（见上）；`minMeridians` 用真实开启脉门数；`skill` 查 `learnedSkills`；`beast` 查 `beasts`。
- 不要在 DLC 里新增 `meridians`（引擎用固定 12 门，见 §2.9）；`xingchao` 的 `learn.meridians` 用 `kunhai` + `minMeridians: 6`。
- 敌方技能 `cost` 写 0；`minHpPct`/`maxHpPct` 是**自身**血量百分比；`once` 每场一次；有 `cooldown` 的技能不要连续放（引擎会按冷却过滤）。
- 脉兽 `passive` 仅展示；真正生效的是 `evolveBond` 的 +10% 与 `beastBoost`。
- 新增「兽粮」tag 的物品喂食量默认 8（`BEAST_FEED_GAIN` 只列了 `it_feed/it_fruit/it_dewbeast`）。
- `restCost: 0` 免费休整；休整给的护盾是下一场战斗 20% 生命上限（`rest_blessing`）。
- 商店卖一次性装备：买过会隐藏/禁用；`stock[].price` 不写时取装备/物品的 `price`。
- 不要用 `unlockMap` 期望解锁地图——它只写 `map_unlocked:<id>` flag，地图可见性由章节/节点条件决定。
- `speaker` 拼写错误只 warning；但人名/头像会丢，并且 `validateDlcText` 不会报错 → 自己过一遍 `validateCatalog` 的 warning（内置包）。
- 文案中的 `\n`（JSON 里写 `\\n` 或直接 `\n` 转义）用于 `reward.text` 的分段与 `codex.text` 的 `\n\n` 分段；别写裸换行进 JSON 字符串。
- 文件别超过 2.5 MB；大段故事建议拆成多个事件/章节（面板/校验没有性能问题，但读取与维护更轻松）。
- `characters` 里给新角色写 `bio` 才会进图鉴「人物」；不写 `portrait` 时对话显示文字兜底（示例的 `dlc_axi / dlc_cenyao / dlc_mingzhu` 就是这样）。
- `flags` 用 `dlc_<id>_` 前缀，避免与主线（`ch4_arrived`、`mentor_*`、`rest_blessing`）或其它 DLC 冲突。

---

## 8. 数值参考与示例说明

### 8.1 奖励与敌人档位

主线参考区间（DESIGN_BRIEF §5.5，单只敌人）：

| 章节 | 普通 exp / 银 / 脉晶 | 精英 exp / 银 / 脉晶 | Boss exp / 银 / 脉晶 |
|---|---|---|---|
| Ch3 | 60–80 / 22–34 / 2–4 | 110–135 / 60–85 / 9–12 | 200–250 / 140–190 / 24–30 |
| Ch4 | 85–110 / 28–42 / 3–5 | 140–175 / 75–105 / 11–14 | 260–320 / 170–230 / 28–36 |

「星移之海·潮生」定位在**第三章之后、第四章之前**（`entryRequires: ch3_complete`），按 Ch3 末–Ch4 初档位并考虑 15–20 分钟的体量：

| 敌人 | 类型 | HP | ATK | 弱点 | 抗性 | exp / 银 / 脉晶 |
|---|---|---|---|---|---|---|
| 观星使·拾星人（e_bolt） | 普通 | 265 | 60 | 潮/炎 | 玄 | 50 / 24 / 3 |
| 观星使·护星卫（e_blade） | 普通 | 295 | 62 | 潮/炎 | 玄 | 52 / 26 / 3 |
| 潮生异兽·涌潮（e_sea） | 普通 | 285 | 60 | 炎/岚 | 潮 | 48 / 23 / 3 |
| 观星使·司星 明烛（e_seal） | 精英 | 570 | 74 | 潮/炎 | 玄、潮 | 88 / 62 / 8 |
| 潮生异兽·吞星（e_sea，enrage） | 精英 | 580 | 76 | 炎/岚 | 潮 | 88 / 58 / 8 |
| 岑曜（e_seal，Boss） | Boss | 980 | 80 | 潮/炎 | 玄 | 135 / 105 / 16 |

- 设计意图：**观星使（玄、弱潮/炎）** 让 DLC 的潮属性构筑（星纹耀·引潮 / 星鳐 / 星潮引）有发挥；**潮生异兽（潮、弱炎/岚）** 则要换回炎/岚脉术或兵击。Boss 带 `sealImmune + stunImmune`，半血以下有一次「星盘·归位」（加攻+盾），残血有一次「星沉潮落」（全体玄伤+减速）。
- 三场主线战斗：`enc_dlc_starsea_shoal`（杂兵 3 敌，约 865 HP）→ `enc_dlc_starsea_reef`（精英 3 敌，约 1215 HP）→ `enc_dlc_starsea_boss`（Boss 3 敌，约 1950 HP）。主线战斗 `canFlee: false`。另有可重复悬赏 `enc_dlc_starsea_hunt`（约 880 HP，`canFlee: true`，`kind: 'hunt'`）。
- 主要奖励：s1「星鳐入契」→ `giftBeast xingyao` + `bond 32` + `c_xingsha` + 8 脉晶 + 25 修为；s2「引潮星纹」→ `t_xinghui` + `w_xingcha` + flag `dlc_starsea_tidepoem`（开启 `xingchao` 研习）+ 10 脉晶 + 40 修为 + 50 银；s3 → `a_xing` + `it_dewbeast` + 12 脉晶 + 40 修为 + 70 银。奇遇/悬赏另有 `it_feed` / `it_fruit` / `mat_ember` / `it_dlc_xinglu` / 纹银 / 脉晶。
- 文字量（`validate-dlc.mjs` 统计）：**剧情正文**（对白/旁白/选项/战斗台词/奖励文本/步骤提示/事件文案/章节描述/结局）≈ **4,507 汉字**，在 4,000–5,500 目标内；设定/说明文案（装备、脉术、脉兽、敌人、图鉴、角色、地点、商店、DLC 简介等）≈ 1,637 汉字；**全包全部汉字 ≈ 6,144**。外部示例「边陲烽火」：剧情正文 ≈ 1,885、设定文案 ≈ 672、全包 ≈ 2,557 汉字。按 15–20 分钟 + 3 场战斗设计。

### 8.2 内置示例：「星移之海·潮生」（`src/content/dlc/starsea.ts`）

- **进入条件**：`entryRequires: { flag: 'ch3_complete' }`；`order: 101`；`episodeLabel: 'DLC 篇章'`；`title: '星移之海'`；`kind: 'dlc'`、`dlcId: 'dlc_starsea'`；**无 `next`**。
- **时间线**：第三章之后、第四章之前。海问香托海鸟捎来潮信，请云烬与青黛绕道星移之海，救回被潮水冲散的粼妖诗碑与「引潮星纹」，不让观星使残部拿去“排星”。（海问香本人没有露面，与第四章听潮村初见不冲突；结尾明确“下一站，听潮村”。）
- **地图/地点**：`map_dlc_starsea`（`bg/ch4_sea.svg`）；`loc_dlc_shore` 落星滩（`bg/ch4_village.svg`，铸炉/商店/休息/奇遇）、`loc_dlc_reef` 回澜礁（`bg/ch4_sea.svg`，奇遇/悬赏）、`loc_dlc_grotto` 观星窟（`bg/ch4_sea.svg`）。节点解锁：`dlc_starsea_arrived` → 回澜礁；`dlc_starsea_reef_cleared` → 观星窟。
- **三步主线**：
  1. `dlc_starsea_s1` 落星滩·潮信：对白 → 杂兵战 `enc_dlc_starsea_shoal` → 星鳐对白 → 奖励（星鳐/星砂/flag `dlc_starsea_xingyao`）；`onComplete` 设 `dlc_starsea_arrived`。
  2. `dlc_starsea_s2` 回澜礁·散碑：对白 → 精英战 `enc_dlc_starsea_reef` → 引潮星纹对白 → 奖励（`t_xinghui`/`w_xingcha`/`dlc_starsea_tidepoem`）；`onComplete` 设 `dlc_starsea_reef_cleared`。之后可在【脉术】研习 `xingchao`。
  3. `dlc_starsea_s3` 观星窟·潮落：对白 → Boss 战 `enc_dlc_starsea_boss` → 战后对白 → 回滩对白 → 奖励（`a_xing` 等）；`onComplete`（章节级）设 `dlc_starsea_cleared`；`ending`。
- **奇遇/悬赏**：`ev_dlc_shore_lamp`「落星滩的灯」（奇遇，3 选项，其中「叫星鳐引潮」需 `beast: xingyao`，给额外 4 脉晶）；`ev_dlc_reef_poem`「碑上无名的诗」（奇遇，3 种续诗选项，改 flag 与对白）；`ev_dlc_starsea_hunt`「悬赏·回澜礁的潮生异兽」（`repeatable: true`，1 场可逃战斗 + 60 银/兽粮/6 脉晶/20 修为/次）。
- **新增内容**：`t_xinghui` 星纹耀·引潮（器技 `xinghui`「引潮」：全体潮伤 + 减速 + 35% 力竭；潮伤 +25%，脉兽全属性 +12%）；`w_xingcha` 星槎刃（脉器，脉术 +18%/潮 +10%）；`a_xing` 星纱衣（脉甲，潮玄减伤 + 回能）；`c_xingsha` 星砂（佩饰，潮伤 +15%）；`it_dlc_xinglu` 星露（+80 脉能）；`xingyao` 星鳐（潮/强攻，技能 `beast_xingyao_wing` / `beast_xingyao_tide` / `beast_xingyao_curtain` / `beast_xingyao_ult`，羁绊 1/2/3/5 解锁，bond 4 进化「星穹鳐」；**art 复用 `sprites/shuangxian.svg`**，以白鹤之形演绎星鳐，desc/lore 已注明）；`xingchao` 星潮引（可研习：`kunhai` + ≥6 脉门 + `dlc_starsea_tidepoem` + 34 脉晶；全体潮伤 + 50% 力竭 + 全队护盾）。
- **敌人/技能**：6 个敌人：`en_dlc_star_acolyte`、`en_dlc_star_blade`、`en_dlc_tide_spawn`、`en_dlc_star_warden`、`en_dlc_tide_leviathan`、`en_dlc_star_priest`；12 个敌方技能 `esk_dlc_star_*` / `esk_dlc_tide_*` / `esk_dlc_cenyao_*`。
- **角色**：`dlc_axi` 阿汐、`dlc_cenyao` 岑曜、`dlc_mingzhu` 明烛（无头像，有 bio → 图鉴人物小传）；`haixiang` 只以潮信声音出现。
- **图鉴**：`cx_dlc_starsea`、`cx_dlc_xinghui`、`cx_dlc_xingyao`（按进度解锁）。
- **主要 flags**：`dlc_starsea_started`（onEnter）、`dlc_starsea_arrived`、`dlc_starsea_xingyao`、`dlc_starsea_tidepoem`、`dlc_starsea_reef_cleared`、`dlc_starsea_star_returned`、`dlc_starsea_cleared`（onComplete）；选项 flags `dlc_starsea_lamp_*` / `dlc_starsea_poem_*`；事件完成 `dlc_starsea_lamp` / `dlc_starsea_poem`。
- **注意**：`xingyao` 被 Lead 从主线【脉兽】面板过滤中移除后，现可在脉兽谱中显示、设为出战与喂养；【图鉴·脉兽】遍历全部 `catalog.beasts`，同样显示。

### 8.3 外部示例：「边陲烽火」（`dlc/边陲烽火.kuiba.json`）

- `format: 'kuiba-dlc'`、`formatVersion: 1`、`meta.id: 'bianfeng'`、version `1.0.0`、author `长夜将明制作组`。
- 章节 `dlc_bianfeng`（**故意不写 `kind`/`dlcId`/`next`**，用于演示归一化）；`order: 102`；`episodeLabel: 'DLC 篇章'`；`entryRequires: { flag: 'ch2_complete' }`；`onEnter: dlc_bianfeng_started`；`onComplete: dlc_bianfeng_cleared`。
- 地图 `map_dlc_bianfeng`（`bg/ch2_cliff.svg`）：`loc_dlc_bianfeng_village` 霜叶村（`bg/ch1_road.svg`；茶棚休息 / 货担商店 / 奇遇「霜叶村的老井」）→ `loc_dlc_bianfeng_fort` 断烽台（`bg/ch1_camp.svg`；节点需 `dlc_bianfeng_scouted`）。
- 2 步：`dlc_bianfeng_s1` 霜叶村·残兵（杂兵战 `enc_dlc_bianfeng_road`：残兵×2 + 残弩手；奖励 `c_bianfeng` 霜叶护符 + 边关金创药×2；`onComplete` 设 `dlc_bianfeng_scouted`）→ `dlc_bianfeng_s2` 断烽台·残烽（Boss 战 `enc_dlc_bianfeng_boss`：屠崖 + 残兵 + 残弩手；奖励 `w_bianfeng` 边烽刀 + 纹银/脉晶/修为；`onComplete` 设 `dlc_bianfeng_fire_lit`）；`ending`。
- 自包含内容：3 个敌人（`en_dlc_bianfeng_raider / archer / tuya`）、3 个敌方技能（`esk_dlc_bianfeng_cleave / wall / fire`）、2 件装备（`w_bianfeng` 凡兵战器、`c_bianfeng` 佩饰）、1 个新消耗品（`it_dlc_bianfeng_salve` 边关金创药，+150 生命，商店有售、敌人可掉落）、1 个奇遇（`ev_dlc_bianfeng_well`，2 选项，奖励边关金创药×2 + 6 脉晶）、1 个商店（`shop_dlc_bianfeng`）、2 个角色（`dlc_bianfeng_shuangbo` 霜伯、`dlc_bianfeng_tuya` 屠崖）、1 条图鉴（`cx_dlc_bianfeng`）。复用基础背景、`es_slash / es_bolt / es_snipe / es_heavy / es_bite` 等通用敌方技能与 `e_blade / e_bolt / e_shield` 立绘。
- 导入方式：游戏内【DLC 篇章 → 导入 DLC 包】选 `dlc/边陲烽火.kuiba.json`；`ch2_complete` 后进入。自检：`validateDlcText(fs.readFileSync('dlc/边陲烽火.kuiba.json','utf8'))` → `{ ok: true, errors: [], warnings: [] }`。

---

## 9. 如何新增一个最小 DLC（完整可复制示例）

把下面这份（与 `docs/_previews/dlc/minimal.kuiba.json` 相同，已通过 `validateDlcText`）另存为 `dlc/夜路.kuiba.json`，改掉 `meta.id` 与所有 `dlc_demo_minimal` 前缀即可开工。它演示了最小闭环：**meta → 地图 → 地点（含休息热点）→ 敌人 → 遭遇 → 章节（对白 → 战斗 → 奖励）**；进入条件复用主线 `ch1_complete`。

```json
{
  "format": "kuiba-dlc",
  "formatVersion": 1,
  "meta": {
    "id": "demo_minimal",
    "name": "最小示例·夜路",
    "version": "1.0.0",
    "author": "你的名字",
    "description": "一个最小可运行的外部 DLC：一张地图、一个地点、一场战斗、一份奖励。可整份复制后改成自己的篇章。"
  },
  "content": {
    "maps": [
      {
        "id": "map_dlc_demo_minimal",
        "chapterId": "dlc_demo_minimal",
        "name": "夜路",
        "subtitle": "官道 · 旧驿站",
        "art": "bg/ch1_road.svg",
        "desc": "一条夜路，一盏没熄的灯。",
        "nodes": [
          {
            "id": "node_dlc_demo_minimal",
            "name": "旧驿站",
            "subtitle": "灯还亮着",
            "x": 50,
            "y": 50,
            "kind": "road",
            "locationId": "loc_dlc_demo_minimal"
          }
        ]
      }
    ],
    "locations": [
      {
        "id": "loc_dlc_demo_minimal",
        "mapId": "map_dlc_demo_minimal",
        "name": "旧驿站",
        "subtitle": "灯还亮着",
        "art": "bg/ch1_road.svg",
        "desc": "官道旁的一座旧驿站，檐下挂着一盏没熄的灯。",
        "hotspots": [
          {
            "id": "hs_dlc_demo_minimal_rest",
            "name": "驿站歇脚",
            "desc": "一碗热水，一条长凳。",
            "service": "rest",
            "restCost": 0
          }
        ]
      }
    ],
    "enemies": [
      {
        "id": "en_dlc_demo_minimal_hound",
        "name": "夜路野犬",
        "element": "none",
        "sprite": "e_hound",
        "size": "normal",
        "hp": 120,
        "atk": 24,
        "def": 8,
        "spd": 14,
        "skills": [
          { "skillId": "es_bite", "weight": 3 },
          { "skillId": "es_slash", "weight": 1 }
        ],
        "exp": 30,
        "silver": 12,
        "crystals": 2
      }
    ],
    "encounters": [
      {
        "id": "enc_dlc_demo_minimal_hound",
        "name": "夜路野犬",
        "kind": "story",
        "enemies": ["en_dlc_demo_minimal_hound", "en_dlc_demo_minimal_hound"],
        "background": "bg/ch1_road.svg",
        "bonus": { "exp": 5, "silver": 5, "crystals": 1 },
        "canFlee": false,
        "music": "battle"
      }
    ],
    "chapters": [
      {
        "id": "dlc_demo_minimal",
        "order": 103,
        "episodeLabel": "DLC 篇章",
        "title": "夜路",
        "subtitle": "旧驿站",
        "tagline": "灯还亮着，路就还在。",
        "description": "一个最小可运行的外部 DLC 示例：在官道旁的旧驿站歇脚，赶走两只野犬，收下一份谢礼。",
        "mapId": "map_dlc_demo_minimal",
        "startLocationId": "loc_dlc_demo_minimal",
        "entryRequires": { "flag": "ch1_complete" },
        "onComplete": [{ "type": "flag", "key": "dlc_demo_minimal_cleared" }],
        "steps": [
          {
            "id": "dlc_demo_minimal_s1",
            "title": "旧驿站·夜路",
            "hint": "在旧驿站听听风声，赶走拦路的野犬。",
            "locationId": "loc_dlc_demo_minimal",
            "scenes": [
              {
                "type": "dialogue",
                "bg": "bg/ch1_road.svg",
                "title": "旧驿站",
                "lines": [
                  { "speaker": "narrator", "text": "官道旁有一座旧驿站。檐下的灯还亮着，灯下蹲着两条野犬，正龇着牙看人。" },
                  { "speaker": "yunjin", "text": "……借个宿，还得先打过看门的。" },
                  { "speaker": "qingdai", "text": "少废话。你左我右。" }
                ]
              },
              {
                "type": "battle",
                "encounterId": "enc_dlc_demo_minimal_hound",
                "intro": [{ "speaker": "narrator", "text": "野犬低吼一声，一左一右扑了上来。" }],
                "winLines": [{ "speaker": "narrator", "text": "两条野犬夹着尾巴钻进了林子。驿站的灯晃了晃，又稳住了。" }]
              },
              {
                "type": "reward",
                "title": "驿站的谢礼",
                "text": "驿站的老掌柜从灶间探出头，塞来一瓶伤药：“出门在外，用得着。”\n\n获得「回春丹」×1、脉晶 ×4。",
                "effects": [
                  { "type": "item", "itemId": "it_pill", "qty": 1 },
                  { "type": "crystals", "amount": 4 }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

**改成你自己的 DLC：**

1. `meta.id` 改成唯一 id（如 `my_story`）；`name/version/author/description` 改掉。
2. 全文替换 `dlc_demo_minimal` → `dlc_<你的 id>`；`map_dlc_demo_minimal` / `loc_...` / `node_...` / `en_...` / `enc_...` / `hs_...` 一并改成带前缀且全局唯一的 id（不要与主线、starsea、bianfeng 撞）。
3. 选一张现有 `bg`（或自己新增到 `assets/art/bg/`——美术归美术同事）；改地点/节点坐标与文案。
4. 想加商店/奇遇/新技能/装备/脉兽：按 §2/§4 加数组，并在 `hotspots` / `effects` / `enemies[].skills` 里引用。
5. 想加第 2 步：在 `steps` 里再加一个 `{ id, title, hint, locationId, scenes, onComplete }`；节点按需要加 `requires`；记住 **DLC 不写 `next`**。
6. 导入/校验：`node --no-warnings docs/_previews/dlc/validate-dlc.mjs`（把 `minimal.kuiba.json` 换成你的文件或直接调 `validateDlcText`）→ 游戏内【DLC 篇章】导入。

---

## 10. 测试清单

### 10.1 自动化（提交前必跑）

- [ ] `node --no-warnings docs/_previews/dlc/validate-dlc.mjs` → `ALL CHECKS PASSED`（内置 `buildCatalog+validateCatalog` 0 error / 0 warning；外部 `validateDlcText` ok=true、0 error；`getActiveCatalog` 查表齐全；进入/停用/读档恢复断言通过）。
- [ ] `node --no-warnings docs/_previews/dlc/simulate-dlc.mjs` → `SIMULATION PASSED`（真实引擎自动打完 3+1 场战斗；奇遇选项；星潮引研习；星纹耀装备；读取/停用回退；自动回主线；外部包同样通关）。
- [ ] `node node_modules/typescript/bin/tsc --noEmit` → 退出码 0。
- [ ] `npm run build`（或 Lead 的构建）→ 确认 `dist/dlc/边陲烽火.kuiba.json` 与 `dist/docs/DLC_开发指南.md` 已随构建产出；`node docs/_previews/dlc/e2e-dlc.mjs` → `E2E PASSED`（需要 4173 服务与最新 dist）。
- [ ] 负例：空 chapters / 非法 JSON 被 `validateDlcText` 拒绝（`validate-dlc.mjs` 已覆盖）。

### 10.2 手动 / 浏览器走查

- [ ] 全新环境（清 localStorage）：标题 →【DLC 篇章】只看到内置包且默认「已启用」；【进入篇章】在未满足 `entryRequires` 时显示锁定原因（`完成第三章后开启`）。
- [ ] 导入外部包：选文件 → 绿字提示 → 两张卡片（内置/导入徽标）；关闭重开面板仍在（localStorage）；刷新页面后仍在。
- [ ] 满足 `ch3_complete` 后：DLC 面板/舆图卡片可进入 → 章节卡（DLC 篇章 · 星移之海）→ 地图只见落星滩 → 地点：铸炉/商店/休息/奇遇 4 个热点都能打开（商店有星露、铸炉可强化、休息扣 18 银/加护盾、奇遇走完拿奖励）。
- [ ] 走完 s1：选项切换（星鳐选项在未契约时隐藏）；战斗不可逃；奖励发星鳐/星砂；结束后回地图，回澜礁节点出现、当前主线指向 s2；【脉兽】面板出现星鳐且可选中/出战/喂养；【图鉴·脉兽】出现星鳐。
- [ ] 走完 s2：奖励发星纹耀·引潮/星槎刃；【脉术】面板出现「星潮引」且可研习、可编入；【行囊】能装备星纹耀并看到器技「引潮」；【图鉴·见闻】解锁「星移之海」。
- [ ] 走完 s3：Boss 战（吞星/岑曜/护星卫）；结算卡标题/引语；自动回主线 ch4 原步；`completedChapters` 含 `dlc_starsea`；DLC 面板显示「已了结 · 可重温」；再次进入从第 0 步开始。
- [ ] 事件/悬赏：`ev_dlc_reef_poem` 三选项；`ev_dlc_starsea_hunt` 可重复接取并每次发奖；`ev_dlc_shore_lamp` 完成后热点消失（非 repeatable）。
- [ ] 存档：DLC 中途【存档】→ 标题【读取存档】→ 回到原步；停用/卸载后读该档 → 回退主线并提示；重新启用后再读 → 正常。
- [ ] 外部包：ch2 完成后可进入霜叶村 → 断烽台；Boss 后自动回 ch3；再次读档正常；卸载后读该档回退主线。
- [ ] 旧档兼容：读一个没有 `enabledDlc` 的旧存档不报错。

### 10.3 内容自查

- [ ] 没有空 `effects` 的 `reward`；没有未登记 speaker；没有未使用的脉兽技能；`grantsSkills` ↔ `grantedBy` 对得上。
- [ ] 每个地图节点/地点/事件/热点/章节引用都指对；`map.chapterId`、`locations[].mapId`、`steps[].locationId` 对齐。
- [ ] 所有 ID 带前缀且唯一；`t_xinghui/w_xingcha/a_xing/c_xingsha/xingyao/xinghui/xingchao` 与 DESIGN_BRIEF 约定一致。
- [ ] 敌人的 `sprite` 是 key（`e_*`）；背景是 `bg/*.svg` 相对路径；脉兽 `art` 是 `sprites/*.svg`。
- [ ] 数值：普通/精英/Boss 的 HP/ATK/奖励不越档；DLC 主要奖励（纹耀/战器/护具/佩饰/脉兽/脉术）都在步骤或事件里拿得到；主线战斗 `canFlee: false`。
- [ ] 文本：无 emoji / 现代网络梗；云烬/青黛/阿汐/岑曜/明烛口吻一致；与主线 ch3→ch4 的时间线不冲突；不引用 ch4 之后才有的 flag/物品。
- [ ] 事件 `summary` / `rewardText`、图鉴 `requires`、`codex.text` 的 `\n\n` 分段正常显示。

---

## 11. 当前状态与已知事项

- **已验证**（主项目回归 `npm run test:dlc` = `tests/dlc-sim.mjs`；扩展脚本与报告 `docs/_previews/dlc/validate-report.txt`、`simulate-report.txt`、`e2e-report.txt`）：
  - 主项目回归 `tests/dlc-sim.mjs`（晚期存档夹具 Lv.18 / 10 门 / 标准难度，seed 11）：内置 DLC 三步全通，三场 2 / 2 / 3 回合（云烬 100% HP），等级 18→19→20，结束后 `current` 回到 ch5 原步骤（`completedChapters` 含 `dlc_starsea`）；退出码 0。
  - 内置 starsea：`validateCatalog` **0 error / 0 warning**；`buildCatalog([BASE_PACK, starsea])` + `getActiveCatalog()` 各表可查；`ch3_complete` 进入 → 三步通关 → 自动回 ch4；约 3 回合 / 4 回合 / 5–8 回合（标准难度、人工构造 Lv.11/7 脉门存档、自动策略）打完三场主线。
  - 外部 bianfeng：`validateDlcText` **ok=true, 0 error, 0 warning**；`installDlcFromText` 后 `getActiveCatalog()` 可查；`ch2_complete` 进入 → 两场战斗通关 → 自动回 ch3。
  - 最小示例 minimal：`validateDlcText` **ok=true, 0 error, 0 warning**。
  - 浏览器 E2E：DLC 面板 / 导入 / 进入 / 热点 / 离开篇章 / 脉兽面板显示「星鳐」全 PASS，无页面报错。
- **已知行为（非 bug，写内容时可规避）**：
  - 重温已通关 DLC 会重发步骤奖励（§6.3 / §7.4）。
  - 外部包同 id 不能直接覆盖更新，需先卸载（§2.1）。
  - 移除被依赖的外部包时 `removeExternalDlc` 不检查依赖（§6.3）。
  - `passive` 仅展示；`dialogue.title`、`EncounterDef.intro`、`battle.canFlee` 不被 UI/引擎读取（§7.4）。
  - `hasItem` 不能用于装备；`items.kind='equipment'` 不入账（§7.4）。
  - `xingyao` 已可从【脉兽】面板正常显示（Lead 已移除原主线过滤）；【图鉴·脉兽】本来就遍历全部 `catalog.beasts`。
- **依赖与边界**：
  - 美术 `assets/art/sprites/*.svg` 由 art 同事产出；若某 key 对应文件暂缺，UI 会走 `imgWithFallback` 文字兜底，不影响流程。星鳐复用 `sprites/shuangxian.svg`。
  - 本指南描述的均为当前代码行为；若 `src/core/dlc.ts`、`catalog.ts`、进度/存档逻辑改动，请同步更新本文件与 `docs/_previews/dlc/*` 校验脚本。

---

*最后更新：随内置「星移之海·潮生」、外部「边陲烽火」与校验/模拟/E2E 脚本一并交付。*
