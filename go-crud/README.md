# go-crud

A minimal REST API for managing a movie collection, built with Go and the
[gorilla/mux](https://github.com/gorilla/mux) router. This project is a
small learning example that demonstrates basic CRUD (Create, Read, Update,
Delete) operations over HTTP.

> This directory previously had no dedicated README — it was only
> referenced as a one-line index entry in the parent repository's root
> `README.md`. This document expands that single line into full setup,
> API, and usage documentation.

## Features

- List all movies
- Get a single movie by ID
- Create a new movie
- Update an existing movie
- Delete a movie

## Tech Stack

- **Language:** Go 1.18+
- **Router:** gorilla/mux v1.8.0
- **Storage:** In-memory (data resets on every restart — see [Limitations](#limitations))

## Prerequisites

- [Go](https://go.dev/dl/) 1.18 or later installed and available on your `PATH`

## Getting Started

1. Clone the repository and move into the project directory:

   ```bash
   git clone https://github.com/binh234/go-project.git
   cd go-project/go-crud
   ```

2. Download dependencies:

   ```bash
   go mod tidy
   ```

3. Run the server:

   ```bash
   go run main.go
   ```

4. The API will be available at:
   ```
   http://localhost:8000
   ```

## Data Model

```json
{
  "id": "string",
  "isbn": "string",
  "title": "string",
  "director": {
    "firstname": "string",
    "lastname": "string"
  }
}
```

## API Reference

| Method | Endpoint       | Description              |
| ------ | -------------- | ------------------------ |
| GET    | `/movies`      | Get all movies           |
| GET    | `/movies/{id}` | Get a single movie by ID |
| POST   | `/movies`      | Create a new movie       |
| PUT    | `/movies/{id}` | Update an existing movie |
| DELETE | `/movies/{id}` | Delete a movie           |

### Get all movies

```
GET /movies
```

**Response — `200 OK`**

```json
[
  {
    "id": "1",
    "isbn": "123456",
    "title": "Naruto",
    "director": { "firstname": "John", "lastname": "Doe" }
  },
  {
    "id": "2",
    "isbn": "654321",
    "title": "One piece",
    "director": { "firstname": "Adam", "lastname": "Lee" }
  }
]
```

### Get a single movie

```
GET /movies/{id}
```

**Example**

```bash
curl http://localhost:8000/movies/1
```

**Response — `200 OK`**

```json
{
  "id": "1",
  "isbn": "123456",
  "title": "Naruto",
  "director": { "firstname": "John", "lastname": "Doe" }
}
```

> Note: if no movie matches the given `id`, the current implementation
> returns an empty `200 OK` body rather than a `404 Not Found`.

### Create a movie

```
POST /movies
```

**Example**

```bash
curl -X POST http://localhost:8000/movies \
  -H "Content-Type: application/json" \
  -d '{
    "isbn": "999999",
    "title": "Attack on Titan",
    "director": { "firstname": "Hajime", "lastname": "Isayama" }
  }'
```

**Response — `200 OK`**
Returns the full, updated list of movies. The new movie's `id` is
auto-generated as a random integer string.

### Update a movie

```
PUT /movies/{id}
```

**Example**

```bash
curl -X PUT http://localhost:8000/movies/1 \
  -H "Content-Type: application/json" \
  -d '{
    "isbn": "123456",
    "title": "Naruto Shippuden",
    "director": { "firstname": "John", "lastname": "Doe" }
  }'
```

**Response — `200 OK`**
Returns the updated movie object.

### Delete a movie

```
DELETE /movies/{id}
```

**Example**

```bash
curl -X DELETE http://localhost:8000/movies/1
```

**Response — `200 OK`**
Returns the remaining list of movies.

## Limitations

This project is intended as a learning example, not a production service.
Be aware of the following before building on top of it:

- **No persistence** — all data lives in an in-memory slice and is lost
  every time the server restarts.
- **No request validation** — fields like `title` or `isbn` can be submitted
  empty or malformed without error.
- **Non-standard error handling** — invalid or missing IDs do not return a
  `404`; malformed JSON bodies are silently ignored rather than rejected.
- **ID generation** — IDs are created with `rand.Intn(100000000)`, which
  does not guarantee uniqueness.
- **No tests** — there is currently no automated test coverage.

## Possible Improvements

- Replace the in-memory slice with a real database (e.g. SQLite or
  PostgreSQL via GORM)
- Add input validation and proper HTTP status codes (`400`, `404`)
- Add unit and integration tests
- Add a `Dockerfile` for containerized runs

## License

This project follows the license of the parent repository,
[binh234/go-project](https://github.com/binh234/go-project).
