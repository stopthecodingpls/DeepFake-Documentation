# Deep Live Cam

**Source Code Installation Guide**

*Complete Setup Documentation*

Covers: Windows · macOS · Linux

Version 1.0 | Based on [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) (GitHub)

---

## 1. Overview

Deep Live Cam is an open-source real-time face-swap and video deepfake application. With a single source image it can replace faces in images, videos, and live webcam feeds at runtime using AI inference models.

This document covers everything required to install and run Deep Live Cam from source code, including:

- System hardware and software requirements
- Prerequisites (Python, FFmpeg, Git, etc.)
- Cloning the repository
- Downloading the required AI models
- Installing all Python dependencies
- GPU acceleration setup (NVIDIA CUDA, AMD DirectML, Apple CoreML)
- Running the application
- Common errors and debugging steps

> **ℹ️ Note:** This guide is for manual source-code installation. Pre-built packages are available at https://deeplivecam.net for users who prefer a one-click install.

---

## 2. System Requirements

### 2.1 Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | Intel Core i5 / AMD Ryzen 5 (any modern) | Intel Core i7 / AMD Ryzen 7 or higher |
| RAM | 8 GB | 16 GB or more |
| GPU (optional) | CPU-only mode supported | NVIDIA RTX 2060+ (8 GB VRAM) for real-time use |
| VRAM (GPU) | 4 GB | 8–12 GB for smooth live performance |
| Storage | 5 GB free space | 10 GB+ (models + output files) |
| Webcam | Any USB/built-in camera | 720p or higher for quality output |

### 2.2 Operating System Support

| OS | Version | GPU Support | Notes |
|----|---------|-------------|-------|
| Windows | 10 / 11 (64-bit) | NVIDIA CUDA, AMD DirectML | Visual Studio 2022 Runtimes required |
| macOS | 12 Monterey+ | Apple CoreML (M1/M2/M3) | Python 3.11 recommended for macOS |
| Linux | Ubuntu 20.04+ / Debian | NVIDIA CUDA | WSL2 requires USB webcam kernel patching |

### 2.3 Required Software Prerequisites

The following software must be installed before setting up Deep Live Cam:

| Software | Version | Purpose | Download URL |
|----------|---------|---------|--------------|
| Python | 3.10 (Windows/Linux) 3.11 (macOS) | Application runtime | https://python.org |
| pip | Latest | Python package manager | Included with Python |
| Git | Latest | Clone the repository | https://git-scm.com |
| FFmpeg | Latest | Video processing & encoding | https://ffmpeg.org |
| Visual Studio 2022 Runtimes | Latest | Windows native libraries | https://aka.ms/vs/17/release/vc_redist.x64.exe |
| CUDA Toolkit | 11.8 (NVIDIA users) | GPU acceleration | https://developer.nvidia.com/cuda-toolkit |

> **⚠️ Warning:** Python version is strictly validated at startup. Using Python 3.9 or 3.12+ may cause dependency conflicts. Stick to Python 3.10 on Windows/Linux and Python 3.11 on macOS.

---

## 3. Installation Steps

### 3.1 Clone the Repository

Open a terminal (or Command Prompt / PowerShell on Windows) and run:

```bash
git clone https://github.com/hacksider/Deep-Live-Cam.git
cd Deep-Live-Cam
```

### 3.2 Download AI Models

Deep Live Cam requires two AI model files (~300 MB total). These must be placed in the `models/` subfolder of the cloned repository.

| Model File | Purpose | Size |
|------------|---------|------|
| GFPGANv1.4.pth | Face enhancement (GFPGAN) | ~350 MB |
| inswapper_128_fp16.onnx | Core face swapping inference | ~256 MB |

Download both files from the official Hugging Face repository:

```bash
# GFPGANv1.4
https://huggingface.co/hacksider/deep-live-cam/resolve/main/GFPGANv1.4.pth

# inswapper_128_fp16.onnx
https://huggingface.co/hacksider/deep-live-cam/resolve/main/inswapper_128_fp16.onnx
```

