# ResumeIQ — NLP Resume Analyzer & ATS Scorer

A full-stack web application that parses resumes, evaluates **ATS (Applicant Tracking System)** compatibility against target job descriptions, and surfaces missing keywords and actionable improvements using **Python**, **NLP**, **FastAPI**, and **React**.

---

## Key Features
- **Automated Resume Parsing:** Extracts structured sections, skills, and experience from uploaded resume files.
- **ATS Compatibility Scoring:** Calculates a match score comparing candidate profiles against job description requirements.
- **Skill Gap & Keyword Analysis:** Identifies missing technical skills and high-impact keywords to improve recruiter screening rates.
- **Interactive Review Dashboard:** Clean React frontend for uploading resumes, pasting job descriptions, and viewing real-time scoring breakdowns.

---

## Tech Stack
- **NLP & Backend:** Python, FastAPI, Uvicorn, Natural Language Processing
- **Frontend:** React, JavaScript, CSS

---

## Local Setup

### 1. Clone the repository
```bash
git clone [https://github.com/SARTHAKSSS-MAKER/](https://github.com/SARTHAKSSS-MAKER/)<your-resumeiq-repo-name>.git
cd <your-resumeiq-repo-name>
```

### 2. Run the Backend (FastAPI)
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### 3. Run the Frontend (React)
```bash
npm install
npm run dev
```
