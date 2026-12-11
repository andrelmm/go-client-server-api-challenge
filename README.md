# Go Client-Server API Challenge

![Go](https://img.shields.io/badge/Go-1.21-00ADD8?logo=go&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Two small Go programs that exchange the current USD to BRL exchange rate over HTTP. The server fetches the rate from [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas), stores it in SQLite and returns the bid; the client calls the server and writes the bid to a text file. Challenge 1 from the Go Expert course by Full Cycle, focused on `context` timeouts, `net/http` and `database/sql`.

## Features

- **Server** (`server/`): `GET /cotacao` on port `8080`.
  - Calls `https://economia.awesomeapi.com.br/json/last/USD-BRL` with a **200 ms** request context.
  - Inserts the bid into the `quotation` table of `quotation.db` with a **10 ms** context (table is created on startup).
  - Responds with `{"bid": "<value>"}`, or HTTP 500 with a plain-text error.
- **Client** (`client/`): calls `http://localhost:8080/cotacao` with a **300 ms** context and writes `Dólar: <bid>` to `quotation.txt`.
- Timeouts are enforced with `context.WithTimeout`; when one expires, the error is logged and the program exits (client) or the request fails with 500 (server).

## Tech Stack

- Go 1.21
- SQLite via [`github.com/mattn/go-sqlite3`](https://github.com/mattn/go-sqlite3) v1.14.17 (cgo driver)
- Standard library: `net/http`, `context`, `database/sql`, `encoding/json`

## Architecture

```mermaid
sequenceDiagram
    participant C as client
    participant S as server :8080
    participant A as AwesomeAPI
    participant D as quotation.db
    C->>S: GET /cotacao (300 ms)
    S->>A: GET /json/last/USD-BRL (200 ms)
    A-->>S: {"USDBRL": {"bid": ...}}
    S->>D: INSERT INTO quotation (10 ms)
    S-->>C: {"bid": "..."}
    C->>C: write "Dólar: <bid>" to quotation.txt
```

## Getting Started

### Prerequisites

- Go 1.21+
- A C compiler (gcc or clang) with `CGO_ENABLED=1`, required by `go-sqlite3`
- Internet access for AwesomeAPI (no key needed)

### Installation

```bash
git clone https://github.com/andrelmm/go-client-server-api-challenge.git
cd go-client-server-api-challenge
go mod download
```

### Running

Start the server from the repository root (it creates `quotation.db` in the current directory):

```bash
go run ./server
```

In another terminal, run the client (it writes `quotation.txt` in the current directory):

```bash
go run ./client
cat quotation.txt
```

The timeouts are intentionally tight. If AwesomeAPI takes longer than 200 ms from your network, the server returns HTTP 500 (`Error fetching quotation`) and the client exits with `unexpected status code: 500`.

## Usage

| Method | Path       | Response                                  |
|--------|------------|-------------------------------------------|
| GET    | `/cotacao` | `200` `{"bid":"5.752"}` or `500` with an error message |

```bash
$ curl http://localhost:8080/cotacao
{"bid":"5.752"}

$ go run ./client && cat quotation.txt
Dólar: 5.752
```

Inspect the stored rates:

```bash
sqlite3 quotation.db 'SELECT id, bid, created_at FROM quotation ORDER BY id DESC LIMIT 5;'
```

## Project Structure

```
.
├── client/
│   └── client.go   # Calls the server and saves the bid to quotation.txt
├── server/
│   └── server.go   # HTTP server: fetches the rate, persists it to SQLite, returns the bid
├── go.mod
└── go.sum
```

`quotation.db` and `quotation.txt` are generated at runtime and are git-ignored.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