Place both files in the `models/` folder:

```
Deep-Live-Cam/
├── models/
│   ├── GFPGANv1.4.pth
│   └── inswapper_128_fp16.onnx
├── modules/
├── run.py
└── requirements.txt
```

### 3.3 Create a Virtual Environment

It is strongly recommended to isolate the project in a Python virtual environment.

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

#### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

#### macOS (Apple Silicon — M1/M2/M3) — use Python 3.11

```bash
# Install Python 3.11 via Homebrew
brew install python@3.11
brew install python-tk@3.11

# Create venv with Python 3.11 explicitly
python3.11 -m venv venv
source venv/bin/activate
```

### 3.4 Install Python Dependencies

With the virtual environment activated, install all required packages from `requirements.txt`:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file installs the following dependency categories:

| Category | Key Packages | Notes |
|----------|-------------|-------|
| AI Inference | onnxruntime, onnxruntime-gpu | Platform-specific versions apply |
| Computer Vision | opencv-python, insightface | Face detection & analysis |
| Deep Learning | torch, torchvision, torchaudio | CUDA builds for Windows/Linux |
| Face Enhancement | gfpgan, basicsr | Post-processing quality |
| Numerical | numpy (<2.0) | Must remain in 1.x series |
| GUI | tkinter, customtkinter | Desktop UI |
| Video I/O | ffmpeg-python | Wraps system FFmpeg binary |

> **ℹ️ Note:** NumPy must remain below version 2.0. The `requirements.txt` enforces this constraint automatically. Do not manually upgrade NumPy.

### 3.5 GPU Acceleration Setup

By default, Deep Live Cam runs on CPU (slow). Configure GPU acceleration for your hardware using the steps below.

#### NVIDIA GPU (CUDA)

1. Install CUDA Toolkit 11.8 from https://developer.nvidia.com/cuda-11-8-0-download-archive

2. Install CUDA-enabled PyTorch:

```bash
pip install -U torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
```

3. Replace onnxruntime with the GPU version:

```bash
pip uninstall onnxruntime onnxruntime-gpu -y
pip install onnxruntime-gpu==1.21.0
```

4. Run with CUDA:

```bash
python run.py --execution-provider cuda --max-memory 8
# Replace 8 with your GPU's VRAM in GB minus 1-2 GB
# Example for RTX 3080 (10 GB VRAM): use 8
```

#### AMD GPU (DirectML — Windows only)

1. Install DirectML dependencies:

```bash
pip uninstall onnxruntime onnxruntime-gpu -y
pip install onnxruntime-directml==1.15
```

2. Run with DirectML:

```bash
python run.py --execution-provider directml
```

#### Apple Silicon — M1 / M2 / M3 (CoreML)

1. Install CoreML dependencies:

```bash
pip uninstall onnxruntime onnxruntime-gpu -y
pip install onnxruntime-silicon==1.13.1
```

2. Run with CoreML:

```bash
python run.py --execution-provider coreml
```

#### CPU Only (No GPU)

For machines without a supported GPU, simply run:

```bash
python run.py
```

Performance will be significantly slower. Initial execution downloads additional model data (~300 MB).

### 3.6 Running the Application

After completing all installation steps, launch the GUI:

```bash
python run.py
```

Or use CLI mode with explicit source/target arguments:

```bash
python run.py -s /path/to/source_face.jpg -t /path/to/target_video.mp4
```

---

## 4. Debugging & Troubleshooting

### 4.1 Common Errors and Fixes

#### Error: `ModuleNotFoundError: No module named 'onnxruntime'`

**Cause:** onnxruntime was not installed, or the wrong variant was installed.

**Fix:**

```bash
pip uninstall onnxruntime onnxruntime-gpu onnxruntime-silicon onnxruntime-directml -y

# For CPU / default:
pip install onnxruntime==1.16.3

# For NVIDIA CUDA:
pip install onnxruntime-gpu==1.21.0

# For AMD DirectML:
pip install onnxruntime-directml==1.15

# For Apple Silicon:
pip install onnxruntime-silicon==1.13.1
```

