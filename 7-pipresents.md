# PI Presents installieren

[PiPresents](https://pipresents.wordpress.com/) ist das Herzstück von PI USB. Die nächsten Codezeilen (wie immer per copy und paste in der SSH-Session ausführen) installieren und konfigurieren PiPresents.

    cd /var/tmp
    wget https://raw.githubusercontent.com/cewi/PIUSB/master/scripts/setup_pipresents.sh
    chmod u+x setup_pipresents.sh
    ./setup_pipresents.sh

Dieses Skript installiert:
* [PiPresents-next](https://github.com/KenT2/pipresents-next)
* python-tk, python-imaging, python-imaging-tk, x11-xserver-utils, unclutter, mplayer, uzbl, die alle für PiPresents gebraucht werden
* usbmount, nach der Anleitung von [Krausens Online](http://krausens-online.de/debianraspbian-usb-automatisch-mounten/), um USB-Sticks automatisch einzubinden
* [pexpect](http://sourceforge.net/projects/pexpect/), in der etwas älteren Version 2.3 (Versuche, stattdessen eine neuere Version zu verwenden, schlugen bei mir fehl)

Außerdem wird ein vorbereitetes Profil für PiPresents eingespielt und der Desktop so vorkonfguriert, dass der Player mit diesem Profil automatisch startet. Das hier verwendete PiPresents-Profil baut auf der Vorlage [liveshow](https://github.com/KenT2/pipresents-next/blob/master/pp_home/pp_profiles/ppt_liveshow/pp_showlist.json) auf. [Peter Vasen](http://www.weser-echo.de/pipresents_manual_1_2_3_de.pdf) hat die Anleitung für die verwendete Version 1.2.3d  von PiPresents ins Deutsche übersetzt. Damit kannst du das Profil ggf. nach deinen Vorstellungen leicht abändern.

Damit ist die Konfiguration abgeschlossen. Den Pi von der Stromversorgung trennen, USB-Stick mit den Mediendateien anschließen. Neu starten. Fertig!