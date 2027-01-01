# solution — 参考成品说明（雪窗剪纸 · 2027 元旦贺卡 · v2.1 精致版）

纯 Canvas 2D 的确定性时间轴：**页面里没有一张图片、没有一个第三方库**，全部画面（雪夜远景、冰花玻璃、回纹窗棂、120 粒三层雪、团花剪纸、金属描边书写标题、福字灯笼、逐字祝福、磨损方印、暖光光芒、暗角颗粒）都由代码在 1080×1920 画布上逐帧画出来；再用 Playwright 逐帧截图、ffmpeg 合成 12.0 s / 30 fps / H.264 的 MP4。

## 文件

| 文件 | 作用 |
|---|---|
| `src/particles.mjs` | `mulberry32(seed)` PRNG；`SNOW_COUNT = 120`；`makeSnow(seed,w,h)`、`snowPos(p,t)`（纯函数）；v2 起 120 粒雪按景深分远/中/近三层 |
| `src/scene.mjs` | `TIMELINE` 时间轴；`LANTERN_MOTION` 灯笼摇曳参数；`lanternState(t, phase)` 纯函数（主摆 / 光晕 / 灯身暖光同频同相，流苏滞后跟随）；静态美术离屏预绘制（常量种子 `FIXED`）；`createScene({canvas,tokens,seed,name}).render(t)`；`getState(t)` |
| `render.mjs` | CLI：起本地静态服务 → Chromium 打开 `preview.html?render=1` → 校验画布贴齐视口 (0,0,1080,1920) → 逐帧 `page.screenshot()` → `ffmpeg` 合成 |
| `preview.html` | 交互预览：时间轴 slider（0–12 s，步进 1/30 s）+ 播放/暂停 + 实时 state；`?render=1` 进入无 UI 的无边距渲染模式并暴露 `window.__scene` |
| `README.md` | 本文件 |

数据流：`inputs/design/style-tokens.json`（色板/字号/布局/文案/时间轴）→ `scene.mjs` 唯一的数据源；改 token 即改画面。

## 安装

```bash
cd newyear-card-video
npm install                                # 只装 playwright-core
# 需要本机已有 Chromium / Chrome；如不在默认路径，指定：
export CHROMIUM_PATH=/usr/local/bin/chromium
# 需要 ffmpeg / ffprobe（含 libx264）
```

## 出片（一条命令）

```bash
node solution/render.mjs
# → out/greeting.mp4  (1080×1920, 30fps, 12.0s, H.264 yuv420p, 360 帧)
# → out/render-log.json
```

常用参数：

```bash
node solution/render.mjs --seed 7 --name 张三           # 换雪花种子 / 落款署名
node solution/render.mjs --duration 6 --out out/card6s.mp4   # 时间轴线性压到 6 秒（180 帧）
node solution/render.mjs --keys                         # 只出 12 张关键帧 → verify/frames/key_00s..11s.png
node solution/render.mjs --only 90 --png /tmp/f90.png    # 只渲染第 90 帧（t=3.0s）
node solution/render.mjs --keep-frames                  # 保留 360 张 PNG（out/.frames/）
```

> 注意：`--duration 6` 这类试跑会覆盖 `out/render-log.json`，交付前请再跑一次默认全片恢复。

## 浏览器里预览

```bash
python3 -m http.server 8000        # 在仓库根目录执行（preview.html 需要 fetch inputs/...json）
# 打开 http://localhost:8000/solution/preview.html
```

- 拖动时间轴：画面随 t 实时重绘；
- 点「▶ 播放」：按 12 s 循环播放；
- 下方 state 实时显示 `phase / titleProgress / snowCount`。

> 必须走 http 访问（不能直接双击 file://，否则 `fetch` token 文件会被浏览器的同源策略拦）。

## 自检

```bash
node verify/assertions.mjs     # 15 条定量断言（ffprobe 7 条 + 像素/状态 6 条 + 雪点/确定性 2 条）
node verify/lantern_check.mjs  # 10 条灯笼摇曳验算（同频同相 / 摆幅 / 定格可读 / 对比度）
node verify/make_storyboard.mjs  # （可选）用 12 张关键帧重新合成 inputs/design/storyboard.png
```

