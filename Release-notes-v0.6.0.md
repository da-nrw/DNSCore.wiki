# Neues Release (060) der DA-NRW Software Suite (DNS)

Liebe Administratoren, liebe Betreiber, liebe Interessierte,

wir sind stolz, Ihnen die neue Version der DNS (DA-NRW Software Suite) zur Verfügung stellen zu können. Sowohl die Menge als auch die Qualität der Änderungen haben uns dazu bewogen, die Versionsnummer von 0.5.2 auf 0.6.0 anzuheben.

Diese Releasedokumentation versteht sich als Updateanweisung einer vorhandenen 0.5.2er Version der DNS. Eine komplette Neu- oder Erstinstallation beschreibt dieses Dokument hingegen nicht. Wir haben dazu die technische Dokumentation überarbeitet.

Einige neue Konversionsroutinen sind im Zuge des Updates hinzugekommen. 
Neuer Converter für Videoformate in der Präsentation ist das Tool: "HandBrakeCLI":http://handbrake.fr/downloads2.php
Außerdem ist Ghostscript in der Version 9.07. nun erforderlich. 

Eine Portöffnung ist ebenso erforderlich: Öffnen Sie für den Präsentationsknoten die Ports 1247 und 20.000-20.199 TCP/UDP. 

Eine Doku der Policies zur Conversion entnehmen Sie bitte "dem Eintrag im HBZ-Wiki":https://wiki1.hbz-nrw.de/display/DAN/Inhaltsformate
Die entsprechenden Policies für die Präsentationskonversionen finden Sie unter "hier":https://wiki1.hbz-nrw.de/pages/viewpage.action?pageId=10453498


Im folgenden finden Sie, neben den Installationsanweisungen, eine Übersicht der neuen Features. Wir hoffen, dass die Verbesserungen und Funktionalitäten der neuen Version Anklang finden und freuen uns über Feedback. Für Verbesserungsvorschläge können Sie sich jederzeit an das Entwicklerteam wenden. Für Rückfragen und bei Problemen hinsichtlich der DNS stehen wir Ihnen sehr gerne zur Verfügung.

Ihr DA-NRW-Team

 
### Features SIP-Builder

* Neuer SIP-Builder, der als GUI- und CLI-Variante aufgerufen werden kann
* Anlegen von Lieferungen aus neu erstellten SIPs
* Hinzufügen von Wasserzeichen zu Bilddateien
* Erweiterte PREMIS-Datei mit Datum der SIP-Erstellung und SipBuilder-Version wird angelegt
* Neue GUI mit verbesserter Benutzerführung
* Neue GUI-Features:
** Vereinfachte Einstellung der Seitenzahlbeschränkung bei Textdateien
** Übersicht der gewählten Einstellungen vor der SIP-Erstellung
** Erweiterte Fortschrittsanzeige während der SIP-Erstellung
* Neue CLI-Features:
** Kombination verschiedener Parameter statt festgelegtes Kommando
** Wahl zwischen der Erstellung eines SIPs und mehrerer SIPs
** Angabe der zu verwendenden Rechteeinstellungen wahlweise über eine PREMIS-Datei oder eine SipBuilder-Rechtedatei
** SIP-Erstellung aus Dateilisten
** Ignorieren von Dateien mit bestimmten, vom Benutzer festgelegten Dateiendungen
** Fortschrittsanzeige während der SIP-Erstellung
* Alle aktuellen SIP-Builder-Features bis auf "Startdatum nach Gesetz" sind umgesetzt; die Gesetzesbezeichnung wird vom ContentBroker zur späteren Verwendung in der Datenbank hinterlegt

### Benutzer-Schnittstelle / DA-WEB

* Anpassungen im "Look&Feel": Publish Info, Logo
* Zusammenführung der bisher zwei Benutzertabellen zu einer Tabelle des Datenmodells (Contractor)
* Admin-Rolle eingeführt. Diese kann Neuindizierungen in Elastic Search, sowie eine Neuerstellung der Präsenationsformate anstoßen. 
* "Publiziert" Status, für Objekte die im Presentation Repository zu finden sind. Automatisierter Link auf Pres. Repos.
* Objektdetailansicht und Angabe der enthaltenden (Ursprungsformate) und konvertierten Formate mit Link zu PRONOM
* Neuindizierung über DA-Web (EDM)
* Status zu Objekten für externe Systeme abfragbar (JSON)

