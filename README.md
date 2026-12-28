# Code Gen AI

A coding assistant that runs in the browser. Ask it to fix, explain or write code, by typing, speaking or uploading a file.

## What it does

- Modes for debugging, solving problems, explaining code, practising and learning new technology.
- Changes the modes to suit students, teachers, coders and people at work.
- Reads text from images and PDFs, so you can upload a photo of code.
- Takes voice input.
- Themes, and a setting for how creative the answers are.

## Stack

Python, Streamlit, the Groq API (`llama-3.1-8b-instant` by default), Tesseract and SpeechRecognition.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

Put `GROQ_API_KEY=your-key` in a `.env` file first.

To read text from images, install [Tesseract](https://github.com/tesseract-ocr/tesseract). On Windows the app looks for it in `C:\Program Files\Tesseract-OCR\`. PDFs also need [Poppler](https://poppler.freedesktop.org/).

## License

See [LICENSE](LICENSE).
