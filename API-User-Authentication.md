# User API Specification (WIP)

Contents:
* [WebSocket API](#websocket-api)
  * [authentication/add](#authentication/add)
  * [authentication/remove](#authentication/remove)
  * [authentication/refresh](#authentication/refresh)

## WebSocket API

### authentication/add
Direction: Server ← Client

### authorized/add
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

The Server emits to all the clients a list of pre-approved users
```ts
{
  "users" : [
      "login": string;
  ]
}
```

### authorized/list/refresh (optional?)

