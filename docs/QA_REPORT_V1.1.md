# 《魁拔：长夜将明》v1.1.0 · 输入适配验收报告

> 报告时间：**2026-12-21 11:50（Asia/Shanghai）**　｜　范围：版本库 `main` 上的 v1.1 多端输入适配（基线 `v1.0.0` → 发布 `v1.1.0`）
>
> **结论**：类型检查 0 错；单元测试 **70 / 70**；输入适配 E2E **62 / 62**；原有完整浏览器回归 **107 PASS / 0 FAIL / 6 INFO**（exit 0）；内容校验 0 error / 0 warning；`npm run build` 成功。**未发现阻断问题，可发布。** 实体手柄手感、真实手机性能 / 软键盘 / 安全区与 Firefox / Safari 不在本次实测范围，详见 §5。

## 一、验收结果

| 项目 | 命令 | 结果 | 证据 |
|---|---|---|---|
| 类型检查 | `npm run typecheck` | exit 0，0 错 | `src/ui/input.ts`、`src/ui/app.ts`、`src/ui/battle-ui.ts`、`src/ui/scenes.ts`、`src/core/save.ts`、`src/core/version.ts` 等 |
| 单元测试 | `npm test` | **70 / 70** 通过，0 失败 | `tests/battle.test.ts`（64）+ `tests/save.test.ts`（6，版本一致性 / v1→v2 迁移 / 信封兼容 / 拒绝未来版本） |
| 输入适配 E2E | `npm run test:input` | **62 / 62** 通过，0 失败 | `tests/input-e2e.mjs`；[docs/_qa/input-e2e-report.md](_qa/input-e2e-report.md)、`_qa/input-e2e-results.json`、`docs/_previews/input/` 22 张截图 |
| 原有完整 E2E 回归 | `npm run test:e2e` | **107 PASS / 0 FAIL / 6 INFO / 0 SKIP**，exit 0 | 2026-12-21 11:46 复跑；`docs/_previews/e2e/results.json`（113 条）；截图 `docs/_previews/e2e/main_*` |
| 内容校验 | `npm run validate` | **0 error / 0 warning**，可交付 | 内容 / 数值未改；136 个 flag 设置、58 个读取，全部落点 |
| 构建 | `npm run build` | 成功：`game.js` 约 704 KB、`styles.css` 约 255 KB；场景 16 / 头像 14 / 立绘 18 | `dist/`（不进入 Git 历史，由 `v1.1.0` 标签重建） |

> 说明：`docs/_qa/` 与 `docs/_previews/` 是本地验收产物，按 `.gitignore` 不进入源码历史。历史 v1.0 的 64 项单测与 107 项浏览器 E2E 结论保留在 [QA_REPORT.md](QA_REPORT.md)；本报告记录的回归是在 v1.1 代码上重新运行的结果（输入适配 E2E 11:50，原有完整 E2E 11:46）。测试环境：Windows，Node v26.15.0，Microsoft Edge（Playwright 1.66.1 / `playwright-core`，headless），本地静态服务 `http://127.0.0.1:4173`。

## 二、手柄验收（26 项，P01–P26）

**方法**：通过 `context.addInitScript` 注入 17 键、4 轴、`mapping: 'standard'` 的模拟 Gamepad（`navigator.getGamepads`），用真实按钮按下沿与摇杆值驱动页面；未绕过界面层直接调用业务方法。场景为 1366×768，新档从标题一路走到第一章第一场战斗。

