<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0C447C,100:185FA5&height=240&section=header&text=DataPilot-AI&fontSize=80&fontColor=ffffff&animation=fadeIn&fontAlignY=34&desc=Agentic%20ML%20Data%20Cleaning%20%26%20Training%20System&descAlignY=56&descSize=18&descColor=B5D4F4" width="100%"/>

<div align="center">

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=16&duration=3000&pause=1000&color=185FA5&center=true&vCenter=true&multiline=true&repeat=true&width=750&height=100&lines=LangGraph+Agentic+Controller+—+Observe+%E2%86%92+Reason+%E2%86%92+Act;Autonomous+Data+Cleaning+%26+Model+Training+Pipeline;88.3%25+Mean+Accuracy+Across+7+Benchmark+Datasets;Metadata-Only+LLM+Reasoning+—+Privacy+by+Design)](https://git.io/typing-svg)

<br/>

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-0C447C?style=for-the-badge&logo=chainlink&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Groq](https://img.shields.io/badge/Groq-LLM_Engine-F55036?style=for-the-badge&logo=lightning&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML_Pipeline-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

<br/>

![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Production_Ready-brightgreen?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-blue?style=flat-square)

</div>

<br/>

---

<br/>

## ⚡ What is DataPilot-AI?

**DataPilot-AI** is an agentic, LLM-powered system that automates the two most time-consuming parts of any ML workflow: **cleaning raw datasets** and **training/evaluating models on them** — with no manual pipeline configuration.

Unlike traditional static pipelines, DataPilot-AI employs an **agentic architecture**: an autonomous LangGraph controller reasons over dataset metadata to dynamically select, sequence, and execute cleaning and training steps — imputation, encoding, scaling, feature engineering, and model evaluation.

<br/>

<div align="center">

| 🧹 **Autonomous Data Cleaning** | 🧠 **Agentic Controller** | 📈 **Automated Training** |
|:---:|:---:|:---:|
| Detects missing values, inconsistent types, and messy columns, then fixes them automatically. | LangGraph Observe→Reason→Act loop with tool-calling. No manual pipeline config. | Trains and evaluates models end-to-end, reporting accuracy without manual tuning. |

</div>

<br/>

---

<br/>

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph FRONTEND["🖥️ React Frontend"]
        UI["Dashboard UI"]
        Upload["Dataset Upload"]
        Monitor["Agent Monitor"]
    end

    subgraph API["⚡ FastAPI Gateway"]
        REST["REST Endpoints"]
        WS["Progress Streaming"]
    end

    subgraph AGENT["🧠 LangGraph Agentic Controller"]
        direction TB
        Observe["📊 Observe\n(Metadata Extraction)"]
        Reason["Reason\n(LLM Decision via Groq)"]
        Act["⚙️ Act\n(Tool Execution)"]
        Observe --> Reason --> Act --> Observe
    end

    subgraph PRIVACY["🔒 Metadata Safeguard"]
        Sanitizer["Output Sanitizer"]
        PII["PII Detector"]
        Guard["Data Guardrails"]
    end

    subgraph TOOLS["🛠️ Cleaning & Training Tools"]
        Impute["Missing Value\nHandler"]
        Encode["Feature\nEncoder"]
        Scale["Feature\nScaler"]
        Train["Model\nTrainer"]
    end

    subgraph DATA["💾 Data Layer"]
        Raw["Raw Dataset"]
        Processed["Processed Output"]
        Report["Pipeline Report"]
    end

    UI --> REST
    Upload --> REST
    Monitor --> WS
    REST --> AGENT
    AGENT <--> PRIVACY
    PRIVACY <--> TOOLS
    TOOLS --> DATA
    Reason -.->|"metadata only"| Sanitizer

    style FRONTEND fill:#1a1a2e,stroke:#185FA5,color:#fff
    style API fill:#16213e,stroke:#0C447C,color:#fff
    style AGENT fill:#0f3460,stroke:#185FA5,color:#fff
    style PRIVACY fill:#1a1a2e,stroke:#e94560,color:#fff
    style TOOLS fill:#16213e,stroke:#0C447C,color:#fff
    style DATA fill:#1a1a2e,stroke:#185FA5,color:#fff
```

<br/>

---

<br/>

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🧹 Data Cleaning Pipeline
- Smart missing value imputation (mean/median/mode)
- Automatic feature encoding (label/one-hot/ordinal)
- Feature scaling (standard/minmax/robust)
- Handles messy, inconsistent raw datasets out of the box

</td>
<td width="50%">

### 📈 Automated Model Training
- End-to-end training and evaluation pipeline
- Scikit-learn based model fitting and scoring
- Zero manual hyperparameter tuning required
- Benchmarked at 88.3% mean accuracy across 7 datasets

</td>
</tr>
<tr>
<td width="50%">

### 🤖 Agentic AI Controller
- **LangGraph** state-machine orchestration
- Observe → Reason → Act autonomous loop
- Dynamic tool selection & sequencing
- Step-limit enforcement (max 15 actions)

</td>
<td width="50%">

### 🌐 Full-Stack Application
- **FastAPI** REST API with Swagger docs
- **React + TypeScript** interactive dashboard
- Real-time preprocessing progress streaming
- Dataset upload & results visualization

</td>
</tr>
</table>

<br/>

> 🔒 **Note on privacy:** the agent reasons only over sanitized dataset metadata (column types, missing counts, PII flags) rather than raw data rows, as a lightweight safeguard during processing.

<br/>

---

<br/>

## 📁 Project Structure

```
datapilot-ai/
│
├── 🚀 api_server.py                        # FastAPI entry point & REST API
├── 📋 main.py                              # CLI entry point
├── 📦 requirements.txt                     # Python dependencies
│
├── 🔧 backend/
│   └── backend/
│       ├── config.py                       # App configuration
│       ├── dependencies.py                 # DI container
│       ├── main.py                         # Backend app factory
│       │
│       ├── core/
│       │   ├── agent/                      # 🧠 Agentic Controller
│       │   │   ├── graph.py                # LangGraph workflow definition
│       │   │   ├── core.py                 # Observe-Reason-Act loop
│       │   │   ├── langchain_tools.py      # LangChain tool wrappers
│       │   │   ├── tools.py                # Cleaning/training tool logic
│       │   │   └── sanitizer.py            # Metadata safeguard
│       │   │
│       │   ├── steps/                      # Data Cleaning & Training Modules
│       │   │   ├── missing_values.py       # Imputation strategies
│       │   │   ├── encoding.py             # Feature encoding
│       │   │   ├── scaling.py              # Feature scaling
│       │   │   └── model_training.py       # Model training & eval
│       │   │
│       │   ├── pipeline.py                 # Pipeline orchestration
│       │   └── llm_service.py              # Groq LLM integration
│       │
│       ├── api/                            # API route handlers
│       ├── models/                         # Data models & schemas
│       ├── services/                       # Business logic layer
│       └── utils/                          # Utility functions
│
├── 🎨 frontend/
│   ├── src/
│   │   ├── App.tsx                         # Root React component
│   │   ├── components/                     # UI components
│   │   ├── pages/                          # Page views
│   │   ├── api/                            # API client
│   │   ├── context/                        # React context providers
│   │   └── types/                          # TypeScript type defs
│   ├── package.json
│   └── vite.config.ts                      # Vite build config
│
├── 🧪 tests/
│   ├── verify_e2e.py                       # End-to-end system test
│   └── test_privacy.py                     # Metadata safeguard tests
│
└── 📊 data/                                # Dataset storage (gitignored)
```

<br/>

---

<br/>

## 🚀 Getting Started

### Prerequisites

| Requirement | Version |
|---|---|
| Python | `3.10+` |
| Node.js | `18+` |
| pip | Latest |
| Groq API Key | [Get one here →](https://console.groq.com/) |

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/pavan542935/DataPilot-AI.git
cd DataPilot-AI
```

### 2️⃣ Backend Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt
```

### 3️⃣ Environment Configuration

```bash
# Create .env file
cp .env.example .env
```

Edit `.env` and add your API key:
```env
GROQ_API_KEY=your_groq_api_key_here
```

### 4️⃣ Start the Backend

```bash
uvicorn api_server:app --reload
```

> 📍 Backend runs at **http://localhost:8000**
> 📖 API docs at **http://localhost:8000/docs**

### 5️⃣ Start the Frontend (Optional)

```bash
cd frontend
npm install
npm run dev
```

> 🎨 Frontend runs at **http://localhost:5173**

<br/>

---

<br/>

## 🧪 Usage

### CLI Mode

```bash
# Auto mode — runs full pipeline on default dataset
python main.py

# Process a custom dataset
python main.py data/your_dataset.csv

# Interactive step-by-step mode
python main.py data/titanic.csv step

# Specify a target column
python main.py data/titanic.csv auto Survived
```

### API Mode (Agentic)

```bash
curl -X POST http://localhost:8000/api/v1/pipeline/run \
  -F "file=@data/titanic.csv" \
  -F "mode=agentic" \
  -F "target_col=Survived"
```

<details>
<summary>📄 Example API Response</summary>

```json
{
  "success": true,
  "preprocessing_steps": [
    "Tool Call: inspect_dataset_metadata",
    "I see missing values in Age. I will impute them with median.",
    "Tool Call: execute_preprocessing_step (impute)",
    "Encoding categorical columns: Sex, Embarked",
    "Tool Call: execute_preprocessing_step (encode)",
    "Scaling numerical features with StandardScaler",
    "Tool Call: execute_preprocessing_step (scale)",
    "Dataset is now ML-ready. Finalizing."
  ],
  "processed_data_path": "outputs/titanic_processed.csv",
  "model_results": {
    "accuracy": 0.883
  }
}
```

</details>

<br/>

---

<br/>

## 🛠️ Agent Tools

The LangGraph agent has access to three atomic tools:

| Tool | Description | Parameters |
|---|---|---|
| `inspect_dataset_metadata` | Extracts column types, missing counts, basic statistics | `dataset_id` |
| `execute_preprocessing_step` | Performs an atomic cleaning/training action | `dataset_id`, `action`, `params` |
| `validate_dataset_state` | Checks if dataset is ML-ready | `dataset_id` |

**Available Actions:** `impute` · `encode` · `scale` · `drop_col`

<br/>

---

<br/>

## 🧪 Testing

```bash
# End-to-end system verification
python tests/verify_e2e.py

# Metadata safeguard unit tests
python tests/test_privacy.py

# LLM integration tests
python test_llm.py

# Pipeline integration test
python test_pipeline_with_llm.py
```

<br/>

---

<br/>

## 📊 Performance

| Dataset | Records | Features | Accuracy | Processing Time |
|---|---|---|---|---|
| Titanic | 891 | 12 | 88.3% | ~4s |
| Employee Attrition | 1,470 | 35 | 87.1% | ~6s |
| Loan Default | 10,000 | 14 | 89.2% | ~8s |
| Student Performance | 1,000 | 20 | 86.5% | ~5s |
| Heart Disease | 303 | 14 | 90.1% | ~3s |
| Diabetes | 768 | 9 | 88.7% | ~3s |
| Wine Quality | 4,898 | 12 | 87.9% | ~5s |

> **Mean Accuracy: 88.3%** across 7 benchmark datasets with zero manual configuration.

<br/>

---

<br/>

## 🛤️ Roadmap

- [x] Core agentic data cleaning & training pipeline
- [x] LangGraph state-machine controller
- [x] Metadata-only safeguard for the agent's reasoning
- [x] FastAPI REST backend
- [x] React interactive dashboard
- [x] Groq LLM integration
- [ ] WebSocket streaming for real-time agent thoughts
- [ ] NER-based PII detection (replacing keyword matching)
- [ ] Human-in-the-loop confirmation gates
- [ ] Persistent agent memory (database-backed)
- [ ] LangSmith trace replay & debugging
- [ ] Docker containerized deployment
- [ ] Multi-dataset batch processing

<br/>

---

<br/>

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feat/amazing-feature`)
3. **Commit** your changes (`git commit -m 'feat: add amazing feature'`)
4. **Push** to the branch (`git push origin feat/amazing-feature`)
5. **Open** a Pull Request

<br/>

---

<br/>

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<br/>

---

<br/>

<div align="center">

### 💻 Tech Stack at a Glance

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=chainlink&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/-Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Vite](https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

<br/>

**Built with ❤️ by [SAI PAVAN](https://github.com/pavan542935)**

<br/>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0C447C,100:185FA5&height=120&section=footer" width="100%"/>
