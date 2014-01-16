Liebe Administratoren, liebe Betreiber,

wir befinden uns gerade auf der Zielgerade des vorerst letzten Release (0.4.0) des Vorprojektes bis Ende April.
Diese Version wird von uns bis Ende April betreut und gegebenenfalls mit Patches ergänzt.

Die neue Version beinhaltet folgende Features:

* Neue Anlieferungsschnittstellen:

> * Die bisherige Lösung "DAVis" zur Ablieferung von Paketen "per Hand" per Webbrowser (wenn User direkt ohne technisch automatisierte Batchprozesse abliefern wollen) wird ersetzt durch eine Lösung, die auf der von uns entwickelten "DA-WEB" aufsetzt. Wir empfehlen den Einsatz dieser Alternative zu DAVis für die händische Einlieferung über den Webbrowser. 

> * Zudem existiert nun ab sofort auch eine verbesserte Variante zur automatisierten Abgabe größerer Liefermengen.

* Containerformate

> * Die Liste der von uns akzeptierten Eingangscontainerformate wird erweitert auf [tgz,tar,zip].

* Zeitgesteuertes Audit

> * Die Umsetzung der Audit-Funktionalität steht nun in einer für die Administratoren ausführ- und konfigurierbaren Lösung bereit, die das Prüfen von in der Größe selbst zu bestimmenden (Teil-Collections) möglich macht. Durch die Fragmentierungsmöglichkeit und Beschränkung der Menge der zu prüfenden Objekte können geeignete Zeitfenster für Audits "reserviert" werden.

* Metadaten

> * Formatkonversionsevents sind nun auf der Granularität einzelner Dateiobjekte in der "premis.xml" hinterlegt.

> * Metadatenextraktion mit JHOVE. Die "premis.xml" wird durch zusätzliche Metadaten aus dem JHOVE-Erkennungsprozess angereichert.

* ContentBroker Steuerung

> * Der interne Zustand des ContentBroker kann nun mit "cbTalk.jar" gesteuert werden. Der ContentBroker kann so gestoppt (und wieder gestartet) werden, ohne bereits laufende CB-Prozesse unnötig zu stören (z.B. nützlich für Graceful Shutdown oder Debugging).

* Fixed:

> * Open-File Handles Bug. Wurde verursacht bei Prozessaufrufen externer Plugins wie ImageMagick sowie durch Eigenheiten des verwendeten Logging-Frameworks mit dem Resultat nicht geschlossener File-Handles

## Installationsanweisungen

### iRODS patchen

> # iRODS Backup
> # iRODS stoppen. (irodsctl stop)
> # iRODS-Patches einspielen (3 Stück) gem. den Anleitungen unter:
https://www.irods.org/index.php/iRODS_3.2_Patch_2
(Patch 2,3 sind noch nicht erforderlich, da TDS und GSI noch nicht im Einsatz)
(Hinweis: auf Solaris gpatch) 'patch -p1 < YourFileName', bzw. Dateien austauschen 
> # iRODS neu bauen (make)
> # iRODS Server Rules und Client Rules installieren: https://da-nrw.hki.uni-koeln.de/appliance/danrw-iRODS-0.4.0.tar im Verzeichnis iRODS auspacken.
># Prüfung, ob danrw.re im Verzeichnis server/config/reConfigs überschrieben wurde.    
> # iRODS starten. (irodsctl start)
> # iRODS testen. (ils)
> # Wenn Sie WebDAV oder interne Abgabemechanismen verwenden, können Sie DAVis zurückbauen. Bitte dann DAVis nicht mehr automatisch bei Systemstart starten lassen. Server /etc/init.d/davis stop ! Bitte noch nicht löschen.


### Interne Anlieferungsschnittstelle des ContentBrokers aufsetzen

Die DA-NRW Software Suite 0.4.0.0 kommt mit einem neuen Eingangsprotokoll, auf die die konkreten Anlieferungsschnittstellen wie SSH/WEBDAV-Shares mit und ohne DAWEB aufsetzen. 
Zunächst kann hier zum Testen ein beliebiger Ordner ausgewählt werden. In der produktiven Lösung, die die Installationsschritte unter *Erweiterte Installation* erfordert, sollte der Ordner auf dem Datenträger, auf welchem die Daten tatsächlich eingehen (Eingangscache), liegen.

