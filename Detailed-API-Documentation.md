## 1 Overview
 The QUANTIX Backend API provides RESTful endpoints for managing users, vendors, events,
 and real-time chat in the Event-ually Perfect event planning platform. It handles authentication,
 data storage, and communication between planners, vendors, and admins. Most responses are
 returned in JSON format with standard HTTP status codes. The backend is built with **Node.js**
 and **Express.js**, utilizing **Supabase** for the database and authentication, and **Supabase Post**
**greSQL** change tracking for real-time chat functionality.

Base URL: `http://quantix-backend.vercel.app/api`

##  2 Authorization & Authentication

 The platform uses **Supabase Authentication** with **Google OAuth 2.0** for secure user login.
 User roles (`planner, vendor, admin`) determine access to specific dashboards and API endpoints.
 All communication between the frontend and backend is secured using **JWT tokens** managed
 automatically by Supabase. Unauthenticated requests will receive a `401 Unauthorized response`.

 ### 2.1 Authorization Logic

* After login, the user’s role is fetched from the users table:

 ```const { data } = await supabase
 .from('users')
 .select('user_role')
 .eq('user_id', session.user.id)
 .single();
```

|Role|Redirect Path|
|-|-|
|planner|/dashboard|
|vendor|/vendor-dashboard or /pending-approval|
|admin|/admin-dashboard|

* The session’s JWT token is included in each API request header:
 `Authorization: Bearer <access_token>`

*  Backend endpoints verify the token using Supabase’s server-side SDK:
``const { data: { user }, error } = await supabase.auth.getUser(token);``
``if (error || !user) return res.status(401).json({ error: "Unauthorized" });``

### 2.2 Authentication Flow

User clicks "Login with Google"
↓

Supabase handles Google OAuth
↓

Frontend calls supabase.auth.getSession()
↓

Session stored locally
↓

Frontend queries users table for user_role
↓

Role Check:
├── planner → Redirect to /dashboard
├── vendor → Redirect to /vendor-dashboard or /pending-approval
└── admin → Redirect to /admin-dashboard

 ## 3 Health Check & System

 Endpoints for monitoring the API’s status and for system-level operations.

### 3.1 `GET` /

 Checks the health of the API.

* **Description**: A simple health check to confirm the API is running.
* **Success Response (200 OK)**:
```
{
 "message": "QUANTIX Backend API is running",
 "status": "healthy",
 "timestamp": "2024-01-01T00:00:00.000Z"
}
```

## 4 System Architecture

 The backend of the Event Management Platform follows a modular structure to ensure scalability,
 readability, and maintainability. The system is implemented using **Node.js** with the ****Express.js****
 framework, and connects to a **Supabase** backend (PostgreSQL + Realtime).

###  4.1 Flow of a Request
 Each incoming request passes through the following layers:
 1. Route Layer: Matches the request URL and method to the appropriate route file.
 2. Controller Layer: Executes business logic and interacts with the Supabase database.
 3. Config Layer: Provides connection utilities (e.g., Supabase client instance).
 4. Response Layer: Returns structured JSON responses to the client.

###  4.2 Deployment

 Thebackend is deployed on ****Vercel****, with serverless functions automatically mapped from Express
 routes. Environment variables such as `SUPABASE_URL` and `SUPABASE_KEY` are securely managed
 through Vercel’s configuration system.

##  5 Event Management

 Endpoints for creating, retrieving, updating, and exporting events.

###  5.1 `POST` /api/events

*  Use Cases: When a planner creates a new event, it is posted to the database.
*  Controller: newEvent.controller.js
*  Request Body:

|Field|Type|Description|Required|
|-|-|-|-|
|`name`|String|The name of the event.|Yes|
|`start_time`|String|The start date and time (ISO 8601).|Yes|
|`planner_id`|String|The UUID of the event planner.|Yes|
|`theme`|String|The theme or style of the event.|No|
|`end_time`|String|The end date and time (ISO 8601).|No|
|`venue`|String|The location of the event.|No|
|`selectedVendors`|Array|An array of vendor UUIDs.|No|
|`documents`|Array|An array of document identifiers.|No|

