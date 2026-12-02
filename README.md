# iotEsp32 – WebSocket communication for IoT devices

Lab work from my IoT course (ISET Bizerte): lightweight WebSocket servers that let browsers and devices such as an ESP32 exchange messages in real time over a local network.

| Folder | What it does | Stack |
| --- | --- | --- |
| [`websocket-server`](./websocket-server) | Standalone WebSocket server on port 8080, plus a browser client that sends and displays messages | Node.js, `ws` |
| [`express-websocket`](./express-websocket) | WebSocket server attached to an Express HTTP server on port 3000 | Node.js, Express, `ws` |

## Run it

```bash
cd websocket-server
npm install
node server.js
```

Then open `client.html` in a browser. Change the IP address in the file to the machine running the server.

## Related work

The course also covered Node-RED flows, MQTT and Raspberry Pi setup, which I later used in my home automation and IoT security projects.
