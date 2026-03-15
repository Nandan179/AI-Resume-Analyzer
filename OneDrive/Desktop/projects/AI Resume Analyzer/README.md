# 🤖 AI Resume Analyzer

An intelligent resume analysis tool built with Django that uses machine learning to analyze resumes, predict job roles, match skills against job descriptions, and generate AI-powered feedback using Cohere.

## ✨ Features

- 📄 **Resume Parsing** — Upload a PDF resume and extract text automatically
- 🎯 **Job Role Prediction** — ML model predicts the most suitable job role for the candidate
- 🔍 **Skill Matching** — Compares resume skills against a job description
- 📊 **Match Percentage** — Shows how well the resume matches the job requirements
- 💬 **AI Feedback** — Uses Cohere's LLM to generate detailed improvement suggestions
- ✅ **Shortlisting** — Automatically shortlists candidates with ≥70% skill match
- 💼 **Interview Questions** — Generates role-specific interview questions
- 🤖 **Chatbot** — Built-in AI chatbot assistant (Gemini-powered)

---

## 🗂️ Project Structure

```
AI Resume Analyzer/
├── Chatbot/
│   └── chatbot.py              # Gemini-powered chatbot
├── resume/                     # Django project root
│   ├── analyze/                # Core Django app
│   │   ├── processor.py        # Resume processing & Cohere AI integration
│   │   ├── views.py            # Request handlers
│   │   ├── models.py           # Database models
│   │   ├── utils/              # Trained ML models (.pkl files)
│   │   └── migrations/
│   ├── templates/              # HTML templates
│   ├── static/                 # Static files (CSS, models, datasets)
│   └── manage.py
└── .gitignore
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/Nandan179/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer
```

### 2. Create a Virtual Environment

```bash
python -m venv myenv
myenv\Scripts\activate      # Windows
# or
source myenv/bin/activate   # macOS/Linux
```

### 3. Install Dependencies

```bash
pip install django PyPDF2 spacy joblib cohere python-dotenv google-generativeai
python -m spacy download en_core_web_sm
```

### 4. Set Up Environment Variables

Create a `.env` file inside the `resume/analyze/` directory:

```env
COHERE_API_KEY=your_cohere_api_key_here
```

> Get your free API key at [cohere.com](https://cohere.com)

### 5. Run Database Migrations

```bash
cd resume
python manage.py migrate
```

### 6. Start the Development Server

```bash
python manage.py runserver
```

Open your browser and visit: **http://127.0.0.1:8000**

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Django (Python) |
| ML Model | scikit-learn (joblib) |
| NLP | spaCy (`en_core_web_sm`) |
| AI Feedback | Cohere (`command` model) |
| Chatbot | Google Gemini API |
| Frontend | HTML, CSS, Bootstrap |
| PDF Parsing | PyPDF2 |

---

## 📸 Screenshots

> *(Add screenshots of your app here)*

---

## 🔒 Security Note

This project uses environment variables to manage API keys. **Never commit your `.env` file** — it is already listed in `.gitignore`.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
