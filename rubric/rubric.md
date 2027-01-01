# 验收 Rubric — 雪窗剪纸 · 2027 元旦贺卡

- 题目：节日贺卡 · Visual Coding 代码生成视频 · 中等（`slug: snow-window-papercut-2027`）
- 条目：30 条「是/否」判据 = 视觉 10（V01–V10）+ 功能 10（F01–F10）+ 定量 10（Q01–Q10）
- 判定：**30 条全部为「是」= 通过**；任一条为「否」= 不通过。每条只答 是 / 否，不接受「部分」。
- 机读版：`rubric/checks.json`（字段 `id / category / check / how`）
- 定量 10 条对应 `verify/assertions.mjs` 的 15 个断言（15 个断言 = 10 条定量判据的拆细）
- **设计视角**：视觉 10 条 = 动效/视觉设计师审片口径（构图、层次、动效节奏、可读性）；功能 10 条 = 前端工程师交付口径（可运行、可交互、参数化、可复现、自检）；定量 10 条 = QA/测试量化口径（ffprobe 字段、像素占比、阈值）。相关专业从业者可直接按同一口径审阅、复评或改写
- 灯笼摇曳另附 10 条数值验算：`verify/lantern_check.mjs` → `verify/lantern_report.json`（支撑 V07 的「光晕与摆动同频同相」判据）

---

## 一、视觉（10 条）

| # | 判据（是 / 否） | 怎么看 |
|---|---|---|
| V01 | t=0.0s 帧：画面为雪夜远景（主色 `#1B2440` 夜空 + 弯月 + 远山/雪村/雪松/雪坡剪影）+ 飘落的雪点，无窗格线、无文字、无窗花、星空未亮？ | `verify/frames/key_00s.png` |
| V02 | t=1.6–2.0s 帧：花窗格线完整可辨（外框、内框、4×6 格线、四角回纹，另含四角冰花与窗台积雪），线色为暗金？ | `key_02s.png` |
| V03 | t=3.0s 帧：两行金色标题「2027」「新年快乐」完整、水平居中、上亮下深金属渐变（带倒角描边与暖光）？ | `key_03s.png` |
| V04 | t=2.0–2.95s 之间至少 3 个可辨的「书写中间态」（左侧已显、右侧未显），同一时刻只有 1 个笔尖光点且位于揭示边界？ | `--only 66/72/78/84` |
| V05 | t=2.0–4.2s：剪纸窗花由小到大旋转展开（带轻微回弹），成型为红色 8 瓣团花 + 镂空（月牙纹/泪滴/联珠纹/分隔环）+ 金色花心？ | `--only 72/81/90/120` |
| V06 | 成片全程：窗花不遮挡标题两行文字（窗花顶缘位于分隔纹饰 y=652 以下）？ | `key_03s.png`、`key_05s.png`；`flower.cy − radius = 670` |
| V07 | t=5.6–6.2s 灯笼点亮：左右各一盏红灯笼（金「福」字 + 流苏）挂于窗格上沿两角、位置对称，灯身出现暖橙光晕，且光晕与灯身摆动同频同相呼吸（主摆 ±2.58°、周期 4.19s，r=1.000000）？ | `key_05s.png` vs `key_06s.png`；`verify/lantern_check.mjs`、`preview/lantern_sway_sheet.png` |
| V08 | t=6.0–7.6s 祝福「愿新岁胜旧年」逐字上浮出现（非整体淡入），t=7.8s 六字完整可读？ | `--only 192/210/234` |
| V09 | t=8.2–10.0s 落款「小豆敬贺」、红底白字方印「敬贺」（带印泥磨损）、日期「2027.01.01」依次出现且互不重叠？ | `key_09s.png`、`key_10s.png` |
| V10 | t=10.0–12.0s：t=11.0s 可见中心暖光扩散与旋转光芒，t=11.9s 画面基本淡出（仅余暗底与残影）？ | `key_11s.png`、`--only 357` |

## 二、功能（10 条）

