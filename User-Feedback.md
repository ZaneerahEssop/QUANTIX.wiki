# User Feedback Procedure

To gather qualitative data on the website's usability and overall user experience, we implemented a two-phase feedback procedure involving online questionnaires and live user observation sessions.

### Online Questionnaires

We designed a comprehensive questionnaire using Google Forms to capture user impressions at two key stages of development.

-   **Distribution**: The questionnaire was distributed to a pool of target users (both event planners and vendors) on two separate occasions:
    -   **Phase 1**: September 2nd, 2025 - To gather initial impressions of the core features and design.
    -   **Phase 2**: September 28th-30th, 2025 - To evaluate improvements made after the first phase and identify any new or persistent issues.
-   **Structure**: The questionnaire focused on several key areas: Overall Experience, Usability & Navigation, UI/UX Design, Technical Issues, and Feature Suggestions.
    *(The full questionnaire can be found in Appendix A).*

### Live User Observation

On October 9th, 2025, we conducted live observation sessions with **5** users to gather in-depth, real-time feedback.

-   **Setup**: The sessions were conducted in person. Users were encouraged to follow a "think-aloud" protocol, vocalizing their thought process as they navigated the site.
-   **Tasks**: Each user was asked to complete a series of predefined tasks designed to test core functionality, including:
    -   **Task 1**: Sign up for a new account and create a user profile.
    -   **Task 2**: Create a new event, including a title, date, and description.
    -   **Task 3**: Find a photography vendor and add them to the event.
    -   **Task 4**: Add three items to the event's to-do list.
    -   **Task 5**: Find and message a vendor
-   **Data Collection**: We collected qualitative data by noting points of confusion, hesitation, user errors, and direct quotes. We also measured task completion success rates.

---

# User Feedback Analysis and Review

The feedback gathered was instrumental in guiding our development priorities. By analyzing responses from both questionnaires and live observations, we were able to measure the impact of our changes and continuously refine the user experience.

### Detailed Questionnaire Analysis

Analyzing the questionnaire feedback from two distinct phases was crucial for guiding our development.

#### Phase 1 Analysis (Feedback from September 2nd)

This initial feedback provided a strong baseline, validating our core design direction.

**Key Strengths Identified:**
* **Usability and Design**: The most praised aspect was the user interface. Users described it as "Extremely user friendly", "visually appealing", and having a "clean UI". The modern, uncluttered design was also noted as a major positive.
* **Simplicity**: Users appreciated the straightforward navigation, with comments like "easy google sign in" and "The simplicity and directness".

**Critical Feedback and Actionable Issues:**
* **Bugs and Technical Issues**: A key group of users reported critical functional problems. This included "Some of the links were not working", "slow loading pages", and an instance where requesting vendors was not functional.
* **Vendor-Specific Problems**: A vendor noted they were "unable to find requests for my services", highlighting a flaw in a core user journey.
* **Feature Gaps**: Suggestions for new features were recorded, such as adding calendar notifications for upcoming events and a review section.

#### Phase 2 Analysis (Feedback from September 28th-30th)

After a development sprint focused on fixing bugs and improving features, this second phase revealed what had improved and uncovered more complex issues as users tested the site more deeply.

**Validation of Core Strengths:**
* Positive feedback on the UI and ease of use continued. Users described the website's purpose as to "Simplify planning my event" and praised the "simple and easy to use, not complicated" interface.

**New and More Nuanced Issues Identified:**
* **Data Persistence**: This was the most significant new theme. Multiple users reported losing data. For example, one user noted that when they used the browser's back button, "all the things I filled in the form are erased". Others found their event data was "not being saved" or that the event date was "not updating even after saving changes".
* **Mobile Responsiveness**: Two users explicitly stated the site was "Not mobile responsive" and that they were unable to scroll on a mobile device.
* **Logical Flaws**: A user noted that they were "able to rate a vendor prior to booking with them", which could potentially lead to misuse.
* **Specific UI/UX Frustrations**: As users engaged more, their feedback became more detailed. One user found the dashboard content area "way too narrow", while another suggested improving the mobile navigation bar, which looked "messy".

### Live Observation Session Analysis

The live sessions provided crucial context to the questionnaire data, revealing *why* users were struggling with certain features.

