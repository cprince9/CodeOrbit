# Project Overview: CodeOrbit

CodeOrbit is a web-based, real-time collaborative code editor. It lets multiple people write and edit code together in the same editor window simultaneously, similar to Google Docs or Replit.

* **What it is:** A lightweight collaborative development environment that synchronizes text across users instantly.
* **What problem it solves:** When developers or students want to pair program, conduct a live coding interview, or debug together remotely, sharing screens is passive and clunky. CodeOrbit allows both people to type, edit, and see who else is in the room in real time.
* **Who it is for:** Developers doing pair programming, technical interviewers conducting live coding rounds, and coding tutors working with students.
* **Primary value proposition:** Zero-friction, immediate collaborative editing in the browser with automatic conflict resolution powered by Conflict-free Replicated Data Types (CRDTs).
* **Current stage:** Early-stage Minimum Viable Product (MVP) / proof-of-concept prototype. It demonstrates core real-time text synchronization and user presence, but currently lacks database persistence, multiple rooms, code execution, and user authentication.

---

## 1. Executive Summary

CodeOrbit is built to test and prove real-time collaborative editing using a modern JavaScript stack. The application consists of a single-page React frontend built with Vite, the Monaco Editor (the same editor engine that powers Visual Studio Code), and an Express/Socket.IO backend running on Node.js.

The core workflow is straightforward: a user enters a username on the landing screen, gets redirected to the main workspace, and connects immediately to the shared editor. Any characters typed, deleted, or pasted into the Monaco editor are synchronized across all connected browsers using Yjs—a state-of-the-art CRDT library—over WebSockets. In addition, an "awareness" protocol tracks who is currently online and displays their names in a sidebar list.

The most critical engineering decision in CodeOrbit is using CRDTs (via Yjs and `y-monaco`) rather than Operational Transformation (OT) or naive WebSocket string broadcasts. This ensures that concurrent edits converge deterministically without complex central server transformation logic. The backend acts primarily as a lightweight relay provider (`y-socket.io`) holding the shared document in memory.

The project's primary strengths are its simplicity, clean synchronization logic, and practical containerization via a multi-stage Docker build that packages both frontend and backend into a single deployable image. Its biggest limitations are that all users share a single hardcoded room (`"monaco"`), document data is stored only in server memory (restarting the server wipes all edits), and there is no user authentication or access control.

---

## 2. Problem Statement

### The Underlying Problem
Remote collaboration on code is frustrating when relying solely on screen shares. In a screen share, only one person can type. The other person has to give verbal instructions like "go to line 42 and change that variable," which is slow and tiring.

### Why It Matters
Modern software development and remote education require tight feedback loops. Live pair programming and technical interviews require both participants to navigate code, test ideas, and write implementations together smoothly.

### How Users Solve This Without CodeOrbit
1. **Screen Sharing (Zoom / Teams / Google Meet):** One person types while others watch. It is completely one-sided.
2. **Git Branching / Commits:** Users write code locally and push commits back and forth. This is asynchronous, requires Git knowledge, and causes merge conflicts.
3. **Heavy Cloud IDEs (CodeSandbox, Replit, VS Code Live Share):** These platforms solve the problem well, but they require user accounts, project setups, extensions, or paid subscriptions.

### Friction Removed by CodeOrbit
CodeOrbit removes the barrier to entry. There are no logins, no extensions to install, and no complex configuration files. A user types a name and is immediately placed into a shared coding session with real-time text sync and active user visibility.

### Assumptions About Users
* Users have a modern web browser that supports WebSockets.
* Users have a stable internet connection.
* Users trust other people in the session, as anyone with the link can edit or erase code.

---

## 3. Target Users and Use Cases

### Verified Users and Use Cases (Supported by Code)
* **Pair Programmers:** Two or more developers writing code together in JavaScript inside the VS Code-like Monaco editor.
* **Interviewers and Candidates:** A technical interviewer observing a candidate write code in real time while tracking who is present in the room.
* **Educators and Students:** A programming instructor demonstrating code snippets while students follow along live on their own screens.

### Inferred Users and Use Cases
* **Rapid Prototyping Groups:** Hackathon teams quickly tossing code snippets back and forth.
* **Remote Code Reviewers:** Quickly pasting a problematic code block into a browser tab to review and annotate it together during a call.

### Admin or Operational Users
* Currently, **no admin or operational roles exist**. Every visitor has equal privileges (full read and write access).

---

## 4. Core User Journey

The primary user workflow follows these steps:

