This document outlines our use of Google OAuth with supabase for user sign-up, login, and session management, including our custom role-based access control system.

---

## What is Supabase Authentication?
**Supabase Authentication** is a backend service built on top of PostgreSQL that provides secure, scalable user authentication and authorization. It supports multiple providers, including email/password, magic links, phone (OTP), and social logins like Google, GitHub, and more.

- **Official Website:** [Supabase](https://supabase.com/auth)
- **Official Docs:** [Supabase Authentication Documentation](https://supabase.com/docs/guides/auth)

---

## ⚖️ Justification: Why We Chose It
Using Supabase Authentication was a strategic choice for its tight integration with our backend and its ease of use.

- **Deep Integration with Postgres:** Supabase Auth stores user identities directly in the auth.users table inside Postgres. This makes it easy to link application data to users using user_id foreign keys. Combined with Row Level Security (RLS), we can enforce rules like “a user can only access their own data” directly at the database level.
- **Fully Managed Service:** Supabase manages authentication, password resets, email confirmations, and session handling out of the box. This removes the burden of building and maintaining a custom auth system.
- **Excellent Developer Experience:** The (`@supabase/supabase-js`) library is straightforward, with simple methods for signing in, signing out, and listening to auth state changes in React and other frameworks.
- **Cost-Effective:** Supabase has a generous free tier, and unlike Firebase, it’s open source, giving us full transparency and flexibility if we ever want to self-host.

---

## 🛠️ Implementation Details
This section covers the architecture and technical details of our authentication system.

### Environment Variables
To connect to our Supabase project, the following variables must be set in your `.env.local` file.

**⚠️ Important:** Never commit your `.env` file or secret keys to version control.

Supabase Configuration\
SUPABASE_URL=https://your-project-id.supabase.co \
SUPABASE_SERVICE_ROLE_KEY= servicerolekey \
REACT_APP_SUPABASE_ANON_KEY=yourAnonKey \
REACT_APP_SUPABASE_URL= https://your-project-id.supabase.co \
REACT_APP_BASE_URL= http://localhost:3000


### Key Code Files

#### 1. Supabase Configuration
- **File:** `src/client.js`
- **Purpose:** Central configuration and initialization of all Supabase services.
- **Key Features:**
    - Supabase app initialization using environment variables.
    - Exports auth and storage service instances.
    - Google Authentication provider configuration.

#### 2. Authentication Pages
- **Login Page (`src/frontend/pages/LoginPage.jsx`):** Handles user sign-in using email/password and Google Sign-In. Includes form validation, error handling, and redirects users based on their role after a successful login.
- **Signup Page (`src/frontend/pages/SignUp.jsx`):** Manages new user registration, including password confirmation and role selection (Planner/Vendor).

### Authentication Flow & State Management
The system is built on a direct integration with Google OAuth and Supabase, managing state at the component level.
- **Key Component:** The `onAuthStateChanged` listener is used to track the user's authentication state in real-time across the application.
- **Session Management:** The listener handles user sessions and persists login state across page refreshes.
- **Data Fetching:** When the authentication state changes (e.g., on login), the user's profile and role data are fetched from Supabase.

### Role-Based Access Control (RBAC)
We use a custom role management system built on top of Supabase.
- **Implementation:** User roles (`Planner`, `Vendor`) are stored in a dedicated Postgres table within Supabase, linked to the user's UID.
- **Protected Routes:** The application queries the users table and checks the user_role attribute after authentication to determine the user’s role. Routes and dashboards are conditionally rendered so that users only access pages appropriate for their role..

### Security & Integrations
- **Secure Management:** Google OAuth securely manages all user credentials.
- **Data Protection:** Supabase security rules are configured to protect data, restricting access based on user authentication and role.
- **Key Integrations:**
    - **Google OAuth:** Manages core user identity.
    - **Supabase:** Stores user profiles and role information.
    - **Google Sign-In:** Provides a social authentication option.
    - **Protected Routes:** Enforces role-based access within the React application.