# 🎓 AI Teacher Assistant

An AI-powered tutoring system that explains topics, generates quizzes (from a topic or a PDF), evaluates student answers with detailed feedback, answers questions about YouTube videos, and tracks each student's progress.

> **Course project** — Artificial Intelligence (Fall 2025), Group 10

---

## ✨ Features

- **Topic explanations** – introduction, definition, examples, applications, problems, advanced concepts and research papers, with related YouTube / Wikipedia resources
- **Quiz generation** – from a topic or from an uploaded **PDF**, with adjustable difficulty
- **AI quiz evaluation** – semantic answer checking with feedback and scoring
- **Chat assistant** – conversational help with memory of earlier messages
- **YouTube RAG** – paste a video link and ask questions about its transcript (FAISS + embeddings)
- **Student accounts & progress tracking** – sign up / sign in, quiz history, time spent, performance analytics and study path
- **Reasoning tools** – summarization and classification of text
- **Dataset operations** – search / filter topics from a JSON / CSV dataset

## 🧱 Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python, FastAPI, Uvicorn |
| AI / LLM | Google Gemini, LangChain |
| RAG | FAISS, sentence-transformers, HuggingFace |
| Database | SQLite (`ai_teacher.db` + `students.db`) |
| Validation | Pydantic |
| Frontend | HTML, CSS, vanilla JavaScript |

## 🗂️ Project Structure

```
├── src/
│   ├── app.py              # FastAPI app & all API endpoints
│   ├── agent.py            # AI agent (LLM calls, quiz & explanation logic)
│   ├── reasoning.py        # Summarization / classification
│   ├── memory.py           # Conversation memory
│   ├── config.py           # Database paths
│   ├── database/           # SQLite helpers
│   ├── models/             # Pydantic request/response models
│   ├── services/           # Data, YouTube RAG, and other services
│   └── utils/              # AI topics helper
├── docs/                   # Frontend (index.html, script.js, styles.css)
├── data/                   # Topics dataset (JSON / CSV)
├── database/               # SQLite files are created here on first run
├── notes/                  # Development notes
├── reports/                # Project report (PDF) and slides
├── demo/                   # Demo videos
├── assets/                 # README images
├── start_frontend.py       # Serves the frontend on port 3000
├── requirements.txt
└── .env.example
```

## 🚀 Getting Started

### Prerequisites
- Python 3.10+ (developed on 3.13)
- A **Gemini API key** – get one free at <https://aistudio.google.com/app/apikey>
- *(Optional)* a HuggingFace token – <https://huggingface.co/settings/tokens>

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Create a virtual environment and install dependencies
```bash
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Add your API keys
Copy `.env.example` to `.env` and fill in your keys:

```env
GEMINI_API_KEY=your_gemini_api_key_here
HUGGINGFACE_TOKEN=your_huggingface_token_here
```

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

### 4. Start the backend (port 5000)
```bash
python src/app.py
```
The SQLite databases are created automatically in `database/` on the first run.
Check that it works: <http://localhost:5000/api/health> · Interactive API docs: <http://localhost:5000/docs>

### 5. Start the frontend (port 3000)
In a **second terminal**:
```bash
python start_frontend.py
```
Open <http://localhost:3000> in your browser.

> The frontend calls the backend at `http://localhost:5000`, so keep both running.

## 🔌 Main API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| POST | `/api/topics/explain` | Explain a topic |
| POST | `/api/quiz/generate` | Generate a quiz from a topic |
| POST | `/api/quiz/generate-from-pdf` | Generate a quiz from a PDF |
| POST | `/api/quiz/evaluate` | Evaluate quiz answers |
| POST | `/api/chat/message` | Chat with the assistant |
| POST | `/api/reasoning/summarize` | Summarize text |
| POST | `/api/reasoning/classify` | Classify text |
| POST | `/api/youtube/process` | Process a YouTube video |
| POST | `/api/youtube/ask` | Ask a question about a processed video |
| POST | `/api/auth/signup` · `/api/auth/signin` | Student authentication |
| GET | `/api/students/{id}/stats` | Student statistics |

See `src/app.py` or `/docs` for the complete list.

## 🎬 Demo Video

[![Watch the demo](assets/demo-thumbnail.jpg)](demo/AI-Teacher-Assistant.mp4)

▶️ Click the image to watch the project walkthrough (~4 min). A second, shorter demo is also available: [AI_Teacher_Agent_demo.mp4](demo/AI_Teacher_Agent_demo.mp4).

## 📄 Documentation

- 📘 [Project report](reports/ProjectReport.pdf)
- 📊 [Slides](reports/slides.pptx)
- 🗒️ Development notes in [`notes/`](notes/)

## 👥 Team

**Group 10 – AI (Fall 2025)**

<!-- Add your names here, e.g.:
- Name 1 – Role
- Name 2 – Role
-->

## 📜 License

This project was created for educational purposes. Add a license (e.g. MIT) if you want others to reuse it.
