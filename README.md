# Plants disease detection with YOLOv8 & Agricultural Q&A application

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/Jenifen/greeny_ai)
[![Status](https://img.shields.io/badge/status-production%20ready-brightgreen.svg)](https://github.com/Jenifen/greeny_ai)
[![License](https://img.shields.io/badge/license-proprietary-red.svg)](LICENSE)
[![Access](https://img.shields.io/badge/repository-private-critical.svg)](#)
[![NDA](https://img.shields.io/badge/NDA-protected-blueviolet.svg)](#)

> An intelligent plant disease detection and agricultural advisory system combining YOLOv8-based ML models with RAG-powered AI chatbot for comprehensive agricultural support.

---

> 🔒 **Private & Confidential** — The source code for this project is **not publicly available**. It is protected under a Non-Disclosure Agreement (NDA). This README is shared for informational and demonstration purposes only. Unauthorized access, reproduction, or distribution of the source code is strictly prohibited.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
  - [Mobile/Web App](#mobileweb-app)
  - [Backend Server](#backend-server)
  - [Jupyter Notebooks](#jupyter-notebooks)
- [RAG Chatbot Guide](#rag-chatbot-guide)
- [Datasets](#datasets)
- [Download Models](#download-models)
- [Technology Stack](#technology-stack)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🌱 Overview

Greeny AI provides real-time plant disease detection and intelligent agricultural guidance through:

- **Mobile/Web App (Flutter)**: Real-time disease detection with camera integration
- **RAG Chatbot**: AI-powered Q&A with Confluence documentation support
- **Backend API (Flask)**: ML model serving and chatbot integration
- **Disease Models**: Trained on 🍅 Tomato, 🌿 Basil, 🥬 Lettuce, 🍓 Strawberry

## ✨ Features

### 🔬 Disease Detection

- ✅ Real-time plant disease detection using YOLOv8
- ✅ Multi-plant support: Tomato, Basil, Lettuce, Strawberry
- ✅ Confidence scoring and disease classification
- ✅ Multi-image processing capabilities
- ✅ Cross-platform (Mobile & Web)

### 🤖 AI Chatbot

- ✅ **RAG Integration**: Retrieval-Augmented Generation for accurate answers
- ✅ **Confluence Docs**: Access to agricultural best practices
- ✅ **Dual-Mode Operation**:
  - Disease-specific guidance (when scan detected)
  - General agricultural Q&A (when no scan available)
  - Fallback responses for unknown queries
- ✅ **Multi-turn Conversations**: Context-aware responses
- ✅ **Local Inference**: TinyLlama or GLM-4 models when API unavailable

### 📊 Last Scan Card

- Plant image display with disease status (color-coded)
- Timestamp tracking
- Persistent storage across app restarts
- Compact mobile-friendly layout

## 🏗️ Architecture

```
greeny_ai/
├── app/                   # Flutter Mobile/Web App
│   ├── lib/
│   │   ├── screens/       # UI screens (home, detection, chatbot)
│   │   ├── services/      # API and business logic
│   │   ├── providers/     # State management (Provider)
│   │   └── widgets/       # Reusable components
│   └── pubspec.yaml       # Flutter dependencies
├── core/                  # Backend Core (Flask + models)
│   ├── core.py            # Main Flask server
│   └── models/            # YOLOv8 trained models
├── greenypy/              # Python package
│   ├── server/            # Server implementations
│   │   ├── server.py      # Flask server
│   │   ├── rag_chatbot.py # RAG chatbot logic
│   │   └── internal/      # Detection, upload, chatbot
│   ├── detectors/         # Disease detection logic
│   └── utils/             # Helper functions
├── models/                # Pre-trained model files
├── training_models/       # Jupyter notebooks for training
├── uploads/               # Temporary upload storage
├── requirements.txt       # Python dependencies
├── .env.example           # Environment variables template
└── README.md              # This file
```


## 🚀 Getting Started

### Prerequisites

- **Python** 3.8+ (3.9+ recommended)
- **Flutter** 3.13+
- **Git**
- **CUDA** (recommended for GPU acceleration)
- **Node.js** (optional for alternative backend)

### Installation

#### 1️⃣ Clone Repository

> ⚠️ **Authorized team members only.** The repository is private. Access is granted exclusively to individuals covered under the NDA agreement.

```bash
git clone https://github.com/Jenifen/greeny_ai.git
cd greeny_ai
```

#### 2️⃣ Create Virtual Environment

```bash
# Windows
python -m venv .venv
.\.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

#### 3️⃣ Install Python Dependencies

```bash
pip install -r requirements.txt
pip install ultralytics==8.3.74 roboflow==1.1.53 notebook==6.5.4
```

#### 4️⃣ Install Python Package (Optional)

```bash
cd greenypy
pip install -e .
cd ..
```

#### 5️⃣ Install Flutter Dependencies

```bash
cd app
flutter pub get
flutter config --enable-web
cd ..
```

#### 6️⃣ Download Pre-trained Models

Download from [Google Drive](https://drive.google.com/drive/folders/1RK7ggN5-JMRc2Tb3yiPkSICzqpdeYEgx?usp=drive_link) and place in `core/models/`:

- `tomato_model.pt`
- `basil_model.pt`
- `lettuce_model.pt`
- `strawberry_model.pt`

#### 7️⃣ Configure Environment Variables

Create `.env` file in project root:

```env
FLASK_APP=core/core.py
FLASK_ENV=development
DEBUG=True

OPENAI_API_KEY=your_openai_api_key
DATABASE_URL=sqlite:///greeny.db

CONFLUENCE_ENABLED=True
FAISS_INDEX_PATH=./models/faiss_index
MAX_IMAGE_SIZE=50000000
ALLOWED_IMAGE_FORMATS=jpg,jpeg,png,webp
```

## 💻 Usage

### Mobile/Web App

```bash
cd app

# Run on mobile device
flutter run

# Run on web
flutter run -d chrome --web-renderer html

# Build for production
flutter build apk --release    # Android
flutter build ios --release    # iOS
flutter build web --release    # Web
```

**App Features:**
- 🏠 **Home Screen**: View last scan and quick actions
- 📸 **Crop Scan**: Select plant → Capture/Upload image → Get results
- 💬 **Ask Expert**: AI chatbot for agricultural questions

### Backend Server

```bash
# Run Flask server
python core/core.py

# Or using Flask CLI
flask run
```

Backend available at `http://localhost:5000`

**API Endpoints:**
- `POST /detect` - Disease detection
- `POST /chat` - Chat with RAG chatbot
- `GET /models` - List available models

### Jupyter Notebooks

```bash
# Start Jupyter
jupyter notebook

# Available notebooks:
# - training_models/tomato/tomato Disease Detection.ipynb
# - training_models/basil/basil Disease Detection.ipynb
# - training_models/lettuce/lettuce Disease Detection.ipynb
# - training_models/strawberry/strawberry Disease Detection.ipynb
```

**VS Code Setup:**
1. Install extensions: Python, Jupyter, Jupyter Notebook Renderers
2. Open project: `code .`
3. Select Python Interpreter (Ctrl+Shift+P or Cmd+Shift+P)
4. Choose virtual environment
5. Open `.ipynb` files and run cells

## 🤖 RAG Chatbot Guide

The RAG (Retrieval-Augmented Generation) Chatbot is powered by GPT-3.5 and provides intelligent agricultural Q&A.

### How It Works

1. **Retrieval**: Fetches relevant agricultural documentation from Confluence
2. **Context**: Uses retrieved documents + user message + plant detection data
3. **Generation**: GPT-3.5 generates contextual answers
4. **Fallback**: Uses local models (TinyLlama, GLM-4) when API unavailable

### Features

- ✅ **Context-aware responses** based on detected plant diseases
- ✅ **Multi-turn conversations** with conversation history
- ✅ **Confidence scoring** for answer reliability
- ✅ **Automatic fallback** when API unavailable
- ✅ **Disease-specific guidance** tailored to detection results

### Configuration

```env
MISTRAL_API_KEY       # Required for GPT-3.5 AI generation (get from OpenAI dashboard)
FAISS_INDEX_PATH      # Path to indexed agricultural documents
LOCAL_LLM_MODEL       # Local model name (TinyLlama, GLM-4) for fallback
```

### Example Queries

- "How do I treat tomato blight?"
- "What's the best watering schedule for basil?"
- "How do I prevent fungal infections on lettuce?"
- "When should I fertilize strawberries?"
- "What are the signs of nutrient deficiency in plants?"

### Chatbot Files

- `greenypy/greenypy/server/rag_chatbot.py` - RAG implementation
- `greenypy/greenypy/server/internal/chatbot.py` - Chatbot logic
- `app/lib/screens/greeny_screen/services/chat_services.dart` - Flutter service

## 📊 Datasets

### Roboflow Workspace Access

Join our Roboflow workspaces to access datasets:

- [🌿 Join Basil, Tomato & Lettuce Workspace](https://app.roboflow.com/join/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ3b3Jrc3BhY2VJZCI6Imw0WVZlTzhlWVdTdkFjYXZvdmJxRUVNanBNMjIiLCJyb2xlIjoib3duZXIiLCJpbnZpdGVyIjoibWFyeWVtYmVuYXllZDI5MDRAZ21haWwuY29tIiwiaWF0IjoxNzQwMjYxNTc4fQ.GCK2subPGRAIa2FFz2dI_tYYm7vnbXbFhRGXaBToJjw)
- [🍓 Join Strawberry Workspace](https://app.roboflow.com/join/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ3b3Jrc3BhY2VJZCI6ImkxZzNqdWhnTEllOVpnWmFYUnJINVNlMWFvbTIiLCJyb2xlIjoib3duZXIiLCJpbnZpdGVyIjoibmFqaWJhdGtAZ21haWwuY29tIiwiaWF0IjoxNzQwNjA2MTMzfQ.-SYoCTEC6QaS_6ZW5g3hzEeVt6xF7df2ZOa5vl7EfPU)

### Download Options

#### Option 1: Using curl

```bash
# Basil Dataset
curl -L "https://app.roboflow.com/ds/XjYe52mCit?key=LFYxG9sH7r" > roboflow.zip; unzip roboflow.zip; rm roboflow.zip

# Lettuce Dataset
curl -L "https://app.roboflow.com/ds/wDDP96Xja7?key=CQSqBCmpb1" > roboflow.zip; unzip roboflow.zip; rm roboflow.zip

# Tomato Dataset
curl -L "https://app.roboflow.com/ds/0WClPq4Wkt?key=XQDqWPwCWn" > roboflow.zip; unzip roboflow.zip; rm roboflow.zip

# Strawberry Dataset
curl -L "https://app.roboflow.com/ds/C82XRtHYwn?key=LtSttlI1xO" > roboflow.zip; unzip roboflow.zip; rm roboflow.zip
```

#### Option 2: Using Roboflow API

```python
from enum import Enum
from roboflow import Roboflow

API_KEY = "your_api_key"  # Replace with your actual API key

class CropProjectToken(str, Enum):
    Tomato = "tomato-fhkvs-zpwgo"  
    Basil = "basil-disease-detection-gs-apyoc" 
    Lettuce = "lettuce-project-qe6i9"
    Strawberry = "strawberry_disease_detection_gs-7d5ah"

# Choose the crop you want
rf = Roboflow(api_key=API_KEY)
project = rf.workspace("greenysolutions-okjug").project(CropProjectToken.Basil)
version = project.versions()[-1] 
dataset = version.download("yolov8")
```

#### Option 3: Direct Dataset Links

- [🌿 Basil Dataset](https://app.roboflow.com/ds/XjYe52mCit?key=LFYxG9sH7r)
- [🥬 Lettuce Dataset](https://app.roboflow.com/ds/wDDP96Xja7?key=CQSqBCmpb1)
- [🍅 Tomato Dataset](https://app.roboflow.com/ds/0WClPq4Wkt?key=XQDqWPwCWn)
- [🍓 Strawberry Dataset](https://app.roboflow.com/ds/C82XRtHYwn?key=LtSttlI1xO)

## 📦 Download Models

Download pre-trained YOLOv8 models from [Google Drive](https://drive.google.com/drive/folders/1RK7ggN5-JMRc2Tb3yiPkSICzqpdeYEgx?usp=drive_link):

- `tomato_model.pt`
- `basil_model.pt`
- `lettuce_model.pt`
- `strawberry_model.pt`

**Installation:**

```bash
# Create models directory
mkdir -p core/models

# Move downloaded .pt files to:
# core/models/tomato_model.pt
# core/models/basil_model.pt
# core/models/lettuce_model.pt
# core/models/strawberry_model.pt
```

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **Frontend** | Flutter, Material Design, Provider (state management) |
| **Backend** | Flask, Python 3.9+ |
| **ML Models** | YOLOv8, FAISS (vector search) |
| **AI Chatbot** | GPT-3.5|
| **Documentation** | Confluence |
| **Data Processing** | NumPy, OpenCV, Pandas |
| **Infrastructure** | Git, Google Drive, Roboflow |

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| **Environment Setup** | Verify Python 3.8+, activate virtual environment, check all packages installed |
| **CUDA/GPU Errors** | Confirm CUDA installation, reduce batch size, update GPU drivers |
| **Dataset Loading** | Check internet connection, verify Roboflow API key, ensure disk space |
| **Model Loading Errors** | Verify files in `core/models/`, check permissions, ensure correct names |
| **Flask Not Starting** | Check port 5000 availability, verify Flask installation, see logs |
| **Flutter Web Issues** | Run `flutter clean`, `flutter pub get`, rebuild |
| **Image Picker Issues** | Check permissions, verify formats (JPG/PNG/WebP), ensure size <50MB |
| **Chatbot Not Responding** | Verify GPT-3.5 API key in `.env`, check FAISS index, ensure internet |
| **Port Already in Use** | Kill process on port 5000 or change `FLASK_PORT` in `.env` |

## 🤝 Contributing

This is a **closed, proprietary project** under NDA. External contributions are not accepted.

If you are an authorized team member:

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Make changes and test on mobile/web
3. Commit with clear messages: `git commit -m "feature: description"`
4. Push to branch: `git push origin feature/your-feature`
5. Submit a pull request for internal review

## 📄 License

This project is **proprietary** and developed by **Greeny Solutions**. All rights reserved.

The source code, models, datasets, and associated materials are protected under a **Non-Disclosure Agreement (NDA)**. No part of this project may be copied, reproduced, distributed, or disclosed to any third party without prior written consent from Greeny Solutions.

---

<div align="center">

**Need Help?** Authorized team members can check the [Troubleshooting](#troubleshooting) section or reach out internally.

Made with ❤️ by Greeny Solutions · 🔒 Source code is private and NDA-protected

</div>
