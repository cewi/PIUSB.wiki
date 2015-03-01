# Bootlogo

Statt der Startmeldungen spielen wir ein Bootlogo ein. Geeignet ist dazu jede Png-Datei in der Auflösung 1920 x 1080. Passe ggf. das [Script](https://github.com/cewi/PIUSB/blob/master/scripts/setup_bootlogo.sh) an, um Dein eigenes Bootlogo zu verwenden. Alternativ kannst die Datei pi_usb.png später durch eine beliebige andere png-Datei gleichen Namens ersetzen.

    cd /var/tmp
    wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/setup_bootlogo.sh
    sudo chmod u+x setup_bootlogo.sh
    sudo ./setup_bootlogo.sh

Als nächstes konfigurieren wir das Betriebssystem [Raspbian](https://github.com/cewi/PIUSB/wiki/5-raspbian).

##TODO
* ein schöneres Bootlogo ;-)