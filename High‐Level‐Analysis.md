
<html><head></head><body>
<h2>Overview</h2>
<p>PlayNYU is a web platform for NYU intramural sports. Verified NYU students keep a persistent player profile, join or request placement on teams, see schedules and athletic facilities on a map, and follow scores and standings across seasons. League Admins configure sports and seasons, schedule matches, and moderate. Team chat, direct messages, and match comments are MLP-priority social features. The system is a single Django application with a PostgreSQL database.</p>
<h2>Context Diagram</h2>
<p><img width="2383" height="1169" alt="playnyu_context" src="
<img width="1914" height="1542" alt="playnyu_context_wiki" src="https://github.com/user-attachments/assets/2ff36fbf-aaba-463d-87b8-3f329f835289" />></p>

<h2>Personas</h2>
<p>All personas share one User record and role membership. Every verified user is a Casual Player first.</p>

Persona | Who they are | What they want
-- | -- | --
Casual Player | Verified NYU student | Keep a profile with season history; see teams, schedules, standings, and facilities; chat and comment
Team Captain | Player who created a team | Manage the team roster
Free Agent | Player without a team | Be placed on a team by an admin
Scorekeeper / Referee | Organizer role, assigned per event | Submit results for assigned events only
League Admin | Full organizer | Configure sports, seasons, divisions, facilities, schedules; assign roles; correct results; moderate


<p>External systems: Email delivery (SMTP) is used by E1. The NYC Open Data Athletic Facilities dataset (imported by a management command) and OpenStreetMap tiles (loaded by the browser) are used by E4.</p>
<p>Out of scope this revision: NYU single sign on, friends, following, activity feeds, season forums, reactions, email notifications.</p>

<h2>Epic chosen for this sprint's user stories</h2>

<p><strong>E1 – Accounts, Verification &amp; Profiles</strong></p>

<p>Every other epic depends on verified users, roles, and profiles existing, so this epic is built first.</p>

<p><strong>Registration &amp; Verification Flow:</strong></p>
<ul>
  <li>Users must register using a valid NYU email / NYU ID.</li>
  <li>If a user tries to register with a non-NYU email, the system shows the message: <strong>“Please use your NYU ID”</strong>.</li>
  <li>When a user enters an NYU email, a confirmation email is sent to that NYU address.</li>
  <li>The user must click the confirmation link in the email to verify their account.</li>
  <li>If the NYU email is fake or invalid, they will never receive the confirmation email, so the account remains unverified and cannot be used.</li>
  <li>Only legitimate NYU emails can successfully complete registration and become verified users.</li>
  <li>Once verified, the user can create and edit their player profile.</li>
</ul>

<h3>User Stories for E1</h3>

<p><strong>Edit Profile</strong></p>
<ul>
  <li>As a verified user, I want to edit my profile information so that my details stay accurate and up to date.</li>
  <li>As a verified user, I want to see why my update was rejected and know that nothing was saved so that I can fix the problem.</li>
  <li>As a verified user, I want to correct my details and submit again after a rejection so that I can finish my update without starting over.</li>
</ul>

<p><strong>Registration &amp; Login</strong></p>
<ul>
  <li>As a new NYU student, I want to create an account by providing my NYU ID and password so that I can access PlayNYU.</li>
  <li>As a registered user, I want to log into my account using my NYU ID and password so that I can access the platform.</li>
  <li>As a user, I want the system to tell me if an account with my NYU ID already exists so that I do not create a duplicate account.</li>
</ul>

<p><strong>Verification Flow</strong></p>
<ul>
  <li>As a user, I want the system to reject non-NYU emails and show the message “Please use your NYU ID” so that only NYU students can register.</li>
  <li>As a user, I want to receive a confirmation email at my NYU address so that I can verify my account.</li>
  <li>As a user, I want my account to remain unverified until I click the confirmation link in the email, so that only legitimate NYU emails can complete registration.</li>
</ul>

<p><strong>Profile Management</strong></p>
<ul>
  <li>As a verified user, I want to create and update my player profile (name, photo, preferred sports, etc.) so that captains and other players can see my information.</li>
  <li>As a user, I want to edit my profile information at any time so that my details stay up to date.</li>
</ul>