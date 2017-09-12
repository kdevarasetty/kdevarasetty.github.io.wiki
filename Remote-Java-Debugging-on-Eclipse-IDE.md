## # Eclipse setup for Remote debugging in Java:

Insert below connection string in the java command that starts the process(server):

-Xdebug -Xrunjdwp:transport=dt_socket,server=y,_**suspend=n**_,address=9009

![Debug Configurations](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Debug_Configurations.png)


In Eclipse IDE:
Go to Run -> Debug Configurations -> (New) Remote Java Application
Sample:
Name: restserver
Select project: jersey-core-1.9
Connection Type: Standard (Socket Attach)
Connection Properties:
Host: 10.10.70.221
Port: 9009

![Debug Configurations](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Debug_Configurations.png)

Click Apply
And Debug buttons

Wait for debugger to be launched.

![Connected To Remote JVM](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/ConnectedToRemoteJVM.png)

Set breakpoints.
![View Breakpoint](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Set_a_Breakpoint.png)

Let the test case run.

Wait for the thread to be suspended at the breakpoint.
![Breakpoint Hit](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Breakpoint_Hit(Debug_Perspective).png)