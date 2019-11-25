# User API Specification

Contents:
* [HTTP API](#http-api)
* [WebSocket API](#websocket-api)
  * [user-list](#user-list-not-yet-implemented)

## HTTP API

### GET /oauth/github/auth (internal)

Causes a redirect to the GitHub website for authentication. Should not be used
as an API call but rather visited in the browser.

### GET /oauth/github/callback (internal)

The callback url for GitHub OAuth authentication. Should not be used as an
API call nor visited in the browser directly, only as a result of a redirect
from the GitHub website

### GET /oauth/github/user

An authenticated user, i.e., a user who has completed the log in with GitHub 
process by visiting `/oauth/auth` can fetch their current GitHub user data
by making a `GET` request to this endpoint.

## WebSocket API

### user-list (not yet implemented)
Direction: Server → Client

The server an emit this event to notify a client whenever the list of connected users has changed, e.g. if a user joins or disconnects. The data should look like the following
```ts
{
  "users": [
    "name": string;
    "avatarUrl": string;
  ]
}
```
