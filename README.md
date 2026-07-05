# Blog Writing Agent

An AI-powered blog writing agent built with LangGraph and LangChain, orchestrating a multi-step pipeline — routing, research, planning, parallel section drafting, and merging — to generate long-form technical blog posts from a single topic prompt. Includes a Streamlit GUI for running and reviewing generations.

# Features
•	Smart routing — automatically decides whether a topic needs web research (closed_book, hybrid, or open_book mode) before writing.
•	Web research — pulls and synthesizes evidence via Tavily Search when the topic needs current information.
•	Structured planning — generates a detailed outline (title, audience, tone, tasks) using Pydantic-validated structured outputs.
•	Parallel section writing — fans out each planned section to independent worker LLM calls via LangGraph's Send API.
•	Evidence-grounded citations — sections requiring research cite only provided evidence URLs, avoiding hallucinated claims.
•	Markdown output — final blog is merged and saved as a clean .md file.
•	Streamlit UI — run generations, inspect the plan/evidence/logs, preview markdown, and download the result — all from a browser.
•	Past blogs browser — reload any previously generated .md file from the sidebar.

# Architecture

<img width="160" height="630" alt="image" src="https://github.com/user-attachments/assets/a5f585e0-ed3b-4df2-8e66-0541257b11bc" />



Stage	             Node                                         	Description
1	              router_node                                  	Decides needs_research, mode, and search queries
2	             research_node	                                Runs Tavily searches, synthesizes into structured EvidenceItems
3	             orchestrator_node	                            Produces a full blog Plan (title, tone, audience, tasks)
4              	fanout / worker_node	                   Writes each section in parallel, grounded in evidence when required
5              	merge_content	                             Combines all sections into one markdown document
6	              save_final	                              Writes the final .md file to disk


# Tech Stack
•	LangGraph — stateful graph orchestration for the multi-step pipeline
•	LangChain — LLM interface, structured outputs, prompt messages
•	Groq (langchain-groq) — fast LLM inference (llama-3.3-70b-versatile)
•	Tavily (langchain-tavily) — web search for research grounding
•	Pydantic — schema validation for plans, tasks, and evidence
•	Streamlit — web UI for running and reviewing generations


# Requirements
streamlit
langgraph
langchain-core
langchain-groq
langchain-tavily
pydantic
python-dotenv
pandas
Install with:
pip install streamlit langgraph langchain-core langchain-groq langchain-tavily pydantic python-dotenv pandas

# Environment Setup
Create a .env file in the project root:
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
•	GROQ_API_KEY (required) — get one free at console.groq.com
•	TAVILY_API_KEY (optional) — needed only for hybrid/open_book research modes; get one free at tavily.com
 Never commit your .env file. Add it to .gitignore.
 
# Usage
1.	Clone the repo and install dependencies:
2.	git clone <your-repo-url>
3.	cd <your-repo-folder>
4.	pip install -r requirements.txt
5.	Add your API keys to .env (see above).
6.	Run the Streamlit app:
7.	streamlit run bwa_frontend.py
8.	Open the app in your browser (usually http://localhost:8501), enter a topic, and click 🚀 Generate Blog.
9.	Review the generated Plan, Evidence, and Markdown Preview tabs, then download the .md file.

# Project Structure
.
── bwa_backend.py     # LangGraph pipeline: router, research, orchestrator, workers, reducer
── bwa_frontend.py     # Streamlit UI
── .env                # API keys (not committed)
 *.md                # Generated blog posts (saved to project root)
 
# Example Topics
•	Understanding Self-Attention in Deep Learning (closed_book — evergreen concept)
•	State of Multimodal LLMs in 2026 (hybrid — needs recent examples)
•	The Evolution of Claude AI: 2022–2026 (open_book — news roundup, needs current evidence)


# Modes Explained
Mode	When triggered	Research?	Behavior
closed_book	Evergreen/timeless topics	No	Writes purely from model knowledge
hybrid	Needs some current examples	Yes	Blends evergreen content with cited recent evidence
open_book	News/roundup/"latest" topics	Yes	Strictly grounds claims in evidence; flags unsupported claims

# Troubleshooting
•	groq.RateLimitError (429, tokens per day) — you've hit Groq's free-tier daily token cap. Wait for the reset window shown in the error, or switch to a lighter model (llama-3.1-8b-instant) in bwa_backend.py.
•	No evidence returned in hybrid/open_book mode — check that TAVILY_API_KEY is set correctly in .env.
•	App won't start / ModuleNotFoundError — make sure all packages in Requirements are installed in the active virtual environment.

# Input
<img width="230" height="269" alt="image" src="https://github.com/user-attachments/assets/173a8d88-3fef-436e-ab68-db51965e75c9" />

# output 

<img width="950" height="482" alt="image" src="https://github.com/user-attachments/assets/dc33f4d8-7f57-4a94-8281-18fb098da61c" />

<img width="904" height="422" alt="image" src="https://github.com/user-attachments/assets/51c7047e-33eb-473d-afca-3b645f59c628" />














