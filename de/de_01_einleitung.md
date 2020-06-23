## Einleitung

Dieses Wiki soll die Arbeitsweise der einzelnen Skripte näher erläutern und dabei helfen, die Programme den eigenen Bedürfnissen besser anpassen zu können.

Die folgenden Skripte, die alle für die Bash-Shell geschrieben sind, bilden den Kern:

* start.sh
* pt_analysis2html.sh
* stopareaanalysis2html.sh

Darüber hinaus gibt es noch eine Reihe weiterer Hilfsprogramme, wie zum Beispiel relmemberlist.sh, welches die Mitglieder einer Relation in eine mit einem : separierte Liste schreibt.  
Oder sortrelation.sh, mit dem man die Mitglieder einer Relation nach dem dänischen Alphabet sortieren kann.

**start.sh**  

Dieses Skript lädt die Openstreetmap-Daten mittels API herunter und bereitet die Daten für die weitere Verarbeitung vor. Zum Beispiel werden double quotes (") in single quotes (') umgeschrieben und einiges mehr. Dazu später mehr.  
start.sh führt später auch die Skripte stopareaanalysis2html.sh und pt_analysis2html.sh aus.  
Um den kompletten Erstellungsprozess in Gang zu setzten, reicht es, start.sh ausführen und bei der anschließenden Abfrage *a* eingeben.

[weiterlesen](de_start.sh)

**stopareaanalysis2html.sh**

Bei Ausführung dieses Skriptes werden die Haltestellen mit den Tags

* public_transport=stop_area
* public_transport=stop_area_groups

ausgewertet und in die Datei htmlfiles/stop_areas.html geschrieben.  
Dieses Skript kann auch nur für sich ausgeführt werden. Einfach nur den Skriptnamen ohne weitere Argumente im Terminal eingeben, also:

./stopareaanalysis2html.sh

Es müssen allerdings alle relevanten OSM-Daten im Ordner *osmdata* vorhanden sein.

[weiterlesen](de_stopareaanalysis2html.sh)

**pt_analysis2html.sh**

Mit Hilfe dieses Skriptes werden die Routen mit den Tags

* route=bus
* type=route

ausgewertet und in die Dateien htmlfiles/takst_sjaelland.html und htmlfiles/stop_platform.html geschrieben.

Auch dieses Skript kann alleine ausgeführt werden. Die Syntax lautet dann:

* ./pt_analysis2html.sh pfad/zur/datei.osm

Wenn man zum Beispiel Daten mit einer oder mehreren Busrouten  mit JOSM heruntergeladen und abgespeichert hat, und diese mit dem Skript auswerten möchte, braucht man in der Regel das Format nicht umschreiben. Ansonsten kann man den folgenden Befehl verwenden, um die Daten von double quotes (") in single quotes ('), und das Zeilenende für pt_analysis2html.sh passend umzuschreiben.

`sed -i 's/"/'\''/g;s/\/>/ \/>/g' ./pfad/zur/datei.osm`

Es werden übrigens die alten HTML-Dateien (dies gilt auch für mit stopareaanalysis2html.sh erstellte Seiten) im Backup-Ordner (backup/) gesichert.

[weiterlesen](de_pt_analysis2html.sh)

