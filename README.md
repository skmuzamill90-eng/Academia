# AcademiaAI – Student Management & Analytics Platform

## Project Overview

AcademiaAI is a web-based Student Management and Analytics Platform designed to help educational institutions manage student information, monitor academic performance, analyze attendance, and track placement readiness.

The platform provides intelligent insights, student performance analytics, bulk student data import, intervention tracking, and an AI-powered assistant to help college administrators make informed decisions.

## Key Features

- **Student Management:** Add, view, search, and manage student records.
- **Bulk Student Import:** Import student information using CSV, XLS, and XLSX files.
- **Academic Analytics:** Monitor CGPA, semester scores, backlogs, and academic progress.
- **Attendance Tracking:** Analyze student attendance and identify attendance-related concerns.
- **Placement Readiness:** Monitor aptitude, coding, communication, interview, and resume performance.
- **AI Assistant:** Ask questions about student data and receive data-driven insights.
- **Risk Assessment:** Identify students who may need academic or placement support using transparent rule-based indicators.
- **Personalized Recommendations:** Generate supportive recommendations based on student performance.
- **Intervention Management:** Record student support activities and track follow-ups.
- **Role-Based Access:** Separate access for Super Admins, College Admins, and Students.
- **Institution Management:** Maintain separate student data for different institutions.
- **Dashboard & Reports:** View student statistics, department analytics, and performance insights.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Charts | Recharts |
| Authentication | Token-based Authentication |
| Data Storage | CSV, JSON |
| AI Integration | Groq API |

## System Architecture

```text
        React + TypeScript Frontend
                    |
                    |
              FastAPI Backend
                    |
          Authentication & RBAC
                    |
       ----------------------------
       |             |            |
   Student       Analytics      AI Assistant
   Management    & Insights     (Groq API)
       |             |
       ----------------------------
                    |
              Data Storage
              CSV + JSON
```

## How It Works

1. The Super Admin creates and manages institutions.
2. College Admins log in to manage their institution's student records.
3. Student information is added manually or imported using spreadsheets.
4. The backend validates and processes student information.
5. Academic, attendance, and placement metrics are analyzed.
6. The system generates risk indicators and personalized support recommendations.
7. Administrators can track interventions and monitor student progress.
8. Students can log in to view their permitted personal information.

## User Roles

- **Super Admin:** Manages institutions, administrator accounts, and platform operations.
- **College Admin:** Manages student records, imports, analytics, and interventions within their institution.
- **Student:** Views their own student profile and permitted academic information.

## Project Structure

```text
AcademiaAi/
│
├── app/
│   ├── main.py
│   ├── auth.py
│   ├── config.py
│   ├── data_service.py
│   ├── import_service.py
│   ├── analytics_service.py
│   ├── risk_service.py
│   ├── recommendation_service.py
│   └── routers/
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
│
├── data/
├── docs/
├── models/
├── scripts/
├── tests/
├── requirements.txt
└── .env.example
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/skmuzamill90-eng/Academia.git
cd Academia
cd AcademiaAi
```

### 2. Backend Setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure environment variables using `.env.example` and set a secure authentication secret.

Start the backend:

```bash
uvicorn app.main:app --reload --env-file .env
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the frontend URL displayed in your terminal.

### 4. API Documentation

FastAPI Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

## Data Storage

The application uses CSV files for student information, academic records, attendance, placement data, skills, feedback, and interventions.

JSON files are used for local account and platform state.

**Note:** This project version does not use MySQL or PostgreSQL.

## Important Note

Academic and placement risk indicators are rule-based support signals, not probabilities or guaranteed predictions. They are intended to help faculty identify students who may need support. Important decisions should always involve human review.

## Future Enhancements

- Advanced student performance prediction.
- More detailed academic analytics.
- Automated report generation.
- Improved placement recommendation features.
- Cloud deployment and scalable database integration.
- Enhanced student and faculty communication.

## Repository

GitHub: https://github.com/skmuzamill90-eng/Academia

---

**AcademiaAI – Making Student Management Smarter Through Data and AI.**
