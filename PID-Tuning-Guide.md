This year, we've been having an issue with getting the robot to drive in a straight line.  This could be caused by tuning errors with the Talon's PID+F.  

Note - do not make these changes on the master branch of the current code.  Either use a different project or make a branch of the current code.

So I read this ChiefDelphi discussion:

https://www.chiefdelphi.com/forums/showthread.php?t=152106

And the Talon docs:

https://github.com/CrossTheRoadElec/Phoenix-Documentation/blob/master/README.md#closed-loop-gains

From reading the ChiefDelphi comments from CTRE and Team 254's mentor Russel, it appears we really only need to tune PD+F.  Here is Russel's main comments:

Our tuning methodology was to start with a nominal battery and load (e.g. flat floor and no other systems running) and tune F first, as recommended in the Talon SRX Software Reference Manual. Once this was working, we tuned our P gain until we oscillated (very quickly! 1KHz loop ) around the setpoint. Then we crank up D until the oscillation is no longer noticeable to your eye or in a plot of system response. For both of our systems last year, this meant a D gain on the order of 4-5x Kp. 

So from what I can tell this is what we should do to tune P, D and F values:

FIRST: Make sure all input set-points and output velocities are logged!

SECOND: Make sure you can open the log file in a spreadsheet.  You will need to see the graph of the Talon's measured velocity.

Get your initial data:

    set the P, I and D values to zero.

    change drivetrain to run at % voltage

    drive straight across the floor at a fixed percentage (say 50%) and measure the Talon's velocity once up to speed (average if left and right are different)


Tune the F term:

    use the calculation from CTRE for the initial F value:  
    	F-gain = ([Percent Output] x 1023) / [Velocity]

    change drivetrain to use Velocity control and set the F value to the calculated value.

    drive the robot at the same fixed speed and see if we get close to the expected speed from before

    tune F to try to get close to the speed from before


Tune the P term:

    run the robot at a fixed velocity across the floor and increase the P term until you start to see an oscillation.  You may need to look at the graph from your log data to see this.

    note that in this case the velocity supplied to the Talon will be a percentage (not scaled like now).


Tune the D term:

    Now increase the D term until the graph shows no oscillation. As Russel mentioned, they ended up with a D term about 4 to 5 times the size of the P term.



It is my understanding that even if there is some mechanical drag on one side of the robot, a properly tuned PD controller should be able to account for this.  The will be a constant error from friction on one side which will increase the error, and the P term should account for this and correct it