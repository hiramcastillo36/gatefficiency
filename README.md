# GateEfficiency - Comprehensive Warehouse Management System

This is a monorepo project containing multiple components working together to create a complete warehouse management and optimization system using computer vision and pick-to-light technology.

## 📦 Repository Structure

The project is composed of 4 main submodules:

### 1. **hackmty-front** - Web User Interface
**Technology**: Next.js (React)
**URL**: https://github.com/hiramcastillo36/hackmty-front

Modern frontend built with Next.js that provides the web interface for:
- Real-time data visualization from the system
- Control and configuration of parameters
- Warehouse activity monitoring
- Dashboard with metrics and statistics

**Installation**:
```bash
cd hackmty-front
npm install
npm run dev
```

---

### 2. **hackmty-qr-vision** - Real-time QR Code Reader
**Technology**: Python (OpenCV, pyzbar)
**URL**: https://github.com/hiramcastillo36/hackmty-qr-vision

Python application that captures QR codes in real-time from a webcam and sends the data to an endpoint via POST.

**Features**:
- ✓ Real-time QR code reading from camera
- ✓ Send data to server via POST requests
- ✓ Prevention of consecutive duplicates
- ✓ Visual feedback and complete logging
- ✓ Robust error handling and automatic reconnection

**Installation**:
```bash
cd hackmty-qr-vision
pip install -r requirements.txt
python qr_reader.py
```

**Configuration**:
Edit `qr_reader.py` and modify the `ENDPOINT_URL` variable with your server.

---

### 3. **hackmty-back** - System Backend/API
**Technology**: Not specified in this README
**URL**: https://github.com/hiramcastillo36/hackmty-back

Backend server that provides:
- REST API to process QR data
- Data storage and management
- Integration with computer vision
- System business logic

*(See the specific repository README for more details)*

---

### 4. **pick-2-light** - Advanced Pick-to-Light System
**Technology**: Python (OpenCV, YOLOv5)
**URL**: https://github.com/0jeda/pick-2-light

Advanced pick-to-light system that uses camera detection to identify objects in a central area divided into 6 sections.

**Features**:
- 📸 Real-time video capture
- 🎯 Central detection area (800x480 px) divided into 6 sections
- 🔍 Multiple detection methods (contours, background subtraction, MOG2)
- 🤖 Support for custom YOLOv5 models
- 🎨 GUI with visual indicators
- ⚡ Real-time processing with threading

**Structure**:
```
pick-2-light/
├── src/
│   ├── camera/capture.py       # Video capture
│   ├── detection/detector.py   # Detection algorithms
│   ├── projection/projector.py # Visual projection
│   └── ui/interface.py         # User interface
├── config/settings.json        # Configuration
├── main.py                     # App with real camera
├── demo.py                     # Demo without camera
├── launcher.py                 # Interactive launcher
└── yolo_manager.py            # YOLOv5 model manager
```

**Quick Start**:
```bash
cd pick-2-light

# Option 1: Interactive launcher (recommended)
python launcher.py

# Option 2: Run directly
python main.py          # With real camera
python demo.py          # Demo without camera
python test_system.py   # Tests

# Option 3: Bash script
./start.sh
```

**Detection Methods** (press keys during execution):
- `1`: Contours (Canny) - Fast and efficient
- `2`: Background Subtraction - Requires calibration
- `3`: MOG2 - Automatic
- `4`: YOLOv5 - Detection with custom models

**Controls**:
| Key | Function |
|-----|----------|
| `ESC` / `Q` | Exit |
| `SPACE` | Pause/Resume |
| `C` | Calibrate background |
| `R` | Reset |
| `H` | Help |
| `F` | Fullscreen |
| `1-4` | Change detection method |
| `S` | Save configuration |

---

## 🏗️ Integration Flow

```
┌──────────────────────┐
│  Camera / QR Code    │
└──────────┬───────────┘
           │
     ┌─────▼──────┐
     │ hackmty-qr │  ◄─── QR Reading
     │  -vision   │
     └─────┬──────┘
           │
           ▼
     ┌────────────┐
     │ hackmty-   │  ◄─── Process data
     │   back     │       and logic
     └────┬───────┘
          │
          ▼
    ┌────────────┐
    │ hackmty-   │  ◄─── Real-time
    │   front    │       visualization
    └────────────┘

    ┌─────────────┐
    │ pick-2-light│  ◄─── Visual object
    │  (YOLOv5)   │       detection
    └─────────────┘
```

---

## 🚀 Complete Installation

1. **Clone the repository with submodules**:
```bash
git clone --recursive https://github.com/hiramcastillo36/gatefficiency.git
cd gatefficiency
```

2. **Install each component**:

**Backend**:
```bash
cd hackmty-back
# [Follow backend-specific instructions]
```

**Frontend**:
```bash
cd hackmty-front
npm install
npm run dev
```

**QR Vision**:
```bash
cd hackmty-qr-vision
pip install -r requirements.txt
```

**Pick-to-Light**:
```bash
cd pick-2-light
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python launcher.py
```

---

## 📋 General Requirements

- **Python 3.7+** (for hackmty-qr-vision and pick-2-light)
- **Node.js 18+** (for hackmty-front)
- **Connected camera** to the computer
- **Network connection** for component communication

---

## 🔧 Key Configuration

### Endpoint URLs
In `hackmty-qr-vision/qr_reader.py`:
```python
ENDPOINT_URL = "http://your-server.com/api/qr"
```

### YOLOv5 Models (pick-2-light)
```bash
python yolo_manager.py configure your_model.pt
```

---

## 📞 Support

For issues specific to each component, consult the README files within each submodule:
- [hackmty-front](hackmty-front/README.md)
- [hackmty-qr-vision](hackmty-qr-vision/README.md)
- [hackmty-back](hackmty-back/README.md)
- [pick-2-light](pick-2-light/README.md)

---
