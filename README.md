# DevTinder — Developer Networking Platform

DevTinder is a full-stack developer networking application where developers can discover other developers, send connection requests, build a network, and chat in real time. It also includes AI-powered developer buddy profiles that can respond to messages using an LLM through OpenRouter.

## Features

### Authentication and account security
- Sign up, log in, and log out.
- Passwords are hashed with `bcrypt`.
- JWT authentication is stored in an HTTP-only cookie.
- Protected API routes validate the cookie-based session.
- Login and signup endpoints have a basic in-memory rate limiter.

### Developer profiles
- View and edit profile information, including name, age, gender, bio, photo URL, and skills.
- Validate profile fields and restrict updates to an allowlisted set of fields.
- Keep password data out of normal user responses.

### Discover and connect
- Browse a paginated developer feed.
- Send `interested` or `ignored` connection requests.
- Review incoming requests by accepting or rejecting them.
- Create a match when two users express interest in each other.
- Prevent self-requests and duplicate connection requests.

### Real-time chat
- Chat with accepted connections using Socket.IO.
- Authenticate socket connections using the JWT cookie.
- Check that users are connected before allowing them to join a chat room or send a message.
- Persist messages in MongoDB.

### AI developer buddies
- Includes seeded AI developer-buddy profiles, such as a React/Node mentor and a DSA/interview coach.
- AI replies are generated through the OpenRouter Chat Completions API.
- The bot receives its persona prompt and recent conversation history.
- If the LLM request fails, the application returns a fallback response.

## Tech Stack

| Area | Technologies used in this repository |
|---|---|
| Frontend | React 18, Vite, React Router, Tailwind CSS |
| Backend | Node.js, Express 5 |
| Database / ODM | MongoDB, Mongoose |
| Authentication | JWT, HTTP-only cookies, bcrypt |
| Real-time communication | Socket.IO, Socket.IO Client |
| AI integration | OpenRouter API, configurable chat model |
| Validation | Validator |
| Development | Nodemon, npm |

> **Architecture note:** The current repository contains a React frontend and one Express backend application. It does not currently implement Redis, LangChain, LangGraph, a vector database, RAG, or a microservices architecture. The AI buddy feature is a direct LLM chat integration using conversation history and persona prompts; it is not a retrieval-augmented generation pipeline.

## Project Structure

```text
DevTinder/
├── backend/
│   ├── src/
│   │   ├── Middlewares/
│   │   │   ├── auth.js
│   │   │   └── rateLimiter.js
│   │   ├── config/
│   │   │   └── database.js
│   │   ├── models/
│   │   │   ├── chat.js
│   │   │   ├── request.js
│   │   │   └── user.js
│   │   ├── routes/
│   │   │   ├── authrouter.js
│   │   │   ├── chat.js
│   │   │   ├── profile.js
│   │   │   ├── request.js
│   │   │   └── user.js
│   │   ├── utils/
│   │   │   ├── connection.js
│   │   │   ├── constants.js
│   │   │   ├── llm.js
│   │   │   ├── socket.js
│   │   │   └── validation.js
│   │   ├── app.js
│   │   └── seed.js
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── App.jsx
    │   ├── AuthContext.jsx
    │   ├── api.js
    │   └── main.jsx
    ├── .env.example
    └── package.json
```

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A MongoDB database (local MongoDB or MongoDB Atlas)
- An OpenRouter API key for AI buddy responses

### 1. Clone the repository

```bash
git clone https://github.com/Mayank8016/DevTinder.git
cd DevTinder
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create `backend/.env` using `.env.example` as a reference:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_jwt_secret
CLIENT_URL=http://localhost:5173
NODE_ENV=development
LLM_API_KEY=your_openrouter_api_key
LLM_MODEL=your_openrouter_model_id
```

Do not commit `.env` or expose API keys in the frontend.

### 3. Start the backend

```bash
npm run dev
```

The backend starts on `http://localhost:3000` by default, after connecting to MongoDB.

### 4. (Optional) Seed AI developer buddies

In a separate terminal:

```bash
cd backend
node src/seed.js
```

This creates or updates the sample AI buddy accounts in the configured MongoDB database. The seed script assigns a demo password to these bot accounts; do not use that password for real user accounts.

### 5. Configure and start the frontend

In another terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
```

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

## API Reference

All routes are mounted at the backend root. Protected routes require the JWT cookie.

### Authentication

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `POST` | `/signup` | Create an account | No |
| `POST` | `/login` | Log in and set the auth cookie | No |
| `POST` | `/logout` | Clear the auth cookie | No |

### Profile

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `GET` | `/profile/view` | Get the current user's profile | Yes |
| `PATCH` | `/profile/edit` | Update allowed profile fields | Yes |
| `PATCH` | `/profile/password` | Change account password | Yes |

### Connection requests and users

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `POST` | `/request/send/:status/:toUserId` | Send `interested` or `ignored` request | Yes |
| `POST` | `/request/review/:status/:requestId` | Accept or reject an incoming request | Yes |
| `GET` | `/user/requests/received` | List incoming pending requests | Yes |
| `GET` | `/user/connections` | List accepted connections | Yes |
| `GET` | `/user/feed?page=1&limit=10` | Get paginated developer feed | Yes |

### Chat

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `GET` | `/chat/:targetUserId` | Get chat history and target profile | Yes |

Messages are sent and received over Socket.IO events:

| Event | Direction | Purpose |
|---|---|---|
| `joinChat` | Client → Server | Request to join a room with an accepted connection |
| `sendMessage` | Client → Server | Send a chat message |
| `messageReceived` | Server → Client | Receive a persisted message |

## AI Buddy Configuration

The backend sends requests to OpenRouter from `backend/src/utils/llm.js`. Configure:

- `LLM_API_KEY`: your OpenRouter API key.
- `LLM_MODEL`: a model identifier supported by your OpenRouter account.

AI buddy personas are defined in `backend/src/seed.js`. The LLM helper includes up to the most recent 15 messages in the conversation context and uses a fallback response when the provider request fails.

## Security Notes

- Keep JWT secrets, MongoDB credentials, and OpenRouter API keys in backend environment variables.
- Use HTTPS in production.
- Configure `CLIENT_URL` to the exact deployed frontend origin.
- Production cookies are configured with `httpOnly`, `secure`, and `sameSite: 'none'`; review cookie and CORS settings when deploying frontend and backend on different domains.
- The included rate limiter stores counters in process memory. It is suitable only as a basic single-process limiter; a distributed deployment would need shared storage.
- Review and change the demo AI-bot seed credentials before deploying.

## Current Scope and Future Improvements

The checked-in implementation currently provides a monolithic Express API, MongoDB persistence, Socket.IO messaging, and direct OpenRouter LLM integration.

Possible future enhancements (not currently implemented):
- Redis-backed rate limiting, caching, or shared session/state storage.
- RAG with document ingestion, chunking, embeddings, and vector search.
- LangChain or LangGraph workflows for more complex AI orchestration.
- Splitting backend functionality into independently deployable microservices.
- Automated tests, CI/CD, and production monitoring.

## License

This project currently declares the ISC license in `backend/package.json`.
