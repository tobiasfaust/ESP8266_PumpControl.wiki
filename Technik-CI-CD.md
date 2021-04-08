 # Continious Integration / Continious Deploy - vollautomatisch vom GitCommit auf den ESP                                                                  -                                                                           

 Als Entwickler ist man faul. Die eigentliche Arbeit als Entwicklung an etwas Neuem macht Spass, aber der ganze Kram am Ende die Neuentwicklung breit zu testen und dann auch noch auf seine Devices auszurollen ist öde, langweilig, Ätzend und macht überhaupt keinen Spass.
 Dieses hat mich angetrieben einen vollautomatischen Prozess aufzusetzen. Vom Einchecken der CodeÄnderung, bis hin zum Ausrollen dieser Änderung auf einen oder alle meine ESP's.

 Folgende Schritt werden und müssen im Einzelnen durchgeführt werden: 

1. Einchecken der Code Änderung
1. Aufsetzen einer temporären Entwicklungsumgebung                                                                                               Installation der Board Cores                                                                                                                           Installation aller notwendigen Libraries                                                                                                              Kompilieren des Binaries, der uploadbaren Firmware für den ESP
1. Erstellen des JSON Abschnitts für diese Firmware
1. Hochladen des Binaries und der JSON Datei in meine AWS S3 Cloud
1. Generierung des kompletten releases.json files inclusive der neuen JSON Datei


Falls es sich um eine PreLive oder sogar um eine Produktive Stable Version handelt kommen noch folgende Schritte hinzu:
 1. Erstellen eines neuen Releases (Prelive oder Prod)
 1. Generierung der Releasebeschreibung aus dem Changelog
 1. Hinzufügen des Binaries zum Release
 1. Generierung eines library Packages und Hinzufügen zum Release
 1. Generierung des Quellcode Packages und Hinzufügen zum Release

 Um diese einzelnen Schritte automatisch auszuführen wurde der folgende Prozess eingeführt:
 
 Das Ganze funktioniert mit dem folgenden Branching Model. Es gibt es 3 Branches:
 * master Branch als Produktivbranch
 * prelive Branch
 * development Branch
 
Entwickelt wird ausschliesslich im "development" Branch. Der master und prelive Branch sind für normale commits/Push über Branch permissions gesperrt. 
Diese können nur über PullRequests verändert werden.
 
Sobald ein Git Push in einem Branch eintrifft, wird über die Github Actions der Workflow "BuildAndDeploy" angeworfen. 
Dieser ist die Klammer über alles und vereint die oben zusammengestellten Schritte. 
Das Script dazu befindet sich im git Ordner "[.github/workflows/BuildAndDeploy.yml](https://github.com/tobiasfaust/ESP8266_PumpControl/blob/master/.github/workflows/BuildAndDeploy.yml)".

Nachdem der Workflow die gesamte Entwicklungsumgebung aufgesetzt und den Code kompiliert und das Binary erstellt hat,
kümmert sich das im selben Ordner befindliche Script 
"[generateJSON.sh](https://github.com/tobiasfaust/ESP8266_PumpControl/blob/master/.github/workflows/generateJSON.sh)" 
um die Generierung des JSON Teils für dieses Binary. 
Anschliessend werden beide Dateien (Binary und JSON File) in die AWS S3 Cloud hochgeladen. 
Dafür muss zuvor in AWS IAM ein neuer User erstellt werden der die unten beschriebene Rolle "aws_s3_policy.json" zugewiesen wird