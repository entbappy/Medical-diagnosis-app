# API Request/Response Flow

HTTP request and response lifecycle for the diagnosis endpoint.

## Flowchart: HTTP Request-Response Cycle

```mermaid
flowchart LR
    Client["<b>Client Application</b><br/>Web/Mobile/Desktop/CLI"]
    
    Client -->|1. HTTP POST| Request["<b>HTTP Request</b><br/>POST /diagnosis<br/>Content-Type: application/json"]
    
    Request -->|2. Parse| Server["<b>FastAPI Server</b><br/>Port 8080"]
    
    Server -->|3. Validate| Pydantic["<b>Pydantic Validation</b><br/>SymptomInput Model<br/>- Required: description<br/>- Type: string<br/>- Min: 10 chars<br/>- Max: 1000 chars"]
    
    Pydantic -->|4a. Valid| ProcessOk["<b>✓ Validation Passed</b>"]
    Pydantic -->|4b. Invalid| ProcessError["<b>✗ Validation Failed</b><br/>Return 422<br/>Unprocessable Entity"]
    
    ProcessError -->|Response| ErrorResp["<b>HTTP 422</b><br/>Validation Error JSON"]
    ErrorResp -->|5. Send| Client
    
    ProcessOk -->|5. Route to Handler| Handler["<b>Diagnosis Handler</b><br/>@app.post('/diagnosis')"]
    
    Handler -->|6. Execute| Logic["<b>Business Logic</b><br/>1. extract_symptoms()<br/>2. get_diagnosis()<br/>3. fetch_pubmed()<br/>4. summarize_text()<br/>5. validate_with_guardrails()"]
    
    Logic -->|7a. Success| Result["<b>✓ Processing Complete</b><br/>result = {<br/>  'symptom': [...],<br/>  'diagnosis': {...},<br/>  'pubmed_summary': ...<br/>}"]
    
    Logic -->|7b. Error| LogicError["<b>✗ Processing Failed</b><br/>Exception raised<br/>Log error<br/>Return 500"]
    
    LogicError -->|Response| ErrorResp2["<b>HTTP 500</b><br/>Server Error JSON"]
    ErrorResp2 -->|8. Send| Client
    
    Result -->|8. Serialize| Serialize["<b>JSON Serialization</b><br/>Convert Python dict<br/>to JSON string"]
    
    Serialize -->|9. Create| Response["<b>HTTP Response</b><br/>Status: 200 OK<br/>Content-Type: application/json<br/>Body: {...}"]
    
    Response -->|10. Send| Client
    
    Client -->|11. Receive| ClientReceive["<b>Client Receives</b><br/>- Status: 200<br/>- Headers<br/>- JSON Body"]
    
    ClientReceive -->|12. Parse| ClientParse["<b>Client Parses</b><br/>Extract diagnosis<br/>Display results"]
    
    ClientParse --> End["<b>Display to User</b>"]
    
    style Client fill:#e3f2fd
    style Request fill:#e3f2fd
    style Server fill:#fff3e0
    style Pydantic fill:#f3e5f5
    style ProcessOk fill:#e8f5e9
    style ProcessError fill:#ffebee
    style Handler fill:#fff3e0
    style Logic fill:#fff3e0
    style Result fill:#e8f5e9
    style LogicError fill:#ffebee
    style Response fill:#e8f5e9
    style Client fill:#e3f2fd
```

## Detailed Request-Response Examples

### Successful Request

#### 1. Client Request
```http
POST /diagnosis HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Content-Length: 67

{
  "description": "I have a high fever and severe headache"
}
```

#### 2. Server Validation
```python
# Pydantic SymptomInput model validation
class SymptomInput(BaseModel):
    description: str

# Validation checks:
# ✓ description field present
# ✓ description is string type
# ✓ description length >= 10
# ✓ description length <= 1000
# ✓ Valid UTF-8 encoding
```

#### 3. Processing
```python
# Handler function execution
@app.post("/diagnosis")
def diagnosis(data: SymptomInput):
    # Step 1: Extract symptoms
    symptom = extract_symptoms(data.description)
    # Result: ["fever", "headache"]
    
    # Step 2: Generate diagnosis
    diagnosis_result = get_diagnosis(symptom)
    # Result: "Patient likely has influenza..."
    
    # Step 3: Fetch PubMed articles
    pubmed_article = fetch_pubmed_articles_with_metadata(
        " ".join(symptom)
    )
    
    # Step 4: Summarize
    summary = summarize_text(pubmed_article[:3000])
    
    # Step 5: Validate with guardrails
    validation = validate_with_guardrails(result_dict)
    
    return {
        "symptom": symptom,
        "diagnosis": diagnosis_result,
        "pubmed_summary": summary
    }
```

