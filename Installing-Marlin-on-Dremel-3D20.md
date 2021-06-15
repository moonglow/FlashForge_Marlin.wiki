**Needed software:**

* Dremel 3D20 USB driver ( if you don't have it ): [dremel_3d20_drivers.zip](https://github.com/moonglow/FlashForge_Marlin/files/6657518/dremel_3d20_drivers.zip)
* Dremel 3D20 firmware updater: [Dremel download page](https://digilab.dremel.com/service-3d20-documentation)
* Marlin build for Dremel: [Release page](https://github.com/moonglow/FlashForge_Marlin/releases)

**Notes:**

**Dremel 3D20** unlike of FlashForge has an older bootloader what does not allow user update firmware from bootloader mode ( i check it with `Bootloader V1.0` version ). That mean what we will do first update from Dremel firmware update tool ( it will update firmware from application mode ) and if we need to revert back to stock firmware or update marlin we will use printer internal SD card, yep whats not so comfortably, but it better than nothing. Dremel 3D20 is mostly like FlashForge Dreamer NX but without heated bed and chamber fans and chamber temperature sensor.

**Initial install from stock firmware:**

1. Install `Dremel 3D20 firmware updater`


.... TODO ...