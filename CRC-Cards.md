
<h1>User</h1>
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
    </tr>
    <tr>
      <td>Leave the waiting list for an event</td>
      <td>Event class</td>
    </tr>
    <tr>
      <td>Provide personal information (name, email, phone)</td>
      <td>User class, Database class</td>
    </tr>
    <tr>
      <td>Update profile information</td>
      <td>User class, Database class</td>
    </tr>
    <tr>
      <td>Upload a profile picture</td>
      <td>ImageUploader class</td>
    </tr>
    <tr>
      <td>Remove a profile picture</td>
      <td>ImageUploader class</td>
    </tr>
    <tr>
      <td>Receive notification for lottery result (win/lose)</td>
      <td>NotificationService, Event class</td>
    </tr>
    <tr>
      <td>Accept/decline invitation to sign up</td>
      <td>Event class, NotificationService</td>
    </tr>
    <tr>
      <td>View event details by scanning QR code</td>
      <td>QRCodeScanner class, Event class</td>
    </tr>
    <tr>
      <td>View event details by scanning QR code</td>
      <td>QRCodeScanner class, Event class</td>
    </tr>
    <tr>
      <td>Be identified by device</td>
      <td>Device class</td>
    </tr>
    <tr>
      <td>View warning before joining a geolocation-based event</td>
      <td>GeolocationVerifier class, Event class</td>
    </tr>
  </tbody>
</table>

<h2>User Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Manage general user information (name, email, roles)</td>
      <td>Authentication class</td>
    </tr>
    <tr>
      <td>Handle user profiles, authentication, and role management</td>
      <td>Authentication class, Admin class</td>
    </tr>
  </tbody>
</table>

<h2>Authentication Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Handle user login and session management</td>
      <td>User class, Device class</td>
    </tr>
    <tr>
      <td>Authenticate devices</td>
      <td>Device class, Entrant class</td>
    </tr>
  </tbody>
</table>

<h2>Device Class</h2>
<table border="1" cellpadding="10" cellspacing="0">
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identify users by device</td>
      <td>Entrant class, GeolocationVerifier class</td>
    </tr>
    <tr>
      <td>Provide geolocation services when required</td>
      <td>Entrant class, Authentication class</td>
    </tr>
  </tbody>
</table>


