# Project

## Prerequisites
- Node.js >= 18
- npm >= 7

## Setup

Install all workspace dependencies from the repo root:

```bash
npm install
```

## Running the backend

```bash
npm run start:backend
```

Server starts on `http://localhost:3000`. Health check: `GET /health`.

## Running the frontend

```bash
npm run start:frontend
```

UI available at `http://localhost:5173`.

## Environment variables

Copy the example files and populate values before running each service:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

See each `.env.example` for required variables.