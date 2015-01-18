# Raspberry Pi USB-Player

Das folgende Setup konfiguriert eine Raspberry Pi so, dass er nach dem Booten automatisch alle Mediendateien (Bilder, Audio- und Video-Clips ) über den HDMI-Ausgang abspielt, die er auf einem angeschlossenen USB-Stick findet. Die Reihenfolge ergibt sich aus den Dateinamen. Dabei müssen nur einige Codezeilen per _copy and paste_ an den Raspberry Pi übertragen werden. Das ganze sollte an einem Nachmittag zu schaffen sein.

_This describes how to configure a raspberry pi to play automatically all media files from a plugged usb-stick in an endless presentation. It's mostly based on the work of Peter van Nes. If you read carefully his [instructions](http://www.reddipped.com/2014/06/grandpas-family-channel/), you will have no problem understanding what's going on here._

##Was wird gebraucht:
* 1 RaspberryPi
* 1 SD-Karte (4GB oder mehr)
* 1 Netzteil
* 1 HDMI-Kabel
* (Internetzugang, Maus und Tatstatur nur für die Installation) 
* 1 USB-Stick (Grafik-Dateien können bspw. mit der Funktion "als Bilder speichern" in Powerpoint oder mit "exportieren" aus LibreOffice erzeugt werden. Das Format (Grafiken und Video) sollte am besten 1920 x 1080 gewählt werden). 

Falls alles gekauft werden muss, und ein RaspberryPi Modell B+ verwendet wird, kommt das Ganze auf ca. 50-60 €.

##Installation:
* Raspbian auf SD-Karte installieren. Ich bin den einfachsten Weg über [Noobs](http://www.raspberrypi.org/help/noobs-setup/) gegangen. Es gibt auch eine leicht verständliche deutsche [Anleitung](http://developer-blog.net/hardware/raspberrypi/raspberry-pi-noobs-anleitung/) dazu. Achtung: Deutsche Tastaturbelegung auswählen. Keine zusätzlichen OS installieren, da der raspi sonst im Bootloader wartet.

## Konfiguration
Für die Einstellarbeiten gibt es hier einige Skripte, die auf der Arbeit von [Peter van Nes / reddipped](https://github.com/reddipped/PIChannel) basieren. Danke! 

#Hier [starten](https://github.com/cewi/PIUSB/wiki/1-init).

##TODO
* Masterskript, das alle Einzelskripte nacheinander startet und reboots übersteht
* Config-Dateien durch Skripte zuerst löschen, damit Skripte bei Bedarf mehrmals ausgeführt werden können.
 

