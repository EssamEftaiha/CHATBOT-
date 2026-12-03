# FinMentor — Educational Finance Chatbot

An interactive personal finance tutor and quiz app powered by the **Gemini Interactions API** (`google-genai >= 3.5.0`) and `gemini-4-hydrogen`.

## Features Added

1. **Stateful Multi-Turn Financial Tutor with Streaming**
   - Uses `client.interactions.create(..., model="gemini-4-hydrogen", previous_interaction_id=..., stream=True)` so the server tracks conversation context across turns while streaming tokens to the browser via Server-Sent Events (SSE).
   - Re-applies `system_instruction` and `tools` on every turn (interaction-scoped parameters).
2. **Deterministic Financial Calculator Function Calling**
   - `calculate_compound_interest`: Projects future value, total contributions, and interest earned.
   - `calculate_loan_payment`: Computes fixed monthly payments, total repaid, and total interest.
   - `analyze_50_30_20_budget`: Compares actual monthly spending against the 50/30/20 rule.
   - Tool invocations and outputs are displayed inline in the chat UI before the tutor explains the numbers.
3. **Structured Quiz Generator**
   - Uses `response_format` with a JSON schema generated from Pydantic (`QuizSet`) to create 3-question multiple-choice financial literacy checks with instant grading and explanations.

## Setup & Run

1. **Install Python 3.10+** (if not already installed).
2. **Create a virtual environment and install dependencies:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. **Configure your Gemini API key:**
   ```powershell
   Copy-Item .env.example .env
   ```
   Edit `.env` and set `GEMINI_API_KEY` from [Google AI Studio](https://aistudio.google.com/apikey).
4. **Run the unit tests (optional):**
   ```powershell
   python -m unittest discover -s tests
   ```
5. **Start the server:**
   ```powershell
   uvicorn app.main:app --reload
   ```
   Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.
