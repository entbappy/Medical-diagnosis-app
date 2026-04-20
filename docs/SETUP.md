# CliniSight - Detailed Setup Guide

This guide provides comprehensive instructions for setting up CliniSight Medical Diagnosis Assistant in different environments.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation Methods](#installation-methods)
3. [Configuration](#configuration)
4. [Verification](#verification)
5. [Troubleshooting](#troubleshooting)
6. [Development Setup](#development-setup)

---

## Prerequisites

### System Requirements

- **OS:** Windows, macOS, or Linux
- **Python:** 3.13 or higher
- **RAM:** 4GB minimum (8GB recommended)
- **Disk Space:** 2GB for dependencies

### Required Accounts

1. **OpenAI Account**
   - Visit https://platform.openai.com
   - Create an account or sign in
   - Generate API key from Settings > API Keys
   - Store your key securely (keep it private!)

### Verify Python Installation

```bash
python --version  # Should be 3.13+
pip --version
```

---

## Installation Methods

### Method 1: Using UV (Recommended) ⚡

UV is a lightning-fast Python package manager. Recommended for fastest setup.

#### Step 1: Install UV

**On macOS/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.cargo/env  # Add to PATH
```

**On Windows (PowerShell):**
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Verify Installation:**
```bash
uv --version
```

#### Step 2: Clone Repository

```bash
git clone https://github.com/yourusername/medical-diagnosis-app.git
cd medical-diagnosis-app
```

#### Step 3: Create Virtual Environment

```bash
# Create venv
uv venv

# Activate venv
source .venv/bin/activate           # macOS/Linux
# OR
.venv\Scripts\activate              # Windows PowerShell
```

#### Step 4: Install Dependencies

```bash
# Install from requirements.txt (fast!)
uv pip install -r requirements.txt

# Or install from pyproject.toml
uv pip install .
```

#### Step 5: Verify Installation

```bash
uv pip list
# Should show: fastapi, openai, guardrails-ai, etc.
```

---

### Method 2: Using Pip (Standard)

Traditional pip installation.

#### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/medical-diagnosis-app.git
cd medical-diagnosis-app
```

#### Step 2: Create Virtual Environment

```bash
python -m venv venv

# Activate venv
source venv/bin/activate           # macOS/Linux
# OR
venv\Scripts\activate              # Windows Command Prompt
# OR
venv\Scripts\Activate.ps1          # Windows PowerShell
```

#### Step 3: Upgrade Pip

```bash
pip install --upgrade pip
```

#### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

#### Step 5: Verify Installation

```bash
pip list
# Should show all required packages
```

---

### Method 3: Using MCP (Model Context Protocol)

For integration with Claude or other MCP-compatible tools.

```bash
# Install via MCP
mcp install mcp_tool.py

# Develop with MCP
uv run mcp dev mcp_tool.py
```

---

## Configuration

### Step 1: Create Environment File

Create a `.env` file in the project root directory:

```bash
# macOS/Linux
touch .env

# Windows PowerShell
New-Item -Path ".env" -Type File
```

### Step 2: Add Your API Key

Edit `.env` and add:

```env
# Required: OpenAI API Key
OPENAI_API_KEY=sk-your_actual_key_here_not_this_text

# Optional: Environment settings
FASTAPI_ENV=development
LOG_LEVEL=DEBUG
API_PORT=8080
API_HOST=0.0.0.0
```

### Step 3: Secure Your Credentials

```bash
# Prevent .env from being committed to git
echo ".env" >> .gitignore

# Restrict file permissions (Unix-like systems)
chmod 600 .env
```

### Step 4: Verify Configuration

Test that your key is loaded correctly:

```bash
# Quick Python test
python -c "from dotenv import load_dotenv; import os; load_dotenv(); print('OPENAI_API_KEY loaded' if os.getenv('OPENAI_API_KEY') else 'NOT LOADED')"
```

---

## Verification

### Test 1: Check Dependencies

```bash
python -c "import fastapi, openai, guardrails, pydantic; print('✓ All dependencies installed')"
```

### Test 2: Start the API Server

```bash
# Using UV
uv run python app.py

# Using standard Python
python app.py
```

Expected output:
```
INFO:     Uvicorn running on http://0.0.0.0:8080
INFO:     Application startup complete
```

### Test 3: Test the API Endpoint

**In a new terminal:**

```bash
curl -X POST "http://localhost:8080/diagnosis" \
  -H "Content-Type: application/json" \
  -d '{"description": "I have a headache and fever"}'
```

Expected response:
```json
{
  "symptom": ["headache", "fever"],
  "diagnosis": "...",
  "pubmed_summary": "..."
}
```

### Test 4: Check Interactive Documentation

Navigate to:
- **Swagger UI:** http://localhost:8080/docs
- **ReDoc:** http://localhost:8080/redoc

---

## Troubleshooting

### Issue 1: "Command not found: python"

**Solution:**
- Verify Python is installed: `python --version`
- Add Python to PATH environment variable
- Try `python3` instead of `python`

### Issue 2: "ModuleNotFoundError: No module named 'openai'"

**Solution:**
```bash
# Reinstall dependencies
uv pip install -r requirements.txt --force-reinstall
# OR
pip install -r requirements.txt --force-reinstall
```

### Issue 3: "OPENAI_API_KEY not found"

**Solution:**
1. Verify `.env` file exists in project root
2. Check API key is correct in `.env`
3. Test with: `python -c "import os; from dotenv import load_dotenv; load_dotenv(); print(os.getenv('OPENAI_API_KEY'))"`
4. Restart the application after changing `.env`

### Issue 4: "Port 8080 already in use"

**Solution:**
```bash
# Option 1: Kill process on port 8080
# Linux/macOS
lsof -i :8080 | grep -v PID | awk '{print $2}' | xargs kill -9

# Windows PowerShell
Get-Process -Id (Get-NetTCPConnection -LocalPort 8080).OwningProcess | Stop-Process

# Option 2: Use different port
python app.py --port 8081
```

### Issue 5: "Connection error to OpenAI API"

**Solution:**
1. Check internet connection
2. Verify API key is valid at https://platform.openai.com/account/api-keys
3. Check API key hasn't exceeded usage limits
4. Ensure firewall isn't blocking OpenAI requests

### Issue 6: Virtual Environment Issues

**Solution:**
```bash
# Completely remove and recreate venv
rm -rf venv  # or del venv on Windows
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

---

## Development Setup

### Additional Development Tools

```bash
# Install development dependencies
uv pip install pytest black flake8 mypy

# Or with pip
pip install pytest black flake8 mypy
```

### Code Quality Tools

#### Format Code
```bash
black .  # Format all Python files
```

#### Lint Code
```bash
flake8 .  # Check for style issues
mypy .    # Type checking
```

#### Run Tests
```bash
pytest              # Run all tests
pytest -v           # Verbose output
pytest -cov         # With coverage
```

### Project Structure for Development

```
medical-diagnosis-app/
├── functions/          # Core modules
├── docs/              # Documentation (you are here)
├── workflows/         # Mermaid diagrams
├── tests/             # Unit tests
├── .env               # Environment variables (create this)
├── .gitignore         # Git ignore rules
├── pyproject.toml     # Project config
├── requirements.txt   # Dependencies
└── README.md          # Main documentation
```

### Creating a Feature Branch

```bash
# Create and switch to feature branch
git checkout -b feature/your-feature-name

# Make changes, then commit
git add .
git commit -m "Add your feature description"

# Push to remote
git push origin feature/your-feature-name

# Create pull request on GitHub
```

---

## Next Steps

After successful setup:

1. **Try the Interactive Demo:**
   ```bash
   jupyter notebook demo.ipynb
   ```

2. **Run the Safety Evaluation:**
   ```bash
   python guardrails_evaluation.py
   ```

3. **Explore the API:**
   - Visit http://localhost:8080/docs
   - Test endpoints with Swagger UI

4. **Read More:**
   - [API Documentation](API.md)
   - [Architecture Overview](ARCHITECTURE.md)
   - [Security Implementation](SAFETY.md)

---

## Support

If you encounter issues:

1. Check this troubleshooting guide
2. Review the [main README](../README.md)
3. Check [Architecture](ARCHITECTURE.md) for system overview
4. Open an issue with:
   - Your OS and Python version
   - Error message (without API key!)
   - Steps to reproduce

---

**Happy diagnosing! 🏥**
