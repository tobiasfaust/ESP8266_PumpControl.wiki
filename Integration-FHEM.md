Nachdem nun der ESP8266 fröhlich seine Daten ins MQTT schiebt muss nun die Steuerung in FHEM aufgebaut werden.

## Basiskonfiguration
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
attr PumpControl room Bewaesserung
attr PumpControl subscribeReading_raw PumpControl/raw
attr PumpControl subscribeReading_WaterLevel PumpControl/level
attr PumpControl subscribeReading_Threads PumpControl/Threads
attr PumpControl subscribeReading_Ventil1 PumpControl/Ventil1/state
</pre>

## Automatisierung
Zum Zwecke der Automatisierung haben wir bereits einen Bodenfeuchtesensor (BF_Tomaten) in FHEM definiert, der einen prozentualen Wert im Reading moisture liefert. Dies kann zb. ein Bluetooth Xiaomi Plant Sensor, ein Vegetronix Bodenfeuchtesenor o.ä. sein. Weiterhin ist zur Wetterabhängigen Bewässerung ein PROPLANTA Device (Agroweather) definiert.
Die einzelnen Schwellwerte werden über UserReadings eingestellt. Das ermöglicht später auch eine TabletUI Integration.

Das DOIF arbeitet wie folgt:
Sobald der eingestellte Bodenfeuchtewert unterschritten wird (hier: 29%) und der prognostizierte Niederschlag des aktuellen Tages ebenfalls unter dem eingestellten Schwellwert (hier: 3mm) liegt, wird das Bewässerungsventil für 300 sekunden geöffnet.
**Oder** der Bodenfeuchtewert liegt noch weiter darunter (hier: 25%), dann wird unabhängig des erwarteten Niederschlags das Ventil für 300sek geöffnet. Das ist zb. dann relevant wenn NIederschlag erwartet wird, aber es trotzdem nicht regnet ;)

<pre>
defmod DOIF_Bew_Tomaten DOIF ([BF_Tomaten:moisture]<=[$SELF:2-treshold-moisture,99] and [?AgroWeather:fc0_rain]<=[$SELF:2-treshold-rain,99])
  (set PumpControl valve3-on-for-timer [$SELF:0-duration])
DOELSEIF
([BF_Tomaten:moisture]<=[$SELF:1-treshold-moisture,99] )
  (set PumpControl valve3-on-for-timer [$SELF:0-duration])
DOELSE

attr DOIF_Bew_Tomaten disable 0
attr DOIF_Bew_Tomaten do always
attr DOIF_Bew_Tomaten readingList 1-treshold-moisture 2-treshold-moisture 2-treshold-rain 0-duration
attr DOIF_Bew_Tomaten room Bewaesserung
attr DOIF_Bew_Tomaten verbose 3

setstate DOIF_Bew_Tomaten 2018-07-17 16:57:01 0-duration 300
setstate DOIF_Bew_Tomaten 2019-08-31 17:06:16 1-treshold-moisture 25
setstate DOIF_Bew_Tomaten 2019-08-31 17:06:10 2-treshold-moisture 29
setstate DOIF_Bew_Tomaten 2019-07-12 18:54:54 2-treshold-rain 3.0
</pre>

## Präsentation im TabletUI
