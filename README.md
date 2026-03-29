# SearchEngine API

> Full-text and vector search with faceting and relevance tuning

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
C, HTTP Server, SQLite, Makefile

## 🏗️ Architecture
Backend service with C, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/searchengine-api
cd searchengine-api

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
