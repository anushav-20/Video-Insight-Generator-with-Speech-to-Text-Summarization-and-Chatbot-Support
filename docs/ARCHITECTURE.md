# Architecture

A single Flask application with SQLite for users, Gemini for generation, and OpenCV (YOLOv3) for video detection.

```mermaid
flowchart LR
    B([Browser]) --> F[app.py Flask routes]
    F --> DB[(user_data.db SQLite)]
    F --> GM[Gemini API]
    F --> GT[googletrans / gTTS]
    F --> V[VIDEO.py]
    F --> L[LIVE.py]
    V --> Y[YOLOv3 via cv2.dnn]
    L --> Y
```

## Routes

- Auth: `/userreg`, `/userlog`, `/logout`.
- Summarization: `/text_summarization`, `/text_to_speech`, `/stop_audio`.
- Chat: `/chatbot`.
- Video: `/detectvideo`, `/detectlive`, `/viewframes`.

## Known limitations

- The HTML templates are stored at the repository root rather than in `templates/`, and the static folders and YOLO weights are not in the repository, so some setup is required (see the README).
- Secrets and a user database are stored in the repository; see the README's Security section.
- Chat history is kept in memory and shared by all users of the process.