1. **Accessing the Application:** The user navigates to the application URL in their browser.
2. **Username Prompt:** If no `username` is found in the URL query string (`?username=...`), the user sees a clean dark screen with a single text input and a "Join" button.
3. **Joining the Session:** The user submits their username. The frontend appends `?username=<name>` to the browser URL using `window.history.pushState` and updates the React state.
4. **Editor Initialization:** The main workspace mounts. The Monaco Editor initializes in the main viewport with the `vs-dark` theme and JavaScript syntax highlighting.
5. **WebSocket Connection:** The client creates a Yjs document (`Y.Doc`), binds it to the Monaco editor model via `MonacoBinding`, and opens a Socket.IO WebSocket connection to the backend via `SocketIOProvider` for room `"monaco"`.
6. **Presence Awareness:** The client registers its username in the Yjs awareness state. The backend broadcasts this state change to all clients. The left sidebar updates to show all active users.
7. **Collaborative Editing:** When any user types or edits, `y-monaco` captures the changes, encodes them as Yjs CRDT update messages, and sends them through Socket.IO. All other connected browsers receive the update and apply it smoothly without moving the other users' cursor positions.
8. **Disconnection:** When the user closes the tab or navigates away, the `beforeunload` event sets the awareness user state to `null`, and `provider.disconnect()` cleans up the WebSocket connection.

### User Journey Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as "User Browser"
    participant FE as "React Frontend (App.jsx)"
    participant Monaco as "Monaco Editor"
    participant Yjs as "Yjs & y-monaco"
    participant Server as "Node.js / Express Backend"
    participant WS as "Socket.IO (y-socket.io)"

    User->>FE: Open web application
    alt Username missing
        FE-->>User: Display Join Form (Username input)
        User->>FE: Submits username
        FE->>FE: Update URL with ?username=...
    end
    FE->>Monaco: Mount Editor (JavaScript, vs-dark)
    FE->>Yjs: Initialize Y.Doc & Y.Text("monaco")
    FE->>Yjs: Create MonacoBinding(yText, editorModel)
    FE->>WS: Connect SocketIOProvider("/", "monaco")
    WS-->>Server: Establish WebSocket handshake
    FE->>WS: Set Awareness State { username }
    WS-->>FE: Broadcast updated user list
    FE-->>User: Render connected users in sidebar

    Note over User, Monaco: User types code
    User->>Monaco: Types code changes
    Monaco->>Yjs: Emit editor edit event
    Yjs->>WS: Send CRDT binary delta update
    WS->>Server: Relays update to room "monaco"
    Server->>WS: Broadcast delta to peer clients
    WS->>Yjs: Apply peer delta to local Y.Doc
    Yjs->>Monaco: Update Monaco editor text model
