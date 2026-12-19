# Hi, I'm Shailesh Kasbekar 👋

Information Technology student at **SGGS Institute of Engineering and Technology, Nanded** (India).
I build full-stack web apps and AI agents with **Python (Flask, FastAPI) and React**, and I like understanding systems
from the inside, down to writing a database engine in **C++**.

🌐 **Portfolio:** [shaileshkasbekar.github.io/Portfolio_Website](https://shaileshkasbekar.github.io/Portfolio_Website/)
· 💼 **LinkedIn:** [shailesh-kasbekar](https://www.linkedin.com/in/shailesh-kasbekar-2306862a0)
· 🧩 **LeetCode:** [shailesh888](https://leetcode.com/u/shailesh888/)
· 📧 **Email:** [shaileshkasbekar46@gmail.com](mailto:shaileshkasbekar46@gmail.com)

---

## 🚀 Projects

### Agentic AI Resume Analyzer: ATS Scoring and Career Agent
**Live:** [ats-resume-analyzer-fn3a.onrender.com](https://ats-resume-analyzer-fn3a.onrender.com) · **Code:** [ATS-Resume-Analyzer](https://github.com/shaileshkasbekar/ATS-Resume-Analyzer)

A free ATS resume checker. It matches a resume to a real job description, shows the resume line that proves each
required skill, and explains every point of the score.
- Explainable, rule-based scoring combined with a Groq LLM review whose output is checked against the resume
- LangGraph **career agent**: a planner chooses among 7 specialist agents that call 21 of the app's own tested tools
- Resume builder with **voice input**, live preview and PDF / Word export; AI wording help that cannot invent numbers
- Job discovery, interview simulator, password rules and email password reset
- Flask · MySQL (TiDB Cloud) · Groq · LangGraph · deployed for free on Render · 277 automated tests

### ResearchPilot: Autonomous AI Research Agent
**Live:** [researchpilot-ekoh.onrender.com](https://researchpilot-ekoh.onrender.com) · **Code:** [Research_Pilot](https://github.com/shaileshkasbekar/Research_Pilot)

Turns a research question into a cited report: it plans the research, searches the web, extracts claims, checks each
claim against other sources and writes a report with clickable citations (PDF, Word or Markdown).
- Every claim is linked to a passage that was actually retrieved, or marked unverified
- 7 LangGraph agents: planning, web search, extraction, RAG-based fact verification, analysis, multiple perspectives
  and report writing; optional arXiv, PubMed and Semantic Scholar search
- Upload your own documents; ask questions about a finished report
- FastAPI · React · LangGraph · ChromaDB · MySQL · Celery + Redis · Docker · 76 automated tests
  (54 backend, 17 frontend, 5 browser) with GitHub Actions CI

### MiniDBMS: a relational database engine from scratch
**Code:** [MiniDBMS](https://github.com/shaileshkasbekar/MiniDBMS)

A small relational database written in **C++17** with only the standard library: its own SQL parser, page-based file
storage, buffer cache, disk-based **B+ tree** indexes, a **cost-based optimizer** that picks between 4 join algorithms,
transactions with **write-ahead logging** and crash recovery, deadlock detection, a benchmark tool and a web interface.
Covered by 135 C++ tests.

### More
- [Portfolio_Website](https://github.com/shaileshkasbekar/Portfolio_Website): my portfolio (HTML, CSS, JavaScript on GitHub Pages)
- [Leetcode](https://github.com/shaileshkasbekar/Leetcode): my LeetCode solutions in C++

---

## 🛠️ Skills

- **Languages:** Python, C++, C, Java, JavaScript, SQL, HTML, CSS
- **Backend:** Flask, FastAPI, REST APIs, MySQL, SQLAlchemy, Celery + Redis, authentication and security (CSRF, rate limiting, password hashing)
- **Frontend:** React, Tailwind CSS, Jinja2
- **AI:** LLM APIs (Groq), LangGraph agents, LangChain, function calling, RAG, ChromaDB
- **Systems:** database internals, B+ trees, query optimization, write-ahead logging, buffer management
- **Tools:** Git, GitHub, GitHub Actions, Docker, Render, pytest, CMake

---

📫 Open to internships and entry-level roles. Reach me on [LinkedIn](https://www.linkedin.com/in/shailesh-kasbekar-2306862a0) or by [email](mailto:shaileshkasbekar46@gmail.com).
