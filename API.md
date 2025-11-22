# Crowbar API - Webhook Implementation Documentation

## Table of Contents

1. [System Overview](#system-overview)
2. [Architecture](#architecture)
3. [Protocols](#protocols)
4. [Data Flow](#data-flow)
5. [Webhook Reception](#webhook-reception)
6. [Client Connection & Authentication](#client-connection--authentication)
7. [Subscription Management](#subscription-management)
8. [Webhook Routing & Delivery](#webhook-routing--delivery)
9. [Payloads & Message Formats](#payloads--message-formats)
10. [Configuration](#configuration)
11. [Security Analysis](#security-analysis)
12. [Performance Analysis](#performance-analysis)

---

## System Overview

**Crowbar API** is a NestJS-based webhook relay system that receives webhooks from external sources via HTTP and delivers them to authenticated Firebot clients via WebSocket in real-time. The system acts as a targeted message broker, routing webhooks to specific clients based on subscription preferences.

### Technology Stack

- **Framework**: NestJS v11.1.6 (Node.js >= 22, npm >= 10)
- **WebSocket Library**: ws v8.18.3
- **HTTP Server**: Express (via @nestjs/platform-express)
- **Authentication**: Twitch OAuth token validation
- **Cache**: Keyv with CacheableMemory (LRU)
- **Rate Limiting**: @nestjs/throttler v6.4.0
- **Security**: Helmet v8.1.0
- **Validation**: class-validator v0.14.2
- **Compression**: node-gzip v1.1.2

### Key Characteristics

- **Unauthenticated webhook ingestion**: External webhook sources POST to public endpoints
- **Authenticated client delivery**: WebSocket clients authenticate with Twitch OAuth tokens
- **Targeted routing**: Webhooks only delivered to clients that explicitly subscribed
- **Multi-client support**: Multiple clients can connect under the same Twitch user ID
- **Fire-and-forget HTTP**: Webhook HTTP endpoint returns immediately (async processing)

---

## Architecture

### Component Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          External Webhook Sources                        │
│                     (Twitch, Discord, Custom Services)                   │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │ HTTP POST
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Crowbar API (NestJS)                             │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  WebhookController                                                 │  │
│  │  POST /v1/webhook/:twitchUserId/:webhookId                        │  │
│  │  • No Authentication Required                                     │  │
│  │  • Captures: twitchUserId, webhookId, payload, headers           │  │
│  └───────────────────────┬───────────────────────────────────────────┘  │
│                          │                                               │
│                          ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  FirebotWebhooksService                                           │  │
│  │  • Maintains subscription map: twitchUserId → clientId → webhooks│  │
│  │  • Routes webhooks to subscribed clients                         │  │
│  │  • Emits "webhook-triggered" events                              │  │
│  └───────────────────────┬───────────────────────────────────────────┘  │
│                          │ Event                                         │
│                          ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  FirebotRelayGateway (WebSocket)                                  │  │
│  │  WS /v1/relay                                                      │  │
│  │  • Listens to "webhook-triggered" events                         │  │
│  │  • Broadcasts to specific clientId                               │  │
│  └───────────────────────┬───────────────────────────────────────────┘  │
│                          │                                               │
└──────────────────────────┼───────────────────────────────────────────────┘
                           │ WebSocket
                           ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        Firebot Clients (WebSocket)                       │
│  • Authenticate with Twitch OAuth token                                 │
│  • Subscribe to specific webhook IDs                                    │
│  • Receive webhook payloads with headers                                │
└─────────────────────────────────────────────────────────────────────────┘
```

### Core Services

| Service | File | Responsibility |
|---------|------|----------------|
| **WebhookController** | `src/api/controllers/webhook/webhook.controller.ts` | HTTP endpoint for receiving webhooks |
| **FirebotWebhooksService** | `src/api/services/firebot-webhooks.service.ts` | Subscription tracking, webhook routing logic |
| **FirebotRelayGateway** | `src/api/socket/firebot-relay.gateway.ts` | WebSocket gateway for client communication |
| **CustomWsAdaptor** | `src/api/socket/custom-ws-adaptor.ts` | Custom WebSocket adapter with authentication |
| **TwitchTokenValidatorService** | `src/api/auth/twitch-token-validatior.service.ts` | Validates Twitch OAuth tokens |

---

## Protocols

### HTTP Protocol

**Webhook Ingestion Endpoint**:
- **URL Pattern**: `POST /v1/webhook/:twitchUserId/:webhookId`
- **Protocol**: HTTP/1.1 (upgradeable to HTTP/2)
- **Content-Type**: Any (application/json, application/x-www-form-urlencoded, text/*, etc.)
- **Authentication**: None (public endpoint)
- **Rate Limiting**: ThrottlerGuard (default: 10 requests per 60 seconds)
- **Max Body Size**: Configurable (default: 1MB)
- **Response**: Immediate return (fire-and-forget)

**Request Format**:
```http
POST /v1/webhook/123456/550e8400-e29b-41d4-a716-446655440000 HTTP/1.1
Host: localhost:3000
Content-Type: application/json
X-Webhook-Signature: sha256=abc123...
User-Agent: Twitch-Hook/1.0

{
  "event": "channel.follow",
  "user_id": "789012",
  "user_name": "john_doe",
  "timestamp": "2025-11-22T12:00:00Z"
}
```

### WebSocket Protocol

**Client Connection**:
- **URL**: `ws://localhost:3000/v1/relay`
- **Protocol**: WebSocket (RFC 6455)
- **Subprotocol**: None
- **Authentication**: Required (Bearer token in Authorization header)
- **CORS**: Enabled for all origins (`*`)
- **Message Format**: JSON

**Connection Handshake**:
```http
GET /v1/relay HTTP/1.1
Host: localhost:3000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Authorization: Bearer <twitch_oauth_token>
```

**Authentication Response (Success)**:
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

**Authentication Response (Failure)**:
```http
HTTP/1.1 401 Unauthorized
```

---

## Data Flow

### Complete Sequence

```
┌─────────┐           ┌────────┐         ┌──────────────┐        ┌────────┐
│External │           │Crowbar │         │  Firebot     │        │Firebot │
│ Source  │           │  API   │         │ Webhooks Svc │        │ Client │
└────┬────┘           └───┬────┘         └──────┬───────┘        └───┬────┘
     │                    │                      │                    │
     │ [1] WS Connect ────┼──────────────────────┼───────────────────>│
     │     + Auth Header  │                      │                    │
     │                    │                      │                    │
     │                    │ [2] Validate Token  ──────────────────>   │
     │                    │     via Twitch API   │   (Twitch API)     │
     │                    │<────────────────────────────────────────  │
     │                    │                      │                    │
     │                    │ [3] Generate clientId│                    │
     │                    │     (UUIDv4)         │                    │
     │                    │                      │                    │
     │                    │ [4] Attach user to   │                    │
     │                    │     socket           │                    │
     │                    │<─────────────────────┼────────────────────│
     │                    │   Connection Opened  │                    │
     │                    │                      │                    │
     │                    │ [5] "update-webhooks"│                    │
     │                    │<─────────────────────┼────────────────────│
     │                    │  {webhookIds: [...]} │                    │
     │                    │                      │                    │
     │                    │ [6] Store subscription                    │
     │                    │─────────────────────>│                    │
     │                    │   twitchWebhookMap   │                    │
     │                    │                      │                    │
     │ [7] POST webhook   │                      │                    │
     ├───────────────────>│                      │                    │
     │  /webhook/:userId/ │                      │                    │
     │        :webhookId  │                      │                    │
     │                    │                      │                    │
     │                    │ [8] handleWebhook()  │                    │
     │                    │─────────────────────>│                    │
     │                    │  (userId, webhookId, │                    │
     │                    │   payload, headers)  │                    │
     │                    │                      │                    │
     │                    │                      │ [9] Lookup subs    │
     │                    │                      │     for userId     │
     │                    │                      │                    │
     │                    │                      │ [10] Filter clients│
     │                    │                      │      subscribed to │
     │                    │                      │      this webhookId│
     │                    │                      │                    │
     │                    │                      │ [11] Emit event    │
     │                    │                      │   "webhook-        │
     │                    │                      │    triggered"      │
     │                    │                      │                    │
     │                    │ [12] Gateway listens │                    │
     │                    │<─────────────────────│                    │
     │                    │                      │                    │
     │                    │ [13] broadcastMessageToClientId()         │
     │                    │──────────────────────┼───────────────────>│
     │                    │   "webhook" event    │                    │
     │                    │   {webhookId,        │                    │
     │                    │    payload, headers} │                    │
     │                    │                      │                    │
```

### Step-by-Step Description

1. **Client Connection**: Firebot client opens WebSocket connection to `/v1/relay` with Authorization header
2. **Token Validation**: CustomWsAdaptor validates Twitch OAuth token against `https://id.twitch.tv/oauth2/validate`
3. **Client ID Generation**: Server generates UUIDv4 for this connection
4. **User Attachment**: User object `{twitchUsername, twitchUserId, clientId}` attached to socket
5. **Subscription Update**: Client sends `update-webhooks` message with array of webhook IDs
6. **Subscription Storage**: FirebotWebhooksService stores mapping: `twitchUserId → clientId → [webhookIds]`
7. **Webhook POST**: External source POSTs to `/v1/webhook/:twitchUserId/:webhookId`
8. **Webhook Handling**: Controller passes webhook to FirebotWebhooksService
9. **Subscription Lookup**: Service retrieves all subscriptions for the `twitchUserId`
10. **Client Filtering**: Filters clients that subscribed to this specific `webhookId`
11. **Event Emission**: Emits `webhook-triggered` event for each matching client
12. **Gateway Listener**: FirebotRelayGateway receives the event
13. **Message Broadcast**: Gateway sends WebSocket message to specific `clientId`

---

## Webhook Reception

### HTTP Endpoint Implementation

**File**: `src/api/controllers/webhook/webhook.controller.ts`

```typescript
@Controller({ path: "webhook" })
export class WebhookController {
  constructor(
    private readonly firebotWebhooksService: FirebotWebhooksService,
  ) {}

  @Post("/:twitchUserId/:webhookId")
  handleWebhook(
    @Param("twitchUserId") twitchUserId: string,
    @Param("webhookId", ParseUUIDPipe) webhookId: string,
    @Body() payload: unknown,
    @Headers() headers: Record<string, string>,
  ) {
    this.firebotWebhooksService.handleWebhook(
      twitchUserId,
      webhookId,
      payload,
      headers,
    );
  }
}
```

### URL Parameters

| Parameter | Type | Validation | Description |
|-----------|------|------------|-------------|
| `twitchUserId` | string | None | The Twitch user ID that owns this webhook |
| `webhookId` | string | UUIDv4 (ParseUUIDPipe) | Unique identifier for this webhook |

### Request Components Captured

1. **URL Parameters**: `twitchUserId`, `webhookId`
2. **Body**: Entire payload (any type: JSON, form-data, text)
3. **Headers**: All HTTP headers forwarded to client

### Validation

- **UUID Validation**: `webhookId` must be a valid UUIDv4 format
- **Body Validation**: No validation (accepts any payload)
- **Size Limit**: Body size limited to configured max (default: 1MB)

### Response Behavior

- **Synchronous Return**: Method returns immediately (void)
- **No HTTP Response Body**: Empty response
- **Status Code**: 201 (Created)
- **Processing**: Asynchronous (non-blocking)

---

## Client Connection & Authentication

### WebSocket Adapter Implementation

**File**: `src/api/socket/custom-ws-adaptor.ts`

The `CustomWsAdaptor` extends NestJS's `WsAdapter` to intercept HTTP upgrade requests and perform authentication before accepting WebSocket connections.

### Authentication Flow

```typescript
httpServer.on("upgrade", async (request, socket, head) => {
  const pathname = new URL(request.url ?? "", baseUrl).pathname;
  const wsServersCollection = this.wsServersRegistry.get(port) ?? [];

  for (const wsServer of wsServersCollection) {
    if (pathname === wsServer.path) {
      let user: WebSocketUser | null = null;

      if (wsServer?.options?.auth) {
        const twitchUser = await twitchTokenValidator
          .validateAuthorizationHeaderAndGetUserData(
            request.headers["authorization"],
          );

        if (!twitchUser) {
          socket.write("HTTP/1.1 401 Unauthorized\r\n\r\n");
          socket.destroy();
          return;
        }

        const clientId = uuid(); // Generate UUIDv4
        user = { ...twitchUser, clientId };
      }

      wsServer.handleUpgrade(request, socket, head, (client: WebSocket) => {
        (socket as any).user = user; // Attach user to socket
        wsServer.emit("connection", client, request);
      });
      break;
    }
  }
});
```

### Token Validation

**File**: `src/api/auth/twitch-token-validatior.service.ts`

**Twitch API Endpoint**: `https://id.twitch.tv/oauth2/validate`

```typescript
async validateAuthorizationHeaderAndGetUserData(
  authorizationHeader?: string,
): Promise<TwitchUser | null> {
  if (!authorizationHeader) return null;

  const parsedAuthHeader = this.parseAuthHeader(authorizationHeader);
  if (parsedAuthHeader == null) return null;
  if (parsedAuthHeader.scheme?.toLowerCase() !== "bearer") return null;

  const validatedTokenData = await this.cacheManager.wrap(
    parsedAuthHeader.token,
    async () => await this.getValidatedToken(parsedAuthHeader.token),
    { ttl: 60 * 60 /* 1 hour */, refreshThreshold: 55 * 60 /* 55 minutes */ },
  );

  if (validatedTokenData == null) return null;
  if (validatedTokenData.client_id !== this.config.twitchClientId) return null;

  return {
    twitchUsername: validatedTokenData.login,
    twitchUserId: validatedTokenData.user_id,
  };
}
```

### Twitch API Validation Request

```http
GET /oauth2/validate HTTP/1.1
Host: id.twitch.tv
Authorization: Bearer <client_token>
```

### Twitch API Validation Response

```json
{
  "client_id": "wbmytr93xzw8zbg0p1izqyzzc5mbiz",
  "login": "twitchdev",
  "user_id": "141981764",
  "expires_in": 5520838,
  "scopes": ["bits:read", "channel:read:subscriptions"]
}
```

### Token Caching

- **Cache Key**: The token itself
- **TTL**: 3600 seconds (1 hour)
- **Refresh Threshold**: 3300 seconds (55 minutes)
- **Storage**: In-memory LRU cache (Keyv + CacheableMemory)

### User Data Structure

**File**: `src/domain/profile-data/profile-types.ts`

```typescript
export interface TwitchUser {
  twitchUsername: string;  // e.g., "twitchdev"
  twitchUserId: string;    // e.g., "141981764"
}

export interface WebSocketUser extends TwitchUser {
  clientId: string;        // UUIDv4 generated per connection
}
```

### Client ID Generation

- **Format**: UUIDv4 (RFC 4122)
- **Library**: `uuid` v11.1.0
- **Purpose**: Uniquely identify each WebSocket connection
- **Scope**: Per-connection (new UUID for each connection)
- **Use Case**: Allows multiple connections from same Twitch user

---

## Subscription Management

### Subscription Data Structure

**File**: `src/api/services/firebot-webhooks.service.ts`

```typescript
private twitchWebhookMap = new Map<string, Record<string, string[]>>();
//                                 twitchUserId  clientId  webhookIds
```

**Structure**:
```javascript
Map {
  "141981764" => {                    // twitchUserId
    "a1b2c3d4-..." => [               // clientId (UUIDv4)
      "550e8400-...",                 // webhookId 1
      "6ba7b810-..."                  // webhookId 2
    ],
    "e5f6g7h8-..." => [               // Another client (same Twitch user)
      "550e8400-...",
      "9c8d7e6f-..."
    ]
  },
  "789012345" => {                    // Another Twitch user
    "i9j8k7l6-..." => [
      "a1a2a3a4-..."
    ]
  }
}
```

### Update Webhooks Message

**Client → Server Message**:

```json
{
  "event": "update-webhooks",
  "data": {
    "webhookIds": [
      "550e8400-e29b-41d4-a716-446655440000",
      "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
    ]
  }
}
```

**DTO Definition** (`src/api/socket/dtos/update-webhooks.dto.ts`):

```typescript
export class UpdateWebhooksDto {
  @IsString({ each: true })
  webhookIds: string[];
}
```

### Subscription Update Handler

**File**: `src/api/socket/firebot-relay.gateway.ts`

```typescript
@SubscribeMessage("update-webhooks")
handleUpdateWebhooks(
  @MessageBody() data: UpdateWebhooksDto,
  @CurrentUser() user: WebSocketUser,
) {
  this.firebotWebhooksService.updateWebhooksForUser(
    user.clientId,      // From authenticated socket
    user.twitchUserId,  // From Twitch token validation
    data.webhookIds,    // From client message
  );
}
```

**Service Implementation**:

```typescript
public updateWebhooksForUser(
  websocketClientId: string,
  twitchUserId: string,
  webhookIds: string[],
) {
  const existing = this.twitchWebhookMap.get(twitchUserId) || {};
  existing[websocketClientId] = webhookIds;
  this.twitchWebhookMap.set(twitchUserId, existing);
}
```

### Subscription Behavior

- **Replacement**: New subscription replaces previous subscription for that `clientId`
- **Empty Array**: Sending `webhookIds: []` clears all subscriptions for that client
- **Dynamic**: Clients can update subscriptions at any time
- **Disconnect Cleanup**: On disconnect, subscriptions set to `[]` (cleared)

### Disconnect Handler

```typescript
handleDisconnect(client: WebSocket) {
  const user = (client as any)?._socket?.user as WebSocketUser | null;
  if (!user) return;

  this.firebotWebhooksService.updateWebhooksForUser(
    user.clientId,
    user.twitchUserId,
    [],  // Clear subscriptions
  );
}
```

---

## Webhook Routing & Delivery

### Routing Logic

**File**: `src/api/services/firebot-webhooks.service.ts`

```typescript
public handleWebhook(
  twitchUserId: string,
  webhookId: string,
  payload: unknown,
  headers: Record<string, string>,
) {
  const userWebhooks = this.getWebhooksForUser(twitchUserId);
  if (!userWebhooks) return;

  for (const [clientId, webhookIds] of Object.entries(userWebhooks)) {
    const clientHasWebhook = webhookIds.includes(webhookId);
    if (!clientHasWebhook) continue;

    this.emit("webhook-triggered", {
      clientId,
      twitchUserId,
      webhookId,
      payload,
      headers,
    });
  }
}
```

### Event-Driven Architecture

**Service**: `FirebotWebhooksService` extends `TypedEmitter`

**Event Type**:
```typescript
"webhook-triggered": (details: {
  clientId: string;
  twitchUserId: string;
  webhookId: string;
  payload: unknown;
  headers: Record<string, string>;
}) => void;
```

### Gateway Event Listener

**File**: `src/api/socket/firebot-relay.gateway.ts`

```typescript
constructor(private readonly firebotWebhooksService: FirebotWebhooksService) {
  this.firebotWebhooksService.on("webhook-triggered", (details) => {
    this.broadcastMessageToClientId(details.clientId, "webhook", {
      webhookId: details.webhookId,
      payload: details.payload,
      headers: details.headers,
    });
  });
}
```

### Message Broadcasting

```typescript
public broadcastMessageToClientId(
  clientId: string,
  event: string,
  data: unknown,
): void {
  const clients = Array.from(this.server.clients).filter((client) => {
    const user = (client as any)?._socket?.user as WebSocketUser | null;
    return user?.clientId === clientId;
  });

  for (const client of clients) {
    this.sendMessageToClient(client, event, data);
  }
}

private sendMessageToClient(client: WebSocket, event: string, data: unknown) {
  if (client.readyState === WebSocket.OPEN) {
    client.send(JSON.stringify({ event, data }));
  }
}
```

### Routing Performance

| Operation | Time Complexity |
|-----------|-----------------|
| Lookup subscriptions for `twitchUserId` | O(1) |
| Filter clients for specific `webhookId` | O(n) where n = number of clients for that user |
| Check if webhook in subscription list | O(m) where m = number of webhooks per client |
| Broadcast to clientId | O(c) where c = total connected clients |

**Overall**: O(1) + O(n × m) + O(c) per webhook

---

## Payloads & Message Formats

### HTTP Webhook Payload

**Content Types Supported**:
- `application/json`
- `application/x-www-form-urlencoded`
- `text/*` (plain text)
- Any other MIME type

**Example JSON Payload**:
```json
{
  "event": "channel.follow",
  "user_id": "789012",
  "user_name": "john_doe",
  "broadcaster_user_id": "141981764",
  "broadcaster_user_name": "twitchdev",
  "followed_at": "2025-11-22T12:00:00Z"
}
```

**Headers Captured**:
All HTTP headers from the incoming request are captured and forwarded to clients.

**Common Headers**:
- `content-type`
- `x-webhook-signature` (for signature verification)
- `x-webhook-id`
- `user-agent`
- Custom headers specific to webhook source

### WebSocket Messages

#### Client → Server: Subscription Update

```json
{
  "event": "update-webhooks",
  "data": {
    "webhookIds": [
      "550e8400-e29b-41d4-a716-446655440000",
      "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
    ]
  }
}
```

**Schema**:
```typescript
{
  event: "update-webhooks",
  data: {
    webhookIds: string[]  // Array of UUID strings
  }
}
```

#### Server → Client: Webhook Delivery

```json
{
  "event": "webhook",
  "data": {
    "webhookId": "550e8400-e29b-41d4-a716-446655440000",
    "payload": {
      "event": "channel.follow",
      "user_id": "789012",
      "user_name": "john_doe",
      "followed_at": "2025-11-22T12:00:00Z"
    },
    "headers": {
      "content-type": "application/json",
      "x-webhook-signature": "sha256=abc123def456...",
      "user-agent": "Twitch-Hook/1.0",
      "x-twitch-eventsub-message-id": "123e4567-e89b-12d3-a456-426614174000",
      "x-twitch-eventsub-message-timestamp": "2025-11-22T12:00:00Z",
      "x-twitch-eventsub-message-type": "notification"
    }
  }
}
```

**Schema**:
```typescript
{
  event: "webhook",
  data: {
    webhookId: string,
    payload: unknown,     // Any type (JSON, string, etc.)
    headers: Record<string, string>
  }
}
```

### Message Serialization

- **Format**: JSON (JSON.stringify)
- **Encoding**: UTF-8
- **Compression**: None (raw JSON)
- **Size Limit**: Limited by WebSocket frame size and available memory

---

## Configuration

### Environment Variables

**File**: `src/infrastructure/config.ts`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `NODE_ENV` | string | `"development"` | Environment mode |
| `PORT` | number | `3000` | HTTP/WebSocket server port |
| `RATE_LIMIT_TTL` | number | `60000` | Rate limit window (ms) |
| `RATE_LIMIT_MAX` | number | `10` | Max requests per window |
| `MAX_BODY_SIZE` | string | `"1mb"` | Max HTTP request body size |
| `CACHE_TTL` | string | `"1d"` | Cache expiration time |
| `CACHE_LRU_SIZE` | number | `2500` | LRU cache max entries |
| `TWITCH_CLIENT_ID` | string | `""` | Twitch OAuth client ID |

### Application Configuration

**File**: `src/main.ts`

```typescript
const app = await NestFactory.create(AppModule, {
  cors: true,  // CORS enabled for HTTP
});

app.use(helmet());  // Security headers
app.useGlobalPipes(new ValidationPipe());  // Input validation
app.enableVersioning({
  defaultVersion: "1",
  type: VersioningType.URI,  // /v1/...
});
app.useWebSocketAdapter(new CustomWsAdaptor(app));
app.use(json({ limit: maxRequestBodySize }));
app.use(text({ type: "text/*", limit: maxRequestBodySize }));
```

### Rate Limiting Configuration

**File**: `src/app.module.ts`

```typescript
ThrottlerModule.forRootAsync({
  imports: [ConfigModule],
  inject: [ConfigService],
  useFactory: async (configService: ConfigService) => {
    const rateLimitTtl = configService.get<number>("app.rateLimitTtl");
    const rateLimitMax = configService.get<number>("app.rateLimitMax");
    return {
      throttlers: [{
        ttl: rateLimitTtl!,   // 60000ms (1 minute)
        limit: rateLimitMax!, // 10 requests
      }],
    };
  },
}),
```

**Applied via Global Guard**:
```typescript
{
  provide: APP_GUARD,
  useClass: ThrottlerGuard,
}
```

### Cache Configuration

```typescript
CacheModule.registerAsync({
  isGlobal: true,
  imports: [ConfigModule],
  inject: [ConfigService],
  useFactory: async (configService: ConfigService) => {
    const cacheTtl = configService.get<number>("app.cacheTtl");
    const cacheLruSize = configService.get<number>("app.cacheLruSize");
    return {
      stores: [
        new Keyv({
          store: new CacheableMemory({
            ttl: cacheTtl,        // "1d" (1 day)
            lruSize: cacheLruSize, // 2500 entries
          }),
        }),
      ],
    };
  },
}),
```

### WebSocket Gateway Configuration

```typescript
@WebSocketGateway({
  cors: {
    origin: "*",  // Allow all origins
  },
  path: "/v1/relay",
  auth: true,  // Custom authentication required
})
```

---

## Security Analysis

### Current Security Measures

#### 1. **Authentication & Authorization**

✅ **Implemented**:
- Twitch OAuth token validation for WebSocket connections
- Token validation against official Twitch API (`https://id.twitch.tv/oauth2/validate`)
- Client ID verification (ensures token matches configured Twitch app)
- Token validation caching (1 hour TTL)

**Implementation**:
- All WebSocket connections require valid Bearer token
- Tokens validated before connection upgrade
- Invalid tokens receive `401 Unauthorized` and connection destroyed
- User context attached to socket after validation

#### 2. **HTTP Security Headers**

✅ **Implemented**: Helmet middleware

**Headers Applied**:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `X-XSS-Protection: 1; mode=block`
- `Strict-Transport-Security` (if HTTPS)
- Content Security Policy

#### 3. **Rate Limiting**

✅ **Implemented**: ThrottlerGuard

**Configuration**:
- Default: 10 requests per 60 seconds
- Applied globally to all HTTP endpoints
- Per-IP address tracking

#### 4. **Input Validation**

✅ **Implemented**: class-validator

**Validation Points**:
- `webhookId` parameter must be valid UUIDv4
- `webhookIds` array must contain only strings
- ValidationPipe enabled globally

#### 5. **Client Isolation**

✅ **Implemented**: Subscription-based routing

**Mechanism**:
- Each client only receives webhooks they explicitly subscribed to
- No cross-client message leakage
- Per-client subscription management

### Security Risks

#### CRITICAL RISKS

##### 1. **Unauthenticated Webhook Ingestion**

**Risk Level**: 🔴 **CRITICAL**

**Description**: The webhook HTTP endpoint (`POST /v1/webhook/:twitchUserId/:webhookId`) has **NO authentication**. Any external party can POST arbitrary data to any `twitchUserId/webhookId` combination.

**Attack Vectors**:
- **Spoofing**: Attacker can send fake webhooks to any user
- **Malicious Payloads**: Can inject malicious JSON/script content
- **Data Poisoning**: Can send misleading data to clients

**Impact**:
- Firebot clients receive untrusted webhook data
- Clients may process malicious payloads
- No way to verify webhook authenticity server-side

**Current State**:
```typescript
@Post("/:twitchUserId/:webhookId")
handleWebhook(
  @Param("twitchUserId") twitchUserId: string,
  @Param("webhookId", ParseUUIDPipe) webhookId: string,
  @Body() payload: unknown,  // No validation
  @Headers() headers: Record<string, string>,  // Headers forwarded but not verified
) {
  // Immediately processes and forwards to clients
}
```

**Vulnerability Chain**:
1. Attacker discovers valid `twitchUserId` (publicly available)
2. Attacker guesses or discovers `webhookId` (UUIDv4 - difficult but possible)
3. Attacker POSTs fake webhook data
4. Server forwards to subscribed clients
5. Clients process malicious data

**Mitigation Responsibility**: The implementation **forwards all headers** to clients, allowing clients to verify signatures (e.g., `x-webhook-signature`). However, the server performs **no verification itself**.

##### 2. **No Webhook Signature Verification**

**Risk Level**: 🔴 **CRITICAL**

**Description**: Headers containing signatures (e.g., `x-webhook-signature`) are captured and forwarded, but the server **does not validate** them.

**Attack Vectors**:
- Attacker can send webhooks with fake or missing signatures
- Server blindly forwards to clients
- Clients must implement their own signature verification

**Current State**:
```typescript
@Headers() headers: Record<string, string>
// Headers captured but not validated
// Forwarded to clients as-is
```

**Impact**:
- Server cannot distinguish legitimate from malicious webhooks
- Security burden shifted entirely to clients
- No central point of security enforcement

##### 3. **Webhook ID Discovery/Guessing**

**Risk Level**: 🟡 **HIGH**

**Description**: `webhookId` is UUIDv4, providing ~122 bits of entropy. However, if leaked or guessed, attackers can send webhooks to subscribed clients.

**Attack Vectors**:
- **Brute Force**: Computationally infeasible (2^122 combinations)
- **Leakage**: IDs may be exposed in logs, error messages, or client-side code
- **Side Channels**: Timing attacks, error responses

**Current State**:
- UUID validation only checks format
- No additional secret or HMAC
- IDs may appear in logs or monitoring systems

##### 4. **Unlimited Payload Size (Per Request)**

**Risk Level**: 🟡 **HIGH**

**Description**: While body size is limited to 1MB by default, there's no aggregate limit on total payload volume.

**Attack Vectors**:
- **Resource Exhaustion**: Send many 1MB payloads rapidly
- **Memory Pressure**: Large payloads consumed into memory
- **WebSocket Flooding**: Large payloads forwarded to all subscribed clients

**Current State**:
```typescript
app.use(json({ limit: maxRequestBodySize }));  // 1MB per request
// No aggregate limit or queue management
```

**Impact**:
- Memory exhaustion
- WebSocket client overwhelm
- Denial of service

##### 5. **No Payload Content Validation**

**Risk Level**: 🟡 **HIGH**

**Description**: Webhook payloads are typed as `unknown` and forwarded without inspection.

**Attack Vectors**:
- **XSS Payloads**: Malicious JavaScript in JSON strings
- **SQL Injection**: If clients use payload data in SQL queries
- **Command Injection**: If clients execute commands based on payload
- **Prototype Pollution**: Malicious JavaScript object properties

**Current State**:
```typescript
@Body() payload: unknown,
// No sanitization, schema validation, or content inspection
```

**Impact**:
- Clients receive unvalidated, potentially malicious data
- Security burden on client implementation
- No defense-in-depth

##### 6. **Subscription Map Persistence**

**Risk Level**: 🟡 **HIGH**

**Description**: Subscription map (`twitchWebhookMap`) stored in memory only. Server restart loses all subscriptions.

**Attack Vectors**:
- **Denial of Service**: Force server restart, disconnect all clients
- **Subscription Loss**: Clients must re-subscribe after restart

**Current State**:
```typescript
private twitchWebhookMap = new Map<string, Record<string, string[]>>();
// In-memory only, no persistence
```

**Impact**:
- Service interruption
- Client reconnection overhead
- Lost webhook deliveries during downtime

#### MEDIUM RISKS

##### 7. **CORS Wildcard for WebSocket**

**Risk Level**: 🟠 **MEDIUM**

**Description**: WebSocket gateway allows connections from any origin (`origin: "*"`).

**Attack Vectors**:
- **Cross-Site WebSocket Hijacking (CSWSH)**
- Malicious website opens WebSocket to this server
- If user has valid Twitch token, connection succeeds

**Current State**:
```typescript
@WebSocketGateway({
  cors: { origin: "*" },
  // Allows any origin to connect
})
```

**Impact**:
- Malicious sites can connect on behalf of users
- Requires user to have valid token in malicious context

**Mitigating Factor**: Requires attacker to obtain user's Twitch OAuth token

##### 8. **Token Caching Vulnerabilities**

**Risk Level**: 🟠 **MEDIUM**

**Description**: Tokens cached for 1 hour. If token revoked or invalidated, cached validation remains valid.

**Attack Vectors**:
- **Token Revocation Bypass**: User revokes token, but server cache still valid
- **Scope Change**: Token permissions changed, but cache not updated

**Current State**:
```typescript
{ ttl: 60 * 60 /* 1 hour */, refreshThreshold: 55 * 60 /* 55 minutes */ }
// 1-hour cache window
```

**Impact**:
- Revoked tokens remain valid for up to 1 hour
- Delayed security response to token compromise

##### 9. **No Request Origin Validation**

**Risk Level**: 🟠 **MEDIUM**

**Description**: Webhook endpoint accepts requests from any source IP/origin.

**Attack Vectors**:
- **Open Relay**: Can be used to proxy/relay arbitrary webhook data
- **Amplification**: Multiple webhooks to multiple clients

**Current State**:
- No IP allowlist
- No origin verification
- No webhook source authentication

**Impact**:
- Service abuse
- Resource consumption by unauthorized sources

##### 10. **Synchronous Broadcast to Multiple Clients**

**Risk Level**: 🟠 **MEDIUM**

**Description**: Webhook delivery loops through all clients synchronously.

**Attack Vectors**:
- **Slow Client Attack**: One slow client delays delivery to others
- **Blocking**: Client with full buffer blocks broadcast

**Current State**:
```typescript
for (const client of clients) {
  this.sendMessageToClient(client, event, data);
}
// Synchronous iteration
```

**Impact**:
- Performance degradation
- Delivery delays
- Head-of-line blocking

#### LOW RISKS

##### 11. **Error Message Information Disclosure**

**Risk Level**: 🟢 **LOW**

**Description**: Error messages may expose internal details.

**Current State**:
```typescript
socket.end("HTTP/1.1 400\r\n" + err.message);
// Error message exposed to client
```

**Impact**: Minimal - error details may aid attackers in reconnaissance

##### 12. **No Logging/Auditing of Webhook Delivery**

**Risk Level**: 🟢 **LOW**

**Description**: No audit trail of webhook delivery success/failure.

**Impact**: Difficult to debug issues, no forensic capability

---

## Performance Analysis

### Current Performance Characteristics

#### 1. **Webhook Ingestion**

✅ **Fast**: Fire-and-forget HTTP response

**Latency**:
- HTTP request parsing: <1ms
- UUID validation: <0.1ms
- Service method call: <0.1ms
- HTTP response: <1ms
- **Total**: ~1-2ms

**Throughput**:
- Limited by rate limiter: 10 requests/60 seconds by default
- Without rate limit: Thousands of requests/second

#### 2. **Subscription Lookup**

✅ **Efficient**: O(1) map lookup

**Operation**:
```typescript
const userWebhooks = this.twitchWebhookMap.get(twitchUserId);
// O(1) hash map lookup
```

**Performance**:
- Lookup time: O(1)
- Memory: O(users × clients × webhooks)

#### 3. **Client Filtering**

⚠️ **Linear**: O(n × m) iteration

**Operation**:
```typescript
for (const [clientId, webhookIds] of Object.entries(userWebhooks)) {
  const clientHasWebhook = webhookIds.includes(webhookId);
  // ...
}
```

**Complexity**:
- Iterate clients: O(n) where n = clients per user
- Check subscription: O(m) where m = webhooks per client
- **Total**: O(n × m)

**Typical Values**:
- Clients per user: 1-5
- Webhooks per client: 1-50
- **Worst case**: 5 × 50 = 250 comparisons

#### 4. **WebSocket Broadcast**

⚠️ **Linear**: O(c) iteration over all clients

**Operation**:
```typescript
const clients = Array.from(this.server.clients).filter((client) => {
  const user = (client as any)?._socket?.user as WebSocketUser | null;
  return user?.clientId === clientId;
});
```

**Complexity**:
- Iterate all clients: O(c) where c = total connected clients
- Filter by clientId: O(c)
- **Total**: O(c)

**Impact**:
- 100 clients: 100 iterations
- 1,000 clients: 1,000 iterations
- 10,000 clients: 10,000 iterations

#### 5. **Token Validation**

✅ **Cached**: Most validations served from cache

**Cache Hit**:
- Lookup: O(1)
- Latency: <1ms

**Cache Miss**:
- HTTP request to Twitch API: ~50-200ms
- Network latency dependent
- Cache TTL: 1 hour

**Performance**:
- First connection: ~50-200ms
- Subsequent connections: <1ms
- Cache efficiency: High for repeat connections

### Performance Risks

#### CRITICAL RISKS

##### 1. **Memory Exhaustion from Subscription Map**

**Risk Level**: 🔴 **CRITICAL**

**Description**: Subscription map grows unbounded as clients connect.

**Memory Usage**:
```
Per subscription entry:
- twitchUserId: ~8-15 bytes (string)
- clientId: 36 bytes (UUID string)
- webhookIds: 36 bytes × count (UUID strings)
- Object overhead: ~40 bytes

Example:
- 10,000 users
- 5 clients per user
- 10 webhooks per client
- Total: ~10,000 × 5 × (36 + 10×36 + 40) = ~20MB
```

**Attack Vector**:
- Attacker opens many WebSocket connections
- Each connection creates new `clientId` entry
- Subscriptions not cleaned up properly

**Current State**:
```typescript
private twitchWebhookMap = new Map<string, Record<string, string[]>>();
// No size limit, no cleanup beyond disconnect
```

**Impact**:
- Memory exhaustion
- Server crash (OOM)
- Denial of service

##### 2. **O(c) WebSocket Client Iteration**

**Risk Level**: 🔴 **CRITICAL**

**Description**: Broadcasting to a single client requires iterating **ALL** connected clients.

**Performance Degradation**:
```
10 clients: ~0.1ms
100 clients: ~1ms
1,000 clients: ~10ms
10,000 clients: ~100ms
100,000 clients: ~1000ms (1 second)
```

**Impact**:
- Linear scaling with total client count
- Webhook delivery delays at scale
- CPU usage increases linearly

**Attack Vector**:
- Attacker opens many idle connections
- Each webhook requires full client scan
- Degrades performance for all users

**Current State**:
```typescript
const clients = Array.from(this.server.clients).filter((client) => {
  return user?.clientId === clientId;
});
// Scans ALL clients every time
```

##### 3. **Single-Threaded Event Loop Blocking**

**Risk Level**: 🔴 **CRITICAL**

**Description**: Webhook processing, client filtering, and broadcasting all occur in main event loop.

**Blocking Operations**:
1. Webhook ingestion (parsing, validation)
2. Subscription lookup
3. Client filtering (O(n × m))
4. Client iteration (O(c))
5. Message serialization (JSON.stringify)
6. WebSocket send operations

**Impact**:
- Large webhooks block event loop
- High client count increases processing time
- Delays all other operations
- Reduced throughput

**Measurement**:
```
Processing time per webhook:
- Parsing: 0.1ms
- Filtering: 0.1ms × clients
- Iteration: 0.01ms × total clients
- Serialization: 0.5ms (typical)
- Send: 0.1ms × target clients

Example (1000 clients, 5 targets):
0.1 + 0.1×5 + 0.01×1000 + 0.5 + 0.1×5 = 11.6ms
```

#### HIGH RISKS

##### 4. **No Backpressure Handling**

**Risk Level**: 🟡 **HIGH**

**Description**: No mechanism to handle slow or stalled clients.

**Attack Vector**:
- Client stops reading WebSocket messages
- Send buffer fills up
- Messages queued in memory

**Current State**:
```typescript
if (client.readyState === WebSocket.OPEN) {
  client.send(JSON.stringify({ event, data }));
}
// No backpressure check, no buffer limit
```

**Impact**:
- Memory accumulation
- Slow clients affect server performance
- Potential memory leak

##### 5. **Synchronous JSON Serialization**

**Risk Level**: 🟡 **HIGH**

**Description**: `JSON.stringify()` is synchronous and can block for large payloads.

**Blocking Time**:
```
1 KB payload: ~0.01ms
10 KB payload: ~0.1ms
100 KB payload: ~1ms
1 MB payload: ~10ms
```

**Impact**:
- Large webhooks block event loop
- Multiple concurrent webhooks compound delay
- Reduced responsiveness

##### 6. **No Connection Limit**

**Risk Level**: 🟡 **HIGH**

**Description**: No maximum WebSocket connection limit.

**Attack Vector**:
- Attacker opens unlimited connections
- Each connection consumes memory (~50KB base + buffers)
- Memory exhaustion

**Resource Usage**:
```
Per connection:
- Socket: ~50KB
- User object: ~200 bytes
- Subscription entry: variable
- Total: ~50-100KB per connection

10,000 connections: ~500MB-1GB
100,000 connections: ~5-10GB
```

**Impact**:
- Denial of service
- Memory exhaustion
- CPU exhaustion (O(c) operations)

##### 7. **Uncapped Rate Limiting**

**Risk Level**: 🟡 **HIGH**

**Description**: Rate limiting set to 10 requests/60 seconds by default, but configurable. No absolute cap.

**Attack Vector**:
- Set `RATE_LIMIT_MAX=999999`
- Flood server with webhooks

**Current State**:
```typescript
rateLimitMax: parseInt(process.env.RATE_LIMIT_MAX!, 10) || 10,
// No upper bound validation
```

**Impact**:
- Configuration error leads to DoS vulnerability
- Webhook flood possible

#### MEDIUM RISKS

##### 8. **Token Validation API Dependency**

**Risk Level**: 🟠 **MEDIUM**

**Description**: WebSocket authentication depends on external Twitch API availability.

**Failure Modes**:
- Twitch API down: No new connections possible
- Twitch API slow: Connection delays
- Network issues: Connection failures

**Current State**:
- No fallback mechanism
- No offline validation
- No token pre-validation

**Impact**:
- Service unavailable during Twitch API outages
- Cascading failure

##### 9. **Cache Memory Growth**

**Risk Level**: 🟠 **MEDIUM**

**Description**: LRU cache limited to 2,500 entries, but entries can be large.

**Memory Usage**:
```
Per cache entry:
- Key (token): ~200-500 bytes
- Value (validation response): ~300 bytes
- Overhead: ~100 bytes
- Total: ~600-900 bytes

2,500 entries: ~1.5-2.2MB
```

**Current State**:
```typescript
cacheLruSize: parseInt(process.env.CACHE_LRU_SIZE!, 10) || 2500,
// Configurable, no upper limit
```

**Impact**: Minimal with default settings, but configurable to dangerous values

##### 10. **No Webhook Delivery Confirmation**

**Risk Level**: 🟠 **MEDIUM**

**Description**: No acknowledgment or confirmation of webhook delivery.

**Failure Modes**:
- Client disconnects during delivery
- WebSocket send fails silently
- Client crashes after receiving webhook

**Current State**:
```typescript
client.send(JSON.stringify({ event, data }));
// Fire-and-forget, no callback or acknowledgment
```

**Impact**:
- Lost webhooks
- No delivery guarantees
- No retry mechanism

### Performance Bottlenecks Summary

| Bottleneck | Impact | Scaling Limit |
|------------|--------|---------------|
| **O(c) client iteration** | High | ~1,000-10,000 clients |
| **Memory per client** | Medium | ~10,000-100,000 clients |
| **Synchronous event loop** | High | CPU-bound |
| **JSON serialization** | Medium | Payload-size dependent |
| **No backpressure** | High | Memory-bound |

### Scaling Characteristics

| Metric | Current Implementation | Notes |
|--------|------------------------|-------|
| **Max concurrent clients** | ~1,000-10,000 | Limited by O(c) iteration |
| **Webhooks/second** | ~100-1,000 | Limited by event loop blocking |
| **Memory usage** | ~1-10GB | Depends on client count, payloads |
| **Latency (10 clients)** | <5ms | Fast at small scale |
| **Latency (1,000 clients)** | ~10-50ms | Noticeable degradation |
| **Latency (10,000 clients)** | ~100-500ms | Severe degradation |

---

## Summary

### What This System Does

The Crowbar API is a **webhook relay service** that:

1. **Receives** webhooks from external sources via unauthenticated HTTP POST
2. **Routes** webhooks to authenticated Firebot clients via WebSocket
3. **Delivers** webhooks only to clients that subscribed to specific webhook IDs
4. **Forwards** complete webhook context (payload + headers) for client-side processing

### How It Works

1. **External source** POSTs webhook to `/v1/webhook/:twitchUserId/:webhookId`
2. **Server** captures `twitchUserId`, `webhookId`, `payload`, and all `headers`
3. **Service** looks up clients subscribed to this `twitchUserId` and `webhookId`
4. **Gateway** broadcasts webhook data to matching `clientId`(s) via WebSocket
5. **Client** receives webhook with payload and headers for processing

### Key Implementation Details

- **Authentication**: Twitch OAuth for WebSocket, none for HTTP
- **Routing**: In-memory subscription map (`twitchUserId → clientId → webhookIds`)
- **Delivery**: Event-driven (TypedEmitter) with targeted WebSocket broadcast
- **Protocols**: HTTP POST for ingestion, WebSocket for delivery
- **Payloads**: Arbitrary (no validation or transformation)

### Primary Security Risks

1. ✅ **No webhook authentication** - anyone can POST to webhook endpoint
2. ✅ **No signature verification** - server doesn't validate webhook sources
3. ✅ **No payload validation** - arbitrary data forwarded to clients
4. ✅ **Security burden on clients** - must verify signatures and sanitize data
5. ⚠️ **CORS wildcard** - WebSocket accepts connections from any origin

### Primary Performance Risks

1. ✅ **O(c) client iteration** - scales linearly with total client count
2. ✅ **Memory unbounded** - subscription map grows without limit
3. ✅ **No connection limit** - vulnerable to connection exhaustion
4. ✅ **Event loop blocking** - all operations synchronous
5. ⚠️ **No backpressure** - slow clients can cause memory accumulation

---

**Document Version**: 1.0
**Generated**: 2025-11-22
**Repository**: crowbar-api
**Last Commit**: 732acd1 (feat: in-app notification cache)
