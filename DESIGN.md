# Design — ScholarMind

## Architecture Overview

User (Browser)
     |
     v
Frontend (React)
     |
     v
Backend API (FastAPI)
     |
     |--> Auth Service (JWT-based login/signup)
     |--> Database (PostgreSQL + pgvector) 
     |--> arXiv API (fetch paper metadata)
     |--> AI Service (embeddings + LLM for Q&A, summaries, quizzes)
     |
     v
Deployed on Azure (App Service + Azure Database for PostgreSQL)
CI/CD via GitHub Actions

## Component Breakdown

### backend/
- `auth/` — signup, login, JWT token generation and verification
- `models/` — database table definitions (User, Paper, Folder, Tag, Note)
- `routes/` — API endpoints (e.g. /papers, /auth, /ask)
- `services/arxiv_client.py` — talks to the arXiv API to fetch paper metadata
- `services/ai_engine.py` — handles embeddings, RAG-based Q&A, summarization, quiz generation
- `database.py` — database connection setup

### frontend/
- Login/Signup pages
- Dashboard — list of user's papers, folders, tags
- Paper view page — shows paper details, chat box to ask questions, summary, quiz

## Tech Choices and Why

- **FastAPI (backend):** async support, automatic input validation, auto-generates 
  API documentation — faster to build and safer than manually validating inputs
- **PostgreSQL + pgvector:** one database handles both normal data (users, papers) 
  AND AI embeddings (for the Q&A feature) — avoids running two separate databases
- **React (frontend):** industry-standard, component-based, widely expected skill 
  for full-stack roles
- **JWT for auth:** stateless, scalable, standard approach for API-based apps
- **Azure for deployment:** free student credit available, avoids upfront cost

## Data Flow Example: Asking a Question About a Paper
1. User types a question in the frontend chat box
2. Frontend sends question + paper ID to backend `/ask` endpoint
3. Backend retrieves relevant text chunks from that paper using vector search
4. Backend sends those chunks + the question to the AI model
5. AI model generates an answer, backend returns it to frontend
6. Frontend displays the answer to the user

## Known Limitations (v1)
- Single AI model provider (no fallback if AI API is down)
- No real-time updates (user must refresh to see changes)
- Vector search limited to papers already uploaded (no external paper search yet)