## start.sh

Hier finden Sie eine detailliertere Beschreibung der Prozesse von start.sh

Zunächst einige allgemeine Informationen. 

Im weiteren Arbeitsablauf werden die einzelnen Haltestellen und Routen auf den Verbleib in einer übergeordneten Relation mit allen Haltestellen bzw. in einer übergeordneten Relation mit allen Routen überprüft. Deswegen gibt es zwei wichtige OSM-Relationen, die ebenfalls mit heruntergeladen werden. Dies sind:

Haltestellen:  
https://www.openstreetmap.org/relation/10020275

Routen:  
https://www.openstreetmap.org/relation/10002530

So hat man später die Möglichkeit genau zu sehen, was für Routen und Haltestellen (stop_area/stop_area_group) in welchen weiteren Relationen vorhanden sind.

**Polyfile und Geokoordinaten im wget-Befehl**

Nach einigen Datenabrufen mittels Overpass-API wird das Gebiet noch einmal ausgeschnitten. Das wurde deswegen gemacht, um einige lange Routen, die über das Verkehrsgebiet hinausgehen, abzuschneiden und die Datei so etwas zu verkleinern.  
So wird zum Beispiel aus takst_bus.osm nach dem Ausschneiden mit osmconvert takst.osm

Dies habe ich mit Hilfe eines Polyfiles gemacht, welches im Ordner tools/poly zu finden ist. Polyfiles können zum Beispiel mit entsprechendem Plugin mit JOSM erstellt werden.

Bei dem größten Teil sind die Geokoordinaten direkt im wget-Befehl untergebracht. Zum Beispiel bei der Anweisung zum Herunterladen der Zugrouten:

`wget -O ./osmdata/route_train.osm "http://overpass-api.de/api/interpreter?data=(relation(poly:\"56.068972 11.618036 56.218926 12.326655 56.065906 12.628779 55.964577 12.664487 55.824432 12.708432 55.626447 12.895200 55.414986 12.601316 54.822845 12.771604 54.447687 11.997068 54.735723 10.843503 55.125510 11.041257 55.408750 10.972592 55.739483 10.761106 56.044433 11.123654 56.068972 11.618036\")[\"type\"=\"route\"][\"route\"=\"train\"];>;);out meta;"`


