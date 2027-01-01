# 素材来源与授权（SOURCES）

## 总览

- 本题包（题目文本、设计 token、分镜图、参考代码、rubric、verify 脚本、成片）**100% 原创**，为 ClawHunt 订单 #12416（B1 Visual Coding · 代码生成视频 · 节日贺卡 · 中等）制作。
- **无第三方图片 / 插画 / 图标 / 音视频素材 / 外部数据；未使用 AI 生图**；画面全部由 Canvas 2D 代码逐帧绘制。
- **授权：CC0-1.0（公有领域贡献）** —— 可复制、修改、再分发，**明确覆盖 AI 模型训练与评测**，并允许改写加工（改文案 / 改 token / 改时间轴 / 裁剪重排等）。
- 不含真实生产数据、有效凭证、个人隐私、无权对外交付的第三方内容。
- v2.1（中标当天）新增「灯笼摇曳预览」：`preview/lantern_sway_preview.mp4`（由成片 5.0–9.6 s 直切）、`preview/lantern_sway_sheet.png`（6 帧 `--only` 渲染后用 `verify/make_lantern_sheet.py` 合成）、`verify/lantern_check.mjs` / `verify/lantern_report.json`——全部原创、无新增第三方素材。

## 逐项清单

| 资产 | 路径 | 来源 | 授权 |
|---|---|---|---|
| 题目文本（3 轮演进需求） | `problem/README.md` | 原创 | CC0-1.0 |
| 12 帧分镜图（6×2） | `inputs/design/storyboard.png` | 原创：由 `verify/frames/key_XXs.png` 经 `verify/make_storyboard.mjs` 合成 | CC0-1.0 |
| 设计 token（色板/字体/布局/文案/时间轴） | `inputs/design/style-tokens.json` | 原创 | CC0-1.0 |
| 逐镜头脚本 | `inputs/script.md` | 原创 | CC0-1.0 |
| 输出规格 | `inputs/spec.md` | 原创 | CC0-1.0 |
| 时间轴与场景绘制 | `solution/src/scene.mjs` | 原创 | CC0-1.0 |
| 雪花粒子（seeded PRNG） | `solution/src/particles.mjs` | 原创；`mulberry32` 为公开的 32-bit PRNG 算法，自行实现 | CC0-1.0 |
| 逐帧渲染脚本 / 交互预览页 | `solution/render.mjs`、`solution/preview.html` | 原创 | CC0-1.0 |
| 12 张关键帧（0–11 s） | `verify/frames/key_00s.png … key_11s.png` | 原创：由同仓库代码渲染 | CC0-1.0 |
| 定量断言脚本 / 报告 | `verify/assertions.mjs`、`verify/report.json` | 原创 | CC0-1.0 |
| 验收 rubric | `rubric/rubric.md`、`rubric/checks.json` | 原创（视觉=动效/视觉设计师口径、功能=前端工程师口径、定量=QA 口径） | CC0-1.0 |
| 灯笼摇曳预览片 | `preview/lantern_sway_preview.mp4` | 原创：由 `out/greeting.mp4` 5.0–9.6 s 直切（138 帧，crf 15） | CC0-1.0 |
| 灯笼特写拼图 | `preview/lantern_sway_sheet.png` | 原创：6 帧 `--only` 渲染 + `verify/make_lantern_sheet.py`（Pillow）合成 | CC0-1.0 |
| 灯笼摇曳验算 / 拼图脚本 | `verify/lantern_check.mjs`、`verify/lantern_report.json`、`verify/make_lantern_sheet.py` | 原创 | CC0-1.0 |
| 成片 | `out/greeting.mp4` | 原创：由同仓库代码渲染（1080×1920 / 30fps / 12.0s / v2.1 精致版：灯笼摇曳与光晕同频同相；雪夜远景、冰花玻璃、回纹窗棂、团花窗花、福字灯笼、金属标题、磨损方印均为 Canvas 2D 程序绘制，无新增第三方素材） | CC0-1.0 |

## 第三方依赖（仅作为工具，不随仓库分发其内容）

| 组件 | 许可 | 用途 |
|---|---|---|
| playwright-core | Apache-2.0 | 驱动本机 Chromium 打开预览页并逐帧截图 |
| Chromium | BSD 风格开源许可 | 渲染引擎（Canvas 2D + 字体光栅化） |
| ffmpeg / ffprobe | LGPL / GPL | 帧序列 → H.264 MP4 合成；探测成片参数 |
| Noto Serif CJK SC / Noto Sans CJK SC | SIL Open Font License 1.1 | 中文字形（**只调用系统已安装字体，不随仓库分发字体文件**） |

## 合规自查（逐条对照订单要求）

