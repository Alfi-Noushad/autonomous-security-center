# Autonomous Security Operations Center (ASOC)

**Real-Time Log Stream Ingestion, Vector Anomaly Detection & Asynchronous Threat Intelligence Platform**

---

## Description

Autonomous Security Operations Center (ASOC) is an enterprise-grade, asynchronous security operations pipeline built using **Python, FastAPI, ChromaDB, SQLite, and Streamlit**.

The system ingests security event streams through a FastAPI gateway, buffers requests to prevent overload, performs vector similarity searches against threat intelligence patterns using ChromaDB, and displays real-time analytics through a Streamlit dashboard.

The asynchronous architecture ensures high throughput, scalability, and resilience under heavy workloads.

---

## System Architecture

```
Security Client
      |
      | HTTP POST (/evaluate-risk)
      v
FastAPI Gatekeeper
      |
      | Queue Buffer
      v
JSON/In-Memory Stream Queue
      |
      | Background Worker
      v
Threat Evaluation Engine
      |
      | Vector Similarity Search
      v
ChromaDB Vector Store
      |
      | Store Results
      v
SQLite Security Archive
      |
      | Read Analytics
      v
Streamlit Dashboard
```

---

## Features

- High-throughput asynchronous log ingestion
- Background worker processing
- Sliding-window rate limiting (max **5 requests / 10 seconds** per client IP)
- Queue backpressure protection (returns **HTTP 503** when overloaded)
- Vector-based threat detection using ChromaDB
- Threat similarity scoring
- SQLite audit logging
- Interactive Streamlit dashboard
- Docker and Docker Compose support

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python, FastAPI, Uvicorn, Pydantic |
| **Threat Intelligence** | ChromaDB |
| **Storage** | SQLite3, JSON Queue, Pandas |
| **Frontend** | Streamlit, Plotly |
| **Containerization** | Docker, Docker Compose |

---

## Project Structure

```
project/
│
├── main.py
├── worker.py
├── frontend/
│   └── app.py
├── database/
├── queue/
├── chroma_db/
├── requirements.txt
├── docker-compose.yml
├── Dockerfile
└── README.md
```

---

## Getting Started

### Run Using Docker

```bash
# Clone the repository
git clone https://github.com/your-username/asoc-security-pipeline.git

# Move into the project
cd asoc-security-pipeline

# Build and start services
docker-compose up --build
```

**Application URLs**

| Service | URL |
|---|---|
| FastAPI Documentation | http://localhost:8000/docs |
| Streamlit Dashboard | http://localhost:8501 |

### Run Locally

```bash
# Create virtual environment
python -m venv venv

# Activate (Linux / macOS)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start worker
python worker.py

# Start API
python main.py

# Start dashboard
streamlit run frontend/app.py
```

---

## Test the API

**Endpoint:** `POST http://127.0.0.1:8000/evaluate-risk`

**Sample JSON**

```json
{
    "ip_address": "192.168.1.105",
    "log_message": "SELECT * FROM users WHERE username='admin' OR 1=1 --"
}
```

**Example curl**

```bash
curl -X POST http://127.0.0.1:8000/evaluate-risk \
-H "Content-Type: application/json" \
-d '{
"ip_address":"192.168.1.105",
"log_message":"SELECT * FROM users WHERE username='\''admin'\'' OR 1=1 --"
}'
```

**Expected Response**

```json
{
    "status": "Accepted",
    "message": "Security log stream successfully pushed into secure in-memory queue. Processing asynchronously.",
    "ingested_ip": "192.168.1.105"
}
```

---

## Future Enhancements

- [ ] JWT Authentication
- [ ] Kafka Event Streaming
- [ ] Redis Queue
- [ ] Elasticsearch Integration
- [ ] Kubernetes Deployment
- [ ] Prometheus Monitoring
- [ ] Grafana Dashboards
- [ ] Email & Slack Alerting
- [ ] Machine Learning Threat Classification

---

## Author

Developed as a Security Operations Center (SOC) simulation project using asynchronous architecture, vector databases, and real-time threat analytics.
