# CarScan AI — Web Application

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vision-YOLOv8-00D4AA?style=flat-square"/>
  <img src="https://img.shields.io/badge/Agents-LangChain%20%2B%20LangGraph-1C3C3C?style=flat-square"/>
  <img src="https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white"/>
</p>

**CarScan AI (Web)** is a full-stack web application that combines **YOLOv8 computer vision** for automated vehicle damage detection with a **LangChain / LangGraph multi-agent pipeline** for real-time repair cost estimation. Built to streamline the insurance adjustment workflow from photo upload to downloadable PDF repair estimates.

> Looking for the cross-platform mobile version? See [`carscan-ai-mobile`](https://github.com/PradeepSomannavar/carscan-ai-mobile).

---

## Key Features

- **Automated Damage Detection (YOLOv8):** Upload vehicle photos to instantly detect damaged components with bounding boxes and confidence annotations.
- **Multi-Agent Cost Estimation (LangChain + LangGraph):** Orchestrates specialized AI agents powered by Google Gemini and Tavily web search to research real-time parts pricing and regional labor rates.
- **Unified Web Dashboard:** Responsive browser interface (`static/index.html` & `static/estimate.html`) covering the full workflow from damage scanning to cost breakdown.
- **PDF Report Export:** Generate and download structured repair estimation reports directly from the web UI.

---

## Workflow Architecture

```text
User Uploads Vehicle Image (Web UI)
        │
        ▼
FastAPI Backend (main.py)
        │
        ├──► YOLOv8 Model (models/) ──► Annotated Damage Detection & Bounding Boxes
        │
        └──► LangGraph Multi-Agent Pipeline (cost_agents.py)
                 ├── Google Gemini LLM Reasoning
                 ├── Tavily Live Parts & Labor Search
                 └── Structured Repair Cost Estimate & PDF Report
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, FastAPI, Uvicorn |
| **Computer Vision** | YOLOv8 (Ultralytics), OpenCV |
| **AI Agent Orchestration** | LangChain, LangGraph |
| **LLM & Search** | Google Gemini API, Tavily Search API |
| **Frontend** | HTML5, CSS3 (Tailwind-inspired styling), Vanilla JavaScript |

---

## Project Structure

```text
carscan-ai-web/
├── main.py             # FastAPI server serving API endpoints and static frontend
├── cost_agents.py      # LangChain agents and LangGraph state workflow for cost estimation
├── models/             # Trained YOLOv8 weights for vehicle damage detection
├── static/             # Web UI (index.html, estimate.html, styles, scripts)
├── requirements.txt    # Python dependencies
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.9+
- A **Google Gemini API key** (for LLM-powered estimation agents)
- A **Tavily API key** (for real-time web search of replacement part prices)

### 1. Clone the Repository

```bash
git clone https://github.com/PradeepSomannavar/carscan-ai-web.git
cd carscan-ai-web
```

### 2. Create and Activate a Virtual Environment

```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# macOS / Linux
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY="your_google_gemini_api_key"
TAVILY_API_KEY="your_tavily_api_key"
```

### 5. Run the Application

```bash
python main.py
```

Or run directly with Uvicorn:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Open your browser at **[http://localhost:8000](http://localhost:8000)**.

---

## Usage

1. **Damage Detection:** Open the Damage Detection page and upload a vehicle photo to inspect YOLOv8 bounding boxes highlighting damaged areas.
2. **Cost Estimation:** Continue to the Estimation Dashboard, confirm detected damages, enter the vehicle make/model and location, and trigger the multi-agent estimator.
3. **Report Review & Export:** Review the itemized parts and labor breakdown and export the report as a PDF.

---

## Author

**Pradeep Somannavar**  
[GitHub](https://github.com/PradeepSomannavar) · [carscan-ai-web](https://github.com/PradeepSomannavar/carscan-ai-web)
