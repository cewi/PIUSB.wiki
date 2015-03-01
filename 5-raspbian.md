# Raspbian konfigurieren

Mit diesem Skript werden auf dem Raspi unnötige Dateien gelöscht, um Platz zu sparen und einige Optimierungen am Dateisystem vorgenommen. Die Ideen bzw. das Setup stammt größtenteils von [hier](https://extremeshok.com/1081/raspberry-pi-raspbian-tuning-optimising-optimizing-for-reduced-memory-usage/).

Wie immer den folgenden Code nach dem Anmelden mit SSH oder in der grafischen Umgebung per copy and paste auf die Kommandozeile transferieren: 

    cd /var/tmp
    wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/config_raspbian.sh
    sudo chmod u+x config_raspbian.sh
    sudo ./config_raspbian.sh

Dieses Skript:

* löscht Demo-Dateien und Spiele
* ersetzt OpenSSH durch [dropbear SSH](https://matt.ucc.asn.au/dropbear/dropbear.html), das deutlich weniger Arbeitsspeicher braucht
* setzt die Timezone auf Europe/Berlin (ggf. im Skript [config_raspbian.sh](https://github.com/cewi/PIUSB/blob/master/scripts/config_raspbian.sh) ändern)
* schaltet die tty2-tty6 ab
* konfiguriert preload und optimiert mount
* schaltet IP v6 ab
* ersetzt rsyslog durch syslog und stellt das Rotieren der Logfiles ein

Als nächstes wird der [Desktop](https://github.com/cewi/PIUSB/wiki/6-desktop) vorbereitet.