# Terminal API Specification

Contents:
* [WebSocket API](#websocket-api)
  * [pty/data](#pty/data)
  * [pty/resize](#pty/resize)

## WebSocket API

### pty/data
Direction: Server ↔ Client

The server emits the `pty-data` event when the output of the terminal 
changes. The data consist of a `string` which is the direct output of the
current user shell. Terminal escape codes may occur.

A client can emit the `pty-data` event to write to the input of the current
user shell. The data type should be `string`. Terminal escape codes may occur.

### pty/resize
Direction: Server ← Client

The client can emit this event to request the underlying pty to resize. The
data should container both the number of columns and rows of the pty, e.g.:
```json
{
  "columns": 80,
  "rows": 60
}
```

