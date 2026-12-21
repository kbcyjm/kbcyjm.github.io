# 《魁拔：长夜将明》完整版 v1.0 · QA 验收报告

> **历史报告说明**：本文件记录 v1.0.0 基线的验收快照（此前“未做手柄与触屏适配”等结论仅适用于 v1.0）。v1.1.0 多端输入适配的测试、截图与未覆盖项见 [QA_REPORT_V1.1.md](QA_REPORT_V1.1.md)；版本策略见 [版本管理.md](版本管理.md)。

> 报告时间：**2026-12-21 11:06（Asia/Shanghai）** ｜ 范围：主项目 `E:\AI开发游戏\魁拔`（完整版；原演示片段已独立成项目，本仓库不含其入口/预设/代码）
>
> **最终内容快照**：`fbedb47b8ce8dfaf`（`ch1`/`ch3`/`ch4` 定稿后的冻结内容；ch3 8,317 字、ch4 7,493 字）。若之后内容再修改，请以最新校验与测试结果为准。
>
> **一句话结论**：内容校验 **0 error / 0 warning**；类型检查 0 错；战斗引擎单测 **64/64**；战役自动模拟 **15/15 通关、525 场战斗全胜、0 重试/0 阵亡**；浏览器 E2E **107 PASS / 0 FAIL / 6 INFO**（113 条断言，0 pageerror / 0 资源 404 / 0 点击兜底）；`file://` 直开通过；DLC 校验 / 模拟通过。**未发现阻断问题，当前构建可交付。** 已知问题集中在标准难度偏松、经验在第四章封顶、休整性价比过高、Ch2 六门预算紧等**调优项**与少量 UX 观察项，均如实记录、定稿未修改数值。

## 一、测试矩阵（最终结果）

| 项目 | 命令 | 结果 | 证据 |
|---|---|---|---|
| 类型检查 | `npm run typecheck` | 0 错 | 2026-12-21 11:06 复跑 |
| 战斗引擎单元测试 | `npm test` | **64 / 64** 通过，0 失败 | `tests/battle.test.ts`；11:06 复跑 |
| 内容校验 | `node scripts/validate-content.mjs` | **error 0 / warning 0**；目录 6 章 / 6 地图 / 18 地点 / 25 事件 / 39 遭遇 / 54 敌人 / 145 脉术 / 31 装备 / 19 物品 / 5 脉兽 / 7 商店；136 flag 设置、58 读取，全部落点 | `docs/_qa/_validate-latest.txt`（11:06） |
| 战役自动模拟 | `npm run test:sim` | **15 / 15 通关**（3 策略 × 5 种子，标准难度）；**525 场战斗全胜**（每 run 35 = 主线 27 + 一次性支线 3 + 悬赏 5）；8 Boss × 15 = **120/120 首试通过**；0 失败 / 0 重试 / 0 阵亡；17/17 一次性事件 + 5/5 悬赏 | `docs/_qa/campaign-sim-report.md`（快照 `fbedb47b`，11:06）、`docs/_qa/campaign-sim-data.json`、`tests/campaign-sim.mjs` |
| 浏览器 E2E | `npm run test:e2e` | **107 PASS / 0 FAIL / 6 INFO / 0 SKIP**（113 条断言），exit 0，126.3 秒；0 pageerror / 0 非资源 console.error / 0 资源 404；0 次真实点击 DOM 兜底；34 项布局检查全过 | `docs/_qa/e2e-report.md`、`docs/_previews/e2e/results.json`、`run.log`、65 张 `main_*.png`、`tests/e2e.mjs` |
| DLC 专项校验 | `node docs/_previews/dlc/validate-dlc.mjs` | **ALL CHECKS PASSED**：内置星移之海 + 外部边陲烽火 + 最小示例均 0 error / 0 warning；导入/启停/存档回退通过 | `docs/_previews/dlc/validate-report.txt` |
| DLC 自动通关 | `npm run test:dlc` | 星移之海：Lv.18 与「Lv.12 / 8 门」两种状态均 3 战全胜（Lv.18 为 2/2/3 回合；Lv.12 为 2/4/6 回合）并自动回主线；边陲烽火 2 战通过 | `tests/dlc-sim.mjs`、`docs/_qa/_dlc-sim-latest.txt` |
| DLC 专用 E2E | `node docs/_previews/dlc/e2e-dlc.mjs` | **E2E PASSED**：DLC 面板、外部导入、进入/离开星移之海与边陲烽火、脉兽星鳐可见可选 | `docs/_previews/dlc/e2e-report.txt` 与 12 张截图（较早轮；最终主 E2E 已复验导入/进入/离开） |
| 离线 `file://` | E2E G10 + 独立冒烟 | 标题（无 demo 入口）→ 开始旅程 → 章节简介 → 第一章地图；本地字体/背景/存档正常；0 报错、0 失败请求 | `docs/_qa/e2e-report.md` §3；`docs/_qa/file-smoke-main.png` |
| 美术资源 | — | 16 场景（含标题/结局/纹章）+ 14 头像 + 18 战斗立绘 = **48 张原创 SVG**；E2E 0 资源 404 | `assets/art/**`、`docs/_previews/cast/`、`docs/_previews/scenes/` |

