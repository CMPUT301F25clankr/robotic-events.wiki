Here are CRC cards for important entities in robotic-events.
These cards were aligned with our team's own user stories as well as the [user stories provided on the CMPUT 301 site](https://ualberta-cmput301.github.io/projects/project_problem_descr.html) ([Project, Part 2, Deliverable 3 - Object Oriented Analysis](https://ualberta-cmput301.github.io/projects/project_part2.html))

## Class: User

| Responsibilities | Collaborators |
| :--- | :--- |
| Create and manage profile (name, email, phone, location) | EventManager (to browse/filter/view events) |
| View all events | Waitlist (to join/leave) |
| View event details | LotterySystem (for selection) |
| View past event history that user was enrolled in | NotificationService (for email/SMS updates) |
| Filter events (by location, distance, date, time, category, price) | RecommendationEngine (for event suggestions) |
| Register for events via QR code or event page | UserAccountService (for profile creation/deletion) |
| Join or leave event waitlists | |
| Accept or decline event invitations | |
| Delete or update profile | |
| Opt in/out of notifications and suggestions | |
| Receive notifications (selection, re-entry, suggestions) | |
| Receive personalized event recommendations | |

## Class: EventAdministrator

| Responsibilities | Collaborators |
| :--- | :--- |
| Create an administrator account | Event (to create/manage) |
| Create and manage events (name, details, dates, limits) | Waitlist |
| Generate QR codes for events | LotterySystem |
| Adjust event capacity and attendee limits | NotificationService |
| Add registration periods for events |AppAdministrator (for reports or disciplinary actions |
| Cancel or edit events (details, dates) | EventManager |
| View attendees and their contact information | |
| Choose selection system (lottery or first-come-first-serve) | |
| View and manage waitlists (see count, remove attendees) | |
| Receive notifications when attendees join/leave | |
| Restrict event to a certain geographic area | |
| Report attendees violating rules | |

## Class: AppAdministrator / Moderator

| Responsibilities | Collaborators |
| :--- | :--- |
| Ban users from the app | User |
| Delete inappropriate events | EventAdministrator |
| Delete inappropriate posters/images in events | EventManager |
| View users and event admins’ details | BillingService |
| Manage billing (charge per event or per attendee) | |
| Oversee system health and rule enforcement | |

## Class: Event

| Responsibilities | Collaborators |
| :--- | :--- |
| Store event details (title, description, time, date, category, location, limit) | EventAdministrator |
| Maintain list of attendees | Waitlist |
| Maintain waiting list | LotterySystem |
| Maintain optional poster/image for event | EventManager |
| Manage registration periods during which users can register for the event | |
| Generate and store QR code | |
| Track current capacity and status (active, cancelled) | |
| Handle updates to details | |

## Class: EventManager

| Responsibilities | Collaborators |
| :--- | :--- |
| Retrieve and display all events | User |
| Support filtering and searching (by category, date, distance, etc.) | EventAdministrator |
| Connect users to events for registration | Event |
| Provide access to events for administrators (deletion, modification) | Recommendation Engine |
| Manage event data between administrators and users | |

## Class: Waitlist

| Responsibilities | Collaborators |
| :--- | :--- |
| Manage users waiting for an event | User |
| Add/remove users to/from the waitlist | Event |
| Track queue position and count | LotterySystem |
| Trigger notifications for user and admin changes | NotificationService |
| Handle automatic re-entry when spots open up | |

## Class: LotterySystem

| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly select users from waitlists for available spots | Waitlist |
| Notify users of results (selected/not selected) | Event |
| Automatically re-enter users if new spots open up | NotificationService |
| Handle both lottery and first-come-first-serve modes | User |

## Class: NotificationService

| Responsibilities | Collaborators |
| :--- | :--- |
| Send email or SMS notifications to users and admins | User |
| Manage opt-in/opt-out preferences | EventAdministrator |
| Notify users about selection, re-entry, suggestions | Waitlist |
| Notify admins of waitlist and attendee changes | LotterySystem |
| | Recommendation Engine |

## Class: RecommendationEngine

| Responsibilities | Collaborators |
| :--- | :--- |
| Suggest events based on user profile/interests | User |
| Send recommendations via app or email | EventManager |
| Respect user preferences (opt-out option) | NotificationService |

## Class: BillingService

| Responsibilities | Collaborators |
| :--- | :--- |
| Charge event administrators (per event or per attendee) | AppAdministrator |
| Track payment status | EventAdministrator |
| Integrate with app administrator dashboard | |