#### Error: `_tkinter` module missing (macOS)

**Cause:** Tkinter GUI library was not installed alongside Python.

**Fix:**

```bash
brew reinstall python-tk@3.11
```

#### Error: `FileNotFoundError` — model files not found

**Cause:** `GFPGANv1.4.pth` or `inswapper_128_fp16.onnx` are missing from the `models/` folder.

**Fix:** Re-download the model files and confirm placement:

```bash
ls Deep-Live-Cam/models/
# Expected output:
# GFPGANv1.4.pth
# inswapper_128_fp16.onnx
```

#### Error: CUDA out of memory

**Cause:** GPU VRAM is insufficient for the selected resolution or frame processor settings.

**Fix:**

```bash
# Reduce the --max-memory value (VRAM in GB, minus 1-2):
python run.py --execution-provider cuda --max-memory 4
```

- Lower the output resolution in GUI settings.
- Disable the face enhancer (GFPGAN) to reduce VRAM usage.

#### Error: `ffmpeg not found`

**Cause:** FFmpeg binary is not installed or not in system PATH.

**Fix (Windows via Chocolatey):**

```powershell
# Install Chocolatey first (PowerShell as Administrator):
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

# Then install FFmpeg:
choco install ffmpeg
```

**Fix (macOS):**

```bash
brew install ffmpeg
```

**Fix (Ubuntu/Debian):**

```bash
sudo apt update && sudo apt install ffmpeg -y
```

#### Error: `gfpgan` / `basicsr` install fails

**Cause:** pip may install an incompatible build from PyPI.

**Fix:** Install directly from GitHub master:

```bash
pip install git+https://github.com/xinntao/BasicSR.git@master
pip uninstall gfpgan -y
pip install git+https://github.com/TencentARC/GFPGAN.git@master
```

#### WSL2 Webcam Not Detected (Windows 11)

**Cause:** Ubuntu WSL2 does not include USB webcam kernel modules by default.

**Fix:**

1. List USB devices in PowerShell (Administrator):

```powershell
usbipd list
```

2. Bind and attach your webcam to WSL:

```powershell
usbipd bind --busid <x-x>
usbipd attach --wsl --busid <x-x>
# Replace <x-x> with your webcam's bus ID from the list above
```

> You must repeat these steps each time WSL2 restarts or the webcam is reconnected.

### 4.2 Virtual Environment Reset

If dependencies become corrupted or conflicts cannot be resolved, reset the virtual environment entirely:

```bash
# Deactivate and delete the existing venv
deactivate
rm -rf venv

# Recreate and reinstall
python -m venv venv
source venv/bin/activate   # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

### 4.3 Diagnostic Checklist

If the application fails to start, work through this checklist:

| Check | Command / Action | Expected Result |
|-------|-----------------|-----------------|
| Python version | `python --version` | 3.10.x (Windows/Linux) or 3.11.x (macOS) |
| pip version | `pip --version` | Latest version; matches correct Python |
| Virtual env active | `which python` (Mac/Linux) / `where python` (Win) | Points to `venv/bin/python` |
| FFmpeg installed | `ffmpeg -version` | Version info printed without error |
| Models present | `ls models/` | Both `.pth` and `.onnx` files listed |
| CUDA available | `python -c "import torch; print(torch.cuda.is_available())"` | `True` (for NVIDIA GPU systems) |
| onnxruntime variant | `pip show onnxruntime-gpu` | Version 1.21.0 for CUDA |
| NumPy version | `python -c "import numpy; print(numpy.__version__)"` | 1.x.x (must be < 2.0) |

### 4.4 Getting Further Help

- **GitHub Issues:** https://github.com/hacksider/Deep-Live-Cam/issues
- **Project Wiki / DeepWiki:** https://deepwiki.com/hacksider/Deep-Live-Cam
- **Official site:** https://deeplivecam.net

---

> **⚠️ Ethical Use Reminder:** Always obtain consent before creating face-swap content of real people. Misuse of this technology may violate laws in your jurisdiction. Use responsibly.
