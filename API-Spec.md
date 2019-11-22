# API Specification

Contents:
* [HTTP API](#http-api)
* [WebSocket API](#websocket-api)
  * [pty-data](#pty-data)
  * [resize-pty](#resize-pty)
  * [file-tree](#file-tree)
  * [refresh-file-tree](#refresh-file-tree)
  * [open-buffer](#open-buffer)
  * [join-buffer](#join-buffer)
  * [leave-buffer](#leave-buffer)
  * [buffer-operation](#buffer-operation)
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

We utilise [socket.io](https://socket.io/) as a framework for WebSocket 
communication. Socket.io is event-driven. All custom defined events is 
below

You can listen on events with `socket.on('event-name', (data) => {...})`
and you can emit events with `socket.emit('event-name', data)`. More 
documentation on socket.io can be found in their 
[documentation](https://socket.io/docs/).

### pty-data
Direction: Server ↔ Client

The server emits the `pty-data` event when the output of the terminal 
changes. The data consist of a `string` which is the direct output of the
current user shell. Terminal escape codes may occur.

A client can emit the `pty-data` event to write to the input of the current
user shell. The data type should be `string`. Terminal escape codes may occur.

### resize-pty (not yet implemented)
Direction: Server ← Client

The client can emit this event to request the underlying pty to resize. The
data should container both the number of columns and rows of the pty, e.g.:
```json
{
  "cols": 80,
  "rows": 60
}
```


### file-tree
Direction: Server → Client

Transmits the file tree of the current workspace root as a JSON object.

Up-to-date type definitions of the structure is found here: [packages/malte-common/src/TreeNode.ts](https://github.com/rehnarama/MALTE/blob/master/packages/malte-common/src/TreeNode.ts)
Example structure:
```json
{
  "name": "9w0kM5",
  "path": "/tmp/9w0kM5",
  "type": "directory",
  "children": [
    { "name": "a", "path": "/tmp/9w0kM5/a", "type": "file" },
    { "name": "b", "path": "/tmp/9w0kM5/b", "type": "file" },
    {
      "name": "c",
      "path": "/tmp/9w0kM5/c",
      "type": "directory",
      "children": [
        { "name": "d", "path": "/tmp/9w0kM5/c/d", "type": "file" },
        { "name": "e", "path": "/tmp/9w0kM5/c/e", "type": "file" },
      ]
    }
  ]
}
``` 

### refresh-file-tree
Direction: Server ← Client

The client can send this request to request a refresh of the file-tree. The 
response, if any, will be send over the `file-tree` event.

No data can be sent with this event.

### open-buffer (not yet implemented)
Direction: Server → Client

The server emits this event when a new buffer has been opened, most likely
as a request from a previous `join-buffer` event.

This event contains the initial buffer data which will be a serialized version
of the RGA structure as seen in [packages/rga/src/RGA.ts](https://github.com/rehnarama/MALTE/blob/master/packages/rga/src/RGA.ts).

### join-buffer (not yet implemented)
Direction: Server ← Client

The client can emit this event to request to open a buffer. The data sent
should be the full path of the file to load into the buffer, e.g.:
```json
{
  "path": "/tmp/hello-world.c"
}
```

If the server currently does not hold the buffer in memory, it will be 
loaded 
into memory before being transmitted to the client via the `open-buffer` 
event.

### leave-buffer (not yet implemented)
Direction: Server ← Client

The client can emit this event to request to leave the buffer, i.e.
to not receive any further update about this buffer. The data should contain
the absolute path of the file open inside the buffer that the client
want to close, e.g.:
```json
{
  "path": "/tmp/hello-world.c"
}
```

### buffer-operation (not yet implemented)
Direction: Server ↔ Client

Both the server and the client can transmit this event to notify an update to 
a buffer. The data should contain both the absolut path of the file open
inside the buffer as well as the operation to apply, i.e.:
```ts
{
  "path": string;
  "operation": RGAInsert | RGARemove
}
```
The type definitions for `RGAInsert` and `RGARemove` is found in 
[packages/rga/src/RGAInsert.ts](https://github.com/rehnarama/MALTE/blob/master/packages/rga/src/RGAInsert.ts) 
and [packages/rga/src/RGARemove.ts](https://github.com/rehnarama/MALTE/blob/master/packages/rga/src/RGARemove.ts).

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
