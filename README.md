# Sakinah

An emotional-wellness app. You write a journal entry (English or Roman Urdu) or take a face photo. Sakinah detects how you feel, then answers with guidance, a dua and practical advice drawn from a matching story in the Seerah.

Final-year project, COMSATS University Islamabad (Wah Campus), session 2022 to 2026.

## How it works

1. **Detect the emotion.** The backend maps the input to one of 16 emotions.
   - Face: HSEmotion `enet_b2_8`, pretrained on AffectNet, running on ONNX Runtime.
   - Text: `j-hartmann/emotion-english-distilroberta-base`. Roman Urdu is translated first with Groq Llama 3.3 70B.
   - If face confidence is low (below 0.65 by default), a Groq vision model gives a second opinion.
2. **Retrieve a story.** The journal text and emotion are embedded with `paraphrase-multilingual-MiniLM-L12-v2` and matched against the Seerah corpus with MongoDB Atlas Vector Search.
3. **Write the guidance.** Groq Llama 3.3 70B writes the response from the retrieved story only.

## Stack

| Part | Built with |
|---|---|
| Backend (`backend/`) | FastAPI, pymongo, ONNX Runtime, sentence-transformers, Groq API |
| Data | MongoDB Atlas (story corpus and vector index) |
| Mobile and web app (`app/`) | Flutter, Firebase Authentication, Firestore |
| Admin panel | A separate Flutter app; admin endpoints check a Firebase ID token with an admin claim |
| Deployment | Docker app on Hugging Face Spaces |

## Evaluation

A regression suite of 101 cases runs against 369 stories (1,110 chunks). Retrieval alone passes 80 of 100. The tests live in `backend/tests/` and the `backend/test_*.py` files.

## Privacy

- Face images are processed in memory and never stored.
- Logs record the length of a journal entry, never its content.
- Keys live in environment variables. Never commit `backend/.env` or a service account file.

## API

| Method | Path | What it does |
|---|---|---|
| POST | `/api/emotion/detect` | Multipart: optional `image`, optional `journal_text` |
| GET | `/api/emotion/health` | Health and model-load check |
| POST | `/api/guidance` | Journal entry and emotion in, Seerah guidance out |
| GET | `/api/emotions` | The supported emotions |
| GET | `/api/daily-wisdom` | Cached daily wisdom |
| any | `/api/admin/*` | Story management, admin only |

## Run it locally

Backend:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env      # fill in MONGO_URI, DB_NAME, GROQ_API_KEY
python seed_stories.py
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Backend tests:

```powershell
cd backend
.venv\Scripts\python.exe -m pytest test_api.py -q
```

Flutter app:

```powershell
cd app
flutter pub get
flutter run
```

## Authors

Syed Mujtaba Shah and Khushbakht Nawaz, supervised by Mian Muhammad Talha.
