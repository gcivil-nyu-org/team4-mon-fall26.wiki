# High Level Design: E1 Register, Verify & Manage Profiles

## Context

## Register and Verify

## E1-1 View Profile

## E1-2 Edit Profile
<img width="869" height="698" alt="Example_Daiagram" src="https://github.com/user-attachments/assets/072f32f8-e501-4ebc-a8d2-f07530e5a5bd" />

A verified user opens Edit Profile. The server checks that they are signed in and own the profile, loads the current values from the database and shows the edit form. The user changes their details and submits. If validation fails, the update is rejected: errors are shown and nothing is saved. The user corrects the values and resubmits. When validation passes, the changes are saved in the database and the user is redirected to their profile page, which shows the update. Solid arrows are requests and dashed arrows are responses.

## E1-3 Matchmaking Reads Game Profile

## E1-4 Team Captain Adds a Player
