This page is under construction. When the version is to be released, this text gets attached to the version.

* Konzept der Blocking Actions eingeführt
* Xpath Bugfix
* UserExceptions
* Mehr black-box Akzeptanztests
* DAWeb: Update auf grails 2.2.4
* DAWeb: CBTalk, Steuerung des CB über die Webapp
* CBTalk.sh: das frühere eigenständige Projekt cbTalk wurde aufgelöst, ein neuer Connector wird benutzt, um Kommandos an den laufenden CB zu senden. 
* ActiveMQ wird jetzt zur Kommunikation mit dem CB eingesetzt.
* Retrieval Requests sind jetzt auch mittels Http JSON Request (POST) erstellbar, dadurch können Fachanwendungen automatisiert Retrievalanfragen erzeugen.
* Der Namespace der systemseitig erstellten URN ist jetzt über die config.properties einstellbar.
* Automatischer Rollback bei Fehlern in der ConvertAction und der CreatePremisAction

* cb.urnNameSpace=urn:nbn:de:danrw

# Installation des CB

```
* Das deliverable.tar für diese Version (anhehängt auf dieser Seite) herunterladen.
* Lokal unter /tmp ablegen
* cd /tmp
* tar xf deliverable.tar
* cd installation
* ./install.sh CBInstallDir
```

# Installation der DA-Web