```

---

## 5. Feature Breakdown

| Feature | Description | Implementation Components | Status | Constraints & Limitations |
| --- | --- | --- | --- | --- |
| **Monaco Code Editor** | High-performance code editor with syntax highlighting, line numbers, and dark theme | `Frontend/src/app/App.jsx`, `@monaco-editor/react` | **Fully Implemented** | Language is hardcoded to `javascript`; theme is hardcoded to `vs-dark`. |
| **Real-time Sync (CRDT)** | Live multi-user text synchronization using Yjs CRDTs | `yjs`, `y-monaco`, `y-socket.io`, `Backend/server.js` | **Fully Implemented** | Uses a single hardcoded room name (`"monaco"`). |
| **User Presence Awareness** | Displays active connected users in a side panel | `provider.awareness`, `Frontend/src/app/App.jsx` | **Fully Implemented** | Does not display user cursor positions or color-coded selections in the editor; only lists usernames in the sidebar. |
| **URL-based Username State** | Preserves user session and name across reloads via URL query parameter | `Frontend/src/app/App.jsx` (`URLSearchParams`) | **Fully Implemented** | No password verification; anyone can enter any username. |
| **Health Check API** | Simple HTTP endpoint returning service health status | `Backend/server.js` (`GET /health`) | **Fully Implemented** | Only returns static `{ message: "ok", success: true }`; does not verify WebSocket or memory metrics. |
| **Static File Serving** | Express serves the built React bundle from `public/` directory | `Backend/server.js` (`express.static`) | **Fully Implemented** | In production Docker container, Express serves both static files and WebSockets. |
| **Containerized Deployment** | Multi-stage Docker build packaging frontend and backend | `dockerfile` | **Fully Implemented** | Standalone single container without persistent volumes or cluster configuration. |
| **Multi-room Support** | Isolating different users or teams into distinct document rooms | Planned / Not Implemented | **Not Implemented** | Room name is hardcoded to `"monaco"`. |
| **Document Persistence** | Saving documents to disk or database across server restarts | Planned / Not Implemented | **Not Implemented** | All document changes are held strictly in memory; server restart erases document. |
| **Code Execution Engine** | Compiling or running code inside a safe sandbox | Planned / Not Implemented | **Not Implemented** | CodeOrbit is an editor only; it cannot execute or evaluate the written code. |

---

## 6. Technology Stack

| Layer | Technology | Where It Is Used | Why It Fits | Trade-Offs |
| --- | --- | --- | --- | --- |
| **Frontend Framework** | React 19 (`react`, `react-dom`) | `Frontend/src/app/App.jsx`, `Frontend/src/main.jsx` | Industry-standard declarative UI library; handles state, DOM updates, and lifecycle cleanly. | Introduces build-time overhead; React 19 is very recent and requires careful hook management with external mutable stores like Yjs. |
| **Build Tool & Bundler** | Vite 7 | `Frontend/vite.config.js`, `Frontend/package.json` | Extremely fast local development server with Hot Module Replacement (HMR) and optimized Rollup production builds. | Build configuration must be kept aligned with client-side Node polyfills if needed by older libraries. |
| **Styling** | Tailwind CSS v4 | `Frontend/src/app/App.css`, `Frontend/vite.config.js` | Utility-first CSS framework allowing rapid layout and styling directly in JSX without separate stylesheets. | Tailwind classes can clutter JSX; Tailwind v4 uses a new compiler architecture. |
| **Code Editor** | Monaco Editor (`@monaco-editor/react`) | `Frontend/src/app/App.jsx` | The core engine behind VS Code. Provides top-tier code editing features, line numbers, shortcuts, and syntax styling. | Relatively large bundle size; requires browser resources for background web workers. |
| **CRDT Core** | Yjs (`yjs`) | `Frontend/src/app/App.jsx`, `Backend/server.js` | High-performance CRDT library for collaborative text. Guarantees eventual consistency without conflicts. | Requires binary encoding knowledge if debugging low-level network packets; CRDT metadata adds memory overhead over raw strings. |
| **Editor CRDT Binding** | `y-monaco` | `Frontend/src/app/App.jsx` | Directly connects Yjs's `Y.Text` data structure to Monaco's text model. | Minimalist library; cursor/selection awareness requires extra manual configuration which is not yet enabled. |
| **Real-time Networking** | Socket.IO & `y-socket.io` | `Frontend/src/app/App.jsx`, `Backend/server.js` | WebSockets with fallback support; `y-socket.io` provides an off-the-shelf room and awareness synchronization server for Yjs. | Heavier than raw WebSockets (`ws`); `y-socket.io` binds clients directly to in-memory room instances. |
| **Backend Server** | Node.js (v20) & Express 5 | `Backend/server.js`, `Backend/package.json` | Lightweight, fast event-driven I/O. Express 5 provides modern routing and static asset serving with native promise handling. | Single-threaded event loop can become blocked if heavy compute operations are introduced; Express is used mostly as a wrapper for Socket.IO. |
| **Containerization** | Docker (Alpine Linux) | `dockerfile` | Multi-stage build compiles React assets and copies them into the Express app; creates a compact, reproducible single container. | Single-container design couples frontend serving with the WebSocket backend, preventing independent autoscaling. |

---

## 7. High-Level Architecture

The architecture follows a client-server topology where the backend acts as a central communication hub and synchronization relay.

### Architecture Diagram

```mermaid
flowchart TD
    subgraph Clients["Browser Clients"]
        ClientA["User A Browser<br/>(React 19 + Monaco + Yjs)"]
        ClientB["User B Browser<br/>(React 19 + Monaco + Yjs)"]
    end

    subgraph Container["Docker Container (:3000)"]
        subgraph Express["Express 5 HTTP Server"]
            Static["Static File Server<br/>(/app/public)"]
            Health["GET /health<br/>Endpoint"]
        end

        subgraph SIO["Socket.IO Server"]
            YServer["YSocketIO Server Instance<br/>(y-socket.io/dist/server)"]
            InMem["In-Memory Y.Doc & Awareness<br/>(Room: 'monaco')"]
        end
    end

    ClientA <-->|"WebSocket Sync (CRDT Deltas)"| SIO
    ClientB <-->|"WebSocket Sync (CRDT Deltas)"| SIO
    ClientA -->|"HTTP GET / (HTML, JS, CSS)"| Static
    ClientB -->|"HTTP GET / (HTML, JS, CSS)"| Static
    Monitoring["Health Monitor / ALB"] -->|"HTTP GET /health"| Health
    YServer --- InMem
