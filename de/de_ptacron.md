## Benutzung von Cron (ptacron)

Die Erstellung der HTML-Seiten kann mit dem Skript ptacron zeitgesteuert erfolgen.  
Zunächst editiert man zum Beispiel im Terminal mit dem Befehl

`crontab -e`

eine für den Benutzer angelegte Cron-Tabelle.

Folgende Zeile zeigt ein Beispiel:

`0 3 * * 5 cd ~/pta/ && ./ptacron`

Kurz erklärt:  
Hier wird zum Beispiel jeden Freitag um 3 Uhr nachts die Erstellung gestartet.

Es wird immer eine .log-Datei mit dem Namen *_ptanalysis.log im Ordner backup gespeichert.

Man kann `ptacron` zum Beispiel auch dann nutzen, wenn man den kompletten Prozess sofort starten und gleich in den Hintergrund verschieben möchte.

Weiterführende Informationen zum Thema Cron findet man zum Beispiel unter:

<https://wiki.ubuntuusers.de/Cron/>

