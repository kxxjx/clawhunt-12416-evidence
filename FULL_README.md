# 雪窗剪纸 · 2027 元旦贺卡 — Visual Coding 题目包

> **节日贺卡 · Visual Coding 代码生成视频 · 中等** —— 一道完整的 Visual Coding 题目：
> **原始需求（3 轮演进）+ 输入素材（分镜 / token / 脚本 / 规格）+ 参考成品（纯 Canvas 2D 确定性时间轴）+ 30 条是/否 rubric**
> 一单交一件：整题放在这一个仓库里。

**成片**：`out/greeting.mp4` — 1080×1920 · 30 fps · 12.0 s · H.264 yuv420p · 360 帧 · ≈8.7 MB · 无音轨（**v2.1 精致版**：在 v2.0 之上做灯笼光晕与摆动同频同相 + 流苏同频滞后，见「版本记录」）

---

## 这题考什么

给定 12 帧分镜图、`style-tokens.json` 与镜头脚本，**只用代码**（本题参考解为 Canvas 2D，零依赖、零外部素材）把一张 12 秒竖屏元旦贺卡做出来（参考解 v2.1：雪夜远景＋冰花玻璃＋回纹窗棂＋团花窗花＋福字灯笼（摇曳与光晕同频同相）＋金属标题＋磨损方印＋三层景深雪＋慢推镜），并做到：

- **可运行**：`node solution/render.mjs` 一条命令 → `out/greeting.mp4`
- **可交互**：`solution/preview.html` 拖时间轴 / 播放（浏览器）
- **可渲染**：1080×1920 / 30fps / 12.0s / 360 帧 / H.264 yuv420p
- **可判分**：30 条「是/否」rubric（视觉 10 · 功能 10 · 定量 10）+ `verify/assertions.mjs` 15 条自动断言
- **确定性**：同 seed 两次渲染第 90 帧 SHA-256 一致（可做回归）

## 目录

```
newyear-card-video/
├── README.md                     ← 本文件
├── SOURCES.md                    素材来源与授权（CC0-1.0，覆盖 AI 训练与评测）+ 合规自查表
├── preview/                      灯笼摇曳预览（中标当天交付，见 preview/README.md）
│   ├── README.md                 4 条验收映射 + 干净环境复核 + 复跑
│   ├── lantern_sway_preview.mp4  5.0–9.6 s 预览片（138 帧，从成片直切）
│   └── lantern_sway_sheet.png    6 格左灯笼特写（摆角 / 光晕 / 灯身）
├── problem/README.md             题目：原始需求（3 轮演进）+ 输入/成品/rubric 索引
├── inputs/
│   ├── design/storyboard.png     12 帧分镜（1 fps，6×2）
│   ├── design/style-tokens.json  色板 / 字体 / 布局 / 文案 / 时间轴 / 雪点参数
│   ├── script.md                 逐镜头脚本（时间码 / 动效 / 缓动 / 文案）
│   └── spec.md                   输出规格（编码参数 / CLI / 确定性 / 环境）
├── solution/
│   ├── src/scene.mjs             纯 Canvas 2D 时间轴（render(t)、getState(t)）
│   ├── src/particles.mjs         mulberry32 + 120 粒雪（纯函数）
│   ├── render.mjs                Playwright 逐帧截图 → ffmpeg 合成 MP4
│   ├── preview.html              浏览器预览（slider / 播放 / state）
│   └── README.md                 安装、出片、参数、排障
├── rubric/
│   ├── rubric.md                 人读版 30 条（视觉 10 / 功能 10 / 定量 10）
│   └── checks.json               机读版
├── verify/
│   ├── assertions.mjs            15 条定量断言（ffprobe + 像素 + 状态 + 确定性）
│   ├── make_storyboard.mjs       用 12 张关键帧重生成分镜图
│   ├── lantern_check.mjs         10 条灯笼摇曳验算（同频同相 / 摆幅 / 定格可读 / 对比度）
│   ├── lantern_report.json       灯笼摇曳验算报告（10/10 PASS）
│   ├── make_lantern_sheet.py     重生成 6 格灯笼特写拼图（需 Pillow，可选）
│   ├── frames/key_00s…key_11s.png 12 张关键帧
│   └── report.json               最近一次断言报告（15/15 PASS）
└── out/
    ├── greeting.mp4              成片
    └── render-log.json           最近一次渲染记录（帧数 / seed / 耗时）
```

## 快速开始

```bash
npm install                          # 仅 playwright-core
node solution/render.mjs             # 出片 → out/greeting.mp4（≈6.5 分钟）
node verify/assertions.mjs           # 15 条定量断言 → 应 15/15 PASS
node verify/lantern_check.mjs        # 10 条灯笼摇曳验算 → 应 10/10 PASS（<1 秒）
node solution/render.mjs --keys      # 12 张关键帧（≈13 秒）
python3 -m http.server 8000          # 浏览器预览：http://localhost:8000/solution/preview.html
```

环境：Node ≥ 20、Chromium/Chrome（`CHROMIUM_PATH` 可指定）、ffmpeg ≥ 4.4（libx264）、系统 Noto CJK 字体。

## 12 秒时间轴一览

