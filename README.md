# 🔬 ResearchMind – Multi-Agent AI Research System
📌 Project Overview

ResearchMind is a multi-agent AI system designed to automate the process of research, content extraction, and report generation. The system uses multiple specialized AI agents that collaborate to transform raw web data into structured, high-quality research reports.

The goal of this project is to demonstrate how LLM-powered agents can work together in a pipeline to simulate real-world research workflows.

📊 System Architecture

The system consists of four core components:

Search Agent – Collects relevant and recent information from the web
Reader Agent – Extracts and processes detailed content from selected sources
Writer Agent – Generates a structured research report
Critic Agent – Evaluates the report and provides feedback with a score

⚙️ Project Workflow
1. Search Phase
Retrieves relevant articles and sources using a web search tool
2. Content Extraction
Scrapes and cleans content from selected URLs
3. Report Generation
Converts collected information into:
Introduction
Key Findings
Conclusion
Sources
4. Evaluation
Critic agent analyzes the report and provides:
Score
Strengths
Areas of improvement

🚀 Features
Multi-agent collaboration system
Automated web search and scraping
Structured report generation
Built-in AI evaluation (critic system)
Interactive Streamlit UI

🛠️ Tech Stack
Python 🐍
LangChain
Mistral AI
Tavily API
Streamlit
BeautifulSoup

📂 Project Structure
├── app.py
├── agents.py
├── pipeline.py
├── tools.py
├── requirements.txt
├── .env.example
└── README.md

▶️ How to Run
pip install -r requirements.txt

Create a .env file and add your API keys:

TAVILY_API_KEY=your_api_key
MISTRAL_API_KEY=your_api_key

Run the app:

streamlit run app.py

📈 Key Learnings
Designing multi-agent AI systems
Prompt engineering for structured outputs
Integrating LLMs with real-world tools (search + scraping)
Building interactive AI applications with Streamlit

🔗 Future Improvements
Add memory (RAG / vector database)
Improve source ranking and selection
Deploy as a web app
Add real-time streaming responses

👤 Author

Kunal Droch

📌 About

AI-powered multi-agent research system that automates web search, content extraction, report generation, and evaluation using LangChain and LLMs.
