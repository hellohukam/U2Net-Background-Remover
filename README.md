# ⚡ U2-Net Pro AI — Background Remover & Alpha Matting

> **Studio-Grade AI Background Removal Desktop Application for Windows**  
> Powered by the **U2-Net ONNX engine** with **DirectML GPU acceleration**, interactive **Alpha Matting fine-tuning sliders**, and crash-resilient batch processing.

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue.svg)](https://github.com)
[![Engine](https://img.shields.io/badge/Engine-U2--Net%20ONNX-blueviolet.svg)](https://github.com)
[![Acceleration](https://img.shields.io/badge/Acceleration-DirectML%20%7C%20CPU-success.svg)](https://github.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## 🌟 Key Features

- **🪄 Studio Alpha Matting**: Granular edge transparency control for delicate subjects like hair, fur, semitransparent fabrics, and shadows.
- **🎛️ Interactive Edge Sliders**:
  - **Foreground Strictness (0–255)**: Controls cutoff threshold for solid subject pixels.
  - **Background Softness (0–255)**: Adjusts how aggressively background noise is removed.
  - **Erosion Kernel Size (0–50)**: Shrinks/expands the matte boundary to eliminate color halos.
- **✨ Post-Process Mask Smoothing**: Built-in morphological filtering to smooth jagged contours on vector graphics and products.
- **⚡ DirectML Hardware Acceleration**: Native DirectX 12 hardware acceleration for NVIDIA, AMD, and Intel GPUs with instant CPU fallback.
- **📁 Multi-Format Batch Queuing**: Process `.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp`, and `.tiff` collections.
- **♻️ Crash Recovery & Resume**: Smart caching logs completed images to skip redundant processing.
- **📦 Offline Model Architecture**: Runs completely air-gapped using local `models/u2net.onnx` or auto-downloads on first run.

---

## 🖥️ System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **GPU Acceleration** | DirectX 12 compatible (DirectML) | NVIDIA GeForce RTX / GTX or AMD Radeon RX |
| **CPU Fallback** | Multi-core Intel Core i5 / AMD Ryzen 5 | Intel Core i7/i9 or AMD Ryzen 7/9 |
| **RAM** | 8 GB | 16 GB+ |
| **Disk Space** | 500 MB free space (for ONNX model) | SSD Storage |

---

## 🚀 Step-by-Step "How to Use" Guide

### 1. Download & Installation

1. Navigate to the [Releases](https://github.com/hellohukam/U2Net-Background-Remover/releases) page.
2. Download `U2NetProRemover.exe`.
3. *(Optional for Offline Use)* Download `u2net.onnx` (or `U2Net-Model-v1.0.0.zip`) and place `u2net.onnx` into a `models/` directory next to the executable.
4. Launch `U2NetProRemover.exe`.

```text
Recommended Directory Layout:
📂 U2Net-Pro-Folder/
├── 📄 U2NetProRemover.exe
└── 📂 models/
    └── 🧠 u2net.onnx (176 MB)
```

---

### 2. Operating the Application

```
+-------------------------------------------------------------------------------+
|  ⚡ U2-Net Pro AI — Background Remover                                         |
+-------------------------------------------------------------------------------+
|  1. Input Image Selection:                                                    |
|     [ 📁 Select Folder ]   [ 🖼️ Select Files ]                                 |
|     Selected: C:/Users/Pictures/Portraits (30 images)                         |
+-------------------------------------------------------------------------------+
|  2. Pro Edge & Alpha Matting Controls:                                        |
|     [X] Smooth Edges (Post-Process Mask)   [X] Enable Alpha Matting (Hair)    |
|     Foreground Strictness: [====|=========] 240                               |
|     Background Softness:   [=|============] 10                                |
|     Erosion Kernel Size:   [==|===========] 10                                |
+-------------------------------------------------------------------------------+
|  3. Hardware & Acceleration:                                                  |
|     (•) 🎮 DirectML GPU Mode   ( ) 🧠 CPU Mode   Workers: [ 1 ]  [X] Resume   |
+-------------------------------------------------------------------------------+
|  [                  ✨ START U2-NET BACKGROUND REMOVAL ✨                     ] |
+-------------------------------------------------------------------------------+
```

#### Step 1: Choose Your Input
- Select an entire folder or individual image files.

#### Step 2: Configure Alpha Matting & Edge Controls
- **Standard Objects / Products**: Keep *Smooth Edges* enabled and *Alpha Matting* disabled for sharp, clean cuts.
- **Portraits / Hair / Fur / Glass**: Enable *Alpha Matting*.
  - Increase *Foreground Strictness* (~`240`) to keep full opacity on central subjects.
  - Keep *Background Softness* low (~`10`–`20`) for clean transparency.
  - Adjust *Erosion Size* (`5`–`15`) to trim edge fringing.

#### Step 3: Hardware & Performance
- Select **DirectML GPU** for fast GPU inference or **CPU Mode** for safe background processing.
- Set workers (1 for GPU; 2–4 for multi-core CPUs).

#### Step 4: Run
- Click **✨ START U2-NET BACKGROUND REMOVAL ✨**.
- Outputs are saved as high-resolution PNGs with transparent alpha channels in `Output_U2Net_HQ`.

---

## 🛠️ Developer Setup & Compilation

### Prerequisites
- Python 3.10 - 3.13
- Install dependencies:
```powershell
pip install -r requirements.txt
```

### Running from Source
```powershell
python src/main.py
```

### Compiling Standalone Binary (.exe)
```powershell
pyinstaller U2NetProRemover.spec --clean --noconfirm
```
The resulting executable will be created at `dist/U2NetProRemover.exe`.

---

## 📜 License

This project is licensed under the MIT License.
