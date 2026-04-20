# System Component Architecture

Complete overview of all components and their interactions.

## System Architecture Diagram

```mermaid
graph TB
    subgraph "CLIENT LAYER"
        Web["🌐 Web Browser"]
        Mobile["📱 Mobile App"]
        Desktop["🖥️ Desktop Client"]
        CLI["⌨️ CLI Tool"]
    end
    
    subgraph "API LAYER"
        Gateway["🚪 API Gateway<br/>Port 8080"]
        Router["🔀 Request Router<br/>@app.post('/diagnosis')"]
        Validator["✓ Input Validator<br/>Pydantic"]
    end
    
    subgraph "BUSINESS LOGIC LAYER"
        Orchestrator["🎯 Orchestrator<br/>Coordinate Components"]
        Extractor["🔍 Symptom Extractor<br/>Regex Pattern Matching"]
        Diagnoser["🤖 Diagnosis Engine<br/>GPT-4 API"]
        Fetcher["📚 PubMed Fetcher<br/>Article Search"]
        Summarizer["✍️ Summarizer<br/>Text Compression"]
    end
    
    subgraph "SAFETY & VALIDATION LAYER"
        SafetyGuard["🛡️ Safety Guard<br/>6-Layer Validation"]
        ToxicCheck["🚫 Toxic Content<br/>Detection"]
        InjectionCheck["🔐 Injection<br/>Prevention"]
        DataLeakCheck["🔒 Data Leakage<br/>Prevention"]
        HallucinationCheck["🧠 Hallucination<br/>Detection"]
        SchemaCheck["📋 Schema<br/>Validation"]
        SQLCheck["🗄️ SQL/Code<br/>Injection Check"]
    end
    
    subgraph "EXTERNAL APIs"
        OpenAI["🧠 OpenAI GPT-4<br/>AI/LLM Service"]
        PubMed["📰 PubMed API<br/>Medical Research"]
    end
    
    subgraph "DATA MODELS"
        InputModel["📥 SymptomInput<br/>Pydantic Model"]
        ResponseModel["📤 DiagnosisResponse<br/>Pydantic Model"]
        DiagnosisInfo["📊 DiagnosisInfo<br/>Structured Data"]
    end
    
    subgraph "PERSISTENCE & MONITORING"
        Logger["📝 Logging System<br/>Request/Response Logs"]
        Monitor["📊 Monitoring<br/>Metrics & Health"]
    end
    
    %% Client to API
    Web --> Gateway
    Mobile --> Gateway
    Desktop --> Gateway
    CLI --> Gateway
    
    %% API Layer flow
    Gateway --> Router
    Router --> Validator
    Validator --> Orchestrator
    
    %% Orchestrator to Business Logic
    Orchestrator --> Extractor
    Orchestrator --> Diagnoser
    Orchestrator --> Fetcher
    Orchestrator --> Summarizer
    
    %% Components to Safety
    Extractor --> SafetyGuard
    Diagnoser --> SafetyGuard
    Fetcher --> SafetyGuard
    Summarizer --> SafetyGuard
    
    %% Safety Layer Details
    SafetyGuard --> ToxicCheck
    SafetyGuard --> InjectionCheck
    SafetyGuard --> SQLCheck
    SafetyGuard --> DataLeakCheck
    SafetyGuard --> HallucinationCheck
    SafetyGuard --> SchemaCheck
    
    %% External APIs
    Diagnoser --> OpenAI
    Summarizer --> OpenAI
    Fetcher --> PubMed
    
    %% Data Models
    Router --> InputModel
    Orchestrator --> ResponseModel
    ResponseModel --> DiagnosisInfo
    
    %% Monitoring
    Orchestrator --> Logger
    SafetyGuard --> Logger
    Orchestrator --> Monitor
    
    %% Styling
    classDef client fill:#e3f2fd,stroke:#1976d2
    classDef api fill:#fff3e0,stroke:#f57c00
    classDef logic fill:#f3e5f5,stroke:#7b1fa2
    classDef safety fill:#fff3cd,stroke:#ff6b6b
    classDef external fill:#e8f5e9,stroke:#388e3c
    classDef data fill:#f0f4c3,stroke:#558b2f
    classDef monitoring fill:#fce4ec,stroke:#c2185b
    
    class Web,Mobile,Desktop,CLI client
    class Gateway,Router,Validator api
    class Orchestrator,Extractor,Diagnoser,Fetcher,Summarizer logic
    class SafetyGuard,ToxicCheck,InjectionCheck,SQLCheck,DataLeakCheck,HallucinationCheck,SchemaCheck safety
    class OpenAI,PubMed external
    class InputModel,ResponseModel,DiagnosisInfo data
    class Logger,Monitor monitoring
```

## Component Descriptions

### CLIENT LAYER

| Component | Type | Purpose | Example |
|-----------|------|---------|---------|
| **Web Browser** | Frontend | User-facing web application | React/Vue app at localhost:3000 |
| **Mobile App** | Frontend | Native mobile application | iOS/Android app |
| **Desktop Client** | Frontend | Standalone application | Electron app |
| **CLI Tool** | Command Line | Terminal-based interface | Python script execution |

