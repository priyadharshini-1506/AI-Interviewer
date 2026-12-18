# 🎙️ AI Interviewer – AI-Powered Interview Preparation Platform

An AI-powered interview preparation platform that helps candidates practice interviews, interact with an AI interviewer, and receive personalized performance feedback.

## 🌟 Overview

AI Interviewer is a web-based application built using Python and Streamlit. It uses Large Language Models (LLMs) to generate personalized interview questions based on a candidate's resume and selected job role.

Candidates can participate in text-based or AI video-avatar interviews and receive AI-generated evaluation reports.

## ✨ Key Features

- **User Authentication:** Secure Sign Up and Sign In with password hashing.
- **Personalized Interviews:** Generates interview questions based on the candidate's resume and job role.
- **Resume Analysis:** Upload PDF resumes for extracting relevant skills, projects, and experience.
- **AI Question Generation:** Uses Groq LLM to generate three personalized interview questions.
- **AI Video Interviewer:** Integrates Beyond Presence AI avatar for interactive video interview practice.
- **Text Interview Mode:** Allows candidates to answer interview questions through text.
- **AI Answer Evaluation:** Evaluates answers and provides individual scores.
- **Performance Scorecard:** Provides interview scores, resume-fit analysis, missing skills, and project suggestions.
- **User Database:** MongoDB stores registered user information.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Groq API | AI question generation and evaluation |
| GPT-OSS-120B | Large Language Model |
| Beyond Presence | AI video interviewer |
| MongoDB | User account database |
| PyMongo | MongoDB integration |
| bcrypt | Password hashing |
| PyPDF | PDF resume text extraction |
| Requests | API communication |
| python-dotenv | Environment variable management |
| Git & GitHub | Version control |

## 🏗️ Project Architecture

```text
AI-Interviewer/
│
├── app.py              # Main Streamlit application
├── auth.py             # User authentication and MongoDB
├── auth_ui.py          # Login and registration interface
├── ai_helpers.py       # AI question generation and scoring
├── avatar.py           # Beyond Presence integration
├── utils.py            # Utility functions and resume processing
├── landing.py          # Landing page
│
├── .streamlit/
│   └── config.toml     # Streamlit configuration
│
├── .env.example        # Environment variable template
├── .gitignore          # Git ignored files
├── requirements.txt    # Python dependencies
└── PRD.md              # Product requirements document
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/priyadharshini-1506/AI-Interviewer.git
cd AI-Interviewer
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root directory.

Add your own API credentials and MongoDB configuration:

```env
GROQ_API_KEY=your_groq_api_key
BEY_API_KEY=your_beyond_presence_api_key

MONGODB_URI=mongodb://localhost:27017/
MONGODB_DATABASE=ai_interviewer
```

**Important:** Never upload your `.env` file or expose API keys publicly.

### 5. Start MongoDB

Ensure your MongoDB service is running locally, or configure a valid MongoDB connection URI.

### 6. Run the application

```bash
python -m streamlit run app.py
```

Open the local URL displayed in your terminal.

## 🔄 Application Workflow

1. Register or sign in.
2. Enter your name and target job role.
3. Upload your PDF resume.
4. Generate personalized interview questions.
5. Select text or video interview mode.
6. Answer the three interview questions.
7. Receive AI-powered evaluation and feedback.
8. Review your interview scorecard.

## 📊 AI Evaluation

The application evaluates candidate responses and provides:

- Individual answer scores (0–10).
- Overall interview score (0–100).
- Resume-to-job-role fit score.
- Missing skills identification.
- Personalized project recommendations.
- Performance feedback.

## 🔐 Security

- Password hashing using bcrypt.
- Environment variables for API credentials.
- MongoDB-based user account storage.
- `.gitignore` configuration to exclude sensitive files.

## 🚀 Future Enhancements

- Interview history and progress tracking.
- Advanced resume-to-job matching.
- More interview categories and difficulty levels.
- Detailed analytics dashboard.
- Additional AI interviewer personalities.
- Cloud deployment and scalable database integration.

## 👩‍💻 Developer

**Developed as an AI-powered interview preparation project.**

GitHub: [priyadharshini-1506](https://github.com/priyadharshini-1506)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Note:** API access and usage may depend on the respective service providers' plans and limits.
