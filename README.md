# CV Reformatting Multi‑Agent System with Google ADK

This project is an agentic AI workflow built with the Google Agent Development Kit (ADK) that reformats a candidate’s CV to better match a target Job Description (JD) and company profile.

The system uses multiple specialized agents orchestrated via `SequentialAgent` and `ParallelAgent`:
- **PDF Parser Agent** – reads and extracts text from the CV PDF.
- **CV Agent** – analyzes the candidate CV content (skills, experience, keywords).
- **JD Agent** – analyzes the JD text to extract requirements, responsibilities, and key skills.
- **Company Agent** – uses web search to gather information about the target company’s vision, culture, and priorities.
- **Rewrite Agent** – combines CV, JD, and company context to produce a rewritten CV aligned with the role.

The orchestration is:
1. Run the PDF Parser Agent to obtain raw CV text.
2. In parallel, run CV Agent, JD Agent, and Company Agent on the shared state.
3. Finally, run Rewrite Agent to generate the tailored CV.

## Features

- Multi‑agent architecture using `Agent`, `SequentialAgent`, and `ParallelAgent` from Google ADK. [attached_file:99]
- Tooling via `FunctionTool`, `AgentTool`, and built‑in `google_search` for web context. [attached_file:99][web:32]
- Uses Gemini models through the `google-genai` client (`from google import genai` and `from google.genai import types`). [attached_file:99][web:53]
- In‑memory runner and session services for quick experimentation in notebooks (`InMemoryRunner`, `InMemorySessionService`, `InMemoryMemoryService`). [attached_file:99][web:12]
- Designed to run in Google Colab or similar notebook environments.

## Prerequisites

- Python 3.10+ (tested in a notebook environment).
- A Google Cloud project with access to Gemini / Generative AI APIs.
- A valid `GOOGLE_API_KEY` with Generative AI permissions.

## Setup

1. **Clone / download this project** and open the notebook `CV_Reformatting_Multiagent_Agentic_AI.ipynb` in Google Colab (or Jupyter).

2. **Install dependencies**:

   pip install -r requirements.txt


3. **Configure authentication**:

- In Colab, store your API key in notebook secrets or environment, then run:

  ```
  import os
  from google.colab import userdata

  GOOGLE_API_KEY = userdata.get("GOOGLE_API_KEY")
  os.environ["GOOGLE_API_KEY"] = GOOGLE_API_KEY
  print("✅ Setup and authentication complete.")
  ```

- Outside Colab, set the environment variable:

  ```
  export GOOGLE_API_KEY="YOUR_API_KEY"
  ```

