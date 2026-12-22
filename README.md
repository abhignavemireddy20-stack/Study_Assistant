# Study Assistant

An AI-powered study assistant that helps learners understand questions in simple, approachable language. It uses Google's Gemini API and a Gradio interface, with two response styles to suit different learning needs.

**Live app:** [Try Study Assistant on Render](https://study-assistant-8mih.onrender.com)

## Features

- **Ask questions in natural language** — enter a topic or question in the interface.
- **Choose a response style** — switch between two assistant personalities:
  - **Friendly:** encouraging, beginner-friendly explanations with relatable analogies and examples.
  - **Academic:** a more formal, detailed, university-style explanation.
- **Understanding-focused responses** — the assistant is instructed to finish with a follow-up question to check understanding.
- **Configurable output** — generation settings include a controlled temperature and response-token limit.

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Python |
| User interface | Gradio |
| Generative AI | Google Gemini API |
| SDK | Google Gen AI Python SDK |

## How It Works

1. A learner enters a question in the Gradio interface.
2. They select the Friendly or Academic personality.
3. The application applies the matching system instruction.
4. The Google Gen AI SDK sends the question to the configured Gemini model.
5. The generated answer is displayed in the interface.

## Project Structure

```text
Study_Assistant/
├── app.py           # Gradio interface and Gemini integration
├── requirements.txt # Python dependencies
└── render.yaml      # Render service configuration
```

## Getting Started

### Prerequisites

- Python 3.10 or a compatible recent Python version
- A Google AI Studio API key with access to the Gemini model configured in the application

### 1. Clone the repository

```bash
git clone https://github.com/abhignavemireddy20-stack/Study_Assistant.git
cd Study_Assistant
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your API key

Set the `GEMINI_API_KEY` environment variable before starting the app.

**Windows (PowerShell):**

```powershell
$env:GEMINI_API_KEY="your_gemini_api_key"
```

**macOS / Linux:**

```bash
export GEMINI_API_KEY="your_gemini_api_key"
```

Keep your API key private. Do not hard-code it in the source code or commit it to GitHub.

### 5. Run the application

```bash
python app.py
```

The Gradio server uses port `7860` by default. Open the local URL printed in your terminal (typically `http://localhost:7860`).

## Deployment

The application is configured for Render using `render.yaml`.

- **Live URL:** [https://study-assistant-8mih.onrender.com](https://study-assistant-8mih.onrender.com)
- **Build command:** `pip install -r requirements.txt`
- **Start command:** `python app.py`
- **Required environment variable:** `GEMINI_API_KEY` (configure it in the Render dashboard; never commit the key).

Render reported the latest deployment as live on 22 December 2026. The live interface and Gemini response flow should still be tested manually after deployment.

## Configuration

The application reads the Gemini API key from `GEMINI_API_KEY`. It also reads the `PORT` environment variable when provided, which is useful for hosting platforms that assign a port dynamically.

The Gemini model identifier and generation settings are configured in `app.py`.

## Screenshots

Add screenshots of the Gradio question form and example Friendly and Academic responses here to help visitors preview the application.

## Possible Enhancements

- Add conversation history so learners can ask follow-up questions in context.
- Add subject-specific study modes and quiz generation.
- Support document-based question answering.
- Add automated tests and clearer error handling for missing or invalid API keys.
- Add response feedback so learners can rate explanation quality.

---

Created as a learning project exploring Python, generative AI integration, prompt design, and rapid UI development with Gradio.
