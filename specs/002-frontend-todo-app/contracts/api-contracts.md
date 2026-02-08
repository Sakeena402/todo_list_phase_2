# API Contracts: Frontend for Full-Stack Todo App

## Overview
This document outlines the API contracts between the frontend and backend services for the Todo application. All endpoints require JWT authentication in the Authorization header.

## Authentication Headers
All authenticated requests must include:
```
Authorization: Bearer <jwt_token>
```

## Task Management Endpoints

### GET /api/{user_id}/tasks
**Description**: Retrieve all tasks for a specific user

**Headers**:
- `Authorization`: Bearer token

**Parameters**:
- `user_id` (path): The ID of the user whose tasks to retrieve

**Response**:
- `200 OK`: Array of Task objects
```json
[
  {
    "id": 1,
    "title": "Task title",
    "description": "Task description",
    "completed": false,
    "userId": 1,
    "createdAt": "2026-01-11T10:00:00Z",
    "updatedAt": "2026-01-11T10:00:00Z"
  }
]
```

### POST /api/{user_id}/tasks
**Description**: Create a new task for a user

**Headers**:
- `Authorization`: Bearer token

**Parameters**:
- `user_id` (path): The ID of the user creating the task

**Request Body**:
```json
{
  "title": "New task title",
  "description": "Task description",
  "completed": false
}
```

**Response**:
- `201 Created`: Created Task object
```json
{
  "id": 1,
  "title": "New task title",
  "description": "Task description",
  "completed": false,
  "userId": 1,
  "createdAt": "2026-01-11T10:00:00Z",
  "updatedAt": "2026-01-11T10:00:00Z"
}
```

### GET /api/{user_id}/tasks/{id}
**Description**: Get a specific task for a user

**Headers**:
- `Authorization`: Bearer token

**Parameters**:
- `user_id` (path): The ID of the user
- `id` (path): The ID of the task

**Response**:
- `200 OK`: Task object
```json
{
  "id": 1,
  "title": "Task title",
  "description": "Task description",
  "completed": false,
  "userId": 1,
  "createdAt": "2026-01-11T10:00:00Z",
  "updatedAt": "2026-01-11T10:00:00Z"
}
```

### PUT /api/{user_id}/tasks/{id}
**Description**: Update a specific task for a user

**Headers**:
- `Authorization`: Bearer token

**Parameters**:
- `user_id` (path): The ID of the user
- `id` (path): The ID of the task

**Request Body**:
```json
{
  "title": "Updated task title",
  "description": "Updated task description",
  "completed": true
}
```

**Response**:
- `200 OK`: Updated Task object
```json
{
  "id": 1,
  "title": "Updated task title",
  "description": "Updated task description",
  "completed": true,
  "userId": 1,
  "createdAt": "2026-01-11T10:00:00Z",
  "updatedAt": "2026-01-11T11:00:00Z"
}
```

### DELETE /api/{user_id}/tasks/{id}
**Description**: Delete a specific task for a user

**Headers**:
- `Authorization`: Bearer token

**Parameters**:
- `user_id` (path): The ID of the user
- `id` (path): The ID of the task

**Response**:
- `204 No Content`: Task successfully deleted

### PATCH /api/{user_id}/tasks/{id}/complete
**Description**: Toggle the completion status of a specific task

**Headers**:
- `Authorization`: Bearer token

**Parameters**:
- `user_id` (path): The ID of the user
- `id` (path): The ID of the task

**Request Body**:
```json
{
  "completed": true
}
```

**Response**:
- `200 OK`: Updated Task object
```json
{
  "id": 1,
  "title": "Task title",
  "description": "Task description",
  "completed": true,
  "userId": 1,
  "createdAt": "2026-01-11T10:00:00Z",
  "updatedAt": "2026-01-11T11:00:00Z"
}
```

## Error Responses
All error responses follow this structure:
```json
{
  "error": "Error message",
  "statusCode": 400
}
```

### Common Error Codes:
- `400 Bad Request`: Invalid request parameters or payload
- `401 Unauthorized`: Missing or invalid authentication token
- `403 Forbidden`: Insufficient permissions to access the resource
- `404 Not Found`: Resource not found
- `500 Internal Server Error`: Server-side error occurred