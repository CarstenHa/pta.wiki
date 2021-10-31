## stopareaanalysis2html.sh

Dieses Programm wertet die Haltestellen in den heruntergeladenen OSM-Daten aus und schreibt die Analyse in eine HTML-Seite.

Zunächst werden mit dem Skript relmemberlist.sh alle Routen in eine, mit einem Doppelpunkt (:) separierte Liste geschrieben, um diese Daten später besser auswerten zu können.  
Die einzelnen Listen können übrigens später auch im Backup-Ordner eingesehen werden.  
Das Skript stopareaanalysis2html.sh kann auch, quasi als "standalone"-Variante ohne Benutzung von start.sh, ausgeführt werden. Dann müssen allerdings auch alle relevanten Dateien schon im Ordner `osmdata` vorhanden sein.

Dieses Skript kann recht einfach für die Auswertung anderer Verkehrsgebiete umgeschrieben werden. Lediglich müssen ggf. die diversen Dateinamen und die inhaltlichen Angaben im HTML-Quelltext angepasst werden.

Wie bereits an anderer Stelle erwähnt, wird zum Beispiel geprüft, ob die einzelnen stop_areas in einer übergeordneten Relation

https://www.openstreetmap.org/relation/10020275

oder in einer `stop_area_group` eingebunden sind.  
Eine weitere Besonderheit ist die Überprüfung der Tags

`public_transport=stop_position` und  
`public_transport=platform`

und in welchen Routen diese Tags mit der entsprechenden ID vorkommen. Das Ergebnis sieht man dann in der Seite stop_areas.html in der Spalte 'Routes'.

Desweiteren werden die Tags

`public_transport=station`  
`public_transport=stop_position` und  
`public_transport=platform`

auf die korrekten Rollen geprüft (public_transport=station auf leere Rolle).



