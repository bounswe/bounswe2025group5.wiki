# Demo-data strategy (Content & Use-case Alignment)

## User Roles

For the final milestone, we have created a 'Moderator' user. To showcase, Bartu will play as a “Normal” user and also a 'Moderator' user, Yusuf Onur will play as Bartu's granddad.
The same demo cinematic universe from previous milestones is continued. 
Bartu is now a new employee in WasteLess Inc. thus, he is an admin and has access to the moderator page. Granddad uses glasses to see, has very bad eyesight without glasses, 10.5 presbyopia in both eyes.

## Pre-populated State
- Bartu will have 5 pending reports about posts. We will show a report creation during the demo but we will include prepopulated reports to make the report page more visible.
- Bartu will have a couple of badges. Collecting badges takes a long time so we prepopulate it to show during the demo.
- Yusuf will have logs in order to show his waste log statistics. These logs would also take a long time to create.
- There will be 5 open challenges.
- Waste-specific badges are added to the users to showcase on their profiles.
- Yusuf will have a post that will have hateful content in the comments to report.
- One of the hateful comments is about threatening Yusuf to get his private information. This comment will be later used in one of our key scenarios.


## Edge Case Data
- Yusuf will enter a weak password while resetting. The application should reject this new password and ask the user to enter a stronger password.
- In order to show a rich waste log visualization, Yusuf will have 5 months of waste logging data, which pushes the visualization to the limits.


# Demo plan (Presentation flow & Key scenarios)

Outline the step-by-step flow of your presentation, including who is speaking and what actions are being performed.

## Timeline
0:00 - 0:30 (Alice): Introduction and login as 'Dr. Smith'.
0:30 - 1:30 (Alice): Navigate to the Dashboard. Demonstrate filtering the 5 pending requests by date.
1:30 - 2:30 (Bob): Narrate while Alice clicks "Reject" on the expired request. Show the error message validation.
2:30 - 3:00 (Bob): Logout and login as 'Student' to verify the request status changed to "Rejected".
...and rest of the presentation
