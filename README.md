# FitVision-AI-An-Intelligent-Personal-Gym-Coach
FitVision AI is an AI-powered fitness coach that uses Computer Vision and MediaPipe Pose Estimation to analyze exercise movements in real time, count repetitions, detect form errors, and provide corrective feedback. Built with Python and OpenCV to make personalized fitness guidance more accessible.

## Local development

Run the backend and frontend in separate terminals. Python 3.10 or newer is required by the current Gemini SDK.

### Backend

```powershell
cd backend
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
# Set DATABASE_URL and GEMINI_API_KEY in .env before starting the API.
uvicorn app.main:app --reload
```

The API and interactive docs are available at `http://127.0.0.1:8000` and `http://127.0.0.1:8000/docs`.

### Analysis worker

The API saves uploaded analyses as jobs in PostgreSQL. A separate worker process picks up queued jobs and runs the exercise analysis, so keep it running while testing video uploads. Start it in a **second backend terminal** (leave the API running in the first one):

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python -m app.jobs.worker
```

Run this from the `backend` directory with the same virtual environment and `.env` settings as the API. PostgreSQL must be running and the database migrations must already be applied. The worker checks the queue every two seconds and logs when it starts or completes an analysis. Stop it with `Ctrl+C` when you finish testing.

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

The Vite development server proxies `/api` requests to the backend. Keep real credentials in the backend `.env`; never add that file to Git.

