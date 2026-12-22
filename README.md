# 🛡️ CyberTest — AI-Powered Exam Preparation

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge\&logo=flask\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Google-Gemini_AI-8E75B2?style=for-the-badge&logo=google&logoColor=white](https://img.shields.io/badge/Google-Gemini_AI-8E75B2?style=for-the-badge\&logo=google\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Tailwind_CSS-Frontend-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white](https://img.shields.io/badge/Tailwind_CSS-Frontend-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)" />
\</p>

\<p align="center">
&#x20; \<strong>An intelligent cybersecurity exam preparation platform powered by Google Gemini AI.\</strong>
&#x20; \<br />
&#x20; Generate unique tests, evaluate your knowledge, and prepare for Ukraine's Unified State Qualification Exam (ЄДКІ).
\</p>

\<p align="center">
&#x20; \<a href="#-about-the-project">About\</a> •
&#x20; \<a href="#-features">Features\</a> •
&#x20; \<a href="#-technology-stack">Tech Stack\</a> •
&#x20; \<a href="#-architecture">Architecture\</a> •
&#x20; \<a href="#-installation--setup">Installation\</a>
\</p>

---

## ✦ About the Project

**CyberTest** is an AI-powered educational web application designed to help students prepare for the Unified State Qualification Exam (ЄДКІ) in **Specialty 125 — Cybersecurity**.

Instead of relying on static question banks, CyberTest uses Google's Gemini AI to dynamically generate unique multiple-choice questions based on the selected cybersecurity topic.

The platform combines generative artificial intelligence, a Python-based backend, and an interactive web interface to create a personalized testing experience.

### 🎯 Project Goals

- Make cybersecurity exam preparation more interactive and accessible.
- Use generative AI to create diverse and challenging examination questions.
- Help students identify knowledge gaps through instant feedback.
- Provide detailed explanations to reinforce theoretical understanding.
- Demonstrate practical integration of Large Language Models into educational applications.

---

## ⚡ Features

\<table>
\<tr>
\<td width="50%">

### 🤖 AI Question Generation

Dynamically generates five unique questions using Google Gemini AI based on the selected topic.

\</td>
\<td width="50%">

### 📚 Six Study Categories

Covers major cybersecurity domains, from cryptography to information security management.

\</td>
\</tr>
\<tr>
\<td>

### 🎯 Interactive Testing

Multiple-choice questions with four answer options and an intuitive selection interface.

\</td>
\<td>

### 📊 Instant Evaluation

Automatically calculates test scores and displays the number of correct answers.

\</td>
\</tr>
\<tr>
\<td>

### 💡 Detailed Explanations

Provides explanations for correct answers to improve understanding of complex concepts.

\</td>
\<td>

### 🎨 Modern UI/UX

Responsive dark-themed interface with gradients, animations, interactive cards, and progress tracking.

\</td>
\</tr>
\</table>

---

## 🔐 Study Categories

CyberTest provides six main preparation areas:

| Category                          | Topics Covered                                              |
| --------------------------------- | ----------------------------------------------------------- |
| ⚖️ Legislation                    | Ukrainian cybersecurity laws, regulatory frameworks, NД ТЗІ |
| 🌐 Network & Web Security         | Network protocols, IPsec, HTTPS, OWASP                      |
| 🔐 Cryptography                   | RSA, AES, hashing, cryptographic standards                  |
| 📡 Technical Information Security | Information leakage channels, technical protection methods  |
| 📊 Risk Management                | ISO 27000, cybersecurity incidents, risk assessment         |
| 💻 IT Fundamentals                | Operating systems, databases, computer architecture         |

Each category provides a new AI-generated set of five questions.

---

## 🧰 Technology Stack

### Backend

- **Python** — core application logic.
- **Flask** — lightweight web framework and REST API.
- **Flask-CORS** — cross-origin resource sharing.
- **Google Gen AI SDK** — integration with Google's generative AI models.
- **Google Gemini 2.5 Flash** — AI-powered question generation.
- **JSON** — structured communication between the AI model, backend, and frontend.

### Frontend

- **HTML5** — application structure.
- **Tailwind CSS** — utility-first styling.
- **CSS3** — custom visual effects, gradients, animations, and responsive design.
- **JavaScript (ES6+)** — asynchronous API requests and interactive quiz functionality.
- **Fetch API** — communication with the Flask backend.

---

## 🏗️ Architecture

CyberTest follows a simple client-server architecture.

```mermaid
flowchart TD
    A["👤 User"] --> B["🌐 Web Interface"]
    B --> C["JavaScript Fetch API"]
    C --> D["🐍 Flask Backend"]
    D --> E["Prompt Engineering"]
    E --> F["🤖 Google Gemini AI"]
    F --> G["JSON Response"]
    G --> D
    D --> C
    C --> H["Interactive Quiz"]
    H --> I["📊 Results & Explanations"]
```

### How It Works

1. **Topic Selection** — the user chooses one of six cybersecurity preparation categories.
2. **API Request** — the frontend sends the selected topic to the Flask `/generate` endpoint.
3. **Prompt Engineering** — the backend constructs a detailed prompt containing examination requirements and cybersecurity subject areas.
4. **AI Generation** — Google Gemini generates five questions with four answer options, correct answers, and explanations.
5. **JSON Processing** — the backend validates the generated JSON and returns structured data to the frontend.
6. **Interactive Testing** — the user answers the questions and submits the test.
7. **Result Evaluation** — JavaScript calculates the score, highlights correct and incorrect answers, and displays explanations.

---

## 📁 Project Structure

```text
CyberTest/
│
├── app.py                  # Flask backend and Gemini integration
│
├── templates/
│   └── index.html          # Main interactive web interface
│
├── requirements.txt        # Python dependencies
│
├── .env                    # API credentials (not committed)
├── .gitignore              # Git ignored files
│
└── README.md               # Project documentation
```

---

## 🚀 Installation & Setup

Follow these steps to run CyberTest locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CyberTest.git
cd CyberTest
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Google Gemini API

Get your API key through [Google AI Studio](https://aistudio.google.com/).

Set the API key as an environment variable.

**Windows PowerShell:**

```powershell
$env:GEMINI_API_KEY="your_api_key_here"
```

**Linux / macOS:**

```bash
export GEMINI_API_KEY="your_api_key_here"
```

Make sure your `app.py` reads the environment variable instead of storing the API key directly in the source code:

```python
import os

GEMINI_API_KEY = os.getenv("GEMINI_API_KEY")

if not GEMINI_API_KEY:
    raise ValueError("GEMINI_API_KEY environment variable is not configured.")

client = genai.Client(api_key=GEMINI_API_KEY)
```

**Important:** Never commit API keys, credentials, or other sensitive information to GitHub.

### 5. Run the Application

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

You're ready to start testing! 🎉

---

## 🔌 API Reference

### `POST /generate`

Generates a new cybersecurity quiz based on the selected topic.

**Request:**

```json
{
  "topic": "Криптографічний захист: RSA, AES та гешування"
}
```

**Successful Response:**

```json
{
  "status": "success",
  "test_data": "[{\"question\":\"...\",\"options\":{\"A\":\"...\",\"B\":\"...\",\"C\":\"...\",\"D\":\"...\"},\"correct\":\"A\",\"explanation\":\"...\"}]"
}
```

**Error Response:**

```json
{
  "status": "error",
  "message": "Error description"
}
```

---

## 🧠 AI Integration

The project uses the **Google Gemini API** to generate examination questions dynamically.

The AI generation process is guided by a detailed prompt that defines:

- The role of a cybersecurity expert and examination question author.
- Relevant Ukrainian and international cybersecurity standards.
- The required difficulty and uniqueness of questions.
- Four multiple-choice options for each question.
- The correct answer and its detailed explanation.
- A strict JSON response structure for reliable backend processing.

The application also checks available Gemini models and selects a compatible model for content generation.

---

## 🎨 Interface Design

CyberTest features a modern dark-themed interface inspired by contemporary cybersecurity dashboards.

**Design highlights:**

- Deep navy and graphite color palette.
- Indigo and cyan gradient accents.
- Glass-inspired interface elements.
- Smooth hover transitions and animations.
- Responsive layouts for desktop and mobile devices.
- Visual progress tracking.
- Color-coded answer validation.

The interface is designed to keep the testing experience focused, intuitive, and visually engaging.

---

## 🔮 Future Improvements

Potential directions for further development:

- [ ] User registration and authentication.
- [ ] Personal accounts and test history.
- [ ] Database integration for storing examination results.
- [ ] Difficulty selection: Beginner, Intermediate, Advanced.
- [ ] Custom number of questions per test.
- [ ] Countdown timer and examination simulation mode.
- [ ] Randomized answer options.
- [ ] Performance analytics and knowledge gap identification.
- [ ] Exportable test results in PDF format.
- [ ] Additional cybersecurity topics and question formats.

---

## 👩‍💻 Author

**CyberTest** was developed as a practical project in the field of Artificial Intelligence and Cybersecurity.

Created to combine cybersecurity expertise, Python development, and Generative AI technologies into one interactive educational platform.

\<p align="center">   \<strong>Built with Python, curiosity, and a passion for cybersecurity. 🛡️\</strong> \</p>

\<p align="center">   \<sub>© 2026 CyberTest · Educational Project · Specialty 125 — Cybersecurity\</sub> \</p>
