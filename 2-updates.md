# Raspbian und Firmware auf die neueste Version bringen

Verbinde dich erneut mit dem Raspberry PI per SSH Session und copy and paste den folgenden Code auf die Konsole:

    cd /var/tmp
    wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/update_raspbian_and_firmware.sh
    sudo chmod u+x update_raspbian_and_firmware.sh
    sudo ./update_raspbian_and_firmware.sh

Dies lädt wiederum ein Skript, das Folgendes bewirkt:
* Update auf das neueste raspbian
* Update auf die neueste firmware

Nach dem Ausführen des Scripts bootet der Raspberry PI erneut. Entweder kannst Du als Nächstes [den WiFi-Adapter konfigurieren](https://github.com/cewi/PIUSB/wiki/3-wifi-(optional)) oder direkt das [Bootlogo](https://github.com/cewi/PIUSB/wiki/4-bootlogo) einspielen.
