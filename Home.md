# Development Guide 

This guide explains how to set up a **development environment** for the Event Planner project, including a development database, API, and site.

---

## 1. Development Database

### Using Firebase Firestore
1. **Create a Firebase Project**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click **Add Project** → Enter a project name → Create

2. **Create Firestore Database**
   - In Firebase Console, select **Firestore Database**
   - Choose **Start in Test Mode** (for development)
   - Select a location

3. **Connect Your App to the Development Database**
```
import { initializeApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";

const firebaseConfig = {
  apiKey: "YOUR_DEV_API_KEY",
  authDomain: "YOUR_DEV_PROJECT.firebaseapp.com",
  projectId: "YOUR_DEV_PROJECT",
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app); //Connects the development Firestore
```

## 2. Development API

### Organizing a Development API

1. **Create API Modules** in `/js/api/`

**Example files:**
- `guestListAPI.js`
- `vendorAPI.js`
- `eventDataAPI.js`
- `exportAPI.js`

### Implement CRUD Operations

```
// guestListAPI.js
import { collection, addDoc, getDocs } from "firebase/firestore";
import { db } from "../app.js";

export async function addGuest(guest) {
  await addDoc(collection(db, "guests"), guest);
}

export async function getGuests() {
  const snapshot = await getDocs(collection(db, "guests"));
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}
```

## Testing API Locally

Use **Jest** to write unit tests for each module:

```
test('Add and retrieve guest', async () => {
  await addGuest({ name: 'Alice', RSVP: 'Yes' });
  const guests = await getGuests();
  expect(guests.some(g => g.name === 'Alice')).toBe(true);
}); 
```

## 3. Development Site

Set up a local version of the Event Planner app by cloning the repository. This allows you to develop and test features safely without affecting production.


### 1. Clone the Repository
```
git clone https://github.com/ZaneerahEssop/QUANTIX.git
cd "path to cloned repo location" 
```

## 2. Install Dependencies

To get Node.js packages:

'npm install`

## 3. Run a Local Server

Using Node.js `http-server`:   
`npx http-server `





