#CreamSocket-Client
CreamSocket-Client is a custom WebSocket client implementation built from scratch using Node.js. It provides functionalities for connecting to WebSocket servers, sending messages and notifications, handling heartbeats, and managing various WebSocket events.

Table of Contents
[Overview](https://github.com/eliassn/creamSocket-client/wiki/_new#overview)
[Installation](https://github.com/eliassn/creamSocket-client/wiki/_new#installation)
[Getting Started](https://github.com/eliassn/creamSocket-client/wiki/_new#getting-started)
[API Reference](https://github.com/eliassn/creamSocket-client/wiki/_new#api-reference)
[Constructor](https://github.com/eliassn/creamSocket-client/wiki/_new#constructor)
[Methods](https://github.com/eliassn/creamSocket-client/wiki/_new#methods)
[Events](https://github.com/eliassn/creamSocket-client/wiki/_new#events)
[Examples](https://github.com/eliassn/creamSocket-client/wiki/_new#examples)
[Basic Client Setup](https://github.com/eliassn/creamSocket-client/wiki/_new#basic-client-setup)
[Handling Notifications](https://github.com/eliassn/creamSocket-client/wiki/_new#handling-notifications)
[Advanced Features](https://github.com/eliassn/creamSocket-client/wiki/_new#advanced-features)
[Heartbeat Mechanism](https://github.com/eliassn/creamSocket-client/wiki/_new#heartbeat-mechanism)
[Troubleshooting](https://github.com/eliassn/creamSocket-client/wiki/_new#troubleshooting)
[Common Issues](https://github.com/eliassn/creamSocket-client/wiki/_new#common-issues)
[Contributing](https://github.com/eliassn/creamSocket-client/wiki/_new#contributing)
[License](https://github.com/eliassn/creamSocket-client/wiki/_new#license)
Overview
CreamSocket-Client enables developers to create WebSocket clients without relying on third-party libraries. It leverages Node.js's built-in net and events modules to manage TCP connections and event-driven interactions, respectively.

Key Features
Event-Driven Architecture: Handle events such as connection open, messages, notifications, and disconnections with ease.
Custom Notifications: Send and receive custom notification frames to facilitate specialized communication.
Heartbeat Mechanism: Maintain active connections using Ping-Pong frames to detect and handle dropped connections.
TypeScript Support: Comes with comprehensive TypeScript declaration files (.d.ts) for type safety and IntelliSense support.
Installation
To integrate CreamSocket-Client into your project, follow these steps:

Install via NPM


Copier le code
```bash
npm install creamsocket-client
```
Import the Client Class


Copier le code
```javascript
import { CreamSocketClient } from 'creamsocket-client';
```
Getting Started
Follow this guide to set up and run a CreamSocketClient.

1. Import the Client Class

Copier le code
```javascript
import { CreamSocketClient } from 'creamsocket-client';
```
2. Initialize the Client

Copier le code
```javascript
const client = new CreamSocketClient({
  host: 'localhost',
  port: 8080,
  path: '/',
  protocols: [], // Optional: Specify WebSocket subprotocols
});
```
3. Set Up Event Listeners

Copier le code
```javascript
client.on('open', () => {
  console.log('Connected to the server.');

  // Send a message to the server
  client.sendMessage('Hello, Server!');

  // Send a notification to the server
  client.sendNotification('Client has joined the chat.');
});

client.on('message', (msg) => {
  console.log('Received message from server:', msg);
});

client.on('notification', (notification) => {
  console.log('Received notification from server:', notification);
});

client.on('close', () => {
  console.log('Disconnected from server.');
});

client.on('error', (err) => {
  console.error('Connection error:', err);
});
```
4. Connect to the Server

Copier le code
```javascript
client.connect();
```
API Reference
Constructor
```javascript
new CreamSocketClient(options: CreamSocketClientOptions)
```
Creates a new instance of the CreamSocketClient.

Parameters:

options (CreamSocketClientOptions): Configuration options for the client.
CreamSocketClientOptions:

host (string): The hostname of the WebSocket server to connect to.
port (number): The port number of the WebSocket server.
path (string, optional): The path of the WebSocket endpoint. Defaults to '/'.
protocols (string | string[], optional): Optional WebSocket subprotocols. Can be a single string or an array of strings.
Example:


Copier le code
```javascript
const client = new CreamSocketClient({
  host: 'localhost',
  port: 8080,
  path: '/',
  protocols: ['chat', 'superchat'],
});
```
Methods
```javascript
connect(): void
```
Initiates a connection to the WebSocket server.

Example:

Copier le code
```javascript
client.connect();
```
disconnect(): void
Disconnects from the WebSocket server gracefully by sending a Close frame and terminating the TCP connection.

Example:

Copier le code
```javascript
client.disconnect();
```
sendMessage(message: string): void
Sends a text message to the server.

Parameters:
message (string): The message to send.
Example:


Copier le code
```javascript
client.sendMessage('Hello, Server!');
```
sendNotification(notification: string): void
Sends a notification to the server.

Parameters:
notification (string): The notification to send.
Example:

Copier le code
```javascript
client.sendNotification('Client has joined the chat.');
```
ping(payload?: string): void
Sends a Ping frame to the server to keep the connection alive.

Parameters:
payload (string, optional): Optional payload for the Ping frame.
Example:

Copier le code
```javascript
client.ping('Are you still there?');
```
pong(payload?: string): void
Sends a Pong frame to the server in response to a Ping.

Parameters:
payload (string, optional): Optional payload for the Pong frame.
Example:

Copier le code
```javascript
client.pong('Pong payload');
```
Events
'open'
Emitted when the connection to the server is successfully established.

Listener Signature:

Copier le code
```javascript
() => void
```
Example:

Copier le code
```javascript
client.on('open', () => {
  console.log('Connection established.');
});
```
'message'
Emitted when a text message is received from the server.

Parameters:
message (string): The received message.
Listener Signature:

Copier le code
```javascript
(message: string) => void
```
Example:

Copier le code
```javascript
client.on('message', (message) => {
  console.log(`Message from server: ${message}`);
});
```
'notification'
Emitted when a notification is received from the server.

Parameters:
notification (string): The received notification.
Listener Signature:

Copier le code
```javascript
(notification: string) => void
```
Example:

Copier le code
```javascript
client.on('notification', (notification) => {
  console.log(`Notification from server: ${notification}`);
});
```
'close'
Emitted when the connection is closed by the server.

Listener Signature:

Copier le code
```javascript
() => void
```
Example:

Copier le code
```javascript
client.on('close', () => {
  console.log('Disconnected from server.');
});
```
'error'
Emitted when an error occurs during the connection.

Parameters:
error (Error): The encountered error.
Listener Signature:

Copier le code
```javascript
(error: Error) => void
```
Example:

Copier le code
```javascript
client.on('error', (error) => {
  console.error('Connection error:', error);
});
```
Examples
Basic Client Setup

Copier le code
```javascript
// client.js

import { CreamSocketClient } from 'creamsocket-client';

const client = new CreamSocketClient({
  host: 'localhost',
  port: 8080,
  path: '/',
  protocols: ['chat'],
});

client.on('open', () => {
  console.log('Connected to server.');

  // Send a message to the server
  client.sendMessage('Hello, Server!');

  // Send a notification to the server
  client.sendNotification('Client has joined the chat.');
});

client.on('message', (msg) => {
  console.log('Received message from server:', msg);
});

client.on('notification', (notification) => {
  console.log('Received notification from server:', notification);
});

client.on('close', () => {
  console.log('Disconnected from server.');
});

client.on('error', (err) => {
  console.error('Connection error:', err);
});

// Connect to the server
client.connect();
```
Running the Client:

Copier le code
```bash
node client.js
```
Handling Notifications
Notifications allow the client to receive important updates or alerts from the server.


Copier le code
```javascript
// client.js

import { CreamSocketClient } from 'creamsocket-client';

const client = new CreamSocketClient({
  host: 'localhost',
  port: 8080,
  path: '/',
});

client.on('open', () => {
  console.log('Connected to server.');

  // Send a notification to the server
  client.sendNotification('Client is ready.');
});

client.on('notification', (notification) => {
  console.log('Received notification from server:', notification);
  
  // Respond with a notification
  client.sendNotification('Acknowledged the notification.');
});

client.connect();
```
Server-Side Handling:

Copier le code
```javascript
// server.js

import { CreamSocketServer } from 'creamsocket-server';

const server = new CreamSocketServer({ port: 8080 });

server.on('listening', () => {
  console.log('Server is listening on port 8080');
});

server.on('connection', (socket) => {
  console.log('Client connected.');

  socket.on('notification', (notification) => {
    console.log('Received notification from client:', notification);
    // Respond with a notification
    server.sendNotification(socket, 'Notification received.');
  });
});

server.start();
```
Expected Output:

Client Console:

```bash
Connected to server.

Received notification from server: Notification received.
```
Server Console:

Copier le code
```bash
Server is listening on port 8080
Client connected.
Received notification from client: Client is ready.
```
Advanced Features
Heartbeat Mechanism
The heartbeat mechanism ensures that the connection between the client and server remains active. It uses Ping-Pong frames to detect and handle dropped connections.

Implementation Details:

Ping Frames: Sent periodically from the client to the server to check if the connection is still alive.
Pong Frames: Sent in response to Ping frames to acknowledge the connection.
Server-Side Handling:

Copier le code
```javascript
// server.js

import { CreamSocketServer } from 'creamsocket-server';

const server = new CreamSocketServer({ port: 8080 });

server.on('listening', () => {
  console.log('Server is listening on port 8080');
});

server.on('connection', (socket) => {
  console.log('Client connected.');

  // Handle incoming Ping frames
  socket.on('ping', (payload) => {
    console.log('Received Ping from client:', payload);
    // Respond with Pong
    server.pong(socket, payload);
  });

  // Handle incoming Pong frames (if implementing client-side heartbeats)
  socket.on('pong', (payload) => {
    console.log('Received Pong from client:', payload);
    // Optionally, reset heartbeat timers
  });
});

server.start();
```
Client-Side Handling:

Copier le code
```javascript
// client.js

import { CreamSocketClient } from 'creamsocket-client';

const client = new CreamSocketClient({
  host: 'localhost',
  port: 8080,
  path: '/',
});

client.on('open', () => {
  console.log('Connected to server.');

  // Start sending heartbeats every 30 seconds
  client.startHeartbeat(30000);
});

client.on('ping', (payload) => {
  console.log('Received Ping from server:', payload);
  // Respond with Pong
  client.pong(payload);
});

client.on('pong', (payload) => {
  console.log('Received Pong from server:', payload);
  // Optionally, reset heartbeat timers
});

client.connect();
```
Notes:

Starting Heartbeat: The client starts sending Ping frames at regular intervals (e.g., every 30 seconds) using the startHeartbeat method.
Handling Ping/Pong: Both server and client should listen for Ping and Pong frames and respond accordingly to maintain the connection.
Troubleshooting
Common Issues
1. Cannot Find Module 'events'
Issue:
When compiling or running TypeScript projects using CreamSocketServer or CreamSocketClient, you might encounter an error:
Cannot find module 'events'.

Solution:

Install Type Definitions for Node.js:

Copier le code
```bash
npm install --save-dev @types/node
```
Update tsconfig.json:

Ensure your tsconfig.json includes the Node.js type definitions.

```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "ESNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "types": ["node"]
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```
2. 'this' is Undefined in Event Callbacks
Issue:
Encountering errors where this is undefined within event callbacks when using CreamSocketClient.

Solution:

Use Arrow Functions:

Arrow functions inherit the this context from their enclosing scope.


Copier le code
```javascript
this.socket.on('data', (data) => this._handleData(data));
```
Bind Context:

Alternatively, bind the method to the class instance.

Copier le code
```javascript
this.socket.on('data', this._handleData.bind(this));
```
3. TypeScript Declaration Mismatch
Issue:
TypeScript reports mismatches between the implementation and the declaration files.

Solution:

Ensure Consistency:

Verify that all methods and events declared in .d.ts files are implemented in .js files with matching signatures.

Rebuild Declaration Files:

If you manually edited .d.ts files, consider automating the generation using TypeScript to prevent inconsistencies.

4. Notifications Not Being Received
Issue:
Notifications sent from the server or client are not being received by the intended recipients.

Solution:

Ensure Matching Opcodes:

Both server and client should agree on the opcodes used for different frame types (e.g., 0x2 for notifications).

Check Event Listeners:

Confirm that event listeners for 'notification' are correctly set up on both ends.

Copier le code
```javascript
// Server
server.on('notification', (socket, notification) => { /* ... */ });

// Client
client.on('notification', (notification) => { /* ... */ });
```
Debug Frame Encoding/Decoding:

Add console logs within _encodeFrame and _decodeFrame methods to verify that frames are correctly processed.

Contributing
Contributions are welcome! To contribute to CreamSocket-Client, please follow these guidelines:

Fork the Repository

Click the "Fork" button at the top-right corner of the repository page to create your own copy.

Clone Your Fork

Copier le code
```bash
git clone https://github.com/eliassn/cream-socket-client.git
```
```bash
cd cream-socket-client
```
Create a New Branch

```bash
git checkout -b feature/your-feature-name
```
Make Changes and Commit

Copier le code
```bash
git commit -m "Add your descriptive commit message"
```
Push to Your Fork

Copier le code
```bash
git push origin feature/your-feature-name
```
Create a Pull Request

Navigate to the original repository and click on "Compare & pull request" to submit your changes for review.

License
This project is licensed under the MIT License.
