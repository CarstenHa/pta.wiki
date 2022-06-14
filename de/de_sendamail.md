## sendamail

Man kann mit `sendamail` Statusmeldungen mit einem  SMTP-Client per Mail verschicken.

**SMTP-Client installieren und einrichten**

Es muss nicht gleich ein MTA (Mail Transfer Agent) wie zum Beispiel Postfix installiert und eingerichtet werden, deshalb wird hier der Mail-Versand mit Hilfe von `msmtp` , einem SMTP-Client, beschrieben.

Installation aller notwendigen Programme:

`sudo apt-get install msmtp msmtp-mta mailutils`

Eine gute Beschreibung der Konfiguration findet man auf folgender Seite:

<https://decatec.de/linux/linux-einfach-e-mails-versenden-mit-msmtp/>
