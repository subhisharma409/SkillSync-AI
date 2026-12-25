SkillSync AI
An AI-powered student career intelligence and skill-gap tracking platform.

SkillSync AI is designed to help students understand how their current skills, projects, learning progress, and coding activity align with their career goals. It provides a centralized career-readiness dashboard with skill insights, progress tracking, recommendations, and profile information.
Project status: The repository currently contains a React frontend with dashboard pages and sample/mock user data, plus an initial FastAPI backend foundation. The frontend implementation notes state that pages currently use mock data and are intended to be connected to backend APIs as those APIs become available. AI-powered analysis and production integrations should therefore be treated as planned/in-progress capabilities unless implemented separately.

Table of contents
- Why SkillSync AI?
- Current capabilities
- Technology stack
- Repository structure
- Getting started
  - Prerequisites
  - Frontend setup
  - Backend setup
- Environment variables
- Running the application
- Backend endpoints currently available
- Development notes
- Roadmap
- Contributing
- License
Why SkillSync AI?
Students often learn technologies without having a clear picture of which skills are important for their target role or where their biggest gaps are. SkillSync AI aims to make that process more structured by helping students:
- Build a profile around their education, career goals, skills, and projects.
- Review their current skill levels and areas that need improvement.
- Track learning and coding progress over time.
- View recommendations that can guide their next learning steps.
- Work toward stronger career and placement readiness.
The long-term goal is to move beyond a static progress dashboard toward evidence-based skill-gap analysis and personalized career guidance.
Current capabilities
The current frontend includes the following screens and dashboard components:
Area	What it provides
Authentication UI	Login and multi-step registration screens
Dashboard	Career-readiness overview, profile completion, skill overview, progress, recommendations, achievements, and upcoming events
Profile	Student profile information
Skills	Overview of skills and skill gaps
Progress	Progress analytics and visualizations
Projects	Project portfolio area
Achievements	Achievement and milestone area
Recommendations	Career and learning recommendation area
Resume Builder	Resume-building interface
Settings	User settings interface
The dashboard's sample data includes skills, skill-gap priorities, coding profiles (GitHub, LeetCode, Codeforces, CodeChef, and Kaggle), achievements, recommendations, and progress history. These are demonstration data in the current frontend, not verified live account integrations.
Technology stack
Frontend
- React 19
- Vite
- React Router
- Axios
- Tailwind CSS
- Recharts
- Lucide React and React Icons
- React Hot Toast
Backend
- Python
- FastAPI
- Uvicorn
- Pydantic and pydantic-settings
- SQLAlchemy
- PostgreSQL driver (psycopg)
- Alembic
- JWT-related packages (python-jose, passlib, bcrypt)
- Pytest and pytest-asyncio
Repository structure
SkillSync-AI/
├── .github/
│   └── workflows/
│       └── deploy-frontend.yml
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   └── main.py
│   ├── .env.example
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── constants/
│   │   ├── context/
│   │   ├── data/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   └── services/
│   ├── .env.example
│   └── package.json
└── README.md
Getting started
Prerequisites
Install the following before running the project:
- Node.js (a current LTS release recommended)
- npm
- Python 3.10 or later
- pip
- PostgreSQL, if you are configuring the backend database
Frontend setup
1. Clone the repository:
   git clone https://github.com/subhisharma409/SkillSync-AI.git
   cd SkillSync-AI
2. Move into the frontend directory:
   cd frontend
3. Install dependencies:
   npm install
4. Create a local environment file from the example:
   Windows PowerShell
   Copy-Item .env.example .env
   macOS / Linux
   cp .env.example .env
5. Start the development server:
   npm run dev
