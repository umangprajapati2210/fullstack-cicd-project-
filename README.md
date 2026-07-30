# Fullstack CI/CD Project

A full-stack application with React frontend, Node.js backend, MongoDB database, and Nginx reverse proxy — all containerized with Docker.

## Architecture

```
Nginx (port 80)
├── / → React Frontend (serve, port 80)
├── /api → Node.js Backend (Express, port 5000)
└── Backend → MongoDB (port 27017)
```

## Services

| Service  | Tech Stack          | Port |
|----------|---------------------|------|
| Frontend | React + Vite        | 80   |
| Backend  | Node.js + Express   | 5000 |
| Database | MongoDB 7           | 27017|
| Proxy    | Nginx               | 80   |

## Getting Started

### Prerequisites
- Docker & Docker Compose

### Run the app
```bash
docker compose up --build
```

Access at `http://localhost`.

