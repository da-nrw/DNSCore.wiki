The testing chart for release candidates is availabe under:

https://docs.google.com/spreadsheet/ccc?key=0Ash-t_YI6jRrdGhDTUNveGdLSHlwaVRZaDFRVjY4a3c#gid=0


### TESTCASE ME1 - Publikationsmetadatentest 1 - METS/MODS

'''Testpaket'''

* Ein Paket '''BagIt_META1_METS_MODS_2013.tgz''' wird eingespielt.

'''Akzeptanzkriterien'''

Nachdem es im Fedora angekommen ist, müssen die folgenden Daten verifiziert werden:
* Wurden DC-Metadaten (z.B. Titel) generiert? Wenn es nicht funktioniert, sieht man die URN als Titel.
* Sind die Pfade in METS angepasst? File Section -> Pfade mit den ersetzem Dateinamen (data.danrw.....hash.jpg)
* Wurden EDM-Metadaten generiert? Sind diese korrekt, d.h. sind im RDF auf den ersten Blick sinnvolle Felder und Werte erkennbar?
* Ist das Objekt im Suchindex vorhanden? D.h. kann es über elasticsearch gefunden werden?
** Aufruf nach dem Muster http://da-nrw-vm6.hki.uni-koeln.de/search/portal_test/aggregation/_search?q=<id oder urn>

### TESTCASE ME2 - Publikationsmetadatentest 2 - EAD

'''Testpaket'''
* Ein Paket '''BagIt_META2_EAD_2012.tgz''' wird eingespielt. 

'''Akzeptanzkriterien'''

Nachdem es das Paket komplett verarbeitet wurde, müssen die folgenden Daten verifiziert werden:

* Wurden DC-Metadaten (z.B. Titel) generiert? Wenn es nicht funktioniert, sieht man die URN als Titel.
* Sind die Pfade in EAD angepasst? daoloc-Element -> Pfade mit ersetzten Dateinamen (data.danrw.....hash.jpg)
* Wurden EDM-Metadaten generiert? Sind diese korrekt, d.h. sind im RDF auf den ersten Blick sinnvolle Felder und Werte erkennbar?

### TESTCASE ME3 - Publikationsmetadatentest 3 - XMP

'''Testpaket'''

* Ein Paket '''BagIt_META3_XMP_2012.tgz''' wird eingespielt.

'''Akzeptanzkriterien'''

Nachdem es im Fedora angekommen ist, müssen die folgenden Daten verifiziert werden:
* Sind XMP-Metadaten (ein XMP-Datastream) vorhanden? Sind diese korrekt, d.h. sind im RDF auf den ersten Blick sinnvolle Felder und Werte erkennbar?
* Wurden EDM-Metadaten generiert? Sind diese korrekt, d.h. sind im RDF auf den ersten Blick sinnvolle Felder und Werte erkennbar?


### TESTCASE ME4 - Publikationsmetadatentest 4 - LIDO

'''Testpaket'''
* Ein Paket '''BagIt_META4_LIDO_2012.tgz''' wird eingespielt.

'''Akzeptanzkriterien'''

Nachdem es im Fedora angekommen ist, müssen die folgenden Daten verifiziert werden:
* Wurden DC-Metadaten (z.B. Titel) generiert? Wenn es nicht funktioniert, sieht man die URN als Titel.  

### TESTCASE ME5 – Publikationsmetadatentest 5 – XMP

'''Testpaket'''

# Ein Paket '''MultiXMP.tgz''' wird eingespielt.

'''Akzeptanzkriterien'''

Nachdem es im Fedora angekommen ist, müssen die folgenden Daten verifiziert werden:
* Sind XMP-Metadaten (ein XMP-Datastream) vorhanden? Sind diese korrekt, d.h. sind im RDF auf den ersten Blick sinnvolle Felder und Werte erkennbar? Sind Einträge für mehrere Dateien im XMP-Datastream?
* Sind die Pfade in den XMP-Metadaten korrekt? D.h. existieren die Dateien, auf die in rdf:Description/@rdf:about verwiesen wird?
* Wurden EDM-Metadaten generiert? Sind diese korrekt, d.h. sind im RDF auf den ersten Blick sinnvolle Felder und Werte erkennbar?



### TESTCASE ME6 – Publikationsmetadatentest 6 – EAD+METS

'''Testpaket'''

Ein Paket '''BagIt_META6_EAD_METS_2013.tgz''' wird eingespielt.

'''Akzeptanzkriterien'''

Nachdem es im Fedora angekommen ist, müssen die folgenden Daten verifiziert werden:
* Sind EAD-Metadaten vorhanden?
* Sind die Pfade zu den METS-Dateien in den EAD-Metadaten korrekt? D.h. existieren die Dateien, auf die in den daoloc-Elementen verwiesen wird?
* Sind die METS-Dateien auf die in EAD verwiesen wird vorhanden und korrekt? Existieren die Dateien, auf die in den METS-Dateien verwiesen wird?
* Wurden EDM-Metadaten generiert? Sind diese korrekt, d.h. sind im RDF auf den ersten Blick sinnvolle Felder und Werte erkennbar?