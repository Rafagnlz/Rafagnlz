## Hi, I'm Rafa 👋

**I build AI agents, retrieval (RAG) systems and automations**, with 6+ years of CX and BPO operations behind me. Medellín, Colombia.

I spent 6+ years on the operations side of customer experience: training and coaching agents, managing BPO partners across Colombia, the Philippines and the United States, running weekly and monthly business reviews, writing the SOPs that kept everyone aligned, and leading a 10-agent sales team. That work taught me the one thing I bring to AI: **I know where processes break**, because I spent years fixing them by hand. Now I design the systems to fix them automatically.

### 🧭 How I got here
In September 2025 I had to make the decision of letting go a great job with fantastic career-grwth prospect at Stanley Black & Decker. It was a rough time so I started learning AI the way I learn best: by building. Installing tools, breaking them, reading the error, trying again. Today I believe we're living a decisive moment in history, the AI era, and I want to be building in it, not watching it. My goal is to become an AI engineer.

My first "company" is myself: I built a team of AI agents that help me study, plan, manage my money, search for jobs and create content. Every bug I fix becomes a written lesson (symptom, root cause, fix and the industry concept behind it), so I learn the engineering, not just the fix.

My design rule, from years in operations: **AI reads, rules decide, a human approves.**

---

### 🛠️ What I've built

#### 🔎 Inspector Pila · *Hackathon project, Estud-IA (EAFIT), November 2026*
A company receives ~75 social-security payment PDFs (PILA) every month from its contractors. HR checked each one by hand and Accounting reopened the same PDFs to type the numbers in. My team and I built the complete agent end to end: code, interface, validation rules, workflows and tool integrations. It reads each PDF once, checks the contribution against the contractor's fees within a tolerance, flags the cases a human must review, and serves both areas. We pitched it live on November 28.

- **Event-driven design:** an incoming email drops the PDF + a JSON metadata file into a folder; a watcher picks up whatever is new and runs the validation engine.
- **Idempotent processing:** the same file processed twice gives the same result, so retries are safe.
- **Producer/consumer contract:** the demo simulates only the email producer, writing the exact contract the real Microsoft 365 flow will write, so swapping in the real integration changes nothing downstream.
- **Stack:** `Python` · `Streamlit` · `Claude` · `PDF parsing` · `rules engine` · `Microsoft 365 / Power Automate` · `Remotion`
- **The web interface:** one view per area (Management, HR, Accounting), live arrivals, and one-click approval of the drafted emails.
- **AI reading for unknown formats:** when a PDF comes in a layout the rules can't read, Claude reads it and explains it in plain language, using a copy with the personal data masked. The analyst approves, and the deterministic rules still decide the status and the amounts.
- **Self-correcting template proposals:** Claude then proposes a reusable template for that format. It is tested field by field against the approved case (that test caught a real gap: the identity number was missing) and goes to IT to activate.
- **The demo video:** narrated, subtitled and animated with code (Remotion + TTS).
- 👉 [Code, interface and demo video in my repo](https://github.com/Rafagnlz/inspector-pila) · [Merged pull request into the team repo](https://github.com/felipegarcian/validador-ss/pull/7)

#### 🏢 Buen Paso HQ · *multi-agent AI office*
A local web app where 10 Claude agents work as employees in departments (finance, career, content, study, operations), each one a pixel character on its own floor.

- **Orchestration:** a Python backend runs each role as a headless Claude Code agent; an orchestrator agent delegates to specialists and merges their answers into one reply.
- **Persistent memory per agent:** each agent loads its own notes before every task, and my 👍/👎 feedback is written back into that memory.
- **Human-in-the-loop approvals:** when an agent needs to act beyond its permissions, it proposes the exact change and the server grants access only for that action and that folder after I approve.
- **Scheduling, concurrency and evals:** recurring tasks run on a schedule, at most 2 agents work at once to protect RAM, and an eval script checks whether agents actually improve.
- **Stack:** `Python` · `Claude Code (headless agents, subagents, skills, MCP)` · `HTML/JS` · `Telegram Bot API`

#### 🧠 Second brain with semantic search (RAG)
My notes, goals, projects and decisions as a knowledge graph plus a semantic search that every agent queries before answering.

- **Embeddings + vector search:** 2,200+ chunks embedded with EmbeddingGemma-300m (768 dimensions), exact cosine similarity in NumPy.
- **Served over MCP:** the search runs as an MCP server, so every agent and session uses the same tool.
- **Concurrency-safe indexing:** a single-writer lock plus atomic file swaps, and an incremental refresh every 10 minutes. I moved off an embedded vector DB after diagnosing lock contention between sessions.
- **Retrieval evaluation:** a golden question set scored with Hit@5, including held-out questions to catch overfitting.
- **Stack:** `Python` · `embeddings` · `NumPy` · `MCP` · `knowledge graph`

#### 🎬 Content Engine
An AI pipeline that researches, writes, produces, publishes and measures short AI news videos in Spanish and English, at $0 beyond an existing subscription.

- **Pipeline:** RSS ingestion → Claude writes the script and hooks → free TTS voice with word-timed subtitles → 9:16 video render → approval on Telegram → publishing via the Instagram Graph API.
- **Stack:** `Python CLI (uv)` · `Claude` · `TTS` · `ffmpeg` · `Telegram` · `Instagram Graph API`

---

### 📚 Engineering concepts I apply
`multi-agent orchestration` · `RAG & embeddings` · `retrieval evals` · `observability & tracing` · `idempotency` · `event-driven design` · `human-in-the-loop` · `MCP` · `concurrency & locking` · `silent-failure detection` · `latency vs cost trade-offs`

### 🧰 Tech stack
- **AI & agents:** Claude, Claude Code (headless agents, subagents, skills, hooks), MCP, Whisper speech-to-text
- **Explored:** LangGraph, Opik (hands-on with an open-source job agent)
- **Languages & frameworks:** Python, Streamlit, HTML/JavaScript, NumPy
- **Automation & integrations:** n8n, Power Automate, Telegram Bot API, Google Apps Script, Instagram Graph API
- **Dev tools:** Git & GitHub, uv, D2 architecture diagrams

### 🎓 Tech Education & certifications
- **Marketing Automation**, Universidad Católica de Oriente, 2025
- **Anthropic:** Claude 101 · Claude Code 101 · AI Fluency Framework & Foundations, 2026

### 📖 Currently studying
- **Estud-IA AI program**, EAFIT (Nov–Dec 2026)
- **Python and AI** coursework (Platzi, Daxus)
- Reading *AI Engineering* by Chip Huyen

### 🌎 Languages
Spanish (native) · English (C1) · French (B2)

### 📫 Let's talk
[LinkedIn](https://www.linkedin.com/in/rafagnlz/)
