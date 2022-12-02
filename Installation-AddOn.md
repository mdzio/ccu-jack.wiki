# Installation als Add-On auf der CCU

_Hinweis: Generell sollte vor der Installation von Add-Ons auf der CCU ein System-Backup erstellt werden._

Der CCU-Jack sollte als Add-On auf der CCU installiert werden. **Nur bei einer Add-On-Installation können auch virtuelle Geräte genutzt werden.** Dies erfolgt über die Web-UI der CCU unter _Einstellungen_ → _Systemsteuerung_ → _Zusatzsoftware_. In diesem Dialog kann auch ein Neustart des CCU-Jacks durchgeführt werden. (Ein Neustart des CCU-Jacks dauert 15-20 Sekunden.)

## Konfigurationsoberfläche

Die Konfigurationsoberfläche des CCU-Jacks ist über die Web-UI der CCU unter _Einstellungen_ → _Systemsteuerung_ → _CCU-Jack_ zu finden.

## Firewall der CU

In der Firewall der CCU müssen je nach Anwendungsfall die Ports 2121 (HTTP), 2122 (HTTPS), 1883 (MQTT) und 8883 (Secure MQTT) freigegeben werden:

![CCU-Firewall](media/ccu-firewall.png)

Details (z.B. Dateipfade) zur Installation als AddOn auf einer CCU sind in einem [gesonderten Abschnitt](AddOn-Installationsdetails) zu finden.