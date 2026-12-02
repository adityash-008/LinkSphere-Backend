
# LinkSphere Backend

A REST API and real-time communication backend for LinkSphere, a full-stack networking platform that enables user discovery, connection management, and one-to-one messaging.

[![Live Application](https://img.shields.io/badge/Live-Application-22c55e?style=for-the-badge)](https://linksphere-frontend-by5g.onrender.com/)
[![Frontend](https://img.shields.io/badge/Frontend-Repository-181717?style=for-the-badge&logo=github)](https://github.com/adityash-008/LinkSphere-Frontend)

## Tech Stack

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white)

## Overview

LinkSphere Backend is built using Node.js, Express.js, and MongoDB. It provides RESTful APIs for authentication, profile management, user discovery, connection requests, and chat history.

The backend follows a modular architecture with separate routes, controllers, middleware, database models, and real-time communication utilities.

Socket.IO enables real-time messaging, typing indicators, online presence, and message delivery and read status updates.

## Key Features

### Authentication and Authorization

- JWT-based authentication.
- Password verification using bcrypt.
- Authentication middleware for protected REST API endpoints.
- Socket authentication middleware.
- Connection authorization checks for chat operations.

### User and Connection Management

- User registration and login.
- Profile viewing and editing.
- Password management.
- User discovery feed.
- Connection request management.
- Received and sent request tracking.
- Prevention of self-connection requests.

### Real-Time Communication

- One-to-one messaging using Socket.IO.
- Room-based message broadcasting.
- Persistent message storage in MongoDB.
- Conversation history and chat summaries.
- Typing indicators.
- Online and offline presence tracking.
- Multiple-socket presence management.
- Message delivery tracking.
- Read receipts.
- Client temporary message ID support.

### Database Management

- Mongoose schema validation.
- Compound indexes for query optimization.
- ObjectId references between database models.
- Automatic document timestamps.
- Message length validation.

## System Architecture

```mermaid
flowchart TD
    A[React Frontend] -->|REST API| B[Express Server]
    A <-->|Socket.IO| C[Socket Server]
    B --> D[API Routes]
    D --> E[Authentication Middleware]
    D --> F[Controllers]
    E --> F
    C --> G[Socket Authentication]
    G --> H[Chat Event Handlers]
    G --> I[Online Presence]
    F --> J[Mongoose Models]
    H --> J
    J --> K[(MongoDB)]
```

## REST API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/signup` | Register a new user |
| POST | `/login` | Authenticate a user |
| POST | `/logout` | Log out a user |

### Profile

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/profile/view` | Retrieve user profile |
| PATCH | `/profile/edit` | Update user profile |
| PATCH | `/profile/password` | Change user password |

### Connection Requests

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/request/send/:status/:toUserId` | Send a connection request |
| POST | `/request/review/:status/:requestId` | Review a connection request |

### Users

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/feed` | Retrieve user discovery feed |
| GET | `/connections` | Retrieve user connections |
| GET | `/requests/received` | Retrieve received requests |
| GET | `/requests/sent` | Retrieve sent requests |

### Chat

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/chat/summary` | Retrieve chat summaries |
| GET | `/chat/:targetUserId` | Retrieve conversation messages |

Profile, connection, user, and chat endpoints are protected by authentication middleware.

## Socket.IO Events

### Client-to-Server Events

| Event | Payload | Description |
|-------|---------|-------------|
| `joinChat` | `targetUserId` | Join an authorized conversation room |
| `sendMessage` | `targetUserId`, `text`, `clientTempId` | Send and persist a message |
| `markMessagesSeen` | `targetUserId` | Update message read status |
| `typingStart` | `targetUserId` | Notify that a user is typing |
| `typingStop` | `targetUserId` | Notify that a user stopped typing |

### Server-to-Client Events

| Event | Description |
|-------|-------------|
| `presenceSnapshot` | Initial list of online users |
| `userPresence` | User online or offline status update |
| `messageReceived` | Broadcast a persisted chat message |
| `messagesDelivered` | Message delivery status update |
| `messagesSeen` | Message read status update |
| `typingStarted` | Typing indicator started |
| `typingStopped` | Typing indicator stopped |
| `chatError` | Chat operation error |

Online presence is managed using an in-memory Map that tracks active socket connections per user, allowing multiple tabs to remain connected without incorrectly marking a user offline.

## Database Models

### User

Stores authentication and profile information.

- firstName
- lastName
- email
- password
- age
- gender
- photoURL
- about
- skills
- createdAt
- updatedAt

### ConnectionRequest

Manages relationships and connection requests between users.

- fromUserId
- toUserId
- status
- createdAt
- updatedAt

Supported connection statuses:

- interested
- ignored
- accepted
- rejected

### ChatMessage

Stores persistent conversation messages and message status information.

- participants
- senderId
- receiverId
- text
- deliveredAt
- seenAt
- createdAt
- updatedAt

Each message contains exactly two participants and supports a maximum text length of 2,000 characters.

### Database Relationships

```mermaid
erDiagram
    USER ||--o{ CONNECTION_REQUEST : sends
    USER ||--o{ CONNECTION_REQUEST : receives
    USER ||--o{ CHAT_MESSAGE : sends
    USER ||--o{ CHAT_MESSAGE : receives

    USER {
        ObjectId _id
        string firstName
        string lastName
        string email
        string password
    }

    CONNECTION_REQUEST {
        ObjectId _id
        ObjectId fromUserId
        ObjectId toUserId
        string status
    }

    CHAT_MESSAGE {
        ObjectId _id
        ObjectId senderId
        ObjectId receiverId
        string text
        date deliveredAt
        date seenAt
    }
```

### Database Indexes

| Model | Indexed Fields |
|-------|----------------|
| User | `firstName`, `lastName` |
| ConnectionRequest | `fromUserId`, `toUserId` |
| ChatMessage | `participants`, `createdAt` |
| ChatMessage | `senderId`, `receiverId`, `createdAt` |
| ChatMessage | `receiverId`, `seenAt`, `createdAt` |

## Project Structure

```text
LinkSphere-Backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── auth_controller.js
│   │   ├── chat_controller.js
│   │   ├── profile_controller.js
│   │   ├── request_controller.js
│   │   └── user_controller.js
│   ├── middlewares/
│   │   └── auth.js
│   ├── models/
│   │   ├── chatMessage.js
│   │   ├── connectionRequest.js
│   │   └── user.js
│   ├── routes/
│   │   ├── auth_router.js
│   │   ├── chat_router.js
│   │   ├── profile_router.js
│   │   ├── request_router.js
│   │   └── user_router.js
│   ├── utils/
│   │   ├── chatSocketHandlers.js
│   │   ├── onlinePresence.js
│   │   ├── socket.js
│   │   ├── socketAuth.js
│   │   └── validation.js
│   └── app.js
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Git
- MongoDB instance or MongoDB Atlas cluster

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/adityash-008/LinkSphere-Backend.git
   ```

2. Navigate to the project directory:

   ```bash
   cd LinkSphere-Backend
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a `.env` file in the root directory.

5. Configure the required environment variables.

6. Start the server:

   ```bash
   npm start
   ```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `PORT` | Port on which the server listens |
| `DB_CONNECTION_STRING` | MongoDB connection URI |
| `JWT_KEY` | JWT verification secret |

Never commit database credentials or JWT secrets to version control.

## Deployment

The backend is hosted on Render.

- [Backend Service](https://linksphere-backend-jtc2.onrender.com)
- [Frontend Application](https://linksphere-frontend-by5g.onrender.com/)
- [Frontend Repository](https://github.com/adityash-008/LinkSphere-Frontend)

The hosting service may require additional startup time after periods of inactivity.

## Author

**Aditya Sharma**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)](https://github.com/adityash-008)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-sharma-27135b329/)
