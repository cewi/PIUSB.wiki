# Setup WiFi 

Dieses Script ist von mir nicht getestet und funktioniert aktuell nur mit dem [EDIMAX EW-7811UN](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/global/wireless_adapters_n150/ew-7811un) Nano USB-Adapter. Für andere Adapter müssen Anpassungen vorgenommen werden. Falls kein USB gewünscht, kann dieser Schritt übersprungen werden.

Verbinde Dich erneut mit dem Raspberry PI und cut and paste den folgenden Code in die Eingabeaufforderung:

    cd /var/tmp
    wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/setup_wifi.sh
    sudo chmod u+x setup_wifi.sh
    sudo ./setup_wifi.sh

Dies bewirkt:
* Wifi Setup
* Installiert das Wifi monitoring script

Als nächstes spielst Du ein [Bootlogo (optional)](https://github.com/cewi/PIUSB/wiki/4-bootlogo-(optional)) ein, oder konfigurierst direkt [Raspbian](https://github.com/cewi/PIUSB/wiki/5-raspbian).