Eclipse setup and Remote debugging

Insert below connection string in the java command that starts the process(server)
-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=9009

In Eclipse IDE:
Go to Run -> Debug Configurations -> (New) Remote Java Application
Sample:
Name: restserver
Select project: jersey-core-1.9
Connection Type: Standard (Socket Attach)
Connection Properties:
Host: 10.10.70.221
Port: 9009

Click Apply
And Debug buttons

Wait for debugger to be launched.

Set breakpoints.

Let the test case run.

Wait for the thread to be suspended at the breakpoint.
