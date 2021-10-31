## pt_analysis2html.sh

pt-analysis2html.sh erstellt HTML-Seiten zu den OSM-Routen. Zum einen werden die Routen ausgewertet und zum anderen werden die einzelnen Haltestellen ausgewertet und in separaten Tabellen in einer weiteren HTML-Seite dargestellt. 

Dieses Skript kann auch, quasi als "standalone"-Variante, ohne die Benutzung von start.sh ausgeführt werden. Die Syntax ist dann:

`./pt_analysis2html.sh dateiname.osm`

Wenn Daten mit JOSM heruntergeladen und abgespeichert werden, brauchen die Daten in der Regel nicht extra nachbearbeitet werden.  
Ansonsten kann man den folgenden Befehl verwenden, um die Daten von double quotes (") in single quotes ('), und das Zeilenende für pt_analysis2html.sh passend umzuschreiben.

`sed -i 's/"/'\''/g;s/\/>/ \/>/g' ./pfad/zur/datei.osm`

Achtung! Die Original-Datei wird in diesem Fall überschrieben.

Weitere Besonderheiten dieses Skripts werden im folgenden beschrieben.

**Fahrplanperiode**

In der Datei

`./config/ptarea?/tt_period.cfg`

ist die aktuelle Fahrplanperiode definiert. Die wichtigen Variablen sind

`tt_periodbegin=` und  
`tt_periodend=`

Diese beiden Variablen werden im Skript pt_analysis2html.sh ausgewertet.  
Wer nähere Informationen zur Fahrplanperiode wissen möchte, für den lohnt sich ein Blick in die entsprechende Seite von Wikipedia

[wikipedia.org](https://de.wikipedia.org/wiki/Fahrplan "Fahrplan")

**Elemente, die inhaltlich nicht ausgewertet werden sollen**

Es kann sein, das gewisse OSM-Daten nicht ausgewertet werden sollen. Sei es das sie, wie in diesem Beispiel, inhaltlich nicht relevant sind oder aus anderen Gründen. Mit folgender Variable

`no_ts_tag="$(echo "$relbereich" | egrep 'tag k='\''network'\'' v='\''(Flix|Swe)bus'\''' | wc -l)"`

wird u.a. die farbliche Abgrenzung der Tabelle in der HTML-Seite definiert.

`if [ "$no_ts_tag" -gt "0" ]; then`

Außerdem wird bei den folgenden Verzweigungen die komplette inhaltliche Auswertung verhindert. Lediglich die Grunddaten werden später in der Tabelle angezeigt. Beispiel:

`if [ $(echo "$networkrow" | grep 'v='\''.*Flixbus.*'\''' | wc -l) -gt "0" ]; then`

**Routenfarben**

Etwas spezieller sind die Überprüfungen der Linienfarben. Im Bereich von Ost-Dänemark gibt es, wie wahrscheinlich in den meisten anderen Verkehrsgebieten auch, unterschiedliche Kategorien von Bussen.  
Die verschiedenen Bus-Kategorien erkennt man unter Anderem am letzten Buchstaben (Beispiel 1A für die A-Busse). Deswegen wird bei folgender Variable dieses letzte Zeichen des ref-Tags ausgewertet.

`lastrefsign="$(echo "$refnumber" | sed 's/.*\(.$\)/\1/')"`

Mit folgenden Verzweigungen wird dann die Routenfarbe kontrolliert.  
Hier am Beispiel der A-Busse:

`if [[ "$lastrefsign" == [Aa] && "$routecolour" == [Rr][Ee][Dd] || "$routecolour" == "#"[Ff][Ff]"0000" ]]; then`

**Rollen**

Es wird auf alle PTv2-konforme Rollen überprüft.

  
public_transport=stop_position&nbsp;&nbsp;&nbsp;&nbsp;stop/stop_entry_only/stop_exit_only  
public_transport=platform&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;platform/platform/entry_only/platform_exit_only  
Wege mit Ein- und Ausstieg&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;hail_and_ride
