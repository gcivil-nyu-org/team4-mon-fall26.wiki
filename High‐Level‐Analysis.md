
<html><head></head><body><h1>High-Level Analysis</h1>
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
<p><strong>E1 Accounts, Verification &amp; Profiles.</strong> Every other epic depends on verified users, roles, and profiles existing, so it is built first.</p></body></html>

