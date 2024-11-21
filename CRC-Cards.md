

| **Class: AdminActivity**  |                      |
|---------------------------|----------------------|
| **Responsibilities**      | **Collaborators**   |
| - handle main functions of admin        | - To be determined. |
| - manage navigability between admin pages |  |

| **Class: OrganizerActivity**  |                      |
|-------------------------------|----------------------|
| **Responsibilities**          | **Collaborators**   |
| - Manage organizer navigation. | OrganizerHomeFragment |
| - Launch event creation screen. | OrganizerEventCreateActivity |
| - Display profile page.         | OrganizerProfilePageFragment |
|                               | OrganizerEventAdapter |


| **Class: OrganizerEventAdapter**  |                      |
|-----------------------------------|----------------------|
| **Responsibilities**              | **Collaborators**    |
| - Bind event data to the UI.      | EventModel           |
| - Handle event edit/view actions. | OrganizerHomeViewEventActivity |
|                                   | OrganizerHomeEditEventActivity |
|                                   | OrganizerEventViewHolder |



| **Class: OrganizerEventCreateActivity**  |                      |
|------------------------------------------|----------------------|
| **Responsibilities**                     | **Collaborators**     |
| - Manages UI for event creation, including form input, poster upload, and date/time selection..         | OrganizerEventAdapter |
|  - Validates inputs and saves event data to Firebase.   | OrganizerEventViewHolder |
|   - Handles navigation and user interactions for creating events.          | EventModel            |


| **Class: OrganizerEventViewHolder**      |                      |
|------------------------------------------|----------------------|
| **Responsibilities**                     | **Collaborators**     |
| - Bind event data and handle button actions. | OrganizerEventAdapter |




| **Class: OrganizerHomeEditEventActivity**  |                      |
|--------------------------------------------|----------------------|
| **Responsibilities**                       | **Collaborators**     |
| - Allow organizer to edit event details.   | EventModel           |
| - Handle poster update and image picker.   | OrganizerEventAdapter |
| - Save event changes to Firestore.         | OrganizerActivity    |
| - Validate form inputs.                    |           |



| **Class: OrganizerHomeFragment**           |                      |
|--------------------------------------------|----------------------|
| **Responsibilities**                       | **Collaborators**     |
|  -  display home screen for organizer                                 | OrganizerEventAdapter |
|   - load events from firestore                                       | EventModel    |



| **Class: OrganizerHomeViewEventActivity**  |                     |
|--------------------------------------------|---------------------|
| **Responsibilities**                       | **Collaborators**   |
| - Load and display event data              | EventModel          |
| - View and manage waiting list             | MapsActivity              |
| - View selected and non-selected users     | QRCodeActivity                    |
| - View accepted users                      |                     |
| - Navigate to MapsActivity                 |     |
| - Navigate to QRCodeActivity               |   |


| **Class: OrganizerProfile**               |                     |
|--------------------------------------------|---------------------|
| **Responsibilities**                       | **Collaborators**   |
| - Store organizer's personal details       |      OrganizerProfilePageFragment               |
| - store user profile picture               |                     |



| **Class: OrganizerProfilePageFragment**         |                                |
|-------------------------------------------------|--------------------------------|
| **Responsibilities**                            | **Collaborators**              |
|   - display organizer personal details  |  OrganizerProfile                              |
|  - handle data retrieval from firestore                                              |                                |



| **Class: QRCodeActivity**  |                      |
|----------------------------|----------------------|
| **Responsibilities**        | **Collaborators**     |
| - generate QR code              |  OrganizerHomeViewEventActivity                    |
| - hash and store data in firestore    |                      |




| **Class: Camera2Helper**  |                      |
|---------------------------|----------------------|
| **Responsibilities**       | **Collaborators**     |
|  - handle camera functionality/intialization                          |     Camera2Preview                 |

| **Class: Camera2Preview** |                      |
|---------------------------|----------------------|
| **Responsibilities**       | **Collaborators**     |
| - Render the preview      | Camera2Helper        |
|                           | CameraFragment       |



| **Class: CameraFragment** |                      |
|---------------------------|----------------------|
| **Responsibilities**      | **Collaborators**     |
| - UI for camera fragment  | Camera2Preview         |



| **Class: QRScannerActivity** | |
|------------------------------|-----------------------------|
| **Responsibilities**         | **Collaborators**           |
| -  open camera and display                            | Camera2Helper            |
| -  handle QR code scanning                            |  Camera2Preview       |
| -  handle camera permissions and initializatoin                           |          |




| **Class: EventsFragment**      |                             |
|---------------------------------|-----------------------------|
| **Responsibilities**            | **Collaborators**           |
| - display list of registered events                            |   EventModel                    |
|                              | UserEventAdapter                            |

| **Class: EventsViewModel**      |                             |
|---------------------------------|-----------------------------|
| **Responsibilities**            | **Collaborators**           |
| - Manage event-related data     |          UserEventAdapter                   |

| **Class: UserEventAdapter**  |                      |
|------------------------------|----------------------|
| **Responsibilities**          | **Collaborators**     |
| -  handle user interaction with events                            | EventModel            |
| -                              | UserEventViewHolder               |
| -                              | UserEventDetailActivity |

| **Class: UserEventDetailActivity**  |                      |
|------------------------------|----------------------|
| **Responsibilities**          | **Collaborators**     |
| -  display or update event details                       | EventViewModel        |
| -  accept/decline invitation                           |          |
| -  view user status                            | |

| **Class: HomeFragment**  |                      |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - Display a list of events for user homepage| EventModel |
| | UserHomeAdapter |



| **Class: UserEventViewHolder**  |                      |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - hold views for event items | UserEventAdapter |
| - initialize views for event | EventModel |



| **Class: UserHomeAdapter**  |                      |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - bind event data to corresponding views| EventModel |
| - display a list of events| UserHomeViewHolder |
| | UserHomeDetailActivity |

| **Class: UserHomeDetailActivity**  |                      |
|--------------|-------------------------|
| **Responsibilities** | **Collaborators**      |
| - display event details | EventModel |
| - handle and validate registration logic  | UserEventAdapter |

| **Class: ProfileFragment** |                                        |
|----------------------------|----------------------------------------|
| **Responsibilities**        | **Collaborators**                      |
| - display user profile info | User |
| - let user to edit profile info | ProfileViewModel |
| - handle and validate user input | |


| **Class: ProfileViewModel**  |                                        |
|------------------------------|----------------------------------------|
| **Responsibilities**          | **Collaborators**                      |
| - manage ui related data for profile view| User |
| | ProfileFragment |
                                
                                


| **Class: User** | |
|-----------------|---------------------------|
| **Responsibilities** | **Collaborators** |
| - store user personal details  | ProfileFragment |
| | UserActivity|


| **Class: UserActivity** | |
|-------------------------|---------------------------|
| **Responsibilities** | **Collaborators** |
| - initialize main activity layout | User |
| - handle navigation between fragments| |



| **Class: EventModel** | |
|-----------------------|----------------------------|
| **Responsibilities** | **Collaborators** |
| - store and manage event related data  | UserEventAdapter|


| **Class: MainActivity** | |
|-------------------------|----------------------------|
| **Responsibilities**     | **Collaborators** |
| - handle app functionality  | UserActivity|
| - perform lotteries . | OrganizerActivity |
| - handle notifications | AdminActivity|

| **Class: MapsActivity**   |  |
|---------------------------|----------------------------|
| **Responsibilities**       | **Collaborators**          |
| - Initialize and display map. | EventModel |
| - Add markers on map.         | |