## 二、环境与构建

- 环境：Node.js **v26.15.0**（原生 TypeScript 类型擦除运行 `.ts` 测试）、npm 11；Windows 11 x64；Edge **159.0.4402.72** headless（playwright-core）；README/QA 截图在 1600×900 与 1366×768 视口采集。
- 构建：`npm run build` → `dist/`（约 45.5 MB，含字体与美术）；`game.js` 约 681 KB、`styles.css` 约 217 KB；`dist/` 自带 `启动游戏.bat`、README、正式 Markdown 文档；无运行时网络请求。
- 静态服务：`node scripts/serve.mjs`（默认 `http://127.0.0.1:4173`）；`npm run dev` 先构建再启动。
- 本轮变更：演示片段已拆为独立项目并从主项目移除（`src/core/presets.ts`、DEMO 菜单/面板/样式/存档标记/文案，及对应 E2E 断言）；`tests/e2e.mjs` 重写为完整版专用回归；`tests/dlc-sim.mjs` 改用测试夹具 `tests/fixtures/late-game-state.mjs`；README/设计/玩法文档同步去演示化。无玩法数值或主线内容改动（ch2 仅删一条注释）。

## 三、内容与体量（最终）

| 章 | 正文（含章节结尾与支线） | 主线 / 支线 | 步骤 | 主线战 | 支线/悬赏 |
|---|---|---:|---:|---:|---:|
| 第一章 烬河残夜 | 6,975 | 5,920 / 1,055 | 4 | 4 | 3 |
| 第二章 赤崖听潮 | 7,979 | 6,462 / 1,517 | 5 | 6 | 4 |
| 第三章 雾堡夜话 | 8,317 | 6,396 / 1,921 | 5 | 5 | 4 |
| 第四章 万诗潮生 | 7,493 | 5,225 / 2,268 | 4 | 5 | 6 |
| 第五章 冲天 | 10,733 | 8,242 / 2,491 | 5 | 7 | 5 |
| **主线小计** | **41,497** | **32,245 / 9,252** | **23** | **27** | **22** |
| 内置 DLC 星移之海 | 4,230 | 3,226 / 1,004 | 3 | 3（+1 悬赏） | 3 |
| **合计** | **45,727** | — | **26** | **30（+6 悬赏）** | **25** |

- 全目录 39 遭遇 = 主线 30（五章 27 + DLC 3）+ 一次性支线 3 + 可重复悬赏 6（主线 5 + DLC 1）；类型 `story 14 / boss 9 / hunt 8 / trial 3 / elite 5`。
- 图鉴 38 条；角色 29（含 DLC 3 人）；DLC 外部示例「边陲烽火」额外 1 章 / 2 地点 / 2 战 / 1 奇遇 / 2 装备 / 1 物品，正文约 1,885 字。
- 美术：48 张原创 SVG（3.3 MB）；音频：WebAudio 实时合成五声音阶配乐与音效（无录音素材）。

## 四、E2E 覆盖摘要（107 PASS / 0 FAIL）

