# CareerPilot AI

**Your AI-powered career companion: build and analyze resumes, check ATS scores, match jobs, write cover letters, plan a career roadmap, practice interviews and track applications in one app.**

**Live app:** https://careerpilot-ai-vvpuyvjfzkwlacgmgsrizm.streamlit.app/
**Code:** https://github.com/abrarhassanai573/CareerPilot-AI

## Why I built it

Job seekers usually need five or six separate tools: a resume builder, an ATS checker, a keyword matcher, a cover letter writer, an interview coach and a spreadsheet to track applications. CareerPilot AI puts all of that in one place.

It has been used in practice: students in a freelancing course used it, at the instructor's request, to check their ATS scores and match job keywords before applying for jobs.

## What the app does

You can use the app as a guest (no account needed, your work stays in the session) or register and log in to save your data.

| Page | What it does |
| --- | --- |
| Create Resume | A form for your name, headline, contact details, LinkedIn and GitHub links, professional summary, experience, education and skills. Build Resume turns it into a finished resume. |
| Upload Resume | Upload an existing resume to work with it in the other tools. |
| Resume Analyzer | Reviews your resume and gives feedback on how to improve it. |
| ATS Analyzer | Estimates how well your resume would pass an applicant tracking system. |
| Job Description Analyzer | Breaks a job posting down into the skills and keywords it asks for. |
| Job Match | Compares your resume with a job description and shows how well they match. |
| Tailor Resume | Adjusts your resume for a specific job. |
| Cover Letter | Generates a cover letter for a job. |
| Career Chat | An AI assistant for career questions. |
| Career Roadmap | Builds a step-by-step plan toward a target role. |
| Interview Preparation | Practice questions and preparation for interviews. |
| Application Tracker | Keeps track of the jobs you have applied to. |
| Analytics | Summarizes your activity and results. |
| Admin dashboard | Overview for the app owner. |

## How it works

- **Interface:** Streamlit, with guest, login and register modes.
- **AI providers:** Gemini and Groq with automatic fallback. If the first provider fails, the app tries the second one, so features keep working when one API is down or rate limited.
- **Storage:** SQLite for local development and Supabase in production, so accounts and saved data persist.
- **Documents:** python-docx and ReportLab for generating resume and letter files, and Pandas for analytics.
- **Secrets:** API keys are read from Streamlit Secrets or environment variables and are never stored in the code.

## Lessons from building it

A wrong AI model name caused API calls to fail once the app was live. I traced the failure to the model configuration, corrected it, and confirmed that Gemini and Groq calls worked reliably again. The multi-provider fallback exists for this reason: one failing provider should not break the whole app.

## Run it locally

1. Clone the repository and install the requirements:

```bash
git clone https://github.com/abrarhassanai573/CareerPilot-AI.git
cd CareerPilot-AI
pip install -r requirements.txt
```

2. Add your API keys in `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your-gemini-key"
GROQ_API_KEY = "your-groq-key"
```

3. Start the app:

```bash
streamlit run app.py
```

Without Supabase credentials the app uses a local SQLite database. On Streamlit Community Cloud, add the same keys under **App settings > Secrets**. Never commit API keys to GitHub.

## Limitations

- ATS scores are estimates. Real applicant tracking systems differ, so treat the score as guidance, not a guarantee.
- AI-generated resume text and cover letters should always be reviewed and edited by you before you send them.
- Guest sessions are not saved after you close the app.
- The free Streamlit and AI provider tiers have rate and usage limits.
