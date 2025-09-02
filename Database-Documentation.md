# Cloud Firestore

This document provides a comprehensive overview of the application's database structure, security rules, and data flow. Our database is built on **Firebase Firestore**, a NoSQL document database hosted on the Google Cloud Platform.

### ⚖️ Justification for Choosing Firestore
Firestore was selected for its powerful features that align with our application's needs:
- **Real-time Data Synchronization:** Ensures a responsive and collaborative user experience.
- **Flexible Schema:** Allows our data structure to evolve as new features are added.
- **Seamless Integration:** Works natively with Firebase Authentication for robust security.
- **Serverless Architecture:** Automatically scales to meet demand without server management.
- **Offline Persistence:** Provides a smooth user experience even with intermittent connectivity.
- **Fine-Grained Security:** Built-in security rules allow for precise access control to data.

---

### 🏛️ Database Schema
Our data is organized into several top-level collections, each containing documents that represent a specific entity.


<img width="2000" height="1000" alt="Untitled diagram _ Mermaid Chart-2025-09-02-094451" src="https://github.com/user-attachments/assets/e6eb5112-b157-4052-b2e2-3c5ef8081a2d" />


---

### 🔐 Security Rules
Access to data is controlled by Firestore Security Rules. These rules leverage Firebase Authentication to ensure users can only access data they are authorized to see or modify.

---

### ⚙️ Data Flow & Performance

#### Data Flow
- **User Authentication:** Handled entirely by Firebase Authentication, which provides the UID used throughout Firestore.
- **Data Storage:** All application data is stored and managed within Firestore collections.
- **Real-time Updates:** The application uses Firestore listeners to update the UI in real-time when database changes occur.
- **Offline Support:** Firestore's SDK automatically caches data locally, allowing the app to function offline and sync changes upon reconnection.

#### Performance Considerations
- **Automatic Indexing:** Firestore automatically creates indexes for most queries to ensure high performance.
- **Data Denormalization:** Data is intentionally denormalized in some areas (e.g., storing user names on event documents) to optimize for fast read operations.
- **Batch Writes:** Atomic operations are performed using batch writes to ensure data integrity.
- **Pagination:** Large datasets are loaded using pagination to reduce initial load times and conserve resources.