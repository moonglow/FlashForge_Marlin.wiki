# BE AWARE FIRMWARE WILL BE AVAILABLE SOON


**Needed software:**

* **Dremel 3D20** USB driver ( if you don't have it ): [dremel_3d20_drivers.zip](https://github.com/moonglow/FlashForge_Marlin/files/6657518/dremel_3d20_drivers.zip)
* **Dremel 3D20** firmware updater: [Dremel download page](https://digilab.dremel.com/service-3d20-documentation)
* **Marlin** build for **Dremel**: [Release page](https://github.com/moonglow/FlashForge_Marlin/releases)

***

**Notes:**

**Dremel 3D20** unlike of FlashForge has an older bootloader what does not allow user update firmware from bootloader mode ( i check it with `Bootloader V1.0` version ). That mean what we will do first update from Dremel firmware update tool ( it will update firmware from application mode ) and if we need to revert back to stock firmware or update Marlin we will use printer internal SD card, yep whats not so comfortably, but it better than nothing. Dremel 3D20 is mostly like FlashForge Dreamer NX but without heated bed and chamber fans and chamber temperature sensor.

**Initial install from stock firmware:**

1. Connect your printer to PC with USB cable
2. Unpack `Dremel 3D20 firmware updater`
3. Go to firmware folder ( in my case: `Dremel3D20_Firmware_Update_Package_20180611\firmware` )
4. Backup original firmware ( in my case: `dremel_1.5.20180611.bin`, move to safe place or change file extension from *.bin to something else ), copy our **Marlin** firmware to that folder ( you no need rename it because updater will use any *.bin files from that folder )
5. Run updater tool ( `dremel_firmware.exe` ) you will see first button green ( `Printer Detected` ) this means, that software detect our printer and you can continue
6. Push `Start Firmware Update` button and wait while it finished
7. Reboot your printer and you will see that printer will update the firmware ( progress bar will shows at screen bottom ) and next you will see **Marlin** firmware runed !

**Update Marlin firmware or revert to stock firmware**

1. Turn-off your printer
2. You need open your printers bottom metal shield to get access to printer motherboard and remove internal micro SD card
3. Copy new Marlin firmware or original Dremel firmware with `dremel.bin` name to SD card `sys` folder
4. Insert back microSD card to motherboard socket ( be carefully )
5. Turn-on printer and after **Marlin** firmware be launched you need go to `Settings->Configuration->Advanced Settings->Firmware update trigger`
6. You must to accept `Write trigger?` request
7. Reboot your printer and it will update firmware from SD card `sys` folder