| 分组 | 覆盖 | 通过 |
|---|---|---:|
| G1 标题 | 无存档标题、主按钮「开始旅程」、DLC/设置/制作声明；无演示入口/残留；布局 | 7 |
| G2 ch1_s1 | 新游戏→简介→地图→烬河集→对白/字幕/奖励→首战（物品/脉术/守势/兵击/目标）→胜利→step 0→1、flags/资源增长 | 10 |
| G3 ch1_s2 | 旧铸道→3 选项首次抉择→`ch1_asked_name`→油纸包奖励→2 战全胜→step 2 与 flags | 3 |
| G4 面板（真实新游戏） | 行囊换装/物品页、脉门 2→3（晶 62→50）、研习迎风步（晶 50→32）、脉兽、图鉴、见闻、舆图、布局 | 26 |
| G5 中盘注入（ch1_complete + 赤崖营） | 脉兽喂食/切换、商肆、铸炉 +1、多章舆图回望/回卷 | 15 |
| G6 存档 | 槽 2 保存→改状态→读档→回标题读槽 2→刷新→继续旅程 | 8 |
| G7 DLC | 面板、内置启停/进入/离开、外部 `边陲烽火.kuiba.json` 导入/进入/离开 | 9 |
| G8 结局（1600） | 状态注入结局页、统计/按钮/名单/无演示残留、继续探索、回标题、DLC 按钮 | 5 |
| G9 1366×768 | 新游戏 ch1_s1（含首战）→行囊→ch1_s2 首次抉择→结局页布局/点击 | 13 |
| G10 `file://` | 直接打开 dist：标题→开始旅程→简介→地图；无演示入口 | 4 |
| G0 全局 | pageerror/console/404、真实点击、34 项布局、动作覆盖、无演示残留检查 | 7 |

- 自动对局 4 场 4 胜（0 战败重试）：兵击 1、目标选择 13、脉术 16、物品 4、守势 4。唤兽/脉门全开在 ch1 早期尚未解锁（非断言项；完整版后者由引擎模拟与终章/测试夹具覆盖）。
- 状态注入（测试夹具，非游戏功能）：中盘（ch1_complete + 赤崖营）、DLC 条件（ch2/ch3 flags）、结局（completedChapters）与行囊备用装备注入，均在 E2E 报告 INFO 中标注。
- 详细清单、失败修复记录与未覆盖项见 [docs/_qa/e2e-report.md](_qa/e2e-report.md)。

## 五、缺陷与修复记录

### 5.1 本轮（拆分重构）修复/变更

| 项 | 处理 | 验证 |
|---|---|---|
| 主项目移除演示入口/预设/样式/存档标记/文案 | 删除 `src/core/presets.ts`、`startDemo`、DEMO 面板与菜单、`.demo-*`/`.demo-pill`/`.tag--demo` 样式、`GameState.preset`/`SaveMeta.preset` 等；关于页、标题、meta 改完整版口径 | E2E `T-02`、`C-08`、`C-09`；页面级 0 残留；README/设计/玩法文档同步 |
| `tests/e2e.mjs` 依赖旧演示预设 | 重写为完整版专用（113 断言）；修复 3 处测试自身断言/时序（N-11 手动选择与 `adv.choices` 重复要求；N-13 误用 `adv.battles` 而非 `adv.battleCount`；1366 结局注入前未清理正在播放的 scene overlay）并补充首战兵击覆盖 | 107/0/6；详见 E2E 报告 §4 |
| `tests/dlc-sim.mjs` 依赖旧预设 | 新增 `tests/fixtures/late-game-state.mjs`（仅测试夹具）构造 Lv.18 十脉门状态；保留 Lv.12 中盘模式 | `npm run test:dlc` 两种状态均通过 |
| 文档与截图残留演示内容 | README/设计/玩法/QA/DLC 指南去演示化；主 E2E 重拍 `main_*` 截图并清理旧图；演示版截图/文档归属独立项目 | 文档扫描 + E2E `C-08/C-09` |

### 5.2 内容/系统既有修复（并入最终构建）