### LZA-Geschäftslogik:

* ContentBroker übernimmt Audit. Eigenes Logging pro CB.
* Verbessertes PREMIS Mapping auf natives Objektmodell. Dies ermöglicht in Zukunft, komplexe Objekthistorien abzubilden oder auch fehlerhaft erstellte PREMIS-Daten zu reparieren (Neugenerieren auf Basis der tatsächlichen Objektstruktur).
* Doppelte Klassenhierarchien werden aufgelöst
* Neuer PREMIS-Aufbau. Es findet eine PREMIS-Validierung nach der Erstellung statt.
* Etablierung der PREMIS-Objekthistorie
* Vorgänger- / Nachfolgerbeziehungen zwischen Dateien werden im PREMIS-Datenmodell abgebildet

### Präsentation / Publikation

* Eigener Knoten mit eigenem ContentBroker für Präsentationsspezifische Actions für Fedora. Die übrigen CBs werden dadurch entlastet.
* Direkte Anbindung von Elasticsearch
* Die Beschränkung von Fedora Pfadangaben auf 64-Zeichen wurde umgangen, indem die Zieldateien mit gehashten Dateinamen versehen werden. 
* Generische Pfadanpassungen für durch Konversionen geänderte Primärdatenpfade in Metadaten
* Dateinamensersetzungen in Metadaten (für Archiv und Publikation)
* Neustrukturierung der DIPs und damit Collections in Fedora
* Verbesserte Fedora-Performance (Dauerhafte Speicherung über iRODS-Resource)
* XMP-Verarbeitung (Sidecardateien werden zusammengefasst).
* PDF Selektive Seitenauswahl für Präsentation
* EDM-Konversion
* Videokonversion

### Sonstige Neuerungen

* Technische Dokumentation überarbeitet
* Überarbeitete Testkataloge für Qualitätssicherung und Produktivsetzung
* Die Unterstüzung für das 2. SIP Format (METS-Manifest zur Übertragungssicherung der Dateien) wird auslaufen. In kommenden Versionen werden auf solche Weise gebildete Pakete vom System zurückgewiesen werden.

### Technische Besonderheiten

* Synchronizer - Nachträgliches Synchronisieren der Bestände eines Contractors durch eine Rule möglich.
* Massenweise neue Integrationstests. Dadurch höhere Qualitätssicherung schon in der Erstellung.
* Keine Fallbackroutinen und Audiences mehr
* Neue Anbindung der IngestSchnittstelle zur Vorbereitung des Resource Monitor
* Verbesserter Grid-Connector
* Performance: Auf dem iRODS Knoten wird jetzt kein "iPut" mehr gemacht, sondern nur registriert.
* Umbau der Replication: Trennung CB Business Logic von iRODS Logic, Ziele sind jetzt in danrw.re für jeden Knoten hinterlegbar.
* ConversionStrategies für Publikationsmaterial auf spezialisierte ConversionStrategies umgestellt. Vereinfachung des Policy-Systems

## Installation der DNS (Update auf Basis einer Installation der Version 0.5.2)

* Stoppen Sie den CB und den iRODS Server an Ihrem Knoten.
* Nutzen Sie zum Herunterfahren des CB den Befehl: java -jar cbTalk.jar STOP_FACTORY , bevor Sie das eigentliche Stop-Skript ausführen.  
* Führen Sie ein Backup der vorhandenen DNS Software aus. Ggfs. können Sie Backupumfänge reduzieren, indem Sie *.log Dateien unterhalb von log/ im Ordner des CB löschen. 
 
