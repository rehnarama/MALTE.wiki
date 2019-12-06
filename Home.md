# API Specification

Contents:
* [HTTP API](#http-api)
* [WebSocket API](#websocket-api)

## HTTP API

## WebSocket API

We utilise [socket.io](https://socket.io/) as a framework for WebSocket 
communication. Socket.io is event-driven. All custom defined events is 
below

You can listen on events with `socket.on('event/name', (data) => {...})`
and you can emit events with `socket.emit('event/name', data)`. More 
documentation on socket.io can be found in their 
[documentation](https://socket.io/docs/).

