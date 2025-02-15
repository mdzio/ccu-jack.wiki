# Installation als Add-On auf einer CCU3 oder RaspberryMatic

Im Folgenden sind Details zur Installation des CCU-Jacks als Add-On auf einer CCU3 oder RaspberryMatic zu finden.

## Dateiorte

Dateiorte des CCU-Jacks auf der CCU3/RaspberryMatic nach der Installation des Add-Ons:
* Hauptverzeichnis: /usr/local/addons/ccu-jack
* Konfigurationsdatei: /usr/local/addons/ccu-jack/ccu-jack.cfg
* Log-Datei: /var/log/ccu-jack.log
* Start-/Stop-Skript: /usr/local/etc/config/rc.d/ccu-jack

## Start-/Stop-Skript

Auf der Kommandozeile/Konsole der CCU/RaspberryMatic können folgende Befehle verwendet werden:

Stoppen der Monit-Überwachung (nur auf RaspberryMatic):
```
monit unmonitor ccu-jack
```

Stoppen des CCU-Jacks:
```
/usr/local/etc/config/rc.d/ccu-jack stop
```

Starten des CCU-Jacks (Es muss der Parameter _init_ verwendet werden.):
```
/usr/local/etc/config/rc.d/ccu-jack init
```

Starten der Monit-Überwachung (nur auf RaspberryMatic):
```
monit monitor ccu-jack
```

## Konfigurationsdatei editieren

Mit dem vorinstallierten [Editor VI](CCU-Dateitransfer-und-Konsolenzugriff#texteditor-vi) kann die Konfigurationsdatei editiert werden. Die Konfigurationsdatei darf nur editiert werden, wenn der CCU-Jack gestoppt ist:
```
vi /usr/local/addons/ccu-jack/ccu-jack.cfg
```

## Log-Meldungen

Das Ende der Log-Datei verfolgen (Beenden mit Strg-C):
```
# tail -f /var/log/ccu-jack.log
2022-02-18 22:27:34|INFO   |virt-dev       |Creating virtual device JACK000032 with 1 channel(s)
2022-02-18 22:27:34|INFO   |main           |Waiting for ReGaHss
2022-02-18 22:27:34|INFO   |sysvar         |Starting system variable explorer
2022-02-18 22:27:34|INFO   |program        |Starting ReGaHss program explorer
```

