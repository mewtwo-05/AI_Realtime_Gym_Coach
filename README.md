# AI Real-time GYM Coach

A real-time AI fitness trainer built with **Streamlit**, **WebRTC**, **MediaPipe Pose Landmarker**, **Groq LLM**, and **gTTS**. It analyzes live webcam video to count reps and sets, evaluate exercise form in real time, deliver spoken AI coaching cues, and persist workout history per user in SQLite.

---

## Features

- **Real-Time Pose Tracking:** Streams webcam frames via `streamlit-webrtc` and runs MediaPipe `PoseLandmarker` (`ml_models/pose_landmarker_full.task`) with live skeleton and form overlays.
- **5 Supported Exercises:**
  - **Squats:** Tracks knee angle, back angle, and squat depth (`GOOD DEPTH`, `TOO HIGH`, `STANDING`).
  - **Push-ups:** Tracks elbow angle, body alignment (`Straight`, `Slight Bend`, `Poor Form`), and hip position (`LEVEL`, `SAGGING`, `PIKED UP`).
  - **Bicep Curls (Dumbbell):** Tracks elbow angle, shoulder stability (`STABLE`, `ELBOW DRIFTING`), and swing detection (`NO SWING`, `SWINGING`).
  - **Shoulder Press:** Tracks elbow angle, arm extension status, and back arch (`Neutral`, `Slight Arch`, `Excessive Arch`).
  - **Lunges:** Tracks front knee angle, torso angle, and balance status (`BALANCED`, `OFF BALANCE`).
- **Proactive AI Voice Coaching:** Uses Groq (`openai/gpt-oss-20b`) to generate short, actionable coaching cues and `gTTS` to play spoken feedback on workout start, set completion, workout completion, missing-pose warnings, and form issues (rate-limited with a 5-second cooldown).
- **Workout Planning & History:** Username-based login (`data.db`) with configurable target sets/reps and an aggregated Workout History table grouped by exercise and date.

---

## Tech Stack

- **UI & Streaming:** `streamlit`, `streamlit-webrtc`, `pandas`
- **Computer Vision:** `mediapipe`, `opencv-python-headless`
- **AI Coaching & TTS:** `groq`, `gtts`, `python-dotenv`
- **Database:** `sqlite3` (local `data.db`)

---

## Project Structure

```text
AI_Realtime_Gym_Coach/
├── main.py                              # Streamlit entry point, UI layout, WebRTC & history table
├── requirements.txt                     # Python dependencies
├── .streamlit/
│   └── config.toml                      # Streamlit dark theme configuration
├── core/
│   └── base_exercise.py                 # Abstract base detector with angle & landmark helpers
├── detectors/
│   ├── squat.py                         # Squat rep & form detector
│   ├── pushup.py                        # Push-up rep & form detector
│   ├── biceps_curl.py                   # Bicep curl rep & form detector
│   ├── shoulder_press.py                # Shoulder press rep & form detector
│   └── lunges.py                        # Lunges rep & form detector
├── ml_models/
│   └── pose_landmarker_full.task        # MediaPipe Pose Landmarker model
├── services/
│   ├── auth/
│   │   └── login_wall.py                # Username login form
│   ├── coaching/
│   │   ├── llm.py                       # Groq LLM coach wrapper
│   │   ├── tts.py                       # gTTS audio synthesis
│   │   └── voice_pipeline.py            # Coaching event routing, cooldowns & autoplay
│   ├── config/
│   │   └── workout_config.py            # Exercise options, pose connections, metrics & LLM prompt
│   ├── persistence/
│   │   └── exercise_repository.py       # SQLite schema & CRUD helpers
│   ├── state/
│   │   └── session_defaults.py          # Streamlit session_state initialization
│   ├── tracking/
│   │   └── metrics.py                   # Live metrics sync, set tracking & coaching triggers
│   ├── ui/
│   │   └── style_loader.py              # Custom CSS, local font & WebRTC iframe styling
│   └── vision/
│       └── exercise_video_processor.py  # WebRTC VideoProcessorBase frame & overlay pipeline
└── static/
    ├── AdobeClean.otf                   # Custom UI font
    └── style.css                        # Custom dark UI styling
```

---

## Setup & Installation

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd AI_Realtime_Gym_Coach
```

### 2. Create a virtual environment and install dependencies

Using **uv**:
```bash
uv venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

uv pip install -r requirements.txt
```

Or using standard **pip**:
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root with your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

*(You can also provide `GROQ_API_KEY` via `.streamlit/secrets.toml` or your shell environment.)*

### 4. Run the application

```bash
streamlit run main.py
```
Or with `uv`:
```bash
uv run streamlit run main.py
```

Open the local URL printed in your terminal (by default `http://localhost:8501`).

---

## Usage

1. Enter a unique username on the login screen and click **Start Session**.
2. In the sidebar under **Workout Plan**, select an exercise, set your target **Sets** and **Reps per Set**, and click **Start Workout**.
3. Allow webcam access in your browser and click **START** on the video player.
4. Perform your reps in view of the camera to see real-time skeleton tracking, form feedback, rep/set counters, and audio coaching cues.
5. Click **End Workout** when finished and view your logged sessions in **Workout History**.