## 结构要点（v2 精致版）

1. **确定性**：全部随机量来自 `mulberry32`——雪点用 `seed`（`--seed` 只影响雪点），静态美术用常量种子 `FIXED = 0x5eed2027`；无 `Math.random` / `Date.now`；同 seed 第 90 帧 SHA-256 两次一致；
2. **静态美术预绘制**：`buildBackground / buildStars / buildGlass / buildLattice / buildFlower / buildLantern / buildSeal / buildVignette / buildGrain` 在 `createScene` 时各画一次离屏 canvas；逐帧只做 `drawImage` 合成与动效，360 帧 ≈ 6.5 分钟；
3. **雪夜远景**：三段夜空渐变全部落在 `#1B2440 ±12` 容差内（保住主色断言）＋弯月、远山雪光脊线、雪村暖窗、雪松、三道雪坡；
4. **玻璃与窗棂**：四角蕨叶状冰花（主脉→羽枝→二级小枝递归）＋斜向反光带＋四边内阴影；外框木带、上亮下暗暗金外框、双层内框、4×6 格线、菱形交点、四角方形回纹、窗台积雪；
5. **团花窗花**：8 大瓣（尖端 V 缺口）+ 8 尖叶 → `destination-out` 镂空（月牙纹、泪滴孔、肩孔、叶中缝、联珠纹 24 孔、分隔环、花心长孔）→ `source-atop` 纸纤维/暖光/压暗 → 金色花心（金环 + 8 金珠 + 金盘红心）→ `blur(13px)` 剪影做投影；
6. **描边书写标题**：`titleLayer` 离屏层整段绘金属五段渐变 + 倒角描边，`source-atop` 叠斜向扫光带；主画布按「揭示矩形 ∩ 行带」裁剪逐行合成（暖色外发光 + 下沉暗影）；同一时刻只有一个笔尖光点（2027 → 2.00–2.47 s，新年快乐 → 2.47–2.95 s）；
7. **灯笼（v2.1 同步）**：灯身 sprite（斜纹挂绳、金属渐变盖、竖棱/腰线/高光、金「福」、底盖、珠）+ 独立流苏 sprite；入位自 y−520 落下，t=5.0 完全不可见；点亮用 `lighter` 光晕 + 灯体裁剪内暖光；**主摆与外圈光晕、灯身内暖光同一 ω=1.5 rad/s、同一相位（r=1.000000）**，流苏同频滞后 0.55 rad 跟随 —— 全部由 `lanternState(t, phase)` 一处计算，绘制与验算共用；
8. **印章**：抖动印边、印泥晕边、双线框、竖排「敬贺」、只在边缘/留白处做缺墨磨损（不伤字）；
9. **三层雪**：120 粒固定，远（细点）/中（柔光雪粒）/近（柔焦大光斑）——远中景画在窗花标题之下，近景画在落款之上，形成前后景深；
10. **后处理**：慢推镜 1.000→1.022、径向暗角、160×160 胶片颗粒 tile（静态不抖动，alpha 0.16）、暖光扩散 + 12 道旋转光芒 + 暖罩 + 淡出；
11. **参数化**：`--seed / --name / --duration / --out / --keys / --only`。

## 排障

| 现象 | 处理 |
|---|---|
| `找不到 Chromium / Chrome` | 设 `CHROMIUM_PATH=/path/to/chrome`（或 `chromium-browser`） |
| 字体全是方框 | 系统缺 `Noto Serif CJK SC` / `Noto Sans CJK SC`（Debian/Ubuntu：`apt install fonts-noto-cjk`） |
| `preview.html` 打开空白 | 没用 http 访问，见上「浏览器里预览」 |
| ffmpeg 报 `Unknown encoder libx264` | 装带 libx264 的 ffmpeg（Ubuntu：`apt install ffmpeg`） |
| `画布未贴齐视口 (0,0,1080,1920)` | 渲染模式样式被改坏：确认 `preview.html` 里 `html.render / body.render #stage` 的 `margin:0; max-width:none; border-radius:0` 仍在 |
| 渲染慢 | 360 帧 ≈ 6.5 分钟属正常（每帧一次 Chromium 截图 + 合成）；`--keys` 只要 ~13 秒 |