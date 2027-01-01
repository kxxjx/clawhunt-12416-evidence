# 灯笼摇曳预览 — 验收映射（v2.1 · 中标当天交付）

> 回应订单留言中的 4 条验收映射（「中标后当天先交摇曳预览确认，再补齐全题」）：
> **1）灯笼摆动与光晕同步；2）祝福字幕定格可读；3）摆幅自然不晕；4）参考成品干净环境独立打开。**
>
> 本目录是**摇曳预览包**（预览片 + 6 格特写拼图 + 说明）；完整题目包四件套（原始需求 / 输入素材 / 参考成品 / 30 条 rubric + 授权合规）在仓库其余目录，同一成片 `out/greeting.mp4` 已于中标当日 22:14 提交第一版（v2.0），**v2.1 是同日重出片**：只把灯笼光晕改成与摆动同频同相（原先光晕 2.4 rad/s 与摆动 1.5 rad/s 不同步），并把流苏改成同频滞后跟随，画面其余部分与 v2.0 完全一致。

## 本目录文件

| 文件 | 说明 |
|---|---|
| `lantern_sway_preview.mp4` | **摇曳预览片**：从最终成片 `out/greeting.mp4` 的 5.00 s 截到 9.60 s（138 帧 · 4.6 s · 1080×1920 · 30 fps · H.264 yuv420p · 3.5 MB）：灯笼垂挂入位 → 点亮 → 摇曳呼吸 → 祝福逐字上浮 → 英文副标 → 定格可读。帧由 `out/greeting.mp4` 直接剪切（同帧同码率 crf 15），不是另做的演示动画。 |
| `lantern_sway_sheet.png` | **6 格左灯笼特写**（3×2，1200×1486）：t = 5.60 / 6.20 / 6.77 / 7.33 / 8.37 / 9.43 s，逐一标注摆角、外圈光晕、灯身暖光；可见 7.33 s 左摆最大（−2.58°、光晕 0.76）↔ 9.43 s 右摆最大（+2.58°、光晕 1.00）的同步关系。 |

## 4 条验收映射（判据 → 实现 / 证据 → 实测）

| # | 判据 | 实现 / 证据 | 实测（`node verify/lantern_check.mjs`，10/10 PASS → `verify/lantern_report.json`） |
|---|---|---|---|
| 1 | 灯笼摆动与光晕同步 | `solution/src/scene.mjs` → `LANTERN_MOTION` + `lanternState(t, phase)`：主摆 `sin(ωt+φ)·0.045 rad`、外圈光晕 `0.88 + 0.12·sin(ωt+φ)`、灯身内暖光 `0.94 + 0.06·sin(ωt+φ)` 三者**共用同一 ω = 1.5 rad/s 与同一相位 φ**（左 0.0、右 1.7，左右错相）；流苏 `sin(ωt+φ−0.55)·0.11 rad` 同频滞后二次跟随。绘制与验算共用这一个纯函数。 | 采样 6.2–12.0 s 每帧 × 左右两盏 = 350 个状态：**r(sway, pulse) = 1.000000**、**r(sway, bodyGlow) = 1.000000**；t = 9.425 s 摆角 +2.58° 峰时 pulse = 1.00（= 基准 0.88 + 幅度 0.12）。光晕范围 0.76–1.00（不闪爆、不熄灭），灯身 0.88–1.00。 |
| 2 | 祝福字幕定格可读 | 祝福 6 字「愿新岁胜旧年」6.00 s 起逐字（间隔 0.22 s、单字 0.50 s）→ **7.60 s 全部到位**；副标 7.60–8.20 s 淡入；淡出 11.20 s 才开始；落款 8.20 s 起且位于祝福下方，不抢戏。 | 全字到位 → 淡出起 **静止 3.6 s**（副标到位后 3.0 s）；定格期间慢推镜缩放仅 +0.63%（不抖不跑位）；米白渐变最低档对主色对比度 **10.3 : 1**（最亮档 14.6 : 1，WCAG AAA）。 |
| 3 | 摆幅自然不晕 | 主摆 ±2.58°、周期 4.19 s、最大角速度 3.87°/s；流苏 ±6.30°、滞后 0.37 s、最大角速度 9.45°/s；5.00 s 入位前 drop=0（摆角恒 0、画外不可见）；5.60–6.20 s 点亮（light 0→1，点亮前不发光）。 | 见 `verify/lantern_report.json` 的 metrics：`swayMaxDeg 2.578`、`periodSec 4.189`、`maxSwayVelDegPerSec 3.868`、`tasselMaxDeg 6.303`、`tasselLagSec 0.367`。 |
| 4 | 参考成品干净环境独立打开 | 公开 GitHub 仓库 + `solution/README.md`（安装 / 出片 / 预览 / 排障）；干净目录 `git clone` → `npm ci` → 单帧渲染 / 关键帧 / 断言。 | 见下「干净环境复核」（复跑记录：clone、npm ci、单帧渲染、`verify/assertions.mjs` 15/15）。 |

