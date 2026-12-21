# 《魁拔：长夜将明》v1.2.0 · 存档迁移验收报告

> 报告时间：**2026-12-21 15:24（Asia/Shanghai）**　｜　范围：版本库 `main` 上的 v1.2 存档导出 / 导入（基线 `v1.1.0` → 发布 `v1.2.0`）
>
> **结论**：类型检查 0 错；单元测试 **70 / 70**；新增存档迁移专项 E2E **37 / 37**；原有完整浏览器回归 **107 PASS / 0 FAIL / 6 INFO**；输入适配 E2E **62 / 62**；内容校验 0 error / 0 warning；`npm run build` 成功。**未发现阻断问题，可发布 v1.2.0。**

## 一、验收结果

| 项目 | 命令 | 结果 | 证据 |
|---|---|---|---|
| 类型检查 | `npm run typecheck` | exit 0，0 错 | `src/ui/panels-meta.ts`、`src/ui/app.ts`、`src/core/save.ts` 等 |
| 单元测试 | `npm test` | **70 / 70** 通过，0 失败 | `tests/battle.test.ts`（64）+ `tests/save.test.ts`（6；新增 `exportedAt` 预览元数据与 2 MB 上限断言） |
| 存档迁移专项 E2E | `npm run test:save-transfer` | **37 / 37** 通过，0 失败 | `tests/save-transfer-e2e.mjs`；日志 `.tmp/release-v1.2-save-transfer.log`；`docs/_previews/save-transfer/` 8 张截图 |
| 原有完整 E2E 回归 | `npm run test:e2e` | **107 PASS / 0 FAIL / 6 INFO / 0 SKIP**，exit 0 | 2026-12-21 15:20（UTC+8）开始；`.tmp/release-v1.2-e2e.log`；`docs/_previews/e2e/results.json`（113 条） |
| 输入适配 E2E 回归 | `npm run test:input` | **62 / 62** 通过，0 失败 | 2026-12-21 15:22–15:23（UTC+8）；`.tmp/release-v1.2-input.log`；`docs/_qa/input-e2e-report.md` |
| 内容校验 | `npm run validate` | **0 error / 0 warning**，可交付 | 内容 / 数值未改；136 个 flag 设置、58 个读取，全部落点 |
| 构建 | `npm run build` | 成功：`game.js` 727,079 字节（约 710 KB）、`styles.css` 266,133 字节（约 260 KB）；场景 16 / 头像 14 / 立绘 18 | `dist/`（不进入 Git；由 `v1.2.0` 标签对应提交重建） |

> 说明：`docs/_qa/`、`docs/_previews/`、`.tmp/`、`dist/` 与 `release/` 按 `.gitignore` 不进入源码历史。测试环境：Windows，Node v26.15.0，Microsoft Edge 159.0.4402.72（`playwright-core` 1.66.1，headless），本地静态服务 `http://127.0.0.1:4173`。v1.1 的输入适配验收矩阵保留在 [QA_REPORT_V1.1.md](QA_REPORT_V1.1.md)，v1.0 基线见 [QA_REPORT.md](QA_REPORT.md)。

## 二、存档导出 / 导入验收（37 项）

| 范围 | 已验证内容 | 对应编号 |
|---|---|---|
| 标题页入口 | 全新上下文无存档时出现【导入存档】，不出现【继续旅程 / 读取存档】；有存档时入口为【读取 / 导入存档】；标题页打开的面板不提供覆盖保存 | 01–06 |
| 逐槽导出 | 槽 1 与槽 2 各自导出自己的等级、银两、脉晶、章节与时长；文件名含槽位名和本地时间；信封包含 `format: "kuiba-save"`、`formatVersion: 2`、`gameVersion: "1.2.0"`、`exportedAt`；空位不显示导出按钮 | 07–11 |
| 标题页导入预览 | 清空 `localStorage` 后从备份恢复；预览显示 `Lv.7`、2 脉门、标准难度、1 时 02 分、来源游戏版本与导出时间；空位可选目标为自动档 + 3 手动档；空位标记与取消 / 完成状态正确 | 12–16 |
| 写入与读取 | 导入到空槽位 1 后存档字段完整、其他槽位保持空缺；点击【读取】进入地图并恢复 Lv.7 / 银两 1111 / 脉晶 88 / 第一章 step 0 | 17–19 |
| 游戏内导出与隔离 | 底部【导出当前旅程 JSON】导出实时旅程（Lv.9 / 银两 3333）；槽位 1 仍导出历史备份（银两 1111）；导入目标只提供手动档 1–3，不含自动档；导入后槽位 1 更新，当前旅程（Lv.10 / 银两 4444）与自动档（银两 3333）保持不变 | 20–26 |
| 覆盖与错误文件 | 覆盖已有槽位前展示原档摘要与确认；取消后保留原存档与预览；确认后覆盖成功；损坏 JSON、未来信封版本 99、超过 2,000,000 字节的文件分别显示中文错误，原槽位不受影响 | 23–30 |
| 自动档恢复 | 标题页导入选择自动档，不改动手动档；关闭面板后标题主按钮变为【继续旅程】，点击后恢复 Lv.7 / 银两 1111 | 31–33 |
| 手机与稳定性 | 390×844 竖屏下四个目标按钮均在视口内、宽 ≥200px、高 ≥46px，面板无横向溢出并可纵向滚动；全流程 0 未捕获异常 / 0 控制台 error | 34–37 |

