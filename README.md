# Code Evaluation Platform (Online Judge System)

A full-stack online coding judge (similar to HackerRank and LeetCode) that supports automated compilation, sandboxed execution, and real-time test-case evaluation across **Python, C, C++, and Java**.

## Tech Stack
- **Frontend:** React 19, Vite, Monaco Editor (`@monaco-editor/react`), React Router DOM, Axios
- **Backend:** Node.js, Express 5, PostgreSQL (`pg`), JWT (`jsonwebtoken`), `bcryptjs`
- **Sandboxed Execution:** Docker (`python`, `c`, `cpp`, `java` runners)

## Key Features
- **Multi-Language Sandboxed Judge:** Executes user submissions in isolated Docker containers (`--network none`, `128m` memory limit, `0.5` CPU, `3000ms` timeout / TLE detection).
- **Test Case Validation:** Supports public and hidden test cases with `stdin` piping and automated output comparison.
- **Authentication & Roles:** JWT-based login/registration (`/auth`), user submissions history (`/submissions`), leaderboard (`/leaderboard`), and an Admin Dashboard (`/admin`).
- **Interactive Code Editor:** Integrated Monaco Editor with language templates on problem pages.

## Project Structure
```
code-eval-platform/
├── backend/
│   ├── docker/          # Isolated runners (c-runner, cpp-runner, java-runner, python-runner)
│   └── src/
│       ├── db/          # PostgreSQL connection & schema
│       ├── judge/       # Language executors & output comparison
│       ├── middleware/  # JWT auth middleware
│       ├── models/      # Data models
│       └── routes/      # /auth, /problems, /run, /submit, /submissions, /leaderboard, /admin
└── frontend/
    └── src/
        ├── components/
        ├── pages/       # Problems, ProblemDetails, Submissions, Leaderboard, Login, Register, AdminDashboard
        └── services/
```
