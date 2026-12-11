# Pink Galaxy Tree · 粉色星河手势圣诞树

A one-file web page: a glowing particle Christmas tree that you build with hand gestures in front of your phone's front camera, with synthesized music and built-in video recording.

一个单文件网页：对着手机前置摄像头做手势，一步步唤醒、长大、点亮一棵粉色发光粒子圣诞树，自带合成音效和录屏功能。

Made in December 2026 by Lin with Claude. · 2026 年 12 月，Suannai 与 Claude 一起完成。

---

## Contents · 目录

1. [Quick start · 快速开始](#quick-start--快速开始)
2. [Gestures · 手势](#gestures--手势)
3. [Controls · 按钮](#controls--按钮)
4. [How it works · 技术原理](#how-it-works--技术原理)
5. [Deploying · 部署](#deploying--部署)
6. [Tuning · 参数调节](#tuning--参数调节)
7. [Known issues · 已知问题](#known-issues--已知问题)
8. [Version history · 版本记录](#version-history--版本记录)

---

## Quick start · 快速开始

**EN**

1. Deploy `index.html` to any https host (see [Deploying](#deploying--部署)).
2. Open the link in **Safari** (iPhone) or **Chrome** (Android). In-app browsers often block the camera.
3. Read the guide that opens on first visit, then tap **Start** and allow the camera.
4. Turn off silent mode to hear the music.
5. Tap the pink record button, play through all five acts, tap again to stop and save.

**中文**

1. 把 `index.html` 部署到任意 https 网址（见[部署](#deploying--部署)）。
2. 用 **Safari**（iPhone）或 **Chrome**（安卓）打开链接。App 内置浏览器常常会拦截摄像头。
3. 第一次打开会弹出玩法说明，看完点 **Start**，允许使用摄像头。
4. 关掉手机静音键才能听到音乐。
5. 点右下角粉色录制键，把五幕玩一遍，再点一次停止并保存。

---

## Gestures · 手势

The gestures tell a story in five acts. Each act unlocks the next. Hold each pose for about half a second.

手势按五幕故事的顺序解锁，前一幕完成后，下一幕才会起作用。每个手势保持约半秒。

| Act · 幕 | Gesture · 手势 | Effect · 效果 | Unlocks when · 解锁条件 |
| --- | --- | --- | --- |
| I Awaken · 唤醒 | ☝️ Point up, hold still · 食指向上，保持不动 | Star rings + seed of light · 地面星环亮起，出现种子光 | Always · 一开始就能用 |
| II Grow · 生长 | 🌀 Draw circles with index finger · 食指画圈 | Tree spirals up; ~5 palm-size circles to full height · 树螺旋长高，约画 5 个手掌大小的圈长满 | After Act I · 唤醒之后 |
| III Light up · 点亮 | 👍 Thumbs up · 竖大拇指 | Candle star lights up · 点亮树顶烛火星星 | Tree fully grown · 树长满 |
| III Light up · 点亮 | ☝️ Point up again · 再次食指向上 | Fairy lights; repeat to cycle twinkle → rainbow → warm gold · 彩灯亮起，再做一次切换模式：闪烁 → 彩虹流动 → 暖金色 | Tree fully grown · 树长满 |
| IV Gifts & snow · 礼物与雪 | 🫶 Heart with both hands · 双手比心 | Heart floats up, 3 gifts drop (max 9) · 飘出爱心，掉下 3 个礼物（最多 9 个） | Tree fully grown · 树长满 |
| IV Gifts & snow · 礼物与雪 | 🙌 Both hands open, held still · 双手张开并保持不动 | Snow falls and settles on ground and branches · 开始下雪，地面和树上慢慢积雪 | After Act I · 唤醒之后 |
| IV Gifts & snow · 礼物与雪 | 👏 Clap ×4 · 拍掌 4 下 | Each clap builds ¼ of the snowman · 每拍一下拼出四分之一个雪人 | Tree fully grown · 树长满 |
| V Celebrate · 庆典 | ✌️ Left hand: index + middle together · 左手食指中指伸直并拢 | Comet + gold willow fireworks (1.5 s cooldown) · 流星飞上树顶，绽放金色柳絮烟花（间隔 1.5 秒） | Star lit · 星星已点亮 |
| V Celebrate · 庆典 | 🖐️ Right hand alone, fingers spread · 只举右手，五指张开 | Tree bursts into a galaxy; lower hand to regather · 树炸成星海，手放下后重新聚拢 | Tree fully grown · 树长满 |
| Finale · 结局 | (automatic · 自动) | Chord + 3 comets + shooting stars · 结尾和弦、三连烟花、流星划过夜空 | Star + lights + ≥3 gifts + snowman + snow · 星星、彩灯、至少 3 个礼物、雪人、下雪全部完成 |

Tips · 小贴士: good light, hands 30–60 cm from the camera, one gesture at a time. · 光线充足，手离镜头 30–60 cm，一次只做一个手势。

---

## Controls · 按钮

The page shows no text while you play. Only these small round buttons:

玩的时候画面上没有任何文字，只有这几个小圆按钮：

| Button · 按钮 | Where · 位置 | What it does · 作用 |
| --- | --- | --- |
| Pink camera icon · 粉色摄像头图标 | Centre of top half · 上半屏中央 | Starts the camera; hides itself · 开启摄像头，开启后自动隐藏 |
| Camera on/off · 摄像头开关 | Top right · 右上角 | Hides the camera view so the tree fills the screen. Tracking keeps running; the small dot beside it glows when a hand is seen. Remembered next visit. · 隐藏摄像头画面，让圣诞树全屏显示。手势识别照常进行，旁边的小圆点亮起表示识别到手。下次打开会记住设置。 |
| Record · 录制 | Bottom right · 右下角 | Records the stage, camera view and music into an mp4 (webm on some Android). Preview, download or share after stopping. · 把舞台、摄像头画面和音乐一起录成 mp4（部分安卓为 webm），停止后可预览、下载或分享。 |
| ? | Bottom left · 左下角 | Opens the gesture guide. Hidden while recording; gestures pause while it is open. · 打开手势说明。录制时隐藏；说明打开时暂停手势识别。 |

The guide opens by itself only on the first visit (stored in `localStorage` as `pgt-guide-seen`).

说明只在第一次打开网页时自动弹出（记录在 `localStorage` 的 `pgt-guide-seen`）。

---

## How it works · 技术原理

**Stack · 技术栈**

| Part · 部分 | Tool · 工具 |
| --- | --- |
| 3D stage · 3D 舞台 | [Three.js](https://threejs.org) 0.160 (via CDN), custom GLSL point shaders with additive blending · 自定义 GLSL 粒子着色器，叠加混合发光 |
| Hand tracking · 手势识别 | [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) HandLandmarker 0.10.14, 2 hands, 21 landmarks each · 双手，每只手 21 个关节点 |
| Sound · 音效 | Web Audio API only, no audio files: oscillators, filtered noise, a generated reverb · 纯 Web Audio 合成，没有音频文件：振荡器、滤波噪声、生成的混响 |
| Recording · 录制 | Canvas `captureStream(30)` + `MediaRecorder`, audio from a `MediaStreamAudioDestinationNode` · 画布录流 + MediaRecorder，音频接自 Web Audio |

**Scene · 场景构成**

- **Tree · 树**: ~3,800 particles: a cone of 3,000 plus two spiral ribbons of 400. Colours #FF6B90, #FF9FB5, with #FFE8F0 and #FBC96B sprinkled on the outer layer. Growth, spiral-in and the galaxy burst all happen in the vertex shader (`uGrow`, `uExplode`). · 约 3800 颗粒子：3000 颗组成圆锥，再加两条各 400 颗的螺旋光带。生长、螺旋聚拢和炸成星海都在顶点着色器里完成。
- **Star · 星星**: an extruded 3D star with a shader that blends amber at the bottom, warm white in the middle and a gold rim, plus two camera-facing halo planes that breathe and pulse. · 挤出的 3D 五角星，着色器做出底部琥珀、中部暖白、边缘金色的烛火效果，外加两层始终朝向镜头的呼吸光晕。
- **Fireworks · 烟花**: a CPU particle pool of 12,000. Each spark gets gravity and drag every frame, and the heads emit trail particles. That is what makes the willow droop. · CPU 粒子池，共 12000 颗。每颗火花每帧都受重力和阻力影响，火花头会不断留下拖尾粒子，柳絮下垂的效果就是这样来的。
- **Gifts, snowman, snow cover, fairy lights** are separate point clouds revealed by uniforms. · 礼物、雪人、地面积雪、彩灯都是各自独立的粒子群，由 uniform 控制显现。
- **Camera journey · 镜头运动**: the camera starts close on the seed and pulls back as the tree grows (`placeCamera`). · 镜头一开始贴近种子，随着树长高慢慢拉远（`placeCamera`）。

**Gesture detection · 手势判断** (function `feat`, `classify`, `trackCircle`, `trackClap`)

- A finger counts as extended when its tip is farther from the wrist than its middle joint × 1.1. All distances are divided by the hand's size (wrist to middle knuckle), so they work at any distance from the camera. · 指尖到手腕的距离大于中间关节到手腕距离的 1.1 倍，就算这根手指伸直。所有距离都除以手的大小（手腕到中指根部），所以离镜头远近都能识别。
- A gesture fires after N consecutive frames (`NEED`) and only once per hold. · 连续 N 帧（`NEED`）识别到同一个手势才触发，保持不放也只触发一次。
- **Circle**: tracks the index tip over the last 0.9 s and adds up the angle swept around its centroid. The path must span ≥ 0.45 hand sizes in both directions. · **画圈**：记录过去 0.9 秒的食指尖轨迹，累加它绕轨迹中心转过的角度。轨迹横竖两个方向都要超过 0.45 个手掌大小。
- **Clap**: palm centres go from > 1.5 hand sizes apart to < 0.85 within 0.5 s, or one hand disappears as they merge. · **拍掌**：0.5 秒内两手掌心距离从大于 1.5 个手掌缩到小于 0.85 个手掌，或者两手合在一起时有一只手消失。
- **Left/right**: MediaPipe labels assume a mirrored selfie image. We feed raw frames, so the labels are swapped in `detect()`. · **左右手**：MediaPipe 的左右手标签是按镜像自拍画面算的，我们传进去的是原始画面，所以在 `detect()` 里把左右对调了。

**File map · 代码结构** (all in `index.html`)

| Section in the script · 脚本分段 | What's there · 内容 |
| --- | --- |
| `THREE SETUP` | renderer, camera fit, shared point shader · 渲染器、镜头适配、共用粒子着色器 |
| `background star dust` … `FX particle pool` | every visual element · 所有视觉元素 |
| `STORY STATE` | the `S` state object and `act.*` handlers with story gating · 状态对象 `S` 和带解锁条件的 `act.*` 动作 |
| `AUDIO` | synth helpers (`tone`, `bell`, `pluck`, `noise`) and the `SND` sound set · 合成函数和全部音效 `SND` |
| `CAMERA + HAND TRACKING` | camera start, MediaPipe load, skeleton drawing, gesture logic · 摄像头启动、模型加载、骨架绘制、手势逻辑 |
| `RECORDING` | composite canvas and MediaRecorder · 合成画布与录制 |
| `LOOP` | per-frame update and render · 每帧更新与渲染 |
| `CAMERA VIEW TOGGLE + GUIDE` | camera on/off, help sheet · 摄像头开关、玩法说明 |

Hidden test hook: `window.__magic` (e.g. `__magic.act.point(performance.now())`, `__magic.grow(1)`) lets you trigger acts from the browser console without a camera.

隐藏的测试接口：在浏览器控制台里用 `window.__magic`（例如 `__magic.act.point(performance.now())`、`__magic.grow(1)`），没有摄像头也能触发各幕效果。

---

## Deploying · 部署

The camera only works on **https** pages (or `localhost`). Opening the file directly from your phone will not work.

摄像头只能在 **https** 网页（或 `localhost`）上使用，直接在手机上打开 html 文件是不行的。

| Option · 方式 | How · 做法 | Notes · 说明 |
| --- | --- | --- |
| Cloudflare Drop | Drag the folder or a zip containing `index.html` onto the drop page · 把文件夹或含 `index.html` 的 zip 拖进去 | No account needed; the preview link lasts 1 hour unless claimed · 不用注册；链接 1 小时有效，认领后长期保留 |
| Vercel Drop | Drag onto vercel.com/drop · 拖到 vercel.com/drop | Free account; permanent link · 需要免费账号，链接长期有效 |
| GitHub Pages | Public repo → upload `index.html` → Settings › Pages › main · 公开仓库 → 上传 → Settings › Pages 选 main | Free, permanent, easy to update · 免费、长期、方便更新 |
| Local test · 本地测试 | `python -m http.server` then open `http://localhost:8000` on the computer · 在电脑上打开 | Camera works on localhost; phones need https · localhost 能用摄像头，手机必须用 https |

The page loads Three.js and MediaPipe from cdn.jsdelivr.net and the hand model (~8 MB) from storage.googleapis.com, so the phone needs internet access.

页面要从 cdn.jsdelivr.net 加载 Three.js 和 MediaPipe，从 storage.googleapis.com 加载约 8 MB 的手势模型，所以手机需要联网。

---

## Tuning · 参数调节

| What · 调什么 | Where · 在哪里 | Default · 默认值 |
| --- | --- | --- |
| Frames needed per gesture · 每个手势需要的帧数 | `const NEED = {…}` | point 5, star 6, gift 6, snow 12, fire 4, burst 8 |
| Growth per circle · 每画一圈长多少 | `swept / TAU * .25` in `detect()` | 0.25 (≈ 4–5 circles) |
| Circle minimum size · 画圈最小尺寸 | `.45 * f.s` in `trackCircle()` | 0.45 hand size |
| Clap distances · 拍掌距离阈值 | `d < .85`, `h.d > 1.5` in `trackClap()` | 0.85 / 1.5 hand sizes |
| Snowman per clap · 每次拍掌堆多少 | `S.buildT + .25` in `act.clap` | ¼ |
| Firework cooldown · 烟花冷却 | `cool('fire', 1500, now)` | 1.5 s |
| Camera panel height · 上半屏高度 | CSS `#top{height:34%}` and `#bottom{top:34%}` | 34% |
| Recording quality · 录制画质 | `videoBitsPerSecond: 8e6` | 8 Mbps |

---

## Known issues · 已知问题

- **Left/right swapped?** If the left-hand fireworks only work with your right hand, swap `'right'` and `'left'` in the `side:` line of `detect()`. · **左右手反了？** 如果左手烟花只有右手才能触发，把 `detect()` 里 `side:` 那一行的 `'right'` 和 `'left'` 对调。
- **Snow and clapping** both use two open hands; snow needs the hands to stay still for ~0.4 s. · **下雪和拍掌**都是双手张开，下雪需要双手静止约 0.4 秒。
- **iOS silent switch** mutes Web Audio, and also the recorded audio. · **iPhone 静音键**会让网页音效没声音，录出来的视频也没声音。
- **Older phones** may drop frames with fireworks plus snow; lower `FN` (fx pool size) or `SN` (snowflakes). · **旧手机**同时放烟花和下雪可能掉帧，可以调小 `FN`（烟花粒子池）或 `SN`（雪花数）。
- **In-app browsers** (WeChat, Instagram…) usually block the camera. Open the link in Safari or Chrome. · **App 内置浏览器**（微信、Instagram 等）通常不给摄像头权限，请用 Safari 或 Chrome 打开。

---

## Version history · 版本记录

| Version · 版本 | Date · 日期 | Changes · 改动 |
| --- | --- | --- |
| v1 | 2026-12-07 | Pixel dot-matrix tree on Canvas 2D, Chinese UI; gestures: prayer to grow, point for lights, thumbs-up star, heart gifts, rub snowman, open palms snow · 像素点阵树（Canvas 2D），中文界面；手势：合十长树、食指彩灯、竖拇指星星、比心礼物、搓手雪人、张手下雪 |
| v2 | 2026-12-10 | Rebuilt in Three.js as the pink galaxy tree; candle star shader; gold willow fireworks; galaxy burst; Web Audio sound; English, text-free UI · 用 Three.js 重做成粉色星河树；烛火星星着色器；金色柳絮烟花；炸成星海；Web Audio 音效；全英文、无文字界面 |
| v3 | 2026-12-10 | Five-act story merging v1 and v2 gestures; fairy lights, gifts, particle snowman, snow cover, finale; in-page recording with sound · 五幕故事，合并 v1 和 v2 的手势；彩灯、礼物、粒子雪人、积雪、结局；页面内录制（带声音） |
| v4 | 2026-12-10 | Prayer → index-finger circles to grow; rubbing → clapping for the snowman · 合十改成食指画圈长树；搓手改成拍掌堆雪人 |
| v5 | 2026-12-11 | Camera view on/off (full-screen stage); gesture guide sheet (first visit + ? button, hidden while recording); this README · 摄像头画面开关（舞台全屏）；手势说明面板（首次自动弹出 + ? 按钮，录制时隐藏）；本 README |
