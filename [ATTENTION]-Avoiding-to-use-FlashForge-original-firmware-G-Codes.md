If you use **Marlin** firmware you may also need to change your start/stop G-Codes in your favorite slicer software. Do not copy start/stop G-Codes from original firmware, some of them do nothing other one will works not as expected and other one **dangerous** to use. Read [Marlin G-Codes guide](https://marlinfw.org/meta/gcode/) to check what G-Codes you are using.

Example ( original firmware G-codes ):

`M140/M104` - original firmware will wait for temperature, Marlin will not wait for it

`M907 X100 Y100 Z40 A100 B20` - original firmware sets motor current via **raw value**, Marlin firmware use readable current value, as example `M907 X0.7 Y0.7 Z0.35 A0.7 B0.7` that means XYAB motor has 0.7 Amps and Z motor has 0.35 Amps, but if you use original code you will sets maximum values for all motors and it can be dangerous because you overheat motor and can melt plastic motor mount.

Some of issues with such examples: [Issue #9](https://github.com/moonglow/FlashForge_Marlin/issues/9) [Issue #23](https://github.com/moonglow/FlashForge_Marlin/issues/23)