* Success Response (201 Created):
```
{
 "event": {
 "event_id": "uuid",
 "name": "string",
 "theme": "string",
 "start_time": "timestamp",
 "end_time": "timestamp",
"venue": "string",
 "planner_id": "uuid"
 }
 }
```

### 5.2 `GET` /api/events
Retrieves all events for a specific planner.
* Use Cases: After a planner has successfully created an event, the event displays on the
 Planner’s Dashboard.
* Controller: getEvent.controller.js
* Query Parameters:

|Parameter|Description|Required|
|-|-|-|
|`planner_id`|UUID of the planner|Yes|

* Success Response (200 OK)
Returns a JSON array where each element represents an event belonging to the provided `planner_id.
*  Example Request:
 `GET https://quantix-backend.vercel.app/api/events?planner_id=51e5fb21-7804-43c5-8ff7-76fa3e80e143`

*  Example Response:

```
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

 ### 5.3 ``GET`` /api/events/:eventId/export (PUBLIC API)

 The Event Export API allows exporting an event’s data, including guests, vendors, and event
 details, in both JSON and CSV formats. The data is delivered as a ZIP file. For security, the
 API is publicly accessible but protected with a secret token.

* Use Cases: Planners and Vendors can export event details and guest lists as csv files.
* Controller: exportController.js
* Path Parameters:

|Parameter|Description|Required|
|-|-|-|
|`eventId`|UUID of the event|Yes|

* Query Parameters:

|Parameter|Type|Description|Required|
|-|-|-|-|
|`token(query)`|String|Secret token for authentication.|Yes|
|`x-export-token`|String|Secret token for authentication.|Yes|

* Success Response (200 OK): A ZIP file download containing guests.json, guests.csv,
 event.json, and event.csv.
* Public Token: 4686418e-81bd-4a2c-b795-3085e8096d85

###  5.4 `PUT` /api/events/:eventid

 The PUT endpoint functions similarly to POST, but updates an existing event instead of creating
 a new one.

*  Use Case: A planner needs to edit or update any details about the event.

 ### 5.5 `DELETE` /api/events/:event_id

 Deletes an event and all its data from the database.

*  Use Case: Triggered when a planner decides to cancel or remove an event from their
 schedule.

 ## 6 Vendor Requests

 Endpoints for creating Vendor Requests as a planner, accepting/rejecting requests as a vendor,
 and updating request statuses.

 6.1 `GET`/api/vendor-requests/: vendor_id

 Fetches all the requests made to a particular vendor.

* UseCases: Oncearequesthasbeen madetoavendor, the request displays on the vendor’s
 dashboard under the requests section. If the vendor accepts the request, it displays the
 event under the events section.
*  Controller: vendorRequest.controller.js
* Query Parameters:

|Parameter|Description|Required|
|-|-|-|
|`vendor_id`|UUID of the vendor|Yes|

* Success Response (200 OK): A JSON array containing the details about the event for
 which the vendor’s services are being requested as well as the requester’s user id and the
 status of the request.
*  Example Request:
 `GET https://quantix-backend.vercel.app/api/vendor-requests/vendor_id=39b91ff8-7525-4b53`
* Example Response:

```
[
 {
 "request_id": "79282ab9-4e25-4de6-a0bb-632657a1655a",
 "status": "accepted",
 "requester_id": "51e5fb21-7804-43c5-8ff7-76fa3e80e143",
 "event_id": "93af7338-2f57-4c15-8b4e-e37ab569b0e5",
 "events": {
 "name": "idontknow",
 "venue": "my house",
 "end_time": null,
 "event_id": "93af7338-2f57-4c15-8b4e-e37ab569b0e5",
 "planner_id": "51e5fb21-7804-43c5-8ff7-76fa3e80e143",
 "start_time": "2025-09-23T00:00:00"
 }
 }
 ]
```

##  7 Profile Management

