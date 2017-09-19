Before we start logging, we need to point out some important parts/locations of a program.
![scopes](https://github.com/rayhan-ferdous/DPLib/blob/master/scopes.svg)

By looking into the figure, you can understand the primary parts of a program. Here parts means start and end of different scopes. In a Python script, there are several scopes that are started and ended with indentations.

In the script, there is a main scope.
Main scope contains function and other directly executing codes such as function calls, variable assignments, message printing etc. It may also cover other (nested) conditional statements or control statements like loops.

Inside the functions, the same thing applies.

In both situations, scopes may end directly with no further code or return statement. There may be several return statements which make an end to a scope, but only one return statement is responsible for exiting a scope.

# Logging Levels Description in Brief
1. Info - Info is a coarse level logging level. With this level we will be analyzing any function or main module (a python script that is directly run) but will not be looking into their internal details. So, any function or main scope is considered as a black box in this log level. We will get information about inputs, parameters and outputs. Look at the figure that makes clear about the points where to use Info.
2. Debug - Debug is more detailed than Info. We will look into more details like, how the parameter values are affecting, how the internal states are being changed etc. So, any log level that is deeper than Info will be of Debug level.
3. Warning - If the developers think there might be problem in any place of the program but that is not creating any issue, then they could provide a warning leveled log with appropriate message.
4. Error - Error level log is for that kind of error that properly cared with exception handler by the programmer. So, it occurs often times but does not make the program to abort.
5. Fatal - Fatal errors are those errors that makes the program to abort immediately.

# Info Use Cases
1. Immediately after start of a script/main module
2. Immediately before end of a script/main module
3. Immediately after start of any function inside a script
4. Immediately before end of any function inside a script
5. Immediately before all return statements

# Debug Use Cases
After each line that makes any kind of change to any state

# Warning Use Cases
Developer provided warning message

# Error Use Cases
Inside any kind of exception handler

# Fatal Use Cases
Inside such kind of exception occurrence that makes the program to abort





