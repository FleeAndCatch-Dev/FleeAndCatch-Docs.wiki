<img align="right" src="https://github.com/FleeAndCatch-Dev/FleeAndCatch-Docs/blob/master/documentation/images/logos/UWP/FleeAndCatch_Logo.png" width="200">

# The idea behind FleeAndCatch

Our idea behind the project is to control a big swarm behavior of little robots for a teamwork of same or different robot arts and handling the communication between them. The main part of the projct shows the server application as the head, there is going the hole of control for the system.

# The technical base

For our different applications, we use some popular technical basics. In the mobile app, we use [Xamarin](https://www.xamarin.com/) to develop a cross platform application for Android, iOS and Windows to support a huge range of devices. The desktop and robot application is develop with java to run that on Windows and Linux platforms. For run the java application on the LEGO EV3 robot, we use the [LeJos](http://www.lejos.org/) environment with a java runtime and the EV3 libraries with interfaces of different components.

# Our functionalities

## Spectator

In the spectator szenario, you can choose a runnable szenario to get some informations about that. The app sends for this the hole time a synchronization command to get always the actual data of this szenario.

## Control

In the control szenario, you can choose a active robot from a list and control him in a new szenario. This szenario only accept the control of one robot. For the control, we use the sensors of the mobile device and send commands of that basic.

## Synchron

In the synchron szenario, you can choose a list of robots with a minimum size of two. All robots in this szenario get the same commands to look like a swarm behavior. This is the simplest version of a swarm behavior.

## Follow

In the follow szenario, you can choose a list of robots with a minimum size of two. You control the first robot with the app from your mobile device, the other robots get a position from the next robot in the list, where they must to drive. This is on of the difficult swarm behavior functions.

## Flee

In the follow szenario, you can choose a list of robots with a minimum size of two. You control the first robot with the app from your mobile device, the other robots get a position from the next robot in the list, where they must to drive. This is on of the difficult swarm behavior functions.

## Catch

In the follow szenario, you can choose a list of robots with a minimum size of two. You control the first robot with the app from your mobile device, the other robots get a position from the next robot in the list, where they must to drive. This is on of the difficult swarm behavior functions.