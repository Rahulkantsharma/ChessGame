# ♟ Chess Arena

A **real-time multiplayer chess platform** built with **Java 21** and **Spring Boot 3.5**. Players register and log in with JWT, join a live lobby, broadcast or accept matchmaking challenges, play server-validated chess over STOMP/WebSockets with live in-game chat, and compete on a persistent leaderboard.

---

## Features

- **Stateless JWT Authentication** — Register and log in via REST (`/api/auth/register`, `/api/auth/login`) with BCrypt-hashed passwords. The issued JWT secures both REST endpoints and the WebSocket STOMP `CONNECT` handshake.
- **Live Lobby & Presence** — Track online players and in-game status in real time. Uses an in-memory `PresenceStore` out of the box, with a drop-in Redis implementation (`--spring.profiles.active=redis`) for multi-instance deployments.
- **Race-Safe Matchmaking** — Clicking **Find Opponent** broadcasts an open challenge to `/topic/lobby`. Challenge claiming is synchronized so the first player to accept wins the match; colors are assigned randomly.
- **Pure-Java Chess Engine** — Self-contained domain model (`com.chessarena.engine`) with zero Spring dependencies:
  - Full legal move validation (prevents leaving your own king in check)
  - Special rules: castling, en passant, pawn promotion (auto-queen in the UI)
  - End-state detection: check, checkmate, stalemate, insufficient material, and 50-move rule
  - Server-computed legal destination squares (`/app/game/targets`) for click-to-move highlighting
- **Real-Time Gameplay & Chat** — STOMP over WebSocket (with SockJS fallback) broadcasts board updates, human-readable move logs, resignations, disconnect forfeits, and player chat messages.
- **Persistent Scoring & Match History** — Finished games (`GameRecord`) and player stats (`User`) are saved to H2 via Spring Data JPA:
  - **Win:** `+3` points
  - **Draw:** `+1` point
  - **Loss:** `0` points

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language / Runtime | Java 21 |
| Framework | Spring Boot 3.5.16 (Web, WebSocket, Security, Data JPA, Validation, Data Redis) |
| Real-Time Messaging | STOMP over WebSocket + SockJS |
| Auth | Spring Security + JJWT (`0.12.6`, HMAC-SHA256) |
| Database | H2 (file-based `./data/chessarena`, easily swappable for MySQL/PostgreSQL) |
| Presence (Optional) | In-Memory (default) or Redis (`redis` Spring profile) |
| Frontend | Static HTML, CSS, and vanilla JavaScript (no build step) |

---

## Quick Start

### Prerequisites
- **JDK 21+** (`./mvnw` Maven wrapper is included; no global Maven install required)
- Docker / Redis is **not** required for local runs

### Run Locally

```bash
./mvnw spring-boot:run
```

Open **http://localhost:8999** in two browser windows (or one normal + one incognito window) to register two accounts and play a match.

### Run with Redis Presence (Optional)

```bash
docker run -d -p 6379:6379 redis:7-alpine
./mvnw spring-boot:run -Dspring-boot.run.profiles=redis
```

### Run Tests

```bash
./mvnw test -Dtest=ChessEngineTest   # Pure-Java chess engine tests (5 tests)
./mvnw test                          # Full test suite
```

---

## Architecture & Project Layout

```text
src/main/java/com/chessgame/
├── ChessGameApplication.java
├── auth/          # AuthController, JwtService, JwtAuthFilter, AuthDtos
├── config/        # SecurityConfig (stateless JWT), WebSocketConfig (STOMP + JWT interceptor)
├── engine/        # Pure-Java chess engine (zero Spring dependencies)
│   ├── core/      # Board, Move, MoveGenerator, MoveResult, Position, Color, PieceType, GameStatus
│   ├── game/      # ChessGame facade
│   └── pieces/    # Abstract Piece + King, Queen, Rook, Bishop, Knight, Pawn
├── game/          # GameSession, GameService, GameResult, GameRecord, GameRecordRepository
├── matchmaking/   # Challenge, MatchmakingService
├── presence/      # PresenceStore interface, InMemoryPresenceStore (!redis), RedisPresenceStore (redis)
├── user/          # User entity, UserService, UserRepository, UserController
└── ws/            # LobbyController, GameController, LobbyBroadcaster, GameBroadcaster, WebSocketEventListener

src/main/resources/
├── application.properties
└── static/        # index.html, css/style.css, js/app.js, sockjs.min.js, stomp.umd.min.js
```

---

## API & WebSocket Reference

### REST Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register a new account (`username` 3–30 chars, `password` 6–100 chars) and receive a JWT |
| `POST` | `/api/auth/login` | Public | Authenticate and receive a JWT |
| `GET` | `/api/me` | JWT | Current user's profile, score, and W/L/D stats |
| `GET` | `/api/leaderboard` | JWT | Top 20 players ordered by score and wins |
| `GET` | `/api/history` | JWT | Caller's 20 most recent finished games |

### STOMP Destinations (WebSocket `/ws`)

| Direction | Destination | Purpose |
|---|---|---|
| Client → Server | `/app/lobby/find-opponent` | Broadcast a new open challenge |
| Client → Server | `/app/lobby/accept` | Accept a challenge (`{ challengeId }`) |
| Client → Server | `/app/lobby/cancel` | Cancel an open challenge (`{ challengeId }`) |
| Client → Server | `/app/game/move` | Submit a UCI move (`{ gameId, uci }`) |
| Client → Server | `/app/game/targets` | Request legal destination squares (`{ gameId, square }`) |
| Client → Server | `/app/game/chat` | Send a game chat message (`{ gameId, text }`) |
| Client → Server | `/app/game/resign` | Resign the active game (`{ gameId }`) |
| Server → Client | `/topic/lobby` | `ONLINE_PLAYERS`, `CHALLENGE`, `CHALLENGE_CLOSED` |
| Server → Client | `/user/queue/game` | `GAME_START`, `TARGETS`, `ERROR` |
| Server → Client | `/topic/game/{gameId}` | `GAME_STATE`, `CHAT`, `GAME_OVER` |

---

## Configuration

Key settings in [src/main/resources/application.properties](src/main/resources/application.properties):
- `server.port=8999`
- `app.jwt.secret` (override via `JWT_SECRET` environment variable in production; ≥ 32 bytes)
- `app.jwt.expiration-ms=86400000` (24 hours)
- `spring.datasource.url=jdbc:h2:file:./data/chessarena;AUTO_SERVER=TRUE`
- `spring.h2.console.enabled=true` (`/h2-console`)

---

## Further Documentation

Detailed design notes are available in [`docs/`](docs/):
- [01-architecture.md](docs/00-architecture.md) — System overview & design decisions
- [02-chess-engine.md](docs/02-chess-engine.md) — Chess engine design & rules
- [03-authentication.md](docs/03-authentication.md) — JWT & Spring Security flow
- [04-persistence.md](docs/04-persistence.md) — Entities, repositories & scoring
- [05-redis.md](docs/05-redis.md) — Optional Redis presence store
- [06-websocket-protocol.md](docs/06-websocket-protocol.md) — STOMP destinations & message payloads
- [07-matchmaking-and-game-flow.md](docs/07-matchmaking-and-game-flow.md) — Challenge to game lifecycle
- [08-frontend.md](docs/08-frontend.md) — UI & board interaction
- [09-oop-principles.md](docs/09-oop-principles.md) — OOP & SOLID mapping
- [10-setup-and-run.md](docs/10-setup-and-run.md) — Local setup & verification
# ChessGame
