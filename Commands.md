# All
## Connection

The connection command starts or stops a connection to an existent backend service in the local network. For the connection, you need the ip address of the service.

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| ClientIdentification identification | Represents the identification object of the connected client |

Sub commands:
* Connect
* Disconnect

## Exception

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| ClientIdentification identification | Represents the identification object of the connected client |
| Exception exception | Represents the current exception |

Sub commands:
* Undefinied
* Unhandeld disconnection

# App and Backend
## Synchronization

The synchronization command synchronize the data of the different devices. The Application and Backend use some different commands for synchronize the hole data.

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| ClientIdentification identification | Represents the identification object of the connected client |
| List<Szenario> szenarios | Represents a list of all current szenarios |
| List<Robot> robots | Represents a list of all current robots |

Sub commands:
* AllRobots
* CurrentRobot
* AllSzenarios
* CurrentSzenario

## Szenario

The szenario command controls the object of a szenario and handle the different operations that exist of the szenarios.

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| ClientIdentification identification | Represents the identification object of the connected client |
| Szenario szenario | Represents the current szenario |

Sub commands:
* Init
* Begin
* End
* Control
* Synchron
* Follow

# Backend and Robot
## Synchronization

The synchronization command synchronize the data of the different devices. The Backend and Robot use some different commands for synchronize the hole data.

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| ClientIdentification identification | Represents the identification object of the connected client |
| List<Robot> robots | Represents a list of all current robots |

Sub commands:
* CurrentRobot

## Control

The control command controls the robot with different sub commands.

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| Robot robot | Represents the current robot |
| Steering steering | Represents the steering of the robot |

Sub commands:
* Begin
* End
* Start
* Stop
* Control

## Position

The position command set a position to the robot to drive automatic to them.

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| Robot robot | Represents the current robot |
| Position position | Represents the position to drive |
| Steering steering | Represents the steering of the robot |

Sub commands:
* Begin
* End
* Start
* Stop
* Control