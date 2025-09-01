This document outlines our use of Firebase Authentication for user sign-up, login, and session management, including our custom role-based access control system.

---

## What is Firebase Authentication?
**Firebase Authentication** is a backend service by Google that offers ready-made UI libraries and easy-to-use SDKs to authenticate users. It handles the complexity of user management and provides secure, scalable identity solutions, including email/password and social logins.

- **Official Website:** [Firebase Authentication](https://firebase.google.com/products/auth)
- **Official Docs:** [Firebase Authentication Documentation](https://firebase.google.com/docs/auth)

---

## ⚖️ Justification: Why We Chose It
Using Firebase Authentication was a strategic choice for its tight integration with our backend and its ease of use.

- **Deep Integration with Firestore:** Firebase Authentication is natively integrated with our Firestore database, allowing us to write powerful **Security Rules**. For example, we can easily enforce rules like "a user can only read or write their own documents," which is fundamental to our application's security.
- **Fully Managed Service:** Firebase provides a complete, serverless backend for authentication. This saved us from having to build, secure, and maintain our own user identity system from scratch.
- **Excellent Developer Experience:** The Firebase SDK (`firebase/auth`) for React is well-documented and provides simple methods for signing users in, out, and observing their authentication state.
- **Cost-Effective:** The service has a generous free tier that is more than sufficient for our project's current scale.

---

## 🛠️ Implementation Details
This section covers the architecture and technical details of our authentication system.

### Environment Variables
To connect to our Firebase project, the following variables must be set in your `.env.local` file.

**⚠️ Important:** Never commit your `.env` file or secret keys to version control.

Firebase Configuration
REACT_APP_FIREBASE_API_KEY=yourFirebaseApiKey
REACT_APP_FIREBASE_AUTH_DOMAIN=https://www.google.com/search?q=your-project-id.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-project-id
REACT_APP_FIREBASE_STORAGE_BUCKET=https://www.google.com/search?q=your-project-id.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=yourSenderId
REACT_APP_FIREBASE_APP_ID=yourAppId


### Key Code Files

#### 1. Firebase Configuration
- **File:** `src/firebase.js`
- **Purpose:** Central configuration and initialization of all Firebase services.
- **Key Features:**
    - Firebase app initialization using environment variables.
    - Exports auth, firestore, and storage service instances.
    - Google Authentication provider configuration.

#### 2. Authentication Pages
- **Login Page (`src/pages/LoginPage.jsx`):** Handles user sign-in using email/password and Google Sign-In. Includes form validation, error handling, and redirects users based on their role after a successful login.
- **Signup Page (`src/pages/SignUp.jsx`):** Manages new user registration, including password confirmation and role selection (Planner/Vendor).

### Authentication Flow & State Management
The system is built on a direct integration with Firebase Authentication, managing state at the component level.
- **Key Component:** The `onAuthStateChanged` listener is used to track the user's authentication state in real-time across the application.
- **Session Management:** The listener handles user sessions and persists login state across page refreshes.
- **Data Fetching:** When the authentication state changes (e.g., on login), the user's profile and role data are fetched from Firestore.

### Role-Based Access Control (RBAC)
We use a custom role management system built on top of Firebase.
- **Implementation:** User roles (`Planner`, `Vendor`) are stored in a dedicated collection within Firestore, linked to the user's UID.
- **Protected Routes:** The application uses this role data to protect routes, ensuring that users can only access pages and dashboards appropriate for their role.

### Security & Integrations
- **Secure Management:** Firebase Authentication securely manages all user credentials.
- **Data Protection:** Firestore security rules are configured to protect data, restricting access based on user authentication and role.
- **Key Integrations:**
    - **Firebase Authentication:** Manages core user identity.
    - **Firestore:** Stores user profiles and role information.
    - **Google Sign-In:** Provides a social authentication option.
    - **Protected Routes:** Enforces role-based access within the React application.