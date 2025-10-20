# Object-Oriented Analysis (CRC Cards)

## Event
This class holds all the data for a single event.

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