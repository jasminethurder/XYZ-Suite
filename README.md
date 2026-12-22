<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.jpg">
  <img src="assets/banner-light.jpg" width="100%" alt="XYZ 全家桶：XYZ PaperReader、XYZ TeXFlow、XYZ FanPilot、XYZ VocalStudio、XYZ ScreenPilot、XYZ LanXfer">
</picture>

**简体中文** · [English](README.en.md)

六个开源小工具，读写论文、调风扇、修歌声、调显示器，也能在电脑之间传文件。<br>
前五个是用 SwiftUI 编写的 Mac 应用。新加入的 XYZ LanXfer 可以在 Mac 和 Windows 之间互传。

[软件一览](#软件一览) · [怎么配合](#六个软件怎么配合) · [安装](#安装) · [系统要求](#系统要求) · [从源码构建](#从源码构建)

</div>

## 软件一览

| | 软件 | 做什么 | 最新版本 |
|:-:|---|---|:-:|
| <a href="https://github.com/jasminethurder/XYZ-PaperReader"><img src="assets/icon-paperreader.png" width="64" alt="XYZ PaperReader 图标"></a> | **[XYZ PaperReader](https://github.com/jasminethurder/XYZ-PaperReader)** | 论文阅读器：粘贴 arXiv 链接，得到保留原版式的中文 PDF，对照着读，边读边问 | [![最新版本](https://img.shields.io/github/v/release/jasminethurder/XYZ-PaperReader?label=&color=7B6CF0)](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-TeXFlow"><img src="assets/icon-texflow.png" width="64" alt="XYZ TeXFlow 图标"></a> | **[XYZ TeXFlow](https://github.com/jasminethurder/XYZ-TeXFlow)** | LaTeX 编辑器：左边写源码，右边看 PDF，保存即编译；用中文解释编译错误；Codex 改稿逐处由你确认 | [![最新版本](https://img.shields.io/github/v/release/jasminethurder/XYZ-TeXFlow?label=&color=3B5BD9)](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-FanPilot"><img src="assets/icon-fanpilot.png" width="64" alt="XYZ FanPilot 图标"></a> | **[XYZ FanPilot](https://github.com/jasminethurder/XYZ-FanPilot)** | 风扇控制与温度监控：可编辑的“温度 → 转速”曲线，菜单栏常驻，后台几乎不耗电 | [![最新版本](https://img.shields.io/github/v/release/jasminethurder/XYZ-FanPilot?label=&color=3E8FA8)](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-VocalStudio"><img src="assets/icon-vocalstudio.png" width="64" alt="XYZ VocalStudio 图标"></a> | **[XYZ VocalStudio](https://github.com/jasminethurder/XYZ-VocalStudio)** | 唱歌修音混音：自动分开人声和伴奏，修音准、调音色、加混响，按喜欢的风格混好导出 | [![最新版本](https://img.shields.io/github/v/release/jasminethurder/XYZ-VocalStudio?label=&color=3B75F5)](https://github.com/jasminethurder/XYZ-VocalStudio/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-ScreenPilot"><img src="assets/icon-screenpilot.png" width="64" alt="XYZ ScreenPilot 图标"></a> | **[XYZ ScreenPilot](https://github.com/jasminethurder/XYZ-ScreenPilot)** | 外接显示器工具：让每个分辨率的文字都清楚，用 DDC 调亮度，拖动排列多台显示器 | [![最新版本](https://img.shields.io/github/v/release/jasminethurder/XYZ-ScreenPilot?label=&color=D9660F)](https://github.com/jasminethurder/XYZ-ScreenPilot/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-LanXfer"><img src="assets/icon-lanxfer.png" width="64" alt="XYZ LanXfer"></a> | **[XYZ LanXfer](https://github.com/jasminethurder/XYZ-LanXfer)** | 局域网互传文件、文件夹、截图和文字，支持在线直传和断点续传，Mac 与 Windows 都能用 | [![最新版本](https://img.shields.io/github/v/release/jasminethurder/XYZ-LanXfer?label=&color=2869F5)](https://github.com/jasminethurder/XYZ-LanXfer/releases/latest) |

---

## <img src="assets/icon-paperreader.png" width="34" align="top" alt=""> XYZ PaperReader

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/paperreader/home-zh.webp">
  <source type="image/avif" srcset="assets/paperreader/home-zh.avif">
  <img src="assets/paperreader/home-zh.webp" alt="动图：案头的远山从早晨变到夜晚；切到书架，每篇论文有自己的封面；点一本，书翻开就能读">
</picture>

- **一键导入、一键翻译**：arXiv 链接、论文网页、技术报告和本地 PDF 都能导入。翻译的是 LaTeX 源码，再重新编译，所以中文 PDF 保留原来的版式、公式和图表。
- **对照阅读**：原文、中文、左右对照、逐段双语四种模式，对照时按段落对齐滚动；划词翻译、引用卡片、高亮和批注。
- **AI 精读和对话**：一页讲清问题、方法和局限；对话里的关键事实带出处，点一下跳回原文。
- **领域追踪和文献管理**：一句话建一个研究方向，从 arXiv、Hugging Face 和官方博客里挑出最近值得读的；标出会议、CCF 等级和被引次数，复制 GB/T 7714、APA、BibTeX 引用。

**[完整介绍和更多演示 →](https://github.com/jasminethurder/XYZ-PaperReader)**　·　**[下载](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest)**

## <img src="assets/icon-texflow.png" width="34" align="top" alt=""> XYZ TeXFlow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/texflow-dark.png">
  <img src="assets/texflow-light.png" alt="截图：XYZ TeXFlow 左边是 LaTeX 源码，右边是编译好的 PDF，顶部显示编译成功 0.5 秒；配色是原创主题宣纸（深色模式下显示墨夜）">
</picture>

- **保存即编译**：用你电脑上的 TeX Live（`latexmk`）编译，结果和命令行一致；自动判断用 pdfLaTeX、XeLaTeX 还是 LuaLaTeX，支持多文件项目。
- **中文错误提示**：常见错误都附有中文解释和修改建议，出错行标红，⌘' 依次跳到每个问题。
- **PDF 预览和 SyncTeX**：重新编译后停在原来的位置；⇧⌘J 从源码跳到 PDF，在 PDF 上 ⌘+点击跳回源码。
- **Codex 对话**：用中文说要改什么，Codex 在项目副本里修改，改动按处列出，你逐处接受或拒绝。
- **11 套编辑器主题**：每套都有浅色和深色两版，包括 XYZ 原创的“宣纸 · 墨夜”和“青瓷”。

**[完整介绍 →](https://github.com/jasminethurder/XYZ-TeXFlow)**　·　**[下载](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest)**

## <img src="assets/icon-fanpilot.png" width="34" align="top" alt=""> XYZ FanPilot

<table>
  <tr>
    <td width="72%"><img src="assets/fanpilot-curve.png" alt="截图：风扇控制页的温度曲线编辑器，横轴是 CPU 温度，纵轴是风扇转速，绿点标出当前温度对应的转速；下方列出五个控制点"></td>
    <td width="28%"><img src="assets/fanpilot-menubar.png" alt="截图：菜单栏面板，显示两个风扇的转速、CPU/GPU/SSD/电池温度，以及系统自动、静音、均衡、性能、全速五个预设"></td>
  </tr>
</table>

- **三种模式**：交给系统、固定转速、按温度曲线自动调节。曲线直接拖动控制点编辑，内置静音、均衡、性能三个预设。
- **温度监控**：读取全部 SMC 温度传感器（CPU、GPU、SSD、电池等），带走势图和最近 1–60 分钟的历史曲线。
- **菜单栏常驻**：显示温度和转速，展开面板一键切换预设；窗口关闭后后台 CPU 占用约 0.1–0.3%。
- **安全**：退出、崩溃、合盖或睡眠前，风扇自动交还 macOS；CPU/GPU 达到 98°C 时强制全速。

**[完整介绍 →](https://github.com/jasminethurder/XYZ-FanPilot)**　·　**[下载](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest)**

## <img src="assets/icon-vocalstudio.png" width="34" align="top" alt=""> XYZ VocalStudio

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/vocalstudio-dark.png">
  <img src="assets/vocalstudio-light.png" alt="截图：XYZ VocalStudio 主窗口，顶部是整首歌的波形，下面的剪辑轨上留了 3 个片段，删掉的部分是斜线空隙，成品 1:06；中间的音高编辑器里蓝色音块是识别出的音符，灰色细线是原始音高、橙色曲线是修音后的音高，删掉的开头压暗了；右边是修音参数（深色模式下显示深色界面）">
</picture>

- **一键处理**：拖入唱歌录音，自动分离人声和伴奏，识别调性和每个音符，套上默认的“温润贴耳”效果，马上就能试听。
- **自然修音**：把每个音往准的位置拉，保留颤音、滑音和尾音，音色不变；在音高编辑器里直接拖动音块改音，也有“电音效果”模式。
- **像剪视频一样剪辑**：在时间轴上拆分、删除片段，去掉开头的空白、跑调的一句或很长的间奏，也可以只留一段发布。人声、伴奏和修音一起剪，接缝自动交叉淡化；原始录音不动，删掉的部分随时能恢复。
- **音色、动态和空间**：带实时频谱的 EQ 曲线，齿音和刺耳控制，混响和延迟；导入时按录音自动补偿麦克风和环境的差别。
- **8 个内置预设和 A/B 对比**：从“温润贴耳”到“KTV 大混响”一键切换；和原声对比时两边音量自动对齐。
- **导出就能发**：自动响度（默认 -12 LUFS）和真峰值限幅；导出完整混音、人声、修音后的干声或伴奏，WAV 或 M4A。处理全部在本机完成，只有检查更新时会访问 GitHub。

VocalStudio 只支持 Apple 芯片。人声/伴奏分离用开源的 Demucs 模型，它的 Python 环境和模型不在安装包里，要按[它的 README](https://github.com/jasminethurder/XYZ-VocalStudio#人声伴奏分离引擎) 自己准备一次；不准备也能导入干声修音。

**[完整介绍 →](https://github.com/jasminethurder/XYZ-VocalStudio)**　·　**[下载](https://github.com/jasminethurder/XYZ-VocalStudio/releases/latest)**

## <img src="assets/icon-screenpilot.png" width="34" align="top" alt=""> XYZ ScreenPilot

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenpilot-dark.png">
  <img src="assets/screenpilot-light.png" alt="截图：XYZ ScreenPilot 主窗口，上面是带壁纸的显示器排列图，下面是每台显示器的亮度、清晰度和分辨率（演示数据）">
</picture>

- **高清渲染**：按两倍像素渲染再缩到面板上，“看起来像”选哪个尺寸文字都清楚，不再只有系统给的几个 HiDPI 选项；双 4K 拼接的 32:9 超宽屏能开到 5120 × 1440。
- **清晰度看得见**：每个分辨率都标出会不会糊、文字多大，放大镜里直接对比。
- **亮度和对比度**：外接显示器用 DDC/CI 直接调背光，不支持的可以软件调暗，多台能联动。
- **排列**：在带壁纸的排列图里拖动吸附，一键设为主显示器。
- **不怕设错**：改分辨率、开高清渲染后 15 秒内不确认就自动还原；退出应用时显示器回到原样。

**[完整介绍 →](https://github.com/jasminethurder/XYZ-ScreenPilot)**　·　**[下载](https://github.com/jasminethurder/XYZ-ScreenPilot/releases/latest)**

## <img src="assets/icon-lanxfer.png" width="34" align="top" alt=""> XYZ LanXfer

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lanxfer-dark.png">
  <img src="assets/lanxfer-light.png" alt="传输中心展示在线设备、实时速度、进度和收发记录，使用演示数据">
</picture>

- **跨平台互传**。两台电脑打开应用就能在局域网中发现彼此。拖入文件或文件夹，也能粘贴截图、发文字。
- **传输中心**。查看进度、速度和收发记录，跨设备搜索。只发给在线设备，失败后可手动重试。
- **接收确认**。默认自动接收，打开左下角的「接收前确认」可逐次询问。局域网直连使用明文 HTTP，请在可信网络内使用。跨网络可自行配置 SSH 中转。

**[完整介绍 →](https://github.com/jasminethurder/XYZ-LanXfer)**　·　**[下载](https://github.com/jasminethurder/XYZ-LanXfer/releases/latest)**

---

## 六个软件怎么配合

在 PaperReader 里读论文、记笔记、复制引用，到 TeXFlow 里写成论文；长时间翻译和编译时，FanPilot 按你设好的曲线控制风扇。VocalStudio 不在这条线上：写累了，唱一段，拖进去修好音、混好伴奏。ScreenPilot 管外接显示器，让这些窗口里的字都清楚。最后用 LanXfer 把论文 PDF 或混好的歌发到另一台电脑。

```mermaid
flowchart LR
    arxiv(["arXiv 论文"]) -->|"导入 · 翻译"| PR
    subgraph fan ["🌀 XYZ FanPilot：按你的曲线控制风扇"]
        direction LR
        PR["📄 XYZ PaperReader<br/>读论文"] -->|"笔记 · 引用"| TF["✍️ XYZ TeXFlow<br/>写论文"]
    end
    TF -->|"保存即编译"| pdf(["论文 PDF"])
```

| | XYZ PaperReader | XYZ TeXFlow | XYZ FanPilot | XYZ VocalStudio | XYZ ScreenPilot | XYZ LanXfer |
|---|:-:|:-:|:-:|:-:|:-:| :-: |
| 一键更新 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Apple 芯片 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Intel | ✅ | ✅ 未实测 | ✅ 未实测 | 不支持 | 不支持 | ✅ 未实测 |
| 需要 TeX | 生成中文 PDF 时需要 | 需要 | — | — | — | — |
| 需要 Codex | AI 功能需要 | 对话功能需要（可选） | — | — | — | — |
| 需要 Demucs | — | — | — | 分离人声和伴奏时需要，自己准备 | — | — |
| 需要管理员密码 | — | — | 安装风扇助手时输入一次 | — | — | — |
| Windows x64 | — | — | — | — | — | ✅ 未实测 |

## 安装

前五个软件提供 ZIP 压缩包。LanXfer 提供两种 Mac 芯片对应的 DMG，以及 Windows x64 安装版和便携版。

| 软件 | 下载 |
|---|---|
| XYZ PaperReader | [Releases › 最新版](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest)（`XYZ-PaperReader-版本号-macOS-universal.zip`） |
| XYZ TeXFlow | [XYZ-TeXFlow.zip](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest/download/XYZ-TeXFlow.zip) |
| XYZ FanPilot | [XYZ-FanPilot.zip](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest/download/XYZ-FanPilot.zip) |
| XYZ VocalStudio | [XYZ-VocalStudio.zip](https://github.com/jasminethurder/XYZ-VocalStudio/releases/latest/download/XYZ-VocalStudio.zip)（只支持 Apple 芯片） |
| XYZ ScreenPilot | [XYZ-ScreenPilot.zip](https://github.com/jasminethurder/XYZ-ScreenPilot/releases/latest/download/XYZ-ScreenPilot.zip)（只支持 Apple 芯片） |
| XYZ LanXfer | [macOS arm64 / x64 · Windows x64](https://github.com/jasminethurder/XYZ-LanXfer/releases/latest) |

1. 在 Mac 上解压 ZIP 或打开对应芯片的 DMG，把应用拖进“应用程序”。Windows 请运行 LanXfer 的 Setup 安装包，便携版需手动更新。
2. 这些应用没有经过 Apple 公证。第一次打开被系统拦下时，打开“系统设置 → 隐私与安全性”，在页面下方点“仍要打开”。如果提示“已损坏”，在终端运行下面的命令后再打开：

   ```bash
   xattr -dr com.apple.quarantine "/Applications/XYZ PaperReader.app" "/Applications/XYZ TeXFlow.app" "/Applications/XYZ FanPilot.app" "/Applications/XYZ VocalStudio.app" "/Applications/XYZ ScreenPilot.app"
   ```

3. 六个软件的安装版默认每天检查一次更新，有新版本时点“立即更新”，会自动下载、校验、替换并重新打开。VocalStudio 从 1.1.0 起才有一键更新，之前从源码构建的 1.0.0 要手动换一次，工程、预设和设置都会保留。

<details>
<summary><b>让 Codex 帮你装</b>（把这段提示词发给另一台 Mac 上的 Codex）</summary>

```text
帮我在这台 Mac 上安装 XYZ 系列的六个软件。VocalStudio 和 ScreenPilot 只支持 Apple 芯片，LanXfer 要按芯片选 DMG，其他三个使用通用 ZIP。
- XYZ PaperReader：https://github.com/jasminethurder/XYZ-PaperReader
- XYZ TeXFlow：https://github.com/jasminethurder/XYZ-TeXFlow
- XYZ FanPilot：https://github.com/jasminethurder/XYZ-FanPilot
- XYZ VocalStudio：https://github.com/jasminethurder/XYZ-VocalStudio
- XYZ ScreenPilot：https://github.com/jasminethurder/XYZ-ScreenPilot
- XYZ LanXfer：https://github.com/jasminethurder/XYZ-LanXfer

请按下面的步骤做：
1. 用 sw_vers 确认 macOS 是 14 或更高版本；版本不够就停下来告诉我。再用 uname -m 看是不是 Apple 芯片（arm64）；不是的话跳过 XYZ VocalStudio 和 XYZ ScreenPilot，并告诉我。
2. 对 LanXfer 从最新 Release 下载匹配芯片的 -arm64.dmg 或 -x64.dmg，挂载后按第 3 步复制应用，完成后卸载镜像。对其余仓库，从 https://api.github.com/repos/jasminethurder/<仓库名>/releases/latest 找到 .zip 安装包（TeXFlow、FanPilot、VocalStudio 和 ScreenPilot 的 Release 里还各有一个 update.json，那是给自动更新用的，不用下载），下载到一个新建的临时目录，用 ditto -x -k 解压。
3. 把解压或挂载后得到的 .app 原样复制到 /Applications，不要改名。如果 /Applications 里已经有同一个软件的旧版（包括改名前的 "Paper Reader.app"、"TeXFlow.app"、"FanPilot.app" 和 "LanXfer.app"），先退出它，再把旧版移到废纸篓，不要直接删除。
4. 这些应用没有经过 Apple 公证。复制完后对每个 .app 运行 xattr -dr com.apple.quarantine，再用 open 打开一次，确认能正常启动。
5. LanXfer 源码构建需要 Node.js 和 npm，应用在 dist 目录。其他软件只有在某个安装包下载失败或打不开时，才改为 git clone 那个仓库，按它 README 里“从源码构建”一节构建，再把 build/ 里生成的 .app 复制到 /Applications。构建需要 Command Line Tools；没装的话告诉我运行 xcode-select --install，不要替我点安装窗口。
6. 不要替我输入任何密码。XYZ FanPilot 控制风扇需要安装一个特权助手：打开应用后，告诉我去概览页点“安装助手”，管理员密码由我自己输入。
7. 依赖只检查、不安装：看看有没有 TeX（latexmk、xelatex）和 Codex 命令行（codex），然后告诉我缺什么、怎么装，由我决定装不装。PaperReader 和 TeXFlow 生成 PDF 需要 TeX，AI 功能需要 Codex。XYZ VocalStudio 自动分离人声和伴奏要一个装了 Demucs 的 Python 环境，它不在安装包里：看看 ~/Library/Application Support/XYZ VocalStudio/Separator/runtime.json 在不在，不在的话告诉我按 VocalStudio README 的“人声/伴奏分离引擎”一节准备，由我决定。
8. 最后列出每个应用的安装路径和版本号，以及还需要我手动做的事。
```

</details>

## 系统要求

- XYZ LanXfer 支持 macOS 13 及以上和 Windows x64。
- 其他软件需要 macOS 14 Sonoma 或更高版本。XYZ VocalStudio 和 XYZ ScreenPilot 还需要 Apple 芯片。
- **TeX**：PaperReader 生成中文 PDF、TeXFlow 编译都需要。推荐安装 [MacTeX](https://www.tug.org/mactex/)。
- **Codex**（可选）：PaperReader 的翻译、精读、对话和 TeXFlow 的 Codex 对话通过本机的 Codex 调用模型，用的是你自己的 ChatGPT / Codex 订阅。装了 ChatGPT 桌面版就能用，也可以运行 `npm i -g @openai/codex` 安装。
- **XYZ FanPilot**：读取温度不需要任何权限；控制风扇需要安装一个以 root 运行的小助手，安装时输入一次管理员密码。
- **XYZ VocalStudio**：人声/伴奏分离用开源的 Demucs 模型，在本机的 Python 里运行，Apple 芯片会用 GPU 加速。Python 环境和模型不随软件分发，要按[它的 README](https://github.com/jasminethurder/XYZ-VocalStudio#人声伴奏分离引擎) 自己准备一次；没有分离引擎时，仍然可以导入干声，或者分别导入人声和伴奏。
- 六个软件的界面都是简体中文。

## 从源码构建

前五个软件使用 Swift Package，需要 Xcode 或 Command Line Tools。LanXfer 使用 Electron 和 Preact，在其目录下用 Node.js 22.12+ 执行 `npm ci`、`npm start`。

```bash
git clone https://github.com/jasminethurder/XYZ-PaperReader.git
git clone https://github.com/jasminethurder/XYZ-TeXFlow.git
git clone https://github.com/jasminethurder/XYZ-FanPilot.git
git clone https://github.com/jasminethurder/XYZ-VocalStudio.git
git clone https://github.com/jasminethurder/XYZ-ScreenPilot.git
git clone https://github.com/jasminethurder/XYZ-LanXfer.git
```

具体的构建、测试和发布命令见各仓库 README 的“从源码构建”一节（VocalStudio 的在“安装”一节里）。

## 许可证

六个软件和本仓库都使用 [MIT 许可证](LICENSE)。
