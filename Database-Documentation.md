# Supabase Database

This document provides a comprehensive overview of the QUANTIX application's database structure, relationships, and data flow.
Our database is built on Supabase, a PostgreSQL-based backend-as-a-service platform that provides real-time capabilities, authentication, and secure storage.
⚖️ Justification for Choosing Supabase

Supabase was selected for its scalability, developer-friendly tooling, and tight integration with PostgreSQL.
It provides an ideal backend foundation for a modern event management platform.

✅ Key Advantages

PostgreSQL Foundation — ACID-compliant, relational, and reliable
Real-time Subscriptions — Live updates for chats and dashboards
Row Level Security (RLS) — Fine-grained access control per user
Authentication Integration — Built-in user management via Supabase Auth
Auto-generated APIs — REST & GraphQL APIs from schema
Edge Functions — For serverless business logic
Storage — Built-in file storage for contracts and media
Admin Dashboard — Includes SQL editor, backups, and performance tools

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







#### Data Flow
- **User Authentication:** Handled entirely by Firebase Authentication, which provides the UID used throughout Firestore.
- **Data Storage:** All application data is stored and managed within Firestore collections.
- **Real-time Updates:** The application uses Firestore listeners to update the UI in real-time when database changes occur.
- **Offline Support:** Firestore's SDK automatically caches data locally, allowing the app to function offline and sync changes upon reconnection.

### Authentication Flow
1. **User Registration/Login**: Handled by Supabase Auth
2. **Profile Creation**: Users create planner or vendor profiles
3. **Data Access**: RLS policies ensure users only see their own data
4. **Real-time Updates**: Supabase subscriptions respect RLS policies

#### Performance Considerations
- **Automatic Indexing:** Firestore automatically creates indexes for most queries to ensure high performance.
- **Data Denormalization:** Data is intentionally denormalized in some areas (e.g., storing user names on event documents) to optimize for fast read operations.
- **Batch Writes:** Atomic operations are performed using batch writes to ensure data integrity.
- **Pagination:** Large datasets are loaded using pagination to reduce initial load times and conserve resources.


---

###🛠️ Maintenance & Development
🔁 Backups

   Automated daily Supabase backups
   Point-in-time recovery (Pro plans)

🧩 Schema Evolution

   Versioned SQL migrations
   Git-based schema tracking
   Rollback via backups

🧪 Testing

   Unit, Integration, and Database tests
   Performance testing for query efficiency