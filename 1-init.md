# Raspberry konfigurieren

Dein Raspberry PI sollte nun mit raspbian laufen. Starte eine SSH Session zu Deinem PI als User ‘pi’ (Unter Windows bspw. mit dem Programm putty). Falls Du die ip-Adresse Deines Raspberry PIs nicht weißt (manche Router zeigen alle Geräte an, die per dhcp eine IP_Adresse bezogen haben), versuche es mit ‘raspberry’ als hostname.

     ssh pi@raspberry

Das Anfangspasswort des Users 'pi' ist übrigens 'raspberry'. Ändere das password ggf. mit 'passwd' auf der Konsole.
(Alternativ zum einloggen per ssh kannst Du natürlich auch die grafische Oberfläche des Raspi starten udn dort einen Browser und eine Terminal-Session öffnen.) 

Wenn Du eingeloggt bist, copy and paste die folgenden Code-Zeilen in die Konsole und bestätige mit _enter_:

    cd /var/tmp
    wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/init_pi.sh
    sudo chmod u+x init_pi.sh
    sudo ./init_pi.sh

Dies lädt ein Skript und führt es anschließend aus. Folgende Einstellungen werden dadurch vorgenommen:
* Direktes Booten zum Desktop
* Automatisches Anmelden als User pi
* Leichtes Overclocking
* Arbeitsspeicher der GPU auf 64 MB einstellen
* Die ganze SD-Karte für das Dateisystem nutzen (Falls mit Noobs installiert wurde, ist dies nicht nötig. Die entsprechende (Fehler)Meldung einfach mit 'ok' bestätigen)

Wenn das Script abgearbeitet ist, bootet der Raspberry Pi neu. Als Nächstes spielst Du eventuell vorliegende [Updates](https://github.com/cewi/PIUSB/wiki/2-updates) ein.