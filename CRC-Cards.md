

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
        <td>EntrantJoinWaitlist</td>
        <td>Join the waiting list for an event.<br>Leave the waiting list for an event.</td>
        <td>Event class, Notification class</td>
      </tr>
      <tr>
        <td>EntrantProfileInfo</td>
        <td>Provide personal information.<br>Update profile information.</td>
        <td>User class, Database class</td>
      </tr>
      <tr>
        <td>EntrantProfilePicture</td>
        <td>Upload a profile picture.<br>Remove a profile picture.<br>Generate a picture from the profile name.</td>
        <td>Image class, User class</td>
      </tr>
      <tr>
        <td>EntrantNotifications</td>
        <td>Send notifications for winning/losing the lottery.<br>Opt-out of notifications.</td>
        <td>Notification service, Event class</td>
      </tr>
      <tr>
        <td>EntrantLotteryChance</td>
        <td>Manage chances of being chosen from the waiting list.<br>Accept/decline invitations.</td>
        <td>Event class, Notification class</td>
      </tr>
      <tr>
        <td>EntrantEventDetails</td>
        <td>View event details via QR code.<br>Sign up for events via QR code.</td>
        <td>QR code class, Event class</td>
      </tr>
      <tr>
        <td>EntrantDeviceID</td>
        <td>Identify user by device.</td>
        <td>Authentication class</td>
      </tr>
      <tr>
        <td>EntrantGeoWarning</td>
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
        <td>OrganizerEventManagement</td>
        <td>Create new events with unique QR codes.<br>Manage facility profiles.</td>
        <td>Event class, QR code class</td>
      </tr>
      <tr>
        <td>OrganizerEntrantManagement</td>
        <td>View entrants who joined the event waiting list.<br>See map locations of entrants.</td>
        <td>Entrant class, Map service</td>
      </tr>
      <tr>
        <td>OrganizerGeolocationControl</td>
        <td>Enable/disable geolocation requirements.</td>
        <td>Event class</td>
      </tr>
      <tr>
        <td>OrganizerEventPoster</td>
        <td>Upload and update event posters.</td>
        <td>Image class</td>
      </tr>
      <tr>
        <td>OrganizerNotificationManagement</td>
        <td>Notify chosen entrants and send mass notifications.</td>
        <td>Notification service</td>
      </tr>
      <tr>
        <td>OrganizerEntrantList</td>
        <td>View lists of chosen, cancelled, and enrolled entrants.</td>
        <td>Entrant class, Event class</td>
      </tr>
      <tr>
        <td>OrganizerSamplingSystem</td>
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
        <td>AdminEventControl</td>
        <td>Remove events.</td>
        <td>Event class</td>
      </tr>
      <tr>
        <td>AdminProfileControl</td>
        <td>Remove user profiles.</td>
        <td>User class</td>
      </tr>
      <tr>
        <td>AdminImageControl</td>
        <td>Remove images.</td>
        <td>Image class</td>
      </tr>
      <tr>
        <td>AdminQRControl</td>
        <td>Remove hashed QR code data.</td>
        <td>QR code class</td>
      </tr>
      <tr>
        <td>AdminEventBrowser</td>
        <td>Browse events.</td>
        <td>Event class</td>
      </tr>
      <tr>
        <td>AdminProfileBrowser</td>
        <td>Browse user profiles.</td>
        <td>User class</td>
      </tr>
      <tr>
        <td>AdminImageBrowser</td>
        <td>Browse images.</td>
        <td>Image class</td>
      </tr>
      <tr>
        <td>AdminFacilityControl</td>
        <td>Remove facilities violating app policy.</td>
        <td>Facility class</td>
      </tr>
    </tbody>
  </table>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
  <title>CRC Cards</title>
</head>
<body>

<h1>CRC Cards Breakdown</h1>

<h2>Pooling System</h2>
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
      <td>PoolingSystem (PS)</td>
      <td>Manage the waiting list of interested attendees.<br>Select participants from the waiting list for events.</td>
      <td>Organizer class, Entrant class, Event class</td>
    </tr>
  </tbody>
</table>

<h2>QR Code Scanning</h2>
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
      <td>QRCodeScanner (QRS)</td>
      <td>Scan QR codes to view event details.<br>Allow entrants to join the waiting list via QR code.</td>
      <td>Event class, Entrant class, Notification class</td>
    </tr>
  </tbody>
</table>

<h2>Firebase Integration</h2>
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
      <td>FirebaseManager (FM)</td>
      <td>Store event details and attendee lists in Firebase.<br>Update real-time check-in statuses for events.</td>
      <td>Event class, Attendee class, Notification class</td>
    </tr>
  </tbody>
</table>

<h2>Multi-User Interaction</h2>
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
      <td>UserRoleManager (URM)</td>
      <td>Manage different roles for entrants, organizers, and admins.<br>Grant special privileges and access based on user roles.</td>
      <td>User class, Authentication class</td>
    </tr>
  </tbody>
</table>

<h2>Image Upload</h2>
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
      <td>ImageUploader (IU)</td>
      <td>Allow event organizers to upload event poster images.<br>Manage image storage and retrieval.</td>
      <td>Organizer class, Image class, FirebaseManager class</td>
    </tr>
  </tbody>
</table>

<h2>Geolocation Verification</h2>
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
      <td>GeolocationVerifier (GV)</td>
      <td>Verify the location of users joining the waiting list.<br>Provide options to enable or disable geolocation verification.</td>
      <td>Event class, Entrant class, Device class</td>
    </tr>
  </tbody>
</table>

</body>
</html>

