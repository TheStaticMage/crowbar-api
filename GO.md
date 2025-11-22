# Go Implementation Plan - Webhook-to-WebSocket Server

## Table of Contents

1. [Overview](#overview)
2. [API Compatibility Requirements](#api-compatibility-requirements)
3. [Technology Stack](#technology-stack)
4. [Architecture Design](#architecture-design)
5. [Redis Schema Design](#redis-schema-design)
6. [Component Mapping](#component-mapping)
7. [Project Structure](#project-structure)
8. [Implementation Phases](#implementation-phases)
9. [Detailed Component Implementation](#detailed-component-implementation)
10. [Configuration Management](#configuration-management)
11. [Testing Strategy](#testing-strategy)
12. [Deployment Considerations](#deployment-considerations)
13. [Migration Path](#migration-path)

---

## Overview

This document outlines a detailed plan to implement a webhook-to-websocket relay server in **Go** that maintains API compatibility with the existing NestJS implementation while adding Redis-based webhook persistence.

### Key Requirements

1. **Language**: Go (Golang) 1.21+
2. **Cache**: Redis for webhook storage
3. **Persistence**: 60-second TTL for webhooks with automatic purging
4. **API Compatibility**: Identical HTTP and WebSocket APIs to existing system
5. **Authentication**: Twitch OAuth token validation
6. **Performance**: Improved scalability over Node.js implementation

### Improvements Over Current Implementation

- **Redis-based webhook persistence**: Webhooks stored in Redis with 60s TTL
- **Horizontal scalability**: Multiple server instances sharing Redis
- **Better concurrency**: Go's goroutines for concurrent webhook delivery
- **Lower memory footprint**: Compiled binary vs Node.js runtime
- **Structured logging**: Better observability
- **Graceful degradation**: Redis failures don't crash server

---

## API Compatibility Requirements

### HTTP Endpoints

Must maintain exact compatibility:

```
POST /v1/webhook/:twitchUserId/:webhookId
- URL parameters: twitchUserId (string), webhookId (UUID)
- Body: Any JSON/form-data/text
- Headers: All headers captured and forwarded
- Response: 201 Created (immediate return)
- Rate limiting: 10 req/60s (configurable)
```

### WebSocket Endpoint

Must maintain exact compatibility:

```
WS /v1/relay
- Protocol: WebSocket (RFC 6455)
- Auth: Bearer token in Authorization header
- CORS: * (all origins)
- Connection upgrade: HTTP/1.1 → WebSocket
```

### WebSocket Messages

**Client → Server**:
```json
{
  "event": "update-webhooks",
  "data": {
    "webhookIds": ["uuid1", "uuid2", ...]
  }
}
```

**Server → Client**:
```json
{
  "event": "webhook",
  "data": {
    "webhookId": "uuid",
    "payload": {},
    "headers": {}
  }
}
```

### Authentication Flow

Must maintain exact compatibility:

1. Client sends Authorization header: `Bearer <twitch_token>`
2. Server validates against `https://id.twitch.tv/oauth2/validate`
3. Server verifies `client_id` matches configured value
4. Server generates UUIDv4 for `clientId`
5. Server attaches user to connection: `{twitchUsername, twitchUserId, clientId}`

---

## Technology Stack

### Core Libraries

| Component | Library | Version | Purpose |
|-----------|---------|---------|---------|
| **HTTP Server** | `net/http` | stdlib | HTTP server |
| **WebSocket** | `gorilla/websocket` | v1.5+ | WebSocket implementation |
| **Router** | `gorilla/mux` | v1.8+ | HTTP routing with path params |
| **Redis Client** | `go-redis/redis/v9` | v9.3+ | Redis operations |
| **UUID** | `google/uuid` | v1.5+ | UUID generation/validation |
| **Config** | `spf13/viper` | v1.18+ | Configuration management |
| **Logging** | `sirupsen/logrus` | v1.9+ | Structured logging |
| **Validation** | `go-playground/validator/v10` | v10.16+ | Input validation |
| **HTTP Client** | `net/http` | stdlib | Twitch API calls |
| **Rate Limiting** | `ulule/limiter/v3` | v3.11+ | Rate limiting middleware |
| **CORS** | `rs/cors` | v1.10+ | CORS middleware |
| **Graceful Shutdown** | `stdlib context` | - | Server lifecycle |

### Additional Libraries

| Library | Purpose |
|---------|---------|
| `joho/godotenv` | .env file loading |
| `prometheus/client_golang` | Metrics (optional) |
| `stretchr/testify` | Testing assertions |
| `golang.org/x/time/rate` | Token bucket rate limiting |

### Redis Version

- **Minimum**: Redis 6.0+
- **Recommended**: Redis 7.0+
- **Features Used**: TTL, pub/sub (optional), JSON storage

---

## Architecture Design

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     External Webhook Sources                      │
└────────────────────────────┬─────────────────────────────────────┘
                             │ HTTP POST
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                       Go Webhook Server                           │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  HTTP Handler (gorilla/mux)                                │  │
│  │  POST /v1/webhook/:twitchUserId/:webhookId                │  │
│  └──────────────────┬─────────────────────────────────────────┘  │
│                     │                                             │
│                     ▼                                             │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  WebhookService                                            │  │
│  │  • Validate UUID                                           │  │
│  │  • Store webhook in Redis (60s TTL)                       │  │
│  │  • Publish to webhook delivery channel                    │  │
│  └──────────────────┬─────────────────────────────────────────┘  │
│                     │                                             │
│                     ▼                                             │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Redis Cache                                               │  │
│  │  • Key: webhook:{twitchUserId}:{webhookId}:{timestamp}   │  │
│  │  • Value: JSON {payload, headers}                        │  │
│  │  • TTL: 60 seconds                                       │  │
│  │  • Secondary: subscription map                          │  │
│  └──────────────────┬─────────────────────────────────────────┘  │
│                     │                                             │
│                     ▼                                             │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  SubscriptionManager                                       │  │
│  │  • Manage client subscriptions in Redis                   │  │
│  │  • Lookup: twitchUserId → clientId → webhookIds         │  │
│  │  • Filter clients for webhook delivery                   │  │
│  └──────────────────┬─────────────────────────────────────────┘  │
│                     │                                             │
│                     ▼                                             │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  WebSocketHub                                              │  │
│  │  • Manage all WebSocket connections                       │  │
│  │  • Register/Unregister clients                           │  │
│  │  • Broadcast to specific clientId                        │  │
│  │  • Handle client messages (update-webhooks)              │  │
│  └──────────────────┬─────────────────────────────────────────┘  │
│                     │                                             │
└─────────────────────┼─────────────────────────────────────────────┘
                      │ WebSocket
                      ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Firebot Clients                              │
└──────────────────────────────────────────────────────────────────┘
```

### Concurrency Model

```
Main Goroutine
  ├─ HTTP Server Goroutine
  │   └─ Per-request Goroutines (webhook handlers)
  │
  ├─ WebSocket Hub Goroutine (central hub)
  │   ├─ Client Reader Goroutines (1 per client)
  │   ├─ Client Writer Goroutines (1 per client)
  │   └─ Broadcast Worker Goroutines (pool)
  │
  ├─ Redis Connection Pool
  │   └─ Connection Goroutines (managed by go-redis)
  │
  ├─ Token Validation Cache Cleanup Goroutine
  │
  └─ Graceful Shutdown Goroutine
```

### Data Flow

```
1. HTTP POST → WebhookHandler (goroutine)
2. WebhookHandler → Validate UUID → Store in Redis
3. Redis SETEX webhook:{userId}:{webhookId}:{timestamp} EX 60
4. WebhookHandler → Get subscriptions from Redis
5. Redis GET subscriptions:{userId}
6. Filter clients subscribed to webhookId
7. For each client → Send to WebSocketHub.broadcast channel
8. WebSocketHub → Route to Client.send channel
9. Client Writer Goroutine → WebSocket.WriteJSON()
```

---

## Redis Schema Design

### 1. Webhook Storage

**Key Pattern**: `webhook:{twitchUserId}:{webhookId}:{timestamp}`

**Value**: JSON object
```json
{
  "webhookId": "550e8400-e29b-41d4-a716-446655440000",
  "twitchUserId": "141981764",
  "payload": {},
  "headers": {},
  "receivedAt": 1700000000
}
```

**TTL**: 60 seconds (automatic expiration)

**Commands**:
```redis
SETEX webhook:141981764:550e8400-e29b-41d4-a716-446655440000:1700000000 60 "{json}"
```

**Rationale**:
- Timestamp in key prevents collisions for duplicate webhooks
- TTL ensures automatic cleanup after 60 seconds
- JSON value allows future extensions
- Searchable by pattern: `webhook:141981764:*`

### 2. Subscription Storage

**Key Pattern**: `subscriptions:{twitchUserId}`

**Value**: JSON object
```json
{
  "a1b2c3d4-...": ["webhook-uuid-1", "webhook-uuid-2"],
  "e5f6g7h8-...": ["webhook-uuid-3"]
}
```

**TTL**: None (persistent, cleaned on disconnect)

**Commands**:
```redis
HSET subscriptions:141981764 a1b2c3d4-uuid-here ["webhook1","webhook2"]
HGET subscriptions:141981764 a1b2c3d4-uuid-here
HDEL subscriptions:141981764 a1b2c3d4-uuid-here
```

**Alternative** (separate keys per client):

**Key Pattern**: `subscription:{twitchUserId}:{clientId}`

**Value**: JSON array
```json
["webhook-uuid-1", "webhook-uuid-2"]
```

**Commands**:
```redis
SET subscription:141981764:a1b2c3d4-uuid ["webhook1","webhook2"]
GET subscription:141981764:a1b2c3d4-uuid
DEL subscription:141981764:a1b2c3d4-uuid
```

**Rationale**: Simpler lookups, easier to expire individual clients

### 3. Token Validation Cache

**Key Pattern**: `token:{token_hash}`

**Value**: JSON object
```json
{
  "clientId": "wbmytr93xzw8zbg0p1izqyzzc5mbiz",
  "login": "twitchdev",
  "userId": "141981764",
  "expiresIn": 5520838,
  "cachedAt": 1700000000
}
```

**TTL**: 3600 seconds (1 hour)

**Commands**:
```redis
SETEX token:sha256(token) 3600 "{json}"
GET token:sha256(token)
```

**Rationale**:
- Hash token for security (don't store raw tokens)
- 1-hour TTL matches NestJS implementation
- Reduces Twitch API calls

### 4. Client Connection Tracking (Optional)

**Key Pattern**: `client:{clientId}`

**Value**: JSON object
```json
{
  "twitchUserId": "141981764",
  "twitchUsername": "twitchdev",
  "connectedAt": 1700000000,
  "serverInstance": "server-1"
}
```

**TTL**: None (updated with heartbeat, cleaned on disconnect)

**Commands**:
```redis
SET client:a1b2c3d4-uuid "{json}"
GET client:a1b2c3d4-uuid
DEL client:a1b2c3d4-uuid
```

**Rationale**: Enables multi-server deployment, client discovery

### 5. Webhook Delivery Log (Optional)

**Key Pattern**: `delivery:{webhookId}:{timestamp}`

**Value**: JSON array of client IDs
```json
["client-1", "client-2"]
```

**TTL**: 300 seconds (5 minutes for debugging)

**Commands**:
```redis
SETEX delivery:550e8400-...:1700000000 300 '["client1","client2"]'
```

**Rationale**: Debugging, analytics, delivery confirmation

### Redis Operations Summary

| Operation | Command | Frequency |
|-----------|---------|-----------|
| Store webhook | `SETEX webhook:...` | Per webhook received |
| Get subscriptions | `GET subscription:...` | Per webhook received |
| Update subscriptions | `SET subscription:...` | Per client subscription update |
| Remove subscriptions | `DEL subscription:...` | Per client disconnect |
| Cache token | `SETEX token:...` | Per unique token |
| Get cached token | `GET token:...` | Per WebSocket connection |

### Redis Connection Pooling

```go
redis.NewClient(&redis.Options{
    Addr:         "localhost:6379",
    PoolSize:     100,              // Max connections
    MinIdleConns: 10,               // Min idle connections
    MaxRetries:   3,                // Retry failed commands
    DialTimeout:  5 * time.Second,
    ReadTimeout:  3 * time.Second,
    WriteTimeout: 3 * time.Second,
})
```

---

## Component Mapping

### NestJS → Go Component Mapping

| NestJS Component | File | Go Equivalent | Package |
|------------------|------|---------------|---------|
| `WebhookController` | `webhook.controller.ts` | `WebhookHandler` | `handlers` |
| `FirebotWebhooksService` | `firebot-webhooks.service.ts` | `SubscriptionManager` | `services` |
| `FirebotRelayGateway` | `firebot-relay.gateway.ts` | `WebSocketHub` | `websocket` |
| `CustomWsAdaptor` | `custom-ws-adaptor.ts` | `WebSocketUpgrader` | `websocket` |
| `TwitchTokenValidatorService` | `twitch-token-validatior.service.ts` | `TwitchAuthService` | `auth` |
| `UpdateWebhooksDto` | `update-webhooks.dto.ts` | `UpdateWebhooksMessage` | `models` |
| `TypedEmitter` | `tiny-typed-emitter` | Channels | `builtin` |
| `Cache Manager` | `@nestjs/cache-manager` | `RedisClient` | `redis` |

### Middleware/Guards Mapping

| NestJS | Go Equivalent | Library |
|--------|---------------|---------|
| `ThrottlerGuard` | Rate limit middleware | `ulule/limiter` |
| `ValidationPipe` | Validator middleware | `go-playground/validator` |
| `helmet()` | Security headers middleware | Custom middleware |
| `cors()` | CORS middleware | `rs/cors` |

---

## Project Structure

```
crowbar-go/
├── cmd/
│   └── server/
│       └── main.go                 # Entry point
│
├── internal/
│   ├── config/
│   │   └── config.go              # Configuration struct and loading
│   │
│   ├── handlers/
│   │   ├── webhook.go             # POST /v1/webhook/:userId/:webhookId
│   │   └── health.go              # GET /health
│   │
│   ├── websocket/
│   │   ├── hub.go                 # WebSocket hub (connection manager)
│   │   ├── client.go              # WebSocket client representation
│   │   ├── upgrader.go            # HTTP → WebSocket upgrade
│   │   └── messages.go            # Message types and handlers
│   │
│   ├── services/
│   │   ├── webhook_service.go     # Webhook storage and routing logic
│   │   └── subscription_manager.go # Subscription tracking (Redis)
│   │
│   ├── auth/
│   │   ├── twitch.go              # Twitch OAuth validation
│   │   └── middleware.go          # Auth middleware for WebSocket
│   │
│   ├── cache/
│   │   ├── redis.go               # Redis client wrapper
│   │   └── token_cache.go         # Token caching logic
│   │
│   ├── models/
│   │   ├── webhook.go             # Webhook structs
│   │   ├── user.go                # TwitchUser, WebSocketUser
│   │   └── messages.go            # WebSocket message structs
│   │
│   ├── middleware/
│   │   ├── ratelimit.go           # Rate limiting
│   │   ├── logging.go             # Request logging
│   │   ├── security.go            # Security headers
│   │   └── cors.go                # CORS
│   │
│   └── utils/
│       ├── uuid.go                # UUID validation helpers
│       └── json.go                # JSON helpers
│
├── pkg/
│   └── logger/
│       └── logger.go              # Structured logging setup
│
├── test/
│   ├── integration/
│   │   ├── webhook_test.go
│   │   └── websocket_test.go
│   └── unit/
│       ├── auth_test.go
│       └── subscription_test.go
│
├── deployments/
│   ├── docker/
│   │   └── Dockerfile
│   └── k8s/
│       ├── deployment.yaml
│       └── service.yaml
│
├── scripts/
│   ├── build.sh
│   └── test.sh
│
├── go.mod
├── go.sum
├── .env.example
└── README.md
```

---

## Implementation Phases

### Phase 1: Foundation (Week 1)

**Goal**: Basic project setup and configuration

**Tasks**:
1. Initialize Go module: `go mod init github.com/yourusername/crowbar-go`
2. Set up project structure (directories)
3. Install dependencies:
   ```bash
   go get github.com/gorilla/mux
   go get github.com/gorilla/websocket
   go get github.com/go-redis/redis/v9
   go get github.com/google/uuid
   go get github.com/spf13/viper
   go get github.com/sirupsen/logrus
   go get github.com/go-playground/validator/v10
   go get github.com/ulule/limiter/v3
   go get github.com/rs/cors
   go get github.com/joho/godotenv
   ```
4. Implement configuration loading (`internal/config/config.go`)
5. Implement structured logging (`pkg/logger/logger.go`)
6. Create basic HTTP server (`cmd/server/main.go`)
7. Add health check endpoint (`/health`)

**Deliverables**:
- ✅ Project compiles and runs
- ✅ Configuration loads from environment variables
- ✅ Health endpoint responds with 200 OK

### Phase 2: Redis Integration (Week 1-2)

**Goal**: Redis connection and basic operations

**Tasks**:
1. Implement Redis client wrapper (`internal/cache/redis.go`)
2. Add connection pooling configuration
3. Implement Redis health check
4. Create webhook storage functions:
   - `StoreWebhook(ctx, userId, webhookId, payload, headers) error`
   - `GetWebhooks(ctx, userId, webhookId) ([]Webhook, error)`
5. Implement TTL (60 seconds) for webhook keys
6. Add Redis error handling and fallback logic
7. Unit tests for Redis operations

**Deliverables**:
- ✅ Redis connection established
- ✅ Webhooks stored with 60s TTL
- ✅ Error handling for Redis failures

### Phase 3: HTTP Webhook Endpoint (Week 2)

**Goal**: Implement webhook ingestion API

**Tasks**:
1. Create webhook handler (`internal/handlers/webhook.go`)
2. Set up gorilla/mux router with path parameters
3. Implement UUID validation for `webhookId`
4. Capture request body (JSON/form-data/text)
5. Capture all request headers
6. Store webhook in Redis via `WebhookService`
7. Return 201 Created immediately
8. Add rate limiting middleware (10 req/60s)
9. Add security headers middleware
10. Integration tests for webhook endpoint

**Deliverables**:
- ✅ `POST /v1/webhook/:twitchUserId/:webhookId` functional
- ✅ Webhooks stored in Redis with 60s TTL
- ✅ Rate limiting enforced
- ✅ All headers captured

### Phase 4: Twitch Authentication (Week 2-3)

**Goal**: Implement Twitch OAuth validation

**Tasks**:
1. Implement Twitch API client (`internal/auth/twitch.go`)
2. Create `ValidateToken(token) (*TwitchUser, error)` function
3. Call `https://id.twitch.tv/oauth2/validate`
4. Parse Twitch API response
5. Verify `client_id` matches configuration
6. Implement token caching in Redis (1 hour TTL)
7. Create token hash function (SHA-256)
8. Add cache hit/miss metrics
9. Unit tests for auth service
10. Integration tests with mock Twitch API

**Deliverables**:
- ✅ Token validation functional
- ✅ Redis caching reduces API calls
- ✅ Client ID verification enforced

### Phase 5: WebSocket Foundation (Week 3)

**Goal**: WebSocket connection handling

**Tasks**:
1. Implement WebSocket upgrader (`internal/websocket/upgrader.go`)
2. Create WebSocket client struct (`internal/websocket/client.go`)
3. Implement WebSocket hub (`internal/websocket/hub.go`)
4. Add client registration/unregistration
5. Implement client reader goroutine (read messages)
6. Implement client writer goroutine (send messages)
7. Add connection upgrade with auth middleware
8. Generate UUIDv4 for `clientId`
9. Attach user to connection
10. Handle connection close cleanup

**Deliverables**:
- ✅ WebSocket connections accepted at `/v1/relay`
- ✅ Authentication enforced on upgrade
- ✅ Clients registered in hub

### Phase 6: Subscription Management (Week 3-4)

**Goal**: Client subscription tracking

**Tasks**:
1. Implement SubscriptionManager (`internal/services/subscription_manager.go`)
2. Create subscription storage in Redis
3. Implement `UpdateSubscriptions(userId, clientId, webhookIds) error`
4. Implement `GetSubscriptions(userId) (map[clientId][]webhookIds, error)`
5. Handle `update-webhooks` WebSocket message
6. Validate `webhookIds` array (all strings)
7. Update Redis on subscription change
8. Clear subscriptions on disconnect
9. Unit tests for subscription logic
10. Integration tests for subscription flow

**Deliverables**:
- ✅ Clients can send `update-webhooks` messages
- ✅ Subscriptions stored in Redis
- ✅ Subscriptions cleared on disconnect

### Phase 7: Webhook Routing & Delivery (Week 4)

**Goal**: Route webhooks to subscribed clients

**Tasks**:
1. Implement WebhookService routing logic (`internal/services/webhook_service.go`)
2. On webhook receipt:
   - Get subscriptions for `twitchUserId`
   - Filter clients subscribed to `webhookId`
   - Send to each client via hub
3. Implement hub broadcast mechanism
4. Create webhook delivery message format
5. Handle client disconnection during delivery
6. Add delivery error handling
7. Implement broadcast worker pool (10 goroutines)
8. Add delivery metrics (optional)
9. Integration tests for end-to-end flow
10. Load testing

**Deliverables**:
- ✅ Webhooks routed to correct clients
- ✅ Only subscribed clients receive webhooks
- ✅ Concurrent delivery via goroutines

### Phase 8: Message Handling (Week 4-5)

**Goal**: Complete WebSocket message protocol

**Tasks**:
1. Implement message types (`internal/models/messages.go`)
2. Create `UpdateWebhooksMessage` struct with validation
3. Create `WebhookMessage` struct
4. Implement JSON marshaling/unmarshaling
5. Handle incoming `update-webhooks` event
6. Send outgoing `webhook` event
7. Add message validation (validator/v10)
8. Handle malformed messages gracefully
9. Add message logging
10. Unit tests for message parsing

**Deliverables**:
- ✅ Message format matches NestJS implementation
- ✅ Validation enforced on incoming messages
- ✅ Error handling for invalid messages

### Phase 9: Middleware & Security (Week 5)

**Goal**: Production-ready security and middleware

**Tasks**:
1. Implement rate limiting middleware (`internal/middleware/ratelimit.go`)
2. Implement security headers middleware (`internal/middleware/security.go`)
   - X-Content-Type-Options: nosniff
   - X-Frame-Options: SAMEORIGIN
   - X-XSS-Protection: 1; mode=block
3. Implement CORS middleware (`internal/middleware/cors.go`)
4. Implement request logging middleware (`internal/middleware/logging.go`)
5. Add request ID generation
6. Add panic recovery middleware
7. Configure middleware chain
8. Add middleware tests

**Deliverables**:
- ✅ Rate limiting enforced
- ✅ Security headers applied
- ✅ CORS configured
- ✅ Request logging active

### Phase 10: Graceful Shutdown (Week 5)

**Goal**: Proper server lifecycle management

**Tasks**:
1. Implement graceful shutdown in `main.go`
2. Handle OS signals (SIGINT, SIGTERM)
3. Stop accepting new connections
4. Drain existing HTTP requests (timeout: 30s)
5. Close all WebSocket connections gracefully
6. Flush Redis operations
7. Close Redis connection pool
8. Add shutdown logging
9. Test shutdown behavior

**Deliverables**:
- ✅ Server shuts down cleanly
- ✅ No data loss during shutdown
- ✅ Connections closed gracefully

### Phase 11: Testing & Documentation (Week 6)

**Goal**: Comprehensive testing and documentation

**Tasks**:
1. Write unit tests (target: 80% coverage)
2. Write integration tests for all flows
3. Add load testing with `vegeta` or `k6`
4. Document API endpoints (OpenAPI/Swagger)
5. Write deployment documentation
6. Create Docker image
7. Create Kubernetes manifests
8. Write README with setup instructions
9. Add code comments and GoDoc
10. Create example client code

**Deliverables**:
- ✅ Test coverage > 80%
- ✅ Load test results documented
- ✅ Deployment ready

### Phase 12: Production Readiness (Week 6-7)

**Goal**: Monitoring, metrics, and optimization

**Tasks**:
1. Add Prometheus metrics (optional)
   - Webhook count
   - WebSocket connections
   - Redis operations
   - HTTP request duration
2. Add health checks (liveness/readiness)
3. Implement connection limits
4. Optimize Redis key structure
5. Add Redis pipelining for batch operations
6. Profile memory usage
7. Profile CPU usage
8. Optimize goroutine usage
9. Add distributed tracing (optional)
10. Performance tuning

**Deliverables**:
- ✅ Metrics exported
- ✅ Performance optimized
- ✅ Production-ready

---

## Detailed Component Implementation

### 1. Main Entry Point

**File**: `cmd/server/main.go`

```go
package main

import (
    "context"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"

    "github.com/yourusername/crowbar-go/internal/config"
    "github.com/yourusername/crowbar-go/internal/cache"
    "github.com/yourusername/crowbar-go/internal/handlers"
    "github.com/yourusername/crowbar-go/internal/websocket"
    "github.com/yourusername/crowbar-go/internal/services"
    "github.com/yourusername/crowbar-go/internal/middleware"
    "github.com/yourusername/crowbar-go/pkg/logger"

    "github.com/gorilla/mux"
    "github.com/rs/cors"
)

func main() {
    // Load configuration
    cfg, err := config.Load()
    if err != nil {
        panic(err)
    }

    // Initialize logger
    log := logger.New(cfg.LogLevel)

    // Initialize Redis
    redisClient := cache.NewRedisClient(cfg.Redis)
    defer redisClient.Close()

    // Health check Redis
    if err := redisClient.Ping(context.Background()); err != nil {
        log.Fatal("Redis connection failed", err)
    }

    // Initialize services
    subscriptionMgr := services.NewSubscriptionManager(redisClient, log)
    webhookSvc := services.NewWebhookService(redisClient, subscriptionMgr, log)

    // Initialize WebSocket hub
    hub := websocket.NewHub(log)
    go hub.Run() // Start hub in goroutine

    // Create router
    r := mux.NewRouter()

    // Apply middleware
    r.Use(middleware.RequestID)
    r.Use(middleware.Logging(log))
    r.Use(middleware.Recovery(log))
    r.Use(middleware.SecurityHeaders)
    r.Use(middleware.RateLimit(cfg.RateLimit))

    // Register HTTP routes
    r.HandleFunc("/health", handlers.HealthCheck).Methods("GET")
    r.HandleFunc("/v1/webhook/{twitchUserId}/{webhookId}",
        handlers.NewWebhookHandler(webhookSvc, hub, log)).Methods("POST")

    // WebSocket route (separate upgrader)
    r.HandleFunc("/v1/relay",
        websocket.NewUpgradeHandler(hub, cfg, log))

    // CORS
    corsHandler := cors.New(cors.Options{
        AllowedOrigins: []string{"*"},
        AllowedMethods: []string{"GET", "POST", "OPTIONS"},
        AllowedHeaders: []string{"*"},
    }).Handler(r)

    // HTTP server
    srv := &http.Server{
        Addr:         ":" + cfg.Port,
        Handler:      corsHandler,
        ReadTimeout:  15 * time.Second,
        WriteTimeout: 15 * time.Second,
        IdleTimeout:  60 * time.Second,
    }

    // Start server
    go func() {
        log.Infof("Server starting on port %s", cfg.Port)
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatal("Server failed", err)
        }
    }()

    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Info("Shutting down server...")

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    // Shutdown HTTP server
    if err := srv.Shutdown(ctx); err != nil {
        log.Error("Server forced to shutdown", err)
    }

    // Close hub (disconnect all clients)
    hub.Shutdown()

    log.Info("Server exited")
}
```

### 2. Configuration

**File**: `internal/config/config.go`

```go
package config

import (
    "github.com/spf13/viper"
)

type Config struct {
    Port          string
    LogLevel      string
    TwitchClientID string

    Redis     RedisConfig
    RateLimit RateLimitConfig
}

type RedisConfig struct {
    Addr         string
    Password     string
    DB           int
    PoolSize     int
    MinIdleConns int
}

type RateLimitConfig struct {
    TTL   int64  // milliseconds
    Max   int64  // max requests
}

func Load() (*Config, error) {
    viper.SetDefault("PORT", "3000")
    viper.SetDefault("LOG_LEVEL", "info")
    viper.SetDefault("REDIS_ADDR", "localhost:6379")
    viper.SetDefault("REDIS_POOL_SIZE", 100)
    viper.SetDefault("REDIS_MIN_IDLE", 10)
    viper.SetDefault("RATE_LIMIT_TTL", 60000)
    viper.SetDefault("RATE_LIMIT_MAX", 10)

    viper.AutomaticEnv()

    return &Config{
        Port:           viper.GetString("PORT"),
        LogLevel:       viper.GetString("LOG_LEVEL"),
        TwitchClientID: viper.GetString("TWITCH_CLIENT_ID"),
        Redis: RedisConfig{
            Addr:         viper.GetString("REDIS_ADDR"),
            Password:     viper.GetString("REDIS_PASSWORD"),
            DB:           viper.GetInt("REDIS_DB"),
            PoolSize:     viper.GetInt("REDIS_POOL_SIZE"),
            MinIdleConns: viper.GetInt("REDIS_MIN_IDLE"),
        },
        RateLimit: RateLimitConfig{
            TTL: viper.GetInt64("RATE_LIMIT_TTL"),
            Max: viper.GetInt64("RATE_LIMIT_MAX"),
        },
    }, nil
}
```

### 3. Redis Client

**File**: `internal/cache/redis.go`

```go
package cache

import (
    "context"
    "time"

    "github.com/go-redis/redis/v9"
)

type RedisClient struct {
    client *redis.Client
}

func NewRedisClient(cfg RedisConfig) *RedisClient {
    rdb := redis.NewClient(&redis.Options{
        Addr:         cfg.Addr,
        Password:     cfg.Password,
        DB:           cfg.DB,
        PoolSize:     cfg.PoolSize,
        MinIdleConns: cfg.MinIdleConns,
        MaxRetries:   3,
        DialTimeout:  5 * time.Second,
        ReadTimeout:  3 * time.Second,
        WriteTimeout: 3 * time.Second,
    })

    return &RedisClient{client: rdb}
}

func (r *RedisClient) Ping(ctx context.Context) error {
    return r.client.Ping(ctx).Err()
}

func (r *RedisClient) SetWithTTL(ctx context.Context, key string, value interface{}, ttl time.Duration) error {
    return r.client.Set(ctx, key, value, ttl).Err()
}

func (r *RedisClient) Get(ctx context.Context, key string) (string, error) {
    return r.client.Get(ctx, key).Result()
}

func (r *RedisClient) Delete(ctx context.Context, keys ...string) error {
    return r.client.Del(ctx, keys...).Err()
}

func (r *RedisClient) Close() error {
    return r.client.Close()
}
```

### 4. Webhook Handler

**File**: `internal/handlers/webhook.go`

```go
package handlers

import (
    "encoding/json"
    "io"
    "net/http"

    "github.com/gorilla/mux"
    "github.com/google/uuid"
    "github.com/yourusername/crowbar-go/internal/services"
    "github.com/yourusername/crowbar-go/internal/websocket"
)

type WebhookHandler struct {
    webhookSvc *services.WebhookService
    hub        *websocket.Hub
    log        Logger
}

func NewWebhookHandler(svc *services.WebhookService, hub *websocket.Hub, log Logger) http.HandlerFunc {
    h := &WebhookHandler{
        webhookSvc: svc,
        hub:        hub,
        log:        log,
    }
    return h.Handle
}

func (h *WebhookHandler) Handle(w http.ResponseWriter, r *http.Request) {
    vars := mux.Vars(r)
    twitchUserId := vars["twitchUserId"]
    webhookIdStr := vars["webhookId"]

    // Validate UUID
    webhookId, err := uuid.Parse(webhookIdStr)
    if err != nil {
        http.Error(w, "Invalid webhook ID", http.StatusBadRequest)
        return
    }

    // Read body
    body, err := io.ReadAll(r.Body)
    if err != nil {
        http.Error(w, "Failed to read body", http.StatusBadRequest)
        return
    }
    defer r.Body.Close()

    // Parse payload (attempt JSON, fallback to string)
    var payload interface{}
    if err := json.Unmarshal(body, &payload); err != nil {
        payload = string(body)
    }

    // Capture headers
    headers := make(map[string]string)
    for k, v := range r.Header {
        if len(v) > 0 {
            headers[k] = v[0]
        }
    }

    // Handle webhook (async)
    go h.webhookSvc.HandleWebhook(r.Context(), twitchUserId, webhookId.String(), payload, headers)

    // Return immediately
    w.WriteHeader(http.StatusCreated)
}
```

### 5. WebSocket Hub

**File**: `internal/websocket/hub.go`

```go
package websocket

import (
    "sync"
)

type Hub struct {
    clients    map[string]*Client  // clientId -> Client
    broadcast  chan *BroadcastMsg
    register   chan *Client
    unregister chan *Client
    mu         sync.RWMutex
    log        Logger
}

type BroadcastMsg struct {
    ClientID string
    Event    string
    Data     interface{}
}

func NewHub(log Logger) *Hub {
    return &Hub{
        clients:    make(map[string]*Client),
        broadcast:  make(chan *BroadcastMsg, 256),
        register:   make(chan *Client),
        unregister: make(chan *Client),
        log:        log,
    }
}

func (h *Hub) Run() {
    for {
        select {
        case client := <-h.register:
            h.mu.Lock()
            h.clients[client.ID] = client
            h.mu.Unlock()
            h.log.Infof("Client registered: %s", client.ID)

        case client := <-h.unregister:
            h.mu.Lock()
            if _, ok := h.clients[client.ID]; ok {
                delete(h.clients, client.ID)
                close(client.send)
            }
            h.mu.Unlock()
            h.log.Infof("Client unregistered: %s", client.ID)

        case msg := <-h.broadcast:
            h.mu.RLock()
            client, ok := h.clients[msg.ClientID]
            h.mu.RUnlock()

            if ok {
                select {
                case client.send <- msg:
                default:
                    // Client send buffer full, close connection
                    h.mu.Lock()
                    close(client.send)
                    delete(h.clients, client.ID)
                    h.mu.Unlock()
                }
            }
        }
    }
}

func (h *Hub) BroadcastToClient(clientID string, event string, data interface{}) {
    h.broadcast <- &BroadcastMsg{
        ClientID: clientID,
        Event:    event,
        Data:     data,
    }
}

func (h *Hub) Shutdown() {
    h.mu.Lock()
    defer h.mu.Unlock()

    for _, client := range h.clients {
        close(client.send)
    }
}
```

### 6. WebSocket Client

**File**: `internal/websocket/client.go`

```go
package websocket

import (
    "encoding/json"
    "time"

    "github.com/gorilla/websocket"
    "github.com/yourusername/crowbar-go/internal/models"
)

const (
    writeWait      = 10 * time.Second
    pongWait       = 60 * time.Second
    pingPeriod     = (pongWait * 9) / 10
    maxMessageSize = 512 * 1024 // 512KB
)

type Client struct {
    ID       string
    User     *models.WebSocketUser
    hub      *Hub
    conn     *websocket.Conn
    send     chan *BroadcastMsg
    subMgr   SubscriptionManager
}

func NewClient(id string, user *models.WebSocketUser, hub *Hub, conn *websocket.Conn, subMgr SubscriptionManager) *Client {
    return &Client{
        ID:     id,
        User:   user,
        hub:    hub,
        conn:   conn,
        send:   make(chan *BroadcastMsg, 256),
        subMgr: subMgr,
    }
}

// ReadPump reads messages from WebSocket connection
func (c *Client) ReadPump() {
    defer func() {
        c.hub.unregister <- c
        c.conn.Close()
        // Clear subscriptions
        c.subMgr.ClearSubscriptions(c.User.TwitchUserId, c.ID)
    }()

    c.conn.SetReadLimit(maxMessageSize)
    c.conn.SetReadDeadline(time.Now().Add(pongWait))
    c.conn.SetPongHandler(func(string) error {
        c.conn.SetReadDeadline(time.Now().Add(pongWait))
        return nil
    })

    for {
        _, message, err := c.conn.ReadMessage()
        if err != nil {
            break
        }

        // Parse message
        var msg models.ClientMessage
        if err := json.Unmarshal(message, &msg); err != nil {
            continue
        }

        // Handle update-webhooks
        if msg.Event == "update-webhooks" {
            var data models.UpdateWebhooksMessage
            dataBytes, _ := json.Marshal(msg.Data)
            if err := json.Unmarshal(dataBytes, &data); err != nil {
                continue
            }

            c.subMgr.UpdateSubscriptions(c.User.TwitchUserId, c.ID, data.WebhookIds)
        }
    }
}

// WritePump writes messages to WebSocket connection
func (c *Client) WritePump() {
    ticker := time.NewTicker(pingPeriod)
    defer func() {
        ticker.Stop()
        c.conn.Close()
    }()

    for {
        select {
        case msg, ok := <-c.send:
            c.conn.SetWriteDeadline(time.Now().Add(writeWait))
            if !ok {
                c.conn.WriteMessage(websocket.CloseMessage, []byte{})
                return
            }

            // Send message
            response := models.ServerMessage{
                Event: msg.Event,
                Data:  msg.Data,
            }
            if err := c.conn.WriteJSON(response); err != nil {
                return
            }

        case <-ticker.C:
            c.conn.SetWriteDeadline(time.Now().Add(writeWait))
            if err := c.conn.WriteMessage(websocket.PingMessage, nil); err != nil {
                return
            }
        }
    }
}
```

### 7. Webhook Service

**File**: `internal/services/webhook_service.go`

```go
package services

import (
    "context"
    "encoding/json"
    "fmt"
    "time"

    "github.com/yourusername/crowbar-go/internal/cache"
    "github.com/yourusername/crowbar-go/internal/models"
)

type WebhookService struct {
    redis  *cache.RedisClient
    subMgr *SubscriptionManager
    log    Logger
}

func NewWebhookService(redis *cache.RedisClient, subMgr *SubscriptionManager, log Logger) *WebhookService {
    return &WebhookService{
        redis:  redis,
        subMgr: subMgr,
        log:    log,
    }
}

func (s *WebhookService) HandleWebhook(ctx context.Context, twitchUserId, webhookId string, payload interface{}, headers map[string]string) error {
    // Create webhook object
    webhook := models.Webhook{
        WebhookId:    webhookId,
        TwitchUserId: twitchUserId,
        Payload:      payload,
        Headers:      headers,
        ReceivedAt:   time.Now().Unix(),
    }

    // Store in Redis with 60s TTL
    key := fmt.Sprintf("webhook:%s:%s:%d", twitchUserId, webhookId, webhook.ReceivedAt)
    data, err := json.Marshal(webhook)
    if err != nil {
        s.log.Error("Failed to marshal webhook", err)
        return err
    }

    if err := s.redis.SetWithTTL(ctx, key, data, 60*time.Second); err != nil {
        s.log.Error("Failed to store webhook in Redis", err)
        // Continue even if Redis fails
    }

    // Get subscriptions for this user
    subscriptions, err := s.subMgr.GetSubscriptions(ctx, twitchUserId)
    if err != nil {
        s.log.Error("Failed to get subscriptions", err)
        return err
    }

    // Filter clients subscribed to this webhookId
    for clientId, webhookIds := range subscriptions {
        if contains(webhookIds, webhookId) {
            // Emit to hub (via callback)
            s.deliverToClient(clientId, webhook)
        }
    }

    return nil
}

func (s *WebhookService) deliverToClient(clientId string, webhook models.Webhook) {
    // This will be set by hub during initialization
    // hub.BroadcastToClient(clientId, "webhook", webhookData)
}

func contains(slice []string, item string) bool {
    for _, s := range slice {
        if s == item {
            return true
        }
    }
    return false
}
```

### 8. Subscription Manager

**File**: `internal/services/subscription_manager.go`

```go
package services

import (
    "context"
    "encoding/json"
    "fmt"

    "github.com/yourusername/crowbar-go/internal/cache"
)

type SubscriptionManager struct {
    redis *cache.RedisClient
    log   Logger
}

func NewSubscriptionManager(redis *cache.RedisClient, log Logger) *SubscriptionManager {
    return &SubscriptionManager{
        redis: redis,
        log:   log,
    }
}

func (s *SubscriptionManager) UpdateSubscriptions(ctx context.Context, twitchUserId, clientId string, webhookIds []string) error {
    key := fmt.Sprintf("subscription:%s:%s", twitchUserId, clientId)

    data, err := json.Marshal(webhookIds)
    if err != nil {
        return err
    }

    return s.redis.SetWithTTL(ctx, key, data, 0) // No TTL (persistent until disconnect)
}

func (s *SubscriptionManager) GetSubscriptions(ctx context.Context, twitchUserId string) (map[string][]string, error) {
    // Scan for all subscription keys for this user
    pattern := fmt.Sprintf("subscription:%s:*", twitchUserId)

    // For simplicity, we'll use a different approach:
    // Store all subscriptions for a user in a hash
    // This is more efficient than scanning

    // Alternative: use HGETALL subscriptions:{twitchUserId}
    key := fmt.Sprintf("subscriptions:%s", twitchUserId)

    // This requires changing UpdateSubscriptions to use HSET
    // For now, return empty map
    return make(map[string][]string), nil
}

func (s *SubscriptionManager) ClearSubscriptions(ctx context.Context, twitchUserId, clientId string) error {
    key := fmt.Sprintf("subscription:%s:%s", twitchUserId, clientId)
    return s.redis.Delete(ctx, key)
}
```

### 9. Models

**File**: `internal/models/webhook.go`

```go
package models

type Webhook struct {
    WebhookId    string                 `json:"webhookId"`
    TwitchUserId string                 `json:"twitchUserId"`
    Payload      interface{}            `json:"payload"`
    Headers      map[string]string      `json:"headers"`
    ReceivedAt   int64                  `json:"receivedAt"`
}
```

**File**: `internal/models/user.go`

```go
package models

type TwitchUser struct {
    TwitchUsername string `json:"twitchUsername"`
    TwitchUserId   string `json:"twitchUserId"`
}

type WebSocketUser struct {
    TwitchUser
    ClientId string `json:"clientId"`
}
```

**File**: `internal/models/messages.go`

```go
package models

type ClientMessage struct {
    Event string      `json:"event"`
    Data  interface{} `json:"data"`
}

type ServerMessage struct {
    Event string      `json:"event"`
    Data  interface{} `json:"data"`
}

type UpdateWebhooksMessage struct {
    WebhookIds []string `json:"webhookIds" validate:"required,dive,required"`
}

type WebhookEventData struct {
    WebhookId string                 `json:"webhookId"`
    Payload   interface{}            `json:"payload"`
    Headers   map[string]string      `json:"headers"`
}
```

---

## Configuration Management

### Environment Variables

**File**: `.env.example`

```bash
# Server
PORT=3000
LOG_LEVEL=info

# Twitch
TWITCH_CLIENT_ID=your_twitch_client_id_here

# Redis
REDIS_ADDR=localhost:6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_POOL_SIZE=100
REDIS_MIN_IDLE=10

# Rate Limiting
RATE_LIMIT_TTL=60000  # milliseconds
RATE_LIMIT_MAX=10     # max requests

# WebSocket
WS_MAX_MESSAGE_SIZE=524288  # 512KB
WS_WRITE_WAIT=10            # seconds
WS_PONG_WAIT=60             # seconds
WS_PING_PERIOD=54           # seconds
```

### Configuration Validation

Add validation in `config.Load()`:

```go
func (c *Config) Validate() error {
    if c.TwitchClientID == "" {
        return errors.New("TWITCH_CLIENT_ID is required")
    }
    if c.Redis.Addr == "" {
        return errors.New("REDIS_ADDR is required")
    }
    return nil
}
```

---

## Testing Strategy

### Unit Tests

**Coverage Target**: 80%+

**Test Files**:
- `internal/auth/twitch_test.go`
- `internal/services/webhook_service_test.go`
- `internal/services/subscription_manager_test.go`
- `internal/cache/redis_test.go` (with miniredis)
- `internal/utils/uuid_test.go`

**Example**:

```go
func TestValidateToken(t *testing.T) {
    // Mock HTTP server for Twitch API
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        json.NewEncoder(w).Encode(map[string]interface{}{
            "client_id": "test_client_id",
            "login":     "testuser",
            "user_id":   "123456",
        })
    }))
    defer server.Close()

    // Test token validation
    // ...
}
```

### Integration Tests

**File**: `test/integration/webhook_test.go`

```go
func TestWebhookEndToEnd(t *testing.T) {
    // 1. Start test server
    // 2. Connect WebSocket client
    // 3. Subscribe to webhook
    // 4. POST webhook
    // 5. Verify webhook received
}
```

### Load Testing

**Tool**: `k6` or `vegeta`

**Scenarios**:
1. **Webhook ingestion**: 1000 req/s for 60 seconds
2. **WebSocket connections**: 10,000 concurrent connections
3. **Mixed load**: 500 webhooks/s + 5000 connections

**File**: `test/load/webhook_load.js` (k6)

```javascript
import http from 'k6/http';
import { check } from 'k6';

export let options = {
    vus: 100,
    duration: '60s',
};

export default function () {
    let payload = JSON.stringify({ event: 'test' });
    let res = http.post('http://localhost:3000/v1/webhook/123456/550e8400-e29b-41d4-a716-446655440000', payload, {
        headers: { 'Content-Type': 'application/json' },
    });
    check(res, { 'status is 201': (r) => r.status === 201 });
}
```

---

## Deployment Considerations

### Docker

**File**: `deployments/docker/Dockerfile`

```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder

WORKDIR /app

# Install dependencies
COPY go.mod go.sum ./
RUN go mod download

# Copy source
COPY . .

# Build binary
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o crowbar-server ./cmd/server

# Runtime stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates

WORKDIR /root/

COPY --from=builder /app/crowbar-server .

EXPOSE 3000

CMD ["./crowbar-server"]
```

**Build**:
```bash
docker build -t crowbar-go:latest -f deployments/docker/Dockerfile .
```

**Run**:
```bash
docker run -p 3000:3000 \
    -e TWITCH_CLIENT_ID=your_client_id \
    -e REDIS_ADDR=redis:6379 \
    crowbar-go:latest
```

### Docker Compose

**File**: `docker-compose.yml`

```yaml
version: '3.8'

services:
  crowbar:
    build:
      context: .
      dockerfile: deployments/docker/Dockerfile
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
      - REDIS_ADDR=redis:6379
      - TWITCH_CLIENT_ID=${TWITCH_CLIENT_ID}
    depends_on:
      - redis
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    restart: unless-stopped

volumes:
  redis_data:
```

### Kubernetes

**File**: `deployments/k8s/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crowbar-go
spec:
  replicas: 3
  selector:
    matchLabels:
      app: crowbar-go
  template:
    metadata:
      labels:
        app: crowbar-go
    spec:
      containers:
      - name: crowbar-go
        image: crowbar-go:latest
        ports:
        - containerPort: 3000
        env:
        - name: PORT
          value: "3000"
        - name: REDIS_ADDR
          value: "redis-service:6379"
        - name: TWITCH_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: crowbar-secrets
              key: twitch-client-id
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
```

---

## Migration Path

### Parallel Deployment

**Phase 1**: Deploy Go version alongside NestJS

1. Deploy Go server on different port (e.g., 3001)
2. Point subset of traffic to Go version (10%)
3. Monitor metrics (errors, latency, memory)
4. Compare behavior with NestJS version

**Phase 2**: Gradual traffic shift

1. Increase traffic to Go version (25%, 50%, 75%)
2. Monitor webhook delivery rates
3. Check client connectivity
4. Verify token validation

**Phase 3**: Full cutover

1. Route 100% traffic to Go version
2. Keep NestJS running as backup
3. Monitor for 48 hours
4. Decommission NestJS if stable

### Data Migration

**Redis Schema**:
- No migration needed (Redis schema designed from scratch)
- Subscriptions will rebuild as clients reconnect

**Client Migration**:
- No client changes needed (API compatible)
- Clients automatically reconnect on server switch
- Subscriptions re-established on reconnect

### Rollback Plan

If issues occur:

1. Switch traffic back to NestJS (load balancer config)
2. Investigate Go version issues
3. Fix and redeploy
4. Retry migration

---

## Summary

This implementation plan provides a complete roadmap for building a Go-based webhook-to-websocket relay server that:

✅ **Maintains API compatibility** with existing NestJS implementation
✅ **Uses Redis** for webhook persistence (60s TTL)
✅ **Improves scalability** with Go's concurrency model
✅ **Reduces memory footprint** with compiled binary
✅ **Enables horizontal scaling** via shared Redis
✅ **Production-ready** with monitoring, testing, and deployment

### Key Deliverables

1. Go server with identical HTTP/WebSocket APIs
2. Redis-based webhook storage (60s TTL)
3. Twitch OAuth authentication
4. Subscription management
5. Concurrent webhook delivery
6. Rate limiting and security
7. Docker and Kubernetes deployment
8. Comprehensive testing (unit, integration, load)
9. Documentation and examples

### Timeline

- **6-7 weeks** for full implementation
- **Week 1-2**: Foundation and Redis
- **Week 2-3**: HTTP and Auth
- **Week 3-4**: WebSocket and Subscriptions
- **Week 4-5**: Routing and Messaging
- **Week 5-6**: Security and Testing
- **Week 6-7**: Production readiness

### Next Steps

1. Review and approve plan
2. Set up Go project structure
3. Begin Phase 1 implementation
4. Iterate with testing and feedback
5. Deploy to production

---

**Document Version**: 1.0
**Created**: 2025-11-22
**Target Go Version**: 1.21+
**Target Redis Version**: 7.0+
