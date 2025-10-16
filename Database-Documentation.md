# Supabase Database

This document provides a comprehensive overview of the QUANTIX application's database structure, relationships, and data flow.
Our database is built on Supabase, a PostgreSQL-based backend-as-a-service platform that provides real-time capabilities, authentication, and secure storage.
⚖️ Justification for Choosing Supabase

Supabase was selected for its scalability, developer-friendly tooling, and tight integration with PostgreSQL.
It provides an ideal backend foundation for a modern event management platform.

✅ Key Advantages

PostgreSQL Foundation — ACID-compliant, relational, and reliable\
Real-time Subscriptions — Live updates for chats and dashboards\
Row Level Security (RLS) — Fine-grained access control per user\
Authentication Integration — Built-in user management via Supabase Auth\
Auto-generated APIs — REST & GraphQL APIs from schema\
Edge Functions — For serverless business logic\
Storage — Built-in file storage for contracts and media\
Admin Dashboard — Includes SQL editor, backups, and performance tools\

---

### 🏛️ Database Schema
Our data is organized into several top-level collections, each containing documents that represent a specific entity.



1. users - Authentication & Base Data


<img width="2000" height="1000" alt="Untitled diagram _ Mermaid Chart-2025-09-02-094451" src="https://github.com/user-attachments/assets/e6eb5112-b157-4052-b2e2-3c5ef8081a2d" />


---

### 🔐 Security Rules
Access to data is controlled by Supabase Security Rules. These rules leverage GoogleAuth0 Authentication to ensure users can only access data they are authorized to see or modify.

---

### ⚙️ Data Flow & Performance



## 📊 Core Tables

### 1. **users** (Authentication & Base User Data)
The central user table managed by Supabase Auth.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `user_id` | UUID | PRIMARY KEY | Unique user identifier |
| `email` | VARCHAR | UNIQUE, NOT NULL | User's email address |
| `user_role` | VARCHAR | NOT NULL | Role: 'planner' or 'vendor' |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Account creation time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last profile update |

**Relationships:**
- One-to-many with `planners` and `vendors` (profile tables)
- Referenced by `conversations` and `messages` for chat participants

### 2. **planners** (Event Planner Profiles)
Extended profile information for event planners.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `planner_id` | UUID | PRIMARY KEY | Unique planner identifier |
| `user_id` | UUID | FOREIGN KEY → users(user_id) | Links to auth user |
| `name` | VARCHAR | NOT NULL | Planner's full name |
| `contact_number` | VARCHAR | | Phone number |
| `business_name` | VARCHAR | | Business/company name |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Profile creation time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |

**Relationships:**
- Many-to-one with `users`
- One-to-many with `events` (planner creates events)
- One-to-many with `conversations` (planner participates in chats)

### 3. **vendors** (Vendor Profiles)
Extended profile information for service vendors.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `vendor_id` | UUID | PRIMARY KEY | Unique vendor identifier |
| `user_id` | UUID | FOREIGN KEY → users(user_id) | Links to auth user |
| `name` | VARCHAR | NOT NULL | Contact person's name |
| `business_name` | VARCHAR | NOT NULL | Business/company name |
| `service_type` | VARCHAR | | Primary service category |
| `contact_number` | VARCHAR | | Phone number |
| `email` | VARCHAR | | Business email |
| `description` | TEXT | | Service description |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Profile creation time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |

**Relationships:**
- Many-to-one with `users`
- One-to-many with `vendor_requests` (receives requests)
- One-to-many with `contracts` (signs contracts)
- One-to-many with `conversations` (participates in chats)
- One-to-many with `vendor_services` (offers multiple services)

### 4. **events** (Event Information)
Core event data created by planners.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `event_id` | UUID | PRIMARY KEY | Unique event identifier |
| `planner_id` | UUID | FOREIGN KEY → planners(planner_id) | Event creator |
| `name` | VARCHAR | NOT NULL | Event name/title |
| `theme` | JSON | | Event theme (object or string) |
| `start_time` | TIMESTAMP | NOT NULL | Event start date/time |
| `end_time` | TIMESTAMP | | Event end date/time |
| `venue` | VARCHAR | | Event location |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Event creation time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |

**Relationships:**
- Many-to-one with `planners`
- One-to-many with `guests` (event has guest list)
- One-to-many with `vendor_requests` (event requests vendors)
- One-to-many with `contracts` (event has contracts)

### 5. **guests** (Guest Management)
Guest list and RSVP tracking for events.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `guest_id` | UUID | PRIMARY KEY | Unique guest identifier |
| `event_id` | UUID | FOREIGN KEY → events(event_id) | Associated event |
| `name` | VARCHAR | NOT NULL | Guest's full name |
| `contact` | VARCHAR | NOT NULL | Email or phone |
| `rsvp_status` | VARCHAR | DEFAULT 'pending' | Status: 'pending', 'confirmed', 'declined' |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Guest addition time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |

**Relationships:**
- Many-to-one with `events`

### 6. **vendor_requests** (Vendor Request Management)
Tracks requests between planners and vendors for events.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `request_id` | UUID | PRIMARY KEY | Unique request identifier |
| `event_id` | UUID | FOREIGN KEY → events(event_id) | Associated event |
| `vendor_id` | UUID | FOREIGN KEY → vendors(vendor_id) | Requested vendor |
| `requester_id` | UUID | FOREIGN KEY → planners(planner_id) | Requesting planner |
| `status` | VARCHAR | DEFAULT 'pending' | Status: 'pending', 'accepted', 'declined' |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Request creation time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |

