Liebe Administratoren, liebe Betreiber,

das DA-NRW Entwickler-Team stellt eine neue Version der Software-Suite bereit.

Die neue Version beinhaltet folgende Features:

* Identifizierte Formate werden in die ObjektDB geschrieben
* Unterstützung von Sidecar-Dateien
* Ressourcenbedarf der Derivate begrenzt
* Basale Encryption und Decryption aller Passwörter in Konfigurationsdateien
* ActionCommunicatorService zur Zwischenspeicherung von Daten über Actions hinweg
* Zonenliteral /da-nrw/ in Konfigurationsdatei ausgelagert
* Weitere Überarbeitung des Workflows (z.B. BuildAIPAction, RetrievalPostProcessingAction)
* Verbessertes Logging
* Implementation einer einfachen LoadBalancing-Heuristik innerhalb des ContentBroker
* Unnötige Aufrufe zur Grid-Infrastruktur werden vermieden, um die Robustheit des Workflows zu erhöhen
* Vereinfachte Schnittstelle zwischen iRODS und ContentBroker (Grid Connector)
* Verbesserte Anbindung des ContentBroker an Jhove
* Geringerer Speicherbedarf während der Generierung der premis.xml

## Installationsanweisungen

### ContentBroker updaten

1. ContentBroker stoppen mit ./ContentBroker_stop.sh
1. Backup des ContentBroker-Verzeichnisses vornehmen
1. Die ContentBroker-Appliance von https://da-nrw.hki.uni-koeln.de/appliance/appliance-v0.5.0.tar herunterladen (enthält ContentBroker.jar, conf/beans.xml (angepasste Version auf der Prod verwenden!) und conf/xslt)
1. Entpacken im ContentBroker-Verzeichnis
1. Verschlüsseltes Passwort für die Datenverbindung in conf/hibernateCentralDB.cfg eintragen (wird per Mail verschickt)
1. Verschlüsselte Passwörter für properties irods.password und fedora.password in die conf/properties eintragen 
1. Ins ContentBroker-Unterverzeichnis "jhove" wechseln
1.1. Falls noch nicht existent, das Verzeichnis "temp" mit Lese- und Schreibrechten für User irods anlegen
1.1. Im Skript "jhove" im Unterordner jhove den Pfad JHOVE_HOME auf den absoluten Pfad zum Ordner "jhove" setzen
1.1. Rechte zur Ausführung des Skripts "jhove" für den User irods setzen
1.1. In conf/jhove.conf ein Element <jhoveHome> _absolutePathToJhove_ </jhoveHome> eintragen
1. In der "config.properties" die beiden jhove-Einträge löschen und überprüfen,ob
die folgenden Einträge gesetzt sind:
<pre>
cb.sidecar_extensions=xmp;txt;xml;md5
localNode.forkAreaRootPath=<PYSICAL_PATH_TO_FORK>/fork
localNode.aipAreaRootPath=<PATH_TO AIP FOLDER ON CACHE>/aip
localNode.dipAreaRootPath=<PATH TO DIP FOLDER ON CACHE>/dip
localNode.homeAreaRootPath=<PATH TO HOME ON CACHE>/home
</pre>

### Troubleshooting

1. conf/contentbroker.log nach dem Start auf Fehlermeldungen und StackTraces hin untersuchen
1. Wenn dort nichts auftaucht, ContentBroker manuell starten (java -jar ContentBroker.jar). Gibt es hier Fehlermeldungen / StackTraces?