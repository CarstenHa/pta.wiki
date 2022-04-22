## Workflow

Hat man erst einmal alle Routen in einer real_bus_stops.cfg aufgenommen und hat seine Konfiguration abgeschlossen, kann man mit wenigen Schritten die Auswertung aktualisieren.
Als Beispiel dient die Erstellung der Seiten aus dem Repository:

<https://github.com/CarstenHa/ptaweb.dk.east.bus>

**1. Workflow einer kompletten Auswertung**

Für eine komplette Auswertung sind folgende Schritte nötig:

1. Überprüfung der GTFS-Daten in real_bus_stops.cfg (Depot):  
`cd rcompare`  
`./rcompare.sh -dg [depotnr]`

2. Eventuell müssen noch einige Routen 'von Hand' angepasst werden. In der Regel werden aber ca. 95% der Routen automatisch aktualisiert.  
Jetzt ist auch der Zeitpunkt, wo man Routen ggf. aus der real_bus_stops.cfg entfernen und in die Datei invalidroutes.cfg eintragen kann. Noch nicht erfasste oder ungülige Routen kann man sich mit folgendem Befehl anzeigen lassen:  
`./rcompare.sh -l [depotnr]`

3. Erstellung der GTFS-HTML-Seiten:  
`./rcompare.sh -da -m no [depotnr]`  
Die Depots kann man sich übrigens auflisten lassen mit:  
`cd ..`  
`./start.sh -L`

4. Auswertung der OSM-Daten:  
`./start.sh -a`

**2. Komplettieren von neuen Routen**  

Am Ende der Erstellung mit `./start.sh -a` wird angezeigt, ob neue Routen seit der letzten Auswertung in den OSM-Rohdaten gefunden wurden.  
Damit man nicht erneut eine komplette Auswertung vornehmen muss, kann man den Vorgang etwas abkürzen.

1. Zunächst müssen die neuen Routen 'von Hand' in die entsprechende real_bus_stops.cfg (im Depot!) eingetragen werden.

2. Erstellung der entsprechenden GTFS_HTML-Seiten mit (aus dem Ordner rcompare):  
`./rcompare.sh -s all [depotnr]`

3. Erstellung der OSM-Seiten und Änderung der Seite ./htmlfiles/osmroutes.html:  
`./pt_analysis2html.sh -s [RelationID]`

**3. Route aus pta löschen**

Möchte man eine einzelne Route aus pta löschen, ohne eine komplette Auswertung vornehmen zu müssen, sind folgende Schritte nötig:

1. OSM-Route löschen mit:  
`./pt_analysis2html.sh -d [RelationID]`  
Löscht alle relevanten Tabellen und Dateien die mit dieser Relation in Verbindung stehen. Statistiken usw. werden automatisch aktualisiert.

2. GTFS-Dateien löschen und .cfg-Dateien aktualisieren:  
`cd rcompare && ./rdelete.sh`  
Löscht alle relevanten Tabellenzeilen und Dateien die mit der abgefragten Relation oder ShapeID in Verbindung stehen. Anschließend werden die config-Dateien aktualisiert.

**4. Hilfe**

Eine etwas ausführlichere Hilfe findet man in den entsprechenden Dateien:

`./start.sh -h`  
`./pt_analysis2html.sh -h`  

Im Ordner rcompare:  
`./rcompare.sh -h`

