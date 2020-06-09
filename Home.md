## Einleitung

Dieses Wiki soll die Arbeitsweise der einzelnen Skripte näher erläutern und dabei helfen, die Programme den eigenen Bedürfnissen besser anpassen zu können.

Die folgenden Skripte, die alle für die Bash-Shell geschrieben sind, bilden den Kern:

* start.sh
* pt_analysis2html.sh
* stopareaanalysis2html.sh

**start.sh**  
Dieses Skript lädt die Openstreetmap-Daten mittels API herunter und bereitet die Daten für die weitere Verarbeitung vor. Zum Beispiel werden double quotes (") in single quotes (') umgeschrieben und einiges mehr. Dazu aber später mehr.  
start.sh führt später auch die Skripte stopareaanalysis2html.sh und pt_analysis2html.sh aus. Um den kompletten Erstellungsprozess in Gang zu setzten muss man eigentlich nur start.sh ausführen und bei der anschließenden Abfrage *a* eingeben.