# Getting Started With SubstrateMC

This guide will implement a simple panel using SubstraceMC. And JavaScript but you can use any other language you want.

## Installation

Before we can start building our first panel with SubstraceMC, we need to install it. There are two main ways to install SubstraceMC:

1. Building from source
2. Using the pre-built binary

### Building from source

You can easily build SubstraceMC from source by installing the Rust toolchain and cloning the repository. Follow these steps:

1. Install Rust from the official website
2. Clone the SubstraceMC repository using Git `git clone https://github.com/benjamin-l-Renz/SubstrateMC.git`
3. Navigate to the cloned repository directory `cd SubstrateMC`
4. Build the project using Cargo `cargo build --release`

### Using the pre-built binary

If you prefer not to build SubstraceMC from source, you can download the pre-built binary from the github release page.

> Currently, the pre-built binary is not available. Please build SubstraceMC from source.

## Creating A Minecraft Server

Using SubstrateMC and JavaScript we can easily create a minecraft server locally.
First we want to fetch from `/api/create_server`.

```js

// Get the server index as msg-pack and create a server
const response = await fetch("http://localhost:8080/api/create_server", {
  method: "POST",

  headers: {
    "Content-Type": "application/json",
  },

  body: JSON.stringify({
    name: "test",
    minecraft_version: "1.21.1",
    loader: "vanilla",
    forced_java_version: "21",
    agree_eula: true,
  }),
});

```

Now we just need to run the SubstrateMC server and the script.
> Note: Make sure to have the SubstrateMC server running before executing the script.

Then this should create a simple minecraft server in the server directory.
If the server creation fails please check if the server config files are in place.

## Running A Minecraft Server

In order to run a minecraft server we need to encode the server index so we can use it to run the server.

```bash
npm install @msgpack/msgpack
```

```js
import { decode } from "@msgpack/msgpack";

// fetching server logic ...
const response = ...;

const buffer = await response.arrayBuffer();

// Decode the buffer to get the server index
const value = decode(new Uint8Array(buffer));

// Print the type of the value: should be a number
console.log(typeof value);

// Open a websocket connection to the SubstrateMC server and start the server by sending the index of the server.
const socket = new WebSocket("ws://localhost:8080/api/ws");

socket.addEventListener("open", () => {
  console.log("Connected");

  socket.send(
    JSON.stringify({
      action: "start_server",
      server_id: value,
    }),
  );
});
```

This will open a websocket connection to the SubstrateMC server and start the server by sending the index of the server.
Currently we are sending a JSON payload this could also be a msgpack payload. With that you should be able to connect to the server with a minecraft client if you are in the same network as the server.

> Note: At the moment you need to implement the server start logic manually but there will be a JS mini library that will handle this for you in the future.

If we want to stop a server in around three minutes we can do that like this:

```js
// Schedule stopping the server in 3 minutes
setTimeout(() => {
  console.log("Stopping server after 3 minutes...");
  socket.send(JSON.stringify({
    action: "stop_server",
    server_id: serverId,
  }));
}, 3 * 60 * 1000);
```