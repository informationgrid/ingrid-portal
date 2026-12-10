# Changelog

## 8.5.3 (10.12.2026)

### Features

* Editor: Schlagwort IZG-relevant als Merkmal anlegen (#9364)

## 8.5.2 (12.11.2026)


### Bugfixes

* unvollständige Katalogsicht (#9667)
    
## 8.5.1 (21.10.2026)

### Features

* ingrid-with-opendata- Darstellung der Ressource im Portal (#9232)

### Bugfixes

* Portal nicht aufrufbar, nach Löschen der Ingrid API (#9577)
* Verbesserung der Sicherheit im InGrid Portal (#9345)
    
## 8.5.0 (09.10.2026)

### Features

* Case-sensitivity für Aufruf mit oac entfernen (#9505)
* Erstellung von RPM Paketen für RHEL 10 für InGrid Komponenten (#9371)
* ingrid-with-opendata- Platzierung des Feldes "Webseite" (#9247)
* ingrid-with-opendata- Darstellung der Ressource im Portal (#9232)
* ingrid-with-opendata - Anzeige Informationen zum Metadatensatz (#9230)
* ingrid-with-opendata - Telefonnummer wird nicht im Portal angezeigt (#9228)
* Austausch des Messdatenclient auf dev.informationgrid.eu (#9160)
* Portal: Suchergebnis- und Detail-Anzeige - Kachel-MD mit "Kachel" labeln (#9070)
* Portal LUBW: Sachattribute mit Übermittlungsstufen 0 und 1 sollen im Portal angezeigt werden. (#9003)
* Mapping und Portal-Anzeige für BWaStr.-Strecken Raumbezüge (#8949)
* Neuer Verfahrensschritt: „Unterrichtung über den Untersuchungsrahmen“ (#8934)
* AdV-MIS: Facette "Produktgruppe" - Wert "INSPIRE Boden" entfernen (#8918)
* Schlagwörter für die Abgabe von MD an die Mobilithek angeben können (#8906)
* Portal-NG: Nacharbeiten  (#8825)
* ISO Erweiterung für BAW-spezifische Felder (#8814)
* Portal-Anpassungen für NLPV (#7339)
* Angaben der Geokoordinaten vereinheitlichen (#7223)
* ZEITERFASSUNG - InGrid Installation Niedersachsen (NUMIS) (#3)
* ZEITERFASSUNG VKoopUIS (#2)

### Bugfixes

* Mögliche Sicherheitslücke beim ZIP-Download (#9576)
* UVP: Fehler beim Download von erstellten ZIPs in der Detaildarstellung (#9569)
* Darstellungsdefizite von "Messdaten" im Portal (#9557)
* SSRF Lücke im Portal (#9549)
* OpenData "Datensatz" erscheint nicht in der Übersicht, wenn ich nach Open Data filtere (#9462)
* Portal gibt ZIP-Datei mit veralteten Dateien zurück (#9412)
* Geodatensatz: Verweis zu Dienst wird nicht in das Portal übertragen (#9341)
* AdV-MIS: Portal: Verhalten der Filterung "Art der Ressource" fehlerhaft (#9283)
* RDF-Dateien werden im Zip-Download zu bin-Dateien (#9280)
* Falsche Verknüpfung der Kategorien auf der Startseite (#9136)
* Begrenzung der Größe aller erstellten ZIP Dateien (#8929)
    
## 8.4.0 (06.07.2026)

### Features

* Portal: Kennzeichnung OpenData-Datensätze mit "offenes Schloss" Symbol (#9219)
* OpenData-Facetten im Portal (TEST) einblenden (#9024)
* Link in Hilfetext aktualisieren (#8898)
* Portal: auf Schlagwort klicken führt zu Suche mit diesem Begriff (#8887)
* Umstellung Portal auf neue Portal-Technologie (#8023)
* Portal-Anpassungen für NLPV (#7339)
* "Ansprechpartner Metadaten" - Text in Editor und Portal vereinheitlichen (#6707)
* Überarbeitung der Literatur-Objektklasse im BAW-Profil (#6679)
* Export des aktuellen Datenbestandes aus dem Metadatenkatalog Sachsen-Anhalt (Livesystem) in des Testsystem  (#6673)
* Detailimport aus beliebiger Website (#6668)
* Offene Punkte der Startseite für Weiterentwicklung und Abnahme (#6663)
* Barrierefreiheit Portal verbessern (#6280)

### Bugfixes

* Portal beachtet Umbrüche in der Beschreibung nicht (#9221)
* Portal: Icon für "Datensätze" ändern (#9180)
* AdV-MIS: Portal: Klick im Navigationspanel (Detailanzeige) führt auf falsche Seiten-Ansicht (#9124)
* Portal: AdV-MIS und evtl. BKG-MIS: Kontaktformular - in versendeter Mail fehlt eine Angabe (#9092)
* Anfragen über das Kontaktformular ergeben eine Fehlermeldung und erreichen uns nicht (#9076)
* Portal-Administration ermöglichen (#9015)
* METAVER Startet nicht (#8927)
* rsync hängt sich bei Portal-Container Startup auf (#8919)
* AdV-MIS: PROD und TEST: bei Wahl einer Kachel auf Startseite > Filterung fehlt tlw. (#8911)
* Portal AdV-MIS und BKG-MIS: Kontaktformular - Layout der Zusammenfassung (#8844)
* URL zum Einloggen korrigieren auf DEMO-System (#6676)
* GET/random liefert immer das gleiche Objekt (#6670)
* PROD: Fotofreigabe in directus nicht verfügbar (#6665)
* Löschen unfertiger Indizes beim Starten (#6661)
* Fehler bei ISO-Schema-Validierung mit GDI Testsuite (#6660)
    
## 8.2.0 (12.01.2026)

### Features

* Portal-NG: Nacharbeiten zum Ticket #7670 (#8605)
* Inhalte der englischen Portalseiten im Repo ablegen (#8586)
* Druckansicht im Portal verschlechtert (#8582)
* Portaldarstellung Zeitbezüge (#8503)
* Portal-NG: Darstellung der Vertikalen Ausdehnung  (#8464)
* Portal-NG: Abnahme (#8327)
* Portal-NG: Weitere Anpassungen und Korrekturen für BKG-MIS (#8326)
* Portal-NG: Weitere Anpassungen und Korrekturen für AdV-MIS (#8325)
* Portal-NG: weitere Anpassungen (#8321)
* UP-SH: Umstellung Portal auf neue Portal-Technologie (#7967)
* Update auf Version 8.1.0 (#7846)
* Umstellung Portal auf neue Portal-Technologie (#7806)
* Portal: BAW-Profile nach GravCMS portieren (#7670)
* Portal: Darstellung von Koordinatenreferenzsystemen und vertikaler Ausdehnung anpassen (#7569)
* Portal-Anpassungen für NLPV (#7339)
* Anzeige von Projektnummer und Projekttitel im Portal (#6713)

### Bugfixes

* Attribute der Geometrie-Kontexten werden im Portal nicht angezeigt.  (#8590)
* Portal-NG, notwendige Korrekturen/Anpassungen (#8551)
* Portal-NG, notwendige Korrekturen/Anpassungen (#8542)
* PORTAL: Fehlende Lokalisierung bei "URL des Zugangs" (#8494)
* PORTAL: Fehler bei der Darstellung von Querverweise in der Detaildarstellung (#8489)
* Portal zeigt englische Codelistenwerte an (#8471)
* Weitere Anpassungen neues Portal, LfU spezifisch (#8384)
* Weitere Anpassungen neues Portal (allgemeingültig) (#8383)
* Download von Dokumenten als ZIP unvollständig (#8351)
* Portal-NG: Korrekturen internes Portal (#8320)
    
## 8.1.3 (02.12.2025)

### Features

* Portal-NG: Darstellung der Vertikalen Ausdehnung  (#8464)
* Umstellung Portal auf neue Portal-Technologie (#7806)
* Portal: BAW-Profile nach GravCMS portieren (#7670)

### Bugfixes

* PORTAL: Fehlende Lokalisierung bei "URL des Zugangs" (#8494)
* PORTAL: Fehler bei der Darstellung von Querverweise in der Detaildarstellung (#8489)
    ## 8.1.2 (19.11.2025)

### Features

* Portal-NG: Abnahme (#8327)
* Portal-NG: Weitere Anpassungen und Korrekturen für AdV-MIS (#8325)
* Portal-NG: weitere Anpassungen (#8321)
* UP-SH: Umstellung Portal auf neue Portal-Technologie (#7967)
* Update auf Version 8.1.0 (#7846)
* Umstellung Portal auf neue Portal-Technologie (#7806)
* Portal: Darstellung von Koordinatenreferenzsystemen und vertikaler Ausdehnung anpassen (#7569)
* Anzeige von Projektnummer und Projekttitel im Portal (#6713)

### Bugfixes

* Portal zeigt englische Codelistenwerte an (#8471)
* Weitere Anpassungen neues Portal (allgemeingültig) (#8383)
* Download von Dokumenten als ZIP unvollständig (#8351)
* Portal-NG: Korrekturen internes Portal (#8320)

## 8.1.0 (10.10.2025)

### Features

* Portal-NG: Abnahme (#8327)
* Portal-NG: Weitere Anpassungen und Korrekturen für AdV-MIS (#8325)
* Portal-NG: weitere Anpassungen (#8321)
* Update Text auf Portal-Startseite für Erkrath (#8229)
* Anpassung Hilfe aufgrund von Änderungen in der Suchergebnisseite mit 7.5.0 (#8228)
* Zeilenumbrüche in der Beschreibung im Portal anzeigen (#8126)
* KRZN: Umstellung Portal auf neue Portal-Technologie (erste Umsetzung) (#8022)
* HMDK: Umstellung Portal auf neue Portal-Technologie (#7971)
* RLP_PortalU: Umstellung Portal auf neue Portal-Technologie (#7968)
* UP-SH: Umstellung Portal auf neue Portal-Technologie (#7967)
* LFU_MIS: Umstellung Portal auf neue Portal-Technologie (#7891)
* Update auf Version 8.1.0 (#7846)
* Umstellung Portal auf neue Portal-Technologie (#7806)
* BASt: Umstellung Portale auf neue Portal-Technologie (Erste Umsetzung) (#7767)
* BB: NSG, LSG - Link zur Verordnung prominent darstellen (#7756)
* Portal: BAW-Profile nach GravCMS portieren (#7670)
* Portal: Darstellung von Koordinatenreferenzsystemen und vertikaler Ausdehnung anpassen (#7569)
* Sortierung der Verweise im Portal: Reihenfolge aus Editor übernehmen (#7194)
* BKG-MIS: Portal: Links auf SocialMedia-Kanäle entfernen (#7013)
* Anzeige von Projektnummer und Projekttitel im Portal (#6713)
* BKG-MIS + AdV-MIS: Umstellung Portal auf Neue Portal Technologie (#6500)

### Bugfixes

* Portal zeigt englische Codelistenwerte an (#8471)
* Weitere Anpassungen neues Portal (allgemeingültig) (#8383)
* Download von Dokumenten als ZIP unvollständig (#8351)
* Portal-NG: Korrekturen internes Portal (#8320)
* Portal-NG: Inkonsistenz bei Aktualität der Daten (#8306)
* Detailansicht zeigt "0"-Werte nicht an (#8303)
* Portal kann nicht alle Anfragen beantworten (#8274)
* Download von gezippten Verfahrensdokumenten schlägt fehl (#8177)
* Sortierung Suchergebnisliste anpassen (#8090)
* Portalsuche: Suchbegriff aus dem Suchschlitz bleibt für folgende Suchen/Filterung erhalten (#7874)