Es kann also beispielsweise ein Verzeichnis nach dem Muster /data/staging/ angelegt werden. 
Für jeden auf dem Knoten betreuten Contractor wird nun ein weiteres Unterverzeichnis angelegt:
<pre>
/data/staging/
/data/staging/<contractor_name>       <- Ein Institutionsname
/data/staging/<contractor_name>       <- Ein anderer Institutionsname
</pre>
Das Protokoll funktioniert so, dass Dateien in die entsprechenden Ordner hineingemoved (! NICHT COPIED ! ) werden. Im Falle der DA-WEB gestützten Lösung funktioniert dies automatisch. Der Pfad zu der Staging Area muss später in die ContentBroker-Konfigurationsdatei (siehe unten) eingetragen werden.

*Achtung:* Der Konvention halber sollten die verwendeten <contractor_name> den innerhalb des DA-NRW festgelegten Kontraktornamen entsprechen. Für jede Institution sollte ein eindeutiger Name bestehen. Über einen entsprechend benamten Unterordner unterhalb der Staging Area werden die Pakete den jeweiligen Contractoren vom ContentBroker zugeordnet. Gerade bei automatisierten Skripten zum Ingest (wenn die DA-WEB Lösung umgangen wird) ist darauf zu achten, dass die Pakete des jeweiligen Kontraktors im richtigen Stage-Ordner landen, um die richtige Kontraktorzuordnung zu gewährleisten.

### ContentBroker updaten
> # ContentBroker stoppen mit ./ContentBroker_stop.sh
> # Backup mindestens des conf-Verzeichnisses unterhalb des ContentBrokers vornehmen.
> # Die ContentBroker Appliance von https://da-nrw.hki.uni-koeln.de/appliance/appliance-v0.4.0.0-Echtz.tar.gz herunterladen.
> # Entpacken im ContentBroker-Verzeichnis.
> # Die Appliance enthält die Dateien ContentBroker.jar, cbTalk.jar, conf/beans.xml, conf/logback.xml sowie den Ordner jhove. Vorhandene Dateien sollen beim Entpacken durch deren neuere Versionen ersetzt werden!
> # Anpassungen in der config.properties vornehmen. Achtung, bitte abschließende / bei einigen Einträgen beachten und imitieren.

<pre>
 cb.serverSocketNumber=4455                                        <- Nur zur internen Kommunikation auf dem Server selbst verwendeter Port

 cb.outgoingDirectoryPathPrefix= <- Pfad zum Ausgangsordner Webdav, wenn WebDAV auf dem Server verwendet werden soll>
 cb.node_admin_email=<- Email des Knotenadministrators->
 cb.forkAreaRootPath=<- auf der iRODS-Resource->
 cb.stagingAreaRootPath=<- Siehe auch: Einrichten der Staging-Area>

 jhove.configFile=jhove/conf/jhove.conf                            <- Hier keine manuelle Anpassung nötig
 jhove.tempFolder=jhove                                            <- Hier keine manuelle Anpassung nötig
</pre>

### Funktionstest und Troubleshooting

> * *Funktionstest*
>> ContentBroker starten mit ./ContentBroker_start.sh
>> Logs auswerten unter <content_broker_home>/log/contentbroker.log

> * *Troubleshooting:* 
>> Eventuell kann es Probleme mit den Konfigurationsdateien wegen XSD-Schemavalidierungen geben, die auf Resourcen außerhalb (www) verweisen. In diesem Falle müssen die Referenzen auf diese Schemata auf lokale Referenzen umgebogen werden. Hierzu müssten zunächst einmal die Header der nun überschriebenen conf/logback.xml sowie conf/beans.xml mit den gebackuppten Versionen verglichen und dann eventuell angepasst werden.

## Erweiterte Installation - Die neue Anlieferungsschnittstelle

Die folgende installation ist vom vorherigen Teil als getrennt zu betrachten. Sie kann theoretisch in einem zweiten Schritt erfolgen, solange Sie DAVis verfügbar halten. 

