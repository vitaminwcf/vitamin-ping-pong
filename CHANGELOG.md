# 更新日志（Changelog）

本文件记录「维C乒乓 · Vitamin Pong」的版本演进与每次改动，方便后续协作者了解来龙去脉、继续迭代。

## 版本时间线

| 版本 | 改动 | 说明 |
| --- | --- | --- |
| v1 | 初版 | 第一视角单文件 Canvas 乒乓球：透视球台、发球/挥拍、三档 AI、本地双人、胜利结算 |
| v2 | Codex 改造 | 改为「好友联机」版（PeerJS + WebRTC），青柠 vs 甜橙，房间码/邀请链接联机 |
| v3 | 本次（Doubao 改造） | 球拍自由移动（二维）+ 三套地标背景可选 + 首页场景选择 + 背景去维生素元素 |
| v4 | 本次（Doubao 改造） | 三套背景升级为 AI 高清插画：广西山水田园 / 青岛蓝天蓝海 / 深圳赛博科技，保留程序化剪影兜底 |
| v5 | 本次（Doubao 改造） | 球拍挥拍优化：来球时的遮挡击球 + 运动模糊残影 + 沿来球方向压拍 |
| v6 | 球场与操作更新 | 三城插画、双角色首页、快速挥拍判定和联机球路同步 |
| v7 | 维C与炒蛋 | 像素果园、双角色头像与名牌、自动适配横竖屏 |

> 仓库名演变：`ping-pong` → `vitamin-ping-pong` → `vitamin-pingpong`（当前）。线上地址固定为
> `https://vitaminwcf.github.io/vitamin-pingpong/`，旧地址会自动跳转。

## v7 改动详情（2026-12-29）

- 默认对阵为维C和炒蛋，炒蛋是戴煎蛋发夹的双马尾女孩。首页、比分牌、房间和结算统一使用新角色。联机时房主使用维C，加入者使用炒蛋。
- 移除三座城市的背景和场景选择，改用有维生素瓶小屋、橘子屋和像素爱心的果园。按屏幕方向加载相应构图。
- 重绘球台格纹和角色名牌，保留原来的击球判定、计分规则和本地战绩。

## v6 改动详情（2026-12-29）

- 首页集中显示对战入口和球场缩略图，比赛中显示比分。重新绘制标题、球场背景和弹窗，适配手机横竖屏。
- 三座城市共用一张 WebP 插画，按屏幕比例调整取景。球台和球网仅缓存绘制区域。
- 提高鼠标、触屏和键盘的响应速度。横扫加速变线，上挥压低球路，下挥挑高。增加回球指引、击球光圈和扣杀音效。
- 人机和好友联机共用接球判定。加入提前扫拍与稍晚触球的容错，回球消息补充弧线和速度参数，旧消息仍能使用默认值。

## v3 改动详情（本次）

### 1. 球拍自由移动（二维）
- `player` 新增 `y / aimY / vspeed` 三个字段；鼠标/触屏的 Y 轴、`W/S/↑/↓` 控制拍子上下。
- 移动平滑系数从 `exp(-dt*34)` / 上限 7 提升到 `exp(-dt*42~48)` / 上限 8.5~9.5，**响应更快、更跟手**，手感接近扣球。
- `aimAt(x,y)` 把屏幕 Y 映射到 `aimY ∈ [-1,1]`；`playerBat()` 用 `alt = .10 + (player.y*.5+.5)*.38`（约 0.10~0.48），保证拍子始终在本方近台、**不越过球网**。
- 击球时 `arrive()` 计算 `lift = clamp(1.28 - player.y*.5 - player.vspeed*.12, .6, 1.5)`：拍子高 = 低平快扣杀，拍子低 = 挑高；`launch(..., lift)` 和 `position()` 用 `lift` 缩放抛物线峰值。
- 保留原有「每连续接回 3 拍自动维C扣杀」机制。
- **联机协议未改**：`y` 是本地手感、不传输；`netFlight` 无 `lift` 时 `position()` 回退 `f.lift || 1`。

### 2. 三套地标背景
- 新增 `CITIES` 配置（`guangxi / qingdao / shenzhen`），每套含天空渐变、远近剪影、地平线光晕、强调色、灯带色等。
- 新增 `skyline()` 与一组可复用地标绘制函数：`peak / ridge / tower / spire / dome / pagoda / hibiscus / cathedral / windSculpture / pier / elephant / cocoon / boat`。
- 重写 `backdrop()`：天空渐变 → 地平线光晕 → 星星 → 地标剪影 → 地平线反光 → 地面 → 场边显示屏（显示城市英文名）→ 边缘压暗。
- 地标映射：
  - **广西**：喀斯特峰林 + 象鼻山（elephant 带拱洞）+ 日月双塔（pagoda）+ 南宁会展中心朱槿花（hibiscus）。
  - **青岛**：圣弥厄尔大教堂（cathedral）+ 五月的风（windSculpture 红色螺旋）+ 栈桥（pier）+ 帆船（boat）。
  - **深圳**：**春笋**（tower 曲线塔 + 竖向灯带）+ **春茧体育馆**（cocoon 宽扁穹顶 + 发光弧线）+ 平安金融中心（spire）。

