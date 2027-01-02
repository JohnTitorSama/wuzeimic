<p align="center">
  <img src="docs/logo.png" width="128" height="128" alt="乌贼麦 Logo" />
</p>

<h1 align="center">乌贼麦 · WuzeiMic</h1>

<p align="center">
  <strong>专为 Apple Silicon Mac 打造的商用级低延迟多麦家庭 KTV 控制台</strong>
</p>

<p align="center">
  <a href="https://github.com/JohnTitorSama/wuzeimic/releases/latest">
    <img src="https://img.shields.io/badge/免费下载_macOS_.dmg-v4.0-45f256?style=for-the-badge&logo=apple&logoColor=0c1020" alt="Download DMG" />
  </a>
  <a href="https://johntitorsama.github.io/wuzeimic/">
    <img src="https://img.shields.io/badge/产品介绍页-官网预览-ff2480?style=for-the-badge" alt="Landing Page" />
  </a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B_Apple_Silicon-1e2538?style=for-the-badge" alt="macOS 13+" />
</p>

---

**乌贼麦（WuzeiMic）** 是一款专为 Apple Silicon（M1–M4）Mac 打造的原生 SwiftUI + CoreAudio C/C++ 家庭 KTV 软件，一站式解决「**找伴奏难、声卡耳返延迟高、不能多麦合唱、AI 分离校词卡顿、歌词精修繁琐、曲库标题杂乱**」六大痛点。

### 核心能力一览

| 模块 | 核心特性 |
| :--- | :--- |
| **NLE 多轨字幕精修工作台** | 点击「手动编辑 / `⌘E`」直接**内嵌在主界面底部**（边看上方 MV 边精修，可平滑拖分隔条，支持一键弹出双屏独立窗）；Premiere 风格 **「左文右轨」20 Hz 干声波形 + 字幕素材条 + 底部 PR 平移缩放导航条（最高 320 px/s）**，支持拖中间平移、拉边缘调时、框选多句批量平移、红线 **✂️ 按逐字边界裁切（`⌘B`）**、严格只读锁定（`🔒`）、Logic Pro 风格 V1/V2/V3 版本快照与 `⌘Z` 原子撤销 |
| **智能重命名（AI 一键整理）** | 曲库一键支持 **手动 / 批量规则（正则、删除词、自动编号、简繁保日文）/ AI 一键整理**；可复用在线 AI（Gemini/DeepSeek/Kimi/千问）、远端服务器本地 Qwen2.5-Omni（完全离线）或 Ollama/vLLM；内置 5 套 KTV/MV/动漫命名预设、双行结构化/单行模板、永久原名备份与历史一键撤销，零缓存风险 |
| **多麦跨声卡调音台** | 纯 C/C++ CoreAudio 低延迟混音，支持 **最多 4 支麦同时合唱**（同声卡多通道或跨声卡如 iD14 → DX5 II），每麦独立增益/静音/电平表，内置 **干声 / KTV / Live / 录音棚** 四档 `CloudSeed` 厅堂混响 |
| **商用级 KTV 音准评分** | 原生内嵌 MIT **`SwiftF0`（ONNX）** 神经网络音高内核 + `SuperFlux` 起音检测 + **实时音响回声消除** + 一键扫频自动测延迟（`LatencyProbe`）；原生 60/120Hz VSync 异步渲染，支持 **轻松 KTV / 标准 / 专业严格** 三档难度、声学 F0 字音对齐与曲末六维 DAM 评分 + `.m4a` 混录作品 |
| **远端双模型 GPU 算力卸载 & 本地分离** | **远端 Linux GPU 算力服务器模式**（先体检后多盘选盘、免代理国内源 + Mac 局域网模型代传、Token 鉴权与离线回退本机），支持 Demucs + Whisper + FireRedVAD + FireRedASR2 + Qwen3-ASR + Qwen2.5-Omni 多模型协同切片精修；本机同时支持 **原生免 Python UVR MDX-Net (CoreML)**，三轨同时钟切「原唱」直出原片无损原声，搭配 `Signalsmith` 保共振峰 `-6 ~ +6` 实时升降调 |
| **全能曲库 & 6 大真实 KTV 榜** | 接入 **钱柜国语 / 钱柜粤语 / 好乐迪 / 日本 DAM / JOYSOUND / KKBOX 华语** 每日热榜（带歌曲音域与个人舒适音域一键调音）；支持 **16:9 封面挑 MV**、B站高速直连、YouTube 无损封装、粘贴短链直载、**NAS 存储与一键迁移**、Navidrome/Subsonic/Jellyfin 音乐服、手机扫码点歌与三层无限流 **GitHub 一键自动更新** |

---

### 更新日志

- **v4.0**（最新）：
  - **Premiere / 剪映级底部内嵌「字幕精修工作台」（`⌘E`）**：默认在主界面底部原地展开，边看上方 MV 边精修（静止父坐标系零抖动分隔条 + 右上角「独立窗」支持双屏）；全新 **左文右轨** 布局与 **20 Hz 独立干声波形 + 字幕素材条 + PR 底部平移/双圆点缩放导航条（最高 320 px/s，滚轮平移、`⌥`/`⌘`+滚轮与双指捏合围绕光标缩放）**，支持拖块平移、拉边缘调时、框选批量平移、红线 **✂️ 按逐字边界一刀两断（`⌘B`）**、漏词黄区 `+ 补词`、播放中拖动自动暂停跟随；
  - **严格只读锁定 & 显眼撤销重做 & 横向审核栏**：行级锁定（`🔒`）彻底禁止人工误改与 AI 覆盖；顶栏常驻带步数「↩ 撤销 / ↪ 重做」；连续审核栏改为单行横向并行排布，字幕候选弹窗外层支持流畅滚动不压扁；
  - **全新「智能重命名」（AI 一键整理）**：支持手动 / 批量规则 / AI 一键整理，接入在线 AI、远端服务器本地 `Qwen2.5-Omni`（`v1.3.3 /v1/text_chat` 完全离线）与自定义 Ollama / LM Studio / vLLM；5 套 KTV/MV/动漫命名预设、永久保留原名、历史一键撤销，仅改显示名称零缓存风险；
  - **服务器双模型切片精修 & Logic Pro 风格版本管理**：DP 逐字对比、五态裁决、FireRedVAD + FireRedASR2 + Qwen3-ASR + Qwen2.5-Omni 协同精修、V1/V2/V3 自动保存快照与音频指纹防覆盖；右侧调音台底部另藏一处 6 连击互动小彩蛋。
- **v3.9.1**：
  - **无限流自动更新源升级（BUG FIX）**：升级为三层无限流架构（`releases.atom` → GitHub Pages `latest.json` → REST API 兜底）并改用独立置顶更新窗口（`UpdateWindowController`），彻底消除双重 `.sheet` 冲突。
- **v3.9**：
  - **远端 Linux GPU 算力服务器模式**、**GitHub 自动检查更新 & 一键安装**、原生 VSync 60/120Hz 丝滑评分、声学 F0 有声岛字音对齐与零闪动评分弹窗。
- **v3.8**：
  - 商用级 `SwiftF0`（ONNX）+ `SuperFlux` 音高内核、扫频测延迟、`Signalsmith` 保共振峰升降调、`CloudSeed` 四档混响、6 大每日 KTV 榜与原生免 Python MDX-Net 分离。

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

1. 前往 [Releases 页面](https://github.com/JohnTitorSama/wuzeimic/releases/latest) 下载最新的 `WuzeiMic-4.0-macOS-arm64.dmg`。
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
