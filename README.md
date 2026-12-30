# GridQuest Live Robot Tracker

A live map of four robots on a 10x10 grid. The server sends new positions every 2 seconds and the page moves the robots right away, with no refresh.

The positions are made up at random by the server. There are no real robots connected.

## Features

- Shows each robot's position and which way it's facing
- Updates live over a WebSocket connection
- Works with several browser tabs open at once
- Stops sending updates to a tab once it's closed

## Technologies

Node.js, Express, WebSockets (`ws`), HTML, CSS, JavaScript

## Project structure

| File | Purpose |
| --- | --- |
| `server.js` | Serves the page, makes up robot positions and sends them out |
| `public/index.html` | Draws the grid and robots, and listens for updates |

## Running it

You need [Node.js](https://nodejs.org).

```
npm install
node server.js
```

Then open http://localhost:3000.

## Example message

Each update is a list of four robots like this one, where `(0, 0)` is the bottom-left corner:

```json
{ "x": 3, "y": 7, "direction": "East", "color": "red" }
```