Die Anlieferungsschnittstelle wurde dahingehend erweitert und umgebaut, damit die Übergabe ans DA-NRW am jeweiligen Knoten noch einfacher möglich ist. Dies erfordert, dass der zuständige Knotenadministrator auf der Maschine für die jeweiligen Kontraktoren Shares einrichtet, die es diesen ermöglichen, Dateien auf seinen Knoten zu überspielen (z.b. via SSH/SCP). Die Zugriffsberechtigungen (Ordnerberechtigungen, User-Logins) und die Struktur bzw. die Wahl der Ressourcen (Partitionen auf lokalen HDDs oder Massenspeichern) obliegen dabei den Administratoren und damit den Richtlinien und Gepflogenheiten des jeweiligen Hauses.
Prinzipiell sollte jeder Kontraktor seinen eigenen Share bekommen, damit die von ihm eingelieferten Pakete hinterher nahtlos in den entsprechenden Kontraktor-Ordner unterhalb der StagingArea (des ContentBrokers "interne" Schnittstelle) überführt werden können. Auf dem RRZK-Knoten haben wir einen WebDAV-Share eingerichtet. Installationsanweisungen hierfür finden sich weiter unten.


### Share aufsetzen, hier WebDAV

* Vorbedingungen
mod_dav
mod_rewrite muss im Apache Server vorhanden sein.
* Die WebDAV Konfiguration nennen wir auf Anfrage. 
* Das Rewriting muss funktionieren, ferner wird die Authentifizierung vom Knoten übernommen. Die Ordnerstruktur muss wie folgt 
sein:
>/<webdavfolder>/<danrw_contractor_name>/incoming
>/<webdavfolder>/<danrw_contractor_name>/outgoing
* Nach Login sieht der Contractor zwingend nur dessen Ordner. Die Ordner müssen ggfs. pro Contractor angelegt werden.  
* Die Berechtigungen für den CB User auf outgoing muss mindestens "schreibend" sein.
* Die Berechtigungen auf den staging Ordner für den User des Tomcat muss mindestens "schreibend" erlauben.
* Der Tomcat-User muss auf beiden Ordnern lesen dürfen. 

* Damit das Retrieval über unsere Oberfläche funktioniert, muss in der CB Konfigdatei (s.o.) der Parameter  cb.outgoingDirectoryPathPrefix=/danrw/www/default/webdav gesetzt sein. 
Tomcat und Webdavserver müssen sich auf der gleichen Maschine befinden, wenn dieser Dienst benutzt werden soll.

### Tomcat aufsetzen und DA-NRW Oberfläche "DA-WEB3" deployen

* Installation eines Tomcat-Servers und entsprechende Portkonfigurationen. Achtung: Davis könnte noch den Port 8080 und 8009 (AJP) belegt haben.  
* Installation der DA-WEB3: https://da-nrw.hki.uni-koeln.de/appliance/daweb3.war 
* DAWEB3 verwendet dynamische Konfigurationseinstellungen, indem zwingend einige Parameter angegeben werden müssen. Die Datei selbst muss den Namen daweb3_properties.groovy haben und im CLASSPATH des tomcat Servers liegen. Komfortabel zu erreichen, indem die Datei nach Deployment in den Ordner /WEB-INF/classes der Applikation kopiert wird.   
<pre>
environments {
    production {
                de.uzk.da.hki.iRodsServer = "<Knoten>"
                de.uzk.da.hki.iRodsServerRessource = "<Knotenressource>"
                de.uzk.da.hki.incomingfolderprefix = "<Pfad zum WebDAV Wurzelverzeichnis ohne Contractor und incoming>"
                de.uzk.da.hki.outgoingfolderprefix = "<Pfad zum WebDAV Wurzelverzeichnis ohne Contractor ohne outgoing>"
                de.uzk.da.hki.stagingfolder= "<Stage folder>"
                de.uzk.da.hki.webdav = "<http WEB URL des WebDAVServers>"
                de.uzk.da.hki.webdavserver = "<Servername des WebDAVServers>"
    }
}
</pre>

* Damit der Port 8080 nicht nach außen freigegeben werden muss, kann ein ProxyPass auf den AJP Port konfiguriert werden. (Analog zu DAVis, siehe dort)
* Sollte die Applikation nicht starten oder der Login nicht möglich sein, ist wahrscheinlich die Konfigurationsdatei nicht im WEB-INF Verzeichnis.