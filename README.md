# DevTinder

A full-stack developer networking platform where software engineers can discover peers, send and review connection requests, manage developer profiles, and collaborate in real time.

---

## Key Features

### 1. Secure Authentication & Session Management
- **Signup, Login & Logout:** Full account lifecycle with input sanitization and field validation.
- **JWT & HTTP-Only Cookies:** Stateless authentication tokens stored in HTTP-only cookies to protect sessions against client-side script access.
- **Password Security:** Passwords hashed using `bcrypt` / `bcryptjs` before persistence.
- **Route Protection Middleware:** Dedicated auth middleware validates incoming tokens before granting access to protected endpoints.

### 2. Developer Profile Management
- **View & Customize Profiles:** Users can showcase their bio, profile photo, tech skills, and personal details.
- **Restricted Profile Updates:** Edit API enforces an allowlist of editable fields to prevent unauthorized modification of sensitive attributes.
- **Password Updates:** Dedicated endpoint for securely updating account credentials with validation checks.

### 3. Connection Request Workflow (Swipe System)
- **Interested / Ignored Actions:** Send directional connection requests (`interested` or `ignored`) directly from the discovery feed.
- **Review Incoming Requests:** Accept or reject pending requests from other developers.
- **Integrity Safeguards:**
  - Prevents duplicate requests between the same pair of users via database validation and compound indexing.
  - Prevents self-connection requests using Mongoose `.pre` middleware hooks.

### 4. Smart Discovery Feed & Pagination
- **Intelligent Filtering:** Dynamically fetches suggested developer profiles while automatically excluding the logged-in user, existing connections, ignored profiles, and users with pending requests using MongoDB `$nin` and `$ne` operators.
- **Scalable Pagination:** Supports `page` and `limit` query parameters (`skip` & `limit`) to keep feed payloads fast and lightweight.

### 5. Real-Time Chat (Socket.io) *(Include if implemented)*
- **Instant Messaging:** Room-based WebSocket messaging between accepted connections (`/chat/:targetUserId`).
- **Connection-Gated WebSockets:** Validates friendship/connection status before allowing messages between users.
- **Live Presence:** Supports real-time typing indicators and online/last-seen status.

### 6. Premium Membership & Payments *(Include if implemented)*
- **Razorpay Integration:** Server-side order creation (`/createOrder`) with persistent payment records.
- **Webhook Verification:** Automated payment confirmation via Razorpay webhooks to unlock premium tiers.

### 7. Database Optimization & Modular Architecture
- **Schema Design & Validation:** Strict Mongoose schemas (`User`, `ConnectionRequest`, `Message`) with `trim`, `lowercase`, unique constraints, and enum validations.
- **Indexed Queries:** Single and compound MongoDB indexes to accelerate profile lookups and connection checks.
- **Modular Express Routers:** Clean separation across `auth`, `profile`, `request`, `user`, and `chat` routers alongside centralized error handling.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React.js (Vite), Redux Toolkit, Tailwind CSS, React Router, Axios, Socket.io Client |
| **Backend** | Node.js, Express.js, Socket.io, JWT, bcrypt / bcryptjs, Validator |
| **Database** | MongoDB, Mongoose ODM |
| **Deployment** | AWS EC2, Nginx (Reverse Proxy), PM2, MongoDB Atlas, SSL |

---

## Project Structure

```text
DevTinder/
├── backend/                  # Express & MongoDB API server
│   ├── src/
│   │   ├── config/           # Database connection & environment setup
│   │   ├── middlewares/      # JWT auth & centralized error handlers
│   │   ├── models/           # Mongoose schemas (User, ConnectionRequest, Message)
│   │   ├── routes/           # Modular routers (auth, profile, request, user, chat)
│   │   ├── utils/            # Validation helpers & Socket.io setup
│   │   └── app.js            # Express entry point
│   └── package.json
└── frontend/                 # React + Vite client
    ├── src/
    │   ├── components/       # Feed, Profile, Connections, Requests, Chat UI
    │   ├── utils/            # Redux store, slices & API constants
    │   ├── App.jsx
    │   └── main.jsx
    └── package.json
```

---

## API Reference

### Authentication
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/signup` | Register a new developer account | No |
| `POST` | `/login` | Authenticate user and set JWT cookie | No |
| `POST` | `/logout` | Clear auth cookie and end session | Yes |

### Profile
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `GET` | `/profile/view` | Fetch the logged-in user's profile | Yes |
| `PATCH` | `/profile/edit` | Update allowed profile fields | Yes |
| `PATCH` | `/profile/password` | Update account password | Yes |

### Connection Requests & User Feed
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/request/send/:status/:toUserId` | Send an `interested` or `ignored` request | Yes |
| `POST` | `/request/review/:status/:requestId` | `accepted` or `rejected` review of a request | Yes |
| `GET` | `/user/requests/received` | List all pending incoming requests | Yes |
| `GET` | `/user/connections` | List all accepted developer connections | Yes |
| `GET` | `/user/feed?page=1&limit=10` | Retrieve paginated discovery feed | Yes |

---

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB Atlas URI or local MongoDB instance

### 1. Clone the Repository
```bash
git clone [https://github.com/Mayank8016/DevTinder.git](https://github.com/Mayank8016/DevTinder.git)
cd DevTinder
```

### 2. Configure Environment Variables
Create a `.env` file in your backend directory:
```env
PORT=3000
DATABASE_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```

### 3. Install Dependencies & Run Locally
**Backend:**
```bash
cd backend
npm install
npm run dev
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

---

## Deployment Overview
- **Backend:** Managed with **PM2** behind an **Nginx** reverse proxy on **AWS EC2**.
- **Frontend:** Built with `npm run build` and served via **Nginx**, **Vercel**, or **Netlify**.
- **Security:** Configured CORS with `credentials: true`, HTTPS/SSL certificates, and `.env` secret isolation.
