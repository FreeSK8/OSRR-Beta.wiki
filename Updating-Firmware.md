### Do I need to update Firmware?
* If you are in beta, probably not, at least not yet. It's a somewhat clunky process if you've not worked with Arduino before. This is primarily for those that would like to update their settings or experiment with the dev firmware. It is recommended to wait until final beta 0.5 firmware is released, as it allows for configuration on remote. 

## One-Time Setup of Arduino IDE 

### 1. Install the Arduino IDE (tested on 1.8.9 Windows/Linux). 
* Launch it to ensure appropriate User folders are created.
### 2. Install library dependencies.
* Download the [OSRR Repository](https://github.com/DresnerRobotics/OSRR)
* Navigate to the OSRR-Firmware Folder.
* Copy the 'libraries' & 'OSRR-rev1' folders inside OSRR-Firmware folder to your Documents/Arduino/ folder.

[[images/osrr-arduino-ss.PNG]]

* Your libraries & Arduino Sketch folders should now contain these contents:

[[images/osrr-lib-ss.PNG]]

[[images/osrr-sketch-ss.PNG]]

### 3. Add ESP32/8266 Board Support to Arduino IDE.
* Open the Arduino IDE, goto: File >> Preferences.
* Enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json` into Additional Board Manager URLs field. 

[[images/osrr-board-mgr-url-ss.PNG]]

* Within the Arduino IDE Menu, goto: Tools >> Boards >> Boards Manager.
* You should now see a board package for 'esp8266' at the bottom of the boards list. 
* Select Install/Update.

[[images/osrr-board-manager-ss.PNG]]

* **You should now exit the Arduino IDE and relaunch it to ensure the updates you made are enabled.**

## Flashing/Updating Firmware

### 1. Open the [OSRR-rev1.ino](https://github.com/DresnerRobotics/OSRR/blob/master/OSRR-Firmware/OSRR-rev1/OSRR-rev1.ino) from the Arduino IDE. 

[[/images/osrr-IDE-ss.PNG]]

### 2. You will be programming the LCD module inside the OSRR directly, which requires that you open up the enclosure & remove the LCD module from its socket. 

### 3. 

### 4. Select the correct Board & Serial Comm Port.

[[images/osrr-board-select-ss.PNG]]
[[images/osrr-commport-select-ss.PNG]]

### WIP 