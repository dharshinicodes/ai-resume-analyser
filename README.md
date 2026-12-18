# 📄 AI Resume Analyser

A simple web application built with **Python**, **Streamlit**, and AI (**Google Gemini** / **Groq**) that analyzes resumes (PDF or TXT) and provides an ATS score, skill breakdown, keyword gaps, improvement tips, and sample interview questions.

## Project Structure

- `app.py` — Streamlit UI, PDF/TXT resume parser, and AI analysis logic
- `requirements.txt` — Python dependencies
- `.env.example` — Sample environment variable file (copy to `.env` and add your API key)
- `.gitignore` — Ensures `.env` and `__pycache__/` are not pushed to GitHub

## Setup & Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure your API key:**
   Create a `.env` file in the project root (based on `.env.example`) and add your Gemini (`AIza...`) or Groq (`gsk_...`) API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

3. **Run the application:**
   ```bash
   streamlit run app.py
   ```
