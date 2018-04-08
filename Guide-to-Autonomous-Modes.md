In FIRST Power Up, the Field Management Software (FMS) gained the ability to send data to the driver station. This was used to communicate which side of each scale or switch belonged to each alliance. using the .getGameSpecificMessage method, one can access this data and parse the resulting string to figure out which particular autonomous configuration should run. As this randomization occurs after the robots have been placed onto the field, logic has been placed into all files that contain the name AutonomousCommand to run an optimal route. Separate commands exist for each side of both the scale and switch, with a 2 cube approach currently disabled

**EXTREMELY IMPORTANT** 

In order to get the data from the FMS at the correct time, a while loop inside a try catch that waits for data from the FMS must be placed in the initialization.

Two specific selection options exist. One box in the Shuffleboard window selects the starting location, while the other box selects the target/possible combinations of targets.

# List of Auto Options
* Center - 2 cube switch auto
* Right
  * Switch
  * Scale, 2 cube capability if the alliance scale is on the same side as the robot starting position
  * Near only, only uses near scale or switch, or drives forward
  * Right Start NearSw-NearSc-FarSw, similar to near only, but also aims for far switch
*Left
  * Switch
  * Scale, 2 cube capability if the alliance scale is on the same side as the robot starting position
  * Near only, only uses near scale or switch, or drives forward
  * Left Start NearSw-NearSc-FarSw, similar to near only, but also aims for far switch
* Wait (debugging only) (Does nothing)