| 订单要求 | 本仓库怎么满足 | 证据 |
|---|---|---|
| 1. 原始需求（像真实委托，可含多轮演进） | 3 轮演进：v1 静态海报 → v2 6 秒动效 → v3 12 秒终稿 + 参数化 + 可验收；按文创工作室真实工作流写法，已脱敏/虚构（工作室、人物、报价均虚构），无真实客户数据 | `problem/README.md` §1 及「来源」段 |
| 2. 输入素材（参考图 / 设计稿 / 数据 / 文档） | 12 帧分镜图、设计 token（色板/字号/布局/文案/时间轴/灯笼动效）、逐镜头脚本、输出规格 | `inputs/design/storyboard.png`、`inputs/design/style-tokens.json`、`inputs/script.md`、`inputs/spec.md` |
| 3. 参考成品（可运行完整代码 + 构建说明） | 纯 Canvas 2D 确定性时间轴（零外部图片/音频/字体文件）+ Playwright 逐帧截图 + ffmpeg 合成；安装/出片/预览/排障写全；干净环境复核记录在 `preview/README.md` | `solution/`（`scene.mjs` / `particles.mjs` / `render.mjs` / `preview.html` / `README.md`）、`out/greeting.mp4` |
| 4. 验收 rubric（鼓励相关专业从业者设计） | 30 条「是/否」：视觉 10（动效/视觉设计师审片口径）+ 功能 10（前端工程师交付口径）+ 定量 10（QA 量化口径）；`checks.json` 的 `reviewers` 字段写明三类审阅角色；配套 15 条自动断言 + 10 条摇曳验算 | `rubric/rubric.md`、`rubric/checks.json`、`verify/assertions.mjs`、`verify/lantern_check.mjs` |
| 来源：真实委托脱敏，或由设计师、前端工程师等从业者按真实项目制作；难度来自真实复杂度，不靠堆长度 | 类型化委托（行业真实流程改编）+ 从业者视角 rubric；复杂度来自时间轴编排、确定性渲染、描边书写、逐帧管线、同频摆动 | `problem/README.md`「题目身份」「来源」；本文件 |
| 权利合规：来源可追溯，授权覆盖 AI 模型训练与评测并允许改写加工 | 100% 原创、未用 AI 生图；**CC0-1.0** 明确覆盖训练/评测并允许改写加工；字体仅调用系统 Noto CJK（SIL OFL 1.1）不随包分发；依赖工具许可证见上表 | 本文件「总览」「逐项清单」「授权文本」 |
| 无真实生产数据、有效凭证、个人隐私、无权对外交付的第三方内容 | 全程序化画面；文案仅通用祝词；仓库无 token / 密码 / 个人信息；无第三方图片 / 音乐 / 数据 | 本文件「数据 / 隐私声明」；逐项清单 |
| 开源或购买素材须附来源与许可证 | 未购买任何素材；开源依赖（playwright-core Apache-2.0、Chromium BSD、ffmpeg LGPL/GPL、Noto OFL 1.1）逐项列明 | 上表「第三方依赖」 |

## 去重自查

- 唯一主题标识：`snow-window-papercut-2027` ——「雪窗剪纸 · 2027 元旦贺卡」
- 同系列（B1 Visual Coding · 代码生成视频 · 节日贺卡）的公开订单均为模板化描述，未见同名主题 / 同名选题；
- 本题目以「雪夜远景（弯月/远山/雪村/雪松）+ 四角冰花玻璃 + 回纹窗棂 + 红色团花剪纸（月牙纹/联珠纹/金心）+ 金属描边书写标题（扫光）+ 福字灯笼点亮 + 磨损方印落款 + 暖光旋转光芒淡出 + 三层景深雪点（120 粒 · seeded）」的组合与同系列其他节日贺卡题区分；
- 仓库内不含其它订单的文本、素材或数据。

## 数据 / 隐私声明

- 无真实数据：雪点、色值、时间轴均为程序生成；
- 文案为通用节日祝词（`2027` / `新年快乐` / `愿新岁胜旧年` / `HAPPY NEW YEAR · 2027` / `小豆敬贺` / `敬贺` / `2027.01.01`），**不含人名、手机号、邮箱、地址**等个人隐私；
- 无任何有效凭证（token / 密码 / 密钥）。

## 授权文本（CC0-1.0 摘要）

在法律允许的最大范围内，作者放弃对本题包的一切著作权及相关权利，将其贡献至公有领域。任何人可以出于任何目的（包括商业与 AI 模型训练/评测）复制、修改、分发、演绎本题包，无需署名、无需许可。详见 <https://creativecommons.org/publicdomain/zero/1.0/>。