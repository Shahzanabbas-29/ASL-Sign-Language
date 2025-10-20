<div align="center">

# 🤟 ASL Sign Language Recognition

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=FF6F00&center=true&vCenter=true&width=600&lines=Real-time+ASL+Detection;Deep+Learning+LSTM+Model;26+Hand+Signs+Recognized;Built+with+TensorFlow+%26+OpenCV" alt="Typing SVG" />

---

![TensorFlow](https://img.shields.io/badge/TensorFlow-2.10+-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white&labelColor=000000)
![OpenCV](https://img.shields.io/badge/OpenCV-4.6+-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white&labelColor=000000)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=000000)

**[🚀 Quick Start](#-quick-start)** • **[✨ Features](#-features)** • **[📊 Performance](#-performance-evaluation)** • **[📖 Usage](#-usage-guide)** • **[🎓 How It Works](#-how-it-works)**

---

</div>

<div align="center">

## 🎯 Overview

</div>

> **A cutting-edge real-time ASL detection application** that recognizes hand signs using your webcam.  
> Powered by advanced Machine Learning and LSTM deep learning models for accurate sign language recognition.

<div align="center">

```ascii
     ╔═══════════════════════════════════════╗
     ║   📹  Webcam  →  🤖  AI  →  ✋  ASL   ║
     ╚═══════════════════════════════════════╝
```

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎥 Real-Time Detection
- Instant ASL hand sign recognition (A-Z)
- Live webcam feed processing
- Optimized for low-latency performance

</td>
<td width="50%">

### 🎨 User Experience
- Clean, intuitive graphical interface
- Visual feedback with confidence meter
- Adjustable sensitivity controls

</td>
</tr>
<tr>
<td width="50%">

### 🧠 Advanced AI
- Deep learning LSTM model
- Enhanced hand detection
- Intelligent skin segmentation

</td>
<td width="50%">

### ⚙️ Customization
- Adjustable confidence threshold
- Real-time parameter tuning
- Performance monitoring tools

</td>
</tr>
</table>

---

## 📋 Requirements

```bash
tensorflow>=2.10.0
opencv-python>=4.6.0
numpy>=1.21.0
pillow>=9.0.0
```

---

## 🚀 Quick Start

### 🎬 Easy Method (Recommended)

<details open>
<summary><b>Windows Users</b></summary>

```bash
# Option 1: Double-click
run_asl.bat

# Option 2: Terminal
.\run_asl.bat
```

</details>

<details>
<summary><b>Linux/Mac Users</b></summary>

```bash
# Make executable
chmod +x run_asl.py

# Run application
./run_asl.py
```

</details>

### 🛠️ Manual Method

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Launch application
python3 asl_camera_gui.py
```

---

## 📖 Usage Guide

### Getting Started

1. **Position** 📍  
   Place your hand in the green rectangle at the center of the frame

2. **Sign** ✋  
   Make an ASL hand sign (A-Z)

3. **Hold** ⏱️  
   Keep the sign steady for optimal recognition

4. **Adjust** 🎚️  
   Use the confidence slider to fine-tune sensitivity

5. **Exit** 🚪  
   Close the window to quit the application

---

## 📊 Performance Evaluation

### Running Evaluation

<details>
<summary><b>Windows</b></summary>

```bash
# Double-click or run:
.\run_performance_evaluation.bat
```

</details>

<details>
<summary><b>Linux/Mac</b></summary>

```bash
chmod +x run_performance_evaluation.py
./run_performance_evaluation.py
```

</details>

### 📈 Metrics & Analysis

<table>
<tr>
<td width="50%">

#### 🎯 Overall Metrics
- **Accuracy** - Model precision
- **Precision** - True positive rate
- **Recall** - Detection coverage
- **F1 Score** - Harmonic mean
- **Confidence** - Prediction certainty
- **Inference Time** - Processing speed

</td>
<td width="50%">

#### 📊 Detailed Analysis
- **Per-Class Accuracy** - Individual letter performance
- **Confusion Matrix** - Misclassification patterns
- **Best/Worst Signs** - Performance extremes
- **Preprocessing Impact** - Technique effectiveness
- **Threshold Analysis** - Optimal confidence levels

</td>
</tr>
</table>

### 📁 Results Output

Results are saved to `performance_results/` and include:
- 📊 Comprehensive performance reports
- 📈 Visualization charts
- 🎯 Optimization recommendations
- 🔍 Detailed confusion matrices

---

## 📦 Project Structure

```
📂 ASL-Recognition/
├── 🎮 asl_camera_gui.py              # Main application
├── 🚀 run_asl.py                     # Python launcher
├── 🪟 run_asl.bat                    # Windows launcher
├── 🧠 asl_classifier_finetuned.h5    # Trained model
├── 🗺️ class_mapping.npy              # Class indices
├── 📋 requirements.txt               # Dependencies
├── 📊 evaluate_model_performance.py  # Evaluation script
├── 🚀 run_performance_evaluation.py  # Eval launcher
└── 🪟 run_performance_evaluation.bat # Windows eval launcher
```

---

## 🎓 How It Works

<div align="center">

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 'primaryColor':'#FF6F00', 'primaryTextColor':'#fff', 'primaryBorderColor':'#FF6F00', 'lineColor':'#5C3EE8', 'secondaryColor':'#3776AB', 'tertiaryColor':'#00C853'}}}%%
graph LR
    A[📹 Webcam Feed] -->|Real-time| B[🖐️ Hand Detection]
    B -->|ROI Extract| C[🎨 Skin Segmentation]
    C -->|Preprocessed| D[🧠 LSTM Model]
    D -->|Inference| E[📊 Classification]
    E -->|Confident| F[✅ ASL Letter]
    
    style A fill:#FF6F00,stroke:#FF6F00,stroke-width:3px,color:#fff
    style B fill:#5C3EE8,stroke:#5C3EE8,stroke-width:3px,color:#fff
    style C fill:#3776AB,stroke:#3776AB,stroke-width:3px,color:#fff
    style D fill:#00C853,stroke:#00C853,stroke-width:3px,color:#fff
    style E fill:#FFD700,stroke:#FFD700,stroke-width:3px,color:#000
    style F fill:#FF4081,stroke:#FF4081,stroke-width:3px,color:#fff
```

### 🔄 Pipeline Stages

| Stage | Component | Purpose |
|:-----:|:---------:|:-------:|
| **1️⃣** | Webcam Feed | Captures real-time video stream |
| **2️⃣** | Hand Detection | Identifies hand region in frame |
| **3️⃣** | Skin Segmentation | Isolates hand from background |
| **4️⃣** | LSTM Model | Deep learning classification |
| **5️⃣** | Classification | Determines ASL letter |
| **6️⃣** | Output | Displays recognized sign |

</div>

---

## 🛠️ Technologies

<div align="center">

| Technology | Purpose |
|:----------:|:-------:|
| **TensorFlow** | Deep learning framework |
| **OpenCV** | Computer vision & image processing |
| **NumPy** | Numerical computing |
| **Pillow** | Image manipulation |
| **LSTM** | Sequence prediction model |

</div>

---

## 💡 Tips for Best Results

<div align="center">

<table>
<tr>
<td align="center" width="20%">
<img src="https://img.icons8.com/fluency/96/sun.png" width="60" alt="lighting"/>
<br><b>Lighting</b>
<br><sub>Even lighting on hand</sub>
</td>
<td align="center" width="20%">
<img src="https://img.icons8.com/fluency/96/select-cursor.png" width="60" alt="position"/>
<br><b>Position</b>
<br><sub>Stay in green box</sub>
</td>
<td align="center" width="20%">
<img src="https://img.icons8.com/fluency/96/timer.png" width="60" alt="stability"/>
<br><b>Stability</b>
<br><sub>Hold for 1-2 seconds</sub>
</td>
<td align="center" width="20%">
<img src="https://img.icons8.com/fluency/96/slider.png" width="60" alt="threshold"/>
<br><b>Threshold</b>
<br><sub>Adjust sensitivity</sub>
</td>
<td align="center" width="20%">
<img src="https://img.icons8.com/fluency/96/hand.png" width="60" alt="contrast"/>
<br><b>Contrast</b>
<br><sub>Clear background</sub>
</td>
</tr>
</table>

</div>

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

- 🐛 Report bugs
- 💡 Suggest new features
- 🔧 Submit pull requests
- 📖 Improve documentation

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=150&section=footer&text=Made%20with%20❤️%20for%20the%20ASL%20Community&fontSize=28&fontColor=fff&animation=twinkling&fontAlignY=70" width="100%"/>

</div>
