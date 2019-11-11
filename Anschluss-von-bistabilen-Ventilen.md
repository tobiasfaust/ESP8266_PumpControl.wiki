Mit diesem Sketch können sogenannte Bistabile, oder Stromstossventile angesteuert werden. Diese haben den Vorteil extrem Stromsparend zu sein da diese zum Öffnen oder schließen nur einen kurzen Stromstoss benötigen. Der Nachteil ist, daseine komplexere Logik notwendig ist, um zu erkennen ob ein Ventil offen oder geschlossen ist.
Es gibt diverse Ausführen dieser Ventile die verschiedene Spannungen benötigen, zb. 3.6V, 4.5V, 9V, 12V. Die Gardena 9V Ventile benötigen eine spezielle Verschaltung weshalb diese auf einer [eigenen WikiSeite](https://github.com/tobiasfaust/ESP8266_PumpControl/wiki/Anschluss-von-Gardena-9V-Impulsventilen) beschrieben ist. Die folgenden 2 Bilder zeigen ein Mini 3.6V 1/2" Impulsventil (ca 7€) sowie 2 fertig angeschlossene 6-9V Impulsventile (je ca. 10€)

![Mini 3.6V Impulsventil][[images/Mini_Impulsventil.jpg]]

![9V Impulsventile][[images/9V%20ImpulsMagnetventile.jpg]]

Um diese Ventile nun hardwareseitig an den ESP8266 anzuschließen bestehen die folgende 2 Möglichkeiten.

### Einsatz von TB6612FNG Controllern
Dieser Controller kann per i2C Bus angesteuert werden. Bis zu 4 Controller sind parallel möglich. Pro Controller können 2 Ventile versorgt werden.

[[images/TB6612FNG.jpg]]

[[images/finalCircuit_TB6612FNG.png]]

### Einsatz eines H-Bridge für die onBoard GPIOs
Ebenfalls möglich ist die Nutzung einer H-Bridge über die internen GPIOs des ESP. Hierbei sind aber nur 2 Ventile möglich. Dafür aber sehr simpel die diese H-Bridge als einfache AufsteckPlatine erhältlich ist.

[[images/L293D_MotorDriver.jpg]]
