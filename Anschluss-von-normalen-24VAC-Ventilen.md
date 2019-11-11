Um "normale" Bewässerungsventile (24VAC) anzuschließen, können Wemos Relais über die internen GPIOS genutzt werden. Möchte man mehr als 4 Ventile verwenden, können über kaskadierende PCF8574 Controller bis zu 64 Standardventile angeschlossen werden.
Wird mehr als ein Controller verwendet muss beachtet werden, jedem Controller über die OnBoard-Jumper eine eindeutige ID einzustellen.

![PCF8574](https://github.com/tobiasfaust/ESP8266_PumpControl/blob/dev/wiki/pcf8574.jpg)

Mit nur einem Controller und einem entsprechendem 8Kanal RelaisBoard sieht die fertige  Verschaltung wie folgt aus:

![Final Circuit PCF8574](https://github.com/tobiasfaust/ESP8266_PumpControl/blob/dev/wiki/finalCircuit_PCF8574.jpg)