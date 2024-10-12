# User Stories Documentation

This documentation outlines the user stories for the application, categorized by role and presented in a class-based structure.

## Entrant User Stories

### Class Name: **EntrantJoinWaitlist (EJW)**
- **Responsibilities:**
  - Join the waiting list for an event.
  - Leave the waiting list for an event.
- **Collaborators:** Event class, Notification class

### Class Name: **EntrantProfileInfo (EPI)**
- **Responsibilities:**
  - Provide personal information.
  - Update profile information.
- **Collaborators:** User class, Database class

### Class Name: **EntrantProfilePicture (EPP)**
- **Responsibilities:**
  - Upload a profile picture.
  - Remove a profile picture.
  - Generate a picture from the profile name.
- **Collaborators:** Image class, User class

### Class Name: **EntrantNotifications (EN)**
- **Responsibilities:**
  - Send notifications for winning/losing the lottery.
  - Opt-out of notifications.
- **Collaborators:** Notification service, Event class

### Class Name: **EntrantLotteryChance (ELC)**
- **Responsibilities:**
  - Manage chances of being chosen from the waiting list.
  - Accept/decline invitations.
- **Collaborators:** Event class, Notification class

### Class Name: **EntrantEventDetails (EED)**
- **Responsibilities:**
  - View event details via QR code.
  - Sign up for events via QR code.
- **Collaborators:** QR code class, Event class

### Class Name: **EntrantDeviceID (EDI)**
- **Responsibilities:**
  - Identify user by device.
- **Collaborators:** Authentication class

### Class Name: **EntrantGeoWarning (EGW)**
- **Responsibilities:**
  - Warn about geolocation requirements.
- **Collaborators:** Event class

## Organizer User Stories

### Class Name: **OrganizerEventManagement (OEM)**
- **Responsibilities:**
  - Create new events with unique QR codes.
  - Manage facility profiles.
- **Collaborators:** Event class, QR code class

### Class Name: **OrganizerEntrantManagement (OEM)**
- **Responsibilities:**
  - View entrants who joined the event waiting list.
  - See map locations of entrants.
- **Collaborators:** Entrant class, Map service

### Class Name: **OrganizerGeolocationControl (OGC)**
- **Responsibilities:**
  - Enable/disable geolocation requirements.
- **Collaborators:** Event class

### Class Name: **OrganizerEventPoster (OEP)**
- **Responsibilities:**
  - Upload and update event posters.
- **Collaborators:** Image class

### Class Name: **OrganizerNotificationManagement (ONM)**
- **Responsibilities:**
  - Notify chosen entrants and send mass notifications.
- **Collaborators:** Notification service

### Class Name: **OrganizerEntrantList (OEL)**
- **Responsibilities:**
  - View lists of chosen, cancelled, and enrolled entrants.
- **Collaborators:** Entrant class, Event class

### Class Name: **OrganizerSamplingSystem (OSS)**
- **Responsibilities:**
  - Sample attendees for registration.
  - Manage replacement applicants.
- **Collaborators:** Entrant class

## Admin User Stories

### Class Name: **AdminEventControl (AEC)**
- **Responsibilities:**
  - Remove events.
- **Collaborators:** Event class

### Class Name: **AdminProfileControl (APC)**
- **Responsibilities:**
  - Remove user profiles.
- **Collaborators:** User class

### Class Name: **AdminImageControl (AIC)**
- **Responsibilities:**
  - Remove images.
- **Collaborators:** Image class

### Class Name: **AdminQRControl (AQC)**
- **Responsibilities:**
  - Remove hashed QR code data.
- **Collaborators:** QR code class

### Class Name: **AdminEventBrowser (AEB)**
- **Responsibilities:**
  - Browse events.
- **Collaborators:** Event class

### Class Name: **AdminProfileBrowser (APB)**
- **Responsibilities:**
  - Browse user profiles.
- **Collaborators:** User class

### Class Name: **AdminImageBrowser (AIB)**
- **Responsibilities:**
  - Browse images.
- **Collaborators:** Image class

### Class Name: **AdminFacilityControl (AFC)**
- **Responsibilities:**
  - Remove facilities violating app policy.
- **Collaborators:** Facility class
