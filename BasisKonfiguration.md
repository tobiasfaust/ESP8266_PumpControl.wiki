Auf dieser Seite werden alle Grundeinstellungen getätigt. Diese sind für eine Minimalinstalltion zwingend notwendig.

| LfdNr | Einstellung | Bsp. Value | Beschreibung                               |
| :---: | :---:       | :---:      | :---                                       |
| 1     | Gerätename  | PumpControl| Eindeutiger Name dieses Devices. Dieses ist auch gleichzeitig das erste Identitätsmerkmal im MQTT |
| 2     | MQTT Host   | 192.178.1.10 | IP-Adresse des MQTT Servers |
| 3     | MQTT Port   | 1883       | Port Nummer des MQTT Servers |
| 4     | Pin SDA     | 0          | GPIO des Pin, der für I2C SDA genutzt wird |
| 5     | Pin SCL     | 4          | GPIO des Pin, der für I2C SCL genutzt wird |
| 6     | Pin HC-SR04 Trigger | 12 | Pin des ESP auf dem das TriggerSignal für den HC-SR04 liegt |
| 7     | Pin HC-SR04 Echo | 13 | Pin des ESP auf dem das EchoSignal für den HC-SR04 liegt |
| 8     | Adresse OLED1306 | 3C | i2c Adresse des OLED 1306 in hex (ohne 0x), 3C = 0x3C|