```

### Component Responsibilities
1. **Frontend Client (`Frontend/src/app/App.jsx`):**
   * Manages UI state: username prompt versus main editor view.
   * Instantiates the local Yjs document (`ydoc`) and shared text (`yText`).
   * Mounts the Monaco Editor and binds it to `yText` via `MonacoBinding`.
   * Manages WebSocket connection to the backend and tracks active users using the awareness protocol.
2. **Backend Server (`Backend/server.js`):**
   * Express HTTP server serves production static files from the `public/` directory.
   * Provides a `/health` endpoint for readiness/liveness checks.
   * Manages the Socket.IO server with CORS enabled for all origins (`*`).
   * Initializes `YSocketIO` which handles room routing and relays CRDT binary messages between clients.
3. **In-Memory Store:**
   * The backend keeps the active Yjs document for room `"monaco"` in Node.js process RAM. There is currently no persistent database or disk write.

---

## 8. Module and Folder Map

| Path | Responsibility | Important Notes |
| --- | --- | --- |
| `/Backend` | Server-side code and configuration | Standalone Node.js package running Express and Socket.IO. |
| `/Backend/package.json` | Backend dependencies and run scripts | Defines Express 5, Socket.IO 4, and `y-socket.io` dependencies. Uses ES module syntax (`"type": "module"`). |
| `/Backend/server.js` | Application entry point and server setup | Sets up HTTP server, static file serving, `/health` route, Socket.IO, and `YSocketIO` provider on port 3000. |
| `/Frontend` | Client-side React application | Standalone Vite project configured with Tailwind CSS and Monaco editor. |
| `/Frontend/package.json` | Frontend dependencies and scripts | Declares React 19, Monaco Editor, Tailwind CSS v4, Yjs, and `y-monaco`. |
| `/Frontend/vite.config.js` | Vite build tool configuration | Integrates `@vitejs/plugin-react` and `@tailwindcss/vite`. |
| `/Frontend/index.html` | HTML template | Mounts the React application root (`#root`) and loads `/src/main.jsx`. |
| `/Frontend/src/main.jsx` | React DOM entry point | Wraps `<App />` in React's `<StrictMode>` and mounts to `#root`. |
| `/Frontend/src/app/App.jsx` | Core UI, state, and collaboration logic | Houses the entire application logic: username modal, Monaco mounting, Yjs binding, Socket.IO awareness lifecycle, and sidebar rendering. |
| `/Frontend/src/app/App.css` | Global styling | Contains `@import "tailwindcss";` for Tailwind CSS v4 styles. |
| `/dockerfile` | Container packaging specification | Two-stage build: builds React frontend in `node:20-alpine`, then copies artifacts to Express backend `public/` folder. |
| `/.dockerignore` | Docker build exclusions | Prevents copying `.env` and `node_modules` into container build context. |
| `/.gitignore` | Version control exclusions | Prevents committing local environment files and dependencies. |

---

## 9. Data Model and State Lifecycle

Because CodeOrbit is an MVP that uses CRDTs rather than a traditional relational database, the data model consists of in-memory data structures managed by Yjs.

### Core Data Entities

```mermaid
erDiagram
    YDOC ||--|| YTEXT : contains
    YDOC ||--|{ AWARENESS_STATE : tracks
    AWARENESS_STATE ||--|| USER : encapsulates

    YDOC {
        string clientID "Unique client identifier"
        map share "Map of shared CRDT types"
    }

    YTEXT {
        string name "monaco"
        Item content "Doubly-linked list of CRDT characters"
    }

    AWARENESS_STATE {
        int clientID "Yjs awareness client ID"
        int clock "State update sequence counter"
        json user "Metadata payload"
    }

    USER {
        string username "Name submitted in join form"
    }
```

### Entity Details
1. **`Y.Doc` (CRDT Document):** The top-level container for all shared state. It holds internal item structs, logical timestamps, and transaction histories.
2. **`Y.Text` (`"monaco"`):** A collaborative text structure represented internally by Yjs as a doubly-linked list of character chunks. Each chunk contains a unique ID (client ID + incrementing counter) and tombstone markers for deletions.
3. **Awareness State:** An ephemeral, non-persisted state object. Unlike document text, awareness data is not saved forever; it expires when a client disconnects.
4. **User Object:** Contained within awareness state: `{ user: { username: string } }`.

### State Lifecycle
* **Creation:** When the first client connects to room `"monaco"`, `YSocketIO` instantiates the room document in memory.
* **Update:** As users type, operations (insert, delete) are appended as CRDT deltas. Yjs guarantees that concurrent edits converge to the exact same text across all clients without conflicts.
* **Deletion / Cleanup:** When all users disconnect, the document stays in Node.js memory until the server process restarts. Upon server restart, all document state resets to empty.

---

## 10. API and Interface Design

CodeOrbit uses a minimal API surface consisting of one HTTP endpoint and a WebSocket communication protocol.

### HTTP Endpoints