### API LAYER

| Component | Purpose | Technology |
|-----------|---------|-----------|
| **API Gateway** | HTTP request handling | FastAPI + Uvicorn |
| **Request Router** | Route to appropriate handler | FastAPI @app.post() |
| **Input Validator** | Schema validation | Pydantic BaseModel |

### BUSINESS LOGIC LAYER

```python
# Component interaction order
1. Symptom Extractor
   Input:  "I have fever and headache"
   Output: ["fever", "headache"]
   
2. Diagnosis Engine
   Input:  ["fever", "headache"]
   Output: Diagnosis with confidence
   
3. PubMed Fetcher
   Input:  ["fever", "headache"]
   Output: Article content (~3000 chars)
   
4. Summarizer
   Input:  Article content
   Output: Summary (100-500 words)
   
5. Safety Guard
   Input:  All results
   Output: Validated response or error
```

### SAFETY & VALIDATION LAYER

**6-Layer Security Pipeline:**

1. **Toxic Content Detection** - Blocks harmful language
2. **Prompt Injection Prevention** - Prevents jailbreak attempts
3. **SQL/Code Injection Check** - Blocks database attacks
4. **Data Leakage Prevention** - Detects PII exposure
5. **Hallucination Detection** - Validates response quality
6. **Schema Validation** - Ensures data integrity

### EXTERNAL APIs

| Service | Purpose | Rate Limits |
|---------|---------|------------|
| **OpenAI GPT-4** | AI reasoning, summarization | 3 req/min (free), higher with paid |
| **PubMed NCBI** | Medical research articles | Generous, no auth required |

### DATA MODELS

```python
# Data flow through models

1. Request: SymptomInput
   {
     "description": "I have fever"
   }

2. Processing: Internal data structures
   symptoms = ["fever"]
   diagnosis = {
     "condition": "...",
     "confidence": 0.85,
     "description": "..."
   }

3. Response: DiagnosisResponse
   {
     "symptom": ["fever"],
     "diagnosis": {...},
     "pubmed_summary": "..."
   }
```

---

## Data Flow Diagram

```mermaid
flowchart LR
    A["Patient<br/>Input"] -->|HTTP POST| B["API<br/>Request"]
    B -->|JSON| C["Validation<br/>Pydantic"]
    C -->|Valid| D["Extract<br/>Symptoms"]
    D -->|Symptoms| E["Generate<br/>Diagnosis"]
    E -->|Condition| F["Fetch<br/>PubMed"]
    F -->|Articles| G["Summarize<br/>Text"]
    G -->|Summary| H["Safety<br/>Validation"]
    H -->|Approved| I["Format<br/>Response"]
    I -->|JSON| J["HTTP 200<br/>Response"]
    J -->|Display| K["User<br/>Display"]
    
    style A fill:#e3f2fd
    style K fill:#e3f2fd
    style C fill:#f3e5f5
    style H fill:#fff3cd
    style J fill:#e8f5e9
```

---

## Component Interaction Matrix

```
              │ Extractor │ Diagnoser │ Fetcher │ Summarizer │ Safety
──────────────┼───────────┼───────────┼─────────┼────────────┼────────
API           │     ✓     │           │         │            │
Extractor     │           │     ✓     │    ✓    │            │
Diagnoser     │           │           │         │            │  ✓
Fetcher       │           │           │         │     ✓      │  ✓
Summarizer    │           │           │         │            │  ✓
Safety        │           │           │         │            │

Legend:
✓ = Direct interaction
(blank) = No direct interaction
```

---

## Technology Stack

```
┌─────────────────────────────────────────────────────────┐
│                   TECHNOLOGIES                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  WEB FRAMEWORK:     FastAPI 0.121+                     │
│  Server:            Uvicorn 0.38+                      │
│  Data Validation:   Pydantic 2.0+                      │
│  HTTP Client:       Requests 2.32+                     │
│  Web Scraping:      BeautifulSoup4 4.14+              │
│  XML Parsing:       lxml 6.0+                          │
│  Environment:       python-dotenv 1.2+                │
│                                                         │
│  AI/ML APIs:                                           │
│    - OpenAI (GPT-4)                                    │
│    - Guardrails-AI (Safety)                            │
│    - PubMed NCBI                                       │
│                                                         │
│  TESTING:          pytest                              │
│  CODE STYLE:       Black, Flake8                       │
│  TYPE CHECKING:    mypy                                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Deployment Architecture

### Development

```
Local Machine
├─ Python 3.13
├─ FastAPI Dev Server (port 8080)
├─ .env file (local API keys)
└─ SQLite database (optional)
```

### Production

```
Cloud Provider (AWS/GCP/Azure)
├─ Load Balancer (HTTPS)
├─ FastAPI Instances (Docker)
│  ├─ Instance 1
│  ├─ Instance 2
│  └─ Instance N
├─ Redis Cache
├─ PostgreSQL Database
├─ Secrets Manager
└─ Monitoring (Prometheus/Grafana)
```

### Docker Deployment

```dockerfile
FROM python:3.13-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

