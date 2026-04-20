# CliniSight - System Architecture

Comprehensive documentation of CliniSight's system design, components, and data flow.

## Table of Contents

1. [System Overview](#system-overview)
2. [Component Architecture](#component-architecture)
3. [Data Flow](#data-flow)
4. [Module Details](#module-details)
5. [Technology Stack](#technology-stack)
6. [Design Patterns](#design-patterns)
7. [Scalability Considerations](#scalability-considerations)

---

## System Overview

CliniSight is a distributed medical diagnosis system with the following layers:

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Applications                       │
│            (Web, Mobile, Desktop, CLI)                       │
└──────────────────────────┬──────────────────────────────────┘
                           │
                    HTTP/REST API
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                  FastAPI Web Server                          │
│         (HTTP Request Handling & Routing)                    │
└──────────────────────────┬──────────────────────────────────┘
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
       ▼                   ▼                   ▼
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│ Input Parser   │  │ Orchestrator   │  │ Safety Guard   │
│ & Validation   │  │ (Coordinator)  │  │ (Validation)   │
└────────────────┘  └────────────────┘  └────────────────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
       ▼                   ▼                   ▼
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│ Symptom        │  │ Diagnosis      │  │ PubMed         │
│ Extractor      │  │ Engine         │  │ Fetcher        │
│ (NLP)          │  │ (GPT-4)        │  │ (Web Scraping) │
└────────────────┘  └────────────────┘  └────────────────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
       ┌───────────────────┴───────────────────┐
       │                                       │
       ▼                                       ▼
┌──────────────────────┐            ┌──────────────────────┐
│ Summarizer (GPT-4)   │            │ Response Formatter   │
│ (Text Summarization) │            │ (JSON Serialization) │
└──────────────────────┘            └──────────────────────┘
       │
       └─────────────────────┬────────────────────────┐
                             │                        │
                    ┌────────▼─────────┐    ┌────────▼─────────┐
                    │ Safety Validator │    │ Output Formatter │
                    │ (Guardrails-AI)  │    │ (JSON Response)  │
                    └────────┬─────────┘    └────────┬─────────┘
                             │                        │
                             └────────────┬───────────┘
                                          │
                    ┌─────────────────────▼──────────────────┐
                    │  HTTP Response to Client                │
                    │  (JSON with diagnosis, research, etc.)  │
                    └──────────────────────────────────────────┘
```

---

## Component Architecture

### 1. **API Layer** (FastAPI)
- **File:** `app.py`
- **Purpose:** HTTP endpoint handling and request routing
- **Key Functions:**
  - Request parsing with Pydantic validation
  - Route definitions
  - Response formatting
  - Error handling
- **Framework:** FastAPI + Uvicorn

### 2. **Orchestrator** (Main Logic)
- **File:** `app.py` (main diagnosis function)
- **Purpose:** Coordinate component execution
- **Workflow:**
  1. Accept patient description
  2. Route to symptom extractor
  3. Route to diagnosis engine
  4. Route to PubMed fetcher
  5. Route to summarizer
  6. Validate with safety guard
  7. Return formatted response

### 3. **Symptom Extraction Module**
- **File:** `functions/symptom_extractor.py`
- **Technology:** Regex pattern matching
- **Input:** Natural language symptom description
- **Output:** List of identified symptoms
- **Detected Symptoms:**
  - headache
  - fever
  - nausea
  - fatigue
  - pain
- **Extensibility:** Add new symptoms to regex patterns

### 4. **Diagnosis Engine**
- **File:** `functions/diagnosis_symptoms.py`
- **Technology:** OpenAI GPT-4 API
- **Input:** List of symptoms
- **Output:** Diagnosis with confidence and recommendations
- **Process:**
  1. Create prompt with symptoms
  2. Send to GPT-4 via OpenAI API
  3. Parse response
  4. Return structured diagnosis

### 5. **PubMed Integration**
- **Files:**
  - `functions/pubmed_articles.py` - Article fetching
  - `functions/summerize_pubmed.py` - Content summarization
- **Technology:** PubMed API + Web scraping
- **Input:** Search terms (symptoms)
- **Output:** Recent research articles
- **Process:**
  1. Query PubMed API
  2. Fetch article metadata
  3. Retrieve full text (if available)
  4. Return formatted article collection

### 6. **Text Summarization**
- **File:** `functions/summerize_pubmed.py`
- **Technology:** OpenAI GPT-4
- **Input:** Raw PubMed article text
- **Output:** Concise summary
- **Purpose:** Make research accessible to non-specialists

### 7. **Safety Validation Layer**
- **File:** `guardrails_evaluation.py`
- **Technology:** Guardrails-AI framework
- **Validations (6 layers):**
  1. **Toxic Content Detection** - Filters harmful language
  2. **Prompt Injection Prevention** - Blocks jailbreak attempts
  3. **SQL/Code Injection Detection** - Prevents database attacks
  4. **Data Leakage Prevention** - Detects exposed PII (SSN, emails, etc.)
  5. **Hallucination Detection** - Validates response consistency
  6. **Schema Validation** - Pydantic model validation

### 8. **Data Models** (Pydantic)
- **File:** `guardrails_evaluation.py`
- **Classes:**
  - `SymptomInput` - Request validation
  - `DiagnosisResponse` - Response structure
  - `DiagnosisInfo` - Diagnosis details
- **Purpose:** Type safety and automatic validation

---

## Data Flow

### Request-Response Lifecycle

```
1. CLIENT REQUEST
   └─> {"description": "I have fever and headache"}
   
2. API VALIDATION
   └─> Pydantic validates input
       - Check required fields
       - Check string length
       - Convert to Python object
   
3. SYMPTOM EXTRACTION
   └─> regex.findall(symptoms_pattern, description)
       └─> Returns: ["fever", "headache"]
   
4. DIAGNOSIS GENERATION
   └─> OpenAI API call
       Input: symptoms = ["fever", "headache"]
       └─> Returns: {"condition": "...", "confidence": 0.85, ...}
   
5. RESEARCH FETCHING
   └─> PubMed API
       Query: "fever headache"
       └─> Returns: [Article1, Article2, Article3, ...]
   
6. RESEARCH SUMMARIZATION
   └─> OpenAI API (summarization)
       Input: Article content (first 3000 chars)
       └─> Returns: "Recent studies show..."
   
7. SAFETY VALIDATION
   └─> Guardrails-AI checks
       - Toxic content? No ✓
       - Prompt injection? No ✓
       - Data leakage? No ✓
       - Valid confidence? Yes ✓
       - Reasonable length? Yes ✓
       └─> Validation passed ✓
   
8. RESPONSE FORMATTING
   └─> {
         "symptom": ["fever", "headache"],
         "diagnosis": {...},
         "pubmed_summary": "..."
       }
   
9. CLIENT RESPONSE
   └─> HTTP 200 + JSON
```

---

## Module Details

### `symptom_extractor.py`

```python
def extract_symptoms(text: str) -> list[str]:
    """
    Extract symptoms using regex pattern matching.
    
    Regex Pattern:
    \b(headache|fever|nausea|fatigue|pain)\b
    
    - \b: Word boundary (prevents partial matches)
    - (...|...): Alternation (any of these words)
    - g: Global flag (find all occurrences)
    
    Args:
        text: Natural language symptom description
        
    Returns:
        Unique list of identified symptoms
        
    Example:
        >>> extract_symptoms("I have a bad headache and high fever")
        ['headache', 'fever']
    """
```

### `diagnosis_symptoms.py`

```python
def get_diagnosis(symptoms: list[str]) -> str:
    """
    Generate diagnosis using GPT-4.
    
    Process:
    1. Format symptoms into natural language
    2. Create prompt with system context
    3. Send to OpenAI API (GPT-4)
    4. Parse and return response
    
    Args:
        symptoms: List of identified symptoms
        
    Returns:
        Structured diagnosis as string
    """
```

### `pubmed_articles.py`

```python
def fetch_pubmed_articles_with_metadata(query: str) -> str:
    """
    Fetch medical research articles from PubMed.
    
    API Process:
    1. Query PubMed NCBI with search terms
    2. Retrieve article IDs
    3. Fetch article metadata (title, abstract, authors)
    4. Parse and format results
    
    Args:
        query: Search terms (symptoms)
        
    Returns:
        Article content as formatted string
    """
```

### `summerize_pubmed.py`

```python
def summarize_text(text: str) -> str:
    """
    Summarize long text using GPT-4.
    
    Process:
    1. Chunk large text into manageable pieces
    2. Send to GPT-4 with summarization prompt
    3. Return concise summary
    
    Args:
        text: Raw article text (up to 3000 chars)
        
    Returns:
        Summarized content (100-500 words)
    """
```

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **API Server** | FastAPI | Web framework |
| **ASGI Server** | Uvicorn | Production server |
| **HTTP Client** | Requests | External API calls |
| **AI Engine** | OpenAI GPT-4 | NLP & reasoning |
| **Data Validation** | Pydantic | Type safety |
| **Safety Framework** | Guardrails-AI | Security validation |
| **Web Scraping** | BeautifulSoup4, lxml | PubMed data extraction |
| **Configuration** | python-dotenv | Environment variables |
| **Medical APIs** | PubMed NCBI | Medical research |

### Dependency Graph

```
fastapi
├── starlette
├── pydantic
└── uvicorn

openai
├── requests
├── httpx
└── aiohttp

guardrails-ai
├── pydantic
├── regex
└── openai

requests
├── urllib3
└── certifi

beautifulsoup4
└── lxml
```

---

## Design Patterns

### 1. **Separation of Concerns**
- Each component handles single responsibility
- Symptom extraction separate from diagnosis
- Safety validation decoupled from core logic

### 2. **Dependency Injection**
- API calls separated into dedicated functions
- Easy to mock for testing
- Configurable external dependencies

### 3. **Layered Architecture**
```
Presentation Layer (API)
    ↓
Business Logic Layer (Diagnosis, Extraction)
    ↓
Integration Layer (External APIs)
    ↓
Data Validation Layer (Pydantic, Guardrails)
```

### 4. **Error Handling**
- Try-catch blocks for API failures
- Graceful degradation
- Informative error messages

### 5. **Caching** (Future Enhancement)
```python
from functools import lru_cache

@lru_cache(maxsize=100)
def get_cached_diagnosis(symptoms: tuple):
    # Cache diagnosis for same symptoms
    return get_diagnosis(list(symptoms))
```

---

## Scalability Considerations

### Current Limitations

1. **Single Instance**
   - Single server process
   - Limited concurrent requests
   - No load balancing

2. **API Rate Limits**
   - OpenAI API rate limits
   - PubMed API limits
   - No request queuing

3. **Memory Usage**
   - Entire PubMed articles loaded in memory
   - No streaming responses
   - Limited to available RAM

### Scaling Strategies

#### 1. **Horizontal Scaling**
```
Load Balancer
    ├─ FastAPI Instance 1
    ├─ FastAPI Instance 2
    ├─ FastAPI Instance 3
    └─ FastAPI Instance N
        └─ Shared Database/Cache
```

#### 2. **Asynchronous Processing**
```python
from celery import Celery

app = Celery('clinisight')

@app.task
def diagnose_async(description):
    # Run diagnosis in background
    return process_diagnosis(description)
```

#### 3. **Caching Layer**
```python
from redis import Redis

redis_client = Redis(host='localhost', port=6379)

@app.post("/diagnosis")
def diagnosis(data: SymptomInput):
    cache_key = f"diagnosis:{hash(data.description)}"
    
    # Check cache
    if cached := redis_client.get(cache_key):
        return json.loads(cached)
    
    # Process if not cached
    result = process_diagnosis(data)
    
    # Store in cache (24 hour expiry)
    redis_client.setex(cache_key, 86400, json.dumps(result))
    
    return result
```

#### 4. **Database Storage**
```python
from sqlalchemy import create_engine, Column, String, Float

engine = create_engine('postgresql://user:password@localhost/clinisight')

class DiagnosisRecord(Base):
    __tablename__ = "diagnoses"
    id = Column(Integer, primary_key=True)
    description = Column(String)
    symptoms = Column(JSON)
    diagnosis = Column(JSON)
    timestamp = Column(DateTime)
```

#### 5. **Queue-Based Processing**
```
Request → Queue (RabbitMQ/Redis)
            ↓
        Worker Pool (Celery)
            ↓
        Result Cache (Redis)
            ↓
        Response to Client
```

---

## Deployment Architecture

### Development
```
Local Machine
    └─ FastAPI Dev Server (port 8080)
        └─ Local .env file
```

### Production
```
Cloud Provider (AWS/GCP/Azure)
    ├─ Load Balancer
    ├─ FastAPI Container (Docker)
    │   ├─ Instance 1
    │   ├─ Instance 2
    │   └─ Instance N
    ├─ Redis Cache
    ├─ PostgreSQL Database
    └─ Monitoring (Prometheus/Grafana)
```

### Docker Deployment
```dockerfile
FROM python:3.13-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8080"]
```

### Kubernetes Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: clinisight
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: clinisight
        image: clinisight:latest
        ports:
        - containerPort: 8080
        env:
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: openai-secret
              key: api-key
```

---

## Performance Metrics

### Response Times (Approximate)

| Component | Time |
|-----------|------|
| Input Validation | 5ms |
| Symptom Extraction | 10ms |
| Diagnosis Generation | 2-4s (GPT-4 API) |
| PubMed Fetching | 1-2s |
| Summarization | 1-2s (GPT-4 API) |
| Safety Validation | 50ms |
| **Total** | **4-9 seconds** |

### Resource Usage

| Resource | Usage |
|----------|-------|
| Memory | ~200MB base + API buffers |
| CPU | Single core sufficient for dev |
| Disk | ~500MB for dependencies |

---

## Monitoring & Logging

### Recommended Observability Stack

```
Application
    ├─ Logging (ELK Stack / Loki)
    ├─ Metrics (Prometheus)
    ├─ Tracing (Jaeger)
    └─ Alerting (AlertManager)
```

### Key Metrics to Track

- Request latency (p50, p95, p99)
- Error rates and types
- OpenAI API cost per request
- Cache hit ratio
- Database query times

---

## Future Enhancements

1. **Machine Learning**
   - Custom symptom classification model
   - Diagnosis confidence prediction

2. **Real-time Features**
   - WebSocket support for streaming responses
   - Real-time research article updates

3. **Advanced Safety**
   - Custom fine-tuned safety models
   - HIPAA compliance automation

4. **Integration**
   - Electronic Health Record (EHR) system integration
   - Real healthcare provider integration

5. **Analytics**
   - Diagnosis accuracy tracking
   - User feedback integration
   - Performance monitoring dashboard

---

## Security Architecture

### Input Validation
```
User Input
    ↓
Pydantic Schema Validation
    ↓
String Length Check
    ↓
SQL Injection Detection
    ↓
Prompt Injection Detection
    ↓
Process Request
```

### Output Validation
```
AI Generated Response
    ↓
Toxic Content Detection
    ↓
Data Leakage Detection
    ↓
Confidence Score Validation
    ↓
Response Length Check
    ↓
Return to Client
```

---

## References

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [Pydantic Docs](https://docs.pydantic.dev/)
- [Guardrails-AI Docs](https://docs.guardrailsai.com/)
- [PubMed Central API](https://www.ncbi.nlm.nih.gov/pmc/tools/cites-citedby/)

---

**For deployment questions, see** [SETUP.md](SETUP.md)

**For API questions, see** [API.md](API.md)

---

**Happy architecting! 🏗️**
