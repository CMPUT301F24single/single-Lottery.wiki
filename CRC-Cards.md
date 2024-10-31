 | **Class: User**  |                      |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Manage personal information           | Entrant  |
| - View event details                    | Organizer  |
| - Identification by device              | Administrator |
|                                          | Event  |
|                                          | Profile  |

| **Class: Entrant**   |                  |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Accept/decline/leave events           | Event   |
|                                          | Waitlist  |

| **Class: Organizer**   |              |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Create/delete events                  | Event    |
| - Manage waiting lists                  | Facility   |
| - Manage event details                  | Entrant   |
| - Send notifications to entrants        | Waitlist |
| - View entrants and their locations     |           |

| **Class: Administrator**   |         |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Remove events/details                 | Event    |
| - Browse events, profiles, images       | Profile  |
| - Remove facilities                     | Facility  |
|                                          | Entrant  |
|                                          | Organizer  |

| **Class: Event**   |                  |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Store event details                   | Facility   |
| - Generate a QR code                    | Organizer  |
|                                          | Entrant   |
|                                          | Administrator  |
|                                          | Waitlist  |

| **Class: Waitlist**   |           |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Add/remove entrants                   | Entrant   |
| - Handle lottery-style selection        | Event     |
| - Notify entrants upon draw             | Organizer |
| - Manage entrant details                |           |

| **Class: Profile**   |                 |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Store user personal information       | User      |
| - Let users update profile              |           |

| **Class: Facility**   |               |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Store facility details (location, name, events)| Event      |
|                                          | Organizer  |
|                                          | Administrator |

| **Class: Notification System**   |     |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Manage and send notifications         | Entrant  |
|                                          | Organizer  |
|                                          | Administrator  |

| **Class: Security and Error Handling**   | |
|--------------|-----------------------------|
| **Responsibilities** | **Collaborators**      |
| - Handle security tasks                   | User     |
| - Data protection and error detection     | Event    |
| - Respond to issues                       | Administrator  |
|                                           | Organizer  |
|                                           | Entrant  |

| **Class: Notification**  |                      |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**     |
| - Contain the notification message that is to be sent | Notification System |
|                          | Event                |

---

| **Class: MainActivity**  |                      |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**     |
| - Handle main user interface and navigation within app | Entrant         |
|                          | Organizer            |
|                          | Administrator        |
|                          | Event                |

---

| **Class: QRCode**       |                      |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**     |
| - Generate a QR code that leads to event page | Event         |
|                          | Organizer            |
|                          | Entrant              |

---

| **Class: QRCodeScanner** |                      |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**     |
| - Allow entrant to scan QR and redirect them to event details page | QRCode         |
|                          | Entrant              |
|                          | Event                |

---

| **Class: Database**      |                      |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**     |
| - Store all data in Firebase that must be saved such as waiting lists, profiles, events, images, etc. | User       |
|                          | Event                |
|                          | Profile              |
|                          | Waitlist/Pool        |
|                          | Facility             |
|                          | QRCode               |
|                          | Image                |

---

| **Class: ImageList**     |                      |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**     |
| - Manage upload and storage of images | Event        |
|                          | Profile              |
|                          | Administrator        |

---

| **Class: Map**           |                      |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**     |
| - Allow the geolocation functionality for events | Event          |
|                          | Organizer            |
|                          | User                 |
