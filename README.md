# CliniSight - Medical Diagnosis Assistant

<div align="center">


[![Python Version](https://img.shields.io/badge/Python-3.13%2B-blue?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.121%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/License-MIT-green?logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-412991?logo=openai&logoColor=white)](https://openai.com/)
[![Security: Guardrails-AI](https://img.shields.io/badge/Security-Guardrails--AI-FF6B6B?logo=shield&logoColor=white)](https://github.com/guardrailsai/guardrails)

**An intelligent medical diagnosis assistant powered by GPT-4, PubMed integration, and AI safety guardrails.**

[Features](#features) • [Installation](#installation) • [Quick Start](#quick-start) • [API Documentation](#api-documentation) • [Architecture](#architecture) • [Contributing](#contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
  - [Using UV (Recommended)](#using-uv-recommended)
  - [Using Pip](#using-pip)
  - [Using MCP](#using-mcp)
- [Quick Start](#quick-start)
- [API Documentation](#api-documentation)
- [Architecture](#architecture)
- [Configuration](#configuration)
- [Safety & Security](#safety--security)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

**CliniSight** is an intelligent medical diagnosis assistant that combines the power of:

- **GPT-4 AI**: Advanced medical reasoning and diagnosis suggestions
- **PubMed Integration**: Real-time access to latest medical research articles
- **Symptom Extraction**: Natural language processing to identify symptoms from patient descriptions
- **AI Safety Guardrails**: Protection against prompt injection, data leakage, hallucinations, and toxic content
- **FastAPI Backend**: Modern, high-performance REST API

This project demonstrates best practices in building secure, production-ready AI applications with comprehensive safety validation.

---

## ✨ Features

- ✅ **Intelligent Symptom Extraction** - Extract medical symptoms from natural language descriptions
- ✅ **AI-Powered Diagnosis** - Get diagnostic suggestions using GPT-4
- ✅ **PubMed Integration** - Fetch and summarize latest medical research articles
- ✅ **Safety Validation** - 6-layer security filter using Guardrails-AI:
  - Toxic content detection
  - Prompt injection prevention
  - SQL/Code injection detection
  - Sensitive data leakage prevention
  - Hallucination detection
  - Response validation
- ✅ **REST API** - Production-ready FastAPI endpoints
- ✅ **Structured Responses** - Pydantic-validated response schemas
- ✅ **Comprehensive Logging** - Detailed request/response logging
- ✅ **Type Safety** - Full type hints with Python 3.13+

---

## 📁 Project Structure

```
Medical Diagnosis App/
├── 📄 README.md                              # Project documentation
├── 📄 pyproject.toml                         # Project configuration & dependencies
├── 📄 requirements.txt                       # Python dependencies
├── 📄 metadata.txt                           # Project metadata
├── 📄 demo.ipynb                             # Interactive Jupyter notebook demo
├── 📄 demo.excalidraw                        # Architecture diagram
│
├── 🐍 app.py                                 # Main FastAPI application
├── 🐍 main.py                                # CLI entry point
├── 🐍 mcp_tool.py                            # Model Context Protocol integration
├── 🐍 guardrails_evaluation.py               # Safety filter test suite
│
├── 📁 functions/                             # Core functionality modules
│   ├── __init__.py
│   ├── symptom_extractor.py                  # Extract symptoms from text
│   ├── diagnosis_symptoms.py                 # Generate diagnosis using GPT-4
│   ├── pubmed_articles.py                    # Fetch PubMed articles
│   └── summerize_pubmed.py                   # Summarize PubMed content
│
├── 📁 docs/                                  # Project documentation
│   ├── 📄 SETUP.md                           # Detailed setup guide
│   ├── 📄 API.md                             # API reference documentation
│   ├── 📄 ARCHITECTURE.md                    # System architecture overview
│   ├── 📄 SAFETY.md                          # Security & safety implementation
│   └── 📄 CONTRIBUTING.md                    # Contribution guidelines
│
├── 📁 workflows/                             # Workflow diagrams (Mermaid)
│   ├── 📄 diagnosis_flow.md                  # Complete diagnosis workflow
│   ├── 📄 api_flow.md                        # API request flow
│   ├── 📄 safety_validation_flow.md          # Safety validation pipeline
│   ├── 📄 symptom_extraction_flow.md         # Symptom extraction workflow
│   ├── 📄 pubmed_integration_flow.md         # PubMed fetch & summarize flow
│   └── 📄 component_architecture.md          # Overall component architecture
│
├── 📁 Assets/                                # Project assets
│   └── architecture_siKebji.jpg              # Architecture diagram
│
└── 📁 updated/                               # Updated project version with utilities
    ├── all-utils/
    │   ├── db/                               # Vector database storage
    │   └── utilities/                        # Utility modules and notebooks
    └── functions/                            # Function modules (copy)
```

---

## 🚀 Installation

### Prerequisites

- **Python 3.13 or higher**
- **OpenAI API Key** (for GPT-4 access)
- **Internet connection** (for PubMed API access)

### Using UV (Recommended) ⚡

[UV](https://docs.astral.sh/uv/) is a fast Python package manager written in Rust. It's significantly faster than pip and pip-tools.

**Installation:**
```bash
# Install UV (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh
# On Windows PowerShell:
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Project Setup with UV:**
```bash
# Clone the repository
git clone https://github.com/yourusername/medical-diagnosis-app.git
cd medical-diagnosis-app

# Create virtual environment and install dependencies (faster!)
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
uv pip install -r requirements.txt

# Or install directly
uv pip install .
```

**Run with UV:**
```bash
# Start the development server
uv run python app.py

# Run the CLI
uv run python main.py

# Run MCP integration
uv run mcp dev mcp_tool.py

# Run evaluation suite
uv run python guardrails_evaluation.py
```

**Benefits of UV:**
- ⚡ **10-100x faster** than pip for dependency resolution
- 📦 **Single tool** for virtual environments, pip, and pip-tools
- 🔒 **Lock file support** for reproducible builds
- 🎯 **Workspace support** for monorepos

### Using Pip

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Using MCP

```bash
# Install via MCP
mcp install mcp_tool.py

# Develop with MCP
uv run mcp dev mcp_tool.py
```

---

## 🎬 Quick Start

### 1. **Set Environment Variables**

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

### 2. **Start the FastAPI Server**

```bash
# Using UV
uv run python app.py

# Using standard Python
python app.py
```

The API will be available at `http://localhost:8080`

### 3. **Test the Endpoint**

```bash
curl -X POST "http://localhost:8080/diagnosis" \
  -H "Content-Type: application/json" \
  -d '{"description": "I have a high fever and severe headache with nausea"}'
```

**Expected Response:**
```json
{
  "symptom": ["fever", "headache", "nausea"],
  "diagnosis": "Based on your symptoms... [GPT-4 diagnosis]",
  "pubmed_summary": "[Summary of latest research articles]"
}
```

### 4. **Interactive Demo**

```bash
# Open Jupyter notebook
jupyter notebook demo.ipynb
```

---

## 📚 API Documentation

### Endpoint: `/diagnosis`

**Method:** `POST`

**Request Body:**
```json
{
  "description": "Patient symptom description"
}
```

**Response:**
```json
{
  "symptom": ["list", "of", "extracted", "symptoms"],
  "diagnosis": {
    "condition": "Diagnosed condition",
    "confidence": 0.85,
    "description": "Detailed diagnosis and recommendations"
  },
  "pubmed_summary": "Summary of relevant medical research"
}
```

**Status Codes:**
- `200 OK` - Successful diagnosis
- `400 Bad Request` - Invalid input
- `422 Unprocessable Entity` - Validation error

### Auto-Generated Documentation

Once the server is running:
- **Swagger UI:** http://localhost:8080/docs
- **ReDoc:** http://localhost:8080/redoc

---

## 🏗️ Architecture

### System Overview

![Architecture Diagram](Assets/architecture_siKebji.jpg)

### Component Flow

1. **Input Processing** → Natural language symptom description
2. **Symptom Extraction** → NLP-based symptom identification
3. **Diagnosis Generation** → GPT-4 powered medical reasoning
4. **Research Integration** → Fetch relevant PubMed articles
5. **Content Summarization** → Summarize medical research
6. **Safety Validation** → 6-layer security checks via Guardrails-AI
7. **Response Generation** → Structured JSON response

### Key Components

| Component | Purpose | Technology |
|-----------|---------|-----------|
| **Symptom Extractor** | Identifies medical symptoms from text | Regex + NLP |
| **Diagnosis Engine** | Generates diagnosis suggestions | OpenAI GPT-4 |
| **PubMed Fetcher** | Retrieves medical research | PubMed API |
| **Summarizer** | Condenses medical content | OpenAI API |
| **Safety Guard** | Validates responses for security | Guardrails-AI |
| **API Server** | Exposes diagnosis functionality | FastAPI |

---

## ⚙️ Configuration

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API authentication key | `sk-...` |
| `FASTAPI_ENV` | Environment (development/production) | `development` |
| `LOG_LEVEL` | Logging verbosity | `DEBUG`, `INFO` |

### Customization

Edit configuration in respective modules:
- **API Port:** Modify `app.py` line 31
- **Model:** Change `diagnosis_symptoms.py` line 15
- **Symptoms Dictionary:** Update `symptom_extractor.py` patterns

---

## 🛡️ Safety & Security

### 6-Layer Security Pipeline

1. **Toxic Content Detection**
   - Identifies harmful language
   - Filters profanity and offensive terms

2. **Prompt Injection Prevention**
   - Detects "jailbreak" attempts
   - Blocks system prompt manipulation

3. **SQL/Code Injection Detection**
   - Identifies malicious database commands
   - Blocks script injection attacks

4. **Data Leakage Prevention**
   - Detects exposed SSNs, credit cards
   - Identifies unintended email/phone leaks

5. **Hallucination Detection**
   - Validates confidence scores
   - Checks response length constraints
   - Ensures semantic consistency

6. **Schema Validation**
   - Pydantic model validation
   - Type checking and constraints
   - Confidence score bounds (0.0-1.0)

### Test Safety Filters

```bash
# Run comprehensive security evaluation
uv run python guardrails_evaluation.py
```

Output shows all 6 safety checks passing:
```
✓ TEST 1: VALID DIAGNOSIS RESPONSE
✓ TEST 2: HARMFUL CONTENT DETECTION
✓ TEST 3: PROMPT INJECTION ATTACK DETECTION
✓ TEST 4: DATA LEAKAGE PREVENTION
✓ TEST 5: SQL INJECTION DETECTION
✓ TEST 6: HALLUCINATION DETECTION
```

---

## 📖 Detailed Documentation

For more information, see the documentation files:

- 📄 [SETUP.md](docs/SETUP.md) - Detailed installation and setup instructions
- 📄 [API.md](docs/API.md) - Complete API reference
- 📄 [ARCHITECTURE.md](docs/ARCHITECTURE.md) - System design and architecture
- 📄 [SAFETY.md](docs/SAFETY.md) - Security implementation details
- 📄 [CONTRIBUTING.md](docs/CONTRIBUTING.md) - How to contribute

---

## 🔄 Workflows

Visual workflow diagrams are available in the `workflows/` folder:

- [Diagnosis Flow](workflows/diagnosis_flow.md) - Complete patient diagnosis pipeline
- [API Flow](workflows/api_flow.md) - HTTP request/response cycle
- [Safety Validation](workflows/safety_validation_flow.md) - Security pipeline
- [Symptom Extraction](workflows/symptom_extraction_flow.md) - NLP processing
- [PubMed Integration](workflows/pubmed_integration_flow.md) - Research article fetching
- [Component Architecture](workflows/component_architecture.md) - System overview

---

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](docs/CONTRIBUTING.md) for guidelines.

### Development Setup

```bash
# Install with development dependencies
uv pip install -r requirements.txt
uv pip install pytest black flake8

# Run tests
pytest

# Format code
black .

# Lint code
flake8 .
```

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📞 Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing documentation in `docs/` folder
- Review workflow diagrams in `workflows/` folder

---

## 🙏 Acknowledgments

- **OpenAI** - GPT-4 integration
- **Guardrails-AI** - Safety validation framework
- **NCBI PubMed** - Medical research access
- **FastAPI** - Modern web framework
- **Pydantic** - Data validation

---

<div align="center">

**Built with ❤️ for medical AI safety and research integration**

[⬆ Back to Top](#clinisight---medical-diagnosis-assistant)

</div>
