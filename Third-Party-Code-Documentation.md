This document outlines our use of Firebase Authentication for user sign-up, login, and session management.

---

## What is Firebase Authentication?
**Firebase Authentication** is a backend service provided by Google that offers ready-made UI libraries and easy-to-use SDKs to authenticate users to your application. It handles the complexity of user management and provides secure, scalable identity solutions.

We use it to manage our entire authentication flow, including email/password sign-up and social logins with Google.

- **Official Website:** [Firebase Authentication](https://firebase.google.com/products/auth)
- **Official Docs:** [Firebase Authentication Documentation](https://firebase.google.com/docs/auth)

---

## ⚖️ Justification: Why We Chose Firebase Authentication
Using Firebase Authentication was a strategic choice for its tight integration with our backend and its ease of use.

- **Deep Integration with Firestore:** This is the most significant advantage. Firebase Authentication is natively integrated with our Firestore database, allowing us to write powerful **Security Rules**. For example, we can easily enforce rules like "a user can only read or write their own documents," which is fundamental to our application's security.
- **Fully Managed Service:** Firebase provides a complete, serverless backend for authentication. This saved us from having to build, secure, and maintain our own user identity system from scratch.
- **Excellent Developer Experience:** The Firebase SDK (`firebase/auth`) for React is well-documented and provides simple methods for signing users in, out, and observing their authentication state across the application.
- **Cost-Effective:** The service has a generous free tier that is more than sufficient for our project's current scale, making it an economical choice.

---

## 🛠️ How It's Implemented
Our authentication flow is handled entirely by the Firebase SDK, from the user interface to session management.

### Environment Variables
To connect to our Firebase project, the following variables must be set in your `.env.local` file. You can find these values in your Firebase project's settings.

**⚠️ Important:** Never commit your `.env` file or secret keys to version control.

Firebase Configuration
REACT_APP_FIREBASE_API_KEY=yourFirebaseApiKey
REACT_APP_FIREBASE_AUTH_DOMAIN=https://www.google.com/search?q=your-project-id.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-project-id
REACT_APP_FIREBASE_STORAGE_BUCKET=https://www.google.com/search?q=your-project-id.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=yourSenderId
REACT_APP_FIREBASE_APP_ID=yourAppId


### Key Code Files
- **Firebase Initialization:** The core Firebase configuration and app initialization is located in `src/firebase/firebaseConfig.js`.
- **Authentication Context:** We use a React Context to manage and provide the current user's authentication state throughout the application. This is defined in `src/contexts/AuthContext.js`.
- **UI Components:** The login and sign-up forms that call the Firebase authentication functions are located in `src/components/Login.js` and `src/components/Signup.js`.

### Authentication Flow
1.  A user navigates to the login page within our application.
2.  They click a button like "Sign in with Google" or submit an email/password form.
3.  The UI component calls the relevant function from the Firebase SDK (e.g., `signInWithPopup()` or `signInWithEmailAndPassword()`).
4.  Firebase handles the entire authentication process, showing a pop-up for Google sign-in or verifying the credentials.
5.  Upon a successful login, the Firebase SDK returns a `user` object containing their credentials and unique UID.
6.  Our `AuthContext` uses an `onAuthStateChanged` listener to detect this change and updates its state with the new user object.
7.  Because our application is wrapped in this context, all components re-render with the authenticated user's information, and the user is granted access to protected routes and data.