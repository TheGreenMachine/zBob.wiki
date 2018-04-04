In FIRST Power Up, the Field Management Software (FMS) gained the ability to send data to the driver station. This was used to communicate which side of each scale or switch belonged to each alliance. using the .getGameSpecificMessage method, one can access this data and parse the resulting string to figure out which particular autonomous configuration should run. As this randomization occurs after the robots have been placed onto the field, logic has been placed into all files that contain the name AutonomousCommand to run an optimal route. Separate commands exist for each side of both the scale and switch, with a 2 cube approach currently disabled

**EXTREMELY IMPORTANT** 

In order to get the data from the FMS at the correct time, a while loop inside a try catch that waits for data from the FMS must be placed in the initialization.

# List of Auto Options
* Auto Run (performs auto-run; travels forwards 100 inches)
* Center Start Auto (Starting in center, targets switch)
* Left Start Switch Auto (Starting on left side, targets switch)
* Right Start Switch Auto (Starting on right, targets switch)
* Left Start Scale Auto (Starting on left side, targets scale)
* Right Start Scale Auto (Starting on right, targets scale)
* Left Start NearSw-NearSc-FarSw" (Starting on left, follows given priority list)
* Right Start NearSw-NearSc-FarSw" (Starting on right, follows given priority list)
* Left Start Near-Side Only (Starting on left, doesn't cross middle of field, targets switch>scale>auto-run)
* Right Start Near-Side Only (Starting on right, doesn't cross middle of field, targets switch>scale>auto-run)
* Wait (debugging only) (Does nothing)