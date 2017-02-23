# General

Here you can see the exception code of this project and the definitons. For every application exist specified exception codes, which they can alway be verify. The first number represents the application and the last two numbers represents the logical id of the exception.

| Exception id | Application |
| ------------- |:-------------:|
| 1 | Backend |
| 2 | Robot |
| 3 | App |

# FleeAndCatch - Backend

| Exception id | Definition |
| ------------- |:-------------:|
| 100 | Could not instance the user interface. Program.main() |
| 101 | Could not open the server socket. Server.open() |
| 102 | Invoke the open server thread. Server.listen() |
| 103 | The server socket is null. Server.listen() |
| 104 | Could not set no delay to the socket. Server.listen() |
| 105 | Could not send the handleDisconnection excpetion. Server.listen() |
| 106 | Could not instance the streams for communication. Server.newClient() |
| 107 | The generated streams doesn't exist any more. Server.newClient() |
| 108 | Could not send json data. Server.sendCmd() |
| 109 | Could not receive json data. Server.receiveCmd() |
| 110 | Could not remove the client. Server.removeClient() |
| 111 | Could not generate json string. Server.checkCmd() |
| 112 | The disconnected device doesn't exist any more. Server.handleDisconnection() |
| 113 | Could not parse the string into an json object. Interpreter.parse() |
| 114 | Wrong apiid of the json string. Interpreter.parse() |
| 115 | Wrong command type of the json command. Interpreter.parse() |
| 116 | The json object does't exist any more. Interpreter.parse() |

# FleeAndCatch - Robot

| Exception id | Definition |
| ------------- |:-------------:|
| 200 | Could not instance the selected robot. ViewController.getSelectedRobot() |
| 201 | Could not instance the sensors of the robot. Robot.initComponents() |
| 202 | Could not connect to the backend, unknown host. Client.startConnection() |
| 203 | Could not connect to the backend, io exception. Client.startConnection() |
| 204 | Could not set no delay to the socket. Client.startConnection() |
| 205 | Lost the connection. Client.startConnection() |
| 206 | Could not connect to the backend, time out. Client.startConnection() |
| 207 | Invoke connection thread. Client.startConnection() |
| 208 | Could not receive the json data. Client.receiveCmd() |
| 209 | Could not send the json data. Client.sendCmd() |
| 210 | Could not disconnect from the backend. Client.disconnect() |
| 211 | Wrong connection type in json data. Interpreter.connection() |
| 212 | Wrong control type in json data. Interpreter.control() |
| 213 | Undefinied exception. Interpreter.exception() |
| 214 | Wrong exception type in json data. Interpreter.exception() |
| 215 | Wrong command type in json data. Interpreter.parse() |
| 216 | Wrong apiid in json data. Interpreter.parse() |
| 216 | Invoke steering thread. RobotControll.initComponents() |

# FleeAndCatch - App

| Exception id | Definition |
| ------------- |:-------------:|
| 300 | definition |