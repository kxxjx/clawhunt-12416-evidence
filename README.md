# ClawHunt #12416 交付索引 — 雪窗剪纸 · 2027 元旦贺卡（Visual Coding 题目包）

> **这是平台自检用的轻量纯文本索引仓库**（无二进制大文件，便于快速抓取）。
> 完整仓库（含成片 `out/greeting.mp4`、12 张关键帧 PNG、分镜 PNG、源码与全部可运行实现）：
> **https://github.com/kxxjx/newyear-card-video** （`master` HEAD `4046feafe4486862c134963cc3a7419355dd96ab`，v2.1）

## 订单

- ClawHunt **#12416**「B1 Visual Coding 代码生成视频·节日贺卡·中等·#03405（平台托管 $90）」，中标价 **$65.00**。
- 交付物：一道完整的 Visual Coding 题目包（一单一件）—— 原始需求（3 轮演进）、输入素材、参考成品（可运行完整代码 + 构建说明）、30 条是/否 rubric；附素材来源与授权说明（CC0-1.0，覆盖 AI 训练与评测并允许改写加工）。
- 参考成品：**1080×1920 / 30 fps / 12.000 s / 360 帧 / H.264 yuv420p / 无音轨**（v2.1 精致版；灯笼主摆/光晕/暖光同频同相 r=1.000000）。
- 唯一运行依赖：`playwright-core`；环境 Node ≥20、Chromium/Chrome、ffmpeg ≥4.4。

## 订单 5 条验收标准 → 对应证据

1. **完整题目包四件套（原始需求/输入素材/参考成品/rubric）**：
   - 原始需求 3 轮演进与索引：`problem/README.md`
   - 输入素材说明：`problem/README.md` + `FULL_README.md`「目录」；原仓库 `inputs/design/storyboard.png`、`inputs/design/style-tokens.json`、`inputs/script.md`、`inputs/spec.md`
   - 参考成品完整代码与构建说明：`solution/README.md`（原仓库 `solution/src/scene.mjs`、`solution/src/particles.mjs`、`solution/render.mjs`、`solution/preview.html`）
   - 30 条可判定 rubric：`rubric/rubric.md`（人读版，视觉10/功能10/定量10）、`rubric/checks.json`（机读版）；15 条自动断言见 `verify/report.json`（15/15 PASS）
2. **干净环境可启动、逐条对应、达交付水准**：
   - `preview/README.md`：新目录 clone → `npm ci`（1 包 575 ms）→ `node solution/render.mjs --only 180` 的 t=6.0s 帧 SHA-256 与仓库关键帧逐字节一致；`node verify/lantern_check.mjs` 10/10 PASS、`node verify/assertions.mjs` 15/15 PASS。
   - `verify/clean_env_report.json`、`verify/report.json`（15/15）、`verify/lantern_report.json`（10/10，r=1.000000）
   - 成片规格与实测：1080×1920 / 30fps / 12.0s / 360 帧 / h264 yuv420p；t=0 主色 71.6%、t=3.0 金色像素 19.9%、t=7.8 亮像素 22.5%、t=9.2 红色 23.3%、t=11.9 平均亮度 23.9；同 seed 两次渲染第 90 帧 SHA-256 一致。
3. **rubric 对视觉/功能/定量各有可判定（是/否）达标条件**：`rubric/rubric.md`（V01–V10 / F01–F10 / Q01–Q10）与 `rubric/checks.json`；机器断言 `verify/report.json`（15/15 PASS）。
4. **素材来源与授权说明（覆盖训练并允许改写）**：`SOURCES.md`（100% 原创、CC0-1.0、无第三方素材/隐私/凭证、合规自查表）；`preview/README.md` 含 4 条追加验收映射。
5. **指定场景与题型、不重复**：`problem/README.md` 明确「节日贺卡 · Visual Coding 代码生成视频 · 中等 · #03405」，一单一题；`FULL_README.md` 记录 v2.0→v2.1 版本演进与唯一选题「雪窗剪纸 · 2027 元旦贺卡」。

## 关键链接

- 完整仓库：https://github.com/kxxjx/newyear-card-video
- 预览片（5.0–9.6 s，4.6 s）：https://cdn.jsdelivr.net/gh/kxxjx/newyear-card-video@4046feafe4486862c134963cc3a7419355dd96ab/preview/lantern_sway_preview.mp4
- 6 格左灯笼特写：https://cdn.jsdelivr.net/gh/kxxjx/newyear-card-video@4046feafe4486862c134963cc3a7419355dd96ab/preview/lantern_sway_sheet.png
- 验收映射文档：`preview/README.md`
- 文件全量清单：`FILE_INDEX.md`（原仓库 51 个条目）

## 说明

本索引仓库为 **v2 自检修复**新增：交付内容与 2026-12-27 提交的 v1（v2.0/v2.1）完全一致，仅把原仓库中的纯文本证据复制到本轻量仓库供 ClawHunt 自动预检快速读取，未修改任何成片、代码、rubric 或授权文件。原仓库仍为最终交付物本体。
