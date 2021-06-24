## sendamail

Man kann mit `sendamail` Statusmeldungen mit einem  SMTP-Client per Mail verschicken.

**SMTP-Client installieren und einrichten**

Es muss nicht gleich ein MTA (Mail Transfer Agent) wie zum Beispiel Postfix installiert und eingerichtet werden, deshalb wird hier der Mail-Versand mit Hilfe von `msmtp` , einem SMTP-Client, beschrieben.

Wenn man noch keinen SMTP-Client installiert hat, findet man eine gute Beschreibung auf folgender Seite:

<https://decatec.de/linux/linux-einfach-e-mails-versenden-mit-msmtp/>

**Skript sendamail**

Nach der erfolgreichen Einrichtung von `msmtp` kann man sich nun um das Skript `sendamail` kümmern. Dies könnte zum Beispiel wie folgt aussehen:

    #!/bin/bash

    if [ -z "$(type -p mail)" ]; then
     echo "Programm mail ist nicht installiert."
     exit 1
    fi

    mailcontent() {
    cat <<EOM
    HTML-Seiten fertig gestellt am `date +%d.%m.%Y` um `date +%H:%M` Uhr.

    EOM
    }

    mailcontent | mail -a "Content-Type: text/plain; charset=UTF-8" -s "PT-analysis" mailadresse

Hier muss dann *mailadresse* noch durch die eigene E-mail Adresse ersetzt werden.  
Wenn man die Nachricht an mehrere E-mail Adressen verschicken möchte, hängt man einfach die zweite E-mail Adresse an. Also:

`mailcontent | mail -a "Content-Type: text/plain; charset=UTF-8" -s "PT-analysis" mailadresse1 mailadresse2`

`sendamail` im Verzeichnis `tools/mail/` abspeichern und ausführbar machen.

Am Ende von start.sh wird dann auf `sendamail` zugegriffen. Es braucht also hierfür kein extra Code geschrieben werden. Folgender Code ist dort zu finden:

    if [ -e "./tools/mail/sendamail" ]; then
     ./tools/mail/sendamail
    fi


