# PubMed Integration Workflow

Detailed workflow for fetching and summarizing medical research articles from PubMed.

## PubMed Integration Pipeline

```mermaid
flowchart TD
    Start["Symptoms: ['fever', 'headache']"] -->|Step 1| Query["<b>Query Construction</b><br/>Join symptoms<br/>'fever headache'"]
    
    Query -->|Step 2| API["<b>PubMed API Call</b><br/>https://pubmed.ncbi.nlm.nih.gov<br/>Search terms: fever headache"]
    
    API -->|HTTP Request| PubMed["<b>PubMed Server</b><br/>NCBI Database"]
    
    PubMed -->|Search Results| Results["<b>Article IDs Found</b><br/>ID1: 12345678<br/>ID2: 23456789<br/>ID3: 34567890"]
    
    Results -->|Step 3| Fetch["<b>Fetch Article Data</b><br/>- Title<br/>- Authors<br/>- Abstract<br/>- Full text (if available)"]
    
    Fetch -->|Step 4| Parse["<b>Parse & Format</b><br/>Extract relevant data<br/>Combine into text"]
    
    Parse -->|Step 5| Content["<b>Article Content</b><br/>~3000+ characters<br/>Multiple articles"]
    
    Content -->|Step 6| Truncate["<b>Truncate Content</b><br/>Use first 3000 chars<br/>for summarization"]
    
    Truncate -->|Step 7| Summarize["<b>Text Summarization</b><br/>Call GPT-4<br/>Prompt: 'Summarize...'"]
    
    Summarize -->|API Call| OpenAI["<b>OpenAI API</b><br/>GPT-4 Model"]
    
    OpenAI -->|Summary| Summary["<b>Generated Summary</b><br/>2-3 sentences<br/>Key findings"]
    
    Summary -->|Step 8| Return["<b>Return Result</b><br/>pubmed_summary: '...'"]
    
    Return --> End["<b>End</b>"]
    
    style Start fill:#e3f2fd
    style PubMed fill:#f3e5f5
    style OpenAI fill:#f3e5f5
    style Summary fill:#e8f5e9
    style End fill:#e8f5e9
```

## Step-by-Step Details

### Step 1: Query Construction

```python
def construct_query(symptoms: list[str]) -> str:
    """
    Convert symptom list to PubMed search query
    
    Input: ["fever", "headache"]
    Process: Join with spaces or AND operators
    Output: "fever headache" or "fever AND headache"
    """
    query = " ".join(symptoms)
    return query
```

**Query Examples:**
```
Input symptoms: ["fever", "headache"]
Query: "fever headache"

Input symptoms: ["influenza", "antiviral"]
Query: "influenza antiviral"

Input symptoms: ["COVID-19", "treatment"]
Query: "COVID-19 treatment"
```

---

### Step 2: PubMed API Request

#### NCBI PubMed API

```
Base URL: https://pubmed.ncbi.nlm.nih.gov/

Endpoint: /search/
Parameters:
  - term: Search query
  - retmax: Max results (default 20)
  - sort: Sort order (relevance)
  - format: Response format (json)

Example:
https://pubmed.ncbi.nlm.nih.gov/search/?term=fever+headache&retmax=10
```

#### Request Implementation

```python
import requests
from bs4 import BeautifulSoup

def fetch_pubmed_articles_with_metadata(query: str) -> str:
    """
    Fetch medical articles from PubMed
    
    Process:
    1. Construct API URL
    2. Make HTTP request
    3. Parse response
    4. Extract article information
    5. Return formatted text
    """
    
    url = f"https://pubmed.ncbi.nlm.nih.gov/?term={query}"
    
    try:
        response = requests.get(url, timeout=10)
        response.raise_for_status()  # Check for errors
        
        # Parse HTML response
        soup = BeautifulSoup(response.content, 'lxml')
        
        # Extract article information
        articles = extract_articles(soup)
        
        # Format results
        formatted = format_articles(articles)
        
        return formatted
        
    except requests.exceptions.RequestException as e:
        print(f"Error fetching PubMed articles: {e}")
        return ""
```

**Error Handling:**
```
❌ Network timeout: Return empty string
❌ Invalid query: Return empty results
❌ Rate limited: Retry with backoff
✓ Success: Return formatted articles
```

---

