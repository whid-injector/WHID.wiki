# **What is WHID?**

It stands for WiFi HID Injector. 
It is a WiFi remotely-controlled {Keyboard, Mouse} Emulator.
Practically is an USB Rubberducky or BadUSB device on Steroids!

**Video Introduction**  https://youtu.be/U-TtobZXJcw

**Blog Post** https://whid-injector.blogspot.lt/2017/04/whid-injector-how-to-bring-hid-attacks.html

# **Where to Buy?** 

http://www.ebay.com/itm/Cactus-WHID-WiFi-HID-InjectorAn-USB-Rubberducky-On-Steroids-for-hackers-pentests-/252927790606

https://www.aliexpress.com/item/Cactus-Micro-compatible-board-plus-WIFI-chip-esp8266-for-atmega32u4/32318391529.html

# **Main Requirements**

- Arduino IDE

- esptool from https://github.com/whid-injector/esptool  Checkout https://learn.adafruit.com/building-and-running-micropython-on-the-esp8266/flash-firmware on how to install it!

First of all you need to install the ESP8266 Libraries.
- Go on File > Preferences > Additional Board Manager URLs
- Paste there http://arduino.esp8266.com/stable/package_esp8266com_index.json and press OK
- Go Tools > Board: > Board Manager
- Type ESP8266 and Install the 2.3.0 version.

# **How To Configure WHID software (WINDOWS)**
**[VIDEO]** https://youtu.be/MRGUSPW-Cr0

# **How To Configure WHID software (OSX)**
**[VIDEO]** https://youtu.be/3FOLTxtehf0

`git clone https://github.com/whid-injector/esptool`

`cd esptool/`

`sudo pip install pyserial`

`sudo python ./setup.py install`

`python esptool.py --port=/dev/cu.usbmodem1411 -b 115200 write_flash 0x00000 ../WHID/sketches/cactus_micro_rev2/ESP_Sketch/compiled.bin `

# **Third Party Softwares**
## USaBuse
https://github.com/sensepost/USaBUSe

coming soon...

## Wifi Ducky

https://github.com/spacehuhn/wifi_ducky

    ###[IMPORTANT]###
    If you wanna switch from WHID software to WifiDucky (or viceversa), 
    you HAVE to erase the ESP's Flash:
    python esptool.py -p WHID-PORT erase_flash

    You need to do it AFTER uploading the ESP_Programmer.ino and BEFORE uploading the ESP_Sketch.ino (or esp8266_wifi_duck.ino).


    ###[IMPORTANT]###
    It is recommended to reduce Wifi Ducky's Serial speed from:
    #define BAUD_RATE 57200 to #define BAUD_RATE 9600
    In https://github.com/spacehuhn/wifi_ducky/blob/master/arduino_wifi_duck/arduino_wifi_duck.ino
    and https://github.com/spacehuhn/wifi_ducky/blob/master/esp8266_wifi_duck/esp8266_wifi_duck.ino


For the Wifi Ducky you also need to install the following Libraries
- ESPAsyncWebServer - https://github.com/me-no-dev/ESPAsyncTCP/archive/master.zip
- ESPAsyncTCP - https://github.com/me-no-dev/ESPAsyncWebServer/archive/master.zip

How to install Libraries in Arduino:
https://www.baldengineer.com/installing-arduino-library-from-github.html

**[VIDEO] How to configure Wifi Ducky (WINDOWS)** https://youtu.be/PGa_ByyQw8Q

## WiDucky

coming soon...

# **How to Revive a Bricked WHID device**

Incorporating all of the USB tasks on a single chip is an awesome feature that makes the WHID and boards like it truly unique. But it also places more stress on a single chip, and if anything goes wrong with that chip, the board becomes nearly unusable. It’s not uncommon for WHID’s to become “bricked” and unprogrammable. 
But, in most cases, the bricking is reversible!

The most common source of WHID “bricking” is uploading code to it with an incorrectly set board.

To revive the WHID, you’ll need to find a way to upload a sketch to it with the board option correctly set. We can do this with a little help from the bootloader.

First, you’ll need to set the serial port to the bootloader. But that port is only visible when the board is in bootloader mode, so pull the reset line low twice quickly to invoke the bootloader reset feature discussed above. You can quickly press the **reset button**** twice. While the WHID is in the bootloader mode, change the ‘Tools > Serial Port’ menu to the bootloader COM port. Quick! You’ve only got eight seconds. [On Windows, the bootloader’s COM port number is usually one number higher than the Cactus Micro’s regular port number.]

****The reset button is a HALL sensor, that means you need to place a magnet close that side of the PCB, in order to simulate the "button pressure". And yes, it works also with WHID inside the USB case! So you don't need to extract the PCB from the plastic case everytime!** :smiley:

![](http://i.imgur.com/pAclUTM.jpg)

**For Cactus Micro Rev2:**

http://wiki.aprbrother.com/wiki/Cactus_Micro_Rev2_Troubleshooting_and_FAQ#How_to_Revive_a_.E2.80.9CBricked.E2.80.9D_Cactus_Micro


# **General Resources**

- https://learn.adafruit.com/building-and-running-micropython-on-the-esp8266/flash-firmware