**Relationships:**
- Many-to-one with `events`
- Many-to-one with `vendors`
- Many-to-one with `planners`

### 7. **contracts** (Contract Management)
Contract documents and status tracking.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `contract_id` | UUID | PRIMARY KEY | Unique contract identifier |
| `event_id` | UUID | FOREIGN KEY → events(event_id) | Associated event |
| `vendor_id` | UUID | FOREIGN KEY → vendors(vendor_id) | Contracting vendor |
| `content` | TEXT | | Contract content/terms |
| `status` | VARCHAR | DEFAULT 'pending_planner_signature' | Status: 'pending_planner_signature', 'pending_vendor_signature', 'signed' |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Contract creation time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |

**Relationships:**
- Many-to-one with `events`
- Many-to-one with `vendors`

### 8. **conversations** (Chat System)
Chat sessions between planners and vendors.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `conversation_id` | UUID | PRIMARY KEY | Unique conversation identifier |
| `planner_id` | UUID | FOREIGN KEY → planners(planner_id) | Participating planner |
| `vendor_id` | UUID | FOREIGN KEY → vendors(vendor_id) | Participating vendor |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Conversation start time |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |
| `last_message_at` | TIMESTAMP | DEFAULT NOW() | Last message timestamp |
| `is_active` | BOOLEAN | DEFAULT true | Conversation status |

**Relationships:**
- Many-to-one with `planners`
- Many-to-one with `vendors`
- One-to-many with `messages`

### 9. **messages** (Chat Messages)
Individual messages within conversations.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `message_id` | UUID | PRIMARY KEY | Unique message identifier |
| `conversation_id` | UUID | FOREIGN KEY → conversations(conversation_id) | Parent conversation |
| `sender_id` | UUID | FOREIGN KEY → users(user_id) | Message sender |
| `message_text` | TEXT | NOT NULL | Message content (censored) |
| `message_type` | VARCHAR | DEFAULT 'text' | Type: 'text', 'image', 'file', 'system' |
| `is_read` | BOOLEAN | DEFAULT false | Read status |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Message timestamp |
| `updated_at` | TIMESTAMP | DEFAULT NOW() | Last update time |

**Relationships:**
- Many-to-one with `conversations`
- Many-to-one with `users` (sender)

### 10. **vendor_services** (Vendor Service Types)
Multiple service types offered by vendors.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `service_id` | UUID | PRIMARY KEY | Unique service identifier |
| `vendor_id` | UUID | FOREIGN KEY → vendors(vendor_id) | Service provider |
| `service_type` | VARCHAR | NOT NULL | Service category |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Service addition time |

**Relationships:**
- Many-to-one with `vendors`



### Data Flow Architecture

```mermaid
graph TD
    A[User Authentication] --> B[Supabase Auth]
    B --> C[Profile Creation]
    C --> D[Event Management]
    D --> E[Vendor Requests]
    E --> F[Contract Management]
    D --> G[Guest Management]
    D --> H[Chat System]
    H --> I[Message Moderation]
    I --> J[Real-time Updates]
    
    K[External APIs] --> L[Unsplash Photos]
    K --> M[Email Service]
    K --> N[Profanity Filter]
```




#### Data Flow
- **User Authentication:** Handled by Supabase Auth with UID used throughout database
- **Data Storage:** All application data stored in PostgreSQL tables via Supabase
- **Real-time Updates:** Supabase subscriptions for live UI updates
- **Offline Support:** Supabase SDK caching with automatic sync on reconnection

### Authentication Flow
1. **User Registration/Login:** Handled by Supabase Auth
2. **Profile Creation:** Users create planner or vendor profiles
3. **Data Access:** RLS policies ensure users only see their own data
4. **Real-time Updates:** Supabase subscriptions respect RLS policies

#### Performance Considerations
- **Manual Indexing**: PostgreSQL requires explicit index creation for optimal query performance
- **Data Denormalization**: Storing planner/vendor names in conversation queries for fast reads
- **Transaction Support**: PostgreSQL transactions for atomic operations
- **Pagination**: LIMIT/OFFSET pagination for large datasets


---

## 🛠️ Database Maintenance

### Backup Strategy
- **Automated Backups**: Supabase handles daily backups
- **Point-in-time Recovery**: Available for Pro plans
- **Export Options**: Manual exports via Supabase dashboard

### Monitoring & Alerts
- **Query Performance**: Supabase dashboard shows slow queries
- **Connection Monitoring**: Real-time connection metrics
- **Error Tracking**: Database errors logged and monitored

### Schema Evolution
- **Migration Strategy**: SQL migrations via Supabase SQL editor
- **Version Control**: Schema changes tracked in git
- **Rollback Plans**: Backup restoration procedures

---

## 🔧 Development & Testing

### Local Development
- **Supabase CLI**: Local development with Docker
- **Seed Data**: Test data for development
- **Schema Sync**: Local schema matches production

### Testing Strategy
- **Unit Tests**: Individual function testing
- **Integration Tests**: API endpoint testing
- **Database Tests**: Data integrity validation
- **Performance Tests**: Query optimization validation