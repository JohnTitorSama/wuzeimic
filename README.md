<p align="center">
  <img src="docs/logo.png" width="128" height="128" alt="乌贼麦 Logo" />
</p>

<h1 align="center">乌贼麦 · WuzeiMic</h1>

<p align="center">
  <strong>专为 Apple Silicon Mac 打造的低延迟、全能家庭 KTV 控制台</strong>
</p>

<p align="center">
  <a href="https://github.com/JohnTitorSama/wuzeimic/releases/latest">
    <img src="https://img.shields.io/badge/免费下载_macOS_.dmg-v3.2-45f256?style=for-the-badge&logo=apple&logoColor=0c1020" alt="Download DMG" />
  </a>
  <a href="https://johntitorsama.github.io/wuzeimic/">
    <img src="https://img.shields.io/badge/产品介绍页-官网预览-ff2480?style=for-the-badge" alt="Landing Page" />
  </a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B_Apple_Silicon-1e2538?style=for-the-badge" alt="macOS 13+" />
</p>

---

**乌贼麦** 是一款专为 Apple Silicon Mac 打造的轻量原生家庭 KTV 软件，一站式解决「**找伴奏难、声卡耳返延迟高、不能多麦合唱、浏览器切窗麻烦**」四大痛点。

### 核心特性

- **四合一全能曲库**：
  - **B站 KTV 高速直连**：内置双流并行下载与原生无损 MP4 封装，几秒缓存开唱；
  - **YouTube 高清 MV 缓存**：支持高清画面无损封装与自动重试；
  - **复制链接直接加载**：直接粘贴 B站链接、`b23.tv` 分享短链、BV 号、YouTube / `youtu.be` / Shorts 或整段分享文案即可解析开唱；
  - **本地 / NAS 存储与自建音乐服**：支持配置 **NAS 媒体与 AI 伴奏存储目录** 并一键将本地下载的视频与 AI 伴奏无缝迁移至 NAS；自动发现本机音乐库与外接 NAS，智能配对同目录原唱与伴奏，支持 **Navidrome / Subsonic / Jellyfin** 音乐服。
- **多麦克风低延迟跨声卡 KTV 调音台**：
  - 支持 **最多 4 支麦克风同时合唱**（同声卡多通道如 `Audient iD14 In 1 + In 2`，或混插不同 USB 麦）；
  - **跨设备低延迟监听**：例如 `Audient iD14` 进麦 → `Topping DX5 II` 音响/耳机输出；
  - 每支麦独立增益、音量、静音、实时电平表与人声压缩，共享 KTV 混响、回声与防削波限幅器。
- **自带浏览器免登录直唱 + 双形态置顶悬浮工具栏**：
  - 直接用电脑自带的 Chrome / Safari 播 YouTube / B站 / QQ 音乐 / 网易云；
  - 乌贼麦一键缩小为 **右侧竖条工具栏** 或 **底部横条工具栏**，窗口置顶不遮视频画面。
- **Apple GPU 加速 AI 伴奏分离 + 原唱占比无级调节 + 实时升降调**：
  - 支持本地 AI 双轨分离（带实时进度条）与 3 秒离线快速消人声；
  - 播放栏支持 **「原唱 | 轻导唱 | 纯伴奏」** 三档切换 + **`0% ~ 100%` 原唱占比无级滑块**、**-6 ~ +6 半音实时升降调**、**「字幕 开 / 关」（`⌘L`）** 一键切换；
  - 自动检索逐字/逐行同步歌词，支持多版本切换与对时微调。
- **DAM 级六维 KTV 音准评分 + 演唱作品混录保存**：
  - 采用 FFT 加速 MPM（McLeod Pitch Method）基频引擎与**音响外放串音自适应门限**，AI 分离出原唱轨后自动开启 60fps 逐段点亮音高横条、入拍 `PERFECT/GREAT/GOOD` 提示与实时高低半音纠偏；
  - 曲末执行全局偏移校正 + **Sakoe-Chiba DTW 对齐**，输出 **音准 / 节奏 / 稳定度 / 长音 / 颤音 / 表现力** 六维 DAM 专业评分与 **`SSS ~ D`** 评级；
  - 一键 **「录音 ●」** 将带混响的多麦人声与当前升降调/导唱伴奏实时混录为高质量立体声 **`.m4a`** 作品，支持试听、导出与自动录制。
- **沉浸式真全屏演唱 + 手机扫码点歌 + 自定义壁纸自动配色**：全屏模式 100% 铺满视频画面，鼠标移动时平滑浮现毛玻璃工具栏、静止自动隐藏；支持局域网手机扫码点歌与自定义壁纸自动提取主题配色。

---

### 更新日志

- **v3.2**（最新）：评分引擎全面重构为 **FFT-MPM + 音响串音自适应过滤 + 曲末 DTW 六维 DAM 专业评分**（音准/节奏/稳定度/长音/颤音/表现力）与逐段精准点亮音高横条；**B站高速 UpOS 镜像优选 + 限速自动断点续传切换**（实测峰值 30~40+ MB/s 彻底解决后半段卡顿）；新增 **NAS 存储目录配置与本地视频+AI伴奏一键迁移**；修复移除曲库源同步清理歌曲并提供一键清理残留；升级**沉浸式真全屏演唱**（100% 全屏画面 + 鼠标移动自动显隐工具栏）。
- **v3.1**：新增原唱占比无级滑块（`0%~100%` +「原唱 / 轻导唱 / 纯伴奏」双行播放栏）、60fps 精准 KTV 音准横条与实时 `C~SSS` 评级及高低半音提示、一键混录保存立体声 `.m4a` 演唱作品与「作品」试听导出页；优化紧凑布局与悬浮评分视觉。
- **v3.0**：首个公开版本，支持四合一曲库、最多 4 支麦低延迟跨声卡混音、Apple GPU 加速 AI 伴奏分离、自带浏览器免登录直唱与双形态置顶悬浮工具栏、手机扫码点歌与壁纸自动配色。

---

### 安装与首次打开说明

1. 前往 [Releases 页面](https://github.com/JohnTitorSama/wuzeimic/releases/latest) 下载最新的 `乌贼麦-3.2-macOS-arm64.dmg`。
2. 双击 `.dmg`，将 **乌贼麦.app** 拖入 **Applications（应用程序）** 文件夹。
3. **首次打开说明**：免费分发版未经付费 Apple 公证，首次打开若出现“Apple 无法验证”或“已损坏”提示，按以下任一方式放行一次即可永久正常使用：
   - **方法 A（推荐，终端一行命令）**：
     ```bash
     xattr -cr /Applications/乌贼麦.app
     ```
   - **方法 B（图形界面）**：打开 **系统设置 → 隐私与安全性**，滑到底部点击 **「仍要打开」**。

---

### 免责声明

本软件仅供个人学习、声卡测试与家庭娱乐使用，不内置、不托管、不分发任何受版权保护的音视频内容。用户应对自己导入、播放或处理的音视频文件拥有合法使用权，并遵守相关平台服务条款与当地法律法规。
