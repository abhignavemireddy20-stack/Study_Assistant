# Study Assistant — Gemini-Powered Learning Helper

Study Assistant is a lightweight AI learning application built with Python and Gradio. Learners enter a question and choose between two response styles—Friendly or Academic—before the application sends the prompt to Google's Gemini API and displays the generated explanation.

<text></text>
**Live app:** [Try Study Assistant on Render](https://study-assistant-8mih.onrender.com)

## Features

- **Natural-language questions** — enter a topic or question in the Gradio interface.
- **Two response styles:**
  - **Friendly:** encouraging, beginner-oriented explanations with relatable analogies and examples.
  - **Academic:** a more formal and detailed university-style explanation.
- **Understanding-focused prompt design** — both styles instruct the model to end with a follow-up question to check understanding.
- **Configurable generation** — the Gemini request sets a temperature of `0.4` and a maximum output of `2000` tokens.
- **Cloud deployment configuration** — the repository includes a Render service definition in `render.yaml`.

## How it works

```mermaid
flowchart TD
    A[Learner enters a question] --> B[Select Friendly or Academic]
    B --> C[Gradio interface]
    C --> D[Python study_assistant function]
    D --> E[Google Gen AI SDK]
    E --> F[Gemini model]
    F --> G[Answer displayed in Gradio]
```

1. The learner enters a question.
2. The learner selects a response style.
3. The Python function applies the corresponding system instruction.
4. The Google Gen AI Python SDK sends the instruction and question to the configured Gemini model.
5. The generated response appears in the Gradio output field.

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Python |
| Interface | Gradio |
| Generative AI | Google Gemini API |
| SDK | Google Gen AI Python SDK |
| Hosting configuration | Render |

## Project structure

```text
Study_Assistant/
├── app.py           # Gradio interface and Gemini integration
├── requirements.txt # Python dependencies
└── render.yaml      # Render service configuration
```

## Run locally

### Prerequisites

- Python 3.10 or a compatible recent Python version
- A Google AI Studio API key with access to the Gemini model configured in `app.py`

### 1. Clone the repository

```bash
git clone https://github.com/abhignavemireddy20-stack/Study_Assistant.git
cd Study_Assistant
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API key

Set `GEMINI_API_KEY` in your environment before launching the app.

**Windows PowerShell**
```powershell
$env:GEMINI_API_KEY="your_gemini_api_key"
```

**macOS / Linux**
```bash
export GEMINI_API_KEY="your_gemini_api_key"
```

Keep the API key private. Do not hard-code it in the source code or commit it to GitHub.

### 5. Launch the app

```bash
python app.py
```

Gradio uses port `7860` by default. Open the local URL printed in your terminal (typically http://localhost:7860).

## Deployment

The repository includes a Render web-service definition:

- **Live URL:** [Study Assistant on Render](https://study-assistant-8mih.onrender.com)
- **Build command:** `pip install -r requirements.txt`
- **Start command:** `python app.py`
- **Environment variable:** configure `GEMINI_API_KEY` in the Render service settings.

The application reads the hosting platform's `PORT` environment variable when available. The live link is provided for convenience; availability and Gemini API access can change, so test the deployed app before relying on it for a presentation.

## Configuration notes

- The API key is read from `GEMINI_API_KEY`.
- The Gemini model identifier and generation settings are defined in `app.py`.
- The application currently uses a single-question interaction; conversation history is not implemented.

## Screenshots

Screenshots are not currently included in this README. Add an image of the Gradio input interface and examples of both Friendly and Academic responses when captures are available.

## Known limitations and next steps

- Automated tests are not currently included in the repository.
- Add clear handling for missing or invalid API keys and Gemini service errors.
- Consider conversation history for multi-turn learning.
- Add subject-specific study modes and quiz generation.
- Explore document-based question answering and learner feedback.

---

A learning project exploring Python, generative AI integration, prompt design, and rapid interface development with Gradio.
