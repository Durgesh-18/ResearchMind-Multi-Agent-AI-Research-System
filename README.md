# ResearchMind – Multi-Agent AI Research System

ResearchMind is a **multi-agent AI research assistant** built using the LangChain ecosystem, OpenAI models, and Tavily search.  
The system automatically performs:

1. **Web Research** → Finds reliable and recent information  
2. **Content Reading** → Scrapes and extracts detailed content from URLs  
3. **Report Writing** → Generates a structured research report  
4. **Report Critique** → Reviews and scores the generated report  

The project also includes a modern **Streamlit UI** for interactive usage.

---

#  Features

- Multi-agent architecture using LangChain agents
- Tavily-powered web search
- URL scraping using BeautifulSoup
- AI-generated research reports
- AI critic agent for feedback and scoring
- Modern Streamlit interface
- Modular pipeline design
- Environment-variable based API key management

---

#  System Architecture

The project uses four main components:

## 1. Search Agent
Uses Tavily search to gather:
- Titles
- URLs
- Snippets

from recent and reliable web sources.

### Tool Used
- `web_search()`

---

## 2. Reader Agent
Chooses a relevant URL from search results and scrapes detailed content.

### Tool Used
- `scrape_url()`

The scraper:
- Removes scripts/styles/navigation clutter
- Extracts clean readable text
- Returns summarized webpage content

---

## 3. Writer Chain
Generates a professional research report using:
- Search results
- Scraped content

### Report Structure
- Introduction
- Key Findings
- Conclusion
- Sources

---

## 4. Critic Chain
Reviews the generated report and provides:
- Score out of 10
- Strengths
- Weaknesses
- Final verdict

---

# 📂 Project Structure

```bash
Multi-agent-research-system/
│
├── agents.py          # Builds agents and LLM chains
├── tools.py           # Search + scraping tools
├── pipeline.py        # Main research workflow
├── app.py             # Streamlit frontend
├── requirements.txt   # Dependencies
└── .env               # API keys
```

---

# ⚙️ Tech Stack

## AI / LLM
- LangChain
- OpenAI GPT-4o-mini

## Search
- Tavily API

## Frontend
- Streamlit

## Web Scraping
- BeautifulSoup
- Requests

## Utilities
- Python Dotenv
- Rich Logging

---

#  Pipeline Flow

```text
User Topic
    ↓
Search Agent
    ↓
Reader Agent
    ↓
Writer Chain
    ↓
Critic Chain
    ↓
Final Research Report + Feedback
```

---

#  Installation

## 1. Clone the Repository

```bash
git clone https://github.com/yourusername/multi-agent-research-system.git
cd multi-agent-research-system
```

---

## 2. Create Virtual Environment

### Windows
```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS
```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

#  Environment Variables

Create a `.env` file in the root directory.

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

---

#  Running the Project

## Run Streamlit App

```bash
streamlit run app.py
```

---

## Run Terminal Pipeline

```bash
python pipeline.py
```

You will be prompted to enter a research topic.

Example:

```text
Enter a research topic:
Future of Quantum Computing
```

---

#  Example Workflow

## Input
```text
Artificial General Intelligence
```

## System Actions
1. Searches latest information
2. Scrapes relevant sources
3. Generates detailed report
4. Critiques report quality

## Output
- Research report
- AI-generated evaluation
- Source references

---

#  Core Components Explained

# agents.py

Contains:
- LLM initialization
- Search agent
- Reader agent
- Writer chain
- Critic chain

### Model Used
```python
ChatOpenAI(model="gpt-4o-mini", temperature=0)
```

---

# tools.py

Defines custom LangChain tools.

## web_search()
Uses Tavily API to:
- Search the internet
- Return top 5 results
- Extract snippets and URLs

## scrape_url()
Uses:
- Requests
- BeautifulSoup

to clean and extract webpage content.

---

# pipeline.py

Orchestrates the entire workflow.

### Steps
1. Search execution
2. URL scraping
3. Report generation
4. Critic review

Returns a dictionary containing:
```python
{
    "search_results": ...,
    "scraped_content": ...,
    "report": ...,
    "feedback": ...
}
```

---

#  Streamlit UI

The Streamlit interface includes:
- Modern dark theme
- Animated styling
- Interactive input fields
- Pipeline visualization
- Research result rendering

The UI is heavily customized with CSS for a polished appearance.

---

#  Key Design Decisions

## Modular Agent Design
Each task is separated into specialized agents/chains.

Benefits:
- Easier debugging
- Better scalability
- Clear separation of responsibilities

---

## Tool-Based Architecture
LangChain tools make external actions reusable and extensible.

Future tools could include:
- PDF parsing
- YouTube transcript extraction
- Database retrieval
- Arxiv paper search

---

## Critic Feedback Loop
The critic chain improves reliability by evaluating:
- Clarity
- Completeness
- Research quality

This creates a lightweight self-review mechanism.

---

#  Current Limitations

- Scrapes only one selected URL deeply
- No memory across sessions
- No citation validation
- Limited error handling for blocked websites
- Depends on external APIs

---

# 🔮 Future Improvements

Potential upgrades:
- Multi-source scraping
- PDF & research paper support
- Vector database integration
- Agent memory
- Autonomous source selection
- Research summarization dashboard
- Export to PDF/Markdown
- Multi-model support

---

#  Error Handling

The scraper includes:
- Timeout protection
- Exception handling
- User-agent headers

Example:
```python
requests.get(url, timeout=8)
```

---

#  Dependencies

Main libraries used:

```text
langchain
langchain-openai
openai
streamlit
beautifulsoup4
requests
tavily-python
python-dotenv
```

---

#  Contributing

Contributions are welcome.

You can improve:
- Agent reasoning
- UI/UX
- Source reliability
- Research depth
- Performance optimization

---

# 📄 License

This project is open-source and available under the MIT License.

---

# 👨‍💻 Author

Built as a modular AI research automation system using:
- LangChain
- OpenAI
- Streamlit
- Tavily Search

