# Setup the LEGO Mindstrom EV3
<img align="right" src="http://www.pgs-holzwickede.de/wordpress/wp-content/uploads/2015/09/mindstorms-schriftzug.png" width="300">

## Prepare SD-Card for system image
First you need a SD-Card at least 8 GB and highest 32 GB  to install there a system image of the leJos system. Only with that system you can start your LEGO robot to develop your own software in java. If the SD-Card is not empty, you need to clear them and insert it in your card reader.

## Install the leJos_EV3
* [Download leJos EV3](https://sourceforge.net/projects/ev3.lejos.p/files/latest/download?source=files)

Now you need to install the downloaded leJos EV3 system to your computer. In the end you get a link to download the specific system image for your robot. Download it and write it with the software on your SD-Card.

## Install eclipse leJos Add-On
If you want develop your software in eclipse, you can add a special tool for create a leJos project. For that go to Help -> Install New Software and put in "http://lejos.sourceforge.net/tools/eclipse/plugin/ev3" for install the add on. Now you can create our own leJos project in java.

## Connect to EV3 using leJos
### USB
* Connect the EV3 to your computer with the USB cable

#### Windows 7 and 8
* Download this zip package, [rndis.zip](http://clab2.phbern.ch/lego/EV3Autonom/download/rndis.zip)
* Unpack the file
* Start your Device-Manager
* Click the right mouse button at RNDIS/Ethernet Gadget and choose update driver software
* Search the driver software on your computer
* Set the path to the unpacked zip file and start the installation

#### Windows 10
* Download this zip package, [rndis.zip](http://clab2.phbern.ch/lego/EV3Autonom/download/rndis.zip)
* Unpack the file
* Start your Device-Manager
* Click the right mouse button at RNDIS/Ethernet Gadget and choose update driver software
* Search the driver software on your computer
* Set the path to the unpacked zip file and start the installation

### Bluetooth
* Start your EV3
* Choose Control Conter -> Add new Device, choose EV3
* You need to compare the numbers for the connection
* Click the right mouse button at EV3, choose create connection, access point
* The installation is running

### WLAN
* For this, you need a USB-WLAN adapter for the EV3 ([Edimax EW 7811UN](http://www.edimax-de.eu/edimax/merchandise/merchandise_detail/data/edimax/de/wireless_adapters_n150/ew-7811un), [Netgear WNA1100](http://www.netgear.de/home/products/networking/wifi-adapters/WNA1100.aspx?cid=wmt_netgear_organic))
* Put the USB-Stick into the robot and start the system
* In the menu you can connect your robot to a wireless router
* Now you can choose the new ip address to connect your computer with the EV3

## Start the application
* Use our [releases](https://github.com/FleeAndCatch-Dev/FleeAndCatch-Docs/wiki/Releases#lego-mindstorm-ev3-lejos)
* Download our repository to build your own EV3 leJos application

# Setup the server application
<img align="right" src="https://upload.wikimedia.org/wikipedia/de/e/e1/Java-Logo.svg" height="100">

* Use our [releases](https://github.com/FleeAndCatch-Dev/FleeAndCatch-Docs/wiki/Releases#java-server-application)
* Download our repository to build your own server application

# Setup the mobile application
<img align="right" src="https://www.xamarin.com/content/images/pages/branding/assets/xamarin-logo.png" width="250">

* Use our [releases](https://github.com/FleeAndCatch-Dev/FleeAndCatch-Docs/wiki/Releases#xamarin-mobile-application) for your specific device
* Download our repository to build your own mobile application

##Build your own application with our sources
For this, you need some basics about Xamarin and the tools for build an application, of example Xamarin Studio for Mac or Visual Studio for Windows and Linux. For this have a look in some Xamarin tutorials or contact us.