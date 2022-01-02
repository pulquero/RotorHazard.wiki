![RotorHazard Logo](/pulquero/RotorHazard/blob/BetaHazard/src/server/static/image/RotorHazard%20Logo.svg)

# FAQs (Frequently Asked Questions)

## What is RotorHazard ?

Open-source FPV drone race timing software and hardware design, which provides a multi-node radio frequency race timing system for FPV drone racing with event management and many other facilities.

RotorHazard is a non-commercial open-source project, devised and written by volunteers. The project is listed on Gihub, which provides users with Hardware designs, PCB layouts and Software for FPV Drone Racing and Race Management.  

## What is in the RotorHazard system ?

The RotorHazard system comprises of **Nodes** (which detect the RF signals), **Node-Managers** (which collect and time the data), the **RotorHazard Server** (software to manage the entire system and provide an easy-to-use web-based user interface), as well as various **optional components** such LED boards, Audio etc.

RotorHazard can be equally suited to single user practice sessions, small group races and large organised events. 

In its simplest form, a single node can be connected via USB or WiFi to the RotorHazard Web-based server that runs on any device that can run Python code, such as a Raspberry Pi or a Laptop (Windows, Apple OS and Linux are all supported), where users can get an audio call out of times or view the results on any web browser (eg smartphone). Equally, RotorHazard can handle highly complex hardware setups, involving a start/finish timer, numerous split timers (eg on each gate), LED panels, Audio out, WiFi and 4G/5G routers etc etc. Interfaces and Plugins can be developed, for example for Drop gates and similar starting gate latches, or for Video Streams / OBS.

There are many Hardware options within RotorHazard for collecting the race times, but all are based on "nodes" that detect the passing of the transmitted video signals from each FPV racing drone. The advantage of this approach is that, apart from the FPV Video Transmitter, no additional hardware is required on the drone itself. 

## What Hardware can RotorHazard use - Nodes and Node Manager ?

The RotorHazard node hardware uses RX5808 type receiver modules (nodes) to trigger lap times. The nodes detect the 5.8GHz RF transmission signal strength levels from each drone. The RX5808 Video Receiver modules (VRXs) provide the system with a stream of RSSI numbers. The hardware also includes a node-manager (eg an MPU board) to collect and timestamp the RSSI levels from the nodes and detect the RF signal peaks, which indicate actual drone passes. 

Physically, users can choose from a variety of low-cost MPU boards which can be used as node-managers. The node-managers can be Arduino boards, such as Nano 328 boards, STM32 boards (such as Blue Bill), ESP32/8266/M5Stack boards and the like. Equally, RotorHazard has interfaces for hardware from other similar systems, including ImmersionRC's LapRF and Puck, Chorus32 and Delta5. Also, the RotorHazard server itself has the ability to provide Software-based nodes, for example for testing purposes.

Node managers can control several nodes at once, or just one node at a time. Moreover, node managers can get a single node to be switched between frequencies rapidly, thus providing the ability to time several quads with a single node (acting as multi-nodes). 

The interface between the nodes (VRXs) and the node-manager is hard-wired. RotorHazard provides several PCB designs which users can get printed (eg JCLPCB, PCBWay etc) for themselves, or purchased ready-printed (eg on eBay). 

Each node listens on a specified frequency and communicates times to a central server (usually a Raspberry pi). The server's front-end interface, which any device on the same network can connect to via web browser, offers race organizer management and pilot/spectator information. RotorHazard supports up to multiple nodes (currently up to 16).

There are various options for interfacing the node-manager with the RotorHazard server and ancillary Hardware (LEDs, Audio etc), such as I2C, Serial Bus, USB, Ethernet, Bluetooth etc.

## What is the Node Manager firmware for RotorHazard ?

## What is the RotorHazard Server Software ?

## What other optional Hardware can RotorHazard use ?


# Resources

## Quick start

To install/upgrade:
```
./install.sh
```
(Written for Raspberry Pi. Can take a long time if your system is out-of-date).

To run the server:
```
cd src
python3 -m server.server
```

To run the scanner tool:
```
cd src
python3 -m tools.scanner COM3
```

To run the RSSI dump tool:
```
cd src
python3 -m tools.rssi_dump COM3 5890
```

To run the tests:
```
cd src
python3 -m unittest discover
```

## Documentation

Documentation for RotorHazard may be found here (as well as at [README.md](/pulquero/RotorHazard/blob/BetaHazard/doc/README.md) )

Installation / Upgrade Notes
To install RotorHazard on a new system, see the instructions in [Software Setup.md](/pulquero/RotorHazard/blob/BetaHazard/doc/Software%20Setup.md)

Use the commands below to update an existing RotorHazard installation to this version. (Before updating, any currently-running RotorHazard server should be stopped.)

