# User API Specification (WIP)

Contents:
* [WebSocket API](#websocket-api)

## WebSocket API

### authentication/add
Direction: Server ← Client

### authorized/add
The Client emits to the server that a user is to be added to the pre-approved list.
```ts
{
  "login": string; // GitHub user id
}
```

### authorized/remove

Direction: Server ← Client

The Client emits to the server that a user is to be removed from the pre-approved list.
```ts
{
  "login": string; // GitHub user id
}
```

### authorized/fetch

Direction: Server → Client

The Server emits to all the clients a list of pre-approved users
```ts
{
  "users" : [
      "login": string; // GitHub user id
  ]
}
```

