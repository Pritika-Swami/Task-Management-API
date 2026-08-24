# Task-Management-API
# Task Manager API

A RESTful backend API for managing tasks, built with Node.js and Express.js.

This is my first backend project. The main goal is to learn how backend applications work by building a complete API from scratch and gradually adding features.

## Features

The project will include:

* User registration and login
* Create, view, update, and delete tasks
* Mark tasks as completed
* Set task priorities
* Set due dates
* Filter and sort tasks
* Authentication and authorization
* Input validation
* Error handling

## Tech Stack

* Node.js
* Express.js
* PostgreSQL
* JWT for authentication
* bcrypt for password hashing
* Postman for API testing

## Project Structure

```text
task-manager-api/
│
├── src/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── config/
│   ├── app.js
│   └── server.js
│
├── .env
├── .gitignore
├── package.json
└── README.md
```

The structure may change as the project develops.

## Getting Started

### Clone the repository

```bash
git clone <repository-url>
cd task-manager-api
```

### Install dependencies

```bash
npm install
```

### Environment variables

Create a `.env` file in the root directory:

```env
PORT=5000
DATABASE_URL=your_database_url
JWT_SECRET=your_secret_key
```

Do not commit the `.env` file to the repository.

### Run the server

For development:

```bash
npm run dev
```

For production:

```bash
npm start
```

The server will run on:

```text
http://localhost:5000
```

## API Endpoints

### Authentication

| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| POST   | `/api/auth/register` | Register a new user |
| POST   | `/api/auth/login`    | Login               |

### Tasks

| Method | Endpoint         | Description         |
| ------ | ---------------- | ------------------- |
| GET    | `/api/tasks`     | Get all tasks       |
| POST   | `/api/tasks`     | Create a task       |
| GET    | `/api/tasks/:id` | Get a specific task |
| PATCH  | `/api/tasks/:id` | Update a task       |
| DELETE | `/api/tasks/:id` | Delete a task       |

## Example Task

```json
{
  "title": "Learn Express middleware",
  "description": "Understand how Express middleware works",
  "status": "pending",
  "priority": "high",
  "dueDate": "2026-09-01"
}
```

## Authentication

Protected routes will use JWT authentication.

The token will be sent through the `Authorization` header:

```text
Authorization: Bearer <token>
```

Users will only be able to access and modify their own tasks.

## Testing

The API will be tested using Postman.

I will test things such as:

* Successful requests
* Invalid input
* Missing authentication
* Invalid task IDs
* Tasks that do not exist
* Server errors

## What I Am Learning

The main purpose of this project is to understand the fundamentals of backend development.

Some of the concepts I will learn while building it are:

* Node.js
* Express.js
* REST APIs
* HTTP methods and status codes
* Routing
* Middleware
* CRUD operations
* PostgreSQL
* Authentication and authorization
* Password hashing
* Input validation
* Error handling
* Environment variables
* Git and GitHub
* Deployment

## Future Improvements

Once the basic version is working, I may add:

* Pagination
* Search
* Advanced filtering
* Task categories
* Tags
* Email notifications
* Automated tests
* API documentation
* Rate limiting
* Redis caching
* Docker

## Project Status

Currently in development.

This project is being built as I learn backend development with Node.js and Express.js. The goal is to understand the concepts rather than simply follow a tutorial.

