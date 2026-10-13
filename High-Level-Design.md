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
<img width="869" height="698" alt="03-matchmaking-reads-profile (1)" src="https://github.com/user-attachments/assets/8aec6cdc-6f87-448f-92d1-632c1603baca" />
When a player clicks “Find random match,” the Browser UI sends a request to Matchmaking, which doesn’t read the database itself and instead asks the Profile Service for the player’s game profile. The Profile Service looks it up in the Database and owns the rule for whether the profile is ready for play. If the game profile exists and is complete, it returns the profile and Matchmaking adds the player to the matching queue (202). If the profile is missing or incomplete, the Profile Service returns ProfileIncomplete and Matchmaking responds with a 409 telling the player to create their game profile first, with a link to the edit page. Matchmaking only decides what to do with the answer, while the Profile Service owns the profile data and readiness check.


## E1-4 Team Captain Adds a Player