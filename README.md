<div align="center">

<br/>

> **LUMA**
---

## 🌟 Project Overview

Mental health disorders are a global crisis, yet timely and accurate assessment remains a major challenge. Traditional methods rely on subjective self-reporting, which is insufficient for detecting the true severity of a user's mental state.

**LUMA** solves this by combining **four independent AI modalities** into a single, unified platform. Rather than relying on one signal, the system fuses insights from:

1. 📊 **Behavioural Data** — Lifestyle and physiological metrics (sleep, BMI, stress, heart rate, BP)
2. 😐 **Facial Emotion** — Deep learning-based facial expression analysis from a live video feed
3. 🎙️ **Voice Emotion** — Acoustic feature analysis from audio recordings to detect emotional tone
4. 💬 **Chat Text (NLP)** — Conversational AI that extracts mental health indicators from natural language

The results are fused into a **Final Severity Score** (0–100) and a **Risk Level** (Low / Moderate / High / Critical), powering a personalized wellness dashboard with an AI therapist chatbot, daily tasks, mindfulness exercises, and curated video recommendations.

## ✨ Key Features

### 🧪 Multimodal Assessment Pipeline

| Step | Module | Technology | Output |
|------|--------|------------|--------|
| 1 | Behavioural Test | Scikit-learn (Gradient Boosting) | Risk category + Severity score |
| 2 | Chat Counselling | OpenRouter | Sentiment, triggers, intensity score |
| 3 | Facial Emotion Detection | ResNet (`.keras`) + OpenCV | Dominant emotion + Confidence |
| 4 | Voice Emotion Detection | CNN (`.h5`/`.json`) + Librosa | Voice emotion + Stress level |
| 5 | Final Severity Report | Weighted fusion of all 4 modalities | Risk Level (Low → Critical) |

### 🩺 Personalised Wellness Dashboard

- **Real-Time Severity Gauge** — Animated circular progress bar showing the fused mental health score
- **Risk Level Indicator** — Color-coded badge (🟢 Low / 🟡 Moderate / 🟠 High / 🔴 Critical)
- **Historical Trends** — Area chart showing severity score evolution over time
- **Modality Score Breakdown** — Individual scores for each of the four AI channels
- **Dr. MindCare Chatbot** — An empathetic AI therapist powered by OpenRouter
- **Daily Wellness Tasks** — Personalized, severity-adaptive task checklist
- **Mindfulness Breathing Exercises** — Interactive guided breathing animations
- **YouTube Video Recommendations** — Curated mental health content based on risk profile
- **User Profile Management** — Edit demographic info with occupation/gender dropdowns

### 🔐 Authentication & Access Control

- **JWT-based authentication** with secure token storage
- **Google OAuth 2.0** single sign-on integration
- **3-Step Password Reset** via OTP sent to registered email (SMTP)
- **Route guards** — All assessment and dashboard routes are protected

### 🎨 Premium UI / UX

- **Dark Glassmorphism** design system throughout
- **Framer Motion** cinematic page transitions and micro-animations
- **Three.js/React Three Fiber** WebGL background on the landing page
- **GSAP animations** for scroll-driven reveals
- **Custom animated cursor** across the entire application
- **Responsive** layouts for desktop and large screens

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FRONTEND  (React + Vite)                     │
│                                                                     │
│  Landing → Login/Register → Assessment Pipeline → Dashboard         │
│      │           │               │                    │             │
│  React.js    Google OAuth    4 Modality Pages    Recharts / FM      │
│  WebGL BG    JWT Tokens      (Behaviour, Chat,   Dr. MindCare Bot   │
│                               Face, Voice)       Daily Tasks        │
└───────────────────────────┬─────────────────────────────────────────┘
                            │  HTTP / REST (Axios)
                            │  Port 5173 → 8000
┌───────────────────────────▼─────────────────────────────────────────┐
│                        BACKEND  (FastAPI + Python)                  │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────┐  ┌─────────┐   │
│  │  /auth   │  │/behaviour│  │  /chat   │  │/face  │  │ /voice  │   │
│  └──────────┘  └──────────┘  └──────────┘  └───────┘  └─────────┘   │
│  ┌──────────┐  ┌──────────────────────────────────────────────────┐ │
│  │/severity │  │              /dashboard                          │ │
│  └──────────┘  └──────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                    ML / AI Services Layer                       ││
│  │  ml_loader.py │ ai_service.py │ nlp_service.py │ email_service  ││
│  └─────────────────────────────────────────────────────────────────┘│
└───────────────────────────┬─────────────────────────────────────────┘
                            │
           ┌────────────────┼─────────────────┐
           ▼                ▼                 ▼
    ┌─────────────┐  ┌────────────┐  ┌──────────────────┐
    │  SQLite DB  │  │ Pre-trained│  │  OpenRouter API  │
    │ mindcare.db │  │   Models   │  │  (Gemini LLM)    │
    └─────────────┘  └────────────┘  └──────────────────┘
