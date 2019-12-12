# API Specification

We utilise [socket.io](https://socket.io/) as a framework for WebSocket 
communication. Socket.io is event-driven. All custom defined events is 
below

You can listen on events with `socket.on('event/name', (data) => {...})`
and you can emit events with `socket.emit('event/name', data)`. More 
information about socket.io can be found in their 
[documentation](https://socket.io/docs/).

The API is organised into use-case on the form `namespace[/sub-namespace]/action`, 
where `sub-namespace` is optional. For example, all buffer related APIs are
under the namespace `buffer` and to open a buffer you would emit `buffer/open`.