| # | 判据（是 / 否） | 怎么看 |
|---|---|---|
| F01 | 干净环境 `npm install && node solution/render.mjs` 退出码 0，并生成 `out/greeting.mp4`？ | 按 `solution/README.md` 复跑 |
| F02 | `node solution/render.mjs --keys` 生成 12 张关键帧 `verify/frames/key_00s.png … key_11s.png`？ | `ls verify/frames/key_*.png | wc -l` = 12 |
| F03 | `--seed` 生效：`seed=7` 与 `seed=2027` 的 t=5s 帧哈希不同；同 seed 重复渲染哈希相同？ | `--seed 7 --only 150` vs 默认 `--only 150`，sha256sum 对比 |
| F04 | `--name 张三` 生效：t=9.2s 落款像素与默认渲染不同（署名被替换）？ | `--name 张三 --only 276` 与默认 `--only 276` 对比 sha256 |
| F05 | `--duration 6` 生效：输出时长 6.0s ±0.1、帧数 180？ | `--duration 6 --out out/card6s.mp4` + ffprobe |
| F06 | http 打开 `solution/preview.html` 后拖动时间轴，画面随 t 实时重绘？ | `python3 -m http.server 8000` → 浏览器拖动 slider |
| F07 | `preview.html` 点「▶ 播放」能连续播放并在 12s 处循环？ | 浏览器点播放看 readout 走动与循环 |
| F08 | `problem/README.md` 含 3 轮演进需求；`inputs/` 四件素材齐全（storyboard.png / style-tokens.json / script.md / spec.md）？ | 目视 + `ls inputs inputs/design` |
| F09 | `rubric/checks.json` 可 JSON.parse：共 30 条、id 唯一、视觉/功能/定量各 10 条？ | `node -e` 统计 |
| F10 | `node verify/assertions.mjs` 独立可跑、15/15 PASS 且退出码 0，写出 `verify/report.json`？ | 复跑看输出 |

## 三、定量（10 条）

| # | 判据（是 / 否） | 断言 | 实测 |
|---|---|---|---|
| Q01 | ffprobe：宽 = 1080？ | assertions #1 | 1080 |
| Q02 | ffprobe：高 = 1920？ | assertions #2 | 1920 |
| Q03 | ffprobe：avg_frame_rate = 30/1？ | assertions #3 | 30/1 |
| Q04 | ffprobe：codec_name = h264 且 pix_fmt = yuv420p？ | assertions #4–#5 | h264 / yuv420p |
| Q05 | ffprobe：duration = 12.0s ±0.1？ | assertions #6 | 12.000000 |
| Q06 | ffprobe `-count_frames`：nb_read_frames = 360？ | assertions #7 | 360 |
| Q07 | t=0 帧：`#1B2440`（±12/通道）像素占比 ≥ 55%？ | assertions #8 | 71.6% |
| Q08 | t=3.0 帧：标题区（x150–930, y250–640）金色像素占比 ≥ 8%，且 `getState(3.0).titleProgress ≥ 0.95`？ | assertions #9–#10 | 19.9% / 1.0 |
| Q09 | t=7.8 帧：祝福语区（x180–900, y1180–1300）亮像素占比 ≥ 5%；t=9.2 帧：印章区（x620–760, y1380–1510）红色像素 ≥ 5%？ | assertions #11–#12 | 22.5% / 23.3% |
| Q10 | t=11.9 帧平均亮度 < 45；雪点数恒 120（任意 seed）；同 seed 两次渲染第 90 帧 SHA-256 相同？ | assertions #13–#15 | 23.9 / 120 / 一致 |

---

## 判定示例

- ✅ **通过**：30 条全「是」，`verify/report.json` 中 `passed = total = 15`。
- ❌ **不通过**（示例）：Q08 为「否」（t=3.0 标题没写完）——即使其余 29 条全「是」也判不通过；需返修后重交。

## 复跑

```bash
node solution/render.mjs        # 出片（≈6.5 分钟）
node solution/render.mjs --keys # 关键帧（≈13 秒）
node verify/assertions.mjs      # 15 条定量断言 → verify/report.json
node verify/lantern_check.mjs   # 10 条灯笼摇曳验算 → verify/lantern_report.json
```