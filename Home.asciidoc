# Welcome to the ESP8266_PumpControl wiki!

## Bewässerungssteuerung für ein Hauswasserwerk sowie automatisierter Umschaltung bei leerer Zisterne auf Trinkwasser

Entwicklung ist noch in Arbeit, Alphastatus noch nicht erreicht

## Einstellungen
Nach dem Flaschen der Firmware startet der ESP im AccessPontModus mit dem AccesspointNamen: *xxxx* und dem Passwort: *xxxxx* 
Nach Connect befindet sich der Login Screen unter: http://192.168.4.1 zur Auswahl des WLAN Netzwerkes und des WLAN Schlüssels. Siehe auch Referenz zum WiFiManager (https://github.com/tzapu/WiFiManager)

Nach erfolgreichem Verbinden im WLAN Netzwerk sind folgende Einstellungen möglich:

### PIN Konfiguration
Auf dieser Seite werden alle Einstellung der Pin Hardware Konfiguration eingestellt.

| LfdNr | Pin       | Bsp. Value | Beschreibung                                                              |
| :---: | :---:     | :---:      | :---                                                                      |
| 1     | Pin SDA   | 0          | GPIO des Pin, der für I2C SDA genutzt wird                                |
| 1     | Pin SDA   | 4          | GPIO des Pin, der für I2C SCL genutzt wird                                |

### Sensor Konfiguration
Auf dieser Seite wird der Sensor HC-SR04 korrekt eingestellt und auf den Regenwasserspeicher kalibiert. 

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

### Ventil Konfiguration
Auf dieser Seite werden alle verfügbaren Ventile mit aktiviert/deaktiviert, mit einem MQTT Substring versehen auf welches jedes Ventil individuell regaieren soll sowie die dazugehörige Ventil-Portadresse des PCF8574 eingestellt

### Automatik Konfiguration
Auf dieser Seite können diverse Automatikfunktionen eingestellt werden.

| LfdNr | Aktiv   | Automatik Name             |LangBeschreibung                                          |
| :---: | :---:   | :---                            | :---                                                     |
| 1     | Ja/Nein | 3WegeVentil Trinkwasser Bypass  |Beim Erreichen des Sensor Schwellwertes wird schaltet das 3 WegeVentil um|
| 2     | Ja/Nein | Ventil Trinkwasser Bypass       |Wenn das 3WegeVentil auf Trinkwasserposition steht, wird bei jedem Ventilschaltvorgang dieses Ventil syncron aktiviert. Damit liegt Trinkwasser nur dann auf der Leitung, wenn wirklich ein Bewässerungsventil aktiviert ist, ansonsten ist die Trinkwasserzufuhr drucklos. Das Ventil wird 3sek *vor* dem Schließen des letzten Ventils geschlossen um Drucklosigkeit zu gewährleisten|