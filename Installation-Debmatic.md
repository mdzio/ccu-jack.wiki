# Installation unter Debmatic 

**Achtung: Diese Anleitung ist noch in Arbeit und daher unvollständig!**

## Übersicht der Verzeichnisse und Dateien

| Pfad                            | Inhalt                          |
| ------------------------------- | ------------------------------- |
| /usr/local/addons/ccu-jack      | Hauptinstallationsordner        |
| /etc/config/addons/ccu-jack.cfg | Konfigurationsdatei             |
| /etc/config/hm_addons.cfg       | Add-On-Liste für die CCU-Web-UI |
| /var/log/ccu-jack.log           | Log-Datei                       |
| /etc/config/addons/www/ccu-jack | Verzeichnis für CCU-Web-Server  |

## Installationsschritte

Folgendes Kommando extrahiert die Dateien an die richtigen Stellen: `sudo tar -C / -x -z -f ccu-jack-debmatic-rp2+3.tar.gz`

Danach muss einmal alles neu gestartet werden:
```
sudo systemctl daemon-reload
sudo systemctl enable ccu-jack.service
sudo systemctl restart debmatic.service
```