### 3. 首页背景选择
- `#lobby` 内新增 `.bgpick`（「场景」标签 + 三个 `.bgbtn`：广西 / 青岛 / 深圳）。
- 新增 `syncBgButtons()`；点击按钮切换 `prefs.bg` 后 `save() + resize()` 重建背景。
- `prefs` 新增 `bg`（默认 `guangxi`），localStorage key 为 `vitamin-pong-2`，兼容读取旧 key `ping-pong-fp-v1`。

### 4. 背景去维生素元素
- 场边屏原「VITAMIN」文字与 `citrus()` 柑橘图形 → 换成城市英文名 + 发光圆点。
- 球台「柑橘 crest」→ 换成中性圆圈 + 圆点。
- **保留**游戏标题「维C乒乓 · Vitamin Pong」与青柠/甜橙水果头像（本次「去维生素」只针对背景，未动全局品牌）。

### 5. 其他
- 底部提示改为「移动鼠标 · ← → ↑ ↓」；「接球」玩法说明、canvas aria-label、meta description 同步更新。

## v4 改动详情（本次）

- 新增 `assets/bg-guangxi.jpg`、`assets/bg-qingdao.jpg`、`assets/bg-shenzhen.jpg` 三张 AI 高清背景图（Seedream 生成后转 JPG，约 2346×1005，单张 400–500KB）。
- 新增 `BG_IMGS` 映射、`bgImg` 缓存、`drawCover()`（等比例 cover 裁切）与 `loadBgImages()`（异步加载，加载完成后 `resize()` 重建背景）。
- `backdrop()` 优先绘制当前场景图片：图片填充球台上方天空区，底部渐隐融入地面；图片未加载或加载失败时，回退到 v3 的程序化地标剪影（离线双击 `index.html` 且缺少 `assets/` 也能玩）。
- 三套风格：**广西**=桂林山水田园（喀斯特峰林、漓江竹筏、稻田、薄雾、象鼻山与双塔）；**青岛**=蓝天蓝海海滨（栈桥、红瓦建筑、五月的风、帆船、海鸥）；**深圳**=赛博科技夜景（春笋大厦 + 春茧体育馆 + 霓虹高楼）。

## v5 改动详情（本次）

- `playerBat()` 重写挥拍：击球时拍子沿来球方向压拍（`hitDir`）、向前顶出（lunge）、更大旋转并轻微放大，模拟真实遮挡挥拍。
- 击球瞬间近端球改画在球拍**后面**（`occluded` 判定：回球初期 `player.hit>.26` 或 `f.t<.15`），球拍盖住球后球再飞出。
- 挥拍加入两层低透明度残影，形成运动模糊弧线。
- 本地 / 联机共用同一套挥拍逻辑，联机协议不变。

## 如何继续创作（给后续协作者）

- **文件结构**：`index.html`（内联 CSS/JS）+ `assets/`（三张背景图）+ `vendor/peerjs-1.5.5.min.js`（联机依赖，**勿动**）。
- **关键函数定位**（都在内联 `<script>` 里）：
  - 背景：`CITIES`、`skyline()`、各 `xxx()` 地标函数、`backdrop()`。
  - 球台/网：`drawTable()`、`net()`；实时层：`draw()`。
  - 球拍与击球：`playerBat()`、`arrive()`、`launch()`、`position()`、`step()`。
  - 联机：`connectRoom()`、`onPacket()`、`onlineStep()`、`roomPrefix`（`vc-pong-2-`）、`inviteBase`。
- **加一个新城市背景**：① 在 `BG_IMGS` 加图片路径并把图放进 `assets/` → ② 在 `CITIES` 加配色、在 `skyline()` 加一个 `case` 画剪影兜底 → ③ 在 `#lobby` 加一个 `.bgbtn` 按钮（`syncBgButtons()` 会自动同步）。
- **联机注意**：不要改数据包结构、`roomPrefix`、`vendor/peerjs`；球拍 `y` 是本地手感，不传输。
- **本地验证**：抽出内联 `<script>` 用 `node --check` 查语法；可用无头 Edge（CDP）加载页面截图冒烟；确认无控制台报错后再推 `main`。
- **发布**：推 `main` 后 GitHub Pages 自动重建（通常 10–60 秒生效），线上地址见顶部。
- **提交规范**：用清晰的中文 commit message，例如 `feat: ...` / `fix: ...` / `docs: ...`。
