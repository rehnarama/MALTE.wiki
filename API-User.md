# User API Specification

Contents:
* [HTTP API](#http-api)
* [WebSocket API](#websocket-api)
  * [user-list](#user-list-not-yet-implemented)


## WebSocket API

### user/list(not yet implemented)
Direction: Server → Client

The server an emit this event to notify a client whenever the list of connected users has changed, e.g. if a user joins or disconnects. The data should look like the following
```ts
{
  "users": [
    "name": string;
    "avatarUrl": string;
    "id": number; // Usually GitHub user id
  ]
}
```
