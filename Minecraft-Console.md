# Streaming Console Output

In this section we will learn how to get console output from a SubstrateMC server and how to send commands to the server.
Getting the console output from a server.

The output from the server will be a JSON payload containing the console output.

```json
{
  "type": "console_line",
  "line": "Hello world"
}
```

```js
const ws = new WebSocket("ws://localhost:8080/ws");

ws.onopen = () => {
  console.log("connected");

  ws.send(JSON.stringify({
    action: "get_console_output",
    server_id: 1
  }));
};

// Check if the message is a console line
ws.onmessage = (e) => {
  const msg = JSON.parse(e.data);
  if (msg.type === "console_line") {
    console.log(msg.line); // "Hello world"
  }
};

```

this will send a `get_console_output` request to the server and reads the output. This code should theoretically work.
The server will send the history of the console output once if console output is requested after that it will send the output as it is generated.

# Sending Commands

Now that we know how to get console output the next natural step would be to send commands to the server.
For that we also need to send a JSON payload to the server.

```json
{
  "action": "send_command",
  "server_id": 1,
  "command": "say Hello world"
}
```

This payload tells SubstrateMC to execute the command `say Hello world` on the Minecraft server with id 1.
Next we need to send this payload:

```js
const ws = new WebSocket("ws://localhost:8080/ws");

ws.onopen = () => {
  console.log("connected");
  
  ws.send(JSON.stringify({
    action: "send_command",
    server_id: 1,
    command: "say Hello world"
  }));
  
}

```

This will not work on its own before sending commands you should start the server using the knowledge of how to start a server.