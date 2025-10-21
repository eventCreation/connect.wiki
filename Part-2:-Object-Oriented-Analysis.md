# Class: \<abstract\> User  

### Responsibilities

- Stores basic user information: username, password, permission level.
- Log in or sign up for the app

### Collaborators

- Database

 
# Class: Admin

### Responsibilities

- Monitor event planning app
- Browse events, entrants, images to be removed if necessary
- Remove organizers that violate app policy
- Review notification logs

### Collaborators

- Events
- Entrants
- Organizers
- Notification

  
# Class: Organizer

### Responsibilities

- Create events and edit event details
    - Includes event posters
- Select entrants to be drawn from waitlist
    - Redraw when entrants cancel or are cancelled
- Manage event waitlist, invited list, cancelled list, enrolled list
    - Cancel entrants that do not sign up
    - Export CSV of final enrolled list
    - View entrants on a given waitlist on a map
- Select entrants to be drawn from waitlist
    - Redraw when entrants cancel or are cancelled
- Notify invited entrants they were drawn
- Send notifications to entrants in the waitlist, invited list, and cancelled list

### Collaborators

- Events
- Entrant
- Waitlist
- InvitedList
- CancelledList
- EnrolledList
- Notification

  
# Class: Entrant

### Responsibilities

- Manage profile: record, edit, or delete name, email, phone no.
- Sign up for/leave event waitlists
- Accept or decline event invitations
    - Includes signing up from event details
- Browse events with/without filters
    - View event and lottery selection details
- View event history
- View notifications
    - Manage notifications by turning them on/off

### Collaborators

- Event
- Waitlist
- Notification
- EventHistory

  
# Class: CommunityCentre

### Responsibilities

- Record events it's hosting

### Collaborators

- Event

  
# Class: Event

### Responsibilities

- Encapsulate event details and provide ways to set/edit them
- Keep track of its waitlist, invited list, cancelled list, enrolled list

### Collaborators

- Entrant
- Organizer
- Waitlist
- InvitedList
- CancelledList
- EnrolledList

  
# Class: Database

### Responsibilities

- Store user and event details
- Update/Return user and event details as resquested

### Collaborators

- User
- Organizer
- Entrant
- Admin
- Event
- Waitlist
- InvitedList
- CancelledList
- EnrolledList

  
# Class: Notification  

### Responsibilities

- Inform entrants of their waitlist lottery status
- Inform entrants of messages from organizers

### Collaborators

- Entrant
- Organizer
- Event


# Class: Waitlist

### Responsibilities

- Keep track of when entrants want to be invited to events
- Randomly select entrants in it
- Inform organizers of entrants that waitlist for an event

### Collaborators

- Entrant
- Event
- Organizer


# Class: InvitedList

### Responsibilities

- Keep track of entrants that are invited to an event
    - Remove entrants that are cancelled

### Collaborators

- Entrant
- Event
- Organizer
- CancelledList


# Class: CancelledList

### Responsibilities

- Keep track of entrants that are cancelled by the organizer

### Collaborators

- Entrant
- Organizer
- Event


# Class: EnrolledList

### Responsibilities

- Keep track of entrants that are enrolled for an event
- Create CSV file when organizer requests for the final list of enrolled entrants

### Collaborators

- Entrant
- Organizer
- Event


# Class: EventHistory

### Responsibilities

- Record its entrant's status with current and previous events

### Collaborators

- Entrant
- Event


# Class: Camera

### Responsibilites

- scan event QR code and return its event id to the entrant using it

### Collaborators

- Event
- Entrant