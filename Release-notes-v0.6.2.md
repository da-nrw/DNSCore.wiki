h1. Neues Release (062) der DA-NRW Software Suite

Liebe Administratoren, liebe Betreiber, liebe Interessierte,

wir stellen die Version 0.6.2 Schalksmühle der DA-NRW Software Suite vor!

Diese Version verbessert die Entwicklungs-, Deployment- und Betriebsinfrastruktur 
der DNS erheblich. Im Bereich der Entwicklung kommt ein neues Bereitstellungssystem zum Einsatz,
welches in Vorbereitung auf die Umstellung zu einem vollständigen "Continously Integration & Delivery"
Verfahren verwendet wird.

In der Betriebsinfrastruktur haben wir uns dem Datenbank Session Management zugewendet, um die Zugriffe 
auf die Object-DB effizienter zu handhaben, insbesondere werden Verbindungsabbrüche durch Firewalls erkannt.

h2. Features


* Zur weiteren Abstraktion vom konkreten Gridsystem (z.Zt. iRODS) wurde eine abstrakte "GridFacade" eingeführt, deren konkrete Instanz über eine 
Konfiguration angegeben werden kann. 
* Als weitere konkrete Implementation dieser GridFacade wurde die FederatedGridFacade eingeführt, die nun auch ein vollständig föderiertes iRODS Grid zum Betrieb der DNS erlaubt. 
* Das Session Management des ContentBroker wurde verbessert, sie Sessions sind nicht mehr kongruent mit der Laufzeit der Actions.
* Das Frontend DA-WEB ist nun frei konfigurierbar. Alle Einstellungen für Betreiber änderbar, damit sind auch Integrationssysteme am Knoten unterstützt. 
* Verschiedene Konfigurationen des ContentBrokers für verschiedene Arten von Knoten (Nodes) sind nun möglich (Pres,Node,Hybrid). Damit sind Spezialisierungen der Knoten möglich.  
* Der ContentBroker wurde auf Mac OS X getestet und ist darunter ebenfalls unter bestimmten Voraussetzungen lauffähig. (GNU Libraries erforderlich). 
* Wie auch die Format-, so wurde auch die Codecerkennung mit einem autom. 
"Health check" versehen, um schon beim Start des CB Schwierigkeiten zu erkennen.
* Neue Deployment-Pipeline, Entwicklungsergebnisse können schneller getestet und ausgerollt werden.
* Pakete werden nun als Delta erkannt, wenn das Paket nach dem Identifier (= dem technischen Namen) des Objekts benannt ist. Die bisherige Erkennungsmethode (Paketname ist mit dem Paketnamen der Erstanlieferung identisch) ist darüber hinaus weiterhin aktiv.
* Datumsangaben in PREMIS-Files, die durch den SIP-Builder generiert wurden, enthalten nun Angaben zur Zeitzone.

Folgende Anleitung berücksichtigt eine Installationsanleitung auf Basis einer Version 0.6.1.

h2. Installation des CB

* Eine Sicherheitskopie des alten ContentBrokers machen
* Den ContentBroker herunterfahren (./ContentBroker_stop.sh)
* ContentBroker herunterladen https://da-nrw.hki.uni-koeln.de/appliance/deliverable.node.0.6.2.tar
* Das tar file in das ContentBroker-Stammverzeichnis kopieren 
* In das ContentBroker-Stammverzeichnis wechseln und tar entpacken
* config.properties anpassen:
** folgende Einträge können nun gelöscht werden
*** fedora.*
*** elasticSeach*
** hinzufügen
*** implementation.distributedConversion=irodsDistributedConversionAdapter
** python.bin=-----Pfad zu Ihrer lokalen Python (>2.7) Version.------ Wenn die global sichtbar ist, kann hier auch einfach nur python angegeben werden
* Ausführen von ./configure.sh
* Neustart des ContentBrokers (./ContentBroker_start.sh)
* Warten auf die Message "ContentBroker is up and running"
* Abrechen mit CTRL-C. Der ContentBroker läuft nun

h2. Installation der DA-Web 

Mit dieser Version der DA-Web können Sie vollständig frei alle Parameter ändern. Bisher war dies in Bezug auf die Object-DB 
nicht möglich. Damit ist die Verwendung der DA-Web in einem eigenen Integrations/Testgrid an Ihrem Knotenstandort möglich. 

* Stop des Tomcat 
* Sichern der alten daweb3.war
* Falls +gewünscht+, kann Tomcat auf Version 7 geändert werden. Die daweb3 ist unter Tomcat6 ebenso lauffähig. 
* Alte Webapp undeploy/löschen, vorher daweb_properties.groovy aus Ordner WEB-INF/classes/ sichern. 
* Neues Warfile herunterladen https://da-nrw.hki.uni-koeln.de/appliance/daweb3-0.6.2.war
* Deploy War. Kopieren Sie die WAR File als daweb3.war ins webapp Verzeichnis des AppServers. 
* Start Tomcat
<pre>
environments {
    production {
	cb.homepath = "/danrw/ContentBroker/"
	daweb3.logo = "DANRW-Logo_small.png"
	
        irods.server = "<wie zuvor>"
        irods.default_resc = "<wie zuvor>"
        irods.zone = "da-nrw"
        localNode.userAreaRootPath = "<wie zuvor>"
        localNode.ingestAreaRootPath = "<wie zuvor>"
        transferNode.downloadLinkPrefix = "<wie zuvor>"
        fedora.urlPrefix = "<wie zuvor>"
        cb.presServer = "<wie zuvor>"
				
		dataSource {
			 pooled = true
			 driverClassName = "org.postgresql.Driver"
			 dialect = org.hibernate.dialect.PostgreSQLDialect
			 dbCreate = "validate"
			 url = "jdbc:postgresql://<weitere Angaben siehe hibernateCentralDB.conf unter ContentBtoker/conf/>"
			 username = "<weitere Angaben siehe hibernateCentralDB.conf unter ContentBtoker/conf/>"
			 password = ""
			 passwordEncryptionCodec = "de.uzk.hki.da.utils.DESCodec"
			 characterEncoding = "UTF-8"
		 }
	}
	
	development {
		
		dataSource {
		}
	}
	test {
		
		dataSource {
		}
		
	}
}
</pre>

* Alle Parameter die identische Bezeichnungen auch in der CB.conf haben, haben natürlich auch die gleichen Werte. 
* Neu ist der Aufbau der Datei mit environments "development" und "test". 
* Neu sind einige Paremeter, sowie die Defintion der DB Verbindung
* Das Datenbank Passwort ist verschüsselt anzugeben. Sie erhalten das Passwort für DNS mit Bekanntgabe des Releases. 
* Eigene Passwörter verschlüsseln Sie mit: 
<pre>
groovy grails-app/utils/de/uzk/hki/da/utils/DESCodec.groovy <PW>
</pre> 
ACHTUNG: die Verschlüsselung ist nicht identisch zu bereits vorliegenden Passwörtern.
* Kopieren Sie diese neue daweb_properties.groovy an den Ort: daweb3/WEB-INF/classes/
* Restart Tomcat
* Versuchen Sie einen Login

h2. Installation des SIP-Builders

* Neue Version des SIP-Builders "hier":http://www.danrw.de/software/SipBuilder.zip herunterladen
* zip-Datei entpacken