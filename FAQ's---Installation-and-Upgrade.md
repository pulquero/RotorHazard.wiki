## Installation

To install RotorHazard on a new system, see the Quick Start instructions below, or in [Software Setup.md](/pulquero/RotorHazard/blob/BetaHazard/doc/Software%20Setup.md)

## Quick start

Download the Source Code zip file from the Releases Page (https://github.com/pulquero/RotorHazard/releases)

To install/upgrade:
```
./install.sh
```
(Can take a long time if your system is out-of-date).

To run the server:
```
cd src
python3 -m rh.server
```

To run the scanner tool:
```
cd src
python3 -m rh.tools.scanner COM3
```

To run the RSSI dump tool:
```
cd src
python3 -m rh.tools.rssi_dump COM3 5890
```

To run the tests:
```
cd src
python3 -m unittest discover
```

## Node tuning/calibration

In the Settings page:
 - turn-off AI calibration,
 - turn-on auto-calibration,
 - turn-off adaptive calibration.

Run a race, marshal the laps so they are correct,
hit Commit Changes.
The enter/exit levels should now have been adjusted.


##Update
Use the commands below to update an existing RotorHazard installation to this version. (Before updating, any currently-running RotorHazard server should be stopped.)

cd ~<br>
wget https://codeload.github.com/Pulquero/RotorHazard/zip/BetaHazard -O temp.zip<br>
unzip temp.zip<br>
mv RotorHazard RotorHazard.old<br>
mv RotorHazard-BetaHazard RotorHazard<br>
rm temp.zip<br>
cp RotorHazard.old/src/config.json RotorHazard/src/<br>
cp RotorHazard.old/src/database.db RotorHazard/src/<br>
The previous installation ends up in the 'RotorHazard.old' directory, which may be deleted or moved.

The minimum version of Python supported is 3.5. If your Python is older than this, you should upgrade using the steps in the Software Setup document under "5. Install Python."

The RotorHazard server dependencies should also be updated (be patient, this command may take a few minutes):

Run the install.sh script in src folder (designed for Raspberry Pi Raspbian)

cd ~/RotorHazard/src/<br>
sudo pip install --upgrade --no-cache-dir -r requirements.txt<br>
(Note: if using non-Pi server, then use this command instead <br>
       sudo pip install --upgrade --no-cache-dir -r reqsNonPi.txt)

## RotorHazard Node Code
Upgrade Node code as necessary (see the /src/node folder). <br>
You need an IDE software like Arduino IDE or PlatformIO to compile and upload the firmware. <br>
At present, RH-OTA doesn't work with this Pulquero fork.
