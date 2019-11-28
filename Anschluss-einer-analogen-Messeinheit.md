Die Inspiration zur Verwendung dieses Sensors kam aus dem [FHEM-Forum](https://forum.fhem.de/index.php/topic,93645.0.html) (Dank an Billy) sowie die [dort referenzierte Vorarbeit](http://www.davidhunt.ie/4-20ma-level-sensor-for-kerosene-tank/).

Zur Messung des Füllstandes der Zisterne/Regenwassertonne kann folgender Sensor verwendet werden. 

[[images/levelsensor.jpg]]

Dieser Sensor wird im Tank bis zum Boden versenkt und misst die Füllhöhe anhand des Differenzdrucks. Deshalb ist es wichtig, das das im Kabel des Levelsensors befindliche Luftröhrchen zum Druckausgleich nicht verstopft wird und dementsprechend sorgsam offen bleiben muss.

Die Spezifikationen sehen gut aus, es gibt Versionen von 0-1m bis zu 0-10m Wasserstand. Dieser ist zb. bei [AliExpress](https://de.aliexpress.com/item/32861308733.html) verhältlich. Hier ein Beispiel für einen 0-5m Sensor:

* Range: **0-5m** H2O/50kPa;
* Cable Length: 6 meters
* Measurement Medium: Water, Diesel, Fuel and Acid;
* Power Supply: **9-32VDC**;
* Output Signal: **4-20mA**;
* Accuracy: ±0.5%FS;
* Overload Capacity: Two times full-scale pressure;
* Operating Temperature: -20—120;
* Waterproof Class: IP68;
* Load Resistance: less than(U-10)/0.02Ω;
* Shell Material: 316L stainless steel;
* Explosion-proof Type: Exia II CT6;

Da dieser Sensor das analoge Signal über 4-20mA ausgibt wird ein Konverter benötigt um das Signal in ein 0-3V Signal zu wandeln.
Da kann folgender Konverter verwendet werden. Dieser ist zb. bei [AliExpress](https://www.aliexpress.com/item/Current-To-Voltage-Module-4-20MA-To-0-5V-Linear-Transformation-Transmitter-Module/32279199914.html) erhältlich. Muss man diese 0-5V noch weiter reduzieren, so muss ein weiterer Wiederstand in Reihe verwendet werden. ([Beispiel](https://lazyzero.de/elektronik/esp8266/wemos_d1_mini_a0/start))

[[images/4-20ma_converter.jpg]]

Dieser Konverter  benötigt 24VDC. Das bedeutet das ein BoostKonverter zur Stromversorgung benötigt wird. Da für den ESP8255 bereits 5VDV verfügbar sind, kann folgender BootKonverter verwendet werden (erhältlich bei [AliExpress](https://www.aliexpress.com/item/MT3608-DC-DC-Inverter-Boost-Converter-Voltage-Step-Up-Adjustable-Power-Step-up-Supply-Module-2A/32833505298.html)).

[[images/boostconverter.png]]

Alles zusammen in einem Schaltplan sieht es final folgendermassen aus:

[[images/circuit_Levelsensor.JPG]]
