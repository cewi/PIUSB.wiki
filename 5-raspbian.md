# Raspbian konfigurieren

Mit diesem Skript werden unnötige Dateien gelöscht, um Platz zu sparen und einige Optimierungen am Dateisystem Raspbian vorgenommen. 

Wie immer den folgenden Code nach dem Anmelden mit SSH per copy and paste auf die Kommandozeile transferieren: 

    cd /var/tmp
    wget wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/config_raspbian.sh
    sudo chmod u+x config_raspbian.sh
    sudo ./config_raspbian.sh

Dies bewirkt:

* Demo-Datein und Spiele löschen
* OpenSSH durch [dropbear SSH](https://matt.ucc.asn.au/dropbear/dropbear.html) ersetzen, das deutlich weniger Arbeitsspeicher braucht
* timezone auf Europe/Berlin setzten (ggf. im Skript [config_raspbian.sh](https://github.com/cewi/PIUSB/blob/master/scripts/config_raspbian.sh) ändern)
* tty2-tty6 abschalten
* preload benützen und mount optimieren
* IP v6 abschalten
* rsyslog durch syslog ersetzen und das Rotieren der Logfiles einstellen

Als nächstes wird der [Desktop](https://github.com/cewi/PIUSB/wiki/6-desktop) vorbereitet.