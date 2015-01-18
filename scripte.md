# Raspberry konfigurieren

Dein raspberry pi sollte nun laufen. Starte eine SSH Session zu Deinem PI als User ‘pi’ (Unter Windows bspw. mit dem Programm putty). Falls Du die ip-Adresse Deines Raspberry PIs nicht weißt, versuche es mit ‘raspberry’ als hostname.

     ssh pi@raspberry

Das Anfangspasswort des Users 'pi' ist übrigens 'raspberry' 

Wenn Du eingeloggt bist, 

Enable the Desktop
Automatically logon as pi
Do a modest overclock
Change GPU mem to 64
Expand the filesystem

1
2
3
4
cd /var/tmp
wget https://raw.githubusercontent.com/reddipped/PIChannel/master/scripts/init_pi.sh
sudo chmod u+x init_pi.sh
sudo ./init_pi.sh
When the script finishes the Raspberry Pi reboots

Upgrade firmware

Re-establish the SSH session with the Raspberry PI after it has rebooted and cut and paste the following code to:

Update to the latest raspbian
Update to the latest firmware

1
2
3
4
cd /var/tmp
wget https://raw.githubusercontent.com/reddipped/PIChannel/master/scripts/update_raspbian_and_firmware.sh
sudo chmod u+x update_raspbian_and_firmware.sh
sudo ./update_raspbian_and_firmware.sh
When the script finishes, the Raspberry Pi reboots
