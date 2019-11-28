Auf dieser Seite wird ein optionaler Sensor eingestellt und auf den Regenwasserspeicher kalibiert. 

[[images/examples/simple/page_sensor.jpg]]

Als erstes muss sich für einen von 3 möglichen Sensortypen entschieden werden:

| LfdNr | Name                  | Beschreibung                                         |
| :---: | :---:                 | :---                                                 |
| 1     | kein Sensor           | Es soll kein Sensor verwendet werden |
| 2     | analoger Sensor       | Es soll ein analoger Sensor verwendet werden |
| 3     | HCSR-04 Sensor        | Es soll der Ultraschallsensor HCSR-04 verwendet werden |
| 4     | externer MQTT Sensor  | Die Sensordaten sollen aus einem vorhanden MQTT Topic genutzt werden|

Wird ein analoger Sensor ausgewählt, so müssen nun folgende Daten eingegeben werden:

| LfdNr | Name                  | Bsp. Value | Beschreibung                                         |
| :---: | :---:                 | :---:      | :---                                                 |
| 1     | Messintervall         | 30         | Messintervall in Sekunden |
| 2     | RAW Wert Maximum      | 1004       | Der Raw Wert des Sensor wenn der Regenspeichers voll ist. Kann auf der StatusSeite abgelesen werden.|
| 3     | RAW Wert Minimum      | 34         | Der Raw Wert des Sensor wenn der Regenspeichers leer ist. Kann auf der StatusSeite abgelesen werden.|

Wird der HCSR_04 Sensor verwendet, so müssen folgende zusätzliche Daten angegeben werden:

| LfdNr | Name                  | Bsp. Value | Beschreibung                                         |
| :---: | :---:                 | :---:      | :---                                                 |
| 1     | Messintervall         | 30         | Messintervall in Sekunden |
| 2     | Pin HC-SR04 Trigger   | 12         | Pin des ESP auf dem das TriggerSignal für den HC-SR04 liegt |
| 3     | Pin HC-SR04 Echo      | 13         | Pin des ESP auf dem das EchoSignal für den HC-SR04 liegt |
| 4     | Abstand Sensor max    | 110        | Maximaler Abstand vom Sensor zum Boden des Regenspeichers wenn er leer ist. |
| 5     | Abstand Sensor min    | 5          | Kleinster Abstand vom Sensor zur Wasseroberfläche wenn der Regenspeichers komplett gefüllt ist. Der Sensormuss mindestens 3 cm Abstand zur Wasseroberfläche haben, ansonsten wird die Messung fehlerhaft|

Soll ein externer Sensor verwendet werden, so wird ein MQTT Topic abonniert welches einen Wert in Prozent im Wertebereich 0..100 enthält.  Das Prozentzeichen darf nicht mit enthalten sein.

| LfdNr | Name                  | Bsp. Value | Beschreibung                                         |
| :---: | :---:                 | :---:      | :---                                                 |
| 1     | MQTT Topic des externen Sensors  | 12         | Angabe des vollständigen Topics.|

Zusäzlich kann zum Schluss noch ein optionaler Trinkwasser-Bypass konfiguriert werden. Hierzu ist es notwendig, das dieser bereits in der Ventilkonfiguration fertig konfiguriert ist.

| LfdNr | Aktiv   | Automatik Name                  | Einstellung | LangBeschreibung |
| :---: | :---:   | :---                            | :---:       | :------------------------------------------------------------------------ |
| 1     | - | Sensor Treshold Min             | 1...100   | Schwellwert in %, ab welchem Wasserstand im Regenspeicher das 3WegeVentil auf Trinkwasserumschalten soll, zb. 26| 
| 2     | - | Sensor Treshold Max             | 1...100   | Schwellwert in %, ab welchem Wasserstand im Regenspeicher das 3WegeVentil zurück auf den Regenspeicher umstellen soll, zb. 30| 
| 3     | Ja/Nein | 3WegeVentil Trinkwasser Bypass  | Ventilauswahl | Beim Erreichen der Sensor Schwellwerte schaltet das 3 WegeVentil um |

### allgemeine Hinweise

Die Einstellung der Minimum und Maximum Werte der Sensoren beziehen sich immer auf den RohDatenWert-Wert (RAW-Wert) und werden zur Umrechnung des prozentualen Füllstandes verwendet. Daher sollten diese sorgfältig gemessen und getestet werden. Der aktuelle RAW Wert wird sowohl [per MQTT gesendet](Steuerung-via-MQTT)  als auch auf der Web Statusseite angezeigt.