* Laden Sie die "Installer-Datei":https://da-nrw.hki.uni-koeln.de/appliance/DNS-0.6.0.tar herunter und entpacken Sie diese im Ordner des Contentbrokers. Die Datei enthält erstmals alle Komponenten der DNS in einem TAR Archiv. Sie enthält die Änderungen am CB, die DA-WEB, den SipBuilder und die iRODS Änderungen:

Eine Liste der enthaltenen Dateien im DNS-0.6.0.tar
<pre>
ContentBroker.jar
conf/beans.xml
conf/premis.xsd
conf/xslt/
conf/xslt/mets/
conf/xslt/mets/mets_to_mets_paths-for-presenter.xsl
conf/xslt/dc/
conf/xslt/dc/tdk_to_dc.xsl
conf/xslt/dc/xmp_to_dc.xsl
conf/xslt/dc/mods3-2_to_dc.xsl
conf/xslt/dc/lido_to_dc.xsl
conf/xslt/dc/mets-mods_to_dc.xsl
conf/xslt/dc/ead_to_dc.xsl
conf/xslt/ore/
conf/xslt/ore/mets_to_ore.xsl
conf/xslt/ead/
conf/xslt/ead/saft_to_ead.xsl
conf/xslt/ead/ead_to_ead_paths-for-presenter.xsl
conf/xslt/edm/
conf/xslt/edm/mets-mods_to_edm.xsl
conf/xslt/edm/lido_to_edm.xsl
conf/xslt/edm/xmp_to_edm.xsl
conf/xslt/edm/ead_to_edm_JSON.xsl
conf/xslt/edm/ead_to_edm_xml.xsl
conf/xslt/edm/ead_to_edm.xsl
daweb3.war
cbTalk.jar
daweb3_properties.groovy
iRODS/danrw.re
rules/
rules/auditReport.r
rules/synchronize.r
scripts/
scripts/createiRODSContractor.sh
SipBuilder.zip
</pre>

* Entpacken Sie diese Datei in Ihrem ContentBroker-Verzeichnis.



### Installationsanweisungen SIP-Builder

* Der SipBuilder ist jederzeit unter "folgender Adresse":http://www.danrw.de/software/SipBuilder.zip herunterladbar, er befindet sich auch in der tar-Datei. 
* Entpacken Sie die Datei SipBuilder.zip und verschieben Sie diesen an den gewünschten Ort zur Ausführung durch den Client. 
Alternativ können Sie auch die SipBuilder.jar zum Bau eines eigenen CLI benutzen. 
* ACHTUNG: Bitte *keine* alten Versionen dieser Software mehr zum Bau von SIP-Paketen verwenden.

### Installations-/Änderungsanweisungen iRODS


* Ändern Sie in der danrw.re folgende Einträge auf Ihre (!) Einstellungen ab:

<pre>
#Returns myNode and myserver
acGetMyNode(*myNode,*myServer) {
*myNode = "<generischer Knotenname, bitte erfragen>";
*myServer = "<Servername des iRODS Servers>"
}

#Returns a string of ReplDestinations given in Resc Group Names
acGetReplDests(*replDests) {
*replDests = "<generischer Knotenname Knoten a, bitte erfragen>,<generischer Knotenname Knoten b, bitte erfragen>,<generischer Knotenname Knoten c, bitte erfragen>";
}


