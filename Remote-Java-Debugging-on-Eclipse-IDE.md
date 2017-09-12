## Eclipse setup for Remote debugging in Java

1. Insert below connection string in the java command that starts the process(server):

-Xdebug -Xrunjdwp:transport=dt_socket,server=y,_**suspend=n**_,address=9009

![Server Command](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Server_Command.png)


2.a In Eclipse IDE, open Debug perspective using Window -> Perspective -> Open Perspective -> Debug

2.b Go to Run -> Debug Configurations -> (New) Remote Java Application

Sample:

Name: restserver

Select project: jersey-core-1.9

Connection Type: Standard (Socket Attach)

Connection Properties:

Host: 10.10.70.221

Port: 9009

![Debug Configurations Connect](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Debug_Configurations_Connect.png)

3. Click Apply
And Debug buttons

4. Wait for debugger to be launched.

![Connected To Remote JVM](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/ConnectedToRemoteJVM.png)

5. Set breakpoints. These are persisted across IDE restarts.

![View Breakpoint](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Set_a_Breakpoint.png)

6. Let the test case run.

7. Wait for the thread to be suspended at the breakpoint. This is shown in the Debug perspective in Eclipse IDE.
![Breakpoint Hit](https://github.com/kdevarasetty/kdevarasetty.github.io/blob/master/Breakpoint_Hit(Debug_Perspective).png)

8. Debug, ie., step into, step out etc, as a regular java application.

9. "suspend=n" in the first point starts the server process without interruption. If you need to debug the start phase itself, then use "suspend=y" instead. This will pause the server until the debug client connects to the server on the debug port.

Note: Because a server is typically a multi-threaded application with executor framework, step functions will jump threads(not always) and debugging will be lost. So, it is necessary to have additional breakpoints.