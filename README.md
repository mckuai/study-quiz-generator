# Study Assistant for Quiz Question Generation

Final project for the **Introduction to LangChain for Agentic AI** course by Analytics Vidhya. It ties together the main LangChain concepts from the course — prompt templates, LCEL chains, and output parsers — into a working pipeline that actually does something useful.

## What it does

You give it a PDF (study notes, a textbook chapter, whatever) and it:

1. **Summarizes** the content into bullet points grouped by topic, so the next step gets clean input instead of raw PDF text.
2. **Generates multiple-choice quiz questions** from that summary — each with 4 options and the correct answer marked. The output is structured JSON via a `PydanticOutputParser`, so it's easy to work with programmatically.

No vector databases, no retrieval, no external memory. Just two sequential LCEL chains, which is what the course focused on.

## Why Ollama instead of OpenAI

The course examples use `ChatOpenAI` with `gpt-4o-mini`, but I went with running a local model through Ollama (`qwen2.5:7b`) instead. A few reasons:

- **No API costs** — I can run the notebook as many times as I want while experimenting without worrying about token usage adding up.
- **No API key management** — nothing to leak, no `.env` files to deal with, no risk of accidentally committing a secret. One less thing to worry about.
- **Works offline** — the whole pipeline runs on my machine, no internet needed after pulling the model once.
- **Privacy** — the study material never leaves my computer. Doesn't matter much for a course assignment, but it's a good habit.
- **Reproducibility** — anyone who pulls the same Ollama model gets the same setup. No account signup, no billing, no rate limits.

The LangChain side of things is identical — `ChatOllama` is a drop-in replacement for `ChatOpenAI`, same LCEL patterns, same prompt templates, same parsers. The course says "ChatOpenAI or equivalent" and this is exactly that.

## Architecture

```
PDF Document
     |
     v
+------------------+
|  PyPDF2 Loader   |
+--------+---------+
         |  raw text
         v
+------------------------------+
|  LCEL Chain 1: Summarizer    |
|  ChatPromptTemplate | LLM | StrOutputParser
+--------+---------------------+
         |  bullet-point summary
         v
+--------------------------------------+
|  LCEL Chain 2: Quiz Generator        |
|  PromptTemplate | LLM | PydanticOutputParser
+--------+-----------------------------+
         |  structured quiz (Pydantic model)
         v
     Quiz Output
```

Both chains follow the same pattern: define a prompt template, pipe it into the LLM, pipe that into a parser. The first chain uses `ChatPromptTemplate` + `StrOutputParser` for plain text output. The second uses `PromptTemplate` + `PydanticOutputParser` for structured JSON.

## Project structure

```
study-assistant-quiz-generator/
|-- data/
|   +-- PukOZpvRByjDxhJWCvbO_Prompt Engineering (1).pdf  # Course-provided PDF
|-- Study_Assistant_Quiz_Generator.ipynb  # Main notebook
|-- pyproject.toml                # Dependencies (managed with uv)
|-- .gitignore
+-- README.md
```

## How to run it

### Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com/) installed locally
- [uv](https://docs.astral.sh/uv/) for dependency management (or just use the `!pip install` cells in the notebook)

### Setup

1. Clone the repo and cd into it.

2. Pull the model and start Ollama:
   ```bash
   ollama pull qwen2.5:7b
   ollama serve
   ```

3. Install dependencies and launch the notebook:
   ```bash
   uv sync
   uv run jupyter notebook
   ```

4. Open `Study_Assistant_Quiz_Generator.ipynb` and run the cells in order.

### Using your own material

Swap the PDF in `data/` for anything you want to study, update `PDF_PATH` in the notebook, and run it. You can also change `num_questions` — the default is 5 but the notebook shows an example with 10.

## Tech stack

| Component | Purpose |
|-----------|---------|
| LangChain 0.3.26 | LCEL chains, prompt templates, output parsers |
| langchain-ollama 0.3.10 | ChatOllama wrapper for local model inference |
| PyPDF2 | PDF text extraction |
| Pydantic | Structured output validation |
| python-dotenv | Environment variable loading |
| pandas | DataFrame display for quiz results |

## LangChain concepts used

- **LCEL pipe syntax** (`prompt | llm | parser`)
- **ChatPromptTemplate** for the summarization chain
- **PromptTemplate** for the quiz generation chain
- **StrOutputParser** for plain text output
- **PydanticOutputParser** for structured JSON output
- **ChatOllama** as the LLM backbone (`qwen2.5:7b`, `temperature=0.0`)

## Sample output

```
Q1. Which technique in Prompt Engineering involves providing examples to guide the model?
   a) Zero-shot prompting
   b) Few-shot prompting
   c) Chain-of-thought prompting
   d) Role-based prompting
   Answer: b) Few-shot prompting

Q2. What is a potential challenge that can lead to the model generating incorrect
    but plausible information?
   a) Prompt sensitivity
   b) Hallucinations
   c) Scalability
   d) Security
   Answer: b) Hallucinations
```

Output varies between runs but the structure is always consistent thanks to the Pydantic parser.

## Course context

Built as part of the [Introduction to LangChain for Agentic AI](https://courses.analyticsvidhya.com/courses/introduction-to-langchain-for-agentic-ai) course on Analytics Vidhya.
