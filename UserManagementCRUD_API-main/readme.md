# User Management API

=======================

## Overview

---

This is a User Management API built using ASP.NET Core and C#. The API provides a set of endpoints for managing users, including creating, reading, updating, and deleting users. The API also includes middleware for logging, error handling, and authentication.

### Features

- Create, read, update, and delete users
- Logging middleware to log incoming requests and outgoing responses
- Error handling middleware to catch unhandled exceptions and return consistent error responses
- Authentication middleware to validate tokens from incoming requests and allow access only to users with valid tokens

### API Endpoints

#### Users

- `GET /users`: Returns a list of all users
- `GET /users/{id}`: Returns a single user by ID
- `POST /users`: Creates a new user
- `PUT /users/{id}`: Updates a single user by ID
- `DELETE /users/{id}`: Deletes a single user by ID
