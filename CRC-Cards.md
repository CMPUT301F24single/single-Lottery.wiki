 | **Class:**  |  User                    |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Manage personal information           | Entrant  |
| - View event details                    | Organizer  |
| - Identification by device              | Administrator |
|                                          | Event  |
|                                          | Profile  |

| **Class:**   | Entrant                 |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Accept/decline/leave events           | Event   |
|                                          | Waitlist/Pool   |

| **Class:**   | Organizer               |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Create/delete events                  | Event    |
| - Manage waiting lists                  | Facility   |
| - Manage event details                  | Entrant   |
| - Send notifications to entrants        | Waitlist/Pool |
| - View entrants and their locations     |           |

| **Class:**   | Administrator           |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Remove events/details                 | Event    |
| - Browse events, profiles, images       | Profile  |
| - Remove facilities                     | Facility  |
|                                          | Entrant  |
|                                          | Organizer  |

| **Class:**   | Event                   |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Store event details                   | Facility   |
| - Generate a QR code                    | Organizer  |
|                                          | Entrant   |
|                                          | Administrator  |
|                                          | Waitlist/Pool   |

| **Class:**   | Waitlist/Pool           |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Add/remove entrants                   | Entrant   |
| - Handle lottery-style selection        | Event     |
| - Notify entrants upon draw             | Organizer |
| - Manage entrant details                |           |

| **Class:**   | Profile                 |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Store user personal information       | User      |
| - Let users update profile              |           |

| **Class:**   | Facility                |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Store facility details (location, name, events)| Event      |
|                                          | Organizer  |
|                                          | Administrator |

| **Class:**   | Notification System     |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Manage and send notifications         | Entrant  |
|                                          | Organizer  |
|                                          | Administrator  |

| **Class:**   | Security and Error Handling |
|--------------|-----------------------------|
| **Responsibilities** | **Collaborators**      |
| - Handle security tasks                   | User     |
| - Data protection and error detection     | Event    |
| - Respond to issues                       | Administrator  |
|                                           | Organizer  |
|                                           | Entrant  |