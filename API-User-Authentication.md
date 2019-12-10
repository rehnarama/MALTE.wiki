# User API Specification

Contents:
* [WebSocket API](#websocket-api)
  * [authentication/add](#authentication/add)
  * [authentication/remove](#authentication/remove)
  * [authentication/refresh](#authentication/refresh)

## WebSocket API

### authorized/add

Direction: Server ← Client

The Client emits to the server that a user is to be added to the pre-approved list.
```ts
{
  "login": string; 
}
```

### authorized/remove

Direction: Server ← Client

The Client emits to the server that a user is to be removed from the pre-approved list.
```ts
{
  "login": string;
}
```

### authorized/list

Direction: Server → Client

The Server emits a list of pre-approved users to all the clients
```ts
{
  "users" : [
      "login": string;
  ]
}
```

### authorized/refresh

Direction: Server ← Client

The Client requests the pre-approved user list after rendering the UI
The server then answers with an "authorized/list" reply to the requesting socket.