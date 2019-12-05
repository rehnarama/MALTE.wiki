# File API Specification

Contents:
* [WebSocket API](#websocket-api)
  * [connection/auth](#connectionauth)
  * [connection/auth-fail](#connectionauth-fail)
  * [connection/auth-confirm](#connectionauth-confirm)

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

### connection/auth
Direction: Server ← Client

Client requests to authenticate this WebSocket connection. Data should be of type `string` and should contain the user id that resides in the `userId` cookie after authentication. See [HTTP API](#http-api).


### connection/auth-fail
Direction: Server → Client

The server sends this acknowledgement to the client once the WebSocket connection has failed to be authenticated after a `connection/auth` event.

No data is sent with this event.

### connection/auth-confirm
Direction: Server → Client

The server sends this acknowledgement to the client once the WebSocket connection has successfully been authenticated after a `connection/auth` event.

No data is sent with this event.

### connection/signout
Direction: Client → Server then Server → Client

The server sends request to be signed out. Server responds with informing client that it has now been signed out on the same event.

No data is sent with this event.