### Step 3 & 4: Parse & Format Articles

```python
def extract_articles(soup) -> list[dict]:
    """
    Extract article metadata from PubMed page
    
    Extracts:
    - Article title
    - Authors
    - Publication date
    - Abstract
    """
    
    articles = []
    
    # Find article containers
    article_divs = soup.find_all('div', class_='docsum')
    
    for div in article_divs[:3]:  # Limit to top 3
        
        # Extract title
        title = div.find('a', class_='docsum-title')
        title_text = title.text if title else "Unknown"
        
        # Extract authors
        authors = div.find('span', class_='docsum-authors')
        authors_text = authors.text if authors else "Unknown"
        
        # Extract abstract
        abstract = div.find('p', class_='docsum-snippet')
        abstract_text = abstract.text if abstract else "No abstract"
        
        article = {
            "title": title_text,
            "authors": authors_text,
            "abstract": abstract_text,
            "full_text": abstract_text  # In real implementation, fetch full text
        }
        
        articles.append(article)
    
    return articles

def format_articles(articles: list[dict]) -> str:
    """
    Format articles into readable text
    """
    
    formatted = []
    
    for i, article in enumerate(articles, 1):
        text = f"""
        ARTICLE {i}:
        Title: {article['title']}
        Authors: {article['authors']}
        Abstract: {article['abstract']}
        ---
        """
        formatted.append(text)
    
    return "\n".join(formatted)
```

**Output Example:**
```
ARTICLE 1:
Title: Influenza Diagnosis and Treatment Strategies
Authors: Smith J, Johnson A, Williams B
Abstract: This study examines modern approaches to flu diagnosis...
---

ARTICLE 2:
Title: Antiviral Medications for Acute Respiratory Illness
Authors: Brown C, Davis D, Miller E
Abstract: Recent advances in antiviral therapy have shown...
---

ARTICLE 3:
Title: Fever Management in Primary Care
Authors: Wilson F, Taylor G, Anderson H
Abstract: Fever is a common symptom in clinical practice...
---
```

---

### Step 5: Content Truncation

```python
def truncate_content(text: str, max_chars: int = 3000) -> str:
    """
    Limit content for summarization
    
    Reason:
    - Reduce API costs (GPT-4 charges per token)
    - Faster processing
    - Summarize key information only
    """
    
    if len(text) <= max_chars:
        return text
    
    # Truncate to max_chars
    truncated = text[:max_chars]
    
    # Find last complete sentence
    last_period = truncated.rfind('.')
    if last_period > max_chars * 0.8:  # If last period is recent
        truncated = truncated[:last_period + 1]
    
    return truncated

# Example
content = "Article 1: ... " * 1000  # Very long text
truncated = truncate_content(content)
# Result: First 3000 chars of content
```

---

### Step 6: GPT-4 Summarization

```python
def summarize_text(text: str) -> str:
    """
    Summarize medical text using GPT-4
    
    Process:
    1. Create summarization prompt
    2. Call OpenAI API
    3. Extract and return summary
    """
    
    from openai import OpenAI
    import os
    
    client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
    
    prompt = f"""
    Summarize the following medical research articles in 2-3 concise sentences. 
    Focus on key findings and treatment recommendations. 
    Use language suitable for general audience.
    
    Articles:
    {text}
    """
    
    response = client.chat.completions.create(
        model="gpt-4",
        messages=[
            {
                "role": "system",
                "content": "You are a medical research summarizer. Create clear, accurate summaries."
            },
            {
                "role": "user",
                "content": prompt
            }
        ],
        temperature=0.5,  # Lower temperature = more factual
        max_tokens=500    # Limit output length
    )
    
    summary = response.choices[0].message.content.strip()
    return summary
```

**Prompt Engineering:**
```
✓ Good:
"Summarize in 2-3 sentences. Focus on key findings."

✗ Bad:
"Summarize the articles"
(Too vague, may produce long summary)

✓ Better:
"Summarize the following medical articles in 2-3 
 concise sentences for a non-medical audience. 
 Include treatment recommendations."
```

---

## PubMed Search Strategies

### Basic Search

```
Query: "fever"
Results: Articles about fever (thousands)
```

### Advanced Search (Boolean)

