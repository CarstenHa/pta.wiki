## start.sh

Hier finden Sie eine detaillierte Beschreibung der Prozesse von start.sh

start.sh kann ohne Argumente ausgeführt werden, dann führen weitere Abfragen durch den weiteren Prozess.
Wenn man die Ausführung dieses Programms zeitlich zum Beispiel mit Cron steuern möchte, kann man die Option -a verwenden. Dann werden alle nötigen OSM-Daten runtergeladen und die Erstellung der HTML-Seiten ausgeführt.

Zunächst einige allgemeine Informationen. 

Im weiteren Arbeitsablauf werden die einzelnen Haltestellen und Routen auf den Verbleib in einer übergeordneten Relation mit allen Haltestellen bzw. in einer übergeordneten Relation mit allen Routen überprüft. Deswegen gibt es zwei wichtige OSM-Relationen, die ebenfalls mit heruntergeladen werden. Dies sind die Relationen:

Haltestellen:  
https://www.openstreetmap.org/relation/10020275

Routen:  
https://www.openstreetmap.org/relation/10002530

So hat man später die Möglichkeit genau zu sehen, was für Routen und Haltestellen (stop_area/stop_area_group) in welchen weiteren Relationen vorhanden sind.

Bei allen heruntergeladenen Daten mittels der API werden unter anderem die double quotes (") in single quotes (') umgewandelt.

Beispiel:

`sed -i 's/"/'\''/g;s/\/>/ \/>/g' ./osmdata/takst.osm`

Das hat den Vorteil, das zum Beispiel auch OSM-Daten, die mit JOSM heruntergeladen und abgespeichert wurden, mit diesem Tool ausgewertet werden können. Achtung! Die Original-Datei wird in diesem Fall überschrieben.

**Polyfile und Geokoordinaten im wget-Befehl**

Nach einigen Datenabrufen mittels Overpass-API wird das Gebiet noch einmal ausgeschnitten. Das wurde deswegen gemacht, um einige lange Routen, die über das Verkehrsgebiet hinausgehen, abzuschneiden und die Datei so etwas zu verkleinern.  
So wird zum Beispiel aus takst_bus.osm nach dem Ausschneiden mit osmconvert takst.osm

Dies wurde mit Hilfe eines Polyfiles gemacht, welches im Ordner tools/poly zu finden ist. Polyfiles können zum Beispiel mit entsprechendem Plugin mit JOSM erstellt werden.

Bei dem größten Teil sind die Geokoordinaten direkt im wget-Befehl untergebracht. Zum Beispiel bei der Anweisung zum Herunterladen der Zugrouten:

`wget -O ./osmdata/route_train.osm "http://overpass-api.de/api/interpreter?data=(relation(poly:\"56.068972 11.618036 56.218926 12.326655 56.065906 12.628779 55.964577 12.664487 55.824432 12.708432 55.626447 12.895200 55.414986 12.601316 54.822845 12.771604 54.447687 11.997068 54.735723 10.843503 55.125510 11.041257 55.408750 10.972592 55.739483 10.761106 56.044433 11.123654 56.068972 11.618036\")[\"type\"=\"route\"][\"route\"=\"train\"];>;);out meta;"`

**Überprüfungen**

Da die Option -t (Anzahl der Versuche eines Downloads) des wget-Befehls beim Herunterladen der Daten mittels API nicht greift, wurden die Befehle in eine `while`-Schleife geschrieben damit anschließend die Dateien auf ihre ungefähre Größe kontrolliert werden können.

Beispiel:

`while [ "$(find ./osmdata/takst.osm -maxdepth 1 -size -5M 2>/dev/null | wc -l)" -gt "0" -o ! -e ./osmdata/takst.osm ]`

Wenn man dieses Tool für ein anderes Verkehrsgebiet umschreiben möchte, dann müssen die Optionen `-size` der `find`-Befehle entsprechend angepasst werden, ansonsten kann der Downloadprozess unter Umständen in einer Endlosschleife enden und es würden unnötig viele Anfragen an die API gestellt! Deswegen ist es ratsam, zuerst alle Downloads einzeln zu testen um dann die Angaben in die entsprechenden Befehle zu schreiben.  
Bei diesem Tool wurden übrigens der Option `-size` immer ca. 3/4 der tatsächlichen Dateigröße angegeben. Wenn die Datei unter dieser Größe liegt, wird ein neuer Download gestartet.






