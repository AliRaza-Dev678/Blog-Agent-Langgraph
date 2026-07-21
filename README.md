<div align="center">

# ✍️ Blog Agent — Multi-Agent Blog Writer

### A research-aware, image-generating blog writing agent built with LangGraph's Orchestrator–Worker pattern

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-🦜🔗-1C3C3C)](https://www.langchain.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Orchestrator--Worker-black)](https://www.langchain.com/langgraph)
[![OpenAI](https://img.shields.io/badge/LLM-GPT--4.1--mini-412991?logo=openai&logoColor=white)](https://platform.openai.com/)
[![Gemini](https://img.shields.io/badge/Images-Gemini%202.5%20Flash-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![Tavily](https://img.shields.io/badge/Web%20Search-Tavily-orange)](https://tavily.com/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#-license)

*Give it a topic. It plans, researches, writes, illustrates, and ships a publish-ready Markdown post.*

</div>

---

## 📖 Overview

**Blog Agent** is a LangGraph-powered multi-agent system that turns a single topic into a complete, structured, illustrated blog post — with no manual outlining or section-by-section prompting required.

It's built around the classic **Orchestrator–Worker** pattern:

1. A **Router** decides if the topic needs live web research at all (evergreen concepts don't; "latest AI news" does).
2. An **Orchestrator** plans the post — title, audience, tone, and a set of section tasks, each with its own goal, bullet points, and word budget.
3. A fan-out of parallel **Workers** (via LangGraph's `Send` API) write each section independently, grounded in research evidence where required.
4. A **Reducer** stitches every section together, decides where diagrams/images would actually help, generates them, and produces the final Markdown file.

The whole thing evolved through five iterations, each one hardening a specific part of the pipeline — this repo keeps every iteration so you can see exactly how the system was built up.

---

## 🧩 How the Pipeline Evolves

| # | Notebook | What it adds |
|---|----------|---------------|
| 1 | [`1_bwa_basic.ipynb`](./1_bwa_basic.ipynb) | First working skeleton: `orchestrator → workers → reducer` map-reduce loop using LangGraph's `Send` fan-out and an `operator.add` reducer for sections. |
| 2 | [`2_bwa_improved_prompting.ipynb`](./2_bwa_improved_prompting.ipynb) | Richer `Task` / `Plan` schemas (`goal`, `bullets`, `target_words`, `tags`) and sharper system prompts for noticeably better-structured sections. |
| 3 | [`3_bwa_research.ipynb`](./3_bwa_research.ipynb) | Adds a **Router** node that classifies the topic as `closed_book`, `hybrid`, or `open_book`, and a **Research** node that pulls live evidence from Tavily before planning begins. |
| 4 | [`4_bwa_research_fine_tuned.ipynb`](./4_bwa_research_fine_tuned.ipynb) | Recency-aware research: an `as_of` date and `recency_days` window filter out stale evidence, so "latest" / weekly-roundup topics only cite genuinely fresh sources. |
| 5 | [`5_bwa_image.ipynb`](./5_bwa_image.ipynb) | Final capability: a 3-step **image reducer subgraph** (`merge_content → decide_images → generate_and_place_images`) that decides where diagrams add value, generates them with Gemini, and inlines them into the Markdown. |

Two more files carry the finished system into a real app:

| File | Purpose |
|---|---|
| [`bwa_backend.py`](./bwa_backend.py) | The final, production-shaped LangGraph app — router, research, orchestrator, workers, and the image-aware reducer subgraph, all compiled into one graph. |
| [`bwa_frontend.py`](./bwa_frontend.py) | A Streamlit UI that streams the graph's progress live, renders the resulting Markdown (with local images resolved), and lets you download the post + images as a `.zip`. |
| [`tavily_test.ipynb`](./tavily_test.ipynb) | Scratch notebook for testing Tavily search calls in isolation. |

---

## 🏗️ Architecture (Final Graph — `bwa_backend.py`)

```mermaid
flowchart TD
    START([topic]) --> ROUTER[Router<br/>closed_book / hybrid / open_book]

    ROUTER -- needs_research=false --> ORCH[Orchestrator<br/>builds the Plan]
    ROUTER -- needs_research=true --> RESEARCH[Research<br/>Tavily search + evidence synthesis]
    RESEARCH --> ORCH

    ORCH -- Send: fan-out one task per section --> WORKER1[Worker<br/>writes Section 1]
    ORCH --> WORKER2[Worker<br/>writes Section 2]
    ORCH --> WORKERN[Worker<br/>writes Section N]

    WORKER1 --> REDUCER
    WORKER2 --> REDUCER
    WORKERN --> REDUCER

    subgraph REDUCER[Reducer Subgraph]
        MERGE[merge_content<br/>stitch sections into one doc] --> DECIDE[decide_images<br/>plan up to 3 diagrams]
        DECIDE --> GEN[generate_and_place_images<br/>Gemini image gen + inline]
    end

    GEN --> END([final .md + images/])

    style ROUTER fill:#fef3c7,stroke:#d97706
    style RESEARCH fill:#fee2e2,stroke:#dc2626
    style ORCH fill:#dbeafe,stroke:#2563eb
    style REDUCER fill:#dcfce7,stroke:#16a34a
```

**Routing logic:**

| Mode | Trigger | Research window | Behavior |
|---|---|---|---|
| `closed_book` | evergreen concept, no time-sensitivity | — | Skip research, plan straight from the topic |
| `hybrid` | evergreen + needs current examples/tools | last 45 days | Research feeds select sections (`requires_citations=True`) |
| `open_book` | "latest", news, pricing, policy | last 7 days | Forces `blog_kind="news_roundup"`; unsupported claims are dropped rather than invented |

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Orchestration | [LangGraph](https://www.langchain.com/langgraph) (`StateGraph`, `Send` fan-out, subgraphs) |
| LLM | OpenAI `gpt-4.1-mini` |
| Structured Outputs | Pydantic (`with_structured_output`) for `Plan`, `Task`, `EvidenceItem`, `RouterDecision`, `GlobalImagePlan` |
| Web Research | [Tavily Search API](https://tavily.com/) |
| Image Generation | Google `gemini-2.5-flash-image` (via `google-genai`) |
| Frontend | [Streamlit](https://streamlit.io/) — live graph streaming, Markdown preview, ZIP export |
| Config | `python-dotenv` |

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/AliRaza-Dev678/Blog-Agent-Langgraph.git
cd Blog-Agent-Langgraph
```

### 2. Set up a virtual environment

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install langchain langchain-community langchain-openai langgraph \
            pydantic python-dotenv streamlit pandas google-genai
```

### 4. Add your API keys

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
GOOGLE_API_KEY=your_google_genai_api_key_here   # only needed for image generation
```

### 5. Run the Streamlit app

```bash
streamlit run bwa_frontend.py
```

Enter a topic, watch the graph stream through **router → research → orchestrator → workers → reducer → images** in real time, then preview and download the finished post.

### 6. …or explore the notebooks

Open `1_bwa_basic.ipynb` → `5_bwa_image.ipynb` in order to see the system built up capability by capability.

---

## 💡 Example

```python
from bwa_backend import app
from datetime import date

result = app.invoke({
    "topic": "A practical guide to LangGraph's Send API for fan-out workflows",
    "as_of": str(date.today()),
})

print(result["final"])   # publish-ready Markdown, images already inlined
```

For an evergreen topic like this, the router skips research entirely and goes straight to planning. Ask for *"this week's biggest AI model releases"* instead, and it automatically switches to `open_book` mode, pulls fresh Tavily results, and only cites claims backed by a source published in the last 7 days.

---

## 🗺️ Roadmap

- [ ] Add a `requirements.txt` / `pyproject.toml`
- [ ] Support additional image backends (DALL·E, Imagen) as fallbacks
- [ ] Add a section-level regeneration option in the Streamlit UI
- [ ] Persist generated posts + evidence to a database for reuse
- [ ] Add automated tone/style consistency checks across sections

---

## 👤 Author

**Ali Raza Baloch**
AI Engineer · Generative AI & Agentic Systems

[![GitHub](https://img.shields.io/badge/GitHub-AliRaza--Dev678-181717?logo=github)](https://github.com/AliRaza-Dev678)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

<div align="center">

⭐ If this helped you understand multi-agent orchestration with LangGraph, consider starring the repo!

</div>
