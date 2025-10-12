Welcome to the sleepy-connect wiki!

---

Team Discord: https://discord.gg/gzX96tku

First meeting: Thursday October 9, 2025 @4:00
* In meeting one we made the CRC cards, divided the issues between groups members, decided issue format, and created a few issues together as example

---

### Issue assignments:  

Amelia: 01.01.01, 01.01.02, 01.02.03, 01.05.02, 02.01.01, 02.04.01, 03.03.01, 03.06.01 

Cam: 01.04.01, 01.04.02, 01.04.03, 02.02.03, 02.05.01, 02.05.02, 03.04.01, 03.08.01

Levent: 02.02.02, 02.05.03, 02.06.04, 02.06.05, 02.07.03, 03.02.01, 03.06.01

Sam: 01.05.03, 01.05.05, 01.06.02, 01.07.01, 02.03.01, 02.04.02, 02.06.03, 02.07.01

Sasha: 01.01.03, 01.01.04, 01.02.01, 01.02.01, 01.05.04, 02.02.01, 02.06.01, 03.01.01, 03.07.01

Xander: 01.02.02, 01.02.04, 01.05.01, 01.06.01, 02.01.04, 02.06.02, 02.07.02, 03.05.01 

---

### Mockups and Storyboards
The links are temporary! once we finish the mockups and story boards we will move them to here directly

Entrant:  https://drive.google.com/file/d/1xOHKfdYPqtgm-SRJYxGlQ1G4R3tXlGvn/view?usp=sharing  
Organizer:  https://drive.google.com/file/d/1-tkzLSn2OH_zjFbBHXH1k9auVbH8GqiK/view?usp=drive_link  
Admin:  https://drive.google.com/file/d/1Kltb1KYuH3-idd0iM2IJDFZRXLq_XF-l/view?usp=drive_link  

Organizer:
<img width="1111" height="1721" alt="ProjectSleepyOrganizer" src="https://github.com/user-attachments/assets/292fa663-33a5-48d8-8851-5a56b5a8b2ee" />

---

### Object-Oriented Analysis (CRC Cards)

**Class: <abstract> User**

> **Responsibilities:**

> -Stores information about a user: username, password, display name, permission level.

> **Collaborators:**

> -DatabaseQuery(to determine user type?)




**Class: Admin**

> **Responsibilities**:

> -Monitor event planning app

> **Collaborators**:

> -Events



**Class: Organizer**

> **Responsibilities**:

> -Create event

> -Trigger lottery

> -upload event poster image

> -Generate QR code

> **Collaborators**: 

> -Events

> -Entrant



**Class: Entrant**

> **Responsibilities**:

> -Sign up for event

> -Accept or decline invitation to event

> -Search for specific events

> -Cancel participation in event

> -Stores availability 

> **Collaborators**:

> -Events


**Class: CommunityCentre**

> **Responsibilities**:

> -hold events for respective CC

> **Collaborators**:

> -Events


**Class: Event**

> **Responsibilities**:

> -Represent

> -Hold all entrants on waiting list

> -Trigger lottery for available spots

> **Collaborators**:

> -Entrants

> -Organizers


**Class: EventSeries**

> **Responsibilities**:

> -Represent series of events

> **Collaborators**:

> -Events


**Class: DatabaseQuery**

> **Responsibilities**:

> -Manages all interactions (Store/Query/Remove) with database from User, Organizer, Entrant

> **Collaborators**:

> -User

> -Organizer

> -Entrant

> -Admin

> -Event


**Class: Notification**

> **Responsibilities**:

> -Deals with all notifications (updates whether some gets sampled or not, )

> -Notify entrant when lottery completed

> **Collaborators**:

> -Entrants

> -Events

