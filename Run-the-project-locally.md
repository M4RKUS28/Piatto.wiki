## Prerequisites
- Git installed
- Node.js LTS installed
- A shell that can run bash scripts (Git Bash or WSL on Windows)
- Values for backend .env

## Backend setup
- Using Git Bash/WSL:
````bash
cd backend
cp .env.example .env
# Open .env and fill in required values
chmod +x ./run.sh
./run.sh u
````
- Using Windows PowerShell:
````powershell
cd backend
Copy-Item .env.example .env
# Open .env and fill in required values
# Run the script from Git Bash/WSL:
#   ./run.sh u
````

## Frontend setup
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
