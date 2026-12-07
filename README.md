# SynapSet School

A question-paper tool for schools (LKG to class 10) that I built as a school version of my SynapSet project. Teachers upload textbook material, generate questions from it, and export a ready-to-print paper.

## Why I built it

SynapSet was made for college exams. Schools need different things: very young students who can't read yet, diagrams in science and maths, papers in Hindi and Kannada, and an admin who checks what teachers add to the question bank. I wanted to see what it would take to make the same idea work for a school.

## What it does

- Reads PDF, DOCX and PPTX files and builds a knowledge graph and a vector index for each subject. For PDFs typed in old pre-Unicode Kannada or Hindi fonts, which come out as garbled text, it falls back to OCR.
- Generates questions with Gemini from the uploaded material. There are 9 question types, including diagram questions (matplotlib code run in a sandbox) and picture worksheets for LKG/UKG.
- Scores difficulty with an XGBoost model, flags duplicate questions, and groups the question bank by topic.
- Picks questions for a paper with an optimiser (OR-Tools CP-SAT) that meets the Bloom's level, unit and marks targets while covering as many topics as possible.
- Exports papers and answer keys as PDF or DOCX, with proper shaping for Hindi and Kannada text in the PDF.
- Has admin and teacher roles. Teachers submit questions, the admin accepts, edits, rejects or asks for changes, and teachers earn a credit each time one of their questions is used in an exported paper.
- Saves paper templates, tags questions and papers by school year and term, and keeps an admin activity log.

## Tech

Python, FastAPI, SQLite, React + Vite + TypeScript, Gemini, NetworkX, ChromaDB, OR-Tools, XGBoost, ReportLab, EasyOCR, pytest.

## Run it locally

```bash
python -m venv .venv
.venv\Scripts\activate                        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env                          # set GOOGLE_API_KEY and JWT_SECRET
python -m uvicorn app.main:app --port 8001
npm install && npm run dev                    # http://localhost:5174
```

The first account you sign up with becomes the admin. After that, signup is closed and the admin creates teacher accounts. On Windows, once everything is installed, `start-app.bat` starts both servers and opens the browser.

Picture worksheets use Gemini's image model, which needs an API key with billing turned on. Without it, the worksheet is still made but the pictures are left empty.

## Tests

`pytest` collects 293 tests. Tests that call the real Gemini API are skipped by default. Run them with `pytest -m llm`.

## What I'd improve next

- Put it online as a live demo, like the main SynapSet.
- Let each school set its own grade list. Right now LKG to class 10 is fixed in the code.
- Add student-facing exams and results, which the college version already has.
