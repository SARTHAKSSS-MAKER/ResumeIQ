# ResumeIQ — AI Resume Analyzer & ATS Scorer

A full-stack web application that parses PDF resumes, evaluates **ATS (Applicant Tracking System)** compatibility against job descriptions using **Google GenAI** and **Scikit-learn**, and generates structured PDF feedback reports with **Django** and **PostgreSQL**.

**Live Demo:** [resumeiq-r4i0.onrender.com](https://resumeiq-r4i0.onrender.com)

---

## Key Features
- **Automated PDF Resume Parsing:** Extracts structured text and sections from uploaded resume files using `pdfplumber`.
- **Hybrid AI & ML Scoring:** Combines **Scikit-learn** analysis with **Google GenAI** to score ATS compatibility, surface skill gaps, and recommend actionable improvements.
- **Downloadable PDF Reports:** Generates clean, exportable evaluation reports using `reportlab`.
- **Responsive UI & Cloud Deployment:** Styled with a mobile-responsive Django theme and deployed to production on Render using Gunicorn, WhiteNoise, and PostgreSQL.

---

## Tech Stack
- **Backend & Web:** Python, Django, Gunicorn, WhiteNoise
- **AI, ML & Data:** Google GenAI (`google-genai`), Scikit-learn, Pandas, NumPy
- **PDF Processing:** `pdfplumber`, `reportlab`
- **Database & Deployment:** PostgreSQL (`psycopg`), Render

---

## Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/SARTHAKSSS-MAKER/ResumeIQ.git
cd ResumeIQ
```

### 2. Create a virtual environment & install dependencies
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables
Create a `.env` file in the project root with your required keys (such as your Gemini API key and database URL, if using PostgreSQL locally).

### 4. Run migrations & start the server
```bash
python manage.py migrate
python manage.py runserver
```