#### 4. Successful Response
```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1247
Date: Thu, 20 Apr 2026 10:30:45 GMT

{
  "symptom": ["fever", "headache"],
  "diagnosis": {
    "condition": "Influenza",
    "confidence": 0.85,
    "description": "Based on your symptoms of fever and headache, influenza (flu) is a likely diagnosis. Recommend rest, hydration, and fever management. If symptoms persist beyond 7 days, consult a healthcare provider."
  },
  "pubmed_summary": "Recent studies show that antiviral medications like oseltamivir are most effective when started within 48 hours. Supportive care is critical."
}
```

### Error Scenarios

#### 1. Validation Error (422)

**Request:**
```http
POST /diagnosis HTTP/1.1
Content-Type: application/json

{
  "description": ""
}
```

**Response:**
```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{
  "detail": [
    {
      "loc": ["body", "description"],
      "msg": "ensure this value has at least 10 characters",
      "type": "value_error.string.min_length",
      "ctx": {"limit_value": 10}
    }
  ]
}
```

#### 2. Missing Field Error (422)

**Request:**
```http
POST /diagnosis HTTP/1.1
Content-Type: application/json

{}
```

**Response:**
```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{
  "detail": [
    {
      "loc": ["body", "description"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

#### 3. Malformed JSON (400)

**Request:**
```http
POST /diagnosis HTTP/1.1
Content-Type: application/json

{
  "description": "missing closing brace"
}
```

**Response:**
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "detail": "Invalid JSON in request body"
}
```

#### 4. Server Error (500)

**Cause:** OpenAI API failure, network error, etc.

**Response:**
```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "detail": "Internal server error"
}
```

## HTTP Status Codes

| Code | Status | Reason | Action |
|------|--------|--------|--------|
| **200** | OK | Successful diagnosis | Use response |
| **400** | Bad Request | Malformed request | Check syntax |
| **422** | Unprocessable Entity | Validation failed | Verify input |
| **429** | Too Many Requests | Rate limited | Wait & retry |
| **500** | Server Error | Internal error | Retry or contact |
| **503** | Service Unavailable | Server down | Wait & retry |

## Headers

### Request Headers
```
POST /diagnosis HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Content-Length: 123
User-Agent: Python-Requests/2.32.5
Accept-Encoding: gzip, deflate
Accept: */*
Connection: keep-alive
```

### Response Headers
```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1247
Server: uvicorn
Date: Thu, 20 Apr 2026 10:30:45 GMT
Cache-Control: no-cache, no-store, must-revalidate
Pragma: no-cache
Expires: 0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
```

## Request Validation Flow

```mermaid
flowchart TD
    A["Raw HTTP Request<br/>'{...}'"] -->|JSON Parsing| B{Valid JSON?}
    B -->|No| C["❌ Return 400<br/>Bad JSON"]
    B -->|Yes| D["Parse Request Body"]
    D --> E{Has 'description'?}
    E -->|No| F["❌ Return 422<br/>Missing field"]
    E -->|Yes| G["Check Type"]
    G --> H{Is String?}
    H -->|No| I["❌ Return 422<br/>Wrong type"]
    H -->|Yes| J["Check Length"]
    J --> K{10 ≤ len ≤ 1000?}
    K -->|No| L["❌ Return 422<br/>Invalid length"]
    K -->|Yes| M["✓ Valid Input"]
    M --> N["Process Request"]
    
    style C fill:#ffebee
    style F fill:#ffebee
    style I fill:#ffebee
    style L fill:#ffebee
    style M fill:#e8f5e9
    style N fill:#fff3e0
```

## Response Content Negotiation

### Default JSON Response
```http
GET /diagnosis HTTP/1.1
Accept: application/json

→ Returns application/json
```

### CORS Headers (Production)
```http
Access-Control-Allow-Origin: https://yourdomain.com
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Content-Type, Authorization
```

## Rate Limiting (Future)

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 9
X-RateLimit-Reset: 1714150245

# After limit exceeded:
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

## Performance Considerations

### Request Size
- Average: 100-200 bytes
- Maximum: ~1000 bytes
- Compression: 50-60% reduction

### Response Size
- Average: 1000-2000 bytes
- Maximum: ~5000 bytes
- Compression: 60-70% reduction

### Latency
- Network round-trip: 50-200ms
- Processing: 4-9 seconds
- Total: 4-9 seconds

## Monitoring & Logging

### Request Logging
```python
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    process_time = time.time() - start_time
    logger.info(
        f"{request.method} {request.url.path} - "
        f"Status: {response.status_code} - "
        f"Time: {process_time:.2f}s"
    )
    
    return response
```

### Metrics to Track
- Request count by endpoint
- Response time (p50, p95, p99)
- Error rate by status code
- Average payload size
- Concurrent requests

---

**For diagnosis workflow details, see** [diagnosis_flow.md](diagnosis_flow.md)

**For safety validation, see** [safety_validation_flow.md](safety_validation_flow.md)

---
