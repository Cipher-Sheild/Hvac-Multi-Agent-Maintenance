# 🏢 AI-Powered Multi-Agent IoT Monitoring and Predictive Maintenance System

[![Live System](https://img.shields.io/badge/Live%20Deployment-Render-brightgreen?style=for-the-badge&logo=render)](https://hvac-ahd.onrender.com)
[![API Health](https://img.shields.io/badge/API%20Health-Passing-success?style=for-the-badge)](https://hvac-ahd.onrender.com/api/health)
[![Tests](https://img.shields.io/badge/Pytest-159%20Passing-blue?style=for-the-badge&logo=python)](backend/tests)
[![Orchestration](https://img.shields.io/badge/Orchestrator-LangGraph-orange?style=for-the-badge)](backend/app/agents/supervisor.py)
[![Accuracy](https://img.shields.io/badge/Diagnosis%20Holdout-53%2F53%20(100%25)-purple?style=for-the-badge)](evaluation/results)

> **Building a Multi-Agent AI System (CA3)**  
> **Team AHD:** Ali Naif Mohsen Ali Al-Tam (Team Lead) · Ahmed Mohammed · Abdulelah Faisal Alolofi  
> **Live Web System:** [https://hvac-ahd.onrender.com](https://hvac-ahd.onrender.com)  
> **API Base & Docs:** [https://hvac-ahd.onrender.com/api/health](https://hvac-ahd.onrender.com/api/health)

---

## 🌟 Executive Summary

Modern commercial buildings waste 15–30% of their operational energy due to undetected HVAC faults—such as blocked air filters, slow refrigerant leaks, and stuck damper sensors. Traditional Building Management Systems (BMS) rely on static, rigid threshold alarms that generate overwhelming false alerts and fail to identify root causes.

This project delivers a **production-ready, five-agent cooperative AI system** coordinated by a central LangGraph Supervisor. Six simulated Air Handling Units (AHUs) stream physical telemetry (temperature, airflow, static pressure, power draw, occupancy) over MQTT. When an anomaly is detected, specialized agents communicate, cross-examine physical findings, calculate environmental and monetary energy waste, and draft prioritized repair tickets with human-in-the-loop validation.

---

## 📸 Live Deployment

The system is deployed live in production on Render with zero-setup browser access:
👉 **[Open Live Dashboard: https://hvac-ahd.onrender.com](https://hvac-ahd.onrender.com)**

![Live HVAC Operations Dashboard](docs/screenshots/live_dashboard.png)

*Figure 1: Production dashboard monitoring all 6 zones with real-time telemetry, simulated building clock, live power metrics, and pending maintenance ticket approvals.*

---

## 🏛️ System Architecture & Data Flow

The architecture is divided into two distinct operational layers:
1. **IoT Telemetry & Ingestion Layer:** Physics simulator generating multi-sensor telemetry, streaming via Mosquitto MQTT, and persisting into SQLite.
2. **Multi-Agent Reasoning Layer:** LangGraph orchestrator-worker cycle with bi-directional inter-agent critique, evidence gathering, and human operator approval gates.

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  PHYSICAL & IOT DATA LAYER                                      │
│                                                                                                 │
│   ┌──────────────────────────┐             MQTT (Port 1883)            ┌────────────────────┐   │
│   │  HVAC Physics Simulator │ ──────────────────────────────────────> │  Mosquitto Broker  │   │
│   │    (6 Simulated AHUs)    │   telemetry: temp, airflow, power, kW   └─────────┬──────────┘   │
│   └──────────────────────────┘                                                   │              │
│                                                                                  │              │
│   ┌──────────────────────────┐              SQL Storage                          ▼              │
│   │     SQLite Telemetry     │ <────────────────────────────────────── ┌────────────────────┐   │
│   │       Store & DB         │                                         │ Ingestion Service  │   │
│   └──────────────────────────┘                                         └─────────┬──────────┘   │
└──────────────────────────────────────────────────────────────────────────────────┼──────────────┘
                                                                                   │ Anomaly Event
                                                                                   ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   AGENTIC MULTI-AI LAYER                                        │
│                                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │                        1. Monitoring & Anomaly Detection Agent                          │   │
│   │  • Outlier Rules Check  • Rolling Z-Score (|z| ≥ 3.0)  • Isolation Forest ML Model      │   │
│   │  • Fast LLM Triage Worker (Dismisses false alarms; confirms genuine faults)             │   │
│   └──────────────────────────────────────────┬──────────────────────────────────────────────┘   │
│                                              │ Confirmed Incident Event                         │
│                                              ▼                                                  │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │                         2. Supervisor Agent (LangGraph StateGraph)                      │   │
│   │               Orchestrator-Worker with Dynamic Routing & Legal Moves Guard              │   │
│   └───┬───────────────────────────────┬───────────────────────────────┬─────────────────────┘   │
│       │                               ▲                               ▲                         │
│       │ 1. Request Root Cause         │ 2. Cross-Critique             │ 3. Draft Ticket         │
│       ▼                               │                               ▼                         │
│   ┌─────────────────────────┐         │               ┌─────────────────────────────────────┐   │
│   │   3. Diagnosis Agent    │ ────────┴─────────────> │     4. Energy Optimization Agent    │   │
│   │ • RAG Manuals & History │    Suggested Diagnosis  │ • Deterministic kWh & Cost Math     │   │
│   │ • LLM Multi-step Reason │ <────────────────────── │ • Critique Diagnosis Loop           │   │
│   │ • Fallback Rules Table  │   Contradiction Flag    │   (Refrigerant leak vs Compressor)  │   │
│   └─────────────────────────┘   (Power drops z <= -3) └──────────────────┬──────────────────┘   │
│                                                                          │                      │
│                                                                          │ Validated Diagnosis  │
│                                                                          ▼                      │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │                             5. Maintenance Decision Agent                               │   │
│   │ • Confidence Threshold Guardrail (Refuses action if confidence < 0.6)                   │   │
│   │ • Priority Scoring (Critical, High, Medium, Low) & Downtime Calculation in Code        │   │
│   │ • Structured Work-Order / Ticket Generation                                             │   │
│   └──────────────────────────────────────────┬──────────────────────────────────────────────┘   │
│                                              │ Draft Ticket Awaiting Review                     │
│                                              ▼                                                  │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    HUMAN-IN-THE-LOOP OPERATOR APPROVAL GATE                             │   │
│   │  LangGraph interrupt() pauses state execution until human operator reviews ticket.     │   │
│   │  • Operator Approves: Ticket dispatched to technician; incident resolved.               │   │
│   │  • Operator Rejects: Supervisor triggers replanning loop to investigate alternate cause.│   │
│   └─────────────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
                                               │
                                 WebSocket Live Updates & REST API
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                     OPERATIONS DASHBOARD                                        │
│         React 19 + Tailwind CSS + Recharts (Live Zone Readings, Agent Activity Trace)          │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🤖 The Five Specialized Agents

| # | Agent Name | Primary Responsibility | Decision-Making Mechanism | Owner |
|---|---|---|---|---|
| **1** | **Monitoring & Anomaly Triage** | Ingestion verification, outlier detection, and noise suppression | Statistical Z-score + Isolation Forest + LLM Triage Worker | Ali |
| **2** | **Supervisor (Orchestrator)** | Coordinates multi-agent collaboration, controls state handoffs, enforces human interrupt | LangGraph StateGraph, legal-move validator, replanning controller | Ahmed |
| **3** | **Diagnosis Agent** | Identifies physical root cause among 5 HVAC fault classes | Hybrid RAG over manuals/incident history + structured LLM reasoning + rule fallback | Ahmed |
| **4** | **Energy Optimization Agent** | Quantifies excess kWh, monetary tariff loss, and validates physical power consistency | Deterministic math in code (numbers never hallucinated) + LLM explanations + `critique_diagnosis` | **Abdulelah** |
| **5** | **Maintenance Agent** | Assesses operational urgency, estimates downtime, drafts technician work orders | Guardrail cutoff (<0.6 confidence rejected), code-based downtime estimation, structured schema | **Abdulelah** |

---

## 🔬 Agentic vs. Fixed Workflow: Why This System is Truly Agentic

Under academic and industrial standards (such as CA3 criteria), a system is only **agentic** if agents adapt dynamically rather than executing a fixed script.

1. **Inter-Agent Critique Loops:**  
   The Energy Agent doesn't blindly accept diagnoses. If the Diagnosis Agent diagnoses a `refrigerant_leak` but the physical power collapsed (`z <= -3`), the Energy Agent rejects the diagnosis, citing thermodynamic rules (a leak causes compressor overwork; a drop indicates compressor electrical failure), forcing the Supervisor to request a revision.
2. **Evidence Gathering on Ambiguity:**  
   If the Maintenance Agent encounters low confidence (< 0.60), it refuses to draft a premature ticket and requests the Supervisor to instruct Diagnosis to gather peer-unit sensor readings.
3. **Adaptive Human-in-the-Loop Replanning:**  
   Using LangGraph's `interrupt()` and checkpoint persistence in SQLite, the system pauses execution. If an operator rejects a drafted ticket, the Supervisor automatically increments replan counters, clears stale estimates, and re-queries the system with operator feedback.
4. **Three Execution Providers:**  
   Every agent supports seamless switching between **Cloud OpenAI (GPT-4o-mini)**, **Local Ollama (Llama 3 / Mistral)**, and **Deterministic Rules Fallback**, allowing full functionality without internet or API keys.

---

## 📁 Repository Structure

```
hvac-multi-agent/
├── backend/
│   ├── app/
│   │   ├── agents/               # Specialist AI Agents
│   │   │   ├── supervisor.py     # LangGraph StateGraph, legal moves, replanning
│   │   │   ├── diagnosis.py      # RAG search + LLM diagnosis reasoning
│   │   │   ├── energy.py         # Energy math, kWh waste, critique_diagnosis [Abdulelah]
│   │   │   ├── maintenance.py    # Priority, downtime, confidence guardrail [Abdulelah]
│   │   │   └── schemas.py        # Pydantic structured output models
│   │   ├── api/                  # Production API & Background Runtime [Abdulelah]
│   │   │   ├── main.py           # FastAPI app, endpoints, WebSocket hub
│   │   │   └── runtime.py        # Background task queue, state management
│   │   ├── detection/            # Ingestion & Anomaly Detection [Ali]
│   │   │   ├── anomaly_agent.py  # Isolation Forest + Z-Score detector
│   │   │   ├── monitoring.py     # Hard threshold monitoring rules
│   │   │   └── triage.py         # LLM triage noise dismissal
│   │   ├── knowledge/            # Retrieval Augmented Generation (RAG) files
│   │   │   ├── manuals/          # AHU manufacturer manuals (30+ docs)
│   │   │   ├── incidents/        # Historical repair logs
│   │   │   └── search.py         # BM25 ranker for retrieval
│   │   ├── ingestion/            # MQTT subscriber & SQLite store
│   │   ├── llm/                  # Unified LLM provider (OpenAI, Ollama, Rules)
│   │   └── serve.py              # Single-process production host (Render/Docker)
│   ├── tests/                    # 159 Automated Pytest suites
│   └── requirements.txt          # Python dependencies
├── dashboard/                    # React 19 Frontend (Vite, Tailwind, Recharts)
│   ├── src/
│   │   ├── pages/                # Overview, Incidents, Tickets, Simulator, Energy
│   │   └── lib/                  # WebSocket & REST API client
│   └── package.json
├── simulator/                    # Thermodynamic HVAC Simulator [Ali]
│   ├── main.py                   # Simulator loop & MQTT publisher
│   ├── generate_dataset.py       # Physics telemetry generator
│   └── scenarios/                # Scripted multi-fault scenarios
├── evaluation/                   # Model Evaluation & Benchmarking [Abdulelah & Ali]
│   ├── evaluate_diagnosis.py     # Benchmark rules vs Ollama vs OpenAI [Abdulelah]
│   ├── evaluate_detection.py     # Detection metrics (ROC, latency, false alarms)
│   └── capture_traces.py         # Execution trace logger
├── deploy/                       # Cloud Deployment Configurations
│   ├── render/                   # Render Dockerfile & configs
│   └── docker-compose.yml        # Docker Compose configuration
├── docs/
│   ├── screenshots/              # UI & Architecture images
│   └── traces/                   # Live captured agent execution logs
├── render.yaml                   # Infrastructure-as-code for Render
└── README.md
```

---

## ⚡ Quick Start: Running Locally

You can run the full multi-agent application on your local laptop in four simple steps.

### Prerequisites
* **Python 3.11+** installed
* **Node.js 20+** installed
* **Docker** installed (used for the local Mosquitto MQTT broker)

---

### Step 1: Environment Setup & Dependencies

Open PowerShell in the root directory `E:\HAVC-Flexi-Project\hvac-multi-agent`:

```powershell
# 1. Create and activate Python virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# 2. Install backend and simulator packages
pip install -r backend\requirements.txt -r simulator\requirements.txt

# 3. Train the anomaly detector baseline (~20 seconds)
cd backend
python -m app.detection.train
cd ..

# 4. Install dashboard dependencies
cd dashboard
npm install
Set-Content -Path .env.local -Value "VITE_API_URL=http://localhost:8000"
cd ..
```

---

### Step 2: Start the System (4 Terminals)

Open four PowerShell windows with `venv` activated:

#### Terminal 1: Mosquitto MQTT Broker (via Docker)
```powershell
docker run --rm -d --name mosquitto -p 1883:1883 eclipse-mosquitto:2
```

#### Terminal 2: Multi-Agent FastAPI Backend
```powershell
cd backend
..\venv\Scripts\Activate.ps1
uvicorn app.api.main:app --port 8000 --host 0.0.0.0 --reload
```
*The API will start at `http://localhost:8000` and connect to the MQTT broker.*

#### Terminal 3: HVAC Telemetry Simulator
```powershell
cd simulator
..\venv\Scripts\Activate.ps1
python main.py --start 09:30
```
*Simulates 6 AHU units and streams telemetry every 5 seconds.*

#### Terminal 4: React Dashboard
```powershell
cd dashboard
npm run dev
```
*Open **`http://localhost:5173`** in your browser. The top bar will display **Live**.*

---

## 🎮 Interactive Simulator Commands

You can trigger faults directly from the **Simulator** tab on the web dashboard or by typing commands into Terminal 3:

| Command | Physical Impact | Target Diagnosis |
|---|---|---|
| `inject AHU-4 filter_blockage` | Airflow drops by 40%; compressor power rises | `filter_blockage` |
| `inject AHU-1 compressor_failure` | Cooling stops immediately; zone temp climbs +3°C | `compressor_failure` |
| `inject AHU-5 refrigerant_leak 90` | Slow capacity loss over 90 min; compressor power spikes | `refrigerant_leak` |
| `inject AHU-3 sensor_stuck` | Temperature sensor reading freezes at current value | `sensor_stuck` |
| `inject AHU-2 after_hours_waste` | Full fan speed and power draw during unoccupied hours | `after_hours_waste` |
| `reset all` | Clears all injected faults across all 6 units | Normal cooling |
| `speed 2` | Accelerates simulation: 1 reading every 2 seconds | Accelerated time |

---

## 📊 Verification & Automated Tests

The codebase includes an exhaustive test suite checking physical conservation laws, API contract integrity, agent schemas, and critique loops:

```powershell
# Run the complete test suite (159 tests passing)
pytest backend/tests -q
```

### Key Benchmark Results (Holdout Set)
* **Diagnosis Accuracy:** **53 / 53 (100%)** correct diagnoses on unseen holdout faults (`evaluate_diagnosis.py`).
* **Detection Rate:** **50 / 50 (100%)** of true faults detected within a median time of 8 minutes.
* **Energy Estimate Precision:** Computed deterministically via Python formulas; LLM hallucinations strictly prevented by Pydantic model copy guards.

---

## 👥 Contributors & Work Distribution

* **Ali Naif Mohsen Ali Al-Tam (`alialtam`):** Physical HVAC Simulator, MQTT Ingestion Pipeline, Monitoring Agent, Isolation Forest Detector, Cloud Deployment (Render & Azure), React Dashboard.
* **Ahmed Mohammed (`ahmed27dev`):** LangGraph Supervisor Orchestrator, LLM Integration Layer, Diagnosis Agent, BM25 Knowledge Retrieval, Execution Trace Capture.
* **Abdulelah Faisal Alolofi (`Cipher-Sheild`):** Energy Optimization Agent (Formulas, Tariff Costing, `critique_diagnosis` loop), Maintenance Agent (Priority rules, Downtime calculations, Confidence thresholding, Ticket drafting), Asynchronous API Runtime & Background Queue (`app/api/`), Diagnosis Benchmarking Evaluation (`evaluate_diagnosis.py`).

---

## 📜 Academic Integrity & License

This project was built for **CA3: Building a Multi-Agent AI System**. All agent behaviors, coordination patterns, code, and execution traces are genuine implementations backed by automated tests and git-versioned development history.
