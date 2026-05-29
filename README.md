# Go Todo App

![Go](https://img.shields.io/badge/Go-1.23-00ADD8)
![Fiber](https://img.shields.io/badge/Fiber-v2-00ACD7)
![React](https://img.shields.io/badge/React-19-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6)
![Vite](https://img.shields.io/badge/Vite-6-646CFF)

A fullstack Todo application with a Go backend using the Fiber web framework and a React frontend built with Vite and TypeScript. This project provides a simple REST API for managing tasks with CRUD operations and an in-memory data store.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Running the Project](#running-the-project)
- [API Routes](#api-routes)
- [Contributing](#contributing)

## Features

- Create, read, update, and delete tasks
- In-memory task storage (no database required)
- RESTful API with JSON responses
- Modern React frontend with TypeScript
- Fast development with Vite HMR

## Tech Stack

**Backend:**
- Go 1.23.4
- Fiber v2.52.6 (web framework)

**Frontend:**
- React 19
- TypeScript 5.7
- Vite 6
- Bun (package manager)

## Project Structure

```
GoTodo/
├── backend/
│   ├── go.mod
│   └── main.go
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   ├── main.tsx
│   │   └── index.css
│   ├── public/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── tsconfig.app.json
│   └── tsconfig.node.json
└── README.md
```

## Screenshots

<!-- Add screenshots of your application here -->

> _Screenshots coming soon_

## Prerequisites

- Go 1.23 or higher
- Bun (for frontend package management)
- Node.js 18+ (if not using Bun)

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/shivanshsin0203/GoTodo.git
   cd GoTodo
   ```

2. Install backend dependencies:
   ```bash
   cd backend
   go mod download
   ```

3. Install frontend dependencies:
   ```bash
   cd ../frontend
   bun install
   # or if using npm:
   # npm install
   ```

## Running the Project

### Start the Backend Server

```bash
cd backend
go run main.go
```

The backend server will start on `http://localhost:3001`.

### Start the Frontend Development Server

In a separate terminal:

```bash
cd frontend
bun run dev
# or if using npm:
# npm run dev
```

The frontend will be available at `http://localhost:5173` (default Vite port).

### Frontend Scripts

| Command | Description |
|---------|-------------|
| `bun run dev` | Start development server with HMR |
| `bun run build` | Build for production |
| `bun run preview` | Preview production build |
| `bun run lint` | Run ESLint |

## API Routes

The backend provides the following REST API endpoints:

### `GET /`
Returns a simple "Hello, World!" message.

### `POST /add`
Add a new task.

**Request Body:**
```json
{
  "name": "string",
  "message": "string"
}
```

**Response:**
```json
{
  "data": [/* array of all tasks */],
  "message": "Task Added Successfully"
}
```

### `GET /list`
Retrieve all tasks.

**Response:**
```json
{
  "data": [/* array of all tasks */],
  "message": "List of Tasks"
}
```

### `PUT /update/:id`
Mark a task as completed by its ID.

**Response:**
```json
{
  "data": [/* updated array of tasks */],
  "message": "Task Updated Successfully"
}
```

### `DELETE /delete/:id`
Delete a task by its ID.

**Response:**
```json
{
  "data": [/* remaining tasks */],
  "message": "Task Deleted Successfully"
}
```

### Task Object Structure

```json
{
  "id": 123,
  "name": "string",
  "task": "string",
  "completed": false
}
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request