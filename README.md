# AI Text Summarizer

A lightweight web app that summarizes text with Google's Gemini API. Paste an
article or notes, choose a summary length and format, and get a summary in the
browser.

![AI Text Summarizer interface](assets/screenshot.png)

## Features

- Summarizes text using the Gemini model configured in the app
  (`gemini-3.5-flash-lite`).
- Offers short, medium, and detailed summaries.
- Formats results as a paragraph or bullet points.
- Validates input length before sending it to the API.

## Requirements

- Python 3
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

## Setup

Open a terminal in the project directory and create a virtual environment.

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

## Configure the API key

Copy `.env.example` to `.env`:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Open `.env` and replace the placeholder with your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Keep this key private. Do not put it in frontend code or share/commit your
`.env` file. The `.gitignore` file excludes `.env` and other `.env.*` files.

## Run the app

With the virtual environment activated, start the development server:

```bash
python -m uvicorn main:app --reload
```

Open <http://127.0.0.1:8000> in your browser. The interactive API documentation
is available at <http://127.0.0.1:8000/docs>.

## API

`POST /api/summarize`

Example request:

```json
{
  "text": "Paste at least 50 characters of text to summarize here...",
  "length": "medium",
  "format": "paragraph"
}
```

- `text`: 50–30,000 characters.
- `length`: `short`, `medium`, or `detailed` (defaults to `medium`).
- `format`: `paragraph` or `bullet_points` (defaults to `paragraph`).

The response contains the generated summary:

```json
{
  "summary": "The generated summary appears here."
}
```

## Project files

- `main.py` — FastAPI application, Gemini integration, and browser interface.
- `requirements.txt` — Python dependencies.
- `.env.example` — API key configuration template.
- `assets/screenshot.png` — Screenshot of the app interface.

Text submitted to the app is sent to Google's Gemini API for summarization.
Avoid submitting confidential or sensitive information.
