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
| 117 | Wrong identification type of device. Interpreter.connection() |
| 118 | Wrong connection type of json command. Interpreter.connection() |
| 119 | Robot can not get a list of robots. Interpreter.synchronization() |
| 120 | Robot can not get a list of szenarios. Interpreter.synchronization() |
| 121 | Robot can not get a szenario. Interpreter.synchronization() |
| 122 | Wrong synchronization type of json command. Interpreter.synchronization() |
| 123 | Wrong szenario type of json command. Interpreter.szenario() |
| 124 | This szenario doesn't exist any more. SzenarioController.close() |
| 125 | The client to send the json command doesn't exist any more. Interpreter.szenarioControl() |
| 126 | Wrong control type of json command. Interpreter.szenarioControl() |
| 127 | Unknown exception in json command. Interpreter.exception() |
| 128 | Wrong exception type of json command. Interpreter.exception() |
| 129 | Wrong control type of json command. Interpreter.control() |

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
| 217 | Invoke steering thread. RobotControll.initComponents() |

# FleeAndCatch - App

| Exception id | Definition |
| ------------- |:-------------:|
| 300 | The object could not parse into a json object. Command.toJsonObject() |
| 301 | The connection could not established. Client.Listen() |
| 302 | The created socket doesn't exist any more. Client.Listen() |
| 303 | The json command could not receive. Client.ReceiveCmd() |
| 304 | The json command could not send. Client.SendCmd() |
| 305 | The device could not disconnect. Client.Disconnect() |
| 306 | There is no connection to the backend. Client.Close() |
| 307 | The given ip address could not parse. Client.ParseAddress() |
| 308 | The json command could not parse. Client.checkCmd() |
| 309 | The connection already exist. Client.Connect() |
| 310 | Wrong command type of json command. Interpreter.Parse() |
| 311 | The json commad doesn't exist. Interpreter |
| 312 | Wrong connection type of json command. Interpreter.Connection() |
| 313 | Wrong synchronization type of json command. Interpreter.Synchronization() |
| 313 | Wrong szenario type of json command. Interpreter.Szenario() |
| 314 | Wrong exception type of json command. Interpreter.Exception() |
| 315 | The address for communication is empty. SignInPageModel.BSignIn_OnCommand() |
| 316 | Could not connect to the backend. SignInPageModel.Connect() |
| 317 | The szenario could not generate. RobotListPageModel.BContinue_OnCommand() |
| 318 | The robot could not be update. RobotListPageModel.UpdateRobotList() |
| 319 | Wrong szenario type. SzenarioInformationPageModel.BStart_OnCommand() |
| 320 | There doesn't exist a szenario. ControlPageModel.Init() |
| 321 | There doesn't exist a szenario. SpectatorPageModel.Init() |
| 322 | There is no connection to the backend. RobotListPageModel.UpdateRobotList() |
| 323 | There is no connection to the backend. SzenarioListPageModel.UpdateSzenarioList() |
| 399 | Not implemented. |