6. Open the local URL printed by Vite (typically http://localhost:5173).
Backend setup
Open a second terminal from the repository root.
1. Move into the backend directory:
   cd backend
2. Create and activate a virtual environment:
   Windows PowerShell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   macOS / Linux
   python3 -m venv .venv
   source .venv/bin/activate
3. Install Python dependencies:
   pip install -r requirements.txt
4. Create the backend environment file:
   Windows PowerShell
   Copy-Item .env.example .env
   macOS / Linux
   cp .env.example .env
5. Update the values in backend/.env, especially DATABASE_URL and SECRET_KEY, before starting the API. A PostgreSQL database must exist if the configured database connection is used by future database-backed features.
6. Start the API from the backend directory:
   uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
7. Visit:
   - API root: http://127.0.0.1:8000/
   - Health check: http://127.0.0.1:8000/health
   - Interactive API documentation: http://127.0.0.1:8000/docs
   - ReDoc: http://127.0.0.1:8000/redoc
Environment variables
Frontend (frontend/.env)
Variable	Purpose	Example
VITE_API_BASE_URL	Base URL used by the Axios API client	http://127.0.0.1:8000
Backend (backend/.env)
Variable	Purpose
APP_NAME	Application name
APP_VERSION	API/application version
ENVIRONMENT	Runtime environment
DEBUG	Debug mode
HOST / PORT	Server host and port
DATABASE_URL	PostgreSQL connection string
SECRET_KEY	Secret used for token signing; replace the example value
ALGORITHM	JWT signing algorithm
ACCESS_TOKEN_EXPIRE_MINUTES	Access-token lifetime
REFRESH_TOKEN_EXPIRE_DAYS	Refresh-token lifetime
FRONTEND_URL	Frontend origin setting
LOG_LEVEL	Logging level
OPENAI_API_KEY	Optional AI provider credential
GEMINI_API_KEY	Optional AI provider credential
GITHUB_CLIENT_ID / GITHUB_CLIENT_SECRET	Optional GitHub OAuth credentials
Security: Never commit .env files, API keys, OAuth secrets, database passwords, or production signing keys. Use strong unique secrets outside local development.
Running the application
Run the frontend and backend in separate terminals:

Terminal 1 — backend
cd backend
# Activate the virtual environment first
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
Terminal 2 — frontend
cd frontend
npm run dev
The frontend API client defaults to http://127.0.0.1:8000 and can be configured through VITE_API_BASE_URL.
Backend endpoints currently available
The FastAPI application currently defines these basic endpoints:
Method	Endpoint	Description
GET	/	API welcome message and version
GET	/health	Basic health status
The frontend contains service modules and endpoint constants for authentication, dashboard, profile, skills, projects, progress, achievements, recommendations, resume, and settings. These client-side references do not mean corresponding backend routes are already implemented. The API router is currently a placeholder.
Development notes
- The frontend implementation document describes the dashboard pages as using sample data from frontend/src/data/userData.js.
- Authentication context and registration wiring are described as temporary frontend implementations.
- The frontend includes an Axios client with bearer-token handling and a redirect on HTTP 401 responses.
- The backend currently provides the FastAPI application shell, CORS configuration, root route, and health-check route.
- Database, authentication, AI-provider, and GitHub OAuth settings are represented in backend configuration, but credentials/configuration alone do not establish that those integrations are fully implemented.
- The repository includes frontend lint and build scripts:
  cd frontend
  npm run lint
  npm run build
Roadmap
The following are potential next steps for the product; they should be marked complete only after implementation and testing:
- [ ] Connect frontend authentication flows to working backend endpoints.
- [ ] Implement persistent student profiles and skill records.
- [ ] Integrate verified evidence from projects and coding profiles.
- [ ] Build role-specific skill requirement profiles.
- [ ] Implement skill-gap analysis against a student's selected career goal.
- [ ] Generate personalized learning recommendations and action plans.
- [ ] Add progress history and readiness tracking backed by persistent data.
- [ ] Integrate relevant internships, hackathons, and other student opportunities.
- [ ] Add automated tests and deployment documentation for the full application.
Contributing
Contributions, suggestions, and bug reports are welcome.
1. Fork the repository.
2. Create a feature branch:
   git checkout -b feature/your-feature-name
3. Make your changes and run the relevant checks.
4. Commit your work:
   git commit -m "Add: describe your change"
5. Push your branch and open a Pull Request.
License
No license file was present in the inspected repository at the time this README was prepared. Until a license is added, assume that standard copyright applies and that reuse, modification, and redistribution are not automatically granted. Add a LICENSE file if you intend to publish the project under an open-source license.
Repository: subhisharma409/SkillSync-AI
