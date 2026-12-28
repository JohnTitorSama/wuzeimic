<p align="center">
  <img src="docs/logo.png" width="128" height="128" alt="乌贼麦 Logo" />
</p>

<h1 align="center">乌贼麦 · WuzeiMic</h1>

<p align="center">
  <strong>专为 Apple Silicon Mac 打造的商用级低延迟多麦家庭 KTV 控制台</strong>
</p>

<p align="center">
  <a href="https://github.com/JohnTitorSama/wuzeimic/releases/latest">
    <img src="https://img.shields.io/badge/免费下载_macOS_.dmg-v3.9.1-45f256?style=for-the-badge&logo=apple&logoColor=0c1020" alt="Download DMG" />
  </a>
  <a href="https://johntitorsama.github.io/wuzeimic/">
    <img src="https://img.shields.io/badge/产品介绍页-官网预览-ff2480?style=for-the-badge" alt="Landing Page" />
  </a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B_Apple_Silicon-1e2538?style=for-the-badge" alt="macOS 13+" />
</p>

---

**乌贼麦（WuzeiMic）** 是一款专为 Apple Silicon（M1–M4）Mac 打造的原生 SwiftUI + CoreAudio C/C++ 家庭 KTV 软件，一站式解决「**找伴奏难、声卡耳返延迟高、不能多麦合唱、AI 分离校词卡顿、歌词不同步**」五大痛点。

### 核心能力一览

| 模块 | 核心特性 |
| :--- | :--- |
| **多麦跨声卡调音台** | 纯 C/C++ CoreAudio 低延迟混音，支持 **最多 4 支麦同时合唱**（同声卡多通道或跨声卡如 iD14 → DX5 II），每麦独立增益/静音/电平表，内置 **干声 / KTV / Live / 录音棚** 四档 `CloudSeed` 厅堂混响 |
| **商用级 KTV 音准评分** | 原生内嵌 MIT **`SwiftF0`（ONNX）** 神经网络音高内核 + `SuperFlux` 起音检测 + **实时音响回声消除** + 一键扫频自动测延迟（`LatencyProbe`）；原生 60/120Hz VSync 异步渲染，支持 **轻松 KTV / 标准 / 专业严格** 三档难度、声学 F0 字音对齐与曲末六维 DAM 评分 + `.m4a` 混录作品 |
| **远端 GPU 算力卸载 & 免 Python 分离** | 新增 **远端 Linux 算力服务器模式**（先体检后多盘选盘、免代理国内源 + Mac 局域网模型代传、Token 鉴权与离线回退本机），Mac 零卡顿；本机同时支持 **原生免 Python UVR MDX-Net (CoreML)** 与 Demucs，三轨同时钟切「原唱」直出原片无损原声，搭配 `Signalsmith` 保共振峰 `-6 ~ +6` 实时升降调 |
| **全能曲库 & 6 大真实 KTV 榜** | 接入 **钱柜国语 / 钱柜粤语 / 好乐迪 / 日本 DAM / JOYSOUND / KKBOX 华语** 每日热榜（带歌曲音域与个人舒适音域一键调音）；支持 **16:9 封面挑 MV**、B站高速直连、YouTube 无损封装、粘贴短链直载、**NAS 存储与一键迁移**、Navidrome/Subsonic/Jellyfin 音乐服、手机扫码点歌与自带浏览器置顶悬浮栏 |
| **三方融合精准校词 & 波形编辑器** | 融合 **Apple Metal GPU (`mlx-whisper`) + macOS 原生 Vision 视频硬字幕 OCR + 多源网词/CC**，保留 MV 对白、支持纯本地免 API 或自配 Gemini / DeepSeek / Kimi / 千问 / Ollama（安装包零密钥）、外语双语罗马音、双击原地改字与 `⌘Z` 撤销波形编辑器 |
| **原生苹果质感 & 自动更新** | Apple HIG 一体化顶栏、真全屏演唱（3-2-1 倒计时点阵 + 开场歌名卡 + 鼠标悬停浮现控制条）、自定义壁纸自动取色；内置 **GitHub 自动检查更新**（支持关闭定期提醒与一键校验签名原地升级重启） |

---

### 更新日志

- **v3.9.1**（最新）：
  - **无限流自动更新源升级（BUG FIX）**：将更新源升级为三层无限流架构（GitHub `releases.atom` → GitHub Pages CDN `latest.json` → REST API 兜底），彻底解决共享出口 IP 偶发 `HTTP 403` 限流；
  - **独立原生更新窗口**：使用独立置顶 `NSWindow`（`UpdateWindowController`）彻底消除 macOS SwiftUI 双重 `.sheet` 冲突，设置页内点击升级即可弹出完整更新说明并实时显示下载进度条。
