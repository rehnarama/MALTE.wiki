# File API Specification

Contents:
* [WebSocket API](#websocket-api)
  * [file/tree](#file/tree)
  * [file/tree-refresh](#file/tree-refresh)
  * [file/operation](#file/operation)
## WebSocket API

### file/tree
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

### file/tree-refresh
Direction: Server ← Client

The client can send this request to request a refresh of the file-tree. The 
response, if any, will be send over the `file-tree` event.

No data can be sent with this event.

### file/operation
Direction: Server ← Client

The client can send this request to do an operation in the file system. Data must be sent with this event specifying the operation.

```json
{
    "operation": OP,
    "dir": PATH,
    "name": FILENAME
}
```

where `OP` is one of the following: `mkdir`, `rm`, `touch`, `mv`. all keys are always required, except when specifying the root directory one can ommit the `dir` key.

Examples:

```json
{
    "operation": Operation.touch,
    "name": "hello_world.c"
}
```
Creates `hello_world.c` in the root folder of the workspace. If root directory, one may ommit the `dir` key.

```json
{
    "operation": Operation.mkdir,
    "dir": "/existing_cool_folder/cool_sub_folder",
    "name": "my_new_folder"
}
```
Creates `my_new_folder` in e.g. `/home/ubuntu/workspace/existing_cool_folder/cool_sub_folder`

Note: `Operation` is implemented as an enumerate type, therefore its acutal value will be an integer, but that's not something the developer have to think about as long they use the shared type defined in `malte-common`.