cd ~
wget https://codeload.github.com/Pulquero/RotorHazard/zip/BetaHazard -O temp.zip
unzip temp.zip
mv RotorHazard RotorHazard.old
mv RotorHazard-BetaHazard RotorHazard
rm temp.zip
cp RotorHazard.old/src/config.json RotorHazard/src/
cp RotorHazard.old/src/database.db RotorHazard/src/
The previous installation ends up in the 'RotorHazard.old' directory, which may be deleted or moved.

The minimum version of Python supported is 3.5. If your Python is older than this, you should upgrade using the steps in the Software Setup document under "5. Install Python."

The RotorHazard server dependencies should also be updated (be patient, this command may take a few minutes):

Run the install.sh script in src folder (designed for Raspberry Pi Raspbian)

cd ~/RotorHazard/src/
sudo pip install --upgrade --no-cache-dir -r requirements.txt
(Note: if using non-Pi server, then use this command instead 
       sudo pip install --upgrade --no-cache-dir -r reqsNonPi.txt)

#RotorHazard Node Code
Upgrade Node code as necessary (see the /src/node folder). You need an IDE software like Arduino IDE or PlatformIO to compile and upload the firmware. At present, RH-OTA doesn't work with this Pulquero fork.

Issues
If you encounter a bug, please report it using the Issues page on GitHub. When reporting issues, using the "Download Logs" button and including the generated '.zip' file is highly recommended (see below).

The Server Log may be displayed via the "View Server Log" item in the drop-down menu. Clicking on the "Select Text" button will select all the displayed log text, which may then be copied and pasted. Clicking on the "Download Logs" button will create and download a '.zip' archive file containing all available log files and the current configuration and database files.

For instructions on how to build and operate the current version of RotorHazard, follow the [Documentation] in this Wiki

See the [RotorHazard Build Resources](/pulquero/RotorHazard/blob/BetaHazard/resources) page for information on race-timer circuit boards and 3D-printable cases.

An easy-to-build single-node version of RotorHazard may also be constructed; see [doc/USB Nodes.md](/pulquero/RotorHazard/blob/BetaHazard/doc/USB%20Nodes.md) for more info.

**Note:** The 'main' branch in the GitHub repository will usually contain the latest development code, which may not be stable.

## Migrating from Delta5
RotorHazard is compatible with the hardware specifications of the [Delta5 Race Timer](https://github.com/scottgchin/delta5_race_timer). Install the software on  existing hardware per the [setup instructions](doc/Software%20Setup.md), ensuring that you complete a [re-flash of the Arduinos](/pulquero/RotorHazard/blob/BetaHazard/doc/Software%20Setup.md#rotorhazard-node-code).

## Installation and Setup Tool (RH-OTA)
*** NOTE: At present the RH-OTA tool is not aligned with this version of RotorHazard ***

Paweł Fabiszewski developed a tool that can install or upgrade the server, flash the proper code to the nodes, and even help with network and Raspberry Pi setup tasks. Some wiring is required for node flashing.<br />
[Full description and tutorial](https://www.instructables.com/id/RotorHazard-Updater/?fbclid=IwAR0d9w6a4B-tHQFbaKbMjtv1zfdtELCGmKbggA5IK6KKnB8VeXiQv170KaM)<br />
[Project GitHub Repository](https://github.com/szafranski/RH-ota)

## Construction, Installation and Basic Usage Tutorial
*** NOTE: At present the pre-built SD-card image does not contain this version of RotorHazard, but the image can be used and then upgraded afterwards (see Upgrade Notes above) ***

Dean Fourie covers hardware purchasing, PCB population, and software setup in this very detailed multi-page article. Dean also mantains pre-built SD-card image files for the latest stable and beta releases and makes them available for download.<br />
[https://deanfourie.me/delta5-lap-timer/](https://deanfourie.me/delta5-lap-timer/)

## Marshal Demonstration Video
Klaus Michael Schneider provides a video walkthrough of the Marshal page, explaining post-race recalibration and lap recovery.<br />
[https://www.youtube.com/watch?v=xLMa-gRObHI](https://www.youtube.com/watch?v=xLMa-gRObHI)

## AcroBaix Team Video Series:
The AcroBaix Team has produced a series of videos in Spanish covering the timer, calibration, marshaling, and other relevant topics.<br />
[https://www.youtube.com/channel/UCLn014XZdAuH_ZFa6KC9ksw](https://www.youtube.com/channel/UCLn014XZdAuH_ZFa6KC9ksw)

## ET's RotorHazard Pages
ET maintains information about the RotorHazard project, covering technical details and build notes.<br />
http://www.etheli.com/rotorhazard