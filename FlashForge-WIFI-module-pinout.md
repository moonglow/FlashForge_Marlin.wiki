**NEW** MOTHERBOARD WIFI SOCKET PINOUT

```
 ________________________
| (0) (0)                |
|                        |
|                        |
|                        |W
|                        |I
|                        |F
|                        |I
|[11][09][07][05][03][01]|
|[12][10][08][06][04][02]|
|                        |
|________________________|


PINOUT:
01 - WIFI_VCC_33 ( WIFI_VCC_ON PORT_B11 active -> low )
02 - GND
03 - WIFI_SPI2_MOSI
04 - WIFI_SPI2_CLK
05 - WIFI_SPI2_MISO
06 - PORT_D12
07 - PORT_G3
08 - WIFI_SPI2_CS ( PORT_B12 )
09 - PORT_G2
10 - GND
11 - WIFI_USART6_RX ( PORT_C7 )
12 - WIFI_USART6_TX ( PORT_C6 )
```
----
**OLD** MOTHERBOARD WIFI SOCKET PINOUT
```
 ____________________
| (0) (0)            |
|                    |
|                    |
|                    |
|                    |
|                    |
|                    |
|[09][07][05][03][01]|
|[10][08][06][04][02]|
|WIFI                |
|____________________|

PINOUT:
01 - WIFI_VCC_33 ( WIFI_VCC_ON PORT_B11 active -> low )
02 - GND
03 - WIFI_SPI2_MOSI
04 - WIFI_SPI2_CLK
05 - WIFI_SPI2_MISO
06 - PORT_D12
07 - PORT_G3
08 - WIFI_SPI2_CS ( PORT_B12 )
09 - PORT_G2
10 - GND
```

***

ENDSTOP SOCKET
```
 ________________
|[01][02][03][04]|
 ----------------
     |______|

1 - VCC
2 - GND
3 - GND
4 - SIGNAL
```
