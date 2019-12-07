"# Buffer API Specification

Contents:
* [WebSocket API](#websocket-api)
  * [cursor/move](#cursormove)
  * [cursor/list](#cursorlist)

## WebSocket API

### cursor/move
Direction: Server ← Client

Sent from client to the server to notify about a new cursor update. Data should be on the following form:

```typescript
{
  path: string;
  id: RGAIdentifier;
}
```

### cursor/list
Direction: Server → Client

Sent from server to the client to notify about new cursor movements

```typescript
Array<{
  path: string;
  id: RGAIdentifier;
  socketId: string;
  login: string;
}>
```