This section describes how planner and vendor profiles are managed in the system. Unlike other
 modules that interact with backend API endpoints, profile creation and updates are handled
 directly through Supabase’s client-side SDK. The frontend communicates with the Supabase
 database and storage services for CRUD operations, bypassing traditional REST API routes.


 Planner and Vendor profiles are created and updated directly via Supabase queries within the frontend ap
plication (`EditPlannerProfile.jsx`)

* Data Source: planners or vendors table in the Supabase database
* Profile Picture Storage: Uploaded to the profile-pictures bucket in Supabase Storage.
* Authentication: Planner or vendor identity is verified via the active Supabase session (session.user.id).

* Operations:
> Fetch: Reads existing user details using:
```
 supabase.from('planners/vendors')
 .select('*')
 .eq('planner_id/vendor_id', userId)
 .single()
```
> Insert/Update: Creates or updates a user record using:
```
 supabase.from('planners/vendors')
 .upsert(plannerData/vendorData, { onConflict: 'planner_id/vendor_id' })
```
> Image Upload: Profile photos are uploaded with:
 `supabase.storage.from('profile-pictures').upload(fileName, file)`

* Success Response: Updates the user’s record directly in Supabase and returns a
 success message in the frontend.

* Error Handling: Validation errors (e.g., invalid email or phone) are displayed on the
 frontend; Supabase errors are logged in the console.

## 8 Chat System

 Endpoints for the real-time messaging system.

  ### 8.1 ``POST`` /api/chat/conversations

 Creates a new conversation between a planner and a vendor, or retrieves the existing one if it
 already exists for the same event context. This ensures that each planner–vendor pair has a
 single, reusable chat thread per event.

* Request Body:

|Field|Type|Description|Required|
|-|-|-|-|
|`planner_id`|String|The UUID of the planner |Yes|
|`vendor_id`|String|The UUID of the vendor |Yes|
|`event_id`|String|The event context for the conversation.|Yes|

* Success Response (200 OK / 201 Created): Returns a JSON object representing the
 conversation, including participants and event linkage details.

### 8.2 `GET` /api/chat/conversations/:userId

Fetches all chat conversations associated with the specified user (planner or vendor). Each
 conversation includes metadata such as participants, event context, and last message.

*  Success Response (201 OK): Returns a JSON array where each element represents a
 chat conversation.
*  Example Request:
`GET https://quantix-backend.vercel.app/api/chat/conversations/9cc9d10f-db31-433c-b263-b81e6e73f066`
*  Example Response:

```
[
 {
 "conversation_id": "1099fa90-5b2d-4b70-aa70-23a0dc003359",
 "planner_id": "9cc9d10f-db31-433c-b263-b81e6e73f066",
 "vendor_id": "39b91ff8-7525-4b53-ba26-f1bda040bad7",
 "event_id": null,
 "created_at": "2025-10-15T19:03:55.922411+00:00",
 "updated_at": "2025-10-15T19:03:55.922411+00:00",
 "last_message_at": "2025-10-15T19:03:55.922411+00:00",
 "is_active": true,
 "planner": {
 "name": "Imaan Saloojee"
 },
 "vendor": {
 "name": "Ammaarah",
 "business_name": "Glitter and Fizz"
 }
 },
 ]
```

### 8.3 `GET` /api/chat/unread/:userId

Gets the total unread message count for a user.
* Success Response (200 OK):
```
 {
"unreadCount": 0
 }
```
## 9 Profanity Filtering (External API)
 This module integrates with a third-party moderation service to filter profanity and inappropriate
 language from chat messages before they are saved in the database. The moderation process runs
 automatically each time a new message is sent in the chat subsystem.

### 9.1 `POST` /api/v1/check
 Filters profanity from user-submitted messages using an external moderation API.

*  Use Case: Maintain a respectful chat environment by censoring inappropriate words
 before message storage.
* External Service: Third-party moderation API
* Method: POST
* Base URL: {`MODERATION_API_URL`}/api/v1/check
* Headers:

|Header|Description|
|-|-|
|`X-ApiKey`|The API key used to authenticate requests|
|`Content-Type`|Must be set to application/json|