| Method | Endpoint | Auth | Purpose | Response Format |
| --- | --- | --- | --- | --- |
| `GET` | `/health` | None | Basic health check for monitoring and container orchestration | `200 OK` JSON: `{ "message": "ok", "success": true }` |
| `GET` | `/*` | None | Static file serving for React frontend assets (HTML, JS, CSS, SVG) | Static files from `/public` |

### WebSocket Interface (Socket.IO + `y-socket.io`)
* **Transport:** WebSockets (with HTTP long-polling fallback handled by Socket.IO).
* **Namespace / Channel:** Default namespace (`/`).
* **Room identifier:** Hardcoded to `"monaco"`.
* **Payloads:**
  * **Document Sync:** Compact binary payloads (Uint8Array) encoded by Yjs containing state vectors and update deltas.
  * **Awareness Protocol:** JSON-like state messages synchronizing active user presence and cursor data across connected clients.

---

## 11. Authentication and Authorization

### Current State
* **Identity:** There is **no authentication**. Identity is self-declared. The user simply types any string into an input box or passes `?username=Alice` in the URL.
* **Session Management:** None. The username is held in local React component state and reflected in the browser's URL query string.
* **Permissions / Roles:** All users have equal, unrestricted access. Anyone who connects can read, write, or delete the entire code buffer.
* **Security Limitations:**
  * No password or token verification. Anyone can impersonate another user simply by entering their name.
  * No access control on the WebSocket room. Anyone with network access to the server can connect and modify the document.
  * No protection against malicious users wiping the editor contents.

---

## 12. Important Engineering Decisions

### Decision 1: Using CRDTs (Yjs) instead of Operational Transformation (OT)
* **Evidence:** `Frontend/src/app/App.jsx` imports `yjs` and `y-monaco`.
* **Likely Reason:** Operational Transformation requires a smart, stateful central server to transform concurrent operations. CRDTs allow mathematically guaranteed convergence on the client side, keeping the server implementation extremely simple.
* **Benefit:** The backend does not need complex text transformation algorithms. Network latency does not block local typing.
* **Cost:** CRDT documents carry metadata overhead (tombstones and IDs) that consumes more memory than raw strings.
* **Alternative:** Operational Transformation (e.g., ShareDB, Google Docs algorithm) or simple WebSocket message broadcasting.
* **When to Reconsider:** If document history becomes massive and memory constraints on low-end client devices become a critical issue.

### Decision 2: Using Monaco Editor instead of CodeMirror or a plain textarea
* **Evidence:** `Frontend/package.json` includes `@monaco-editor/react` and `y-monaco`.
* **Likely Reason:** Monaco provides an authentic VS Code experience (syntax highlighting, auto-indentation, keyboard shortcuts, dark theme) out of the box.
* **Benefit:** Familiar, professional developer experience that users immediately recognize.
* **Cost:** Heavy bundle size and higher memory footprint compared to lighter editors like CodeMirror 6 or Ace.
* **Alternative:** CodeMirror 6 (which is lighter, modular, and has excellent Yjs bindings).
* **When to Reconsider:** If fast loading on slow mobile networks or lightweight embedded use cases become the top priority.

### Decision 3: Multi-stage Docker Build packaging Frontend and Backend together
* **Evidence:** `dockerfile` uses `FROM node:20-alpine as frontend-builder`, builds the frontend, and copies `/app/dist` to `/app/public` in the backend stage.
* **Likely Reason:** Simplifies local testing and deployment by providing a single runnable container on port 3000 without requiring separate hosting for the frontend.
* **Benefit:** One command (`docker run -p 3000:3000 codeorbit`) runs the entire application. Zero CORS issues in production because both static assets and WebSockets share the same host and port.
* **Cost:** Prevents independent scaling of frontend static assets (e.g., via CDN) and backend WebSocket servers.
* **Alternative:** Hosting the React frontend on a CDN (Vercel, Cloudflare Pages, S3/CloudFront) and running the backend separately on an EC2 instance or container cluster.
* **When to Reconsider:** When traffic grows and static asset delivery should be offloaded to an edge CDN to reduce server CPU and bandwidth.

### Decision 4: In-Memory Document Storage without a Database
* **Evidence:** `Backend/server.js` initializes `YSocketIO` with no persistence adapter (e.g., `y-leveldb` or Redis).
* **Likely Reason:** Maximizes prototyping speed and avoids external database dependencies during early development.
* **Benefit:** Zero database setup, zero connection pooling issues, and lightning-fast in-memory reads and writes.
* **Cost:** Total data loss upon server restart or crash.
* **Alternative:** Storing document updates or snapshots in MongoDB, PostgreSQL, Redis, or S3.
* **When to Reconsider:** Immediately for any production use case where users expect their code to be saved between sessions.