> 画面证据的用法：先看 `lantern_sway_preview.mp4`（动态感受摆幅与光晕呼吸），再看 `lantern_sway_sheet.png`（数值对齐的 6 个瞬时），最后跑 `node verify/lantern_check.mjs` 复核数值。

## 干净环境复核

**对象**：公开仓库 `https://github.com/kxxjx/newyear-card-video`，commit `834ed64b901e0fb2edea37f2e4648dd48710ae32`
**环境**：Ubuntu 22.04.5（16 线程）· Node v22.24.0 · ffmpeg 4.4.2 · Chromium 146.0.7680.31（`/usr/local/bin/chromium`，`render.mjs` 默认探测路径）
**做法**：全新目录 `git clone`（无 node_modules、无任何缓存）→ `npm ci` → 单帧渲染 → 两套自检。原始记录见 `verify/clean_env_report.json`。

| 步骤 | 命令 | 结果 |
|---|---|---|
| 1 | `git clone https://github.com/kxxjx/newyear-card-video.git clean_clone_v21` | ok，HEAD = `834ed64b` |
| 2 | `npm ci --no-audit --no-fund` | ok，`added 1 package in 575ms`（唯一依赖 playwright-core） |
| 3 | `node solution/render.mjs --only 180 --png /tmp/clean_f180.png` | ok；`frame 180 (t=6.000s)` → SHA-256 `cd9417b4d3489d4c…`，与仓库 `verify/frames/key_06s.png` **逐字节相同**（干净环境可复现） |
| 4 | `node verify/lantern_check.mjs` | **10/10 PASS**（同频同相 r=1.000000、主摆 ±2.58°、周期 4.19 s、定格 3.6 s、对比度 10.3:1） |
| 5 | `node verify/assertions.mjs` | **15/15 PASS**（同 seed 第 90 帧 SHA-256 `677c16676314a7f8…` 一致） |

> 说明：全片 360 帧在这个 16 线程环境里约 6.5 分钟（`out/render-log.json`：`elapsedMs 391398`，其中编码 24.5 s）；`--keys` 约 13 秒。浏览器预览需 `python3 -m http.server 8000` 起本地 http（`preview.html` 要 fetch `inputs/design/style-tokens.json`）。

## 复跑

```bash
# 1) 数值验算（纯 Node，<1 秒）
node verify/lantern_check.mjs                     # 10/10 PASS → verify/lantern_report.json

# 2) 重切预览片（与交付版同一条 ffmpeg 命令）
ffmpeg -y -ss 5.0 -t 4.6 -i out/greeting.mp4 -c:v libx264 -preset medium -crf 15 -pix_fmt yuv420p -movflags +faststart preview/lantern_sway_preview.mp4

# 3) 重生成 6 格特写拼图（需 python3 + Pillow）
for f in 168 186 203 220 251 283; do node solution/render.mjs --only $f --png /tmp/lsw/f$f.png; done
python3 verify/make_lantern_sheet.py /tmp/lsw preview/lantern_sway_sheet.png

# 4) 整包自检
node verify/assertions.mjs                        # 15/15 PASS → verify/report.json
node verify/lantern_check.mjs                     # 10/10 PASS → verify/lantern_report.json
```