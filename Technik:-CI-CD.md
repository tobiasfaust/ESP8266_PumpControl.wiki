# Continious Integration / Continious Deploy - vollautomatisch vom GitCommit auf den ESP

Als Entwickler ist man faul. Die eigentliche Arbeit als Entwicklung estwas Neuem macht Spass, aber der ganze Kram am Ende die Neuentwicklung zu breit zu testen und dann auch noch auf seine Devices auszurollen ist öde, langweilig, ätzend und macht überhaupt keinen Spass.

Diese hat mich angetrieben einen vollautomatischen Prozess aufzusetzen. Vom Einchecken der Codeänderung, bis hin zum Ausrollen dieser Änderung auf reinen oder alle meine ESP´s.

Folgende Schritt werden und müssen im Einzelnen durchgeführt werden:
1. Einchecken der Codeänderung
1. Aufsetzen einer temporären Entwicklungsumgebung
1. Installtion der Board Cores
1. Installtion aller notwendigen Libraries
1. Kompilieren des Binaries, der uploadbaren Firmware für den ESP
1. Erstellen des JSON Abschnitts für diese Firmware
1. Hochladen des Binaries und der JSON Datei in meine AWS S3 Cloud
1. Generierung des kompletten releases.json files inclusive der neuen JSON Datei

Falls es sich um eine PreLive oder sogar um eine Produktive Stable version handelt kommen noch folgende Schritte hinzu:
1. Erstellen eines neuen Releases (Prelive oder Prod)
1. Generierung der Releasebeschreibung aus dem Changelog
1. Hinzufügen des Binaries zum Release
1. Generierung eines library Packages und Hinzufügen zum Release
1. Generierung des Quellcode Packages und Hinzufügen zum Release

Um diese einzelnen Schritte automatisch auszuführen wurde der folgende Prozess eingeführt. Folgendes Diagramm illustriert dies:


Das Ganze funktioniert mit einem Branching Model. Dafür gibt es 3 Branches:
* master Branch als Produktivbranch
* prelive Branch
* development Branch

Entwickelt wird ausschliesslich im "development" Branch. Der maste rund prelive Branch sind für normale commits/Push über Branch permissions gesperrt. Diese können nur über PullRequests verändert werden.

Sobald ein Git Push in einem Branch eintrifft, wird über die Github Actions der Workflow "BuildAndDeploy" angeworfen. Dieser ist die Klammer über alles und vereint die oben zusammengestellten Schritte. Das Script dazu befindet sich im git Ordner ".github/workflows/BuildAndDeploy.yaml".

Nachdem der Workflow die gesamte Entwicklungsumgebung aufgesetzt und den Code kompiliert und das Binary erstellt hat, 
kümmert sich das im selben Ordner befindliche Script "generateJSON.sh" um die Generierung des JSON Teils für dieses Binary. Anschließend werden beide Dateien (Binary und JSON File) in die AWS S3 Cloud hochgeladen.

Falls es sich bei dem Git Push um einen PullRequest in den Branches "master" oder "prelive" handelt, so wird zusätzl am Anfang noch das Release erstellt. 
Weiterhin werden die Libraries gezippt und zusammen mit dem Binary in das Release geladen.

Parallel dazu wird nach dem Eintreffen des Binaries und des JSON Files in der AWS S3 Cloud eine Lambda Funktion angetriggert welches über eine Python Funktion das gemeinsame "releases.json" File neu generiert. Gleichzeitig kümmert sich diese auch noch darum, das pro Stage nur die letzten 4 Binaries gespeichert bleiben bzw alle anderen gelöscht werden.

Der ESP prüft jede Stunde ob im "releases.json" ein neues Release für seine eingestellte Stage aufgetaucht ist. Falls ein Neues Release erkannt wird, so wird dies heruntergeladen, installiert und neu gebootet.

Der aufmerksame Betrachter erkennt das neue Release anschließend auf jeder ESP Webseite im Kopf da sowohl Releasenummer als auch Kompilierungsdatum ausgewiesen ist.