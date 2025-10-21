## Class: \<abstract\> User  

### Responsibilities:
- Stores basic user information: username, password, permission level.

### Collaborators:

- Database

 
## Class: Admin

### Responsibilities:

- Monitor event planning app
- Browse events, entrants, images to be removed if necessary
- Remove organizers that violate app policy
- Review notification logs

### Collaborators:

- Events
- Entrants
- Organizers
- Notification

  
## Class: Organizer

### Responsibilities:

- Create events and edit event details
    - Includes event posters
- Select entrants to be drawn from waitlist
    - Redraw when entrants cancel or are cancelled
- Manage event waitlist, invited list, cancelled list, enrolled list
    - Cancel entrants that do not sign up
    - Export CSV of final enrolled list
- Select entrants to be drawn from waitlist
    - Redraw when entrants cancel or are cancelled
- Notify invited entrants they were drawn
- Send notifications to entrants in the waitlist, invited list, and cancelled list

### Collaborators: 

- Events
- Entrant
- Waitlist
- InvitedList
- CancelledList
- EnrolledList
- Notification

  
## Class: Entrant

### Responsibilities:

- Sign up for event
- Accept or decline invitation to event
- Search for specific events
- Cancel participation in event
- Stores availability 

### Collaborators:

- Events

  
## Class: CommunityCentre

### Responsibilities:

- hold events for respective CC

### Collaborators:

- Events

  
## Class: Event

### Responsibilities:

- Represent
- Hold all entrants on waiting list
- Trigger lottery for available spots

### Collaborators:

- Entrants
- Organizers

  
## Class: EventSeries

### Responsibilities:

- Represent series of events

### Collaborators:

- Events

  
## Class: DatabaseQuery

### Responsibilities:

- Manages all interactions (Store/Query/Remove) with database from User, Organizer, Entrant

### Collaborators:

- User
- Organizer
- Entrant
- Admin
- Event

  
## Class: Notification  

### Responsibilities:

- Deals with all notifications (updates whether some gets sampled or not, )
- Notify entrant when lottery completed

### Collaborators:

- Entrants
- Events

