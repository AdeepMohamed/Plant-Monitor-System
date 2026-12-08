<div align="center">

# 🌿 PlantCare AI
### *Multimodal AI Plant Health Monitor & Disease Scanner*

<p>
  <img src="https://img.shields.io/badge/Google_Gemini_Vision-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini Vision" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React_19_%2B_Vite_8-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Tailwind_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

**Full-stack AI plant health monitoring and disease diagnosis platform powered by Google Gemini Multimodal Vision, interactive analytics, multilingual care guidance, and downloadable PDF diagnostic reports.**

</div>

---

## 🌱 Diagnostic Pipeline

```mermaid
flowchart LR
    U[Leaf / Plant Image Upload · React 19 + Vite 8] --> API[FastAPI Backend · SQLAlchemy]
    API --> GEM[Google Gemini Multimodal Vision]
    GEM -->|Diagnosis + Treatment Plan| API
    API --> DB[(PostgreSQL History)]
    API --> PDF[ReportLab / jsPDF Diagnostic Export]
    U --> CHAT[AI Plant Care Chat & Multilingual UI]
    U --> CHART[Recharts Health Telemetry]
```

---

## ✨ Core Features

- **Multimodal Disease Scanner**: Analyzes plant leaf photos via Google Gemini Vision (`google-genai` / `google-generativeai`) to identify conditions and treatment steps.
- **Interactive Plant Care Chat**: Conversational follow-up Q&A tailored to diagnosed plant health issues.
- **Multilingual Care Guidance**: Built-in translations for broader accessibility across growers and regions.
- **PDF Diagnostic Reports**: Server-side (`ReportLab`) and client-side (`jsPDF`) PDF report exports alongside Recharts monitoring charts.

---

## 🛠️ Tech Stack

- **Backend**: FastAPI · SQLAlchemy · PostgreSQL · Google Gemini (`google-genai` / `google-generativeai`) · ReportLab
- **Frontend**: React 19 · Vite 8 · Tailwind CSS v4 · Recharts · jsPDF

---

## 🚀 Local Setup

```bash
git clone https://github.com/AdeepMohamed/Plant-Monitor-System.git
cd Plant-Monitor-System
```

Configure backend Python dependencies (`pip install -r requirements.txt`) and `GEMINI_API_KEY` / database URL, then run the FastAPI server and Vite frontend (`npm install && npm run dev`).

---

<div align="center">
  <sub>Built by <a href="https://github.com/AdeepMohamed">Adeep Mohamed P</a></sub>
</div>
