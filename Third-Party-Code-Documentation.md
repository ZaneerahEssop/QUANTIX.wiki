This document outlines our use of Auth0 and Firebase for user authentication, including sign-up, login, and session management.

---

## What is Auth0?
**Auth0** is a third-party identity management platform. We use it to handle the user-facing login and sign-up process. It provides a secure, customizable "Universal Login" page that allows users to sign in with traditional email/password combinations or through social providers like Google.

- **Official Website:** [auth0.com](https://auth0.com/)
- **Official Docs:** [Auth0 Documentation](https://auth0.com/docs)

---

## ⚖️ Justification: Why We Chose Auth0
Integrating a specialized service like Auth0 was a strategic decision to ensure our application is both secure and scalable.

- **Enhanced Security:** Auth0 is an industry leader in authentication. By using it, we offload complex security concerns like password hashing, multi-factor authentication (MFA), and protection against common threats. This is far more secure than a custom-built solution.
- **Social Logins:** It provides out-of-the-box support for social identity providers (e.g., Google, GitHub). This was a key project requirement that Auth0 implements flawlessly, saving significant development time.
- **Excellent Developer Experience:** Auth0 has robust SDKs for React and detailed documentation, which simplified the integration process.
- **Seamless Firebase Integration:** Auth0 has a clear and well-supported pathway for integrating with Firebase. This allows us to use Auth0 for the login process while still using Firebase's powerful security rules for our Firestore database, ensuring that only authenticated users can access their own data.

---

## 🛠️ How It's Implemented
Our authentication flow uses Auth0 to authenticate the user and then passes that user's identity to Firebase to manage their session within our backend.

### Environment Variables
To connect to Auth0 and Firebase services, the following variables must be set in your `.env.local` file. You can find these values in your Auth0 and Firebase project dashboards.

**⚠️ Important:** Never commit your `.env` file or secret keys to version control.

Auth0 Configuration
REACT_APP_AUTH0_DOMAIN=https://www.google.com/search?q=your-auth0-domain.us.auth0.com
REACT_APP_AUTH0_CLIENT_ID=yourAuth0ClientId

Firebase Configuration
REACT_APP_FIREBASE_API_KEY=yourFirebaseApiKey
REACT_APP_FIREBASE_AUTH_DOMAIN=https://www.google.com/search?q=your-project-id.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-project-id

... add other Firebase keys as needed

### Key Code Files
- **Auth0 Logic:** The primary Auth0 setup and context provider can be found in `src/auth/Auth0Provider.js`. This file wraps our application and provides user authentication state.
- **Firebase Config:** The Firebase initialization code is located in `src/firebase/firebaseConfig.js`.
- **Authentication Flow:** The function that exchanges the Auth0 token for a Firebase session is located in `src/services/FirebaseAuthService.js`.

### Authentication Flow
1.  A user clicks the "Login" button in our application.
2.  Our app redirects them to the **Auth0 Universal Login** page.
3.  The user authenticates using their credentials (e.g., Google OAuth).
4.  Upon successful login, Auth0 redirects the user back to our application with an **ID Token**.
5.  Our React application receives this token and calls a custom function that uses it to sign into Firebase.
6.  Firebase verifies the token and creates its own session for the user.
7.  The user is now fully authenticated with both services, and our application can make secure