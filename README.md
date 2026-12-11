 <div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Courier+New&weight=900&size=13&duration=1800&pause=500&color=FF6B00&center=true&vCenter=true&width=650&lines=YUVARAJ471+PRESENTS...;INITIALIZING+COLORDETR;CAMERA+INPUT+DETECTED...;HSV+VISION+ENGINE+ONLINE" />

# `COLOR.DETECT`

### `REAL-TIME COLOR DETECTION USING OPENCV`

[![Python](https://img.shields.io/badge/LANGUAGE-PYTHON-FF6B00?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/VISION-OPENCV-FF6B00?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![NumPy](https://img.shields.io/badge/PROCESSING-NUMPY-FF6B00?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)

```text
╔══════════════════════════════════════════════════╗
║                                                  ║
║        [ COMPUTER VISION DETECTION CORE ]       ║
║                                                  ║
║     SCAN  //  IDENTIFY  //  TRACK  //  DETECT    ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

**[ SOURCE CODE ](https://github.com/Yuvaraj471/ColorDETR)** · **[ DEVELOPER ](https://www.linkedin.com/in/yuvaraj-d-96a105398/)**

`SYSTEM ID: CV-001` `BUILD: 1.0` `MODE: REAL-TIME VISION`

</div>

---

<div align="center">

### `01 // SYSTEM OVERVIEW`

**GIVE YOUR CAMERA THE ABILITY TO SEE COLORS.**

</div>

ColorDETR is a real-time computer vision project developed using Python and OpenCV.

The system captures live video frames from a webcam or compatible IP camera, converts image data from BGR to HSV color space, and identifies selected colors using configurable HSV limits.

Detected regions are highlighted with bounding boxes, allowing the system to visually identify the location of the target color in the camera feed.

```text
CAMERA INPUT
     |
     v
FRAME CAPTURE
     |
     v
HSV CONVERSION
     |
     v
COLOR IDENTIFICATION
     |
     v
REGION DETECTION
     |
     v
BOUNDING BOX
     |
     v
LIVE VISUAL OUTPUT
```

> Transforming raw camera frames into meaningful visual information through computer vision.

---

<div align="center">

### `02 // CORE SYSTEM MODULES`

`THE VISION PIPELINE`

</div>

| MODULE | COMPONENT | FUNCTION |
|:---:|---|---|
| 01 | Camera Input | Captures live video frames |
| 02 | Frame Processing | Reads and processes camera images |
| 03 | Color Space Conversion | Converts BGR images into HSV |
| 04 | HSV Thresholding | Applies selected color limits |
| 05 | Color Mask Generation | Isolates the target color |
| 06 | Region Detection | Identifies detected color regions |
| 07 | Bounding Box Engine | Highlights detected regions |
| 08 | Live Display | Displays the processed camera output |

---

<div align="center">

### `03 // COMPUTER VISION ARCHITECTURE`

`HOW COLOR DETECTION WORKS`

</div>

```mermaid
flowchart TD
    A["CAMERA INPUT"] --> B["CAPTURE FRAME"]
    B --> C["BGR TO HSV CONVERSION"]
    C --> D["APPLY HSV COLOR LIMITS"]
    D --> E["GENERATE COLOR MASK"]
    E --> F["DETECT COLOR REGION"]
    F --> G["DRAW BOUNDING BOX"]
    G --> H["DISPLAY OUTPUT"]
    H --> B
```

### Understanding HSV color detection

HSV represents an image using three components:

| COMPONENT | DESCRIPTION |
|---|---|
| Hue | Represents the color type |
| Saturation | Represents color intensity |
| Value | Represents brightness |

Unlike directly comparing RGB values, HSV thresholding makes it convenient to isolate selected color ranges.

The detection process uses lower and upper HSV limits to create a binary mask of the target color.

---

<div align="center">

### `04 // LIVE DETECTION CAPABILITIES`

`REAL-TIME CAMERA PROCESSING`

</div>

- Real-time color detection.
- HSV-based color identification.
- Webcam support.
- Compatible IP camera input.
- Bounding box visualization.
- Customizable HSV color limits.
- Live processed video display.

---

<div align="center">

### `05 // TECHNOLOGY MATRIX`

`TOOLS POWERING THE VISION ENGINE`

</div>

| LAYER | TECHNOLOGY |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Numerical Processing | NumPy |
| Image Processing | Pillow (PIL) |
| Input Source | Webcam / IP Camera |
| Detection Method | HSV Thresholding |

---

<div align="center">

### `06 // PROJECT DIRECTORY`

`REPOSITORY STRUCTURE`

</div>

```text
ColorDETR/
│
├── main.py
├── util.py
└── README.md
```

| FILE | RESPONSIBILITY |
|---|---|
| `main.py` | Handles camera input and real-time detection |
| `util.py` | Contains color limit and image processing utilities |
| `README.md` | Project documentation |

---

<div align="center">

### `07 // DEPLOYMENT PROTOCOL`

`INITIALIZE THE VISION ENGINE`

</div>

**STEP 01 — Clone the repository**

```bash
git clone https://github.com/Yuvaraj471/ColorDETR.git

cd ColorDETR
```

**STEP 02 — Install dependencies**

```bash
pip install opencv-python numpy pillow
```

**STEP 03 — Connect your camera**

Connect a webcam or configure a compatible IP camera source in the project.

**STEP 04 — Launch the detection system**

```bash
python main.py
```

**STEP 05 — Observe real-time detection**

The application captures frames, identifies the selected color, and displays the detected region with a bounding box.

```text
╔══════════════════════════════════════════════════╗
║                                                  ║
║   [ COLOR DETECTION BOOT SEQUENCE ]              ║
║                                                  ║
║   > INITIALIZING PYTHON ENVIRONMENT    [READY]   ║
║   > LOADING OPENCV                     [READY]   ║
║   > CONNECTING CAMERA                  [READY]   ║
║   > INITIALIZING HSV PROCESSING        [READY]   ║
║   > STARTING COLOR DETECTION           [READY]   ║
║                                                  ║
║   > VISION ENGINE INITIALIZATION COMPLETE       ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

*The boot sequence is a visual representation of the setup process, not a live application status monitor.*

---

<div align="center">

### `08 // DEVELOPER PROFILE`

<img src="https://img.shields.io/badge/DEVELOPER-YUVARAJ_D-FF6B00?style=for-the-badge&logo=github&logoColor=black" />

# `YUVARAJ D`

**AI & DATA SCIENCE** · **COMPUTER VISION** · **AI ENTHUSIAST**

Exploring computer vision, intelligent systems, and practical AI applications through hands-on development.

[![GitHub](https://img.shields.io/badge/GITHUB-YUVARAJ471-181717?style=for-the-badge&logo=github)](https://github.com/Yuvaraj471)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yuvaraj-d-96a105398/)

```text
╔══════════════════════════════════════════════════╗
║                                                  ║
║   COLOR.DETECT                                   ║
║                                                  ║
║   EVERY PIXEL HAS INFORMATION.                   ║
║   EVERY COLOR HAS A SIGNAL.                      ║
║                                                  ║
║   [ VISION STATUS: ONLINE ]                      ║
║   [ END OF TRANSMISSION ]                        ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

### `OBSERVE. DETECT. INNOVATE.`

**YUVARAJ.EXE // QUEST IN PROGRESS**

</div>