#Action to replicate Objects to resources
acReplicate(*objPath,*rescLoc) {
 delay("<EA>*rescLoc</EA><EF>30s REPEAT UNTIL SUCCESS</EF>") {
                #PLEASE CHANGE IF NECESSARY: we have to repeat the settings for the repls, due to the RE calling us
                *replList = list(<generischer Knotenname Knoten a, bitte erfragen>,<generischer Knotenname Knoten b, bitte erfragen>,<generischer Knotenname Knoten c, bitte erfragen>);

</pre>

* iqdel -a : Falls vorhanden, entfernen Sie alle Rules, die derzeit für Ihre Contractoren eingerichtet sind. 
* Verschieben Sie die Datei nach iRODS/server/config/reConfigs
* Weitere Änderungen in iRODS/
* Löschen nicht mehr benötigter Dateien
* Ordner iRODS/rules löschen
* iRODS/server/bin/conf/msi_database.cfg löschen
* Der Ordner rules verbleibt nun unterhalb von ContentBroker. Er enthält die fakultativen Rules auditReport.r und synchronize.r. Legen Sie ggfs. CronJobs zur Ausführung dieser Rules an. 
* Mit dieser Version werden die ursprünglichen Microservices (bestehend in der Rollout-Version microservices-v0.3.1-Obernepthen.tar.gz) nicht mehr benötigt. Die Datei iRODS/server/bin/conf/msi_database.cfg ist zu löschen. Ab dieser Version endet auch die Unterstützung für "iput". Ferner müssen Sie das Modul "danrw" bei Neuinstallation von iRODS auch nicht mehr einbauen.

### Installations-/Änderungsanweisungen ContentBroker

* Nehmen Sie folgende Änderungen an der config.properties vor
** irods.pres_server -> cb.presServer
** delete irods.pres_resc
** neu: localNode.gridCacheAreaRootPath=(entspricht dem Pfad zur Resource, wo auch die WorkingArea liegt)
** neu: localNode.id= (id des Knoten aus der Datenbank entnehmen)
** neu: localNode.workingResource= (Der iRODS Name der Workingressource)

** neu: uris.cho=http://www.danrw.de/cho
** neu: uris.aggr=http://www.danrw.de/aggregation
** neu: uris.local=info:
** neu: elasticsearch.index=portal
** neu: elasticsearch.hosts=localhost
** neu: elasticsearch.cluster=danrw

* Nehmen Sie folgende Änderungen an der hibernateCentralDB.cfg.xml vor
** entfernen: <mapping class="de.uzk.hki.da.format.FileFormat"/>
** hinzufügen: <mapping class="de.uzk.hki.da.model.Event"/>
** hinzufügen: <mapping class="de.uzk.hki.da.model.DAFile"/>

In conf/logback.xml hinzufügen:
<pre>
<appender name="INTEGRITY" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>TRACE</level>
        </filter>
        <file>log/integrity.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>log/integrity.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d [%thread] %-5level %logger{35} - %msg%n</pattern>
        </encoder>
        </appender>

       <logger name="de.uzk.hki.da.integrity" additivity="false" level="DEBUG">
                <appender-ref ref="INTEGRITY" />
        </logger>

</pre>

### Installation DA-WEB

* Sie können zur Ansicht von Statusmeldungen 
** die DAWEB unter der Knotenadresse des Knotens RRZK erreichen. Sie können sich dazu unter der Contractorkennung auch Ihres Knotens anmelden. 
** alternativ wird ab dieser Version empfohlen, eine eigene Instanz der DAWEB zu hosten. 
** Sie können ab dieser Verion auch die Statusmeldungen per JSON abfragen: 
*** /daweb3/status/index?urn=IhreURN
*** /daweb3/status/index?contractor=IhrContractorName&origName=IhrAblieferungsname

* Falls noch nicht geschehen: Installation eines Tomcat-Servers und entsprechende Portkonfigurationen. Achtung: Davis könnte noch den Port 8080 und 8009 (AJP) belegt haben.  
* Damit der Port 8080 nicht nach außen freigegeben werden muss, kann ein ProxyPass auf den AJP Port konfiguriert werden. (Analog zu DAVis, siehe dort)
* Öffnen Sie die Datei daweb3_properties.groovy im ContentBroker-Verzeichnis und nehmen Sie die entsprechenden Einstellungen vor (analog zu den Werten in der config.properties des ContentBrokers):
* Nach dem Entpacken der DNS-0.5.0.zip finden Sie im ContentBroker-Verzeichnis die Dateien daweb3.war und daweb3_properties.groovy. Verschieben Sie die Datei daweb3.war ins Verzeichnis "tomcat/webapps" und starten Sie Tomcat.
* Warten Sie, bis Tomcat vollständig gestartet ist und sich im Ordner "webapps" das Verzeichnis "daweb3" befindet; stoppen Sie Tomcat anschließend wieder.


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