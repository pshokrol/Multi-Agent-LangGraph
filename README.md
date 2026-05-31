#  Multi-Agent Content Writer — LangGraph

A multi-agent system built with LangGraph that acts as a smart content assistant.
The system automatically routes user requests to the right agent based on the type of content needed.

---

##  Architecture

```
                 ┌→ SEO Blog Writer ↔ tools (loop)
User → Router ───┼→ X/Twitter Writer ↔ tools (loop)
                 └→ General Handler → END
```

---

##  Agents

| Agent | Purpose | Tools |
|---|---|---|
| **Router** | Classifies user input into the right agent | None |
| **SEO Blog Writer** | Writes long-form SEO blog posts | `research_tool` + `internet_search_tool` |
| **X/Twitter Writer** | Writes short viral tweets (<280 chars) | `internet_search_tool` |
| **General Handler** | Answers questions and greetings | None |

---

##  Tools

| Tool | Purpose | Cost |
|---|---|---|
| `research_tool` | Deep research — articles, papers, references | Heavy (1-2 calls max) |
| `internet_search_tool` | Quick search — keywords, trends, hashtags | Light (multiple calls OK) |

---

##  Tech Stack

- **LangGraph** — Multi-agent graph orchestration
- **LangChain** — LLM framework
- **OpenAI GPT-4o-mini** — Language model
- **MemorySaver** — Conversation persistence

---

##  Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YOUR-USERNAME/multi-agent-langgraph.git
```

### 2. Install dependencies
```bash
pip install langgraph langchain langchain-openai langchain-core
```

### 3. Set your OpenAI API key
```python
import os
os.environ["OPENAI_API_KEY"] = "sk-..."
```

### 4. Run the notebook
Open `Multi_Agent_Systems.ipynb` in Jupyter or Google Colab and run all cells.

---

##  Test Cases

###  SEO Blog Writer
```
Input:  "Write a blog post about multi-agent AI systems"
Output: Full structured blog post with H2 headings, stats, and CTA
```

###  X/Twitter Writer
```
Input:  "Write a tweet about our new AI product launch"
Output: 3 punchy tweet options with emojis and hashtags
```

###  General Handler
```
Input:  "Hello! What can you help me with?"
Output: Friendly conversational response with memory
```

---

##  Key Concepts

### Tool-Calling Loop
Each agent runs in an autonomous loop:
1. LLM decides which tool to call
2. Tool runs and returns result
3. LLM uses result to decide next step
4. Loop breaks when LLM has enough information
5. Final content is generated

### Persistence & Memory
- `MemorySaver` checkpointer saves conversation state
- `thread_id` identifies each conversation
- Same `thread_id` = remembers previous messages
- Different `thread_id` = fresh new conversation

---

##  Project Structure

```
multi-agent-langgraph/
│
├── Multi_Agent_Systems.ipynb   # Main notebook
└── README.md                   # This file
```

---

##  Security Note
Never hardcode your API key in the notebook.
Use environment variables or Google Colab Secrets instead.

---

##  Resources

- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [LangChain Documentation](https://python.langchain.com/)
- [OpenAI API](https://platform.openai.com/)
