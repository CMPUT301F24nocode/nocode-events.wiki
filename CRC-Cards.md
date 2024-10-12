<!DOCTYPE html>
<html>
<head>
  <title>CRC Cards</title>
</head>
<body>
  <h1>CRC Cards</h1>

  <h2>Entrant User Stories</h2>
  <table border="1" cellpadding="10" cellspacing="0">
    <thead>
      <tr>
        <th>Class Name</th>
        <th>Responsibilities</th>
        <th>Collaborators</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>EntrantJoinWaitlist (EJW)</td>
        <td>Join the waiting list for an event.<br>Leave the waiting list for an event.</td>
        <td>Event class, Notification class</td>
      </tr>
      <tr>
        <td>EntrantProfileInfo (EPI)</td>
        <td>Provide personal information.<br>Update profile information.</td>
        <td>User class, Database class</td>
      </tr>
      <tr>
        <td>EntrantProfilePicture (EPP)</td>
        <td>Upload a profile picture.<br>Remove a profile picture.<br>Generate a picture from the profile name.</td>
        <td>Image class, User class</td>
      </tr>
      <tr>
        <td>EntrantNotifications (EN)</td>
        <td>Send notifications for winning/losing the lottery.<br>Opt-out of notifications.</td>
        <td>Notification service, Event class</td>
      </tr>
      <tr>
        <td>EntrantLotteryChance (ELC)</td>
        <td>Manage chances of being chosen from the waiting list.<br>Accept/decline invitations.</td>
        <td>Event class, Notification class</td>
      </tr>
      <tr>
        <td>EntrantEventDetails (EED)</td>
        <td>View event details via QR code.<br>Sign up for events via QR code.</td>
        <td>QR code class, Event class</td>
      </tr>
      <tr>
        <td>EntrantDeviceID (EDI)</td>
        <td>Identify user by device.</td>
        <td>Authentication class</td>
      </tr>
      <tr>
        <td>EntrantGeoWarning (EGW)</td>
        <td>Warn about geolocation requirements.</td>
        <td>Event class</td>
      </tr>
    </tbody>
  </table>

  <h2>Organizer User Stories</h2>
  <table border="1" cellpadding="10" cellspacing="0">
    <thead>
      <tr>
        <th>Class Name</th>
        <th>Responsibilities</th>
        <th>Collaborators</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>OrganizerEventManagement (OEM)</td>
        <td>Create new events with unique QR codes.<br>Manage facility profiles.</td>
        <td>Event class, QR code class</td>
      </tr>
      <tr>
        <td>OrganizerEntrantManagement (OEM)</td>
        <td>View entrants who joined the event waiting list.<br>See map locations of entrants.</td>
        <td>Entrant class, Map service</td>
      </tr>
      <tr>
        <td>OrganizerGeolocationControl (OGC)</td>
        <td>Enable/disable geolocation requirements.</td>
        <td>Event class</td>
      </tr>
      <tr>
        <td>OrganizerEventPoster (OEP)</td>
        <td>Upload and update event posters.</td>
        <td>Image class</td>
      </tr>
      <tr>
        <td>OrganizerNotificationManagement (ONM)</td>
        <td>Notify chosen entrants and send mass notifications.</td>
        <td>Notification service</td>
      </tr>
      <tr>
        <td>OrganizerEntrantList (OEL)</td>
        <td>View lists of chosen, cancelled, and enrolled entrants.</td>
        <td>Entrant class, Event class</td>
      </tr>
      <tr>
        <td>OrganizerSamplingSystem (OSS)</td>
        <td>Sample attendees for registration.<br>Manage replacement applicants.</td>
        <td>Entrant class</td>
      </tr>
    </tbody>
  </table>

  <h2>Admin User Stories</h2>
  <table border="1" cellpadding="10" cellspacing="0">
    <thead>
      <tr>
        <th>Class Name</th>
        <th>Responsibilities</th>
        <th>Collaborators</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>AdminEventControl (AEC)</td>
        <td>Remove events.</td>
        <td>Event class</td>
      </tr>
      <tr>
        <td>AdminProfileControl (APC)</td>
        <td>Remove user profiles.</td>
        <td>User class</td>
      </tr>
      <tr>
        <td>AdminImageControl (AIC)</td>
        <td>Remove images.</td>
        <td>Image class</td>
      </tr>
      <tr>
        <td>AdminQRControl (AQC)</td>
        <td>Remove hashed QR code data.</td>
        <td>QR code class</td>
      </tr>
      <tr>
        <td>AdminEventBrowser (AEB)</td>
        <td>Browse events.</td>
        <td>Event class</td>
      </tr>
      <tr>
        <td>AdminProfileBrowser (APB)</td>
        <td>Browse user profiles.</td>
        <td>User class</td>
      </tr>
      <tr>
        <td>AdminImageBrowser (AIB)</td>
        <td>Browse images.</td>
        <td>Image class</td>
      </tr>
      <tr>
        <td>AdminFacilityControl (AFC)</td>
        <td>Remove facilities violating app policy.</td>
        <td>Facility class</td>
      </tr>
    </tbody>
  </table>
</body>
</html>