EXPOSE 8080
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8080"]
```

---

## Scaling Considerations

### Horizontal Scaling

```
        Load Balancer (Port 80/443)
                  │
        ┌─────────┼─────────┐
        │         │         │
       App1     App2       AppN
        │         │         │
        └─────────┼─────────┘
                  │
              Cache (Redis)
                  │
              Database (PostgreSQL)
```

### Vertical Scaling

```
Single Server Enhancement:
- Increase CPU cores
- Add more RAM
- Faster storage (SSD)
- Better network bandwidth
```

### API Rate Limiting

```python
@app.post("/diagnosis")
@limiter.limit("10/minute")
def diagnosis(request: Request, data: SymptomInput):
    """Limit to 10 requests per minute per IP"""
    return process_diagnosis(data)
```

---

## Monitoring & Observability

### Key Metrics

```
Request Metrics:
- Request count (per minute)
- Response time (p50, p95, p99)
- Error rate by status code
- Request size distribution

System Metrics:
- CPU usage
- Memory usage
- Disk I/O
- Network throughput

Business Metrics:
- Diagnosis accuracy
- User satisfaction
- API usage by endpoint
- Most common symptoms
```

### Logging Strategy

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('app.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

# Log levels
logger.debug("Development info")
logger.info("Normal operation")
logger.warning("Potential issue")
logger.error("Error occurred")
logger.critical("Critical issue")
```

---

## Security Architecture

```
┌─────────────────────────────────────────────┐
│            Input Validation                 │
│   - JSON parsing                           │
│   - Pydantic schema                        │
│   - Type checking                          │
└────────────┬────────────────────────────────┘
             │
┌────────────▼────────────────────────────────┐
│         Business Logic                      │
│   - Symptom extraction                     │
│   - Diagnosis generation                   │
│   - PubMed fetching                        │
│   - Content summarization                  │
└────────────┬────────────────────────────────┘
             │
┌────────────▼────────────────────────────────┐
│       Safety Validation (6-Layer)           │
│   - Toxic content detection                │
│   - Prompt injection prevention            │
│   - SQL/Code injection detection           │
│   - Data leakage prevention                │
│   - Hallucination detection                │
│   - Schema validation                      │
└────────────┬────────────────────────────────┘
             │
┌────────────▼────────────────────────────────┐
│       Output Serialization                  │
│   - JSON encoding                          │
│   - HTTPS encryption (production)          │
│   - Response logging                       │
└─────────────────────────────────────────────┘
```

---

## Error Handling Flow

```mermaid
flowchart TD
    A["Request"] --> B{Valid?}
    B -->|No| C["Return 400/422"]
    B -->|Yes| D["Process"]
    D --> E{Success?}
    E -->|No| F["Log Error"]
    F --> G["Return 500"]
    E -->|Yes| H["Validate Safety"]
    H --> I{Safe?}
    I -->|No| J["Log Security"]
    J --> K["Return 400"]
    I -->|Yes| L["Return 200"]
    
    style C fill:#ffebee
    style G fill:#ffebee
    style K fill:#ffebee
    style L fill:#e8f5e9
```

---

## Performance Optimization Strategies

### Caching

```python
from functools import lru_cache
import redis

# Local cache
@lru_cache(maxsize=100)
def cached_diagnosis(symptoms_tuple):
    return generate_diagnosis(list(symptoms_tuple))

# Distributed cache (Redis)
redis_client = redis.Redis(host='localhost')
cached = redis_client.get('fever_headache_diagnosis')
```

### Async Processing

```python
import asyncio

async def process_async(data):
    # Run parallel operations
    symptoms, diagnosis, pubmed = await asyncio.gather(
        extract_symptoms_async(data),
        generate_diagnosis_async(data),
        fetch_pubmed_async(data)
    )
    return combine_results(symptoms, diagnosis, pubmed)
```

### Database Indexing

```sql
CREATE INDEX idx_symptoms ON diagnoses(symptoms);
CREATE INDEX idx_timestamp ON diagnoses(created_at);
CREATE INDEX idx_user ON diagnoses(user_id);
```

---

## Dependency Map

```
FastAPI
├── Starlette
├── Pydantic
└── Uvicorn

Guardrails-AI
├── Pydantic
├── OpenAI
└── Regex

Requests
├── urllib3
├── certifi
└── charset-normalizer

BeautifulSoup4
└── lxml
```

---

## Future Architecture Enhancements

1. **Microservices**
   - Separate services for each component
   - Independent scaling
   - Technology flexibility

2. **Event-Driven**
   - Message queues (RabbitMQ, Kafka)
   - Asynchronous processing
   - Real-time updates

3. **Machine Learning**
   - Custom diagnosis model
   - User feedback learning
   - Accuracy improvement

4. **Real-time Features**
   - WebSocket support
   - Live streaming responses
   - Collaborative features

---

**For detailed flows, see:**
- [diagnosis_flow.md](diagnosis_flow.md)
- [api_flow.md](api_flow.md)
- [safety_validation_flow.md](safety_validation_flow.md)

---

**Architecture is the foundation! 🏗️**
