# CarScan AI — Web Application

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend%20%2B%20SSE-009688?style=flat-square&logo=fastapi&logoColor=white)
![YOLOv8](https://img.shields.io/badge/Vision-YOLOv8-111827?style=flat-square)
![LangGraph](https://img.shields.io/badge/Agents-LangChain%20%2B%20LangGraph-1C3C3C?style=flat-square)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white)

**CarScan AI (Web)** is a full-stack web application that automates end-to-end vehicle damage assessment and repair cost estimation. It combines a **YOLOv8** object detection pipeline with a **LangChain / LangGraph** multi-agent cost-research workflow, streaming live agent progress to the browser over **Server-Sent Events (SSE)** and exporting formatted **ReportLab** A4 PDF reports.

> Looking for the containerized mobile backend with Cloudinary + Supabase persistence and Expo / React Native client support? See [`carscan-ai-mobile`](https://github.com/PradeepSomannavar/carscan-ai-mobile).

---

## System Architecture

```mermaid
flowchart LR
    subgraph Client["Web Client (static/)"]
        IDX["Damage Scanner UI<br/>(index.html)"]
        EST["Cost Estimation UI<br/>(estimate.html)"]
    end

    subgraph API["FastAPI Service (main.py)"]
        DET["POST /detect<br/>YOLOv8 + Severity Scoring"]
        PDF1["POST /generate-report<br/>ReportLab A4 Damage PDF"]
        ING["POST /estimate-cost<br/>pdfplumber Multi-PDF Merge"]
        SSE["GET /estimate-stream/{task_id}<br/>Live SSE Progress Stream"]
        PDF2["POST /download-cost-report/{task_id}<br/>Itemized Cost Estimate PDF"]
    end

    subgraph Engine["CV & Multi-Agent Runtime"]
        YOLO["YOLOv8 Weights<br/>(models/best.pt)"]
        POOL["ThreadPoolExecutor<br/>Background Pipeline"]
        AG["LangGraph ReAct Agents<br/>(cost_agents.py)"]
        EXT["Google Gemini + Tavily Search<br/>+ BeautifulSoup Scraper"]
    end

    IDX -->|"Image Upload"| DET --> YOLO --> IDX
    IDX --> PDF1
    EST -->|"Damage PDFs"| ING --> POOL --> AG
    AG <--> EXT
    POOL -->|"Event Queue"| SSE --> EST
    EST --> PDF2
```

---

## Core Capabilities

| Module | Implementation Details |
|---|---|
| **Vehicle Damage Detection** | Runs YOLOv8 (`models/best.pt`, `conf_thresh=0.25`) via OpenCV/NumPy, computes bounding-box area & confidence severity scores (`calculate_severity`), and returns annotated images. |
| **Damage Report Generation** | Generates structured A4 PDF damage reports with embedded annotated imagery and metadata using ReportLab. |
| **Multi-Report PDF Ingestion** | Parses one or more uploaded damage report PDFs via `pdfplumber` (`extract_json_from_pdf`) and consolidates findings (`merge_report_data`) into a unified estimation prompt. |
| **Multi-Agent Cost Pipeline** | Orchestrates LangChain / LangGraph ReAct agents (`build_search_agent`, `build_reader_agent`) backed by **Google Gemini**, **Tavily Search**, and **BeautifulSoup** to gather live replacement part prices and labor estimates. |
| **Real-Time SSE Streaming** | Executes the agent pipeline asynchronously in a `ThreadPoolExecutor` and streams live stage updates over `GET /estimate-stream/{task_id}`. |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Web Server & Streaming** | Python 3.9+, FastAPI, Uvicorn, Server-Sent Events (SSE) |
| **Computer Vision** | YOLOv8 (`best.pt`), OpenCV, NumPy, Pillow |
| **Agent Orchestration** | LangChain, LangGraph (`create_react_agent`), Google Gemini (`langchain-google-genai`) |
| **Web Search & Scraping** | Tavily Python SDK, BeautifulSoup4, Requests, lxml |
| **Document Pipeline** | ReportLab (PDF generation), pdfplumber (PDF parsing) |
| **Frontend** | HTML5, CSS3 (`static/style.css`), Vanilla JavaScript (`index.html`, `estimate.html`) |

---

## Repository Structure

```text
carscan-ai-web/
├── main.py             # FastAPI routes, YOLOv8 inference, PDF pipeline, SSE streaming
├── cost_agents.py      # LangGraph ReAct agents (Search, Reader) and Gemini LLM chains
├── models/
│   └── best.pt         # Trained YOLOv8 vehicle damage detection weights
├── static/
│   ├── index.html      # Damage detection web interface
│   ├── estimate.html   # Multi-agent cost estimation dashboard
│   └── style.css       # Application stylesheet
├── requirements.txt    # Python dependencies
└── README.md
```

---

## Local Development

### Prerequisites

- Python 3.9+
- **Google Gemini API key** (`GOOGLE_API_KEY`)
- **Tavily API key** (`TAVILY_API_KEY`)

### 1. Clone and Create Environment

```bash
git clone https://github.com/PradeepSomannavar/carscan-ai-web.git
cd carscan-ai-web

python -m venv .venv
.\.venv\Scripts\activate      # Windows
# source .venv/bin/activate   # macOS / Linux

pip install -r requirements.txt
```

### 2. Configure Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### 3. Start the Application

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

- Damage Scanner UI: `http://localhost:8000/`
- Cost Estimation Dashboard: `http://localhost:8000/estimate`
- OpenAPI / Swagger Docs: `http://localhost:8000/docs`

---

## API Contract

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Serves the Damage Detection web UI (`static/index.html`) |
| `GET` | `/estimate` | Serves the Cost Estimation dashboard (`static/estimate.html`) |
| `POST` | `/detect` | Runs YOLOv8 inference on uploaded vehicle images and returns detections + severity |
| `POST` | `/generate-report` | Generates and returns a ReportLab A4 damage PDF |
| `POST` | `/estimate-cost` | Accepts one or more damage PDFs and starts an asynchronous multi-agent estimation job |
| `GET` | `/estimate-stream/{task_id}` | Streams live agent execution events via Server-Sent Events (SSE) |
| `POST` | `/download-cost-report/{task_id}` | Exports the completed repair cost breakdown as a downloadable PDF |

---

## Operational Notes

- **Async Pipeline Execution:** Multi-agent cost estimation runs off the FastAPI event loop via `ThreadPoolExecutor` so SSE streaming and concurrent detection requests remain non-blocking.
- **State Scope:** Active estimation task state is maintained in memory for single-instance web deployments. For horizontal scaling or durable job history, back task state with Redis or a database.
- **API Rate Limits:** Cost estimation latency depends on upstream Gemini LLM and Tavily web search response times.

---

## Author

**Pradeep Somannavar** — [GitHub](https://github.com/PradeepSomannavar)
