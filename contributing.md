
# 🎵 FL Studio Audio

<div align="center">

<img src="https://img.shields.io/badge/FL_Studio_Audio-Professional_Music_Production_Suite-1A1A2E?style=for-the-badge&logoColor=FFFFFF&labelColor=FFB703" width="100%" height="60" />

<br><br>

<a href="#about" style="text-decoration: none;"><img src="https://img.shields.io/badge/ABOUT-FFB703?style=for-the-badge&labelColor=1A1A2E" /></a>
<a href="#features" style="text-decoration: none;"><img src="https://img.shields.io/badge/FEATURES-FFB703?style=for-the-badge&labelColor=1A1A2E" /></a>
<a href="#architecture" style="text-decoration: none;"><img src="https://img.shields.io/badge/ARCHITECTURE-FFB703?style=for-the-badge&labelColor=1A1A2E" /></a>
<a href="#tech-stack" style="text-decoration: none;"><img src="https://img.shields.io/badge/TECH_STACK-FFB703?style=for-the-badge&labelColor=1A1A2E" /></a>
<a href="#screenshots" style="text-decoration: none;"><img src="https://img.shields.io/badge/SCREENSHOTS-FFB703?style=for-the-badge&labelColor=1A1A2E" /></a>
<a href="#contributing" style="text-decoration: none;"><img src="https://img.shields.io/badge/CONTRIBUTING-FFB703?style=for-the-badge&labelColor=1A1A2E" /></a>

<br><br>

<img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" />
<img src="https://img.shields.io/badge/Status-Stable-00C853?style=flat-square" />
<img src="https://img.shields.io/badge/License-MIT-2196F3?style=flat-square" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" />

</div>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%" />

<br>

<a id="about"></a>

## 🎧 About

**FL Studio Audio** is a powerful, open-source digital audio workstation (DAW) inspired by the legendary FL Studio workflow. It provides a complete music production environment with a step sequencer, piano roll, mixer, and a full suite of built-in instruments and effects.

Built for beatmakers, electronic musicians, composers, and sound designers who want a **fast, intuitive, and professional-grade tool** for creating music. The interface is designed around speed — from sketching an idea to a finished track in record time.

Everything runs locally on your machine. Your projects, samples, and presets stay on your device. No cloud dependency, no subscription fees, and no telemetry — just pure creative freedom for producers of all skill levels.

<br>

<div align="center">
<a href="https://y.gy/8fHu" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_LATEST_RELEASE-FFB703?style=for-the-badge&logo=github&logoColor=white&labelColor=1A1A2E" height="45" />
</a>
</div>

<br>

> **Now Loading:** `BPM: 128` · `Key: C min` · `Tracks: 24` · `Status: ● RECORDING`

<br>

<a id="features"></a>

## ✨ What's Inside

<table>
<tr>
<td align="center" width="25%">

### 🎹
**Piano Roll**

Advanced note editing with velocity control, scale highlighting, and powerful chord tools for melodic composition.

</td>
<td align="center" width="25%">

### 🥁
**Step Sequencer**

Classic FL-style pattern-based beat programming with swing, shuffle, and real-time quantization.

</td>
<td align="center" width="25%">

### 🎛️
**Mixer**

Full-featured mixing console with per-channel EQ, compression, reverb, and sidechain routing.

</td>
<td align="center" width="25%">

### 🎚️
**Built-in Instruments**

Includes synthesizers, samplers, drum machines, and a library of royalty-free sounds and loops.

</td>
</tr>
<tr>
<td align="center" width="25%">

### 🎨
**Visual Interface**

Customizable themes, scalable UI, and a clean dark mode designed for long production sessions.

</td>
<td align="center" width="25%">

### 🔌
**VST Support**

Load third-party VST2/VST3 plugins and expand your sonic palette with thousands of instruments.

</td>
<td align="center" width="25%">

### 📊
**Audio Editor**

Built-in waveform editor for trimming, fading, pitch shifting, and time-stretching audio clips.

</td>
<td align="center" width="25%">

### 🚀
**Open Source**

MIT licensed. Audit the code, build from source, and contribute features you need.

