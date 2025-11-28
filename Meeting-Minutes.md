# Meeting Minutes

---

## October 14th, 2025

**Attendees:** Graham, Luke, Sriman, Kouta, Artem, Tolu

**Agenda:** Progress updates and task assignments for the group project.

### Discussion & Action Items:

* **Wiki Development**

  * **Responsible:** Graham
  * **Task:** Develop and maintain the project wiki.
  * **Issue:** Link for submitting the wiki hasn’t been created yet.
* **CRC Cards / App Implementation**

  * **Responsible:** Luke and Sriman
  * **Task:** Work on developing and implementing the CRC Cards for the app.
* **Story Cards**

  * **Responsible:** Kouta, Artem, and Tolu
  * **Task:** Create and refine the story cards for the app.
  * **Blocker:** Final design/look of the story cards still needs to be determined.

### Next Steps:

* Graham to proceed with wiki setup once submission is possible.
* Luke and Sriman to begin app implementation.
* Story card team to finalize visual design before proceeding.

---

## October 21st, 2025

**Attendees:** Graeme, Luke, Sriman, Kouta, Artem, Tolu

**Agenda:** Progress updates and task assignments for the group project part 2.

### Discussion & Action Items:

* Last week Tolu & Artem added user story features to the project board and added views.
* Graeme created wiki & added everything to wiki.
* Luke and Sriman created the CRC cards for all the classes we are planning to implement.
* Kouta completed the UI mockups.

### Next Steps:

* Decide feature implementation priority.
* Begin building app.

---

## October 28th, 2025 — Pre-Lab Delegation

**Attendees:** Luke, Kouta, Sriman, Artem, Graeme, Tolu

### Availability:

* **Luke, Kouta, Sriman:** Busy until next week Tuesday
* **Artem:** Free after Thursday
* **Graeme:** Midterms until Nov 7
* **Tolu:** ?

### Discussion & Action Items:

* Need to start working on the basic app model — `Event`, `EventManager`, `Waitlist` models.
* Make User & Organizer view (conditional add event button for simplicity) — **(Artem, Tolu by Tuesday)**
* User & EventAdministrator models

  * US 02.02.03
  * US 01.02 / 3 / 4.01 — **(Luke, Kouta, Sriman)**
* Fill out the User & EventAdministrator models from the CRC cards.
* Check over missing user stories on Wednesday.

### Notes:

* Deliverable 2 - Follow Google Java style guide.
* Deliverable 3 - Remember to document code.
* Deliverable 4 - Please implement test cases with Espresso before commencing any implementation (TDD).
* Deliverable 5 - Document important implemented classes (`Event`, `User`, `EventManager`, `Waitlist`, etc.) with UML.
* Deliverable 6 - Update statuses on user stories when claiming and after completing a task.
* Deliverable 8 - We will assign user stories during meeting minutes such as this one.

### User Stories:

**User:**

* US 01.01.01 – As a user, I want to see all available events. *
* US 01.02.01 – As a user, I want to create a profile/account by providing my personal information.
* US 01.03.01 – As a user, I want to enter or leave the waiting list for any event. *
* US 01.07.01 – As a user, I want to see how many users are in a waiting list for an event. *

**Organizer:**

* US 02.01.01 – As an organizer, I want to create an event admin account.
* US 02.02.01 – As an organizer, I want to create events. *
* US 02.02.03 – As an organizer, I want to manage and edit event details. *
* US 02.05.02 – As an organizer, I want to see how many people are on the waitlist. *

**Admin:**

* US 03.02.01 – As an admin, I want to delete inappropriate events. *
* US 03.03.01 – As an admin, I want to view event and user details.

**Note:** User stories marked with * are for next Tuesday.

### Administrative (Graeme):

* Assign Artem, Tolu on GH issues for those starred user stories.
* Setup GitHub Actions for repo.

---

## November 4th, 2025

**Attendees:** Luke, Kouta, Sriman, Artem, Graeme, Tolu

### Notes:

* Login, Sign-Up implemented by Artem and Tolu.
* Artem experienced a Firebase issue — will resolve.
* Kouta will work on view now that the model is done.
* Graeme & Sriman now available to work on CI issues and remaining user stories.
* Sriman has an exam Thursday; others can cover.
* Prof requires half of the user stories completed by halfway point.
* Added 2 more user stories to meet that requirement.
* Kouta, Luke, Graeme, and Sriman will finish remaining tasks.

---

## November 18th, 2025

**Attendees:** Graeme, Luke, Sriman, Kouta, Artem, Tolu

### Agenda:

* Fill out peer review form.
* Add comments & tests (minimum 2–3 per class; core features must be tested).
* Part 4 requirements must meet bare minimum to avoid deductions.
* Final demo: exactly 5 minutes + 1 minute of questions (professional, business‑pitch style). Everyone must be present.
* Merge everything into main.
* Add UI indicator or pop‑up showing organizer vs attendee status.
* Implement in‑app notifications rather than email/text.

---

## November 25th, 2025

**Attendees:** Graeme, Luke, Sriman, Kouta, Artem, Tolu

### Agenda:

* Demo shortened to 3 minutes.
* Prepare questions for Sushi to avoid outside questions.
* Plan meeting later in week to finish functionality.
* Need both Android and code tests.
* Tests should be small and cover specific mechanics; cover most functionality.
* Must fully meet Part 4 requirements due to bonus in Part 3.
* Ensure all user stories function.
* Sushi will confirm required user stories with prof.

### Feedback to Address (Sushi):

* Added more issues to milestone — good.
* Codebase generally good; some unused variables expected.
* Documentation: Clear naming, some comments; a few classes missing introductory comments.
* Tests: Good CI pipeline, but insufficient test coverage. Should add tests per class or per implemented user story to prevent regressions.

### Additional Notes:

* Everyone must speak in demo.
* Demo must be delivered as a sales pitch.

---

## November 28th, 2025

**Attendees:** Graeme, Luke, Sriman, Kouta, Artem, Tolu

### Agenda:

* Reviewed required user stories on CMPUT 301 project page.
* Implemented most required user stories.
* Work session.

### To‑Do:

* Unit testing for implemented user stories / fill remaining tests.
* UML diagrams for OO design.
* Javadocs & documentation for classes and public methods.
* Mockups & storyboard update (Kouta).
* Update GitHub project user stories with completion status.
* Demo dry run in ETLC lab room