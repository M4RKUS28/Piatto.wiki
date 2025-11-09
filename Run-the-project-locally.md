Here’s a copy‑ready Markdown snippet you can paste into your GitHub Wiki “Run it locally” page, with the added “Copy credentials file” step placed right alongside the .env setup.

## Run the project locally

## 1. Prerequisites
- Git
- Node.js (LTS recommended)
- Bash shell (Git Bash, WSL, or macOS/Linux)
- Google Cloud service account JSON (for bucket / API access)
- Values for backend environment variables

## 2. Backend setup
```bash
cd backend
cp .env.example .env
# Open .env and fill in required values (keys, IDs, etc.)
```

#### 2.1 Copy credentials file
Place your Google service account key file into the backend directory and name it exactly:
```
backend/service-key.json
```

Make sure this line exists (or stays) in `.env`:
```properties
GOOGLE_APPLICATION_CREDENTIALS=service-key.json
```

(Already ignored by .gitignore: don’t commit the key.)

If you run the backend from a different working directory and it fails to locate the file, switch to an absolute path:
```properties
GOOGLE_APPLICATION_CREDENTIALS=/absolute/path/to/your/project/backend/service-key.json
```

#### 2.2 Start backend
```bash
chmod +x ./run.sh
./run.sh u
```

## 3. Frontend setup
Open a new terminal:
````bash
cd frontend
npm install
npm run dev
````

## Access
- Frontend: http://localhost:5173 (or the port shown in the terminal)
- Backend: Port defined by your .env/run.sh (check the backend logs)

## Troubleshooting
- If ./run.sh is not recognized on Windows, run it from Git Bash or WSL.
- If a port is in use, change it in the frontend (vite) config or start with a different port.
- After changing .env, restart the backend script.
