# AI Digital Twin

**Live Demo:** (https://twin-63iz.onrender.com/)

An interactive career assistant that answers recruiter and visitor questions about my background, projects, and experience—grounded in my actual profile documents and equipped with live tool-calling for contact capture and real-time mobile alerts.

## Architecture

Instead of relying on a heavy agent framework, this application implements a lightweight, custom agent loop directly in Python:

1. **Document Grounding** — Loads and injects structured profile context (`linkedin.pdf` and `summary.txt`) into the system prompt so responses stay anchored to verified background details.
2. **Custom Tool-Calling Loop (`while` loop)** — Evaluates model responses for tool calls, dynamically dispatches matching Python functions, feeds tool outputs back into message history, and continues until a final user-facing response is ready.
3. **Real-Time Notifications (`Pushover API`)** — Automatically triggers instant mobile push alerts when a visitor leaves contact details or asks a question outside the provided context.
4. **Web Interface & Cloud Hosting** — Served via Gradio (`app.py`) and deployed as a public web service on Render.

## Key Engineering Choices

* **Zero-framework tool execution:** Built the tool-calling loop and dynamic function dispatcher from scratch to maintain full control over message state and tool routing.
* **Provider-agnostic LLM integration:** Uses `gemini-3.1-flash-lite` through Google's OpenAI-compatible API endpoint, allowing seamless model swaps without rewriting the agent loop.
* **Actionable fallback handling:** Captures unanswered questions and visitor outreach via Pushover rather than letting conversations drop silently.

## Stack

* **Backend & Agent Loop:** Python, OpenAI SDK (OpenAI-compatible Gemini endpoint), `pypdf`
* **Model & Integrations:** Google Gemini (`gemini-3.1-flash-lite`), Pushover API
* **Frontend & Hosting:** Gradio, Render

## Local Setup

```bash
git clone [https://github.com/vivek-codes123/YOUR-REPO-NAME.git](https://github.com/vivek-codes123/YOUR-REPO-NAME.git)
cd YOUR-REPO-NAME
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_app_token
```

Run the application:

```bash
python app.py
```