```

### Data Flow — Assessment Pipeline

```
User Registers/Logs In
        │
        ▼
[Step 1] Behaviour Test  ──► ML Model (Random Forest) ──► Behaviour Severity Score
        │
        ▼
[Step 2] Chat Counselling ──► LLM + NLP Analysis ──────► Chat Severity Score
        │
        ▼
[Step 3] Facial Emotion  ──► ResNet Deep Learning ─────► Face Severity Score
        │
        ▼
[Step 4] Voice Analysis  ──► CNN + Librosa ─────────────► Voice Severity Score
        │
        ▼
[Step 5] Final Severity  ──► Weighted Fusion Algorithm ─► Risk Level + Dashboard
```

---

## 🤖 AI & Machine Learning Models

### Step 1 — Behavioural Analysis (`Best_Mental_Behaviour_Model.pkl`)
- **Type:** Scikit-learn ensemble classifier (Gradient Boosting)
- **Input Features:** BMI category, sleep hours, sleep quality, physical activity level, stress level, heart rate, daily steps, systolic BP, diastolic BP
- **Output:** Risk category (`Low` / `Moderate` / `High`) + confidence score + severity integer (0–100)
- **Encoders:** `Model_Encoders.pkl` — handles label encoding and one-hot encoding for categorical inputs

### Step 2 — Chat NLP Analysis (`nlp_service.py`)
- **Sentiment Analysis:** VADER (`vaderSentiment`) for rapid valence scoring + TextBlob for subjectivity
- **LLM Integration:** OpenRouter API (Gemini model) for structured mental health Q&A
- **Extracted Signals:** Problem description, duration, triggers, emotions, physical symptoms, coping strategy, support availability, daily life impact, intensity score
- **Risk Flagging:** Automatic High/Critical flag for detected crisis indicators

### Step 3 — Facial Emotion Detection (`Resnet_model_version_2.keras`)
- **Type:** Fine-tuned ResNet Convolutional Neural Network (~303 MB)
- **Input:** Video frames captured via the user's webcam, preprocessed with OpenCV
- **Output:** Dominant facial emotion (e.g., `Sad`, `Angry`, `Neutral`, `Happy`, `Fear`, `Disgust`, `Surprise`) with per-class confidence scores
- **Severity Mapping:** Emotions are mapped to a severity integer; negative valence emotions score higher

### Step 4 — Voice Emotion Detection (`CNN_model.json` + `CNN_model.weights.h5`)
- **Type:** Custom 1D/2D CNN trained on acoustic features
- **Feature Extraction:** Librosa extracts MFCCs, chroma, spectral contrast, and mel-spectrogram features
- **Preprocessing:** `scaler2.pickle` (StandardScaler) + `encoder2.pickle` (LabelEncoder)
- **Output:** Voice emotion label + voice stress (`Normal` / `Stressed` / `Highly Stressed`) + voice mood + severity score

### Final Severity Fusion (`severity.py`)
- Combines all four modality scores using a **weighted average** algorithm
- Calculates overall risk level: `Low (0–30)` / `Moderate (31–55)` / `High (56–79)` / `Critical (80–100)`
- Generates a natural language summary note for the dashboard

---

## 🛠️ Tech Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19.x | Core UI framework |
| Vite | 7.x | Build tool & dev server |
| Tailwind CSS | 4.x | Utility-first styling |
| Framer Motion | 12.x | Page transitions & animations |
| React Router DOM | 7.x | Client-side routing |
| Recharts | 3.x | Dashboard data visualization |
| Three.js / R3F | 0.183 / 9.x | WebGL 3D landing page background |
| GSAP | 3.x | Scroll-triggered animations |
| Lucide React | 0.575 | Icon library |
| React Hot Toast | 2.x | Notification system |
| Axios | 1.x | HTTP client |
| `@react-oauth/google` | 0.13 | Google OAuth 2.0 |
| `react-circular-progressbar` | 2.x | Severity gauge widget |
| `@vladmandic/face-api` | 1.7 | Client-side face detection helper |

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| FastAPI | 0.115 | REST API framework |
| Uvicorn | 0.32 | ASGI server |
| SQLAlchemy | 2.0 | ORM & database abstraction |
| SQLite | — | Lightweight local database |
| TensorFlow / Keras | ≥2.15 | Deep learning inference (Face & Voice) |
| Scikit-learn | 1.6 | ML model inference (Behaviour) |
| Librosa | 0.10 | Audio feature extraction |
| OpenCV Headless | 4.10 | Video frame processing |
| VADER Sentiment | 3.3 | NLP sentiment analysis |
| TextBlob | 0.18 | NLP subjectivity analysis |
| Passlib + Bcrypt | 1.7 / 4.2 | Password hashing |
| python-jose | 3.3 | JWT token generation & validation |
| python-dotenv | 1.0 | Environment variable management |
| ReportLab | 4.2 | PDF generation |
| Soundfile + Noisereduce | 0.12 / 3.0 | Audio preprocessing |
| httpx | 0.27 | Async HTTP client (OpenRouter API) |

---

## 📁 Project Structure

```
MindCare-AI/
│
├── backend/                        # FastAPI Python Backend
│   ├── main.py                     # App entry point, CORS, lifespan
│   ├── database.py                 # SQLAlchemy engine & session
│   ├── models.py                   # All ORM table definitions
│   ├── ml_loader.py                # Model loading at startup
│   ├── ai_service.py               # OpenRouter/Gemini LLM service
│   ├── nlp_service.py              # NLP analysis (VADER + TextBlob)
│   ├── jwt_handler.py              # JWT encode/decode utilities
│   ├── email_service.py            # SMTP OTP email sender
│   ├── requirements.txt            # Python dependencies
│   ├── mindcare.db                 # SQLite database file
│   ├── routers/
│   │   ├── auth.py                 # Register, login, Google OAuth, OTP reset
│   │   ├── behaviour.py            # Behaviour test submission & history
│   │   ├── chat.py                 # Chat counselling & NLP analysis
│   │   ├── face.py                 # Facial emotion video upload & inference
│   │   ├── voice.py                # Voice audio upload & inference
│   │   ├── severity.py             # Final severity fusion & report
│   │   └── dashboard.py            # Dashboard data, tasks, Dr. MindCare chat
│   ├── Pre-trained_Models/         # ← Place downloaded models here
│   │   ├── Step1_Behaviour/
│   │   │   ├── Best_Mental_Behaviour_Model.pkl
│   │   │   └── Model_Encoders.pkl
│   │   ├── Step3_Face/
│   │   │   └── Resnet_model_version_2.keras
│   │   └── Step4_Voice/
│   │       ├── CNN_model.json
│   │       ├── CNN_model.weights.h5
│   │       ├── encoder2.pickle
│   │       └── scaler2.pickle
│   └── uploads/                    # Uploaded audio/video files
│
├── frontend/                       # React + Vite Frontend
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── src/
│       ├── App.jsx                 # Root router with protected routes
│       ├── main.jsx                # React DOM entry point
│       ├── index.css               # Global styles & design tokens
│       ├── api.js                  # Axios base URL configuration
│       ├── contexts/
│       │   └── AuthContext.jsx     # JWT auth state management
│       ├── components/
│       │   ├── Particles.jsx       # Animated particle backdrop
│       │   ├── CustomCursor.jsx    # Custom cursor effect
│       │   └── CinematicTransition.jsx  # Page transition wrapper
│       ├── hooks/                  # Custom React hooks
│       ├── services/               # API service functions
│       └── pages/
│           ├── Landing.jsx         # Hero page (Three.js WebGL)
│           ├── Login.jsx           # JWT + Google OAuth login
│           ├── Register.jsx        # Multi-step registration
│           ├── ForgotPassword.jsx  # 3-step OTP password reset
│           ├── BehaviourTest.jsx   # Step 1: Lifestyle questionnaire
│           ├── ChatCounselling.jsx # Step 2: AI chat assessment
│           ├── FaceEmotion.jsx     # Step 3: Webcam facial analysis
│           ├── VoiceAnalysis.jsx   # Step 4: Microphone voice analysis
│           ├── FinalSeverity.jsx   # Fusion report & severity score
│           └── Dashboard.jsx       # Main wellness dashboard
│
├── model_training/                 # ← Place downloaded training resources here
│   ├── (Jupyter notebooks for each modality)
│   └── (Training datasets)
│
├── run_backend.bat                 # One-click backend launcher (Windows)
├── run_frontend.bat                # One-click frontend launcher (Windows)
├── .gitignore
└── README.md
```


