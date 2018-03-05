A file named `drivetrain.properties` is placed on each roboRio that the robot code runs on, which contains constants such as the robot's maximum velocity, width of the drivetrain, PIDF values, and such. The zBob Project contains multiple properties files in the form of `drivetrain.properties.[name/identifier of bot]` in a Properties folder.

The properties file is stored in the root directory of the default user (lvuser), as well as all of the 'deployed' properties files. The data is pulled from the properties file in the constructor of the Drivetrain class.

When deploying code to a new or imaged roboRio, you must ssh into the rio and rename the relevant properties file to `drivetrain.properties`. When deploying an updated properties file, one must overwrite the existing `drivetrain.properties` file with the newly deployed one. 

In a terminal, type the following

```
ssh lvuser@10.18.16.2

(if an ECDSA Key/Fingerprint error is thrown, type:) 
        ssh-keygen -R 10.18.16.2

mv drivetrain.properties.[name/identifier] drivetrain.properties

(if prompted to overwrite, enter:)
        y

exit
```
You can also rename the correct file from an IDE that could display the properties file.