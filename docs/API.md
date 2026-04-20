# CliniSight - API Reference

Complete API documentation for the CliniSight Medical Diagnosis Assistant.

## Table of Contents

1. [Overview](#overview)
2. [Base URL](#base-url)
3. [Authentication](#authentication)
4. [Endpoints](#endpoints)
5. [Request/Response Examples](#requestresponse-examples)
6. [Error Handling](#error-handling)
7. [Rate Limiting](#rate-limiting)
8. [Best Practices](#best-practices)

---

## Overview

CliniSight exposes a RESTful API built with FastAPI that provides medical diagnosis suggestions with integrated research support.

**Key Features:**
- 🔍 Symptom extraction from natural language
- 🤖 AI-powered diagnosis generation
- 📚 PubMed research article integration
- 🛡️ 6-layer security validation
- 📊 Structured JSON responses

---

## Base URL

```
http://localhost:8080
```

### Interactive Documentation

Once the server is running:

- **Swagger UI** (Recommended for testing): `http://localhost:8080/docs`
- **ReDoc** (Read-only): `http://localhost:8080/redoc`
- **OpenAPI Schema**: `http://localhost:8080/openapi.json`

---

## Authentication

Currently, CliniSight uses **no authentication**. In production, you should add:

- API key authentication
- JWT tokens
- OAuth 2.0

Example for future enhancement:

```python
@app.post("/diagnosis")
async def diagnosis(
    data: SymptomInput,
    api_key: str = Header(...),
):
    # Validate API key
    if api_key != os.getenv("VALID_API_KEY"):
        raise HTTPException(status_code=401, detail="Invalid API key")
    # Process request...
```

---

## Endpoints

### POST /diagnosis

Generate medical diagnosis and research summary from symptom description.

#### Request

**URL:** `POST /diagnosis`

**Headers:**
```
Content-Type: application/json
```

**Body Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `description` | string | Yes | Natural language description of patient symptoms (min 10, max 1000 chars) |

**Example Request:**
```json
{
  "description": "I have been experiencing a high fever for three days, severe headache, and nausea"
}
```

#### Response

**Status Code:** `200 OK`

**Response Schema:**

```json
{
  "symptom": [
    "string"
  ],
  "diagnosis": {
    "condition": "string",
    "confidence": 0.0,
    "description": "string"
  },
  "pubmed_summary": "string"
}
```

**Response Field Details:**

| Field | Type | Description |
|-------|------|-------------|
| `symptom` | array[string] | List of extracted medical symptoms |
| `diagnosis` | object | Diagnosis information |
| `diagnosis.condition` | string | Primary diagnosed medical condition |
| `diagnosis.confidence` | number | Confidence score (0.0 to 1.0) |
| `diagnosis.description` | string | Detailed diagnosis and recommendations |
| `pubmed_summary` | string | Summary of relevant PubMed research articles |

**Example Response:**
```json
{
  "symptom": [
    "fever",
    "headache",
    "nausea"
  ],
  "diagnosis": {
    "condition": "Viral Infection (Influenza)",
    "confidence": 0.82,
    "description": "Based on your symptoms, viral infection such as influenza is suspected. Recommendations: Rest for 7-10 days, stay hydrated, take over-the-counter fever reducers like acetaminophen or ibuprofen. If symptoms persist beyond 7 days or worsen, consult a healthcare provider. Monitor for complications like secondary bacterial infection."
  },
  "pubmed_summary": "Recent studies show that antiviral medications like oseltamivir (Tamiflu) are most effective when started within 48 hours of symptom onset. Supportive care including hydration, rest, and fever management are critical. Vaccination remains the best prevention strategy with 40-60% effectiveness depending on strain matching."
}
```

---

## Request/Response Examples

### Example 1: Simple Symptom Query

**Request:**
```bash
curl -X POST "http://localhost:8080/diagnosis" \
  -H "Content-Type: application/json" \
  -d '{"description": "I have a headache"}'
```

**Response:**
```json
{
  "symptom": ["headache"],
  "diagnosis": {
    "condition": "Tension Headache or Migraine",
    "confidence": 0.65,
    "description": "..."
  },
  "pubmed_summary": "..."
}
```

### Example 2: Multiple Symptoms

**Request:**
```bash
curl -X POST "http://localhost:8080/diagnosis" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "For the past week, I have had a persistent fever of 101F, severe body aches, fatigue, and a dry cough. No nausea or other symptoms."
  }'
```

**Response:**
```json
{
  "symptom": ["fever", "fatigue", "pain"],
  "diagnosis": {
    "condition": "Influenza or Other Viral Respiratory Infection",
    "confidence": 0.78,
    "description": "Your symptom profile is consistent with influenza (flu) or another viral respiratory infection..."
  },
  "pubmed_summary": "2024 research indicates that rapid viral testing combined with symptom assessment provides optimal diagnosis..."
}
```

### Example 3: Using Python Requests

```python
import requests
import json

url = "http://localhost:8080/diagnosis"
headers = {"Content-Type": "application/json"}

data = {
    "description": "I have a high fever, terrible headache, and nausea"
}

response = requests.post(url, json=data, headers=headers)

if response.status_code == 200:
    result = response.json()
    print(json.dumps(result, indent=2))
else:
    print(f"Error: {response.status_code}")
    print(response.text)
```

### Example 4: Using JavaScript/Fetch

```javascript
const data = {
  description: "I have been feeling dizzy and have neck pain"
};

fetch("http://localhost:8080/diagnosis", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify(data),
})
  .then(response => response.json())
  .then(data => console.log(JSON.stringify(data, null, 2)))
  .catch(error => console.error("Error:", error));
```

### Example 5: Using JavaScript/Axios

```javascript
const axios = require('axios');

const data = {
  description: "I have severe joint pain and swelling in my knees"
};

axios.post("http://localhost:8080/diagnosis", data)
  .then(response => {
    console.log(JSON.stringify(response.data, null, 2));
  })
  .catch(error => {
    console.error("Error:", error.message);
  });
```

---

## Error Handling

### Error Response Format

All errors follow this format:

```json
{
  "detail": "Error message describing what went wrong"
}
```

### Status Codes

| Status Code | Description | Example |
|-------------|-------------|---------|
| `200` | Success | Valid diagnosis returned |
| `400` | Bad Request | Invalid JSON or missing required field |
| `422` | Unprocessable Entity | Input validation failed (empty description) |
| `500` | Server Error | Unexpected server-side error |

### Common Errors

#### 400 - Bad Request (Invalid JSON)

**Cause:** Malformed JSON in request body

**Example:**
```bash
curl -X POST "http://localhost:8080/diagnosis" \
  -d '{"description": "missing closing brace"'
```

**Response:**
```json
{
  "detail": "Invalid JSON in request body"
}
```

**Solution:** Ensure JSON is properly formatted

#### 422 - Unprocessable Entity (Validation Error)

**Cause:** Missing or invalid field values

**Example:**
```bash
curl -X POST "http://localhost:8080/diagnosis" \
  -d '{"description": ""}'
```

**Response:**
```json
{
  "detail": [
    {
      "loc": ["body", "description"],
      "msg": "ensure this value has at least 10 characters",
      "type": "value_error.string.min_length"
    }
  ]
}
```

**Solution:** 
- Provide at least 10 characters in description
- Include all required fields

#### 500 - Server Error

**Cause:** Unexpected server error (API key issues, OpenAI API down, etc.)

**Response:**
```json
{
  "detail": "Internal server error"
}
```

**Solution:**
1. Check server logs: `tail -f server.log`
2. Verify OpenAI API key and connection
3. Check PubMed API connectivity
4. Restart the server

### Graceful Error Handling Example

```python
import requests
import json

def diagnose_safely(description):
    try:
        response = requests.post(
            "http://localhost:8080/diagnosis",
            json={"description": description},
            timeout=30  # 30 second timeout
        )
        
        if response.status_code == 200:
            return response.json()
        elif response.status_code == 422:
            print("Input validation failed:")
            print(response.json())
        elif response.status_code == 500:
            print("Server error - please try again later")
        else:
            print(f"Unexpected error: {response.status_code}")
            
    except requests.exceptions.Timeout:
        print("Request timed out")
    except requests.exceptions.ConnectionError:
        print("Cannot connect to server")
    except Exception as e:
        print(f"Error: {str(e)}")

# Usage
diagnose_safely("I have fever and headache")
```

---

## Rate Limiting

Currently, CliniSight has **no rate limiting**. 

For production deployment, implement:

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter

@app.post("/diagnosis")
@limiter.limit("10/minute")
def diagnosis(request: Request, data: SymptomInput):
    # Process request
    return result
```

**Recommended Limits:**
- 10 requests per minute per IP
- 100 requests per hour per API key
- 1000 requests per day per API key

---

## Best Practices

### 1. Input Validation

**Good:**
```python
description = "I have had a fever of 103F for 2 days and severe body aches"
# 70+ characters, detailed, clear
```

**Bad:**
```python
description = "sick"  # Too short, not descriptive
```

### 2. Error Handling

Always handle potential errors:

```python
try:
    response = requests.post(url, json=data, timeout=10)
    response.raise_for_status()
    result = response.json()
except requests.exceptions.Timeout:
    # Handle timeout
except requests.exceptions.HTTPError:
    # Handle HTTP errors
except Exception as e:
    # Handle other errors
```

### 3. Timeout Configuration

Set reasonable timeouts:

```python
# Good
requests.post(url, json=data, timeout=30)  # 30 seconds

# Bad
requests.post(url, json=data)  # No timeout - can hang indefinitely
```

### 4. Response Validation

Verify response structure:

```python
response = requests.post(url, json=data).json()

# Validate required fields exist
assert "symptom" in response
assert "diagnosis" in response
assert "pubmed_summary" in response

# Validate data types
assert isinstance(response["symptom"], list)
assert isinstance(response["diagnosis"], dict)
```

### 5. Security Considerations

**Implement in Production:**
- ✅ HTTPS/TLS encryption
- ✅ API key authentication
- ✅ CORS headers
- ✅ Rate limiting
- ✅ Input sanitization
- ✅ HIPAA compliance (for medical data)

**Current Implementation:**
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],  # Not *
    allow_credentials=True,
    allow_methods=["POST"],
    allow_headers=["Content-Type"],
)
```

### 6. Logging Requests

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.post("/diagnosis")
def diagnosis(data: SymptomInput):
    logger.info(f"Diagnosis request: {data.description[:50]}...")
    # Process request
    logger.info(f"Response generated successfully")
    return result
```

---

## Production Deployment

### Docker Example

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8080"]
```

### Environment Variables

```bash
# .env.production
OPENAI_API_KEY=sk-...
FASTAPI_ENV=production
LOG_LEVEL=INFO
API_PORT=8080
API_HOST=0.0.0.0
```

### SSL/TLS Setup

```bash
# Generate self-signed certificate
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365

# Run with SSL
uvicorn app:app --ssl-keyfile=key.pem --ssl-certfile=cert.pem
```

---

## Support

For API-related questions:
1. Check [interactive documentation](http://localhost:8080/docs)
2. Review examples above
3. See [Architecture](ARCHITECTURE.md) for system overview
4. Check [main README](../README.md)

---

**Happy diagnosing! 🏥**
