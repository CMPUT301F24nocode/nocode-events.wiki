
<h1>USER</h1>
<h2>Entrant Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Join the waiting list for an event.</td>
      <td>Event class, NotificationService</td>
      <td>Leave the waiting list for an event</td>
      <td>Event class</td>
      <td>Provide personal information (name, email, phone)</td>
      <td>User class, Database class</td>
      <td>Update profile information</td>
      <td>User class, Database class</td>
      <td>Upload a profile picture</td>
      <td>ImageUploader class</td>
      <td>Remove a profile picture</td>
      <td>ImageUploader class</td>
      <td>Receive notification for lottery result (win/lose)</td>
      <td>NotificationService, Event class</td>
      <td>Accept/decline invitation to sign up</td>
      <td>Event class, NotificationService</td>
      <td>View event details by scanning QR code</td>
      <td>QRCodeScanner class, Event class</td>
      <td>View event details by scanning QR code</td>
      <td>QRCodeScanner class, Event class</td>
      <td>Be identified by device</td>
      <td>Device class</td>
      <td>View warning before joining a geolocation-based event</td>
      <td>GeolocationVerifier class, Event class</td>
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
      <td>Event class, Notification service class</td>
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
      <td>Geolocation class, Event class</td>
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
      <td>Entrant class, Geolocation</td>
    </tr>
    <tr>
      <td>OrganizerGeolocationControl</td>
      <td>Enable/disable geolocation requirements.</td>
      <td>Geolocation class, Event class</td>
    </tr>
    <tr>
      <td>OrganizerEventPoster</td>
      <td>Upload and update event posters.</td>
      <td>Image class, Event class</td>
    </tr>
    <tr>
      <td>OrganizerNotificationManagement</td>
      <td>Notify chosen entrants and send mass notifications.</td>
      <td>Notification service, Entrant class</td>
    </tr>
    <tr>
      <td>OrganizerEntrantList</td>
      <td>View lists of chosen, cancelled, and enrolled entrants.</td>
      <td>Entrant class, Event class</td>
    </tr>
    <tr>
      <td>OrganizerSamplingSystem</td>
      <td>Sample attendees for registration.<br>Manage replacement applicants.</td>
      <td>Entrant class, Event Class</td>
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

<h1>Features</h1>

<h2>QR Code Scanning (QRS Class)</h2>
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
      <td>QRCodeScanner</td>
      <td>Scan QR codes to view event details.<br>Allow entrants to join waiting lists via QR code.</td>
      <td>Event class, Entrant class, Notification class</td>
    </tr>
  </tbody>
</table>

<h2>Firebase Integration (FirebaseManager Class)</h2>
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
      <td>FirebaseManager</td>
      <td>Store event details and attendee lists in Firebase.<br>Update real-time check-in statuses for events.</td>
      <td>Event class, Attendee class, Notification</td>
    </tr>
  </tbody>
</table>

<h2>Multi-User Interaction (UserRoleManager Class)</h2>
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
      <td>UserRoleManager</td>
      <td>Manage different roles for entrants, organizers, and admins.<br>Grant special privileges based on user roles.</td>
      <td>User class, Authentication class</td>
    </tr>
  </tbody>
</table>

<h2>Image Upload (ImageUploader Class)</h2>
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
      <td>ImageUploader</td>
      <td>Allow event organizers to upload event poster images.<br>Manage image storage and retrieval.</td>
      <td>Organizer class, Image class, FirebaseManager class</td>
    </tr>
  </tbody>
</table>

<h2>Geolocation Verification (GeolocationVerifier Class) - Optional</h2>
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
      <td>GeolocationVerifier</td>
      <td>Verify the location of users joining the waiting list.<br>Provide options to enable/disable geolocation verification.</td>
      <td>Event class, Entrant class, Device class</td>
    </tr>
  </tbody>
</table>

