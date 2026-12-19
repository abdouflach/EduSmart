# 🎓 EduSmart – AI-Powered Learning Platform

EduSmart is an AI-powered educational platform designed to help teachers create assessments and evaluate student answers, while helping students organize their learning and prepare for exams.

The platform uses AI to transform course materials into useful learning resources and assessments.

## ✨ Features

- **📝 AI Exam Generator:** Generate multiple-choice, mixed, and essay questions from uploaded PDF course materials.
- **✔️ Answer Evaluator:** Compare student answers with correct solutions and generate grades and detailed feedback.
- **📚 Study Guide Generator:** Create structured course summaries, learning objectives, and study recommendations.
- **🔐 User Authentication:** Login and registration interface.
- **⚙️ Settings:** User preferences and account settings interface.
- **📞 Contact:** Contact form interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Web application interface |
| Groq API | AI-powered generation and evaluation |
| Llama 3.1 | Language model |
| PyPDF2 | PDF text extraction |
| Requests | API communication |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/abdouflach/EduSmart.git
cd EduSmart
```

### 2. Install dependencies

```bash
pip install streamlit requests PyPDF2
```

### 3. Configure your API key

Set your Groq API key as an environment variable.

**Windows PowerShell:**

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

**Linux / macOS:**

```bash
export GROQ_API_KEY="your_groq_api_key"
```

Do not commit your API key or other credentials to GitHub.

### 4. Run the application

```bash
cd Projecthhhh
streamlit run app.py
```

The application will open in your browser.

## 📁 Project Structure

```text
EduSmart/
│
├── Projecthhhh/
│   ├── app.py
│   ├── app-test.py
│   ├── auth_utils.py
│   ├── fire_admin_config.py
│   │
│   ├── features/
│   │   ├── home.py
│   │   ├── login.py
│   │   ├── exam_gen.py
│   │   ├── corrector.py
│   │   ├── course_gen.py
│   │   ├── contact.py
│   │   └── settings.py
│   │
│   └── utils/
│       └── auth.py
│
├── install.py
├── lessgo.py
├── README.md
└── .gitignore
```

## 👥 Team Project

EduSmart was developed as a collaborative project during a hackathon.

**Team Members:**
- ghezal omar
- sebih oussama
- mustapha boudelaa
- hammoudi abderrahmene

## 🎯 Project Goal

Our goal is to make academic learning and assessment more accessible and efficient by using AI-powered tools to support both teachers and students.

---

**Developed as a collaborative hackathon project.**
