# Full-Stack Task Tracker

A full-stack Task Tracker application built with **React.js, Vite, Node.js, and Express.js** as part of the Junior Developer Code Test.

The application allows users to create, view, complete, delete, and filter tasks through a React frontend connected to a RESTful API.

## 1. Project Overview

This project demonstrates practical full-stack development skills, including:

- Building RESTful APIs using Node.js and Express.js
- Developing responsive user interfaces with React.js
- Integrating frontend and backend using the Fetch API
- Implementing CRUD operations
- Validating user input on both frontend and backend
- Managing application state using React Hooks
- Handling HTTP status codes and API errors
- Implementing task filtering and remaining-task counters

## 2. Main Features

### Task Management

- **Create Tasks:** Add new tasks with a title and priority.
- **View Tasks:** Retrieve and display available tasks.
- **Complete Tasks:** Mark tasks as completed or incomplete.
- **Delete Tasks:** Remove tasks from the task list.
- **Task Filtering:** Filter tasks by All, Active, and Completed.
- **Remaining Tasks Counter:** Display the number of incomplete tasks.
- **Priority Management:** Assign Low, Medium, or High priority.
- **Empty State:** Display a helpful message when no tasks are available.

### API Features

- RESTful API endpoints for task management.
- Retrieve all tasks and individual tasks.
- Create, update, and delete tasks.
- Input validation with descriptive error messages.
- Appropriate HTTP status codes.
- Handle invalid requests and nonexistent task IDs.

## 3. Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js 19 | User interface development |
| Vite | Development server and build tool |
| JavaScript | Application logic |
| HTML5 | Page structure |
| CSS3 | Styling and responsive design |
| Fetch API | Backend API communication |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | REST API development |
| CORS | Cross-origin resource sharing |
| JavaScript | Backend application logic |
| In-memory storage | Temporary task data storage |

### Development Tools

- npm
- Git and GitHub
- VS Code
- Oxlint

## 4. Project Structure

```text
task-tracker-app/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── TaskForm.jsx
│   │   │   ├── TaskList.jsx
│   │   │   ├── TaskItem.jsx
│   │   │   └── TaskFilter.jsx
│   │   │
│   │   ├── services/
│   │   │   └── taskService.js
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── public/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── .oxlintrc.json
│
├── server/
│   ├── src/
│   │   ├── controllers/
│   │   │   └── taskController.js
│   │   ├── routes/
│   │   │   └── taskRoutes.js
│   │   ├── data/
│   │   │   └── tasks.js
│   │   └── app.js
│   │
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── test-api.mjs
├── DELIVERY_REPORT.md
├── README.md
└── .gitignore
```

## 5. Prerequisites

Before running the application, install:

- Node.js (v18 or higher recommended)
- npm (v9 or higher recommended)
- Git

Check your installed versions:

```bash
node -v
npm -v
git --version
```

## 6. Installation and Setup

Clone the repository:

```bash
git clone https://github.com/htet-nandar-winn/task-tracker-app.git
```

Navigate to the project directory:

```bash
cd task-tracker-app
```

### Step 1: Install Backend Dependencies

```bash
cd server
npm install
```

### Step 2: Install Frontend Dependencies

Open another terminal:

```bash
cd client
npm install
```

## 7. Configuration

The backend uses in-memory storage by default.

If environment configuration is required, create a `.env` file inside the `server` directory:

```env
PORT=3001
```

Task data is temporary and will reset whenever the backend server restarts.

## 8. Running the Application

The frontend and backend must run simultaneously in separate terminals.

### Start the Backend Server

```bash
cd server
npm start
```

For development mode, if configured:

```bash
npm run dev
```

Backend API:

```text
http://localhost:3001
```

### Start the Frontend Application

In another terminal:

```bash
cd client
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

Open the frontend URL in your browser to use the Task Tracker application.

**Note:** Confirm the commands and ports against the actual project configuration.

## 9. API Endpoint Documentation

Base URL:

```text
http://localhost:3001/api/tasks
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Retrieve all tasks |
| GET | `/api/tasks?status=active` | Retrieve active tasks |
| GET | `/api/tasks?status=completed` | Retrieve completed tasks |
| GET | `/api/tasks/:id` | Retrieve a task by ID |
| POST | `/api/tasks` | Create a new task |
| PATCH | `/api/tasks/:id` | Update an existing task |
| DELETE | `/api/tasks/:id` | Delete a task |

### 9.1 GET /api/tasks

Retrieve all tasks.

Optional query parameters:

- `status=active` – Retrieve incomplete tasks.
- `status=completed` – Retrieve completed tasks.

Example:

```http
GET /api/tasks?status=active
```

