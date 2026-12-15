# StudyLine

StudyLine replaces the hallway line for office hours with a shared queue. Students join a course session and see where they stand; TAs open sessions, call the next student, and manage the queue from a separate workspace.

**[Try the interactive demo](https://studyline.maxcai.dev/demo.html?ref=github)** · [Live app](https://studyline.maxcai.dev/?ref=github)

No sign-in for the demo. Join the queue as a student, switch to the TA view, and serve the next student. The demo uses sample data and resets on demand.

## How it works

- **Students:** Join with a course code, select an office-hours session, and follow your queue position and estimated wait.
- **TAs:** Manage sections and session schedules, see the questions in line, and call the next student.
- **Backend:** A FastAPI service verifies Google sign-in, handles queue operations, and stores courses, sections, and queue state in MongoDB. The frontend uses JavaScript and polls for updates.

## Engineering decisions

- **Keep the queue usable without the model.** Question triage asks for structured output and falls back to rules when the model is unavailable. Joining and serving the queue do not depend on a successful model call.
- **Avoid stale queue updates.** The client guards against overlapping polls so a slow response doesn't overwrite newer queue state.
- **Separate the demo from production data.** The interactive tour runs on simulated state, so both roles can be explored without access to a live course.

## Run locally

You’ll need Python, Node.js/npm (for the launcher), MongoDB, and a Google OAuth web client for sign-in. OpenAI credentials are optional for local development.

Create `.env` in the project root:

```env
MONGO_URL="mongodb+srv://<username>:<password>@<cluster-url>/?retryWrites=true&w=majority&appName=studyline"
MONGO_DB_NAME="studyline"
DB_RETENTION_DAYS=30
GOOGLE_CLIENT_ID="YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com"
# Optional: enables model-backed queue summaries and estimates.
OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
OPENAI_MODEL="gpt-5-mini"
```

Install dependencies:

```powershell
python -m pip install -r backend/requirements.txt
```

Start the Python backend and frontend:

```powershell
npm run dev
```

Open:

```text
http://127.0.0.1:8010/
```

## Google OAuth

The student and TA login pages use Google Identity Services. The browser receives a Google ID token, and the FastAPI backend verifies that token before creating a StudyLine session.

Create a Google OAuth 2.0 **Web application** client and replace the placeholder `GOOGLE_CLIENT_ID`. For local development, add this authorized JavaScript origin:

```text
http://127.0.0.1:8010
```

## Deploy on Render

The repository includes a `render.yaml` Blueprint for an always-on live demo using Render's
smallest paid web-service instance. In Render, create a **Blueprint**, connect this GitHub
repository, and enter the requested secret values:

- `MONGO_URL`: your MongoDB Atlas connection string.
- `GOOGLE_CLIENT_ID`: the same Google OAuth web client ID used locally.
- `OPENAI_API_KEY`: the server-side OpenAI API key used for AI summaries and estimates.

After Render assigns the service URL, add its origin (for example,
`https://studyline.onrender.com`) to the Google OAuth client's **Authorized JavaScript origins**.
MongoDB Atlas must also allow connections from Render. Keep credentials in Render's environment
settings; never commit `.env`.

The provided Blueprint deploys on commits to its linked branch and uses `/health` to check connectivity.

## Main Pages

- `frontend/demo.html`: self-contained interactive demo of the student queue and TA workflow.
- `frontend/student.html`: student login, course dashboard, shared-code join, live section queue.
- `frontend/ta.html`: TA login, course dashboard, weekly section schedule, past participated sections, sharing, editing, live queue.
