# Backend-With-GO

A from-scratch HTTP/1.1 implementation and REST API built in Go without `net/http`, paired with a PostgreSQL-backed user service and a React + Vite web client.

---

## Repository Structure

```text
Backend-With-GO/
├── HTTP:1.1/                  # Raw HTTP/1.1 TCP server and CLI client
│   ├── go.mod                 # Go 1.26.4 module
│   ├── server/server.go       # TCP listener, bufio request parser, response writer
│   └── client/client.go       # Raw HTTP/1.1 client
├── RESTapi/                   # Custom wire-protocol REST API + PostgreSQL
│   ├── cmd/
│   │   ├── server/            # TCP server entrypoint, env loader, connection handler
│   │   └── client/            # Interactive CLI client with input parser & encoder
│   ├── internal/
│   │   ├── httpwire/          # Low-level HTTP request/response wire framing
│   │   ├── models/            # Domain models
│   │   ├── repository/        # Store interface, in-memory store, PostgreSQL store
│   │   ├── routers/           # Route dispatcher (/users)
│   │   └── service/           # User CRUD service handlers
│   ├── migrations/            # SQL schema & seed scripts
│   └── docker-compose.yml     # PostgreSQL 16 service
└── web/                       # React 19 + Vite frontend client
```

---

## Key Components

### 1. HTTP/1.1 Server & Client (`HTTP:1.1/`)
- **No `net/http`**: Uses raw `net` TCP sockets and `bufio` readers/writers to parse request lines, headers, and bodies directly from the wire.
- **Goroutine-per-connection**: Concurrent connection handling with read/write deadlines and `Content-Length` framing.
- **Protocol Safety**: Validates request targets, HTTP versions, and guards against malformed headers.

### 2. Custom Wire REST API (`RESTapi/`)
- **Router & Services**: Dispatches `/users` and `/users/:id` across `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.
- **Storage Abstraction**: `repository.Store` interface with both an in-memory implementation (`memory.go`) and a PostgreSQL implementation (`postgres.go` using `github.com/lib/pq`).
- **Interactive CLI Client**: `cmd/client` parses user commands, encodes requests, and prints wire responses.
- **Database Migrations**: SQL initialization and seed scripts in `RESTapi/migrations/`.

### 3. Web Frontend (`web/`)
- Built with React 19, Vite, and `oxlint` for interacting with the backend API.

---

## Getting Started

### Prerequisites
- Go 1.26+
- Docker & Docker Compose (for PostgreSQL)
- Node.js & npm (for `web/`)

### Run PostgreSQL & REST API
```bash
cd RESTapi
docker compose up -d
go run ./cmd/server
```

### Run the CLI Client
```bash
cd RESTapi
go run ./cmd/client
```

### Run the Standalone HTTP/1.1 Server
```bash
cd HTTP:1.1
go run ./server/server.go
```

### Run the Web Frontend
```bash
cd web
npm install
npm run dev
```