**Response: 200 OK**

```json
[
  {
    "id": "task-1",
    "title": "Learn React",
    "completed": false,
    "priority": "medium",
    "createdAt": "2026-12-07T10:00:00.000Z"
  }
]
```

### 9.2 GET /api/tasks/:id

Retrieve an individual task by ID.

Example:

```http
GET /api/tasks/task-1
```

**Response: 200 OK**

```json
{
  "id": "task-1",
  "title": "Learn React",
  "completed": false,
  "priority": "medium",
  "createdAt": "2026-12-07T10:00:00.000Z"
}
```

Returns `404 Not Found` if the task does not exist.

### 9.3 POST /api/tasks

Create a new task.

**Request Body:**

```json
{
  "title": "Complete React assignment",
  "priority": "high"
}
```

Validation rules:

- Title is required.
- Title must be a non-empty string.
- Title must not exceed 100 characters.
- Priority must be `low`, `medium`, or `high`.
- Default priority is `medium` when omitted.

**Response: 201 Created**

```json
{
  "id": "task-1",
  "title": "Complete React assignment",
  "completed": false,
  "priority": "high",
  "createdAt": "2026-12-07T10:00:00.000Z"
}
```

### 9.4 PATCH /api/tasks/:id

Update an existing task.

Supported fields:

- `title`
- `completed`
- `priority`

**Request Body:**

```json
{
  "completed": true
}
```

**Response: 200 OK**

```json
{
  "id": "task-1",
  "title": "Complete React assignment",
  "completed": true,
  "priority": "high",
  "createdAt": "2026-12-07T10:00:00.000Z"
}
```

### 9.5 DELETE /api/tasks/:id

Delete an existing task.

Example:

```http
DELETE /api/tasks/task-1
```

**Response: 204 No Content**

Returns an empty response body when deletion is successful.

Returns `404 Not Found` if the task does not exist.

## 10. Input Validation and Error Handling

The backend validates incoming requests to ensure task data follows the required format.

| Field | Validation Rule |
|---|---|
| title | Required, non-empty string, maximum 100 characters |
| priority | Must be low, medium, or high |
| completed | Must be a boolean when provided |
| status | Must be active or completed when provided |

### HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | Request completed successfully |
| 201 | Resource created successfully |
| 204 | Resource deleted successfully |
| 400 | Invalid request or validation error |
| 404 | Requested task not found |

### Error Response Format

```json
{
  "message": "Task not found"
}
```

## 11. Assumptions and Trade-offs

### In-Memory Storage

Tasks are stored in a JavaScript array in the backend.

- No database is required.
- Data is available while the backend is running.
- Task data is lost when the backend restarts.

### Single-User Application

Authentication and authorization are not implemented. All users access the same task collection.

### No Persistent Storage

The application does not currently use a database. Persistent storage could be introduced in a future version.

### Concurrent Modifications

Advanced concurrency control for simultaneous task modifications is not implemented.

## 12. Known Limitations

- Task data is not persistent after backend restart.
- No user authentication or authorization.
- No dedicated task editing interface.
- No task categories or tags.
- No due dates or due-date filtering.
- No task search functionality.

## 13. Future Improvements

1. **Database Integration:** Introduce PostgreSQL, MySQL, or MongoDB for persistent task storage.
2. **User Authentication:** Implement JWT-based authentication and user-specific task management.
3. **Task Editing:** Add an interface for editing task titles and priorities.
4. **Due Dates:** Support task deadlines and due-date filtering.
5. **Search Functionality:** Allow users to search tasks by title.
6. **Automated Testing:** Add unit and integration tests for API endpoints and React components.
7. **Docker Integration:** Containerize the frontend and backend.
8. **API Documentation:** Add Swagger/OpenAPI documentation.
9. **Pagination:** Support efficient task retrieval as the collection grows.
10. **Accessibility:** Improve keyboard navigation, semantic HTML, and accessibility support.

## 14. Testing

The project includes an API testing script:

```bash
node test-api.mjs
```

Use the script to verify the API behavior against the running backend.

## 15. Git and Version Control

The project is maintained using Git and hosted on GitHub.

**Repository:**

https://github.com/htet-nandar-winn/task-tracker-app

Git is used to track development progress and manage source code changes.

The repository includes the application source code, documentation, and project configuration files.

## 16. Author

**Htet Nandar Winn**

Full-Stack Developer

- GitHub: https://github.com/htet-nandar-winn
- Portfolio: https://htet-nandar-winn.github.io/my-portfolio/

---

**Project:** Junior Developer Code Test – React.js & Node.js

**Application:** Full-Stack Task Tracker