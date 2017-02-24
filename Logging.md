Android wants us to disable all ` Log ` statements for release. For this we introduced in the Util package MadcapLogger. It has the same methods like Logcat logger, but can be turned of by configuring the log level.

Show...

Level 0 - No log messages

Level 1 - Only Asserts

Level 2 - Errors and Warnings

Level 3 - Errors, Warnings and Information

Level 4 - Errors, Warnings Information and Debug

Level 5 - All log messages

**ALWAYS use this for logging in the APP module and never use the ` Log. `... in your code.**
In the Sensors library it is okay to use ` Log.d `...