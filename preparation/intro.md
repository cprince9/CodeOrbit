# Three-Minute Project Introduction

## Why

"When developers pair program, teach coding, or conduct technical interviews remotely, they usually rely on screen sharing. But screen sharing is a one-way street: only one person can type, while everyone else just watches and dictates code line by line. It is slow, frustrating, and exhausting. 

I built **CodeOrbit** to make remote coding truly collaborative. I wanted a tool where two or more people could open a browser link, jump into the same code editor, and write and edit code together simultaneously with zero setup friction."

## What

"CodeOrbit is a real-time collaborative web code editor. 

When you open the app, you enter your username on a simple join screen. Once you join, you are taken immediately to a clean, dark-themed code workspace. On the right, you have the full-featured Monaco Editor—the exact same editor engine that powers VS Code—with JavaScript syntax highlighting. On the left, there is an active users panel that displays everyone currently in the room.

Whenever anyone types, deletes, or pastes code, those changes sync instantly across all connected screens without merge conflicts. In its current scope, it serves as a high-performance proof of concept for seamless real-time collaborative editing."

## How

"Architecturally, CodeOrbit consists of a React 19 single-page frontend built with Vite and an Express backend running on Node.js with Socket.IO.

The core technical challenge in collaborative editing is handling concurrent edits. If two people type on the same line at the exact same moment, how do you keep the document from getting corrupted? 

Instead of building complex central-server Operational Transformation algorithms, I chose **Yjs**, a high-performance Conflict-free Replicated Data Type (CRDT) library, paired with `y-monaco` and `y-socket.io`. With CRDTs, text operations converge deterministically on each client. The backend server acts as a lightweight relay without needing to parse or transform the text. 

I also designed a multi-stage Dockerfile that builds the React frontend and packages it directly with the Express server into a single Alpine Linux container. This makes local runs and cloud deployments straightforward, running everything on a single port with zero cross-origin issues."

## What Now

"Right now, CodeOrbit is a working Minimum Viable Product. 

The biggest current limitation is that document state lives strictly in the server's memory, meaning restarting the server resets the code, and all users currently share a single global room. 

My immediate next step is to introduce dynamic room URLs so different groups can work independently, followed by integrating persistent storage like PostgreSQL or LevelDB to save document snapshots. Looking ahead, I plan to add multi-language syntax switching, collaborative remote cursors, and a secure code execution sandbox so users can run their code directly in the browser.

I would love to dive deeper into the CRDT synchronization mechanics, the WebSocket lifecycle, or how I plan to scale the backend."

---

## Thirty-Second Version

"CodeOrbit is a real-time collaborative code editor that lets developers pair program and conduct live interviews in the browser without friction. I built the frontend with React 19, Tailwind CSS, and Microsoft's Monaco Editor, and the backend using Node.js, Express, and Socket.IO. Real-time text sync is powered by Yjs, a CRDT library that guarantees all edits merge smoothly without conflicts or heavy server transforms. Everything is packaged in a clean, multi-stage Docker container for easy deployment. It solves the pain of one-sided screen sharing by making code editing truly multi-player."

---

## Key Points to Remember

1. **The Core Problem:** Screen sharing is one-sided; CodeOrbit makes remote coding interactive and multi-player.
2. **The Tech Stack:** React 19 + Monaco Editor on the frontend; Node.js + Express 5 + Socket.IO on the backend.
3. **The Sync Engine:** Uses Yjs CRDTs and `y-monaco` to guarantee automatic conflict resolution across clients.
4. **The Deployment:** Packaged into a single lightweight container using a multi-stage Docker build.
5. **The Trade-off:** Chose in-memory simplicity for rapid MVP prototyping over persistent database storage.
6. **The Main Limitation:** Currently shares a single room (`"monaco"`) and has no database persistence yet.
7. **The Next Step:** Add dynamic room URLs, persistent storage, and colored collaborative cursors.
