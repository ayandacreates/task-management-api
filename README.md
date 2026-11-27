# Task Management REST API

A RESTful backend service for managing tasks, built with **Java 21**, **Spring Boot**, **Spring Data JPA**, and **PostgreSQL**.

## Features
- Full CRUD operations for tasks (`TODO`, `IN_PROGRESS`, `COMPLETED`)
- Filter tasks by status or search by title keyword
- Request payload validation with Jakarta Bean Validation
- Centralized exception handling returning structured JSON error responses
- Automatic `createdAt` and `updatedAt` audit timestamps

## Tech Stack
- **Language:** Java 21
- **Framework:** Spring Boot 3 (Spring Web, Spring Data JPA, Validation)
- **Database:** PostgreSQL
- **Build Tool:** Maven

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/tasks` | Get all tasks (optional query params: `?status=TODO` or `?search=keyword`) |
| `GET` | `/api/tasks/{id}` | Get a single task by ID |
| `POST` | `/api/tasks` | Create a new task |
| `PUT` | `/api/tasks/{id}` | Update an existing task |
| `PATCH` | `/api/tasks/{id}/status?status=COMPLETED` | Update only the task status |
| `DELETE` | `/api/tasks/{id}` | Delete a task |

## Sample Request (`POST /api/tasks`)

```json
{
  "title": "Build REST API Portfolio Project",
  "description": "Implement Spring Boot endpoints and connect PostgreSQL",
  "status": "IN_PROGRESS",
  "dueDate": "2026-12-01"
}
```

## Setup & Running Locally
1. Create a PostgreSQL database named `task_manager_db`.
2. Update `src/main/resources/application.properties` with your PostgreSQL username and password.
3. Run `TaskManagerApplication.java` in IntelliJ IDEA (or run via Maven).
