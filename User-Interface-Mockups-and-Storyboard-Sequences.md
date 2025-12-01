# 🧭 User Interface Mockups and Storyboard Sequences

This section presents the **visual design** and **user flow** of the application.  
Each diagram references relevant user stories from the [Product Backlog](./Product-Backlog).

---

## 🪟 Main Interface Mockups

### Login Page
![Login Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/ec5b65df1a16d8d1e83f54113d24c92bcf1edb72/doc/wiki-images/Screenshot%20from%202025-12-01%2015-20-20.png)

**Description:** Allows users to log in to use the app OR redirects them to sign up and create an account.

### Home Page
![Home Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/e57f867167c0a132dcfaf940bddaf03154fb73fb/doc/wiki-images/home.jpg)
![Home Page w Filters](https://github.com/CMPUT301F25clankr/robotic-events/blob/e57f867167c0a132dcfaf940bddaf03154fb73fb/doc/wiki-images/home-filter.jpg)
![Home Page QR Scanner](https://github.com/CMPUT301F25clankr/robotic-events/blob/7861b8b8f7174c369c297fe7f80354564fb85795/doc/wiki-images/home-qr-scan.jpg)

**Description:**  
Events home page - users and organizers open the app to this page. Users can view a list of events, search particular events, or filter by distance, date, time, or category. Users can click on any event block to see the event details page, where they can sign up. 
Users can also navigate to their profile, create a new event, or register for an event by QR code.   

**User Stories:** 
1.01.03, 1.01.04, 1.06.01

### Event Details Page (User)
![Event Details Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/3b349501ae6eee8f9a6baf809c3cb70b2e03e44f/doc/wiki-images/events-join.jpg)
![Event Details Page (in waiting list)](https://github.com/CMPUT301F25clankr/robotic-events/blob/3b349501ae6eee8f9a6baf809c3cb70b2e03e44f/doc/wiki-images/events-leave.jpg)
![Event Details Page (selected)](https://github.com/CMPUT301F25clankr/robotic-events/blob/0ca8bbdcde1ba20990a98fc063888d739274538c/doc/wiki-images/event-selected.jpg)

**Description:**  
Event details page - users and organizers can navigate here from the home page by clicking on the given event. Everyone can see the details of an event. Users can sign up for or remove themselves from the waiting list. If a user is selected from the waiting list, they can choose to accept or decline the invitation.

**User Stories:**
1.01.01, 1.01.02, 1.05.02, 1.05.03, 1.05.04, 1.06.02

### Profile/Settings Page (User)
![Profile/Settings Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/d4881447a4a4b4f643a40a40591cf192d51be806/doc/wiki-images/profile.jpg)
![Event History Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/60680825e2ba6daff1b7ab87f5575361a03d5fe9/doc/wiki-images/event-history.jpg)

**Description:**  
Profile page. Users can add and edit personal information. They can also toggle notifications. From here, they can view all their past events. The Event history page contains a list of all events the user has registered for and their status wrt. the events, such as whether they were accepted or rejected.

**User Stories:**
1.02.02, 1.02.03, 1.02.04, 1.04.03

### Event + QR Code Dialog (Organizer)
![Event Creation Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/ec5b65df1a16d8d1e83f54113d24c92bcf1edb72/doc/wiki-images/Screenshot%20from%202025-12-01%2015-42-11.png)
![QR Code Download Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/ec5b65df1a16d8d1e83f54113d24c92bcf1edb72/doc/wiki-images/Screenshot%20from%202025-12-01%2015-35-50.png)

**Description:**  
A page for organizers to create events. Organizers can edit information about the event, including the name, event poster, registration period, and waiting list cap. 

**User Stories:**
2.01.01, 2.01.03, 2.02.03, 2.03.01, 2.04.01, 2.05.02

### Event Details/Portal + Waiting List and Enrollment List (Organizer)
![Event Portal](https://github.com/CMPUT301F25clankr/robotic-events/blob/ec5b65df1a16d8d1e83f54113d24c92bcf1edb72/doc/wiki-images/Screenshot%20from%202025-12-01%2015-34-42.png)
![Waiting List Viewer + Map](https://github.com/CMPUT301F25clankr/robotic-events/blob/8727b53af9413aab141a65343b065d851dad9695/doc/wiki-images/waiting-list.jpg)
![Entrant List Viewer](https://github.com/CMPUT301F25clankr/robotic-events/blob/ec5b65df1a16d8d1e83f54113d24c92bcf1edb72/doc/wiki-images/Screenshot%20from%202025-12-01%2015-39-32.png)

**Description:**  
The event list page is the specialized event list page for organizers, offering entrypoints to each event portal for all events owned by the organizer. The organizer can edit their event name and poster, in addition to navigating to the waiting and enrollment lists. The waiting and enrollment lists will allow the organizer to send notifications to a selection (or all) waitlisted, cancelling, or enrolled entrants.

**User Stories:**
2.02.01, 2.02.02, 2.06.01, 2.06.02, 2.06.03, 2.06.04, 2.06.05, 2.07.01, 2.07.02

### Admin Pages
![Admin Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/676490ca7ab1bc040577f0c070e7f953cee16242/doc/wiki-images/admin-panel-main.jpg)
![Admin Event List](https://github.com/CMPUT301F25clankr/robotic-events/blob/676490ca7ab1bc040577f0c070e7f953cee16242/doc/wiki-images/admin-event-list.jpg)
![Admin Profile List](https://github.com/CMPUT301F25clankr/robotic-events/blob/676490ca7ab1bc040577f0c070e7f953cee16242/doc/wiki-images/admin-profile-list.jpg)
![Admin Image List](https://github.com/CMPUT301F25clankr/robotic-events/blob/ec5b65df1a16d8d1e83f54113d24c92bcf1edb72/doc/wiki-images/Screenshot%20from%202025-12-01%2015-23-51.png)
![Admin Organizer List](https://github.com/CMPUT301F25clankr/robotic-events/blob/676490ca7ab1bc040577f0c070e7f953cee16242/doc/wiki-images/admin-organizers-list.jpg)
![Admin Organizer Notification History](https://github.com/CMPUT301F25clankr/robotic-events/blob/676490ca7ab1bc040577f0c070e7f953cee16242/doc/wiki-images/admin-notif-logs.jpg)

**Description:**  
Admin console accessible from home by admins only. The portal navigates to various lists where admins can browse and remove content. Admins can also ban organizers and remove profiles.

### Notification Page (User/Organizer)
![Notif Page](https://github.com/CMPUT301F25clankr/robotic-events/blob/ec5b65df1a16d8d1e83f54113d24c92bcf1edb72/doc/wiki-images/Screenshot%20from%202025-12-01%2015-42-55.png)

**Description:**
Allows users to see if they've been accepted to an event. Organizers will also be notified when the first person signs up to the waitlist for their event.
   

**User Stories:** 
3.01.01, 3.02.01, 3.03.01, 3.04.01, 3.05.01, 3.06.01, 3.07.01, 3.08.01

***

## 🎬 Storyboard Sequences

Below is the storyboard diagram detailing transitions between pages and their states.

**Google Drawing:** https://docs.google.com/drawings/d/1EGR-XC6Bnp__wbRPzucV5goFizt_hJ19yC_6rsnCS7k/edit?usp=sharing 

![Project Storyboard](https://github.com/CMPUT301F25clankr/robotic-events/blob/329176e1f5c1efd8ed7cf33272fb999d83a8c7ea/doc/wiki-images/301%20Page%20Mockups(1).svg) - Updated Dec 1, 2025 at 15:46 MST

---

## 🧰 Tools Used

Mockups and storyboards were created using **Figma**, **Google Drawings**.  
All diagrams are embedded as images and stored within the repository.