* Request Body:

|Field|Type|Description|Required|
|-|-|-|-|
|`text`|String|The message text to be checked and cleaned |Yes|

* Example Request:
```
{
 "text": "That was a stupid move!"
}
```
*  Success Response (200 OK): Returns the censored version of the submitted text.
```
{
 "censored_text": "That was a **** move!"
}
```

###  9.2 Usage in Application

* Trigger: Executed automatically whenever a user sends a chat message.
*  Process Flow:
1.  The original message text is sent to the moderation API
2.  If the API returns a censored version, that text is stored in the messages table.
3. If the API call fails, the original text is stored and the error is logged

*  Fallback: When the external moderation service is unavailable, message saving continues
 normally to avoid chat interruption.

 ## 10 Unsplash API Integration

This module provides an interface between the application and the external Unsplash API for
image retrieval and attribution logging. It allows planners to search for high-quality images and
register downloads in compliance with Unsplash’s API usage guidelines.

### 10.1` GET` /api/unsplash/search

Searches Unsplash for photos matching a specified query term.
*  Use Case: Allow planners to browse and select high-quality images for event themes,
 venues, or inspiration boards.
* Controller: unsplash.controller.js
* Route File: unsplash.routes.js
* Query Parameters:

|Parameter|Type|Description|Required|
|-|-|-|-|
|`q`|String| The search term to query Unsplash for |Yes|
|`page`|Integer|The page number for pagination (defaults to 1)|No|
|`per_page`|Integer|Number of results per page (max 30; defaults to 12).|No|

* Success Response (200 OK): Returns a JSON object containing total results, total
 pages, and an array of simplified photo objects.
* Example Response:
```
 {
 }
 "total": 254,
 "total_pages": 13,
 "results": [
 {
 "id": "vC8wj_Kphak",
 "alt_description": "rustic wedding table setup",
 "description": "Bohemian outdoor wedding decor",
 "urls": {
 "thumb": "https://images.unsplash.com/photo-...",
 "small": "https://images.unsplash.com/photo-...",
 "regular": "https://images.unsplash.com/photo-..."
 },
 "user": {
 "name": "John Doe",
 "username": "johndoe"
 },
 "links": {
 "download_location": "https://api.unsplash.com/photos/vC8wj_Kphak/download"
 }
 }
 ]
```

## 11 Guest Management

 Endpoints for managing event guest lists, including adding, updating, retrieving, and deleting
 guest records.

### 11.1 `GET` /api/guests/:event_id
Retrieves all guests associated with a specific event.
*  Use Case: Display the guest list for a selected event.
*  Controller: guests.controller.js
* Success Response (200 OK): An array of guest objects containing details such as name,
 email, RSVP status, and dietary information.

 ### 11.2 `POST` /api/guests/:event_id
 Adds a new guest to the specified event’s guest list.

*  Use Case: When a planner invites or registers a new guest.
* Request Body:

|Field|Type|Description|Required|
|-|-|-|-|
|`name`|String|Guest's full name|Yes|
|`email`|String|Guest's email address |Yes|
|`rsvp_status`|String|pending/accepted/declined|No|
|`cell_number`|String|Guest's phone number |No|
|`dietary_info`|String|Dietary restrictions|No|

*  Controller: guests.routes.js
*  Success Response (201 Created): Returns the newly created guest record.
* Error (400 Bad Request): Missing required fields such as name or email.

### 11.3 `PUT` /api/guests/:event_id/:guestId
Updates details of an existing guest record.
*  Use Case: Modify guest information such as RSVP status or contact details.
* Controller: guests.routes.js
* Request Body: Partial or full guest record fields to update.
*  Success Response (200 OK): Returns the updated guest record.
*  Error (404 Not Found): Guest ID not found for the specified event.

### 11.4 `DELETE` /api/guests/:event_id/:guestId
Removes a guest from the event’s guest list.
* Use Case: When a guest cancels or needs to be removed.
* Success Response (204 No Content): Guest record successfully deleted.
*  Error (404 Not Found): Guest ID does not exist.