<h2>Save QR Codes</h2>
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
      <td>QRCodeSaver</td>
      <td>Save QR codes for events locally or in the cloud. Allow users to access previously scanned QR codes.</td>
      <td>FirebaseManager class, User class, QRCodeScanner class</td>
    </tr>
    <tr>
      <td>QRCodeStorage</td>
      <td>Manage storage and retrieval of saved QR codes.</td>
      <td>User class, QRCodeSaver class</td>
    </tr>
    <tr>
      <td>SavedQRDisplay</td>
      <td>Display saved QR codes for quick event access.</td>
      <td>Event class, User class, QRCodeScanner class</td>
    </tr>
  </tbody>
</table>

<h2>Additional Supporting Classes</h2>

<h3>Notification Service Class</h3>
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
      <td>NotificationService</td>
      <td>Send notifications to users about events, status changes, and invitations.</td>
      <td>Entrant class, Organizer class, Event class</td>
    </tr>
  </tbody>
</table>

<h3>LogManager</h3>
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
      <td>Event</td>
      <td>Manage logs for actions taken by admin, organizers, and entrants.</td>
      <td>Admin class, Event class, Entrant class</td>
    </tr>
  </tbody>
</table>

<h3>LotteryManager</h3>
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
      <td>Event</td>
      <td>Handle lottery selection process for events, manage invitation statuses.</td>
      <td>Event class, Entrant class, Organizer class</td>
    </tr>
  </tbody>
</table>

<h3>Event Class</h3>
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
      <td>Event</td>
      <td>Handle event details.<br>Manage the list of participants, waiting lists, and event status.</td>
      <td>Entrant class, Organizer class, QR code, FirebaseManager</td>
    </tr>
  </tbody>
</table>

<h3>Entrant Class</h3>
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
      <td>Entrant</td>
      <td>Manage entrant details.<br>Handle interaction with events, QR codes, and waiting lists.</td>
      <td>Event class, Device class, Notification</td>
    </tr>
  </tbody>
</table>

<h3>User Class</h3>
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
      <td>User</td>
      <td>Manage general user information.<br>Handle user profiles, authentication, and role management.</td>
      <td>Authentication class, Entrant class, Organizer class, Admin class</td>
    </tr>
  </tbody>
</table>

<h3>Authentication Class</h3>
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
      <td>Authentication</td>
      <td>Handle user login and access control.<br>Authenticate user devices and manage sessions.</td>
      <td>User class, FirebaseManager, Entrant class</td>
    </tr>
  </tbody>
</table>

<h3>Device Class</h3>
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
      <td>Device</td>
      <td>Handle device identification for users.<br>Provide geolocation services if required.</td>
      <td>Entrant class, Geolocation class, Authentication class</td>
    </tr>
  </tbody>
</table>

<h3>Settings Class</h3>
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
      <td>SettingsManager</td>
      <td>Allow users to adjust app settings like notifications, privacy, and geolocation preferences.</td>
      <td>User class, NotificationService, Geolocation class</td>
    </tr>
  </tbody>
</table>

<h3>Search Class</h3>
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
      <td>SearchManager</td>
      <td>Enable users to search for events, users, and facilities within the app.</td>
      <td>Event class, User class, Facility class</td>
    </tr>
  </tbody>
</table>

<h3>Share Class</h3>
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
      <td>ShareManager</td>
      <td>Allow users to share event details and QR codes with other users or social media platforms.</td>
      <td>Event class, QRCodeScanner, User class</td>
    </tr>
  </tbody>
</table>

<h3>User Feedback/Contact Class</h3>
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
      <td>FeedbackManager</td>
      <td>Allow users to provide feedback on the app, report bugs, or contact support.</td>
      <td>User class, NotificationService</td>
    </tr>
  </tbody>
</table>

<h3>Error Handling Class</h3>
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
      <td>ErrorHandler</td>
      <td>Handle app errors and ensure the app continues running smoothly.</td>
      <td>User class, Event class, Organizer class, FirebaseManager</td>
    </tr>
  </tbody>
</table>


