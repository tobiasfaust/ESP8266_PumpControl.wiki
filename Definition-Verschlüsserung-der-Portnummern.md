Jedes Ventil benötigt eine eigene und eindeutige Portnummer. Diese Nummer spiegelt die verwendete Hardware wider. Jeder Hardwaretyp hat einen eigenen Nummernkreis. Die Angabe der Portnummer gestaltet sich wie folgt:

### TB6612FNG Controller
Hier müssen ggf. die Lötbrücken auf der Rückseite gesetzt werden.

[[images/TB6612FNG.jpg]]

| AD1   | AD0   | Address| Port range|
| :---: | :---: | :---: | :---: |
| ''1''| ''1''| 0x2D| 10, 11|
| ''1''| ''0''| 0x2E| 12, 13|
| ''0''| ''1''| 0x2F| 14, 15|
| ''0''| ''0''| 0x30 (Default)| 16, 17|


### PCF8574A Controller:
Dieser Controller ist einfach mittels Jumper einzustellen

[[images/pcf8574.jpg]]

| A0   | A1   | A2   | Address| Port range|
| :---: | :---: | :---: | :---: | :---: |
| ''0''| ''0''| ''0''| 0x38| 65 - 72|
| ''1''| ''0''| ''0''| 0x39| 73 - 80|
| ''0''| ''1''| ''0''| 0x3A| 81 - 88|
| ''1''| ''1''| ''0''| 0x3B| 89 - 96|
| ''0''| ''0''| ''1''| 0x3C| 97 - 104|
| ''1''| ''0''| ''1''| 0x3D| 105 - 112|
| ''0''| ''1''| ''1''| 0x3E| 113 - 120|
| ''1''| ''1''| ''1''| 0x3F| 121 - 128|




### Die internen ESP8266 GPIO Ports

| GPIO | Name | Port |
| :---: | :---: | :---: |
| 0     | D3    | 200   |
| 1     | D10   | 201   |
| 2     | D4    | 202   |
| 3     | D9    | 203   |
| 4     | D2    | 204   |
| 5     | D1    | 205   |
| 12    | D6    | 212   |
| 13    | D7    | 213   |
| 14    | D5    | 214   |
| 15    | D8    | 215   |
| 16    | D0    | 216   |