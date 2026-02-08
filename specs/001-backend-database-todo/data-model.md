# Data Model: Backend & Database for Full-Stack Todo App

## Entity: User
**Description**: Represents an authenticated user in the system who owns tasks

**Fields**:
- `id`: Integer (Primary Key, Auto-increment)
- `email`: String (Unique, Required, Email Format Validation)
- `created_at`: DateTime (Auto-populated Timestamp)
- `updated_at`: DateTime (Auto-populated and Updated Timestamp)

**Validation Rules**:
- Email must be unique across all users
- Email must follow standard email format validation
- Created timestamp automatically set on record creation
- Updated timestamp automatically updated on any modification

## Entity: Task
**Description**: Represents a todo item owned by a specific user

**Fields**:
- `id`: Integer (Primary Key, Auto-increment)
- `title`: String (Required, Max Length: 255 characters)
- `description`: Text (Optional, Variable Length)
- `completed`: Boolean (Default: False)
- `user_id`: Integer (Foreign Key to User.id, Required)
- `created_at`: DateTime (Auto-populated Timestamp)
- `updated_at`: DateTime (Auto-populated and Updated Timestamp)

**Relationships**:
- `user_id` → `User.id` (Many-to-One relationship)
- A User can have many Tasks
- A Task belongs to exactly one User

**Validation Rules**:
- Title is required and must not exceed 255 characters
- Task must belong to a valid user (foreign key constraint)
- Completed status defaults to False when task is created
- User can only access tasks they own (enforced by application logic)

**State Transitions**:
- `created` → `active` (initial state upon creation)
- `active` → `completed` (when marked complete via PATCH)
- `completed` → `active` (when marked incomplete via PATCH)

## Database Schema Constraints
- Foreign key constraint: Task.user_id references User.id
- Unique constraint: User.email must be unique
- Not-null constraints: All required fields
- Indexes: On user_id for efficient querying of user-specific tasks