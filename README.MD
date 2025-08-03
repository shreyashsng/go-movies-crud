# Go Movies CRUD API

A simple RESTful API for managing movies, built with Go and [Gorilla Mux](https://github.com/gorilla/mux).

## Features

- List all movies
- Get a movie by ID
- Create a new movie
- Update an existing movie
- Delete a movie

## Getting Started

1. **Install dependencies:**
   ```
   go mod tidy
   ```

2. **Run the server:**
   ```
   go run main.go
   ```

3. **API Endpoints:**

   - `GET    /movies`         - List all movies
   - `GET    /movies/{id}`    - Get a movie by ID
   - `POST   /movies`         - Create a new movie
   - `PUT    /movies/{id}`    - Update a movie
   - `DELETE /movies/{id}`    - Delete a movie

The server runs on `http://localhost:8000`.

## Example Movie JSON

```json
{
  "isbn": "123456",
  "title": "Example Movie",
  "director": {
    "firstname": "John",
    "lastname": "Doe"
  }
}
```