- **v3.9**：
  - **远端 Linux GPU 算力服务器模式**：新增「设置 → 远端服务器」，将 AI 伴奏分离与 Whisper 歌词听写/对齐卸载到局域网 Linux 服务器执行，支持先体检后多盘选盘、免代理国内源 + Mac 局域网模型代传、Token 鉴权、`systemd --user` 异常重启与离线自动回退本机；
  - **GitHub 自动检查更新 & 一键安装**：设置与菜单栏新增「检查更新…」，支持启动及定期弹窗提醒（附完整 Release 简介，可随时关闭定期检查）与一键校验 SHA-256 / 签名原地升级重启；
  - **商用级 VSync 流畅度、时间轴锁死与交互打磨**：剥离 22 Hz 麦克风表头独立刷新、锁定原生 VSync（60/120Hz）与异步光栅化 `Canvas` 根治动画卡顿；声学 F0 有声岛裁掉静音幽灵长条 + 歌词 SHA-256 指纹自动重对齐；播控栏 `⭐ 评分` 升级为零闪动独立弹窗，设置入口精准直达并高亮目标卡片；优化 KTV 评级分档（`70+ B / 80+ A / 86+ S / 92+ SS / 96+ SSS`）。
- **v3.8**：
  - **商用级 `SwiftF0`（ONNX）+ `SuperFlux` 音高内核**：内置 MIT ONNX Runtime 与 `SwiftF0`（132 KB），修复实时圆点与间奏黄圈，新增顶部主题配色评分横幅、参考 F0 曲线与三档评分难度；
  - **扫频测延迟 + 录音棚 DSP + 舞台仪式感**：新增 `LatencyProbe` 一键自动测延迟、MIT `Signalsmith Stretch` 保共振峰升降调与 `CloudSeed` 四档厅堂混响、3-2-1 倒计时点阵与开场歌名卡；
  - **6 大每日 KTV 榜单 + 个人音域自动调音 + 原生免 Python MDX-Net 分离**。

<details>
<summary>查看历史版本更新日志（v3.0 ~ v3.7）</summary>

- **v3.7**：独立 62.5 Hz 后台评分线程 + 实时音响参考波形回声消除（`SpeakerEchoCanceller`）+ 防漏音门限调节 + 手动字音高对齐与真曲实测调优。
- **v3.6**：点歌台新增 16:9「封面图片模式」、全渠道封面补全与防盗链适配、定时自动清理封面缓存。
- **v3.5.1**：修复窄窗口排版与右侧调音台裁切、修复系统绿钮全屏顶部空条、声卡面板通用自适应。
- **v3.5**：Apple HIG 全界面深度视觉重构（一体化顶栏、毛玻璃播控台、分页式原生设置窗口）与外语/粤语校词升级。
- **v3.4**：三轨同时钟无损原唱架构、Apple Metal GPU + Vision OCR 三方融合校词、多模型 AI Pro 与自定义接口（含 Ollama）、外语双语罗马音与专业波形编辑器。
- **v3.3**：两级智能 MV 歌词精排、专属歌词永久保存与 `.yrc/.lrc` 导出、双击视频字幕原地改字与可拖动悬浮编辑器、手机扫码点歌主题同步。
- **v3.2**：FFT-MPM 评分 + 曲末 DTW 六维 DAM 评分、B站高速 UpOS 镜像优选、NAS 存储目录配置与本地一键迁移、真全屏沉浸演唱。
- **v3.1**：原唱占比无级滑块、60fps 音准横条与实时评级、一键混录保存 `.m4a` 演唱作品。
- **v3.0**：首个公开版本，四合一曲库、4 麦低延迟跨声卡混音、AI 伴奏分离、自带浏览器悬浮工具栏与手机扫码点歌。

</details>

---

### 安装与首次打开

1. 前往 [Releases 页面](https://github.com/JohnTitorSama/wuzeimic/releases/latest) 下载最新的 `WuzeiMic-3.9.1-macOS-arm64.dmg`。
2. 双击 `.dmg`，将 **乌贼麦.app** 拖入 **Applications（应用程序）** 文件夹。
3. **首次打开放行**：免费分发版未经付费 Apple 公证，首次打开若提示“Apple 无法验证”或“已损坏”，放行一次即可永久正常使用（之后应用内自动更新会自动完成放行）：
   ```bash
   xattr -cr /Applications/乌贼麦.app
   ```
   或在 **系统设置 → 隐私与安全性** 底部点击 **「仍要打开」**。

---

### 安全与免责声明

- **零内置密钥与隐私保障**：所有云端 AI API Key 与远端服务器配置均由用户本机自行填写并仅保存在本机，安装包与代码不含任何密钥或个人凭证；全部内置第三方音频与推理组件均为 MIT 商用友好许可。
- **免责声明**：本软件仅供个人学习、声卡测试与家庭娱乐使用，不内置、不托管、不分发任何受版权保护的音视频内容。用户应对自己导入、播放或处理的音视频文件拥有合法使用权。