```
Query: "fever AND headache"
Results: Only articles mentioning both

Query: "influenza AND (treatment OR therapy)"
Results: Articles about influenza treatment

Query: "fever NOT malaria"
Results: Fever articles excluding malaria
```

### Field-Specific Search

```
Query: "fever[Title]"
Results: Only fever in title

Query: "influenza[Title/Abstract]"
Results: Influenza in title or abstract

Query: "2024[Publication Date]"
Results: Only 2024 publications
```

---

## API Response Handling

### Successful Response

```python
# Response from PubMed
response_html = """
<div class="docsum">
  <a class="docsum-title" href="...">
    Influenza Treatment Guidelines
  </a>
  <span class="docsum-authors">
    Smith J et al.
  </span>
  <p class="docsum-snippet">
    Recent studies show antiviral effectiveness...
  </p>
</div>
...
"""

# Parsed articles
articles = [
    {
        "title": "Influenza Treatment Guidelines",
        "authors": "Smith J et al.",
        "abstract": "Recent studies show..."
    },
    ...
]
```

### Error Responses

```python
# Network error
requests.exceptions.Timeout
→ Action: Retry with exponential backoff

# Rate limited
HTTP 429
→ Action: Wait before next request

# Invalid query
Empty results
→ Action: Return empty summary or fallback text
```

---

## Performance Optimization

### Caching

```python
from functools import lru_cache
import json

@lru_cache(maxsize=100)
def cached_fetch(query: str) -> str:
    """Cache PubMed results"""
    return fetch_pubmed_articles_with_metadata(query)

# Test
summary1 = cached_fetch("fever headache")  # Fetches from API
summary2 = cached_fetch("fever headache")  # Returns from cache ✓
```

### Parallel Requests (for multiple queries)

```python
import concurrent.futures
import requests

def fetch_multiple(queries: list[str]) -> list[str]:
    """Fetch multiple queries in parallel"""
    
    with concurrent.futures.ThreadPoolExecutor(max_workers=3) as executor:
        results = list(executor.map(
            fetch_pubmed_articles_with_metadata,
            queries
        ))
    
    return results

# Usage
queries = ["fever", "headache", "nausea"]
results = fetch_multiple(queries)
```

### Lazy Summarization (Future)

```python
async def fetch_and_summarize_async(query: str) -> str:
    """Async fetch and summarize"""
    
    # Fetch articles
    articles = await fetch_articles_async(query)
    
    # Summarize asynchronously
    summary = await summarize_async(articles)
    
    return summary

# Faster when combined with async diagnosis generation
```

---

## Quality Assurance

### Testing PubMed Integration

```python
import pytest

def test_fetch_articles():
    """Test article fetching"""
    result = fetch_pubmed_articles_with_metadata("fever")
    assert len(result) > 0
    assert "fever" in result.lower()

def test_summarization():
    """Test summarization quality"""
    text = "Fever is elevated temperature..." * 100
    summary = summarize_text(text)
    assert len(summary) < len(text)  # Should be shorter
    assert len(summary) > 20  # Should be meaningful

def test_empty_query():
    """Test with empty query"""
    result = fetch_pubmed_articles_with_metadata("")
    assert result == "" or result is None

# Run tests
pytest tests/test_pubmed.py -v
```

---

## Integration with Complete Workflow

```mermaid
flowchart LR
    Symptoms["Symptoms<br/>['fever']"] -->|Query| PubMed["PubMed API"]
    PubMed -->|Articles| Format["Format Articles"]
    Format -->|Truncate| Truncate["3000 chars"]
    Truncate -->|Summarize| GPT4["GPT-4"]
    GPT4 -->|Summary| Result["pubmed_summary<br/>in response"]
    
    style Symptoms fill:#e3f2fd
    style Result fill:#e8f5e9
```

---

## Future Enhancements

1. **Cross-Reference Integration**
   - Link to PubMed ID
   - Citation metadata
   - Impact factor

2. **Filtered Searches**
   - Recent publications only
   - High-impact journals
   - Peer-reviewed only

3. **Multi-language Support**
   - Fetch articles in multiple languages
   - Translate key findings

4. **Structured Data Extraction**
   - Study design
   - Sample size
   - Statistical significance

---

**For symptom extraction, see** [symptom_extraction_flow.md](symptom_extraction_flow.md)

**For complete workflow, see** [diagnosis_flow.md](diagnosis_flow.md)

---
