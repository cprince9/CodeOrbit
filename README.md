# 🪐 CodeOrbit

> A fast, lightweight, real-time collaborative code editor powered by **React 19**, **Monaco Editor**, **Yjs (CRDTs)**, **Socket.IO**, and **Node.js**.

[![Node.js](https://img.shields.io/badge/Node.js-20+-68a063?style=flat&logo=node.js)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61dafb?style=flat&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646cff?style=flat&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-v4-38bdf8?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=flat&logo=socket.io)](https://socket.io/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ed?style=flat&logo=docker)](https://www.docker.com/)

---

## 📖 Overview

**CodeOrbit** makes remote coding truly interactive. Instead of one-way screen sharing where only one person types and everyone else watches, CodeOrbit allows multiple developers to write, edit, and review code together in real time directly inside the browser.

Built using **Conflict-free Replicated Data Types (CRDTs)** via **Yjs**, all text changes merge automatically and deterministically across all participants without race conditions or merge conflicts.

---

## ✨ Features

- **⚡ Instant Real-Time Collaboration:** Text edits sync smoothly across all connected browsers with sub-millisecond local typing responsiveness.
- **💻 VS Code Experience:** Integrated with Microsoft's **Monaco Editor**, featuring syntax highlighting, keyboard shortcuts, line numbers, and dark theme (`vs-dark`).
- **👥 Active User Presence:** Live sidebar displaying the usernames of all developers currently connected to the session.
- **🛡️ Conflict-Free Synchronization:** Powered by **Yjs** CRDTs, ensuring reliable convergence without complex server-side operational transforms.
- **🔗 URL-Based Quick Join:** Share sessions effortlessly by passing `?username=YourName` in the URL or entering your name on the join screen.
- **🐳 Multi-Stage Docker Build:** Packaged into a single, compact Alpine Linux container serving both the React frontend and Socket.IO backend on port 3000.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** [React 19](https://react.dev/)
- **Bundler & Build Tool:** [Vite 7](https://vitejs.dev/)
- **Code Editor:** [@monaco-editor/react](https://github.com/suren-atoyan/monaco-react) (Monaco Editor)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Real-Time Client:** [Yjs](https://github.com/yjs/yjs), [`y-monaco`](https://github.com/yjs/y-monaco), and [`y-socket.io`](https://github.com/MaxNoord/y-socket.io)

### Backend
- **Runtime:** [Node.js](https://nodejs.org/) (ES Modules)
- **Web Framework:** [Express 5](https://expressjs.com/)
- **WebSockets:** [Socket.IO](https://socket.io/)
- **CRDT Synchronization Server:** `y-socket.io/dist/server`

### DevOps & Deployment
- **Containerization:** Docker (Multi-stage build on `node:20-alpine`)

---

## 🏛️ Architecture & How It Works

```
┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│         Browser Client A        │           │         Browser Client B        │
│  React 19 + Monaco + Yjs Doc    │           │  React 19 + Monaco + Yjs Doc    │
└────────────────┬────────────────┘           └────────────────┬────────────────┘
                 │                                             │
                 │ WebSocket (CRDT Deltas)                     │ WebSocket (CRDT Deltas)
                 ▼                                             ▼
       ┌─────────────────────────────────────────────────────────────┐
       │                Docker Container (:3000)                     │
       │                                                             │
       │   ┌───────────────────────┐     ┌───────────────────────┐   │
       │   │    Express 5 Server   │     │    Socket.IO Server   │   │
       │   │                       │     │                       │   │
       │   │  • Static React Files │     │  • YSocketIO Relay    │   │
       │   │  • GET /health        │     │  • In-Memory Y.Doc    │   │
       │   └───────────────────────┘     └───────────────────────┘   │
       └─────────────────────────────────────────────────────────────┘
```

1. **Local Instant Edit:** When you type in Monaco, `y-monaco` updates the local Monaco text model immediately so there is zero typing lag.
2. **Binary CRDT Update:** Yjs computes a compact binary delta and transmits it via `y-socket.io` over WebSockets.
3. **Server Relay:** The Node.js backend receives the delta and broadcasts it to peer sockets in room `"monaco"`.
4. **Deterministic Convergence:** Peer clients apply the delta directly to their local `Y.Doc`, updating their Monaco editors seamlessly without disturbing their current cursor position.

---

## 📂 Project Structure

```text
CodeOrbit/
├── Backend/
│   ├── package.json          # Express 5, Socket.IO, y-socket.io dependencies
│   └── server.js             # HTTP server, static file hosting, /health, Socket.IO
├── Frontend/
│   ├── public/               # Static assets & icons
│   ├── src/
│   │   ├── app/
│   │   │   ├── App.css       # Tailwind CSS v4 setup
│   │   │   └── App.jsx       # Monaco mount, Yjs binding, awareness, & UI
│   │   └── main.jsx          # React DOM entry point
│   ├── index.html            # Vite HTML template
│   ├── package.json          # React 19, Monaco, Tailwind, Yjs dependencies
│   └── vite.config.js        # Vite build configuration
├── preparation/              # Complete technical interview & architecture guide
│   ├── overview.md           # Deep-dive system architecture & design analysis
│   ├── Intro.md              # 3-minute & 30-second spoken project pitch
│   └── Q&A.md                # 20 senior-engineer-level interview Q&As
├── dockerfile                # Multi-stage production container build
├── .dockerignore             # Docker build exclusions
└── README.md                 # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v20+ recommended)
- [npm](https://www.npmjs.com/)
- [Docker](https://www.docker.com/) *(optional, for containerized run)*

---

### Option 1: Running Locally (Development Mode)

#### 1. Start the Backend Server
```bash
cd Backend
npm install
npm run dev
```
The backend server will start on `http://localhost:3000`.

#### 2. Start the Frontend Application
In a separate terminal:
```bash
cd Frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

---

### Option 2: Running with Docker (Production Build)

A single multi-stage Docker build bundles the React production assets and serves them together with the backend server on port 3000.

#### 1. Build the Docker Image
```bash
docker build -t codeorbit .
```

#### 2. Run the Container
```bash
docker run -d -p 3000:3000 --name codeorbit-app codeorbit
```

#### 3. Open in Browser
Navigate to `http://localhost:3000`.

To stop the container:
```bash
docker stop codeorbit-app
```

---

## 🩺 Health Check Endpoint

The backend provides a health check endpoint for monitoring:

```bash
curl http://localhost:3000/health
```

**Response:**
```json
{
  "message": "ok",
  "success": true
}
```

---

## 🗺️ Roadmap

- [ ] **Dynamic Multi-Room Support:** Allow users to create custom shareable rooms via `/room/:roomId`.
- [ ] **Document Persistence:** Persist document snapshots to PostgreSQL / S3 so code is saved across server restarts.
- [ ] **Collaborative Cursors:** Display colored remote cursor markers and selections in Monaco using Yjs awareness.
- [ ] **Language Selector:** Add multi-language syntax switching (Python, TypeScript, C++, Go, HTML/CSS).
- [ ] **Code Execution Sandbox:** Run written code safely inside WebAssembly or isolated container runners.
- [ ] **Authentication & Access Control:** GitHub OAuth login with Read-Only vs. Editor permission roles.

---

## 📄 License

This project is licensed under the [ISC License](LICENSE).
