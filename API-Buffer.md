# Buffer API Specification

Contents:
* [WebSocket API](#websocket-api)
  * [open-buffer](#open-buffer)
  * [join-buffer](#join-buffer)
  * [leave-buffer](#leave-buffer)
  * [buffer-operation](#buffer-operation)

## WebSocket API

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
