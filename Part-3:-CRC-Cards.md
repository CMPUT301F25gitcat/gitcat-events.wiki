# Object-Oriented Analysis (CRC Cards)

---
## Event
**Description:** This class holds all the data for a single event.

| Responsibilities | Collaborators |
| :--- | :--- |
| Know its details (Name, Description, Date/Time) | |
| Know its attendee capacity ("Places Available") | |
| Know its event poster (image URL) | |
| Know its registration deadline ("Event Raffle on...") | |
| Know its organizer ("Event Organizer: ...")|`Profile`|
| Know its associated QR code data |`QRCode`|
| Maintain the list of entrants on the waiting list | `Profile`|
| Maintain the list of accepted attendees | `Profile`|
| Get the count of entrants on the waiting list| |
| Add a user to the waiting list (Enter Raffle) | `Profile`|
| Remove a user from the waiting list (Leave Raffle) | `Profile`|
| Move a user from waiting list to accepted (Sign Up)| `Profile`|
| Remove a user from accepted list (Withdraw) |`Profile`|

---

## Profile
**Description:** This class represents a user (Entrant, Organizer, or Admin) and holds their personal information and event history.

| Responsibilities | Collaborators |
| :--- | :--- |
| Know its personal info (Unique Username, Name, Email, Phone) ||
| Know its role (Entrant, Organizer, Admin) | |
| Know its device ID (for automatic sign-in) |  |
| Update its personal info | |
| Maintain history of events joined | `Event` |
| Maintain event-specific notification settings | `Event` |
| Know general notification settings | |
| Delete its own account data | `FirebaseManager` |

---

## QRCode
**Description:** This class represents the QR code linked to an event. It stores the data that links a scan to a specific event.

| Responsibilities | Collaborators |
| :--- | :--- |
| Know the ID of the Event it links to | `Event` |
| Store the unique scannable data (e.g., a URL or string) | |


---

## EventController
**Description:** This class manages the lifecycle of `Event` objects (creating, reading, updating, deleting). It coordinates between the user's actions and the database.

| Responsibilities | Collaborators |
| :--- | :--- |
| Create a new Event and save it to the database | `Event`, `FirebaseManager` |
| Get a specific Event by its ID (to show details) | `Event`, `FirebaseManager` |
| Get an Event by its QRCode data (for scanning) | `Event`, `QRCode`, `FirebaseManager` |
| Get a list of all browseable Events (for Home screen) | `Event`, `FirebaseManager` |
| Update an Event's details | `Event`, `FirebaseManager` |
| Delete an Event (Admin only) | `Event`, `FirebaseManager` |
| Upload an event poster image | `FirebaseManager` |
| Generate and assign a QRCode for an Event | `Event`, `QRCode` |


---

## LotteryController
**Description:** This class handles the core business logic of the lottery.

| Responsibilities | Collaborators |
| :--- | :--- |
| Get the waiting list for a specific `Event` | `Event`, `FirebaseManager` |
| Randomly select N entrants from the waiting list ("Run Raffle") | `Event`, `Profile` |
| Notify selected entrants (winners) | `NotificationController` |
| Notify non-selected entrants (losers) | `NotificationController` |
| Handle an entrant accepting an invitation ("Sign Up") | `Event`, `Profile`, `FirebaseManager` |
| Handle an entrant declining an invitation ("Decline") | `Event`, `Profile`, `FirebaseManager` |
| Draw a replacement entrant from waiting list (to "Fill Gaps") | `Event`, `Profile`, `NotificationController` |
| Handle an accepted entrant withdrawing from event | `Event`, `Profile`, `FirebaseManager` |

---

## FirebaseManager
**Description:** This class is responsible for all direct communication with the Firebase backend (Firestore database and Storage). 

| Responsibilities | Collaborators |
| :--- | :--- |
| Save a record (like an Event or Profile) to Firestore | `Event`, `Profile` |
| Load a specific record from Firestore by its ID |  |
| Load a list of records from Firestore | |
| Update a record in Firestore |  |
| Delete a record from Firestore | `Event`, `Profile` |
| Upload a file to Firebase Storage | |
| Get a file's download URL from Firebase Storage | |


---

## NotificationController
**Description:** This class manages sending push notifications or other alerts to users. It is called by other controllers (like `LotteryController`) after an action is completed.

| Responsibilities | Collaborators |
| :--- | :--- |
| Send a notification to a specific Profile | `Profile` |
| Send a notification to a list of Profiles | `Profile` |
| Send a notification to all entrants on an Event's waiting list | `Event`, `Profile` |
| Log notifications sent (for Admin review) | `FirebaseManager` |
