## 🗺️ Project Roadmap  

### Phase 0: Group Selection & Project Analysis (By 5th August)

**Goal:** Solidify the team and achieve a deep, shared understanding of the project brief.

- **Define Roles:** Based on the features, propose initial roles: Back-end/API Lead, Front-end/UI Lead, DevOps/Testing Lead, Project Manager/Scrum Master (this will be rotational and flexible).
- **Set Communication:** Decide on tools: Discord/Whatsapp for chat, Google Meet/Zoom for calls.
- **Set Expectations:** Agree on meeting structures, meeting attendance, and workload distribution.
- **Decipher the Brief:** gain an understanding of what is required for the project
- **Draft Questions for Stakeholder (Tutor):** 
  - Clarify scope. Example: "Determine user roles"
- **Tools to Setup Now:** GitHub Organization/Repo, Discord Server, Google Drive folder.


***

 ### Phase 1: Sprint 1 - Foundation & Design (5th Aug - 19th Aug)

**Goal**: Achieve an "EE" rating in Sprint 1 by focusing on impeccable planning and setup. Code is secondary here.

- **Version Control (Git) - Target EE:**
- **Branch Strategy:** Implement GitFlow (main, develop, feature/check-in, hotfix/*). Document this in README.md.
- **Technology Stack - Target EE:** Justify every choice in separate TECHSTACK.md.
  - Front-end
  - Back-end
  - Database
  - Authentication
  - Testing
- **Project Management Methodology - Target EE:**
  - **Tool:** Use GitHub Projects (integrated with your repo) or Trello.
  - **Process:** Adopt Scrum. Create a backlog from your feature list. For Sprint 1, your goal is "Project Foundation & Initial Design."
  - **Sprint Planning:** Hold a meeting. Assign tasks: "Setup React app", "Design DB Schema", "Research OAuth".
  - **Evidence:** Take screenshots of your board at the start and end of the sprint.
- **Documentation Site - Target EE:**
  - Create a docs/ folder in your repo. Use Markdown files.
  - Use GitHub Pages or VitePress to automatically generate a website from these markdown files.
  - Content: Project Brief, Team Members, Tech Stack Justification, Meeting Minutes, Design Documents.
- **Initial Design & Development Plan - Target EE:**
  - **Create UML Diagrams:** A Class Diagram (for your database models) and a Sequence Diagram for one key flow (e.g., "Guest Check-in via QR Scan").
  - **Create ERD:** Diagram your PostgreSQL database schema.
  - **Wireframes:** Use Figma or draw.io to create low-fi mockups of the 4 main UI modules.
 - **Implementation - Target EE:**

The goal is not finished features. The goal is "Authentication & other supporting features implemented".
Achieve this by: Setting up the basic React and Express apps, connecting them, and implementing a "Login with Google" button that successfully authenticates and returns a user profile. This is a huge win for this sprint.

**Sprint 1 Deliverables:** A GitHub repo with a perfect README.md, a docs site, a project board, a tech stack doc, design diagrams, and a working OAuth proof-of-concept.

***

### Phase 2: Sprint 2 - Core Features & Integration (19th Aug - 2nd Sep)

**Goal:** Shift from planning to building. Deliver the core functionality of the API and start integrating the front-end.
- **Core Features - Target EE:**
  - Focus on the API Modules first. Build the Check-In API and Schedule API endpoints.
  - Definition of Done for an API endpoint: It's built, connected to the database, and has basic unit and integration tests.
- **API Integration - Target EE:**
  - **External API:** Fulfill this requirement early. Use a QR code generation library (e.g., qrcode for Node.js). This is an external code library and it generates a functional API. Document its use.
  - **Your API: Ensure your endpoints are well-documented (use Swagger/OpenAPI if possible) and return proper JSON. This makes them "available for use by an external system".
- **Automated Testing - Target EE:**
- **Back-end:** Achieve ~70% coverage on your API endpoints using Jest/Supertest.
- **Front-end:** Start writing Cypress tests for the login flow and the basic layout of your main pages.
- **Document the testing commands in your README.md.
**Stakeholder Reviews & User Feedback - Target EE:**
  - Book a meeting with your TA/Professor (Stakeholder) for this sprint. Show them your progress and your designs. Ask for feedback on your implementation. Document this meeting in your minutes.
  - **Do user testing:** Show your Figma wireframes to 2-3 other students. Ask them how they'd check in a guest. Note their feedback.
- **Database Documentation - Target EE:**
  - Create a DATABASE.md file. Include your ERD diagram and a justification for why you chose PostgreSQL over MongoDB (e.g., "Our data is highly structured and relational...").

**Sprint 2 Deliverables:** A working back-end with 2/4 API modules, a connected front-end starting to display data, evidence of stakeholder interaction, and a growing test suite.

***

### Phase 3: Sprint 3 - Feature Completion & Refinement (2nd Sep - 29th Sep)

**Goal: Implement all remaining features, harden the application, and intensify testing.**

- **Feature Implementation - Target EE:**
  - Complete the Map API (file upload, storing annotations) and Staff API (task assignment, real-time chat via Socket.io).
  - **Offline Support:** Implement a basic service worker to cache static assets, making the app a PWA.
- **API Implementation - Target EE:**
  - All endpoints from all 4 modules should be live, tested, and documented.
- **Automated Testing - Target EE:**
  - Push for 80%+ test coverage on the back-end.
  - Write Cypress tests for all critical user journeys: registration, check-in, creating a task.
- **Feedback & Improvement - Target EE:**
  - Hold a formal user testing session. Give another group a list of tasks. Record their screen and audio. This is gold evidence for your report.
  - Prioritize and implement the key feedback from this session.
- **Documentation - Target EE:
  - Ensure every feature is documented. Write a USER_GUIDE.md for end-users (staff). Write an API_GUIDE.md for developers.
 
**Sprint 3 Deliverables:** A feature-complete application ("mostly bug-free" is the goal), a comprehensive test suite, video evidence of user testing, and complete documentation.

***

### Phase 4: Sprint 4 - Polish, Bug Fixing & Submission (29th Sep - 19th Oct)

**Goal:** Polish the user experience, eliminate bugs, and prepare all submission materials.

- **Performance - Target EE:**
- **Bug Tracking - Target EE:**
  - Use the GitHub Issue tracker. Triage all known bugs. Label them priority-high, priority-low. Close them as you fix them. This provides clear evidence of your continuous improvement.
  - Final Documentation & Report:
  - Compile everything from your docs/ folder into your final report. Structure it according to the sprint criteria.
  - Tell a story: "We identified a need for X... We designed Y... We implemented Z... User testing showed W... So we improved it..."
  - Prepare the Demo:
    - Script a 5-minute demo. Show the coolest parts: real-time check-in, live chat, map annotations. Practice it relentlessly.