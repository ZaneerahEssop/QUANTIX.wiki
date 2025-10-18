## Overview
**Event-ually Perfect** is an event planning platform backend built with **Node.js/Express** and **Supabase**. The API handles user management, events, vendor coordination, real-time chat, and contracts.

**Base URL:**  
`http://quantix-backend.vercel.app/api`

---

## Authentication & Authorization

Uses **Supabase Auth** with **Google OAuth 2.0**.  
User roles (`planner`, `vendor`, `admin`) determine dashboard access.

- **JWT tokens** automatically included in requests  
- Backend verifies tokens using Supabase server-side SDK  
- Unauthorized requests return `401 Unauthorized`

### Authorization Logic

```js
const { data } = await supabase
  .from('users')
  .select('user_role')
  .eq('user_id', session.user.id)
  .single();
```

Redirects based on role:

| Role    | Redirect Path                                  |
|---------|------------------------------------------------|
| planner | /dashboard                                     |
| vendor  | /vendor-dashboard or /pending-approval         |
| admin   | /admin-dashboard                               |

Each request includes a session token:

```
Authorization: Bearer <access_token>
```

Backend verifies using Supabase’s SDK:

```js
const { data: { user }, error } = await supabase.auth.getUser(token);
if (error || !user) return res.status(401).json({ error: "Unauthorized" });
```

### Authentication Flow

1. User clicks **Login with Google**  
2. Supabase handles Google OAuth → returns tokens  
3. Frontend calls `supabase.auth.getSession()`  
4. Session stored locally (auto-refresh)  
5. Fetch `user_role` from `users` table  
6. Redirect user based on role:
   - `/dashboard` (planner)
   - `/vendor-dashboard` or `/pending-approval` (vendor)
   - `/admin-dashboard` (admin)

---

## Core Endpoints

### Events

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | `/api/events`                  | Create new event |
| GET    | `/api/events?planner_id=`      | Get planner’s events |
| PUT    | `/api/events/:event_id`        | Update event |
| DELETE | `/api/events/:event_id`        | Delete event |
| GET    | `/api/events/:eventId/export`  | Export event data (ZIP) |

---

### Vendor Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/vendor-requests/:vendor_id` | Get vendor requests |
| POST   | `/api/vendor-requests`             | Create vendor request |
| PUT    | `/api/vendor-requests/:requestId`  | Update request status |

---

### Guest Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/guests/:eventId`                 | Get event guests |
| POST   | `/api/guests/:eventId`                 | Add guest |
| PUT    | `/api/guests/:eventId/:guestId`        | Update guest |
| DELETE | `/api/guests/:eventId/:guestId`        | Remove guest |

---

## Example Requests & Responses

**Example GET Request:**
```
GET https://quantix-backend.vercel.app/api/events?planner_id=51e5fb21-7804-43c5-8ff7-76fa3e80e143
```

**Example GET Response:**
```json
[
  {
    "event_id": "2f9b17a8-ae2c-4222-9ab6-752fefb6764c",
    "created_at": "2025-09-30T15:01:37.091731+00:00",
    "planner_id": "51e5fb21-7804-43c5-8ff7-76fa3e80e143",
    "name": "Ammaarahs birthday",
    "theme": "Tropical",
    "start_time": "2025-09-15T18:00:00",
    "end_time": "2025-09-15T22:00:00",
    "venue": "Community Hall"
  }
]
```

**Example POST Request:**
```
POST https://quantix-backend.vercel.app/api/events
```

**Body:**
```json
{
  "name": "New Years Eve Celebration",
  "theme": "Gold",
  "start_time": "2025-12-31T18:20:00",
  "end_time": "2026-01-15T22:03:00",
  "venue": "Rooftop Venue",
  "planner_id": "51e5fb21-7804-43c5-8ff7-76fa3e80e143",
  "selectedVendors": [
    { "vendor_id": "a1b2c3d4" },
    { "vendor_id": "e5f6g7h8" }
  ],
  "documents": [
    { "name": "contract.pdf", "url": "https://example.com/contract.pdf", "uploaded_by": "51e5fb21-7804-43c5-8ff7-76fa3e80e143" }
  ]
}
```

**Response:**  
`200 OK` / `201 Created`

---

## Chat System

Real-time messaging between planners and vendors with profanity filtering.

### Real-Time Functionality
1. User A sends message to User B
2. POST /api/chat/messages
3. Insert into messages table
4. Supabase Realtime detects INSERT
5. WebSocket pushes to User B
6. If WebSocket fails → polling
7. Both UIs refresh instantly

### Features
- **Primary:** Supabase Realtime (PostgreSQL change tracking)  
- **Fallback:** HTTP polling every 3 seconds  
- Automatic profanity filtering via external API  
- Typing indicators via Supabase Broadcast

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | `/api/chat/conversations`                         | Get/create conversation |
| GET    | `/api/chat/conversations/:userId`                 | Get user conversations |
| GET    | `/api/chat/conversations/:conversationId/messages`| Get messages |
| POST   | `/api/chat/messages`                              | Send message |
| GET    | `/api/chat/unread/:userId`                        | Get unread count |

---

## Contracts

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/contracts/event/:eventId/vendor/:vendorId` | Get contract |
| POST   | `/api/contracts`                                | Create/update contract |
| PUT    | `/api/contracts/:contractId/revise`             | Request revision |
| PUT    | `/api/contracts/:contractId/sign`               | Sign contract |
| GET    | `/api/contracts/:contractId/export`             | Export as Markdown |

---

## External Integrations

### Unsplash API
- `GET /api/unsplash/search?q=` – Search images  
- `GET /api/unsplash/photos/:photoId/download` – Track downloads  
- Used for event themes and inspiration  

### Profanity Filtering
- Automatic censorship via external moderation API  
- Integrated into chat message flow  
- Falls back to original text if API unavailable  

---

## Database Schema

**Main Tables Overview:**

```
USERS (user_id PK, user_role)
├── PLANNERS (planner_id FK → users)
│   └── EVENTS (event_id, planner_id)
│       ├── GUESTS
│       ├── CONTRACTS
│       ├── FILES
│       └── REQUESTS
├── VENDORS (vendor_id FK → users)
│   └── VENDOR_SERVICES
│       └── VENUES
└── CONVERSATIONS
    └── MESSAGES
```

---

## Error Handling

```json
{
  "error": "Error description"
}
```

Common codes:
- 200 OK  
- 201 Created  
- 400 Bad Request  
- 401 Unauthorized  
- 404 Not Found  
- 500 Internal Server Error  

---

## System Architecture

Built with **Node.js (Express.js)** + **Supabase (PostgreSQL + Realtime)**.  
Modular and scalable for maintainability.

### Folder Structure
```
Backend/
├── Controllers/
├── Routes/
├── Config/
├── server.js
└── vercel.json
```

### Request Flow
1. **Route Layer:** Matches request URL/method  
2. **Controller Layer:** Handles logic & Supabase queries  
3. **Config Layer:** Supplies Supabase client utilities  
4. **Response Layer:** Sends structured JSON  

### Deployment
Hosted on **Vercel** as serverless functions.  
Environment variables (`SUPABASE_URL`, `SUPABASE_KEY`) managed securely via Vercel.

---