## 12 Vendor Contracts

 The Contracts module manages the full contract lifecycle between planners and vendors, includ
ing creation, updates, revisions, digital signatures, and file export. All contract data is stored in
 the contracts table within Supabase.

### 12.1 `GET` /api/contracts/event/:event_id/vendor/:vendor_id
Retrieves a specific contract for a given event and vendor combination.

*  Use Case: Fetch a contract to display existing terms or status between a planner and a
 vendor for a specific event.
*  Controller: contract.controller.js
* Route File: contract.routes.js
* Path Parameters:

|Parameter|Type|Description|Required|
|-|-|-|-|
|`event_id`|String|The UUID of the event |Yes|
|`vendor_id`|String|The UUID of the vendor |Yes|

* Success Response (200 OK): Returns the matching contract object.
```
{
 "id": 1,
 "event_id": "0efb5e7a-ff23-4b1d-b4ce-cb72c15e9435",
 "vendor_id": "1f3c72ab-b7e2-4fcd-a33a-b845f66af27e",
 "content": "Contract terms go here...",
 "status": "pending_vendor_signature"
}
```
 ### 12.2 `POST` /api/contracts
 Creates or updates a contract record (upsert) for a given event and vendor.

* Use Case: Used by vendors to create a new contract or update an existing one for an
 event.
* Controller: contract.controller.js
* Route File: contract.routes.js
* Request Body:

|Field|Type|Description|Required|
|-|-|-|-|
|`event_id`|String|The UUID of the event.|Yes|
|`vendor_id`|String|The UUID of the vendor|Yes|
|`content`|String| Contract text content or markdown.|Yes|
|`status|String|Contract status|No|

* Success Response (201 Created): Returns the created or updated contract object.
```
 {
 "id": 5,
 "event_id": "ea6b2e8d-28a1-4c59-9dcb-6e0b3f3f3b49",
 "vendor_id": "8adbf512-4cb3-4788-8b39-8c9b66af0c13",
 "status": "pending_planner_signature",
 "content": "Updated contract content..."
}
```
### 12.3 `PUT` /api/contracts/:contractId/revise
Adds a revision request to an existing contract (planner action).
*  Use Case: Used by planners to request changes or clarifications to a contract before
 signing
*  Path Parameter: contractId– UUID of the contract to update.
*  Request Body:
```
 {
 "revision": {
 "requested_by": "planner",
 "comment": "Please adjust the deposit terms.",
 "timestamp": "2025-10-01T10:00:00Z"
 }
]
```
* Success Response (200 OK): Returns the updated contract object with appended re
vision

### 12.4 `PUT` /api/contracts/:contractId/sign
Adds a signature to a contract (planner or vendor).

*  Use Case: Enables digital signing by either party. When both have signed, the contract
 is automatically marked as active.
*  Path Parameter: contractId– UUID of the contract being signed
*  Request Body:
```
{
 "role": "planner",
 "signature": "John Smith"
}
```
*  Success Response (200 OK): Returns the updated contract, with new signature fields
 populated.

### 12.5 `GET` /api/contracts/:contractId/export
 Exports a contract as a downloadable Markdown file.
* Use Case: Allows planners or vendors to download a contract copy in Markdown format
 for offline use or archiving.
*  Controller: `contract.controller.js`
* Route File: `contract.routes.js`
* Path Parameter: `contractId`– UUID of the contract to export
* Success Response (200 OK): Triggers a file download with a filename in the format:
 `contract_<eventId>_<vendorId>.md`

## 14 Error Handling

 The API returns standard HTTP status codes.

14.1 Common Status Codes
* **200 OK**: The request was successful.
* **201 Created:** The resource was successfully created.
* **400 Bad Request:** The server could not understand the request.
* **401 Unauthorized**: The client must authenticate itself.
* **404 Not Found**: The server cannot find the requested resource.
* **500 Internal Server Error**: An error occurred on the server.

### 14.2 Error Response Format
```
 {
 "error": "A description of the error."
}
```