- 基础内容包此前未合并五章：已修复，`BASE_PACK` 含五章 + 共享目录；新游戏可正常进入第一章。
- 装备/商店/掉落/奖励对 `equipment` 的兼容；`rest_blessing` 护盾（20%）接入 `createBattleSetup` 并在战果后清除。
- 青黛封脉提示与机制不符：改为「兵击不受封脉所阻；被封脉时仍可用兵击、物品或守势（守势回脉 +12）」。
- 兵击提示：改为如实的「攒势 +15（云烬）/ +8（青黛）」与顶部「兵击攒势 +15、脉术攒势 +20；守势回脉 +12 并减伤 50%」。
- 关于页文档路径：`docs/设计文档.md` → `docs/游戏设计文档.md`，并补 `docs/玩法说明.md`。
- `ev_ch4_song` 奖励文案（纹银 ×70）与实际动作（60）：文案统一为 **60**。
- `ev_ch5_hunt` 增加 `requires: ch5_chaotian_forged`，避免刚入第五章误接偏硬悬赏。
- 脉门面板新增修行提醒：第二章「听脉崖·兽契」需先开至第六门「暮还松」，第 3–6 门共需 102 脉晶。
- DLC 脉兽/图鉴过滤、DLC 脚注、战斗日志位置、toast 在场景/面板间的清理、弹窗/面板层叠与 1366 布局等。

### 5.3 已知调优项（未修改数值；见战役模拟报告 §9）

1. **标准难度偏松、难度分布不均**：会整备/清支线的自动策略 15/15 全胜、Boss 120/120 首试；压力尖峰是 ch4 普通战「噬岸之潮」等而非 Boss（ch4 已在定稿前小幅下调该处敌人数值，最低友方 HP 由 37% 提升至 44%）。
2. **经验过饱和**：三策略均在 ch4 `ev_ch4_song` 后到 Lv.20，Ch5 无升级；静态经验含支线 10,525 vs 升满 4,104。建议全局经验 ×0.42–0.48 或拉长曲线，并重新平衡难度。
3. **休整性价比高**：真实 `restCost` 12/20/0/20/30，20% 全队护盾偏便宜；ch3 免费属内容设定（「灵山军的床铺不收钱」）。建议提价或护盾降至 10–12%。
4. **Ch2 s2 六门预算紧**：仅主线余 1–4 晶；清支线/悬赏后余 61–64。已在脉门面板加提醒；可回旧章补支线/悬赏，非死锁。建议或增补脉晶或进一步提示。
5. **银两/药品后期过剩**：静态银两约 6,717；Ch5 收入 3,196 vs 支出约 240；回春散/还魂香使用率低。若以铸炉为主要消耗可缓解，否则建议下调 ch5 奖励或药品掉率。
6. **重复赠送青纹耀·听泉**（`ev_ch1_lantern` 与 `ev_ch2_wenxi` 各 1 件）：不阻断，保留为内容观察。

### 5.4 UX / 覆盖观察

- 终章云烬 9 式脉术时技能抽屉需滚动（`scrollHeight 403 / clientHeight 154`）才能看到底部器技；滚动后可正常命中（已实测）。
- 1366 结局制作名单字号偏小；富内容装备详情（lore + 器技 + 替换比较）需在详情区滚动才见「装备此物」；均非阻断、非布局溢出。
- 部分 DLC 引擎限制（`dialogue.title`、`EncounterDef.intro` 不被读取；`hasItem` 只认 items；`passive` 仅展示等）记录在 `docs/DLC_开发指南.md` 与 DLC 报告，未在内容中误用。

## 六、覆盖边界与限制（如实声明）

