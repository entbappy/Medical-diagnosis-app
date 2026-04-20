# Contributing to CliniSight

Thank you for your interest in contributing to CliniSight! This document provides guidelines and instructions for contributing to the project.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Development Workflow](#development-workflow)
4. [Coding Standards](#coding-standards)
5. [Testing](#testing)
6. [Documentation](#documentation)
7. [Submitting Changes](#submitting-changes)
8. [Review Process](#review-process)

---

## Code of Conduct

### Our Commitment

We are committed to providing a welcoming and inclusive environment for all contributors. We expect all community members to:

- Be respectful and inclusive
- Welcome feedback and criticism constructively
- Focus on discussions about code, not personalities
- Report unacceptable behavior to maintainers

### Unacceptable Behavior

- Harassment, discrimination, or hate speech
- Personal attacks or insults
- Trolling or intentionally disruptive behavior
- Publishing others' private information without consent
- Any form of abuse

---

## Getting Started

### Prerequisites

- Python 3.13+
- Git
- OpenAI API Key (for testing)
- Familiarity with FastAPI and Pydantic

### Fork & Clone

```bash
# 1. Fork the repository on GitHub
# (Click "Fork" button on GitHub)

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/medical-diagnosis-app.git
cd medical-diagnosis-app

# 3. Add upstream remote
git remote add upstream https://github.com/ORIGINAL_OWNER/medical-diagnosis-app.git

# 4. Verify remotes
git remote -v
# origin: your fork
# upstream: original repository
```

### Setup Development Environment

```bash
# 1. Create virtual environment
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Install development tools
pip install pytest pytest-cov black flake8 mypy

# 4. Setup pre-commit hooks (optional but recommended)
pip install pre-commit
pre-commit install

# 5. Create .env file
cp .env.example .env
# Edit .env and add your OpenAI API key
```

---

## Development Workflow

### Step 1: Create a Feature Branch

```bash
# Update main branch first
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name

# Naming conventions:
# feature/   - New feature
# bugfix/    - Bug fix
# docs/      - Documentation
# refactor/  - Code refactoring
# test/      - New tests
```

### Step 2: Make Changes

```bash
# Edit files
# Keep changes focused and logical

# Example structure:
# - One feature per branch
# - One logical commit per change
# - Clear, descriptive commit messages
```

### Step 3: Commit Changes

```bash
# Stage changes
git add .

# Commit with meaningful message
git commit -m "Add feature: brief description

Longer explanation of the change:
- What problem does it solve?
- How does it work?
- Why is this approach better?

Closes #123  # Reference GitHub issue
"
```

**Commit Message Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style (formatting)
- `refactor`: Code refactoring
- `perf`: Performance improvement
- `test`: Test additions
- `chore`: Build, CI, dependencies

**Example:**
```
feat(safety): add email leakage detection

Add pattern matching for email address detection
in the data leakage prevention layer. This prevents
accidental exposure of patient email addresses in
diagnosis responses.

- Added email regex pattern
- Extended data leakage test cases
- Updated safety validation documentation

Closes #42
```

### Step 4: Test Your Changes

```bash
# Run tests
pytest

# Check code style
black . --check
flake8 .

# Type checking
mypy .

# Or use all-in-one
pytest && black --check . && flake8 . && mypy .
```

### Step 5: Push Changes

```bash
# Push to your fork
git push origin feature/your-feature-name

# Or force push if you've rewritten history (use carefully!)
git push origin feature/your-feature-name --force-with-lease
```

### Step 6: Create Pull Request

1. Go to GitHub
2. Click "Create Pull Request" button
3. Fill in PR template:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Added unit tests
- [ ] Added integration tests
- [ ] All tests pass locally

## Checklist
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests pass (pytest, black, flake8)
- [ ] Commits are well-documented

## Related Issues
Closes #123
```

---

## Coding Standards

### Python Style Guide

Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) with these tools:

#### Black (Code Formatter)

```bash
# Format all Python files
black .

# Check without modifying
black . --check
```

**Configuration** (.github/workflows/black.yml or pyproject.toml):
```toml
[tool.black]
line-length = 88
target-version = ['py313']
```

#### Flake8 (Linter)

```bash
# Check for style issues
flake8 .

# With specific rules
flake8 . --max-line-length=88 --extend-ignore=E203,W503
```

#### MyPy (Type Checking)

```bash
# Type check all files
mypy .

# Strict mode
mypy . --strict
```

**Type Hints Example:**
```python
from typing import Optional, List, Dict
from pydantic import BaseModel

def extract_symptoms(
    text: str,
    max_symptoms: Optional[int] = None
) -> List[str]:
    """
    Extract symptoms from text.
    
    Args:
        text: Patient description
        max_symptoms: Maximum symptoms to return
        
    Returns:
        List of identified symptoms
    """
    symptoms: List[str] = []
    # Implementation...
    return symptoms
```

### Code Organization

```python
# 1. Imports (standard, third-party, local)
import json
import re
from typing import Optional, List

from fastapi import FastAPI
from pydantic import BaseModel

from functions.symptom_extractor import extract_symptoms

# 2. Constants
MAX_DESCRIPTION_LENGTH = 1000
SYMPTOM_CONFIDENCE_THRESHOLD = 0.5

# 3. Type definitions/models
class DiagnosisInput(BaseModel):
    description: str

# 4. Functions (with docstrings)
def process_diagnosis(data: DiagnosisInput) -> dict:
    """Process patient diagnosis request."""
    pass

# 5. Main execution
if __name__ == "__main__":
    pass
```

### Docstring Format (Google Style)

```python
def diagnose_patient(
    symptoms: List[str],
    include_pubmed: bool = True
) -> Dict[str, any]:
    """
    Generate medical diagnosis from symptoms.
    
    Provides AI-powered diagnosis suggestions using GPT-4
    with optional PubMed research article integration.
    
    Args:
        symptoms: List of patient symptoms
        include_pubmed: Whether to include PubMed articles
        
    Returns:
        Dictionary containing:
            - 'diagnosis': str - Diagnosis text
            - 'confidence': float - Confidence score (0-1)
            - 'pubmed_summary': str - Research summary
            
    Raises:
        ValueError: If symptoms list is empty
        APIError: If OpenAI API call fails
        
    Example:
        >>> diagnosis = diagnose_patient(['fever', 'headache'])
        >>> print(diagnosis['diagnosis'])
    """
    pass
```

### Variable Naming

```python
# ✓ Good
patient_symptoms = ["fever", "headache"]
is_diagnosis_valid = True
max_retry_attempts = 3

# ✗ Avoid
ps = ["fever", "headache"]
valid = True
max_retries = 3  # Use full word
```

---

## Testing

### Writing Tests

```python
# tests/test_symptom_extractor.py
import pytest
from functions.symptom_extractor import extract_symptoms

def test_extract_single_symptom():
    """Test extraction of single symptom."""
    result = extract_symptoms("I have a headache")
    assert "headache" in result

def test_extract_multiple_symptoms():
    """Test extraction of multiple symptoms."""
    text = "I have fever, headache, and nausea"
    result = extract_symptoms(text)
    assert len(result) >= 3

def test_extract_no_symptoms():
    """Test with no symptoms in text."""
    result = extract_symptoms("I feel fine")
    assert len(result) == 0

def test_case_insensitive():
    """Test case-insensitive symptom extraction."""
    assert "fever" in extract_symptoms("I have FEVER")

@pytest.mark.parametrize("text,expected", [
    ("fever", ["fever"]),
    ("headache and nausea", ["headache", "nausea"]),
])
def test_parametrized(text, expected):
    """Test with multiple inputs."""
    result = extract_symptoms(text)
    for symptom in expected:
        assert symptom in result
```

### Running Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_symptom_extractor.py

# Run specific test
pytest tests/test_symptom_extractor.py::test_extract_single_symptom

# With coverage
pytest --cov=functions --cov-report=html

# Verbose output
pytest -v

# Stop on first failure
pytest -x

# Show print statements
pytest -s
```

### Test Coverage

```bash
# Generate coverage report
pytest --cov=. --cov-report=html

# Check coverage percentage
pytest --cov=. --cov-report=term-missing
```

**Coverage Goals:**
- Minimum: 70% overall
- Critical paths: 90%+
- Security code: 100%

---

## Documentation

### Update Documentation for Changes

```bash
# If you modify functionality:
# 1. Update relevant .md file in docs/
# 2. Update API.md if API changes
# 3. Update ARCHITECTURE.md if structure changes
# 4. Update README.md if needed
```

### Documentation Standards

```markdown
# Title (H1)

Brief description of section.

## Subsection (H2)

### Deeper content (H3)

**Bold text** for emphasis

```python
# Code examples
def example():
    pass
```

- Bullet points
- With details

| Column 1 | Column 2 |
|----------|----------|
| Data     | Data     |
```

---

## Submitting Changes

### Before You Submit

- [ ] Code passes all tests (`pytest`)
- [ ] Code formatted with `black`
- [ ] No linting errors (`flake8`)
- [ ] Type hints present (`mypy`)
- [ ] Documentation updated
- [ ] Commits are logical and well-documented
- [ ] No sensitive data in commits

### Creating Pull Request

1. **Title:** Brief, descriptive
   ```
   Add symptom extraction for dizziness
   ```

2. **Description:** Detailed explanation
   ```markdown
   ## Changes
   - Added dizziness to symptom extraction
   - Updated regex patterns
   - Added test cases
   
   ## Motivation
   Dizziness is common symptom affecting diagnoses
   
   ## Testing
   - Added 4 test cases
   - All tests passing
   - Coverage: 92%
   
   Closes #42
   ```

3. **Link Issues:** Reference related issues
   ```
   Closes #42
   Related to #13
   ```

---

## Review Process

### Code Review Expectations

Reviews will cover:
- **Correctness:** Does the code work as intended?
- **Style:** Does it follow PEP 8 and project standards?
- **Tests:** Are changes well-tested?
- **Documentation:** Is documentation clear and complete?
- **Security:** Are there potential security issues?
- **Performance:** Are there performance implications?

### Responding to Feedback

```bash
# Make requested changes
# Commit with clear message
git commit -m "address review feedback: description"

# No need to force-push or rebase for minor changes
# Squash only if requested

# Push changes
git push origin feature/your-feature-name
```

### Approval & Merging

Requirements for merge:
- ✅ Passes all checks (CI/CD)
- ✅ At least 1 approval from maintainer
- ✅ No requested changes pending
- ✅ Documentation complete

---

## Project Structure

```
medical-diagnosis-app/
├── functions/              # Core modules
│   ├── __init__.py
│   ├── symptom_extractor.py
│   ├── diagnosis_symptoms.py
│   ├── pubmed_articles.py
│   └── summerize_pubmed.py
├── tests/                  # Test files
│   ├── test_symptom_extractor.py
│   ├── test_diagnosis_engine.py
│   ├── test_pubmed.py
│   └── test_safety.py
├── docs/                   # Documentation
├── workflows/              # Mermaid diagrams
├── app.py                  # FastAPI application
├── guardrails_evaluation.py # Safety tests
├── requirements.txt        # Dependencies
├── pyproject.toml         # Project config
└── README.md              # Main README
```

---

## Common Issues

### Issue: "ModuleNotFoundError"

```bash
# Solution: Install package in editable mode
pip install -e .

# Or ensure PYTHONPATH includes project
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
```

### Issue: Tests fail locally but pass in CI

```bash
# Run in same environment as CI
python -m pytest  # Instead of pytest
python -m black . # Instead of black
python -m flake8  # Instead of flake8
```

### Issue: API key errors in tests

```bash
# Create test .env
cp .env .env.test

# Set test API key
echo "OPENAI_API_KEY=test-key-12345" >> .env.test

# Use in test
import os
os.environ['OPENAI_API_KEY'] = 'test-key'
```

---

## Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Python PEP 8](https://www.python.org/dev/peps/pep-0008/)
- [Pytest Documentation](https://docs.pytest.org/)
- [Git Workflow](https://git-scm.com/book/en/v2)
- [Semantic Versioning](https://semver.org/)

---

## Questions?

- Open a GitHub Issue for questions
- Check existing issues first
- Ask in pull request discussions
- Contact maintainers

---

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- GitHub contributors page
- Release notes

---

**Thank you for contributing to CliniSight! 🙏**

---

Last updated: 2026-04-20
