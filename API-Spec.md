# API Specification

## HTTP API

None so far

## WebSocket API

We utilise [socket.io](https://socket.io/) as a framework for WebSocket 
communication. Socket.io is event-driven. All custom defined events is 
below

### file-tree

Transmits the file tree of the current workspace root as a JSON object.

Up-to-date type definitions of the structure is found here: [packages/malte-common/src/TreeNode.ts](https://github.com/rehnarama/MALTE/blob/master/packages/malte-common/src/TreeNode.ts)
Example structure:
```json
{
  name: '9w0kM5',
  path: '/tmp/9w0kM5',
  type: 'directory',
  children: [
    { name: 'a', path: '/tmp/9w0kM5/a', type: 'file' },
    { name: 'b', path: '/tmp/9w0kM5/b', type: 'file' },
    {
      name: 'c',
      path: '/tmp/9w0kM5/c',
      type: 'directory',
      children: [
        { name: 'd', path: '/tmp/9w0kM5/c/d', type: 'file' },
        { name: 'e', path: '/tmp/9w0kM5/c/e', type: 'file' },
      ]
    }
  ]
}
``` 

### pty-data

The backend emits the `pty-data` event when the output of the terminal 
changes. The data consist of a `string` which is the direct output of the
current user shell. Terminal escape codes may occur.

A client can emit the `pty-data` event to write to the input of the current
user shell. The data type should be `string`. Terminal escape codes may occur.