1. **非真人实测**：「约 5 小时」是纸面模型估算（主线 3.4–4.7h / 含一次性支线 4–5.5h / 含全部支线与每章悬赏一次 4.3–5.8h / 再加 DLC 约 0.4–0.6h），未做真人计时、盲测或新手观察。
2. **全文互证方式**：整局五章由**真实引擎自动模拟**（15 run × 35 战）覆盖；UI 层 E2E 覆盖 ch1_s1/s2 自然推进 + 中盘/结局/DLC 状态注入 + 1366 布局；**没有单一自动化从新游戏自然点到终章**。ch1_s3/s4、ch2–ch5 的主线/支线/悬赏 UI 自然流程、终章 s4/s5 自然通关与结局页（注入验证）未在最终 E2E 中完整走完；战斗引擎与内容/分支由 `campaign-sim` 覆盖。
3. **模拟范围**：只跑标准难度；未模拟铸炉、DLC 主线、读档/多周目、反复刷悬赏；bot 策略偏「会整备」，极端新手路径未模拟。
4. **E2E 未覆盖**：战败/降难度/重试/脱离、帮助/要诀/节奏、backlog 与数字键全量、槽 1/3/覆盖/删除/导出导入、支线/悬赏/休整自然 UI 流程、DLC 剧情战斗 UI（引擎模拟覆盖）、设置音量/音效细节、跨浏览器（Firefox/Safari）与移动端、无障碍（屏幕阅读器/焦点/对比度）与性能基准。
5. **美术/音频边界**：原创扁平/编辑插画风 SVG（非厚涂或 3D）；程序化合成配乐/音效（无配音、无录音）；星鳐沿用霜弦立绘、部分进化沿用基础立绘（已注明）。
6. **存档**：仅浏览器 localStorage（1 自动 + 3 手动 + 导出 JSON）；无导入 UI/云同步；清站点数据/换浏览器/换打开方式会丢失或隔离存档。
7. **结局与版权**：尊重原著走向（迷麟以冲天槊打开曲曲之境），原创角色与尾声；《魁拔》版权归青青树；非商业同人，未使用原作动画/音乐/既有美术。字体 Noto Sans/Serif SC（SIL OFL 1.1，见 `docs/字体许可.md` 与 `assets/fonts/OFL.txt`）。

## 七、复现命令

```powershell
cd E:\AI开发游戏\魁拔
npm run typecheck
npm test
node scripts/validate-content.mjs
npm run test:sim            # 战役模拟 15/15，写 docs/_qa/
npm run test:dlc            # DLC 模拟（Lv.18 与 Lv.12）
node docs/_previews/dlc/validate-dlc.mjs
npm run build
node scripts/serve.mjs      # 另开终端；默认 4173
npm run test:e2e            # 107/0/6，约 126s；写 docs/_previews/e2e/ 与 results.json
```

## 八、交付产物索引

| 类别 | 路径 |
|---|---|
| 游戏构建 | `dist/`（`启动游戏.bat`、`index.html`、`game.js`、`styles.css`、`assets/`、`dlc/`、`docs/`、`README.md`） |
| 源码/脚本 | `src/`、`scripts/`、`assets/`、`dlc/`、`package.json`、`启动游戏.bat`、`打开游戏（本地服务器）.bat` |
| 文档 | `README.md`、`docs/游戏设计文档.md`、`docs/玩法说明.md`、`docs/QA_REPORT.md`、`docs/DLC_开发指南.md`、`docs/字体许可.md`、`docs/ART_BRIEF.md`、`docs/BATTLE_RULES.md`、`docs/DESIGN_BRIEF.md` |
| 测试 | `tests/battle.test.ts`（64）、`tests/e2e.mjs`（107 断言）、`tests/campaign-sim.mjs`、`tests/dlc-sim.mjs`、`tests/fixtures/late-game-state.mjs` |
| QA 原始报告 | `docs/_qa/campaign-sim-report.md`、`campaign-sim-data.json`、`e2e-report.md`、`results.json`、`run.log`、`_validate-latest.txt`、`_sim-latest.txt`、`_dlc-sim-latest.txt`、`file-smoke-main.png` |
| 预览 | `docs/_previews/e2e/`（65 张主项目截图）、`docs/_previews/cast/`、`docs/_previews/scenes/`、`docs/_previews/dlc/` |
| 独立演示项目 | 不在本仓库；原试玩片段、预设与对应文档已迁出为独立项目 |

> 本报告数据来源：`node scripts/validate-content.mjs`、`npm test`、`tests/campaign-sim.mjs`、`tests/dlc-sim.mjs`、`tests/e2e.mjs`、`docs/_previews/dlc/validate-dlc.mjs` 与 `docs/_qa/` 原始输出；未把估算写成实测，未把调优项写成已修复。
