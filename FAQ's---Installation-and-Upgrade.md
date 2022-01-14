## Installation / Upgrade

To install RotorHazard on a new system, see the instructions in [Software Setup.md](/pulquero/RotorHazard/blob/BetaHazard/doc/Software%20Setup.md)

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
