# ResearchAgent

ResearchAgent is a multi-agent research assistant that searches the web, reads the
most relevant sources, writes a structured report, and critiques the generated
content. It provides both a modern Streamlit interface and a command-line pipeline.

## Features

- Searches the web for recent, relevant information with Tavily
- Scrapes and extracts readable article content from source URLs
- Generates a structured research report with LangChain and Groq
- Critiques the report for accuracy, strengths, weaknesses, and improvement areas
- Displays live pipeline progress in the Streamlit UI
- Downloads the final report as a Markdown file
- Includes a direct Python CLI pipeline

## Tech Stack

| Category | Technology |
| --- | --- |
| Language | Python 3.11 |
| Agent orchestration | LangChain |
| LLM provider | Groq |
| LLM model | `openai/gpt-oss-120b` |
| Web search | Tavily |
| Web scraping | Requests, Beautiful Soup, Readability, Trafilatura |
| Web interface | Streamlit |
| Configuration | python-dotenv |
| Terminal output | Rich |

## Architecture

The project is organized as a four-stage research pipeline:

```text
Research topic
      |
      v
[1] Search Agent ----> Tavily web search
      |
      v
[2] Reader Agent ----> URL scraping and text extraction
      |
      v
[3] Writer Chain ----> Structured Markdown report
      |
      v
[4] Critic Chain ----> Score and constructive feedback
```

- **Search Agent:** Uses a LangChain agent and the Tavily search tool to collect
  recent titles, URLs, and snippets.
- **Reader Agent:** Chooses a relevant source and extracts clean content with
  Trafilatura, Readability, or Beautiful Soup.
- **Writer Chain:** Combines search findings and scraped content into a report.
- **Critic Chain:** Evaluates the report and returns a score, strengths,
  areas to improve, and a final verdict.

### Project Structure

```text
.
|-- app.py                     # Streamlit application
|-- main.py                    # Command-line pipeline example
|-- requirements.txt           # Python dependencies
|-- src/
|   |-- agents/
|   |   `-- agents.py          # LLM, agents, writer, and critic chains
|   |-- pipelines/
|   |   `-- pipeline.py        # End-to-end pipeline orchestration
|   `-- tools/
|       `-- tools.py           # Tavily search and web scraping tools
`-- README.md
```

## Prerequisites

- Python 3.11
- Conda or Python `venv`
- A Groq API key
- A Tavily API key

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/laleethsai/Multi-Agent-LangChain-Research-System.git
cd Multi-Agent-LangChain-Research-System
```

### 2. Create and activate a virtual environment

Using Conda:

```bash
conda create -n langagent python=3.11 -y
conda activate langagent
```

Or using Python `venv`:

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Do not commit `.env` or expose API keys in source code. The repository's
`.gitignore` already excludes environment files.

## Usage

### Streamlit web application

Start the application:

```bash
streamlit run app.py
```

Open the local URL shown by Streamlit, enter a research topic, and run the
pipeline. Raw search output and scraped content are available in expandable
sections, while the final report and critic feedback are shown directly in the UI.

### Command-line pipeline

Run the sample topic defined in `main.py`:

```bash
python main.py
```

To run a custom topic from Python:

```python
from src.pipelines.pipeline import run_research_pipeline

result = run_research_pipeline("The impact of AI on the future of work")
print(result["report"])
print(result["feedback"])
```

## Environment Variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `GROQ_API_KEY` | Yes | Authenticates requests to Groq |
| `TAVILY_API_KEY` | Yes | Authenticates Tavily web searches |

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes with a clear message.
4. Push the branch and open a pull request.

Please keep changes focused and test the Streamlit UI or pipeline before
submitting a pull request.

## License

This project is licensed under the
[Apache License 2.0](LICENSE).
