Eine "Relation" hat einen ganz einfachen Zweck: 

_Schalte ein angeschlossenes Ventil an/aus wenn ein anderes Ventil an/aus geschaltet wurde._ 

Dabei kann das "andere" Ventil ein lokal am ESP abgeschlossenes Ventil oder aber ganz woanders an einem anderen ESP lokalisiert sein. EIn Beipiel dafür sowie zur besseren Vorstellung kann das Beispiel der [Ringleitung](Beispiel-Ringleitung) herangezogen werden. Die Kommunikation der entferneten Ventile erfolgt dabei über den MQTT Broker.

Dadurch sind vielfältige Anwendungen denkbar. Z.b. kann ein Hauptwasser-Absperrventil realisiert werden. Wenn eines der Ventile im Garten bewässern soll reagiert das Absperrventil und gibt die Leitung frei. Damit ist gewährleistet das die Wasserleitung nicht ständig unter Wasserdruck steht. Hat man mehrere Bewässerungsleitungen verlegt so kann man entsprechend auch mehrere Absperrventile einbauen.
Es ist auch denkbar solch ein HauptwasserAbsperrventil vor dem TrinkwasserBypass einzubauen sodass der Zufluss nur dann unter Druck steht, wenn wirklich der Regenspeicher leer und der Bypass aktiv ist.

[[images/examples/simple/page_relations.jpg]]

In dem Screenshot Beispiel bedeutet das:

**Schalte das _Ventil1_ sobald über das MQTT Topic "_testhost/TestVirtualValve1_" eine on-for-timer Nachricht eintrifft.**

`testhost/TestVirtualValve1/on-for-timer 60`
