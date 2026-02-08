# Quickstart Guide: Frontend for Full-Stack Todo App

## Prerequisites
- Node.js 18+
- npm or yarn package manager
- Access to backend API with valid endpoints
- Environment variables configured

## Setup Instructions

### 1. Clone and Navigate
```bash
git clone <repository-url>
cd <project-root>
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Environment Variables
Create a `.env` file with the following variables:
```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
NEXT_PUBLIC_JWT_SECRET=your-jwt-secret-key
```

### 4. Run the Application
Development mode:
```bash
npm run dev
# or
yarn dev
```

Production build:
```bash
npm run build
npm run start
# or
yarn build
yarn start
```

## API Integration

### API Client Configuration
The application uses a centralized API client that handles:
- JWT token inclusion in Authorization header
- Request/response interception
- Error handling and retry logic
- Loading state management

### Available Endpoints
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

## Component Structure

### Pages
- `app/page.tsx` - Landing page
- `app/tasks/page.tsx` - Task management page
- `app/login/page.tsx` - Authentication page

### Components
- `components/TaskCard.tsx` - Displays individual task information
- `components/TaskForm.tsx` - Handles task creation and editing
- `components/TaskList.tsx` - Manages task listing and filtering
- `components/ProtectedRoute.tsx` - Handles authentication checks

### Hooks
- `hooks/useTasks.ts` - Manages task-related state and API calls
- `hooks/useAuth.ts` - Handles authentication state and JWT management
- `hooks/useApi.ts` - Generic API hook with error handling

## Testing
Run the test suite:
```bash
npm test
# or
yarn test
```

## Configuration
The application uses Next.js configuration for:
- Environment variables
- Build optimizations
- API routes proxy (if needed)
- Image optimization settings