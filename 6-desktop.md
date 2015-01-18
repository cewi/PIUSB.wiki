# Desktop vorbereiten

Der default Desktop von Raspbian zeigt eine Haufen Icons und hat einen weißen Hintergrund. Die nächsten Zeilen wie immer per copy and paste von der Konsole starten:

    cd /var/tmp
    wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/config_desktop.sh
    chmod u+x config_desktop.sh
    ./config_desktop.sh

Damit wird

* der Desktop aufgeräumt
* Der Bildschirmschoner ausgeschaltet
* Der Mauszeiger entfernt

Zuletzt wird [PiPresents](https://github.com/cewi/PIUSB/wiki/7-pipresents) installiert und konfiguriert.