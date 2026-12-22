<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.jpg">
  <img src="assets/banner-light.jpg" width="100%" alt="XYZ Suite: XYZ PaperReader, XYZ TeXFlow, XYZ FanPilot, XYZ VocalStudio, XYZ ScreenPilot and XYZ LanXfer">
</picture>

[简体中文](README.md) · **English**

Six free, open-source apps for reading and writing papers, fan control, music, displays and file sharing.<br>
Five are native SwiftUI apps for Mac. XYZ LanXfer connects Mac and Windows computers.

[The apps](#the-apps) · [How they fit together](#how-they-fit-together) · [Install](#install) · [Requirements](#requirements) · [Build from source](#build-from-source)

</div>

> XYZ 全家桶 (“the whole XYZ family”) is the Chinese name of the suite. The apps' interface is in Simplified Chinese; menu and button names below are given in Chinese with an English gloss.

## The apps

| | App | What it does | Latest |
|:-:|---|---|:-:|
| <a href="https://github.com/jasminethurder/XYZ-PaperReader"><img src="assets/icon-paperreader.png" width="64" alt="XYZ PaperReader icon"></a> | **[XYZ PaperReader](https://github.com/jasminethurder/XYZ-PaperReader)** | Paper reader: paste an arXiv link, get a Chinese PDF that keeps the original layout, read the two side by side, and ask questions as you go | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-PaperReader?label=&color=7B6CF0)](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-TeXFlow"><img src="assets/icon-texflow.png" width="64" alt="XYZ TeXFlow icon"></a> | **[XYZ TeXFlow](https://github.com/jasminethurder/XYZ-TeXFlow)** | LaTeX editor: source on the left, PDF on the right, compiled on save; compile errors explained in plain Chinese; Codex edits that you accept one by one | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-TeXFlow?label=&color=3B5BD9)](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-FanPilot"><img src="assets/icon-fanpilot.png" width="64" alt="XYZ FanPilot icon"></a> | **[XYZ FanPilot](https://github.com/jasminethurder/XYZ-FanPilot)** | Fan control and temperature monitor: an editable temperature → fan speed curve, lives in the menu bar, uses almost no power in the background | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-FanPilot?label=&color=3E8FA8)](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-VocalStudio"><img src="assets/icon-vocalstudio.png" width="64" alt="XYZ VocalStudio icon"></a> | **[XYZ VocalStudio](https://github.com/jasminethurder/XYZ-VocalStudio)** | Vocal tuning and mixing for your own singing: separates the voice from the backing track, fixes pitch, shapes the tone and reverb, and mixes it back in the style you like | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-VocalStudio?label=&color=3B75F5)](https://github.com/jasminethurder/XYZ-VocalStudio/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-ScreenPilot"><img src="assets/icon-screenpilot.png" width="64" alt="XYZ ScreenPilot icon"></a> | **[XYZ ScreenPilot](https://github.com/jasminethurder/XYZ-ScreenPilot)** | External display tool: sharp text at every resolution, hardware brightness over DDC, drag-to-arrange displays | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-ScreenPilot?label=&color=D9660F)](https://github.com/jasminethurder/XYZ-ScreenPilot/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-LanXfer"><img src="assets/icon-lanxfer.png" width="64" alt="XYZ LanXfer"></a> | **[XYZ LanXfer](https://github.com/jasminethurder/XYZ-LanXfer)** | Send files, folders, screenshots and text between Macs and Windows PCs. Resume interrupted transfers. | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-LanXfer?label=&color=2869F5)](https://github.com/jasminethurder/XYZ-LanXfer/releases/latest) |

---

## <img src="assets/icon-paperreader.png" width="34" align="top" alt=""> XYZ PaperReader

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/paperreader/home-en.webp">
  <source type="image/avif" srcset="assets/paperreader/home-en.avif">
  <img src="assets/paperreader/home-en.webp" alt="Animation: the mountains on the desk change from morning to night; the bookshelf gives every paper its own cover; opening one starts reading">
</picture>

- **Import and translate in one click**: arXiv links, paper pages, technical reports and local PDFs. It translates the LaTeX source and recompiles it, so the Chinese PDF keeps the layout, math and figures.
- **Side-by-side reading**: original, Chinese, side by side and paragraph-by-paragraph bilingual modes, with paragraphs aligned as you scroll; selection translation, citation cards, highlights and notes.
- **Close reading and chat**: one page on the problem, method and limitations; key facts in chat answers carry their source, and a click jumps back to it.
- **Research radar and library**: describe a research direction in one sentence and get recent work worth reading from arXiv, Hugging Face and official blogs; venue, CCF rank and citation counts; citations in GB/T 7714, APA and BibTeX.

**[Full description and more demos →](https://github.com/jasminethurder/XYZ-PaperReader/blob/main/README.en.md)**　·　**[Download](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest)**

## <img src="assets/icon-texflow.png" width="34" align="top" alt=""> XYZ TeXFlow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/texflow-dark.png">
  <img src="assets/texflow-light.png" alt="Screenshot: XYZ TeXFlow with LaTeX source on the left and the compiled PDF on the right; the toolbar reports a successful compile in 0.5 s; the colours are the original Xuan theme (Moye in dark mode)">
</picture>

- **Compiled on save**: uses the TeX Live on your Mac (`latexmk`), so the output matches the command line; picks pdfLaTeX, XeLaTeX or LuaLaTeX by itself and handles multi-file projects.
- **Errors explained**: common errors come with an explanation and a suggested fix in Chinese; error lines are marked, and ⌘' steps through them.
- **PDF preview with SyncTeX**: stays where you were after each compile; ⇧⌘J jumps from source to PDF, ⌘-click in the PDF jumps back.
- **Codex chat**: say what to change, Codex edits a copy of the project, and every change is listed for you to accept or reject.
- **11 editor themes**, each in light and dark, including the original “Xuan · Moye” (宣纸 · 墨夜) and “Celadon” (青瓷).

**[Full description (Chinese) →](https://github.com/jasminethurder/XYZ-TeXFlow)**　·　**[Download](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest)**

## <img src="assets/icon-fanpilot.png" width="34" align="top" alt=""> XYZ FanPilot

<table>
  <tr>
    <td width="72%"><img src="assets/fanpilot-curve.png" alt="Screenshot: the temperature curve editor, CPU temperature across and fan speed up, with a green dot at the current temperature and five control points listed below"></td>
    <td width="28%"><img src="assets/fanpilot-menubar.png" alt="Screenshot: the menu bar panel with both fans, CPU/GPU/SSD/battery temperatures and the five presets"></td>
  </tr>
</table>

- **Three modes**: leave it to macOS, a fixed speed, or a temperature curve. Drag the curve's points to edit it; Silent, Balanced and Performance presets are built in.
- **Temperature monitor**: reads every SMC temperature sensor (CPU, GPU, SSD, battery and more), with sparklines and 1–60 minutes of history.
- **Lives in the menu bar**: shows temperature and fan speed, and switches presets in one click; with the window closed it uses about 0.1–0.3% CPU.
- **Safe by default**: the fans go back to macOS when the app quits or crashes, when the lid closes and before sleep; at 98 °C on any CPU/GPU sensor the fans go to full speed.

**[Full description (Chinese) →](https://github.com/jasminethurder/XYZ-FanPilot)**　·　**[Download](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest)**

## <img src="assets/icon-vocalstudio.png" width="34" align="top" alt=""> XYZ VocalStudio

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/vocalstudio-dark.png">
  <img src="assets/vocalstudio-light.png" alt="Screenshot: the XYZ VocalStudio main window, with the waveform of the whole song at the top and, below it, the clip lane keeping three clips with hatched gaps where parts were cut, 1:06 in total; in the pitch editor the blue blocks are detected notes, the thin grey line is the sung pitch and the orange curve the corrected pitch, with the cut opening dimmed; tuning settings on the right (dark interface in dark mode)">
</picture>

- **One step from recording to mix**: drop in a recording of your singing and it separates the voice from the backing track, finds the key and every note, and applies the default 温润贴耳 (“warm and close”) sound, ready to play.
- **Natural pitch correction**: pulls each note toward pitch while keeping vibrato, slides and note endings, without changing the timbre; drag notes in the pitch editor to move them, or switch to the 电音 (hard-tune effect) style.
- **Cut it like a video**: split the timeline into clips and delete what you don't want, such as silence at the start, an off-key line or a long instrumental break, or keep just one section to share. Voice, backing and tuning are cut together and crossfaded at the joins; the original recording is never touched, so anything cut can be restored.
- **Tone, dynamics and space**: an EQ curve over a live spectrum, de-essing and harshness control, reverb and delay; on import it measures the recording and compensates for the microphone and room.
- **8 built-in presets and A/B**: from “warm and close” to KTV-style big reverb in one click; comparisons with the original are level-matched.
- **Ready to share**: automatic loudness (−12 LUFS by default) and true-peak limiting; export the full mix, the vocal, the tuned dry vocal or the backing track as WAV or M4A. All processing happens on your Mac; it only goes online to check GitHub for updates.

VocalStudio needs Apple silicon. Vocal/backing separation uses the open-source Demucs model; its Python environment and model are not in the download, so you set them up once as described in [its README](https://github.com/jasminethurder/XYZ-VocalStudio#人声伴奏分离引擎) (Chinese). Without them you can still import a dry vocal and tune it.

**[Full description (Chinese) →](https://github.com/jasminethurder/XYZ-VocalStudio)**　·　**[Download](https://github.com/jasminethurder/XYZ-VocalStudio/releases/latest)**

## <img src="assets/icon-screenpilot.png" width="34" align="top" alt=""> XYZ ScreenPilot

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenpilot-dark.png">
  <img src="assets/screenpilot-light.png" alt="Screenshot: the XYZ ScreenPilot main window, with the display arrangement on top and brightness, sharpness and resolution for each display below (demo data)">
</picture>

- **Crisp mode (高清渲染)**: renders at twice the pixels and scales down to the panel, so text stays sharp at every “looks like” size, not just the few HiDPI sizes macOS offers; dual-4K 32:9 ultrawides can use 5120 × 1440.
- **Sharpness you can see**: every resolution shows whether it will blur and how large text gets, with a magnifier to compare.
- **Brightness and contrast**: drives the backlight over DDC/CI, falls back to software dimming, and can link several displays.
- **Arrangement**: drag displays, shown with their wallpapers, and they snap together; set the main display in one click.
- **Hard to get stuck**: resolution and crisp mode changes revert after 15 seconds unless you confirm, and quitting restores the display.

**[Full description (Chinese) →](https://github.com/jasminethurder/XYZ-ScreenPilot)**　·　**[Download](https://github.com/jasminethurder/XYZ-ScreenPilot/releases/latest)**

## <img src="assets/icon-lanxfer.png" width="34" align="top" alt=""> XYZ LanXfer

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lanxfer-dark.png">
  <img src="assets/lanxfer-light.png" alt="Transfer center showing example devices, speeds and recent files">
</picture>

- **Send across devices.** Open the app on both computers. Drag in files or folders, paste a screenshot or send a message.
- **Follow each transfer.** Check progress, search across devices and retry a failed send. Group sends skip offline devices.
- **Control what comes in.** Devices receive files automatically by default. Turn on the sidebar switch to review each request. Use a trusted LAN because the direct protocol is unencrypted. An optional SSH relay works across networks.

**[Full description →](https://github.com/jasminethurder/XYZ-LanXfer/blob/main/README.en.md)**　·　**[Download](https://github.com/jasminethurder/XYZ-LanXfer/releases/latest)**

---

## How they fit together

Read, annotate and cite papers in PaperReader, write your own in TeXFlow, and let FanPilot run the fans on your curve through long translations and builds. VocalStudio sits outside that chain: when you need a break, sing something, drop it in, and get it tuned and mixed. ScreenPilot manages the external display. LanXfer sends the finished PDF or audio file to another computer.

```mermaid
flowchart LR
    arxiv(["arXiv papers"]) -->|"import · translate"| PR
    subgraph fan ["🌀 XYZ FanPilot: fans on your curve"]
        direction LR
        PR["📄 XYZ PaperReader<br/>read"] -->|"notes · citations"| TF["✍️ XYZ TeXFlow<br/>write"]
    end
    TF -->|"compiled on save"| pdf(["your PDF"])
```

| | XYZ PaperReader | XYZ TeXFlow | XYZ FanPilot | XYZ VocalStudio | XYZ ScreenPilot | XYZ LanXfer |
|---|:-:|:-:|:-:|:-:|:-:| :-: |
| One-click updates | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Apple silicon | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Intel | ✅ | ✅ not tested on hardware | ✅ not tested on hardware | not supported | not supported | ✅ untested |
| Needs TeX | to build the Chinese PDF | yes | — | — | — | — |
| Needs Codex | for the AI features | for Codex chat (optional) | — | — | — | — |
| Needs Demucs | — | — | — | to separate vocals, set up yourself | — | — |
| Admin password | — | — | once, to install the fan helper | — | — | — |
| Windows x64 | — | — | — | — | — | ✅ untested |

## Install

The first five apps ship as ZIP files. LanXfer ships as a disk image for each Mac architecture and an installer or portable app for Windows.

| App | Download |
|---|---|
| XYZ PaperReader | [Releases › latest](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest) (`XYZ-PaperReader-<version>-macOS-universal.zip`) |
| XYZ TeXFlow | [XYZ-TeXFlow.zip](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest/download/XYZ-TeXFlow.zip) |
| XYZ FanPilot | [XYZ-FanPilot.zip](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest/download/XYZ-FanPilot.zip) |
| XYZ VocalStudio | [XYZ-VocalStudio.zip](https://github.com/jasminethurder/XYZ-VocalStudio/releases/latest/download/XYZ-VocalStudio.zip) (Apple silicon only) |
| XYZ ScreenPilot | [XYZ-ScreenPilot.zip](https://github.com/jasminethurder/XYZ-ScreenPilot/releases/latest/download/XYZ-ScreenPilot.zip) (Apple silicon only) |
| XYZ LanXfer | [macOS arm64 / x64 · Windows x64](https://github.com/jasminethurder/XYZ-LanXfer/releases/latest) |

1. On Mac, unzip or open the DMG and drag the app into Applications. On Windows, use the LanXfer Setup installer. The portable edition needs manual updates.
2. The apps are not notarized by Apple. If macOS blocks one the first time, open System Settings → Privacy & Security and click “Open Anyway” near the bottom. If it says the app is damaged, run this in Terminal and open it again:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/XYZ PaperReader.app" "/Applications/XYZ TeXFlow.app" "/Applications/XYZ FanPilot.app" "/Applications/XYZ VocalStudio.app" "/Applications/XYZ ScreenPilot.app"
   ```

3. Installed apps check for updates once a day, and 立即更新 (Update Now) downloads, verifies, replaces and reopens it. VocalStudio has one-click updates from 1.1.0; a 1.0.0 built from source has to be replaced by hand once, and projects, presets and settings are kept.

## Requirements

- XYZ LanXfer supports macOS 13 or later and Windows x64.
- The other apps require macOS 14 Sonoma or later. XYZ VocalStudio and XYZ ScreenPilot also need Apple silicon.
- **TeX**: needed by PaperReader to build the Chinese PDF and by TeXFlow to compile. [MacTeX](https://www.tug.org/mactex/) is recommended.
- **Codex** (optional): PaperReader's translation, close reading and chat, and TeXFlow's Codex chat call models through the Codex on your Mac, using your own ChatGPT / Codex subscription. The ChatGPT desktop app is enough, or install it with `npm i -g @openai/codex`.
- **XYZ FanPilot**: reading temperatures needs no permissions; controlling the fans needs a small helper that runs as root, installed once with your admin password.
- **XYZ VocalStudio**: vocal/backing separation runs the open-source Demucs model in Python on your Mac, on the GPU with Apple silicon. The Python environment and model are not shipped with the app; set them up once as described in [its README](https://github.com/jasminethurder/XYZ-VocalStudio#人声伴奏分离引擎) (Chinese). Without them you can still import a dry vocal, or the vocal and backing track as separate files.

## Build from source

The first five use Swift packages and require Xcode or the Command Line Tools. LanXfer uses Electron and Preact. Run `npm ci` and `npm start` in its directory with Node.js 22.12 or newer.

```bash
git clone https://github.com/jasminethurder/XYZ-PaperReader.git
git clone https://github.com/jasminethurder/XYZ-TeXFlow.git
git clone https://github.com/jasminethurder/XYZ-FanPilot.git
git clone https://github.com/jasminethurder/XYZ-VocalStudio.git
git clone https://github.com/jasminethurder/XYZ-ScreenPilot.git
git clone https://github.com/jasminethurder/XYZ-LanXfer.git
```

Each repository's README has the exact build, test and release commands.

## License

The six apps and this repository are released under the [MIT License](LICENSE).
