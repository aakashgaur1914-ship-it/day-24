# Production-Ready FastAPI Backend

A comprehensive, scalable, and secure backend system built with FastAPI, PostgreSQL, Redis, and Celery.

## Key Features

- **Robust Configuration**: Managed via Pydantic Settings and `.env`.
- **Structured Logging**: JSON-formatted logs for production, standard for dev.
- **Security**: CORS, rate limiting, and secure headers implemented.
- **Database**: SQLModel (ORM) with Alembic for migrations.
- **Persistence**: PostgreSQL with connection pooling.
- **Background Tasks**: Celery with Redis for asynchronous operations.
- **Health Checks**: Specialized endpoints for monitoring system components.
- **Testing**: Unit and integration tests with `pytest`.
- **Containerization**: Fully Dockerized with multi-stage builds.

## Setup & Development

### Prerequisites
- Docker & Docker Compose

### Quick Start (Docker)
1. Clone the repository.
2. Initialize environment: `cp .env.example .env` (if not already done).
3. Start the stack:
   ```bash
   docker-compose up --build
   ```
4. Access the API documentation at [http://localhost:8080/docs](http://localhost:8080/docs).

### Local Development (without Docker)
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run migrations:
   ```bash
   alembic upgrade head
   ```
3. Run the app:
   ```bash
   uvicorn app.main:app --reload --port 8080
   ```

## API Documentation
- **Swagger UI**: `/docs`
- **ReDoc**: `/redoc`

## Components
- `app/api`: Main API routes.
- `app/core`: Config, logging, and security.
- `app/db`: Database session and Redis client.
- `app/models`: SQLModel definitions.
- `app/tasks`: Celery background tasks.
- `app/middleware`: Custom logging and security middlewares.
- `tests`: Test suite.