| 范围 | 已验证内容 | 对应编号 |
|---|---|---|
| 接管与基础导航 | 首次按 A 进入手柄模式；标题主按钮、章节引言、舆图【前往】、地点【进入主线】的焦点自动切换；十字键移动、焦点环可见 | P01–P10 |
| 设置面板 | 舆图按 Start 打开设置；焦点落在面板内容区（非空壳 / 关闭按钮）；十字键在面板内移动；B 关闭并归还舆图焦点；设置含「操作与设备 / 触屏界面」 | P03–P06 |
| 操作说明 | Select 打开全局操作说明（手柄 / 触屏 / 键鼠三段）；焦点到关闭按钮；B 关闭并归还焦点 | P07–P09 |
| 对白与回顾 | A 推进章节标题字幕与全部开场对白；焦点环落在对白框但不改变其底部定位；Y 打开回顾；B 合上并回到对白框 | P11–P15 |
| 战斗 | 玩家回合默认焦点为【兵击】；十字键移到【脉术】；A 打开后焦点落第一张可用技能卡；B 取消回【兵击】；A 进入选目标；方向键在两个敌人间切换；A 提交后结算；敌方回合后焦点自动回到下一玩家行动 | P16–P23 |
| 战斗要诀 | Start 打开要诀，焦点在【记下了】；B 关闭并回到行动按钮 | P24–P25 |
| 稳定性 | 全流程 0 pageerror / 0 console.error | P26 |

**关键验收截图**

- `docs/_previews/input/gamepad_02_map_1366x768.png`（舆图焦点环）
- `docs/_previews/input/gamepad_04_dialogue_1366x768.png`（对白框焦点环）
- `docs/_previews/input/gamepad_06_battle_skills_1366x768.png`（脉术抽屉焦点）
- `docs/_previews/input/gamepad_07_battle_target_1366x768.png`（战斗选目标）
- `docs/_previews/input/gamepad_08_battle_help_1366x768.png`（战斗要诀）

## 三、触屏验收（36 项，T01–T20 / B-*）

**方法**：Playwright 移动上下文（`hasTouch: true, isMobile: true`）+ `locator.tap()` 真实触摸事件仿真；检查布局几何、尺寸、横向溢出、控件可达性与 localStorage 持久化。未替换游戏内点击 / 输入处理函数。

| 视口 / 范围 | 已验证内容 | 对应编号 |
|---|---|---|
| 844×390 横屏 | 自动启用 `html.touch-ui` 与浮动【? 操作】；操作说明可滚动且不溢出；标题 → 章节引言 → 舆图；6 个底部入口均可见且 ≥40×44；行囊面板铺满（843–844 宽）×390、关闭按钮 44×44、纵向可滚动；地点 → 字幕 → 点按进入对白，对白框在视口内且字号 ≥15px | T01–T07 |
| 设置与手动覆盖 | 设置含「操作与设备」与三档开关；触屏选「关闭」即时退出触屏排版并保存 `off`，面板保留；选「自动」恢复并保存 `auto`；桌面默认不启用；桌面选「开启」可强制启用、选回「自动」恢复 | T08–T14 |
| 390×844 竖屏 | 舆图无横向溢出；当前 3 个地图节点均位于横向视口内；浮动操作按钮避开底部修行栏；地点页不遮挡【进入主线】；全流程无报错 | T15–T18 |
| 1024×768 平板 | 保留宽屏结构，底部 6 个入口 ≥44px 高且不出界；无横向溢出 | T19–T20 |
| 战斗（横屏 / 竖屏 / 平板） | 三种视口均无横向溢出；全部 `.b-act` 行动按钮位于视口内、宽 ≥44、高 ≥44；指挥台完整可见；点按【兵击】→ 敌方目标高亮 → 点按目标提交；横屏还可点开【脉术】并看到可用技能卡；均 0 报错 | B-land-1…6、B-port-1…5、B-tab-1…5 |

**关键验收截图**

