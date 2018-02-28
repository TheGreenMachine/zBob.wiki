Most iterative robot classes work in a 50Hz loop, meaning code in the commands and subsystems is executed every 20ms.  That also means that all code has to complete within 20ms or unexpected results may happen.

Most delays are caused by either a lot of I/O (input/output) or expensive calculations.  If you aren't doing any expensive calculations then I/O is probably the issue.  This can include things like:
- System.out.println()
- NetworkTables
- Logging to files
- Writing to external devices such as Talons
- Reading from external devices such as gyros

Usually you can't really change anything with controlling Talons or reading from gyros, but we can try to improve logging and reduce unneeded System.out.println calls.  These calls aren't just expensive in terms of system resources, but normally we are formatting doubles and longs as strings and doing string concatenation as part of the call, and that can eat up a lot of CPU.

One way to do this may be to use "tinylog" for logging (http://www.tinylog.org/).  tinylog is a light-weight Java logging library that can be configured to write the log messages in a separate thread.  This means that slow file access will not mess up the robot function.

In order to use tinylog, add this to the build.gradle dependencies:

        compile 'org.tinylog:tinylog:1.3.3'

Create a tinylog.properties file in the root source directory with the following contents:

    tinylog.writingthread = true

    tinylog.writer1 = console
    tinylog.writer1.format = {message}
    tinylog.writer1.level = info

    tinylog.writer2 = rollingfile
    tinylog.writer2.format = {date}, {level}, {message}
    tinylog.writer2.filename = robot.log
    tinylog.writer2.backups = 9
    tinylog.writer2.level = debug
    tinylog.writer2.buffered = false

This will create two log writers.  The first will log all info calls to the console.  The second creates a rolling file writer that will keep the last 9 backups and log all log messages debug or above.  The file output will not be buffered so most log messages should be written fairly quickly.  But all I/O for the console and file will be done in a separate low priority thread, so the robot should not be delayed by logging messages.

So all Logger.info("message") calls will go to both the robot.log file and System.out. All Logger.debug("message") calls will only go to the robot.log file.

Note that **_all_** System.out.println() calls should then be replaced with Logger.info(), and all existing calls to log data should be replaced with Logger.debug().