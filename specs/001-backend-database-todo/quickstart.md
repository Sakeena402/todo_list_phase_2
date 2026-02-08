# Quickstart Guide: Backend & Database for Full-Stack Todo App

## Prerequisites
- Python 3.11+
- Poetry or pip for dependency management
- Neon PostgreSQL database instance
- Environment variables configured

## Setup Instructions

### 1. Clone and Navigate
```bash
git clone <repository-url>
cd <project-root>
```

### 2. Install Dependencies
Using Poetry:
```bash
poetry install
poetry shell
```

Or using pip:
```bash
pip install -r requirements.txt
```

### 3. Environment Variables
Create a `.env` file with the following variables:
```env
DATABASE_URL=postgresql://username:password@neon-host/dbname
BETTER_AUTH_SECRET=your-jwt-secret-key
```

### 4. Database Setup
Initialize the database and run migrations:
```bash
# Create initial migration
alembic revision --autogenerate -m "Initial migration"

# Apply migrations
alembic upgrade head
```

### 5. Run the Application
```bash
uvicorn app.main:app --reload --port 8000
```

## API Endpoints

### Authentication Required Endpoints
All endpoints require JWT authentication in the Authorization header:
```
Authorization: Bearer <jwt_token>
```

#### Task Management
- `GET /api/{user_id}/tasks` - Retrieve user's tasks
- `POST /api/{user_id}/tasks` - Create a new task
- `GET /api/{user_id}/tasks/{id}` - Get a specific task
- `PUT /api/{user_id}/tasks/{id}` - Update a task
- `DELETE /api/{user_id}/tasks/{id}` - Delete a task
- `PATCH /api/{user_id}/tasks/{id}/complete` - Toggle task completion status

## Testing
Run the test suite:
```bash
pytest
```

## Configuration
The application uses settings from:
- Environment variables
- Configuration file (config.py)
- Default values for optional settings