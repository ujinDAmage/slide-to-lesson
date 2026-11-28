# Slide to Lesson

Turn lecture slides into a spoken, beginner-friendly lesson and save it as a WAV recording.

## Run locally

Install Python 3.10 or newer. Run `python app.py` from this folder, then open http://127.0.0.1:8765. On Windows, `py app.py` also works.

1. Click **Try a finance example**, then **Generate audio** to hear a complete present-value lesson.
2. For your own lecture, import a PPTX, PDF or UTF-8 TXT file, or paste notes.
3. Click **Draft with AI** to get an editable teaching script, choose **Use notes as script** to read them aloud directly, or paste a script you already have.
4. Review formulas and examples, select a pace, and play or download the WAV.

Audio uses Windows' installed System.Speech voice, macOS `say`, or Linux FFmpeg built with the `flite` filter. PDF import requires Poppler's `pdftotext` on PATH. PowerPoint and text import use Python's standard library. Image-only slides, charts, embedded formulas and speaker notes may need to be described manually in the notes.

## Enable AI drafting

Set `OPENAI_API_KEY` in your local shell before starting the app. The optional `OPENAI_MODEL` variable overrides the default model, `gpt-4.1-mini`. Drafting sends the extracted notes to OpenAI and uses your API account. Importing and recording run locally. The sample lesson, direct notes narration and manual script entry work without an API key.
