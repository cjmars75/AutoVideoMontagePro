
<img width="960" height="542" alt="Bildschirmfoto 2026-12-25 um 18 05 59" src="https://github.com/user-attachments/assets/c6a802a3-9466-44ad-9e04-432630729f26" />
# Auto Video Montage Pro (Generation 4 / v4.2) 🎬

**Cross-Platform AI Video Editing & Rough-Cut Assembly Assistant for macOS & Windows x64**

* **Rightsholder & Product Creator / Правовласник та Творець продукту:** Serhii Makarenko / Сергій Макаренко
* **Contact & Free Activation Keys:** `cjsmars@gmail.com`
* **Platforms:**
  * **macOS 13.0+:** Universal (Apple Silicon M1 / M2 / M3 / M4 & Intel 64-bit)
  * **Windows 10 / Windows 11 (x64):** Graphical Installer (`Setup.exe`) & Portable Package (`Portable.zip`)
* **UI & Documentation Languages:** 🇬🇧 English • 🇺🇦 Українська • 🇩🇪 Deutsch
* **GitHub Repository & Releases:** [github.com/cjmars75/AutoVideoMontagePro](https://github.com/cjmars75/AutoVideoMontagePro)

---

## 📖 Overview

**Auto Video Montage Pro** is an AI-powered video editing assistant designed to save **70% to 80% of post-production time** by automating the most tedious routine of rough-cut assembly:

1. **Normalizing audio levels** and selecting the cleanest master microphone in multicam shoots.
2. **Transcribing speech** locally via Faster-Whisper CTranslate2 (`large-v3-turbo` through `tiny`).
3. **Removing silent pauses**, dead air, and on-set technical chatter.
4. **Filtering bad takes & filler words** in classic **Auto-Cut Mode**, or preserving and stacking **100% of spoken takes** by scene in the new **Director's Mode** (`★ Best` + `Lanes` / `Audition`).
5. **Synchronizing multi-camera shoots** (2–5 cameras), including dynamic in-file pause resynchronization (e.g., OBS vs. iPhone).
6. **Exporting import-ready timelines** for **Final Cut Pro (`.fcpxml`)**, **DaVinci Resolve**, and **Adobe Premiere Pro (`.xml`)**, alongside `*_TEXT.srt` subtitles and detailed `*_REPORT.txt` logs.

---

## 🚀 What's New in v4.2

### 1. 🪟 Native Windows 10 / Windows 11 (64-bit) Edition
Auto Video Montage Pro now runs natively on Windows x64 PCs alongside macOS:
* **Graphical Trilingual Installer (`Auto Video Montage Pro v4.2 Windows Setup.exe`):** setup wizard in `🇬🇧 English`, `🇺🇦 Українська`, and `🇩🇪 Deutsch` with automated isolated AI runtime provisioning (`%LOCALAPPDATA%\AutoVideoMontage\ai_env`) and FFmpeg binaries (`%LOCALAPPDATA%\AutoVideoMontage\bin`).
* **Portable Package (`Auto Video Montage Pro v4.2 Windows Portable.zip`):** extract-and-run anywhere via `Start Auto Video Montage Pro.bat` or `Auto Video Montage Pro.exe`, featuring a 1-click dependency & FFmpeg installer inside the app.
* **Windows Hardware Acceleration:**
  * **NVIDIA RTX / GTX GPUs (CUDA FP16):** high-throughput Faster-Whisper CTranslate2 transcription (`large-v3-turbo` / `medium`) and LM Studio **CUDA** LLM inference.
  * **AMD Radeon / Intel / CPUs (Vulkan / ROCm / AVX2 INT8):** responsive CPU Faster-Whisper processing (`medium` / `small`) with automatic CPU/INT8 fallback when CUDA is absent, plus **Vulkan** / **ROCm** acceleration in LM Studio.
* **Resilient Windows Model Downloader:** direct symlink-free HTTPS model downloading (eliminating Windows `[WinError 1314]` / `[WinError 5]` privilege errors), SSL certificate fallback (`[SSL: CERTIFICATE_VERIFY_FAILED]`), Microsoft Store Python stub filtering, and full manual offline model folder detection.

### 2. 🇩🇪 Full German Localization (`🇩🇪 Deutsch`)
The entire application is now trilingual — **English (`🇬🇧`)**, **Ukrainian (`🇺🇦`)**, and **German (`🇩🇪`)**:
* Translated UI tabs, controls, dialogs, tooltips, and console logs.
* Full German language support inside the Windows Setup wizard.
* Complete German User Manual & EULA (`Teil 3: Benutzerhandbuch und EULA`) built into the in-app manual viewer.
* Native detection of German set chatter and commands in Director's Mode (*"Kamera läuft"*, *"Klappe"*, *"Schnitt"*, *"Noch einmal"*, *"Von vorne"*, etc.).

### 3. 🎬 New "Director's Mode" (Film / Narrative / Series / Game Shows)
Switch between two editing workflows right from the main workspace header:
* **✂️ Auto-Cut (Classic Mode):** strips dead air, filler words, false starts, and inferior retakes for interviews, vlogs, podcasts, and talking-head videos.
* **🎬 Director's Mode:**
  * **Preserves 100% of spoken takes:** never deletes alternative takes, keeping full creative choice for the director and editor.
  * **Cleans only dead air & set commands:** trims silences, breathing stalls, and production chatter (*"action"*, *"camera"*, *"cut"*, *"slate"*, *"take"*, *"rolling"*, *"мотор"*, *"камера"*, *"стоп"*, *"klappe"*, etc.).
  * **Scene-grouped take stacking (`Scene 01`, `Scene 02`...):** marks the AI-selected strongest take as **`★ Best`** on the primary track while neatly stacking alternative takes disabled above it.
  * **Two stack formats (`Lanes` and `Audition`)** across **all 3 pipelines**: Single Camera, Batch Folder, and Multicam (2–5 cameras).

### 4. 🧠 Enhanced AI Model Management & Final Master Polish
* **Speech Recognition (`Faster-Whisper CTranslate2`):** supports all 6 models — `large-v3-turbo` (via verified public mirrors `mobiuslabsgmbh` / `deepdml`), `large-v3`, `medium`, `small`, `base`, and `tiny`, including direct recognition when pointing to a specific model directory.
* **Semantic & Emotional Take Analysis:** UI readiness status and local offline path resolution for **`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`** (semantic take comparison) and **`superb/wav2vec2-base-superb-er`** (neural emotion classification), alongside the built-in **YIN F0** spectral pitch-cadence and inhalation detector.
* **Local LLMs (LM Studio) & Final Master Polish:** tailored hardware presets for Qwen 2.5 (3B / 7B / 14B) plus post-assembly verification in **`Algorithmic`**, **`Local LLM`**, or optional **`Cloud API`** (Google Gemini 3.5 / OpenAI) modes.
* **Built-in Auto-Updater:** checks `cjmars75/AutoVideoMontagePro` on GitHub Releases and provides 1-click automatic update and restart with Release Notes preview.

---

## ⚠️ Important Note: The Nature of Rough-Cut Assembly & AI Limits

**Auto Video Montage Pro** is engineered for automated **Rough Cut / First-Pass Assembly** and **Director's Take Prep**:
1. **AI does not replace human editorial judgment:** No neural network possesses artistic intuition, dramatic timing, or a filmmaker's creative vision.
2. **Story safety first (Over-cutting protection):** In Auto-Cut mode, algorithms are calibrated to preserve narrative integrity rather than risk cutting critical context. In Director's Mode, 100% of spoken takes are preserved.
3. **Final control stays with the creator:** Import the generated XML/FCPXML timeline into Final Cut Pro, DaVinci Resolve, or Adobe Premiere Pro for final creative polishing and take selection.

---

## 🛠 Core Production Pipelines & Features

* **🎥 Single Camera Montage:** Fast silence removal, filler/retake cleanup, or Director's Mode take stacking for solo creators and actors.
* **📁 Batch Multi-Clip Series Ingestion:** Chronologically stitches multiple clip takes into one virtual timeline without re-encoding, detecting retakes across file boundaries.
* **⏱️ Multicam Dynamic In-File Pause Resynchronization (OBS vs. iPhone):** Sliding cross-correlation detects OBS pause events to the millisecond, shifting tracks so all angles remain in 100% sync throughout.
* **🧩 Multi-Clip Multicam Anchoring & Master Audio Selection:** Aligns fragmented takes against a continuous master camera using acoustic fingerprinting, and measures audio SNR and room acoustics to designate the cleanest microphone as Master Audio.

---

## ⚙️ Quick Start & AI Configuration

1. **First Launch (`🧠 AI Models` Tab):**
   * Select a directory where models are stored (e.g., `~/Library/Application Support/AutoVideoMontagePro/Models` on macOS or `%LOCALAPPDATA%\AutoVideoMontage\Models` on Windows).
   * Click **Download Model** (`large-v3-turbo` or `medium`) or **Scan Models** if you copied model files offline (`model.bin`, `config.json`, `vocabulary.json`, `tokenizer.json`).
2. **Advanced AI Intelligence (Optional):**
   * Launch **LM Studio** on port `1234` with **Qwen 2.5** (3B / 7B / 14B) to enable local LLM context analysis and Final Master Polish.
   * Enable Semantic (`MiniLM-L12-v2`) and Emotional (`Wav2Vec2-ER`) analysis in **Settings**.
3. **Fine-Tuning Parameters:**
   * **Silence Threshold:** Pauses longer than `0.2–1.5s` are automatically cut.
   * **Padding In / Out:** Breathing room (in seconds) before the first word and after the last word of each segment.
   * **Stop Commands:** Spoken trigger words (*"stop"*, *"retake"*, *"again"*, *"стоп"*, *"заново"*, *"schnitt"*, *"noch einmal"*) automatically discard the preceding mistake in Auto-Cut mode.

---

## 🖥️ Hardware Compatibility & Acceleration Guide

### Windows 10 / Windows 11 (x64)
| Hardware Tier | GPU / CPU Specs | Recommended Whisper | Recommended Local LLM (LM Studio) |
| :--- | :--- | :--- | :--- |
| **NVIDIA GPU (CUDA)** | NVIDIA RTX / GTX (6–24+ GB VRAM) | `large-v3-turbo` / `large-v3` (CUDA FP16) | **Qwen 2.5 7B / 14B Instruct** (CUDA GPU Offload) |
| **AMD / Intel GPU** | AMD Radeon RX / Intel Arc | `medium` / `small` (CPU AVX2 INT8) | **Qwen 2.5 7B Instruct** (Vulkan / ROCm Offload) |
| **CPU Only** | Modern x64 CPU with AVX2 (16+ GB RAM) | `medium` / `small` (CPU INT8) | **Qwen 2.5 3B** (CPU) or **Algorithmic Mode** |

### macOS (Apple Silicon & Intel)
| Category | Mac Models | Hardware Specs (RAM / GPU) | Recommended Qwen Model | Setup / Acceleration |
| :--- | :--- | :--- | :--- | :--- |
| **Apple Silicon** | **Mac Studio / MacBook Pro / Mac mini (M1–M4)** | 16–96+ GB Unified Memory | **Qwen 2.5 7B / 14B Instruct** | **Metal GPU Offload: MAX** + Whisper `large-v3-turbo` |
| **Intel Top Tier** | **iMac 27" 5K (2019–2020)**, **MacBook Pro 16" (2019)**, **iMac Pro / Mac Pro** | 16–64+ GB RAM, AMD Radeon Pro 5300M–5700XT | **Qwen 2.5 7B / 3B Instruct** | **Metal GPU Offload: MAX** (4–6s per window) |
| **Intel Optimal** | **Mac mini (2018–2020)**, **MacBook Pro 13"/15" (2016–2020)** | 16–32 GB RAM, Intel Iris Plus / AMD 450–560X | **Qwen 2.5 3B / 1.5B Instruct** | **CPU Mode (AVX2)** (8–12s per window) |
| **Entry (8 GB RAM)** | **MacBook Air / MacBook Pro / Mac mini (8 GB RAM)** | 8 GB RAM | **No Local LLM** | Use **Algorithmic Mode** + Whisper `small` / `medium` |

---

## 🎞 NLE Import Workflow (Auto-Cut & Director's Mode)

All output files are saved directly inside your source media folder alongside `*_TEXT.srt` and `*_REPORT.txt`:

* **Final Cut Pro (`.fcpxml`):**
  * Import via `File -> Import -> XML...`
  * **`Lanes` Mode** (default, 100% DTD-safe across Single / Batch / Multicam): `★ Best` sits on the Primary Storyline; alternative takes sit above as disabled Connected Clips (`enabled="0"`). Press **`V`** to toggle any take.
  * **`Audition` Mode** (Single / Batch): creates a native `<audition>` stack (press **`Y`** and cycle takes with `←` / `→`) plus an extra `..._Lanes.xml` file for DaVinci Resolve / Premiere Pro.
* **DaVinci Resolve (`.fcpxml` / `_Lanes.xml` / `_Resolve.xml`):**
  * Import via `File -> Import -> Timeline...` (`Cmd+Shift+I` on macOS / `Ctrl+Shift+I` on Windows).
  * `★ Best` sits on `V1/A1`; alternatives are disabled on `V2/A2`, `V3/A3`... Press **`D`** to enable/disable any clip.
* **Adobe Premiere Pro (`.xml` / `_Lanes.xml` / `_Premiere.xml`):**
  * Import via `File -> Import...` (`Cmd+I` / `Ctrl+I`).
  * `★ Best` sits on `V1/A1`; alternatives are disabled on `V2/A2`, `V3/A3`... Press **`Shift+E`** (or *Enable*) to activate a take.

---

## 📦 Release Downloads (v4.2)

Download the latest installers directly from [GitHub Releases](https://github.com/cjmars75/AutoVideoMontagePro/releases):

* **macOS (Apple Silicon M1–M4 & Intel x64, macOS 13.0+):** `Auto Video Montage Pro v4.2.dmg`
* **Windows 10 / 11 (x64) — GUI Installer:** `Auto Video Montage Pro v4.2 Windows Setup.exe`
* **Windows 10 / 11 (x64) — Portable Archive:** `Auto Video Montage Pro v4.2 Windows Portable.zip`

---

## 📜 Non-Commercial Freeware Status / Некомерційний статус / Unentgeltliches Community-Projekt

* **🇬🇧 English:** **Auto Video Montage Pro** is a strictly non-commercial author and community project distributed **100% free of charge and without any profit or commercial intent**. No licenses are sold. Personal hardware-locked activation keys (`AVM251-...`) are issued **free of charge** via `cjsmars@gmail.com` solely for copyright protection, version integrity control, and preventing unauthorized commercial resale by third parties.
* **🇺🇦 Українською:** **Auto Video Montage Pro** є некомерційним авторським і спільнотним проєктом та поширюється виключно на **безоплатній основі**, без мети отримання прибутку. Програма та персональні ключі активації (`AVM251-...`, видаються через `cjsmars@gmail.com`) надаються **100% безкоштовно** — продаж ліцензій не здійснюється. Криптографічна прив’язка до обладнання використовується виключно для захисту авторських прав, контролю цілісності версій і запобігання незаконному комерційному перепродажу третіми особами.
* **🇩🇪 Deutsch:** **Auto Video Montage Pro** ist ein nicht-kommerzielles Autoren- und Community-Projekt. Die Bereitstellung der Software sowie die Ausstellung persönlicher Aktivierungsschlüssel (`AVM251-...`) über `cjsmars@gmail.com` erfolgen **vollständig kostenlos (unentgeltlich) und ohne jegliche Gewinnerzielungs- oder Ertragsabsicht**. Es findet kein Lizenzverkauf statt; die kryptografische Hardware-Bindung dient ausschließlich dem Urheberrechtsschutz, der Versionskontrolle und der Verhinderung eines unbefugten kommerziellen Weiterverkaufs durch Dritte.
