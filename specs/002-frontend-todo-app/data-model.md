# Data Model: Frontend for Full-Stack Todo App

## Entity: Task
**Description**: Represents a user's todo item displayed and managed in the frontend application

**Fields**:
- `id`: number (Unique identifier for the task)
- `title`: string (Required, displayed as main task text)
- `description`: string | null (Optional, detailed information about the task)
- `completed`: boolean (Indicates completion status)
- `userId`: number (Identifies which user owns the task)
- `createdAt`: string (ISO date string for creation timestamp)
- `updatedAt`: string (ISO date string for last update timestamp)

**Validation Rules**:
- Title must be provided and not exceed 255 characters
- Description can be null or a string up to 1000 characters
- Completed status is a boolean with default value false
- userId must match the authenticated user's ID
- createdAt and updatedAt are ISO date strings in UTC

**State Transitions**:
- `created` → `active` (initial state upon creation)
- `active` → `completed` (when marked complete via UI interaction)
- `completed` → `active` (when marked incomplete via UI interaction)

## Entity: User
**Description**: Represents an authenticated user in the frontend application

**Fields**:
- `id`: number (Unique identifier for the user)
- `email`: string (Email address for identification)
- `token`: string (JWT token for API authentication)
- `isLoggedIn`: boolean (Current authentication status)

**Validation Rules**:
- Email must follow standard email format validation
- Token must be a valid JWT format
- isLoggedIn reflects current authentication state

## Entity: API Response
**Description**: Standardized structure for API responses

**Fields**:
- `success`: boolean (Indicates if the request was successful)
- `data`: any (The returned data, varies by endpoint)
- `error`: string | null (Error message if request failed)
- `statusCode`: number (HTTP status code)

## Frontend State Structure
**Description**: Internal state management for the frontend application

**Components**:
- `tasks`: Array<Task> (Current list of tasks for the user)
- `loading`: boolean (Indicates if API requests are in progress)
- `error`: string | null (Current error message to display)
- `auth`: User (Current user's authentication state)