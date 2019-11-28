Nachdem nun der ESP8266 fröhlich seine Daten ins MQTT schiebt muss nun die Steuerung in FHEM aufgebaut werden.

Es wird davon ausgegangen das in FHEM bereits ein MQTT Server Device definiert ist.
* Mosquitto Server via **MQTT** Modul
* oder ein FHEM eigener MQTT Broker via **MQTT_SERVER** Modul

Gehen wir davon aus das der ESP8266 über die Weboberfläche analog des [Minimalbeispiels](Beispiel-Minimal-Installation) wie folgt konfiguriert wurde:
* Hostname: PumpControl
* 1 Ventil mit dem SubTopic: Ventil1

In FHEM wird daher der ESP8266 wie folgt definiert:
<pre>
defmod PumpControl MQTT_DEVICE
attr PumpControl publishSet_Ventil1-on-for-timer PumpControl/Ventil1/on-for-timer
attr PumpControl stateFormat WaterLevel%
attr PumpControl subscribeReading_raw PumpControl/raw
attr PumpControl subscribeReading_WaterLevel PumpControl/level
attr PumpControl subscribeReading_Threads PumpControl/Threads
attr PumpControl subscribeReading_Ventil1 PumpControl/Ventil1/state
</pre>