### Decision 5: Hardcoded Single Room (`"monaco"`)
* **Evidence:** `Frontend/src/app/App.jsx` lines 48 & 17: `ydoc.getText("monaco")` and `new SocketIOProvider("/", "monaco", ydoc)`.
* **Likely Reason:** Built as a single-room proof-of-concept to validate real-time sync without building complex room creation and routing workflows.
* **Benefit:** Simple code; no routing or room management logic needed.
* **Cost:** All users across the world who open the app are placed into the exact same document.
* **Alternative:** Dynamic room IDs derived from the URL path (e.g., `/room/:roomId`).
* **When to Reconsider:** As the very next feature to support multiple independent pair-programming sessions.

---

## 13. Reliability and Failure Handling

### Current Behavior and Weak Points
* **Network Dropouts:** If a user's network drops, `Socket.IO` attempts reconnection automatically. Once reconnected, Yjs exchanges state vectors and syncs missed edits automatically.
* **Server Crashes:** If the Node.js server crashes, all in-memory code changes are lost permanently. When the server restarts, clients connect to a blank document.
* **Client Disconnections:** When a user closes their tab, the `beforeunload` listener attempts to set the awareness state to `null`. If a browser crashes or loses power abruptly, `Socket.IO`'s heartbeat timeout eventually detects the disconnect and removes the user from the awareness list.
* **Unhandled Exceptions:** There are no global error boundaries in React and no central error-handling middleware in Express.

---

## 14. Performance and Scalability

### Performance Strengths
* **Local Typing Latency:** Edits appear instantly in the local Monaco editor because `y-monaco` applies local edits immediately before sending updates over the network.
* **Efficient Binary Encoding:** Yjs uses an efficient binary format (lib0 encoding) to transfer deltas, minimizing WebSocket bandwidth consumption compared to JSON strings.

### Scalability Bottlenecks
* **Single Node.js Process:** Because documents live in Node.js process memory, the system cannot scale horizontally across multiple servers without a pub/sub layer (like Redis) or sticky sessions.
* **Memory Growth:** In Yjs, deletions leave tombstones so that concurrent edits can still resolve correctly. For very long editing sessions with millions of keystrokes, the in-memory document size will steadily increase unless garbage collection or compaction is performed.
* **Broadcast Fan-out:** Every keystroke generates an update that is broadcast to every user in the room. For 50+ users typing in the same room, WebSocket message volume scales quadratically ($O(N^2)$), which will saturate the single-threaded Node.js event loop.

---

## 15. Security and Privacy Review

### Observed Vulnerabilities and Gaps
1. **Permissive CORS Configuration:** `Backend/server.js` sets `cors: { origin: "*", methods: ["GET", "POST"] }`. This permits any web domain to open WebSocket connections to the server.
2. **Lack of Input Sanitization:** Usernames submitted via the join form or URL query are rendered directly into the DOM. While React escapes strings by default preventing simple XSS, there is no validation on username length or allowed characters.
3. **No Authentication or Authorization:** Anyone who accesses the service can overwrite or delete all code in the shared document.
4. **Denial of Service Risk:** A malicious script could connect to the Socket.IO server and flood it with millions of CRDT updates, crashing the server process through memory exhaustion.
5. **No Rate Limiting:** The Express server does not implement rate limiting on the `/health` endpoint or WebSocket connections.

---

## 16. Testing and Quality Strategy

### Current Status
* **Existing Tests:** None. `Backend/package.json` contains `"test": "echo \"Error: no test specified\" && exit 1"`. There are no unit, integration, or end-to-end test files anywhere in the repository.
* **Linting:** ESLint is configured in the frontend (`Frontend/eslint.config.js`), covering basic React hooks and refresh rules.

### Recommended Testing Pyramid
1. **Unit Tests (Vitest / Jest):**
   * Test username parsing and URL query parameter handling.
   * Test Yjs document initialization and awareness state filtering.
2. **Integration Tests (Supertest / Socket.io-client):**
   * Verify the `/health` HTTP endpoint returns 200 OK.
   * Simulate two Socket.IO clients connecting to the backend and verify that CRDT updates sent by client A are relayed to client B.
3. **End-to-End (E2E) Tests (Playwright):**
   * Launch two headless browser instances simultaneously.
   * Type in browser 1 and assert that the text appears in browser 2 within 200ms.
   * Verify that the active user list updates when a user joins or closes the window.

---

## 17. Deployment and Operations

### Local Development
* **Backend:** Runs with `npm run dev` (starts `nodemon server.js` on port 3000).
* **Frontend:** Runs with `npm run dev` (starts Vite dev server on port 5173).
* *Note:* During local development, the frontend connects to `/` for Socket.IO, which requires either running behind a proxy or updating the backend URL in `Frontend/src/app/App.jsx`.

