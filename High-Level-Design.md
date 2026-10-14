# High Level Design: E1 Register, Verify & Manage Profiles

## Context

## Register and Verify

## E1-1 View Profile

<img width="764" height="586" alt="View Profile sequence diagram" src="https://github.com/user-attachments/assets/62c1b6b9-f0c5-403c-9dc9-8d8c5ee9ffbf" />

A registered user opens their profile page, and the client requests the profile for the currently signed-in user from the Profile Service. The service validates the session and looks up that user's profile in the database. If a profile exists, the service returns the saved profile data and the client displays it. If no profile exists, the service returns a “Profile not found” response, and the client displays a missing-profile message with an option to create a profile. Solid arrows in the diagram represent requests; dashed arrows represent responses.

## E1-2 Edit Profile
<img width="869" height="698" alt="Example_Daiagram" src="https://github.com/user-attachments/assets/072f32f8-e501-4ebc-a8d2-f07530e5a5bd" />

A verified user opens Edit Profile. The server checks that they are signed in and own the profile, loads the current values from the database and shows the edit form. The user changes their details and submits. If validation fails, the update is rejected: errors are shown and nothing is saved. The user corrects the values and resubmits. When validation passes, the changes are saved in the database and the user is redirected to their profile page, which shows the update. Solid arrows are requests and dashed arrows are responses.

## E1-3 Matchmaking Reads Game Profile
<img width="869" height="698" alt="matchmaking-6MueF5FzXA0AtesVpWkVycJdV68kAtr48glVO7fSK" src="https://github.com/user-attachments/assets/966fc41e-8130-4954-aaf1-9fda6676618d" />

A registered user clicks "Find random match," and the client sends a match request to the Matchmaking Service. The service validates the session and asks the Profile Service for the user's game profile, rather than reading the database itself. The Profile Service looks up the game profile in the database and owns the rule for whether it is ready for play. If the game profile exists and is complete, the Profile Service returns it, Matchmaking adds the user to the matching queue (202), and the client displays a "Searching for match" message. If the profile is missing or incomplete, the Profile Service returns ProfileIncomplete, Matchmaking responds with a 409, and the client displays a message telling the user to create their game profile first, with a link to the Edit Profile page. Solid arrows in the diagram represent requests; dashed arrows represent responses.


## E1-4 Team Captain Adds a Player