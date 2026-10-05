
<html><head></head><body>
<h2>Overview</h2>
<p>PlayNYU is a web platform for NYU intramural sports. Verified NYU students keep a persistent player profile, join or request placement on teams, see schedules and athletic facilities on a map, and follow scores and standings across seasons. League Admins configure sports and seasons, schedule matches, and moderate. Team chat, direct messages, and match comments are MLP-priority social features. The system is a single Django application with a PostgreSQL database.</p>
<h2>Context Diagram</h2>
<p><img width="2383" height="1169" alt="playnyu_context" src="https://github.com/user-attachments/assets/8eee5e9f-abac-495a-8bf2-ed402baf92ab" /></p>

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

<p>Users (NYU students) can register on the platform by providing their NYU ID / email and a password. After registration, the account remains <strong>unverified</strong> by default. The system clearly displays a message asking the user to “Please use your NYU ID”. A League Admin reviews the account and can mark it as <strong>verified</strong>. Once verified, the user can create and edit their player profile.</p>

<p>The system also checks whether an account with the same NYU ID already exists and shows an appropriate message (this part is planned but not fully implemented yet).</p>

<h2>User Stories for E1</h2>

<p><strong>Registration &amp; Login</strong></p>
<ul>
  <li>As a new NYU student, I want to create an account by providing my NYU ID and password so that I can access PlayNYU.</li>
  <li>As a registered user, I want to log into my account using my NYU ID and password so that I can access the platform.</li>
  <li>As a user, I want the system to tell me if an account with my NYU ID already exists so that I do not create a duplicate account.</li>
</ul>

<p><strong>Verification Flow</strong></p>
<ul>
  <li>As a registered user, I want my account to remain unverified by default so that only legitimate NYU students can fully use the platform.</li>
  <li>As a user, I want the system to clearly show that my account is still unverified and display the message “Please use your NYU ID” so I understand what is required.</li>
  <li>As a League Admin, I want to review a user’s account and mark it as verified so that the user becomes a fully active player on the platform.</li>
</ul>

<p><strong>Profile Management</strong></p>
<ul>
  <li>As a verified user, I want to create and update my player profile (name, photo, preferred sports, etc.) so that captains and other players can see my information.</li>
  <li>As a user, I want to edit my profile information at any time so that my details stay up to date.</li>
</ul>
