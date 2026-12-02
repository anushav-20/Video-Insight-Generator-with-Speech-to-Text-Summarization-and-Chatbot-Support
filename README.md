# Video Insight Generator — Video Analysis, Summarization and Multilingual Chatbot

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)

A Flask web app that combines **object detection on video** (YOLOv3 through OpenCV), **document and audio summarization**, **translation** into Kannada, Hindi and Telugu, **text-to-speech**, and a **chatbot** powered by Google's Gemini model.

> **Stack:** Python · Flask · OpenCV (YOLOv3 via `cv2.dnn`) · Google Gemini (`google-generativeai`) · googletrans · gTTS · SpeechRecognition · PyPDF2 · python-docx · SQLite · HTML

---

## Contents

- [Why I built this](#why-i-built-this)
- [Screenshots](#screenshots)
- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [API](#api)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Architecture](#architecture)
- [Testing](#testing)
- [Security](#security)
- [Deployment](#deployment)
- [Configuration](#configuration)
- [Extending the project](#extending-the-project)
- [Future improvements](#future-improvements)
- [Further documentation](#further-documentation)

---

## Why I built this

The problem this project addresses, and the approach it takes:

- **Long content takes time:** the app summarizes documents and audio so the key points can be read quickly.
- **Language access:** summaries and chatbot answers can be translated to Kannada, Hindi and Telugu, and read aloud.
- **Finding things in video:** a text query is matched against YOLOv3 detections to find where an object appears, in an uploaded video or from the webcam.

## Screenshots

No screenshots have been added yet. The UI is a set of Flask-rendered pages (`index.html`, `dashboard.html`, `chatbot.html`, `text_summarization.html`, `Video.html`, `Live.html`); see [Quick start](#quick-start).

## Features

| Area | What it does |
| --- | --- |
| **Accounts** | Registration and login backed by a local SQLite database; pages require a logged-in session |
| **Text summarization** | Upload a PDF, DOC or DOCX file, or an MP3 or WAV recording (transcribed with Google speech recognition), and get a Gemini summary |
| **Translation** | Summaries and chat replies translated to Kannada, Hindi or Telugu with googletrans |
| **Text to speech** | Reads a summary aloud with gTTS, with a stop endpoint |
| **Chatbot** | Conversational Q&A with Gemini; non-English questions are translated to English first and the reply is translated back |
| **Video object search** | Upload a video and a text query; YOLOv3 (OpenCV DNN) detects objects and writes an annotated output video |
| **Live detection** | The same detection on a live webcam feed |
| **Frame browser** | Lists saved unique and common frames |

## How it works

```mermaid
flowchart TD
    U([User logs in]) --> DASH[Dashboard]
    DASH --> TS[Text summarization]
    DASH --> CB[Chatbot]
    DASH --> VD[Video detection]
    DASH --> LV[Live detection]
    TS --> EX[Extract text: PDF / DOCX / audio]
    EX --> GM[Gemini summary]
    GM --> TR[googletrans: kn / hi / te]
    TR --> TTS[gTTS speech]
    CB --> TI[Translate input to English]
    TI --> GM2[Gemini chat]
    GM2 --> TO[Translate reply back]
    VD --> YV[VIDEO.py: YOLOv3 + OpenCV DNN]
    LV --> YL[LIVE.py: YOLOv3 on webcam]
    YV --> OUT([Annotated video + frames])
    YL --> OUT
```

1. `app.py` serves the pages and keeps the login session; users are stored in `user_data.db` (SQLite).
2. Summarization extracts text from the uploaded file (PyPDF2, python-docx or SpeechRecognition), asks Gemini for a summary and translates it.
3. The chatbot sends the (translated) question to a Gemini chat session and translates the answer back.
4. `VIDEO.py` and `LIVE.py` load YOLOv3 with `cv2.dnn.readNetFromDarknet`, detect COCO classes and write annotated output.

## Quick start

Requires **Python 3** and a **Google Gemini API key**.

```bash
git clone https://github.com/anushav-20/Video-Insight-Generator-with-Speech-to-Text-Summarization-and-Chatbot-Support.git
cd Video-Insight-Generator-with-Speech-to-Text-Summarization-and-Chatbot-Support
pip install -r requirements.txt
```

Before running, set up the files the app expects:

- **Templates:** Flask loads pages from a `templates/` folder. The HTML files are at the repository root, so create `templates/` and move them there.
- **Static folders:** create `static/inputvideo`, `static/outputvideo`, `static/unique` and `static/common`.
- **YOLO files:** `VIDEO.py` reads `yolo-coco/coco.names`, `yolo-coco/yolov3.cfg` and `yolo-coco/yolov3.weights`. `coco.names` and `yolov3.cfg` are in the repository root; the weights file is not included, so download YOLOv3 weights and put all three in `yolo-coco/`.
- **API key:** the Gemini key is currently configured inside `app.py`. Replace it with your own key and prefer reading it from an environment variable.

```bash
python app.py
```

## API

Routes (all except `/`, `/userlog` and `/userreg` require a logged-in session):

| Method | Route | Description |
| --- | --- | --- |
| GET / POST | `/userreg`, `/userlog` | Register and log in |
| GET | `/dashboard`, `/logout` | Dashboard and logout |
| GET / POST | `/text_summarization` | Upload a file and get a translated summary |
| POST | `/text_to_speech`, `/stop_audio` | Speak a summary aloud / stop playback |
| GET / POST | `/chatbot` | Gemini chatbot with optional translation |
| GET / POST | `/detectvideo` | Search an uploaded video for an object |
| GET / POST | `/detectlive` | Search a live webcam feed for an object |
| GET | `/viewframes` | Browse saved frames |

## Scripts

| Command | Description |
| --- | --- |
| `pip install -r requirements.txt` | Install the dependencies |
| `python app.py` | Start the Flask app |

## Project structure

```
video-insight-generator/
├── app.py            # Flask app: auth, summarization, chatbot, detection routes
├── VIDEO.py          # YOLOv3 object search on an uploaded video
├── LIVE.py           # YOLOv3 object search on a webcam feed
├── *.html            # Pages (move into templates/ to run, see Quick start)
├── coco.names        # COCO class names
├── yolov3.cfg        # YOLOv3 network configuration
├── requirements.txt
├── docs/ARCHITECTURE.md
└── LICENSE
```

## Architecture

- `app.py` is a single Flask module with the routes for every feature; detection is delegated to `VIDEO.py` and `LIVE.py`, which are imported when a detection route runs.
- The only persistence is a local SQLite `user` table.
- Gemini, googletrans and gTTS are network services; YOLOv3 runs locally through OpenCV.
- More detail in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Testing

There are no automated tests. The features were checked by running the app by hand.

## Security

This is a demo-grade app and is not ready to be exposed to the internet. Before any real use:

- **Move secrets out of the source code** (the API key and the Flask `secret_key`) into environment variables, and use a revoked-and-replaced key if one was ever committed.
- **Hash passwords.** The `user` table currently stores passwords as plain text.
- **Sanitise uploaded file names** before saving them (use `werkzeug.utils.secure_filename`) and limit upload sizes.
- Do not commit `user_data.db` or other runtime data; add it to `.gitignore`.
- Run with a production server and HTTPS, not the Flask development server.

## Deployment

Not deployed. It runs locally with `python app.py`. A real deployment needs the changes listed under [Security](#security), a production WSGI server, and enough CPU (or a GPU build of OpenCV) for YOLOv3.

## Configuration

| Setting | Where | Purpose |
| --- | --- | --- |
| Gemini API key | `app.py` | Used by `google-generativeai`; move to an environment variable |
| Flask `secret_key` | `app.py` | Signs the session cookie; replace the placeholder |
| YOLO files | `yolo-coco/` | `coco.names`, `yolov3.cfg`, `yolov3.weights` |
| Database | `user_data.db` | Local SQLite file created by `init_db()` |

## Extending the project

- **New language:** add it to the language-code maps in `app.py` and to the page selectors.
- **Different detection model:** change the model loading in `VIDEO.py` and `LIVE.py`.
- **Another summarizer:** replace the Gemini call in `text_summarization()`.

## Future improvements

What I'd build next, roughly in priority order:

1. Move secrets to environment variables and hash passwords (see [Security](#security)).
2. Tidy the layout (`templates/`, `static/`) and remove committed runtime files such as `.pyc` and the database.
3. Speech-to-text for the audio track of uploaded videos (today only MP3 and WAV files are transcribed) and timestamped transcripts.
4. Tests for the summarization and detection routes.

## Further documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- [`CONTRIBUTING.md`](CONTRIBUTING.md)
- [`CHANGELOG.md`](CHANGELOG.md)

---

Built by Anusha V · https://www.linkedin.com/in/anushav20