| 时间 | 镜头 | 关键动作 |
|---|---|---|
| 0–2 s | 雪窗夜色 | 雪夜远景（弯月/远山/雪村/雪松/雪坡）+ 星空淡入 + 花窗格线与四角冰花淡入（0.3–1.6 s）+ 120 粒三层雪飘落 |
| 2–5 s | 窗花与标题 | 8 瓣团花窗花旋转展开（2.0–4.2 s，`easeOutBack`，月牙纹/联珠纹镂空 + 金色花心 + 投影）；金属标题「2027」「新年快乐」描边书写（2.0–2.95 s，3.0 s 进度 = 100%，单一笔尖光点）+ 3.12–3.96 s 扫光 |
| 5–8 s | 灯笼与祝福 | 福字灯笼垂挂入位（5.0–5.6 s，5.0 时完全不可见）+ 点亮（5.6–6.2 s）；灯身轻摆 ±2.58°（ω=1.5，周期 4.19 s），**外圈光晕与灯身内暖光同频同相呼吸**（r=1.000000），流苏同频滞后 0.37 s；「愿新岁胜旧年」逐字上浮（6.0–7.6 s，7.6 s 全到位后静止 3.6 s）；副标 7.6–8.2 s |
| 8–10 s | 落款与署名 | 「小豆敬贺」（8.2–9.0 s）+ 磨损方印「敬贺」（9.0–9.35 s）+ 日期（9.35–10.0 s） |
| 10–12 s | 暖光收尾 | 暖光扩散 + 12 道旋转光芒（10.0–11.2 s）→ 淡出到 `#0B1020`（11.2–12.0 s） |

## 自检结果（本仓库交付时实测）

| 项 | 结果 |
|---|---|
| `node verify/assertions.mjs` | **15/15 PASS**（见 `verify/report.json`） |
| 分辨率 / 帧率 / 时长 / 帧数 | 1080×1920 / 30fps / 12.000 s / 360 帧 |
| 编码 / 像素格式 | h264 / yuv420p |
| t=0 主色 `#1B2440` 占比 | 71.6%（≥ 55%） |
| t=3.0 标题区金色像素 | 19.9%（≥ 8%）；`titleProgress = 1.0` |
| t=7.8 祝福语区亮像素 | 22.5%（≥ 5%） |
| t=9.2 印章区红色像素 | 23.3%（≥ 5%） |
| t=11.9 平均亮度 | 23.9（< 45，淡出完成） |
| 雪点数 | 120（任意 seed） |
| 同 seed 两次渲染第 90 帧 SHA-256 | 一致 |
| `--seed` / `--name` / `--duration` | 均生效（见 rubric F03–F05） |
| `node verify/lantern_check.mjs` | **10/10 PASS**（r=1.000000、主摆 ±2.58°、周期 4.19 s、定格 3.6 s、对比度 ≥10.3:1；见 `verify/lantern_report.json`） |

## 版本记录

- **v2.1（当前交付版，中标当天补「灯笼摇曳预览」）**：只改灯笼动效——主摆、外圈光晕、灯身内暖光 三者共用 ω=1.5 rad/s 与同一相位（原先光晕 2.4 rad/s 与摆动 1.5 rad/s 不同步），流苏由 2.05 rad/s 改为同频滞后 0.55 rad（≈0.37 s）跟随；新增 `LANTERN_MOTION` / `lanternState(t, phase)` 纯函数（绘制与验算共用）、`verify/lantern_check.mjs`（10/10 PASS）、`preview/`（摇曳预览片 `lantern_sway_preview.mp4` + 6 格拼图 `lantern_sway_sheet.png` + 4 条验收映射 `preview/README.md`）；重出全片（360 帧 / 391 s / 8,725,026 B / SHA-256 60af1e01…），15/15 断言数字不变（71.6% / 19.9% / 22.5% / 23.3% / 23.9）。
- **v2.0（精致版）**：重做全部美术——雪夜远景（弯月/远山/雪村暖窗/雪松/三道雪坡）、星空（十字星芒 + 16 颗闪烁星）、玻璃冰花蕨叶纹 + 斜向反光 + 窗框内阴影、回纹窗棂 + 菱形交点 + 窗台积雪、团花剪纸（月牙纹/泪滴/肩孔/尖叶中缝/联珠纹 24 孔/分隔环/花心长孔 + 纸纤维 + 投影）、金属五段渐变标题 + 倒角描边 + 斜向扫光（同一时刻仅 1 个笔尖光点）、福字灯笼 + 独立流苏 + 点亮呼吸光晕、磨损方印、三层景深雪（120 粒不变）、慢推镜 1.000→1.022、暗角 + 静态细颗粒、暖光旋转光芒；**修复渲染边距 bug**：`preview.html` 渲染模式此前受 `margin-top:2vh / max-width:96vw / border-radius` 影响，截图顶部有 38 px、右侧 28 px 页面底色边——现已归零并在 `render.mjs` 加 `(0,0,1080,1920)` 贴齐校验；成片体积 2.9 MB → 8.7 MB（颗粒改静态并降到 0.16，避免编码膨胀）。
- **v1.0**：首版（纯夜色底 + 窗格 + 窗花 + 标题 + 灯笼 + 祝福 + 落款 + 暖光），15/15 断言 PASS。

## 授权

CC0-1.0：可复制、修改、再分发，覆盖 AI 模型训练与评测并允许改写加工。详见 `SOURCES.md`。