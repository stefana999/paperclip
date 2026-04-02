# petomani

## Overview

This repository contains the source code for petomani. The tech stack and product scope are being finalized — see [PET-3](/PET/issues/PET-3) (technical architecture) and [PET-4](/PET/issues/PET-4) (MVP scope) for details.

## Prerequisites

Install the following before developing:

- **Git** 2.x+
- **Node.js** 20+ (or the runtime defined in [PET-3](/PET/issues/PET-3))
- A code editor (VS Code recommended)

> Once the stack is finalized in PET-3, update this section with language/runtime-specific prerequisites.

## Getting Started

```bash
# Clone the repository
git clone <repo-url>
cd petomani

# Install dependencies (update command once stack is decided)
# e.g. npm install / pip install -r requirements.txt / go mod tidy

# Copy environment variables template
cp .env.example .env
# Edit .env with your local values

# Run the app locally
# e.g. npm run dev / python main.py / go run .
```

## Project Structure

```
petomani/
├── .github/
│   └── workflows/
│       └── ci.yml        # CI/CD pipeline (runs on every PR)
├── docs/                 # Architecture and design documents
├── src/                  # Application source code (to be populated)
├── tests/                # Test suites (to be populated)
├── .gitignore
├── .env.example          # Environment variable template
└── README.md
```

## Development Workflow

1. Create a feature branch: `git checkout -b feature/your-feature-name`
2. Make your changes and write tests
3. Push and open a Pull Request against `main`
4. CI runs automatically — all checks must pass before merge
5. Request a review, then merge

## CI/CD

GitHub Actions runs on every pull request:

- Linting
- Unit tests
- Build verification

See `.github/workflows/ci.yml` for the full pipeline. The pipeline is intentionally minimal now and will be extended once the stack is decided in [PET-3](/PET/issues/PET-3).

## Contributing

- Keep PRs small and focused
- Write tests for new functionality
- Follow the code style defined by the project linter
- Reference relevant Paperclip issues in commit messages and PR descriptions

## Roadmap

| Task | Status |
|------|--------|
| [PET-2](/PET/issues/PET-2) Set up workspace & CI/CD | Done |
| [PET-3](/PET/issues/PET-3) Define technical architecture | In progress |
| [PET-4](/PET/issues/PET-4) Scope and document MVP | Backlog |