**关键验收截图**

- `docs/_previews/save-transfer/01-title-empty-1600x900.png`（无存档标题导入入口与空面板）
- `docs/_previews/save-transfer/02-title-slot-actions-1600x900.png`（标题页已占用槽位的读取 / 导出 / 删除操作）
- `docs/_previews/save-transfer/03-title-import-preview-1600x900.png`（标题页导入预览与四个目标位置）
- `docs/_previews/save-transfer/04-title-imported-1600x900.png`（导入到槽位 1 后的完成状态）
- `docs/_previews/save-transfer/05-ingame-import-preview-1600x900.png`（游戏内只提供三个手动目标）
- `docs/_previews/save-transfer/06-ingame-imported-1600x900.png`（覆盖后当前旅程与槽位状态）
- `docs/_previews/save-transfer/07-title-auto-restored-1600x900.png`（自动档恢复后标题页显示【继续旅程】）
- `docs/_previews/save-transfer/08-mobile-import-preview-390x844.png`（390×844 触屏导入预览）

## 三、兼容性

| 项目 | v1.2.0 处理 |
|---|---|
| 游戏版本 | `1.1.0` → `1.2.0`（功能新增，次版本号 +1）；`src/core/version.ts`、`package.json`、`package-lock.json` 与 `CHANGELOG.md` 同步 |
| 存档结构 | 保持 `SAVE_VERSION = 2`，不新增 / 不删除字段，无需迁移现有 v1.1 存档 |
| 导出信封 | 保持 `SAVE_FORMAT_VERSION = 2`；信封继续携带 `gameVersion`、`exportedAt` 与 `state.version`；导入预览读取 `exportedAt` |
| 旧档兼容 | 继续接受 v1 裸 `GameState`、v1 信封与缺少导出时间的旧 JSON，并通过 `normalizeState()` 补齐 `settings.touchLayout` |
| 未来版本拒绝 | `formatVersion > 2` 或存档数据 `version > 2` 时拒绝并提示，不静默降级 |
| 导入体积上限 | `MAX_SAVE_IMPORT_BYTES = 2_000_000`；读取前检查，错误文件不会进入预览或写入槽位 |
| DLC 边界 | 备份只包含 `GameState`，不含外部 DLC 安装包；目标环境缺少对应 DLC 时由现有 `repairLoadedState()` 提示并回退主线 |

## 四、已处理的问题与测试备注

| 项目 | 说明 | 处理 / 结果 |
|---|---|---|
| 手机竖屏导入栏留白过大 | 窄屏将导出 / 导入栏改为纵向排列后，说明文字仍保留 `flex-basis: 360px`，把容器撑高 | 在 `max-width: 560px` 下把说明区设为 `flex: 0 0 auto`；重新构建并复跑 37 项专项 E2E，截图人工复核通过 |
| 触屏输入回归 T05 的动画计时波动 | 全量输入回归首轮一度在面板入场动画尚未结束时测到面板宽 842 / 高 389（阈值 ±1px）；属于既有测试等待时序，不是 v1.2 布局改动 | 重跑输入回归 **62 / 62** 通过；v1.2 最终回归一次通过 |
| 操作系统文件选择框 | 专项 E2E 通过 Playwright 的 `setInputFiles` 向隐藏文件输入注入文件，覆盖了读取、解析、预览、确认与写入全链路 | 未自动化 Windows / macOS 原生文件选择对话框；按钮点击、`accept=".json,application/json"` 与不同错误文件路径均已验证 |

## 五、未覆盖与后续

- 仍为浏览器 `localStorage` 单机存档，无云同步、账号或自动合并；一次导入只恢复一个存档位。
- 未提供全部槽位批量打包导出 / 一键导入全部；DLC 外部安装包不随存档 JSON 一起备份，目标环境需另行安装。
- 只在本机 Edge（Chromium）回归；Firefox、Safari / iOS WebKit 未验证。原生文件选择对话框、超大存档压力（接近 2 MB 的合法存档）与低频性能未做专门基准。
- 剧情、数值、战斗、DLC 内容与 v1.1 相同；v1.0 报告中的平衡调优项继续沿用。

## 六、复现

```powershell
npm install
npm run typecheck
npm test                       # 70 / 70
npm run validate               # 0 error / 0 warning
npm run build                  # 生成 dist/
npm start                      # 另开终端：服务 http://127.0.0.1:4173
npm run test:save-transfer     # 37 / 37，写 docs/_previews/save-transfer/
npm run test:e2e               # 107 PASS / 0 FAIL / 6 INFO
npm run test:input             # 62 / 62
npm run v:verify               # 标签提交后校验版本一致性、CHANGELOG、工作区与标签
```

> 三个浏览器测试脚本都需要先让 `http://127.0.0.1:4173` 服务最新 `dist/`；可用 `E2E_BASE` 指定其他地址、`E2E_EDGE` 指定 Edge 路径。测试只读取 `dist/`，不修改 `src/`。
