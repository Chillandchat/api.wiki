### Description 
This is the message socket, this socket as the name suggests sends a message by emitting it to the clients and storing it in the database. As I mentioned before, we are NOT using the default websockets, we are using the [socket.io](https://socket.io) library for web sockets. Anyways, this socket excepts a 'message' argument for the message to be sent (This argument contains an object which contains id, user(The sender), content, room(Room of the message).), a 'key' argument for the API key and a 'token' for the response token.

### What is a response token??
A response token is a token to send a request to if an error occurs.

### Example
```js
const io = require("socket.io");

const socket = io("<URL>", {transports: ["websocket"],});

const message = {
    id: "<ID>",
    user: "<SENDER>",
    content: "<CONTENT>",
    room: "<ROOM>"
};

socket.emit(message, "<API_KEY>", "<TOKEN>");
```
