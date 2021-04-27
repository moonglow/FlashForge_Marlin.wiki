## FF Firmware writer is most easiest way to write Marlin or back to original firmware.

![ff_writer](https://user-images.githubusercontent.com/1655387/114072236-b1d01b00-98aa-11eb-8799-d7ad80c99dff.png)

1. Make sure what you have FlashPrint installed and it works with your printer ( FlashPrint not used, but we must check it )
2. FlashPrint installer will also install device drivers needed by my tool, but you can do it manually, default driver location is here:
`X:\Program Files\FlashForge\FlashPrint\driver\`
3. Download [ff_flasher.zip](https://github.com/moonglow/FlashForge_Marlin/files/6280907/ff_flasher.zip)
4. Choose your firmware with `OPEN` button
5. Push `START` button ( printer waiting time 30 second )
6. Turn on your printer
7. Update process will start automatically


Tool will await for USB bootloader ( it will appear shortly while FlashForge logo ) with VID = 0x0315 and PID 0x0001/0x0005/0x000A