### Production Deployment
* **Container:** Packaged using `dockerfile`.
* **Build Command:** `docker build -t codeorbit .`
* **Run Command:** `docker run -d -p 3000:3000 codeorbit`
* **Infrastructure References:** The repository includes `docker.pdf` and `aws-setup.pdf`, which guide installing Docker and configuring AWS CLI credentials on Windows, strongly suggesting that deployment to AWS (such as an EC2 instance running Docker) is intended.
* **Missing Operational Tooling:** No CI/CD pipelines (GitHub Actions), no structured logging framework (only raw `console.log`), and no monitoring or metrics collection (Prometheus / Datadog).

---

## 18. Current Strengths

1. **Elegant Real-time Synchronization:** Utilizing Yjs and `y-monaco` ensures robust conflict-free collaboration without writing hundreds of lines of complex synchronization algorithms.
2. **Modern Developer Experience:** Uses modern tools: React 19, Vite 7, Tailwind CSS v4, and Monaco Editor.
3. **Clean, Multi-Stage Dockerfile:** The Dockerfile is clean and effective. It builds the static assets in a builder stage and produces a self-contained production image on Alpine Linux.
4. **Lightweight and Fast:** With no heavy backend database queries or deep middleware stacks, the application boots instantly and has minimal overhead.

---

## 19. Current Limitations and Technical Debt

| Priority | Limitation | Impact | Practical Improvement | Acceptable at Current Stage? |
| --- | --- | --- | --- | --- |
| **Critical** | **No Document Persistence** | All code is lost when the server restarts or crashes. | Integrate `y-leveldb`, SQLite, or PostgreSQL to periodically persist document snapshots. | Acceptable for MVP demo; unacceptable for any real use. |
| **Critical** | **Single Global Room** | All users share the same document (`"monaco"`). Two different pairs of people cannot work independently. | Add dynamic room routing using URL parameters (e.g., `/room/:roomId`). | Acceptable for prototype; must be fixed immediately. |
| **High** | **No Authentication / Authorization** | Anyone can join, impersonate any username, and delete code. | Implement JWT-based authentication or GitHub OAuth login. | Acceptable for internal prototype. |
| **High** | **Hardcoded Language (`javascript`)** | Users cannot switch syntax highlighting to Python, TypeScript, HTML, etc. | Add a dropdown selector in the header to change the Monaco language mode dynamically. | Acceptable for early demo. |
| **Medium** | **No Cursor / Selection Sharing** | Users cannot see other users' cursor positions or highlighted text in the editor. | Enhance `y-monaco` binding with awareness-based remote cursor rendering. | Acceptable for MVP; standard in full products. |
| **Low** | **No Automated Tests** | Risk of regressions when updating dependencies or adding features. | Add Vitest for frontend and integration tests for Socket.IO server. | Acceptable for initial proof of concept. |

---

## 20. Production Readiness Gap

To transform CodeOrbit into a secure, production-grade SaaS application, the following items must be addressed:

1. **Data Persistence & Backups:** Add persistent storage (e.g., PostgreSQL or S3) to save room snapshots every few seconds or on disconnection.
2. **Horizontal Scalability:** Introduce a Redis Pub/Sub adapter (`@socket.io/redis-adapter`) to synchronize Socket.IO instances across multiple server nodes behind a load balancer.
3. **Security Hardening:** Implement strict CORS origins, rate limiting on HTTP and WebSocket connections, and user authentication with role-based access (viewer vs. editor).
4. **Observability & Logging:** Replace `console.log` with a structured logger (like Pino or Winston) and track WebSocket connection counts, active rooms, and server memory with Prometheus/Grafana.
5. **CI/CD Pipeline:** Create a GitHub Actions workflow to run linter checks, automated tests, build Docker containers, and deploy to AWS ECS or EKS automatically.

---

## 21. Improvement Roadmap

### Immediate: Next 1–2 Weeks (High-Impact Quick Wins)
* **Dynamic Rooms:** Allow users to create or join distinct rooms via URLs (e.g., `/room/abc-123`).
  * *Complexity:* Low. *Impact:* High.
* **Language Selector:** Add a dropdown to select languages (Python, JavaScript, C++, Go) in Monaco.
  * *Complexity:* Low. *Impact:* Medium.
* **Basic Persistence:** Save document state to a local file or SQLite database on the backend so server restarts do not erase code.
  * *Complexity:* Medium. *Impact:* High.

### Near Term: Next 1–2 Months (Structural Improvements)
* **Collaborative Cursors:** Use Yjs awareness to show colored cursors and usernames directly inside the Monaco editor.
  * *Complexity:* Medium. *Impact:* High.
