<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.jpg">
  <img src="assets/banner-light.jpg" width="100%" alt="XYZ Suite: XYZ PaperReader, XYZ TeXFlow, XYZ FanPilot and XYZ VocalStudio">
</picture>

[简体中文](README.md) · **English**

Four native macOS apps: read papers, write them, keep the Mac quiet while it works, and tune and mix your own singing.<br>
All written in SwiftUI, free and open source. The first three are built for both Apple silicon and Intel and update in one click; VocalStudio is built from source for now.

[The apps](#the-apps) · [How they fit together](#how-they-fit-together) · [Install](#install) · [Requirements](#requirements) · [Build from source](#build-from-source)

</div>

> XYZ 全家桶 (“the whole XYZ family”) is the Chinese name of the suite. The apps' interface is in Simplified Chinese; menu and button names below are given in Chinese with an English gloss.

## The apps

| | App | What it does | Latest |
|:-:|---|---|:-:|
| <a href="https://github.com/jasminethurder/XYZ-PaperReader"><img src="assets/icon-paperreader.png" width="64" alt="XYZ PaperReader icon"></a> | **[XYZ PaperReader](https://github.com/jasminethurder/XYZ-PaperReader)** | Paper reader: paste an arXiv link, get a Chinese PDF that keeps the original layout, read the two side by side, and ask questions as you go | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-PaperReader?label=&color=7B6CF0)](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-TeXFlow"><img src="assets/icon-texflow.png" width="64" alt="XYZ TeXFlow icon"></a> | **[XYZ TeXFlow](https://github.com/jasminethurder/XYZ-TeXFlow)** | LaTeX editor: source on the left, PDF on the right, compiled on save; compile errors explained in plain Chinese; Codex edits that you accept one by one | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-TeXFlow?label=&color=3B5BD9)](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-FanPilot"><img src="assets/icon-fanpilot.png" width="64" alt="XYZ FanPilot icon"></a> | **[XYZ FanPilot](https://github.com/jasminethurder/XYZ-FanPilot)** | Fan control and temperature monitor: an editable temperature → fan speed curve, lives in the menu bar, uses almost no power in the background | [![Latest release](https://img.shields.io/github/v/release/jasminethurder/XYZ-FanPilot?label=&color=3E8FA8)](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest) |
| <a href="https://github.com/jasminethurder/XYZ-VocalStudio"><img src="assets/icon-vocalstudio.png" width="64" alt="XYZ VocalStudio icon"></a> | **[XYZ VocalStudio](https://github.com/jasminethurder/XYZ-VocalStudio)** | Vocal tuning and mixing for your own singing: separates the voice from the backing track, fixes pitch, shapes the tone and reverb, and mixes it back in the style you like | No release yet<br>[Build from source](https://github.com/jasminethurder/XYZ-VocalStudio#从源码构建) |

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
  <img src="assets/vocalstudio-light.png" alt="Screenshot: the XYZ VocalStudio main window, with the waveform of the whole song and the 温润贴耳 (“warm and close”) preset at the top; in the pitch editor the blue blocks are detected notes, the thin grey line is the sung pitch and the orange curve the corrected pitch; tuning settings on the right (dark interface in dark mode)">
</picture>

- **One step from recording to mix**: drop in a recording of your singing and it separates the voice from the backing track, finds the key and every note, and applies the default 温润贴耳 (“warm and close”) sound, ready to play.
- **Natural pitch correction**: pulls each note toward pitch while keeping vibrato, slides and note endings, without changing the timbre; drag notes in the pitch editor to move them, or switch to the 电音 (hard-tune effect) style.
- **Tone, dynamics and space**: an EQ curve over a live spectrum, de-essing and harshness control, reverb and delay; on import it measures the recording and compensates for the microphone and room.
- **8 built-in presets and A/B**: from “warm and close” to KTV-style big reverb in one click; comparisons with the original are level-matched.
- **Ready to share**: automatic loudness (−12 LUFS by default) and true-peak limiting; export the full mix, the vocal, the tuned dry vocal or the backing track as WAV or M4A. Everything runs on your Mac, offline.

VocalStudio has no release and no automatic updates yet: build it from source (`./scripts/build-app.sh install`). It needs Apple silicon. Vocal/backing separation uses the open-source Demucs model; its Python environment and model are not shipped with the app, so you set them up once as described in [its README](https://github.com/jasminethurder/XYZ-VocalStudio#人声伴奏分离引擎) (Chinese). Without them you can still import a dry vocal and tune it.

**[Full description (Chinese) →](https://github.com/jasminethurder/XYZ-VocalStudio)**　·　**[Build from source](https://github.com/jasminethurder/XYZ-VocalStudio#从源码构建)**

---

## How they fit together

Read, annotate and cite papers in PaperReader, write your own in TeXFlow, and let FanPilot run the fans on your curve through long translations and builds. VocalStudio sits outside that chain: when you need a break, sing something, drop it in, and get it tuned and mixed.

```mermaid
flowchart LR
    arxiv(["arXiv papers"]) -->|"import · translate"| PR
    subgraph fan ["🌀 XYZ FanPilot: fans on your curve"]
        direction LR
        PR["📄 XYZ PaperReader<br/>read"] -->|"notes · citations"| TF["✍️ XYZ TeXFlow<br/>write"]
    end
    TF -->|"compiled on save"| pdf(["your PDF"])
```

| | XYZ PaperReader | XYZ TeXFlow | XYZ FanPilot | XYZ VocalStudio |
|---|:-:|:-:|:-:|:-:|
| One-click updates | ✅ | ✅ | ✅ | no; pull and rebuild |
| Apple silicon | ✅ | ✅ | ✅ | ✅ |
| Intel | ✅ | ✅ not tested on hardware | ✅ not tested on hardware | not supported |
| Needs TeX | to build the Chinese PDF | yes | — | — |
| Needs Codex | for the AI features | for Codex chat (optional) | — | — |
| Needs Demucs | — | — | — | to separate vocals, set up yourself |
| Admin password | — | — | once, to install the fan helper | — |

## Install

The latest releases of PaperReader, TeXFlow and FanPilot each have one zip for both Apple silicon and Intel (VocalStudio has no release yet; see [the end of this section](#build-xyz-vocalstudio-from-source)):

| App | Download |
|---|---|
| XYZ PaperReader | [Releases › latest](https://github.com/jasminethurder/XYZ-PaperReader/releases/latest) (`XYZ-PaperReader-<version>-macOS-universal.zip`) |
| XYZ TeXFlow | [XYZ-TeXFlow.zip](https://github.com/jasminethurder/XYZ-TeXFlow/releases/latest/download/XYZ-TeXFlow.zip) |
| XYZ FanPilot | [XYZ-FanPilot.zip](https://github.com/jasminethurder/XYZ-FanPilot/releases/latest/download/XYZ-FanPilot.zip) |

1. Unzip and drag the app into Applications.
2. The apps are not notarized by Apple. If macOS blocks one the first time, open System Settings → Privacy & Security and click “Open Anyway” near the bottom. If it says the app is damaged, run this in Terminal and open it again:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/XYZ PaperReader.app" "/Applications/XYZ TeXFlow.app" "/Applications/XYZ FanPilot.app"
   ```

3. After that there is nothing more to download by hand: each of these three apps checks for updates once a day, and 立即更新 (Update Now) downloads, verifies, replaces and reopens it.

### Build XYZ VocalStudio from source

VocalStudio has no release and no automatic updates yet. On a Mac with Apple silicon and the Command Line Tools (`xcode-select --install`), run:

```bash
git clone https://github.com/jasminethurder/XYZ-VocalStudio.git
cd XYZ-VocalStudio
./scripts/build-app.sh install
```

This builds the app and installs it in Applications, moving any older copy to the Trash first. To update, run `git pull` in that folder and the same command again. Set up the Demucs environment for vocal separation once, as described in [its README](https://github.com/jasminethurder/XYZ-VocalStudio#人声伴奏分离引擎) (Chinese).

## Requirements

- macOS 14 Sonoma or later; XYZ VocalStudio also needs Apple silicon.
- **TeX**: needed by PaperReader to build the Chinese PDF and by TeXFlow to compile. [MacTeX](https://www.tug.org/mactex/) is recommended.
- **Codex** (optional): PaperReader's translation, close reading and chat, and TeXFlow's Codex chat call models through the Codex on your Mac, using your own ChatGPT / Codex subscription. The ChatGPT desktop app is enough, or install it with `npm i -g @openai/codex`.
- **XYZ FanPilot**: reading temperatures needs no permissions; controlling the fans needs a small helper that runs as root, installed once with your admin password.
- **XYZ VocalStudio**: vocal/backing separation runs the open-source Demucs model in Python on your Mac, on the GPU with Apple silicon. The Python environment and model are not shipped with the app; set them up once as described in [its README](https://github.com/jasminethurder/XYZ-VocalStudio#人声伴奏分离引擎) (Chinese). Without them you can still import a dry vocal, or the vocal and backing track as separate files.

## Build from source

All four apps are Swift packages and need only Xcode or the Command Line Tools:

```bash
git clone https://github.com/jasminethurder/XYZ-PaperReader.git
git clone https://github.com/jasminethurder/XYZ-TeXFlow.git
git clone https://github.com/jasminethurder/XYZ-FanPilot.git
git clone https://github.com/jasminethurder/XYZ-VocalStudio.git
```

Each repository's README has the exact build, test and release commands.

## License

The four apps and this repository are released under the [MIT License](LICENSE).
