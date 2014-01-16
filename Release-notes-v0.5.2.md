Liebe Administratoren, liebe Betreiber,

das DA-NRW-Entwickler-Team stellt eine neue Version der Software Suite bereit.

Die neue Version beinhaltet folgende Features:

* Verbesserter Workflow. PIPs werden aus Zielfiles der LZA-Konversion gebildet.
* PIPs werden in jedem Fall vor der Auswertung des eigentlichen Contracts generiert und ggfs. verworfen.
* Unabhängiger Workflow zur PIP-Generierung.
* Integration Test des Workflows zur PIP-Generierung hinzugefügt.
* SecondStageScan zur Erkennung der Kompression von Tiff-Bildern.
* DA-WEB: Restartmöglichkeit für alle Fehlerstatus aus der Webmaske.
* DA-WEB: Neugenerierung von PIPs.
* DA-WEB: Direktlink vom Objekt ins Presentation Repository.

Wie angekündigt wird der Ingest ab dieser Version ausschließlich über die interne Ingest-Schnittstelle des ContentBrokers realisiert. Das ältere Verfahren via "iput" ist  nicht mehr erforderlich und wird daher nicht mehr angeboten.

*Aufgrund von Datenbankänderungen kann es bei Weiterverwendung der bisherigen Version 0.5.0 möglicherweise zu Fehlern in der Verarbeitung kommen. Bitte nehmen Sie das Update auf Version 0.5.2 deshalb möglichst zeitnah vor.*


## Installationsanweisungen

### ContentBroker updaten

* Es sollten keine Pakete mehr auf dem Knoten in Verarbeitung befindlich sein. 
* Sauberes (graceful stop) ausführen mit: java -jar cbTalk.jar STOP_FACTORY
* ContentBroker stoppen mit ./ContentBroker_stop.sh
* Backup des ContentBroker-Verzeichnisses vornehmen
* Die ContentBroker-Appliance von https://da-nrw.hki.uni-koeln.de/appliance/appliance-v0.5.2.tar herunterladen (enthält ContentBroker.jar, conf/beans.xml, danrw.re, daweb3.war und daweb3_properties.groovy)
* Entpacken im ContentBroker-Verzeichnis
* Ins Verzeichnis conf wechseln und die config.properties öffnen
* In der neuen Version haben sich Änderungen der config.properties ergeben, die eine Überarbeitung der Datei erfordern. Passen Sie die Datei so an, dass ausschließlich folgende Werte gesetzt sind:

<pre>
fedora.url=[Fedora-Server]
fedora.user=[Fedora-User]
fedora.password=[Fedora-Passwort]

irods.user=[iRODS-User]
irods.password=[iRODS-Passwort]

irods.server=[iRODS-Server]
irods.zone=da-nrw
irods.default_resc=[iRODS-Default-Ressource]
irods.pres_server=[Presentation-Repository-Server]
irods.pres_resc=[Presentation-Repository-Ressource]

cb.min_repls=3
cb.serverSocketNumber=4455
cb.sidecar_extensions=xmp;txt;xml;md5

localNode.admin_email=[Mailadresse des Node-Admins]

localNode.userAreaRootPath=[Pfad zum UserArea-Ordner für Incoming/Outgoing]
localNode.ingestAreaRootPath=[Pfad zum Ingest-Ordner (bisher: Staging)]
localNode.workAreaRootPath=[Pfad zum fork-Ordner]
localNode.dipAreaRootPath=[Pfad zum dip-Ordner]
</pre>

* ContentBroker starten mit ./ContentBroker_start.sh (ein explizites START_FACTORY ist dabei nicht erforderlich, wenn der CB vorher gestoppt wurde )
* log/contentbroker.log nach dem Start auf Fehlermeldungen und StackTraces hin untersuchen

### iRODS updaten

* Wechseln Sie in das Verzeichnis "iRODS/server/config/reConfigs/" und erstellen Sie ein Backup der Datei danrw.re.
* Nach dem Entpacken der appliance-v0.5.2.tar finden Sie im ContentBroker-Verzeichnis eine aktualisierte Version der Datei danrw.re. Diese verschieben Sie bitte nach "iRODS/server/config/reConfigs/".
* Öffnen Sie die Datei zur Bearbeitung und ersetzen Sie in folgenden zwei Zeilen den Abschnitt [XXXXXXXXXX] (inklusive der eckigen Klammern) durch den Ressourcengruppennamen, der Ihnen per Mail genannt wurde:

<pre>
msiWriteRodsLog("Replicate $objPath to LZA: [XXXXXXXXXX]", *out);
msiDataObjRepl($objPath,"backupRescName=[XXXXXXXXXX]++++all=++++verifyChksum=",*status);
</pre>

* Stop ContentBroker (w.o.)
* Stop iRODS
* Start iRODS
* Start ContentBroker
* Test: gibt es eine positive Rückmeldung auf das Kommando "ils"?

### Optional: DA-WEB installieren

* Falls noch nicht geschehen: Installation eines Tomcat-Servers und entsprechende Portkonfigurationen. Achtung: Davis könnte noch den Port 8080 und 8009 (AJP) belegt haben.  
* Damit der Port 8080 nicht nach außen freigegeben werden muss, kann ein ProxyPass auf den AJP Port konfiguriert werden. (Analog zu DAVis, siehe dort)
* Nach dem Entpacken der appliance-v0.5.2.tar finden Sie im ContentBroker-Verzeichnis die Dateien daweb3.war und daweb3_properties.groovy. Verschieben Sie die Datei daweb3.war ins Verzeichnis "tomcat/webapps" und starten Sie Tomcat.
* Warten Sie, bis Tomcat vollständig gestartet ist und sich im Ordner "webapps" das Verzeichnis "daweb3" befindet; stoppen Sie Tomcat anschließend wieder.
* Öffnen Sie die Datei daweb3_properties.groovy im ContentBroker-Verzeichnis und nehmen Sie die entsprechenden Einstellungen vor (analog zu den Werten in der config.properties des ContentBrokers):

<pre>

environments {
    production {
                irods.server = "[Knoten]"
                irods.default_resc  = "[Cache-Knotenressource]"
                irods.zone = "[zone : da-nrw]"
                localNode.userAreaRootPath = "[Pfad zum WebDAV-Wurzelverzeichnis (ohne Contractor und incoming)]"
                localNode.ingestAreaRootPath = "[Pfad zum Ingest-Ordner (bisher: Staging)]"
                transferNode.downloadLinkPrefix = "[http WEB URL des WebDAV oder HTTP-Servers]"
                fedora.urlPrefix = "[angegebenen Standard übernehmen]"
    }
}
</pre>

* Verschieben Sie die Datei in den Ordner "tomcat/webapps/daweb3/WEB-INF/classes".
* Starten Sie Tomcat erneut.
* Sollte die Applikation nicht starten oder der Login nicht möglich sein, befindet sich wahrscheinlich die Konfigurationsdatei nicht im "WEB-INF"-Verzeichnis.