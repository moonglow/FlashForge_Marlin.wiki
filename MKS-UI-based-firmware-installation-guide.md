- You need to get and install external **SPI FLASH** module ( it needs to store all needed UI graphics and fonts ), i recommends you to buy pre soldered module from AliExpress, it cheap ( about US $1.5 ) and easy to install. Module marked as **W25Q128** and it has 128Mbit of storage size. Link ( only for reference ) [W25Q128](https://aliexpress.ru/item/1005001613123749.html)
- You need to remove Wi-Fi card from it socket, and connect **SPI FLASH** to socket, according to this scheme: [[Wi-Fi Socket Pinout|FlashForge-WIFI-module-pinout]]

| W25Q128 module | Wi-Fi socket |
|----------|----------|
| 6 - VCC | 01 - WIFI_VCC_33 |
| 5 - CS | 08 - WIFI_SPI2_CS |
| 4 - DO | 05 - WIFI_SPI2_MISO |
| 3 - GND | 02 - GND |
| 2 - CLK | 04 - WIFI_SPI2_CLK |
| 1 - DI | 03 - WIFI_SPI2_MOSI |
- After MKS UI firmware was flashed you need to unpack and copy assets folder to your SD CARD root, [assets.zip](https://github.com/moonglow/FlashForge_Marlin/files/6617301/assets.zip), printer will read and install all needed graphics from this folder at firmware boot.
***
| MKS UI model preview |
|----------|
|![mks_ui](https://user-images.githubusercontent.com/1655387/120157267-83602380-c1fb-11eb-9f93-14aecdee5a28.jpg)|

Small video shows MKS UI in action: [YouTube](https://www.youtube.com/watch?v=NVadaPB5D4Q), [YouTube](https://www.youtube.com/watch?v=KVw4Sij5VpY)