* **User Authentication:** Add GitHub or Google OAuth login so usernames are verified and projects can be saved to user profiles.
  * *Complexity:* Medium. *Impact:* High.
* **Automated Test Suite:** Write integration tests for the WebSocket synchronization and Playwright E2E tests for multi-user editing.
  * *Complexity:* Medium. *Impact:* High.

### Medium Term: Next 3–6 Months (Scale & Production Maturity)
* **Secure In-Browser Code Execution:** Integrate a sandboxed execution engine (like WebAssembly, Judge0, or Docker-based runner) so users can run the code they write.
  * *Complexity:* High. *Impact:* Very High.
* **Horizontal Clustering:** Deploy multi-node backend with Redis Pub/Sub adapter to support thousands of concurrent rooms.
  * *Complexity:* High. *Impact:* High.
* **Audio / Video Chat:** Add WebRTC peer-to-peer audio/video calling alongside the editor for seamless pair programming.
  * *Complexity:* High. *Impact:* Medium.

---

## 22. Metrics That Should Be Tracked

* **Sync Latency (Time to Converge):** The duration from when User A types a character to when it appears on User B's screen (Target: < 50ms on broadband).
* **WebSocket Connection Drops:** Frequency of unexpected socket disconnections per hour.
* **Active Concurrent Rooms & Users:** Number of simultaneous open rooms and connected clients to monitor server load.
* **Node.js Process Memory Usage:** Monitoring the memory footprint of in-memory Yjs documents to detect memory leaks from document history.
* **HTTP Health Check Response Time:** Response latency of `GET /health` to detect event-loop lag.

---

## 23. Key Project Stories for Interviews

### Story 1: Choosing CRDTs (Yjs) Over Operational Transformation
* **Context:** Designing the real-time synchronization engine for CodeOrbit.
* **Challenge:** Multi-user editing requires resolving concurrent conflicting edits without corrupting text. Traditional OT (like Google Docs) requires complex server-side operational transforms.
* **Decision:** Selected Yjs, a high-performance CRDT library that guarantees eventual consistency locally on the client.
* **Result:** Kept the backend server extremely simple and lightweight while providing deterministic convergence without merge conflicts.
* **Learning:** CRDTs trade off memory (storing metadata and tombstones) in exchange for decentralized, bulletproof conflict resolution.

### Story 2: Packaging the Application via Multi-Stage Docker Build
* **Context:** Preparing the application for deployment to AWS.
* **Challenge:** Managing separate build environments for a modern Vite/React frontend and a Node.js/Express backend creates deployment friction.
* **Decision:** Wrote a multi-stage `dockerfile` where Stage 1 builds the optimized static assets and Stage 2 runs the Node server serving both static files and WebSockets.
* **Result:** Generated a single portable image that runs the entire system with zero external configuration and no cross-origin complications.
* **Follow-up Improvement:** In high-traffic production, separate the frontend onto an S3/CloudFront CDN and run the backend as a container service on ECS.

### Story 3: Managing User Awareness and Cleanup Lifecycle
* **Context:** Displaying who is currently active in the room.
* **Challenge:** Handling dirty disconnects (e.g., closing browser tabs, laptop lid closed) without leaving ghost users in the sidebar.
* **Decision:** Combined Yjs awareness protocol with browser `beforeunload` event listeners and Socket.IO heartbeat timeouts.
* **Result:** Connected users update reactively in real time, and departing users are pruned from the list.
* **Learning:** Browser lifecycle events like `beforeunload` are best-effort; the backend heartbeat timeout must always be the ultimate authority for client disconnection.

---

## 24. Facts, Inferences, and Assumptions

### Verified from the Repository
* Uses React 19, Vite 7, Monaco Editor, Tailwind CSS v4, Express 5, and Socket.IO 4.
* Text sync is powered by `yjs`, `y-monaco`, and `y-socket.io`.
* The room name is hardcoded to `"monaco"`.
* The editor language is hardcoded to `javascript`.
* All document data is stored strictly in memory on the backend.
* Packaging is handled via a multi-stage Docker build.
* There are no automated tests currently in the repository.

### Strongly Inferred
* The application is targeted for deployment on AWS EC2 or container services, as evidenced by `aws-setup.pdf` and `docker.pdf`.
* The project was developed as a rapid prototype or portfolio demonstration of real-time collaborative technologies.

### Assumptions Requiring Confirmation
* *Traffic Scale:* Assumed to be an early-stage prototype with fewer than 10 simultaneous users during testing.
* *Production Target:* Assumed that persistent storage and multi-room routing are the immediate next business priorities for the owner.
