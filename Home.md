Bevor es losgeht
#Was wird gebraucht:
* 1 RaspberryPi
* 1 SD-Karte (4GB oder mehr)
* 1 USB-Stick
* 1 Netzteil
* 1 HDMI-Kabel
* (Internetzugang, Maus und Tatstatur nur für die Installation) 

#Installation:
* Raspbian auf SD-Karte installieren. Ich bin den Weg über Noobs gegangen: http://www.raspberrypi.org/help/noobs-setup/ Achtung: Deutsche Tastaturbelegung auswählen. Keine zusätzlichen OS installieren, da der raspi sonst im Bootloader wartet.
* pipresents-next runterladen : https://github.com/KenT2/pipresents-next und gemäß der Anleitung (hier in Deutsch http://www.weser-echo.de/BitteLesen.pdf installieren.
* usbmount installieren http://krausens-online.de/debianraspbian-usb-automatisch-mounten/ Wichtig: /etc/usbmount/usbmount.conf wie beschrieben so anpassen, dass der User pi Schreibrechte hat.
* (optional) zur Erleichterung der Verwaltung habe ich mir den ssh-Dämon konfiguriert und mc installiert. Hilfreich für die Fernwartung und das Testen ist auch ein VNC-Server. Anleitung hier: http://www.codeclinic.de/de/2014/01/raspberry-pi-tutorial-vnc-bei-raspbian-einrichten-teil-1/ 