**Key Successes Observed:**
* **All users were able to successfully sign up and begin the event creation process without hesitation.** The flow from the main dashboard to the "Create Event" page was described as intuitive and clear.

**Points of Friction Revealed:**
* **We observed that 4 out of 5 users struggled to find the "Save Changes" button when editing their event details.** It was not prominent enough at the bottom of a long form, leading two users to navigate away using the browser back button, losing their work. This directly explains the "event data was not being saved" feedback from the questionnaire.
* **When asked to contact a vendor, 3 out of 5 users first looked for a "Message" button directly on the vendor's profile card in the main list.** They did not initially think to navigate to the dedicated "Chat" feature in the main navigation, suggesting a potential workflow improvement.

**Powerful Evidence for Change:**
* **The confusion around the "Save Changes" button led to an immediate UI redesign proposal.** The original button was small and located at the bottom of a scrolling section. The new design places a larger, fixed "Save" button in the header of the edit page, making it constantly visible.

---

### Prioritization and Impact on Product Backlog

The combined feedback was synthesized and translated into actionable user stories for our product backlog.

| Issue Category      | Key Feedback                                                                                   | Impact | Priority    | Action Item                                                                                        |
| ------------------- | ---------------------------------------------------------------------------------------------- | ------ | ----------- | -------------------------------------------------------------------------------------------------- |
| Data Persistence    | Form data is lost on navigation; event changes don't save correctly.                           | High   | Critical    | Overhaul state management in the event creation and editing forms to ensure data persists.         |
| Mobile Experience   | Site is not mobile responsive; navigation is messy on small screens.                            | High   | High        | Create a dedicated sprint to implement responsive CSS for all major components.                      |
| UI/UX (Live Session)| **Users frequently failed to find the 'Save Changes' button on edit pages, leading to data loss.** | **High** | **High** | **Relocate the "Save Changes" button to a more prominent, fixed position in the page header.** |
| Feature Bugs        | Schedule fails to update; end times cause errors.                                              | High   | Medium      | Debug the specific API endpoints related to the schedule and event creation.                       |
| UI/UX Refinements   | Dashboard feels too narrow; chat vendor selection is clunky.                                     | Low    | Medium      | Redesign the dashboard to utilize more screen width and improve the vendor chat selection UI.        |
| Logical Flaws       | Users can review vendors before booking them.                                                  | Low    | Low-Medium  | Monitor review system for abuse. Defer implementing a pre-booking check for now.                   |
| Feature Requests    | Add in maps and live location integration                                                        | Low    | Low         | Research this idea and implement if time permits.                                                  |

### Feedback Implementation Summary

Based on the analysis, we implemented solutions for the highest priority issues to improve core functionality and user experience.

#### Implemented Changes:
* **Critical Fixes**: Addressed major bugs, including the loss of form data on navigation (data persistence), schedule update failures, and a complete overhaul to make the site fully mobile-responsive.
* **UI/UX Improvements**: Relocated the "Save Changes" button to a fixed header for high visibility and widened the main dashboard layout to feel less cramped.

#### Deferred Items:
* **Pre-Booking Review Check**: We have decided not to implement a check that prevents users from reviewing a vendor before a booking is completed. Many services allow reviews without prior use, so we are initially trusting users not to abuse the system. This will be monitored, and the feature is considered a low-to-medium priority for future implementation.
* **Chat UI Refinements**: While feedback noted the chat's vendor selection was "clunky," an internal review determined the current functionality was acceptable for this version.
* **Map & Location Integration**: This feature request was added to the future product backlog but was deferred from the current scope due to its high complexity and time constraints.

---

## Appendix A: User Feedback Questionnaire

The full questionnaire and raw, anonymized user responses can be viewed at the links below.

* **[Questionnaire Form (Google Forms)](https://docs.google.com/forms/d/e/1FAIpQLSdVfd0FDvhBPA2jyjaUC45E8p9Yvy7NluFjhMeIOdr7l_ONeQ/viewform?usp=sharing&ouid=102017422758134553562)**
* **[Full Response Data (Google Sheets)](https://docs.google.com/spreadsheets/d/1DK1msumzSioPYymO2rZV0BsnayMby--yuate8WwAbi0/edit?usp=sharing)**