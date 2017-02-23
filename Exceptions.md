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
| 100 | Could not instance the user interface. Program.main() |
| 100 | Could not instance the user interface. Program.main() |
| 100 | Could not instance the user interface. Program.main() |
| 100 | Could not instance the user interface. Program.main() |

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