- `docs/_previews/input/touch_02_map_844x390.png`（横屏舆图）
- `docs/_previews/input/touch_03_bag_panel_844x390.png`（触屏行囊面板）
- `docs/_previews/input/touch_04_dialogue_844x390.png`（横屏对白）
- `docs/_previews/input/touch_05_settings_controls_844x390.png`（触屏开关）
- `docs/_previews/input/touch_07_battle_844x390.png`（横屏战斗）
- `docs/_previews/input/touch_08_battle_390x844.png`（竖屏战斗）
- `docs/_previews/input/touch_09_battle_1024x768.png`（平板战斗）
- `docs/_previews/input/touch_12_map_390x844.png`、`touch_13_location_390x844.png`（竖屏舆图 / 地点）
- `docs/_previews/input/touch_01_guide_844x390.png`、`touch_06_desktop_force_on_1366x768.png`（操作说明 / 桌面强制触屏）

## 四、开发中发现并已修复的问题

| 问题 | 根因 | 处理 / 回归 |
|---|---|---|
| 无头浏览器中第二次按 A 失效 | 用 `requestAnimationFrame` 轮询手柄；该环境下 rAF 未持续触发，输入循环停在首次按键后 | 输入轮询改为 16ms 定时器；被遮挡 / 低帧率窗口同样可靠；P01–P26 重新通过 |
| 手柄焦点下对白框跑到屏幕顶部 | 焦点环样式误带 `position: relative`，覆盖了对白框的 `position: absolute` | 移除定位覆盖，只保留 outline / box-shadow；P11 断言对白框仍在屏幕下半部，重新截图通过 |
| 打开面板后 A 无反应 | 面板把焦点放在不可操作的 `.panel-shell` 外壳上 | 手柄 / 键盘打开面板后把焦点放到面板内容区首个可操作项；P03–P05 通过 |
| 战斗回合切换后焦点停留在顶栏「要诀」 | 重绘后原焦点仍在，输入层不会主动改焦点 | 每次进入玩家回合显式把焦点放回首个可用行动按钮；P23 通过 |
| 竖屏下浮动「操作」遮挡标题 / 卡片 | 浮动按钮固定在右上 | 竖屏改到右下、修行栏上方；T16–T17 几何断言通过 |
| 战场 4 个单位时竖屏敌人名过窄截断 | 390px 宽度下单位宽仅 80px | 竖屏单位宽度调整到约 88px，字号微调；B-port-* 布局与点按通过，截图人工复核 |

## 五、未覆盖与后续

- **实体设备**：未连接真实 Xbox / DualShock / Switch Pro 等手柄，未在真实 Android / iOS 手机上测试蓝牙延迟、触感、软键盘弹出、系统返回手势、刘海安全区与中低端设备性能。自动化手柄为模拟标准映射，触屏为 Chromium 触摸仿真。
- **浏览器**：仍只做 Chromium（本机 Edge）；Firefox、Safari / iOS WebKit 未回归。
- **输入特性**：未提供自定义键位、摇杆死区设置、陀螺仪、触屏虚拟摇杆、双指缩放、屏幕旋转锁定或自动战斗。
- **原有内容**：本版未改剧情、数值或 DLC 格式；v1.0 报告的调优项（标准难度偏松、经验封顶、休整性价比等）与内容限制继续沿用，见 [QA_REPORT.md](QA_REPORT.md)。

## 六、复现

```powershell
npm install
npm run typecheck
npm test                       # 70 / 70
npm run validate               # 0 error / 0 warning
npm run build                  # 生成 dist/
npm start                      # 另开终端：服务 http://127.0.0.1:4173
npm run test:input             # 62 / 62，写 docs/_qa/input-e2e-report.md 与 docs/_previews/input/
npm run test:e2e               # 107 PASS / 0 FAIL / 6 INFO；写 docs/_previews/e2e/results.json
npm run v:status               # 查看 Git 状态（无需本机 Git）
npm run v:log                  # 查看基线 v1.0.0 与发布 v1.1.0
npm run v:verify               # 标签提交后校验版本一致性
```

> `npm run test:input` 可用 `INPUT_E2E_BASE` / `E2E_BASE` 指向其他服务地址，`E2E_EDGE` 指定 Edge 可执行文件路径。测试只读取 `dist/`，不改 `src/`。
