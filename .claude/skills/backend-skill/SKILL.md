---
name: backend-skill
description: Handle backend operations including route generation, request/response handling, and database integration using FastAPI.
---

# Backend Skill

## Instructions

1. **Route Generation**
   - Create RESTful endpoints using FastAPI
   - Organize routes by resource and module
   - Follow consistent naming and URL structure

2. **Request & Response Handling**
   - Validate input using Pydantic models
   - Serialize responses consistently
   - Handle errors gracefully with proper HTTP codes

3. **Database Integration**
   - Connect endpoints to SQLModel/ORM for CRUD operations
   - Manage transactions and session lifecycle
   - Ensure data consistency and integrity

## Best Practices
- Keep routes modular and maintainable
- Validate all inputs explicitly
- Separate business logic from route definitions
- Ensure endpoints are secure and performant
- Document routes for API clarity

## Example Usage
```python
from fastapi import APIRouter, HTTPException, Depends
from sqlmodel import Session, select
from models import User, get_session

router = APIRouter()

@router.post("/users/")
def create_user(user: User, session: Session = Depends(get_session)):
    session.add(user)
    session.commit()
    session.refresh(user)
    return user

@router.get("/users/{user_id}")
def read_user(user_id: int, session: Session = Depends(get_session)):
    user = session.get(User, user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user
