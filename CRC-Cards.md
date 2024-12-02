

| **Class: AdminActivity** |                    |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**   |
| - handle main functions of admin        | - AdminEventFragment |
| - Manage bottom navigation | - AdminOrganizerFragment |
| - Handle navigation between admin pages | - AdminUserFragment |
| - Provide return to home functionality | - AdminFacilityFragment |
|                          | - MainActivity |
|

| **Class: AdminEventAdapter** |                    |
|----------------------------|----------------------|
| **Responsibilities**       | **Collaborators**   |
| - Bind event data to the UI | - EventModel |
| - Process event view button clicks | - AdminEventDetailActivity |
| - Display event information | |
|

| **Class: AdminEventDetailActivity** |                    |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**   |
| - Display event details | - EventModel |
| - Handle event deletion | - FirebaseFirestore |
| - Manage QR code operations | - FirebaseStorage |
| - Process back navigation | - Glide     |
| - Delete event related files |         |
|

| **Class: AdminEventFragment** |                    |
|------------------------------|----------------------|
| **Responsibilities**         | **Collaborators**   |
| - Display events list | - AdminEventAdapter |
| - Load event data | - EventModel |
| - Handle event item clicks | - FirebaseFirestore |
| - Provide list decoration | |
|

| **Class: AdminFacilityFragment** |                    |
|----------------------------------|----------------------|
| **Responsibilities**             | **Collaborators**   |
| - Display facility list | - AdminFacilityAdapter |
| - Manage facility deletion | - FirebaseFirestore |
| - Load facility data | - EventModel |
| - Handle facility-event associations | |
| - Update facility view | |

| **Class: AdminFacilityAdapter** |                    |
|--------------------------------|----------------------|
| **Responsibilities**           | **Collaborators**   |
| - Display facilities and their events | - FirebaseFirestore |
| - Handle facility deletion | - AdminFacilityFragment |
| - Manage facility item views | |
| - Update facility list | |

| **Class: AdminLoginActivity** |                    |
|------------------------------|----------------------|
| **Responsibilities**         | **Collaborators**   |
| - Handle admin authentication | - FirebaseFirestore |
| - Validate admin credentials | - AdminActivity |
| - Navigate to admin main screen | - MainActivity |
| - Manage login form | |

| **Class: AdminOrganizerAdapter** |                    |
|--------------------------------|----------------------|
| **Responsibilities**           | **Collaborators**   |
| - Display organizer list items | - EventModel |
| - Handle organizer item clicks | - AdminOrganizerDetailActivity |
| - Bind organizer data to views | |

| **Class: AdminOrganizerDetailActivity** |                    |
|----------------------------------------|----------------------|
| **Responsibilities**                    | **Collaborators**   |
| - Display organizer profile details | - FirebaseFirestore |
| - Manage avatar and profile deletion | - FirebaseStorage |
| - Handle profile image operations | - Glide |
| - Update organizer information | |

| **Class: AdminOrganizerFragment** |                    |
|----------------------------------|----------------------|
| **Responsibilities**             | **Collaborators**   |
| - Display list of organizers | - AdminOrganizerAdapter |
| - Load organizer data | - EventModel |
| - Handle organizer selection | - FirebaseFirestore |
| - Navigate to organizer details | |

| **Class: AdminUserAdapter** |                    |
|----------------------------|----------------------|
| **Responsibilities**       | **Collaborators**   |
| - Display user list items | - EventModel |
| - Handle user item clicks | - AdminUserDetailActivity |
| - Bind user data to views | |

| **Class: AdminUserDetailActivity** |                    |
|------------------------------------|----------------------|
| **Responsibilities**               | **Collaborators**   |
| - Display user profile details | - FirebaseFirestore |
| - Manage user avatar and profile | - FirebaseStorage |
| - Handle profile deletion | - EventModel |
| - Process avatar updates | |

| **Class: AdminUserFragment** |                    |
|-----------------------------|----------------------|
| **Responsibilities**        | **Collaborators**   |
| - Display list of users | - AdminUserAdapter |
| - Load user data | - EventModel |
| - Handle user selection | - FirebaseFirestore |
| - Navigate to user details | |

| **Class: OrganizerActivity**  |                      |
|-------------------------------|----------------------|
| **Responsibilities**          | **Collaborators**   |
| - Manage organizer navigation. | OrganizerHomeFragment |
| - Launch event creation screen. | OrganizerEventCreateActivity |
| - Display profile page.         | OrganizerProfilePageFragment |
|                               | OrganizerEventAdapter |

| **Class: NotificationActivity** |                    |
|--------------------------------|----------------------|
| **Responsibilities**           | **Collaborators**   |
| - Create notification channels | - Notification |
| - Send system notifications | - NotificationManager |
| - Handle notification types | |
| - Manage notification IDs | |

| **Class: Notification** |                    |
|------------------------|----------------------|
| **Responsibilities**   | **Collaborators**   |
| - Store notification title | - NotificationActivity |
| - Store notification message | |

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

| **Class: OrganizerQRCode**  |                      |
|----------------------------|----------------------|
| **Responsibilities**        | **Collaborators**     |
| - Generate and manage QR codes for events | - FirebaseFirestore |
| - Store QR codes in Firebase Storage | - FirebaseStorage |
| - Handle QR code regeneration | - OrganizerHomeViewEventActivity |
| - Display QR codes using Glide | - Glide |
| - Manage QR code metadata | |                      |

| **Class: QRScannerActivity** |                    |
|-----------------------------|----------------------|
| **Responsibilities**        | **Collaborators**   |
| - open camera and display  | - Camera2Helper |
| - handle QR code scanning  | - Camera2Preview |
| - handle camera permissions and initialization | |
|


| **Class: EventsFragment** |                    |
|--------------------------|----------------------|
| **Responsibilities**     | **Collaborators**   |
| - display list of registered events | - EventModel |
|                         | - UserEventAdapter |
|

| **Class: UserEventAdapter** |                    |
|---------------------------|----------------------|
| **Responsibilities**      | **Collaborators**   |
| - handle user interaction with events | - EventModel |
|                          | - UserEventViewHolder |
|                          | - UserEventDetailActivity |
|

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

| **Class: EventsFragment**      |                             |
|---------------------------------|-----------------------------|
| **Responsibilities**            | **Collaborators**           |
| - display list of registered events                            |   EventModel                    |
|                              | UserEventAdapter                            |

| **Class: EventsViewModel**      |                             |
|---------------------------------|-----------------------------|
| **Responsibilities**            | **Collaborators**           |
| - Manage event-related data     |          UserEventAdapter                   |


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

| **Class: LotteryWorker** |                    |
|-------------------------|----------------------|
| **Responsibilities**    | **Collaborators**   |
| - Execute lottery draws | - EventModel |
| - Update participant status | - FirebaseFirestore |
| - Send notifications | - NotificationActivity |
| - Manage lottery timing | |

| **Class: MapsActivity** |                    |
|------------------------|----------------------|
| **Responsibilities**   | **Collaborators**   |
| - Initialize and display map | - EventModel |
| - Load location data | - FirebaseFirestore |
| - Add markers on map | - GoogleMap |
| - Handle location permissions | |
|






