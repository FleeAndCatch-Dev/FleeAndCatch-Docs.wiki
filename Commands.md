# Communication Commands
## All
### Connection

This command starts or stops a connection to a exist backend service in the local network. For the connection, you need the ip address of the service.

| Objects        | Definition           |
| ------------- |:-------------:|
| String id     | Represents the sub commands |
| String type   | Represents a command of the sub command |
| String apiid  | Represents the id of the api |
| ClientIdentification identification | Represents the identification object of the connected client |

Sub commands:
* Connect
* Disconnect

## App and Backend
### Synchronization

This command synchronize the data of the different devices. The Application and Backend use some more commands for synchronize the hole data.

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

### Szenario

This command control the object of a szenario and handle the different operations that exist of the szenarios.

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

### Exception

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

## Robot
### Synchronization
#### CurrentRobot
### Control