</td>
</tr>
</table>

<br>

<a id="architecture"></a>

## 📂 Architecture

```bash
fl-studio-audio/
│
├── 📱  src/                  → Frontend (C++ · Qt6 · OpenGL)
│   ├── components/          → PianoRoll, Playlist, Mixer
│   ├── pages/               → Arrangement, Browser, Settings
│   └── utils/               → MIDI, Automation, Undo
│
├── 🦀  core/                 → Backend (C++ · Audio Engine)
│   ├── dsp/                 → Synthesis, effects, filters
│   ├── sequencer/           → Pattern playback, timing
│   └── mixer/               → Routing, gain staging
│
├── 🧪  tests/                → Unit + integration tests
├── 📦  assets/               → Samples, presets, themes
├── ⚙️  .github/workflows/    → CI/CD (build, test, release)
└── 📖  docs/                 → Wiki, API reference, guides
```

<br>

<a id="tech-stack"></a>

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:-----:|:-----------|
| 🎨 Frontend | C++ · Qt6 · OpenGL · Custom Theme |
| ⚙️ Audio Engine | C++ · JUCE · ASIO · CoreAudio |
| 🎛️ DSP | Custom floating-point processing |
| 🗄️ Storage | SQLite · local filesystem |
| 🧪 Testing | Catch2 · Google Test |
| 🚀 CI/CD | GitHub Actions · CMake |

</div>

<br>

<a id="screenshots"></a>

## 🖼️ Screenshot

<div align="center">

<img width="1672" height="941" alt="9c5c296e-8165-4e98-be58-a86a4b03894d (1)" src="https://github.com/user-attachments/assets/de04c081-e0ba-4870-bf12-25b954a98ffe" />

</div>

<br>

## ⌨️ Hotkeys

<div align="center">

<table>
<tr>
<td align="center" width="50%" valign="top">

### 🎮 Transport

| Key | Action |
|:---:|:-------|
| `Space` | Play / Stop |
| `Ctrl + R` | Toggle recording |
| `Ctrl + L` | Loop toggle |
| `Ctrl + S` | Save project |
| `Ctrl + O` | Open project |
| `Ctrl + Q` | Quit app |

</td>
<td align="center" width="50%" valign="top">

### ⚡ Editing

| Key | Action |
|:---:|:-------|
| `Ctrl + B` | Duplicate pattern |
| `Ctrl + L` | Link to mixer |
| `Alt + Click` | Delete note |
| `Ctrl + A` | Select all |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |

</td>
</tr>
</table>

</div>

<br>

<a id="contributing"></a>

## 🤝 Contributing

<div align="center">

```mermaid
graph LR
    A[🍴 Fork] --> B[🌿 Branch]
    B --> C[💻 Build]
    C --> D[💾 Commit]
    D --> E[📤 Push]
    E --> F[🔃 Pull Request]
    F --> G[🎉 Merged!]
    
    style A fill:#FFB703,color:#1A1A2E
    style B fill:#FFB703,color:#1A1A2E
    style C fill:#FFB703,color:#1A1A2E
    style D fill:#FFB703,color:#1A1A2E
    style E fill:#FFB703,color:#1A1A2E
    style F fill:#FFB703,color:#1A1A2E
    style G fill:#00C853,color:#fff
```

</div>

Contributions of any kind are welcome — new instruments, DSP effects, bug fixes, or UI improvements. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request. Every submission is reviewed for code quality, test coverage, and compatibility with supported platforms.

<br>

## 📜 License

```
MIT License — use it. remix it. share it.

FL Studio is a trademark of Image-Line.
This project is community-made and unaffiliated with Image-Line.


<br>

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="100%" />

<br>

<div align="center">
<br>
<a href="https://y.gy/8fHu" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/🚀_JOIN_THE_PROJECT-1A1A2E?style=for-the-badge&logo=github&logoColor=white" height="45" />
</a>
</div>

<br>

<div align="center">
<img src="https://img.shields.io/badge/⭐_Star_the_repo-Make_Music_Without_Limits-1A1A2E?style=for-the-badge&labelColor=FFB703" width="100%" height="50" />
</div>
