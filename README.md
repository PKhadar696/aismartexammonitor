<div align="center">

# 🛡️ AI Smart Exam Monitor

### *Next-Generation AI-Powered Online Examination Proctoring & Integrity Platform*

[![React](https://img.shields.io/badge/Frontend-React%2018%20%7C%20Vite%20%7C%20TailwindCSS-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![Python](https://img.shields.io/badge/Backend-Python%203.11%20%7C%20Flask%20%7C%20OpenCV-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://flask.palletsprojects.com/)
[![AI-Models](https://img.shields.io/badge/AI%20Models-YuNet%20%7C%20SFace%20ONNX-FF6F00?style=for-the-badge&logo=onnx&logoColor=white)](https://onnxruntime.ai/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br />

<p align="center">
  <b>An automated, intelligent proctoring ecosystem combining computer vision, real-time telemetry, behavioral heuristics, and AI-driven integrity analytics to deliver uncompromising exam security.</b>
</p>

[Key Features](#-key-features) •
[AI Proctoring Workflow](#-how-the-ai-exam-monitoring-works) •
[Architecture](#-system-architecture) •
[Installation & Setup](#-installation--setup) •
[API Reference](#-api-endpoints) •
[Folder Structure](#-project-structure)

---

</div>

## 📌 Project Overview

**AI Smart Exam Monitor** (ExamGuard) is a full-stack, enterprise-ready automated examination monitoring platform. It eliminates traditional proctoring bottlenecks by combining real-time computer vision models with browser activity heuristics and an autonomous AI Report Agent.

Whether deployed in academic institutions, certification bodies, or corporate hiring, AI Smart Exam Monitor ensures continuous, tamper-resistant candidate evaluation while offering proctors granular audit trails and deep analytical insights.

---

## ✨ Key Features

### 👁️ Real-Time Computer Vision & Face Telemetry
- **YuNet Face Detection**: High-accuracy, low-latency face detection running on ONNX runtime.
- **SFace Identity Verification**: Verifies candidate identity continuously against baseline registration photos.
- **Multi-Face & Absence Alerting**: Instantly flags candidate departure, head turns, or unauthorized persons entering the camera frame.

### 🌐 Comprehensive Browser & Environment Monitoring
- **Tab & Window Focus Tracking**: Detects candidate tab-switching, application switching, and minimize actions.
- **Fullscreen Locking**: Warns and logs candidate fullscreen escapes.
- **Copy/Paste & Shortcut Prevention**: Prevents unauthorized clipboard actions during assessments.

### ⚡ Dynamic Integrity Scoring & Warning Engine
- **Heuristic Integrity Engine**: Computes dynamic integrity scores (0–100%) and categorizes risk levels (**Low**, **Medium**, **High**, **Critical**).
- **Graduated Penalty Rules**: Automatic multi-tier warnings with customizable violation thresholds before session invalidation.

### 📊 Advanced Proctor & Admin Dashboards
- **Live Monitoring Grid**: Real-time status cards for all active candidates.
- **Interactive Session Timeline**: Visual second-by-second playback of flagged events and webcam snapshots.
- **Question Importer & Synthetic Data**: Tools to bulk-upload assessments and simulate exam telemetry.

### 🤖 Autonomous AI Report Agent
- Synthesizes complex session telemetry, violation logs, and facial metrics into human-readable executive audit reports.

---

## 🔬 How the AI Exam Monitoring Works

```mermaid
flowchart TD
    A[Candidate Starts Exam] --> B[Webcam & Browser Sensors Activated]
    B --> C[Real-Time Video Stream]
    B --> D[Browser Event Listeners]
    
    subgraph Computer Vision Pipeline
        C --> E[YuNet Face Detector]
        E --> F{Face Count & Presence}
        F -->|Single Face| G[SFace Identity Matcher]
        F -->|No Face Detected| H[Log Face Absent Event]
        F -->|Multiple Faces| I[Log Multiple Faces Alert]
        G -->|Match Confirmed| J[Continuous Heartbeat]
        G -->|Identity Mismatch| K[Log Impersonation Warning]
    end

    subgraph Browser Telemetry
        D --> L[Tab Switch Detection]
        D --> M[Focus Loss / Blur]
        D --> N[Fullscreen Exit]
    end

    subgraph Integrity & Warning Engine
        H & I & K & L & M & N --> O[Dynamic Penalty Evaluation]
        O --> P[Calculate Integrity Score 0-100]
        O --> Q[Issue Live Candidate Warning]
        O --> R[Persist Violation Event to Database]
    end

    subgraph Post-Exam Audit
        R --> S[AI Report Agent Evaluation]
        S --> T[Executive Proctor Audit Summary]
    end
```

---

## 🛠️ Technologies & Frameworks Used

| Domain | Technology / Framework | Purpose |
| :--- | :--- | :--- |
| **Frontend Core** | React 18, Vite | High-performance Single Page Application (SPA) |
| **Styling** | Tailwind CSS, PostCSS | Modern responsive UI with dark/light mode support |
| **Icons & UI** | Lucide React, Headless UI | Clean, accessible dashboard components |
| **Routing** | React Router v6 | Client-side routing with role-based route guards |
| **Backend Core** | Python 3.11, Flask 3.0 | RESTful API backend service |
| **Database & ORM** | SQLite / SQLAlchemy | Relational persistence for candidates, exams, events & reports |
| **Computer Vision** | OpenCV (`cv2`), ONNX Runtime | Deep learning face detection (YuNet) and recognition (SFace) |
| **Authentication** | PyJWT, bcrypt | Stateless JWT-based authentication & password hashing |
| **Deployment** | Vercel (Frontend), Render (Backend) | Cloud production hosting & CI/CD deployment configuration |

---

## 🚀 Installation & Setup

<details open>
<summary><b>Prerequisites</b></summary>

- **Node.js**: `v18.x` or higher
- **Python**: `v3.10` or higher
- **Git**: `v2.x`
- **Webcam**: Required for live proctoring features

</details>

<details>
<summary><b>1. Clone the Repository</b></summary>

```bash
git clone https://github.com/PKhadar696/aismartexammonitor.git
cd aismartexammonitor
```

</details>

<details open>
<summary><b>2. Backend Setup (Flask + OpenCV)</b></summary>

```bash
# Navigate to backend directory
cd backend

# Create and activate virtual environment
python -m venv venv

# On Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run database initialization / seed data (optional)
python seed_data.py

# Start Flask backend server
python app.py
```

*Backend server will start at `http://127.0.0.1:5000`.*

</details>

<details open>
<summary><b>3. Frontend Setup (React + Vite)</b></summary>

```bash
# Open a new terminal in project root
npm install

# Start Vite development server
npm run dev
```

*Frontend will be running at `http://localhost:5173`.*

</details>

---

## ⚙️ Environment Variables & Configuration

Create a `.env` file in the root and in the `backend/` directory:

### Frontend (`.env`)
```env
VITE_API_BASE_URL=http://localhost:5000/api
```

### Backend (`backend/.env`)
```env
FLASK_APP=app.py
FLASK_ENV=development
SECRET_KEY=your_super_secret_jwt_key
DATABASE_URI=sqlite:///examguard.db
MODEL_PATH=models/
```

---

## 🖥️ Application Screenshots & Demo

<div align="center">

| Candidate Live Assessment | Proctor Analytics Dashboard |
| :---: | :---: |
| *(Webcam telemetry, question card & countdown timer)* | *(Integrity score distribution & violation feeds)* |
| Live Proctoring Grid | Candidate Audit Report |
| *(Multi-feed candidate oversight & live alerts)* | *(AI-generated integrity summary & event timeline)* |

</div>

---

## 📡 API Endpoints

<details>
<summary><b>Authentication APIs</b></summary>

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a candidate account | No |
| `POST` | `/api/auth/login` | Login and acquire JWT token | No |
| `POST` | `/api/auth/logout` | Invalidate current session | Yes |
| `GET` | `/api/auth/profile` | Fetch authenticated user profile | Yes |

</details>

<details>
<summary><b>Telemetry & Event APIs</b></summary>

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/events/browser` | Log browser event (tab switch, blur, fullscreen) | Yes |
| `POST` | `/api/events/face` | Log face status (present, absent, multiple) | Yes |
| `GET` | `/api/events/session/<id>` | Fetch all browser events for session | Yes |
| `GET` | `/api/events/face/<id>` | Fetch face history timeline | Yes |
| `GET` | `/api/events/warnings/<id>` | Fetch active session warnings | Yes |

</details>

<details>
<summary><b>Monitoring & Integrity Analytics APIs</b></summary>

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/monitor/sessions` | List all candidate exam sessions | Yes (Admin) |
| `GET` | `/api/monitor/session/<id>` | Summary metrics for individual session | Yes (Admin) |
| `GET` | `/api/monitor/timeline/<id>` | Chronological event timeline | Yes (Admin) |
| `GET` | `/api/integrity/session/<id>`| Computed integrity score & risk level | Yes (Admin) |
| `GET` | `/api/dashboard/summary` | Aggregate platform statistics | Yes (Admin) |
| `GET` | `/api/reports/session/<id>` | Full AI audit report in JSON | Yes (Admin) |

</details>

---

## 📁 Project Structure

```
aismartexammonitor/
├── backend/                        # Flask Backend Service
│   ├── app.py                      # Application entry point
│   ├── backend/
│   │   ├── models/                 # SQLAlchemy database models
│   │   ├── routes/                 # Blueprint controllers (auth, events, monitor, etc.)
│   │   ├── services/               # Core business logic & AI Report Agent
│   │   └── utils/                  # Security, helpers & JWT managers
│   ├── models/                     # ONNX Neural Network Models (YuNet, SFace)
│   ├── requirements.txt            # Python dependencies
│   └── tests/                      # Automated backend unit & integration tests
├── public/                         # Static assets & HTML template
├── src/                            # React Frontend Source
│   ├── components/                 # Reusable UI components (WebcamPreview, Timer, Cards)
│   ├── contexts/                   # Global state providers (Auth, AppData)
│   ├── hooks/                      # Custom React hooks
│   ├── pages/                      # Page views (LiveExam, AdminDashboard, Analytics, etc.)
│   ├── routes/                     # Router config & ProtectedRoute guards
│   ├── services/                   # Frontend API client connectors
│   └── theme/                      # Design system tokens & typography
├── package.json                    # Node dependencies & build scripts
├── tailwind.config.js              # Tailwind styling configuration
├── vercel.json                     # Vercel deployment configuration
├── render.yaml                     # Render service blueprint
└── README.md                       # Documentation
```

---

## 🔮 Future Improvements

- [ ] **Gaze Tracking & Eye Movement Analysis**: Fine-grained pupil estimation using MediaPipe Iris.
- [ ] **Audio Threat Classification**: Real-time microphone acoustic monitoring for whispered speech or external voices.
- [ ] **Dual-Camera Mobile Sync**: QR-code secondary smartphone angle for side-desk verification.
- [ ] **Decentralized Audit Records**: Cryptographic proof hashes stored on-chain for tamper-proof credentials.

---

## 🤝 Contributing

Contributions make the open-source community an inspiring place to learn and build. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/PKhadar696">PKhadar696</a> for secure and fair online examinations.</sub>
</div>
