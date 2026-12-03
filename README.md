# CollabCode — Real-Time Collaborative Code Editor

A full-stack collaborative coding workspace that allows developers to create projects, invite teammates, write and run code, and collaborate in a shared environment.

CollabCode combines the MERN stack with Socket.io and Monaco Editor to provide a browser-based coding experience with room-based collaboration, project management, code execution, and version history.

---

## Table of Contents

- [Overview](#overview)
- [Application Screenshots](#application-screenshots)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Available Scripts](#available-scripts)
- [Design Decisions](#design-decisions)
- [Future Improvements](#future-improvements)

---

## Overview

Collaborative development often involves sharing code, discussing changes, and switching between separate tools. CollabCode brings these activities into one shared workspace.

Users can create a project or join an existing one using a room code or invitation link. Once inside a project, participants can work in the same code editor, see who is online, communicate through the chat panel, and run code in supported languages.

The application is designed as a startup-style prototype demonstrating full-stack development and real-time application concepts.

## Application Screenshots

### 1. Login

Users can sign in to access their projects and collaborative workspaces.

![CollabCode login page](assets/screenshots/login.png)

### 2. Project Dashboard

The dashboard provides options to create a project, join an existing project using a room code, and open projects already available to the user. Project cards also provide quick access to invitation links and room codes.

![CollabCode project dashboard](assets/screenshots/dashboard.png)

### 3. Collaborative Code Editor

The editor workspace brings together the code editor, language selector, save action, version history, online collaborators, chat, and execution console.

![CollabCode editor workspace](assets/screenshots/editor.png)

### 4. Supported Programming Languages

The editor interface provides language selection for JavaScript, Python, Java, and C++.

![CollabCode language selection](assets/screenshots/language-selection.png)

### 5. Version History

Users can create a version snapshot and restore a previous saved version when needed.

![CollabCode version history](assets/screenshots/version-history.png)

---

## Key Features

| Feature | Description |
|---|---|
| User authentication | Sign-in interface for accessing the application |
| Project management | Create, view, and open coding projects from the dashboard |
| Room-based collaboration | Each project has a dedicated room for collaboration |
| Room code | Join a project using its unique room code |
| Invitation link | Share a project invitation link with collaborators |
| Collaborative editor | Edit code in a browser-based Monaco Editor workspace |
| Real-time synchronization | Share code changes with participants connected to the same room using Socket.io |
| Online presence | View collaborators currently connected to the workspace |
| In-room chat | Communicate with other participants from the editor |
| Manual project saving | Save the current project state explicitly using the Save Project action |
| Version history | Create snapshots and restore an earlier version |
| Code execution | Submit code for execution through the integrated execution service |
| Multi-language support | Work with JavaScript, Python, Java, and C++ |

All participants in a project have equal collaboration privileges; the application does not use separate owner, editor, and viewer roles.

---

## Technology Stack

### Frontend

- **React.js** — Component-based user interface.
- **Vite** — Frontend development and build tooling.
- **Monaco Editor** — Code editor component with language-aware editing features.
- **Socket.io Client** — Real-time communication with the backend.
- **Axios** — HTTP communication with backend APIs.
- **Tailwind CSS / CSS** — Interface styling.

### Backend

- **Node.js** — JavaScript runtime for server-side development.
- **Express.js** — REST API and middleware layer.
- **Socket.io** — Bidirectional, event-based communication for collaborative features.
- **JWT** — Token-based authentication, where configured.
- **bcrypt** — Password hashing, where configured.

### Database and External Services

- **MongoDB** — Persistent storage for application data.
- **Mongoose** — Schema modelling and database interaction.
- **Judge0 API** — Remote code execution service.

> The exact environment variable names and package scripts depend on the implementation in the repository. See the setup section and adapt the examples to the project's actual configuration.

---

## How It Works

### 1. Project creation and joining

A user creates a project from the dashboard. The application associates the project with a room identifier and provides a room code and invitation link. Other users can join through either method.

### 2. Real-time collaboration

The frontend establishes a Socket.io connection with the backend. After joining a project room, code-change events can be distributed to other connected participants in that room.

Room-based broadcasting keeps collaboration events scoped to the relevant project rather than sending them to every connected user.

### 3. Manual persistence

Live collaboration and database persistence are treated as separate concerns:

- Code changes are synchronized with connected collaborators in real time.
- The current project state is persisted when a participant explicitly selects **Save Project**.
- The application does not rely on an automatic save after every keystroke.

### 4. Version history

A version snapshot stores a point-in-time copy of the project code. Users can view available snapshots and restore a previous version when required.

### 5. Code execution

The code execution flow sends the selected language, source code, and optional standard input to the backend. The backend communicates with the configured Judge0 service and returns the execution result to the frontend.

---

## Project Structure

The repository is organized into separate frontend and backend applications. A typical structure is shown below; folder names may vary slightly in the implementation.

```text
CollabCode/
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── context/
│       ├── services/
│       └── ...
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── sockets/
│   ├── utils/
│   └── server.js
│
└── README.md
```

---

## Getting Started

Follow these steps to run the application locally.

### Prerequisites

- Node.js and npm
- MongoDB database (local MongoDB or MongoDB Atlas)
- Judge0 API access, if code execution is enabled in your configuration
- Git

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

### 2. Install backend dependencies

```bash
cd server
npm install
```

### 3. Configure backend environment variables

Create a `.env` file inside the `server` directory and add the variables required by your backend configuration. Refer to [Environment Configuration](#environment-configuration).

### 4. Start the backend

Use the development script defined in `server/package.json`. For example:

```bash
npm run dev
```

### 5. Install frontend dependencies

Open a second terminal:

```bash
cd client
npm install
```

### 6. Start the frontend

Use the development script defined in `client/package.json`. For a standard Vite setup:

```bash
npm run dev
```

Open the local URL printed by Vite in your browser.

---

## Environment Configuration

Do not commit credentials or secret keys to Git. Add `.env` to `.gitignore`.

The following are illustrative variable names. Keep only the names actually read by your application code.

### Backend (`server/.env`)

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173

# Add the Judge0 configuration used by your implementation.
JUDGE0_API_URL=your_judge0_api_url
JUDGE0_API_KEY=your_judge0_api_key
```

If your implementation uses different names or an additional Judge0 provider configuration, use those exact names instead.

### Frontend (`client/.env`)

For Vite, frontend environment variables exposed to browser code must use the `VITE_` prefix. For example:

```env
VITE_API_URL=http://localhost:5000
```

Use the variable name expected by your frontend code.

---

## Available Scripts

The exact scripts are defined in each application's `package.json`.

Common examples:

| Directory | Command | Purpose |
|---|---|---|
| `server` | `npm run dev` | Start the backend in development mode |
| `server` | `npm start` | Start the backend in production mode, if configured |
| `client` | `npm run dev` | Start the Vite development server |
| `client` | `npm run build` | Build the frontend for production |
| `client` | `npm run preview` | Preview the production build locally |

---

## Design Decisions

### Socket.io for real-time communication

Traditional request-response APIs are suitable for operations such as creating projects and loading saved data. Collaborative editing requires updates to be distributed continuously to connected users. Socket.io provides event-based, bidirectional communication and room-based broadcasting for this purpose.

### Project rooms for isolation

Each project maps to a dedicated collaboration room. Events are broadcast within that room so users working on one project do not receive another project's collaboration updates.

### Manual save instead of saving every keystroke

Real-time synchronization does not require writing every editor change to the database. CollabCode keeps the live collaboration flow separate from explicit project persistence. This avoids unnecessary database writes and gives users control over when the current state is saved.

### Separate version snapshots

Version snapshots are conceptually different from the current saved project state. Keeping them as separate records makes it possible to browse and restore earlier project states without replacing the current project document with an ever-growing history array.

---

## Future Improvements

Potential improvements for a production-oriented version include:

- More robust concurrent-edit conflict resolution using Operational Transformation (OT) or CRDTs.
- Improved reconnection and recovery when a participant loses network connectivity.
- Stronger validation and rate limiting for collaboration and execution events.
- More detailed version metadata, including author and version descriptions.
- Automated testing for API endpoints and real-time collaboration flows.
- Production deployment with monitoring and centralized logging.

---

## Project Status

**CollabCode is a full-stack collaborative coding prototype.** The screenshots above show the application running locally. Deployment URLs, repository links, and any additional implementation details can be added once they are available.

---

## Author

**Abhi Tyagi**

- GitHub: [Add your GitHub profile]([https://github.com/](https://github.com/AbhiTyagi17))
- LinkedIn: [Add your LinkedIn profile](https://www.linkedin.com/in/abhi-tyagi-522324214/)

---

*Built to explore full-stack development, real-time communication, and collaborative application architecture.*
