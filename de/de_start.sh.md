## start.sh

Hier finden Sie eine detaillierte Beschreibung der Prozesse von start.sh

start.sh kann ohne Argumente ausgeführt werden, dann führen weitere Abfragen durch den weiteren Prozess.
Wenn man die Ausführung dieses Programms zeitlich zum Beispiel mit Cron steuern möchte, kann man die Option -a verwenden. Dann werden alle nötigen OSM-Daten runtergeladen und die Erstellung der HTML-Seiten ausgeführt.

Zunächst einige allgemeine Informationen. 

Im weiteren Arbeitsablauf werden die einzelnen Haltestellen und Routen auf den Verbleib in einer übergeordneten Relation mit allen Haltestellen bzw. in einer übergeordneten Relation mit allen Routen überprüft. Deswegen gibt es zwei wichtige OSM-Relationen, die ebenfalls mit heruntergeladen werden. Dies sind zum Beispiel für das Verkehrsgebiet von Ost-Dänemark die Relationen:

Haltestellen:  
<https://www.openstreetmap.org/relation/10020275>

Routen:  
<https://www.openstreetmap.org/relation/10002530>

So hat man später die Möglichkeit genau zu sehen, was für Routen und Haltestellen (stop_area/stop_area_group) in welchen weiteren Relationen vorhanden sind.

Bei allen heruntergeladenen Daten mittels der API werden unter anderem die double quotes (") in single quotes (') umgewandelt.

Beispiel:

`sed -i 's/"/'\''/g;s/\/>/ \/>/g' ./osmdata/route_bus.osm`

Das hat den Vorteil, das zum Beispiel auch OSM-Daten, die mit JOSM heruntergeladen und abgespeichert wurden, mit diesem Tool ausgewertet werden können. Achtung! Die Original-Datei wird in diesem Fall überschrieben.

**Polyfile, Geokoordinaten und ptarea.cfg **

Nach einigen Datenabrufen mittels Overpass-API wird das Gebiet noch einmal ausgeschnitten. Das wurde deswegen gemacht, um einige lange Routen, die über das Verkehrsgebiet hinausgehen, abzuschneiden und die Datei so etwas zu verkleinern.  
So wird zum Beispiel aus route_bus_raw.osm nach dem Ausschneiden mit osmconvert route_bus.osm

Dies wurde mit Hilfe eines Polyfiles gemacht, welches im Ordner `tools/poly` zu finden ist. Polyfiles können zum Beispiel mit entsprechendem Plugin mit JOSM erstellt werden.

Alle wichtigen Parameter sind in der Datei `config/ptarea?/ptarea.cfg` zu finden. Das hat den Vorteil, möchte man weitere Verkehrsgebiete einbinden, einfach eine neue ptarea.cfg in einem weiteren ptarea-Ordner erstellen kann.  Im Ordner <https://github.com/CarstenHa/pta/tree/master/config/ptarea1/> kann man sich eine ausgefüllte Datei ptarea.cfg als Beispiel ansehen.

Vorlagen für alle .cfg-Dateien finden sich im Ordner `config/template`.

**Überprüfungen**

Da die Option -t (Anzahl der Versuche eines Downloads) des wget-Befehls beim Herunterladen der Daten mittels API nicht greift, wurden die Befehle in eine `while`-Schleife geschrieben damit anschließend die Dateien auf ihre ungefähre Größe kontrolliert werden können.

Beispiel:

`while [ "$(find ./osmdata/route_bus.osm -maxdepth 1 -size -5M 2>/dev/null | wc -l)" -gt "0" -o ! -e ./osmdata/route_bus.osm ]`

Wenn man ein neues Verkehrsgebiet einbinden möchte, dann müssen die Optionen `minsize*`, in der Datei `config/ptarea?/ptarea.cfg` entsprechend angepasst werden, ansonsten würden unnötig viele Anfragen an die API gestellt. Deswegen ist es ratsam, zuerst alle Downloads einzeln zu testen um dann die Angaben in die entsprechenden Variablen zu schreiben.  
Beim Verkehrsgebiet von Ost-Dänemark wurde übrigens immer ca. 3/4 der tatsächlichen Dateigröße angegeben. Wenn die Datei unter dieser Größe liegt, wird ein neuer Download gestartet.

Beispiele für Größenangaben:

500k (k für KiB)  
10M (M für MiB)

Weitere Beispiele kann man in der Manpage von `find` nachlesen.







