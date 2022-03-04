# MQTT-Brücke zu anderen Servern

Der CCU-Jack kann eine Verbindung zu anderen MQTT-Servern bzw. anderen CCUs mit installiertem CCU-Jack aufbauen. Dies ermöglicht vielfältige Anwendungsmöglichkeiten:
* Senden aller Wertänderungen von allen oder bestimmten CCU-Datenpunkte an einen externen MQTT-Server 
* Empfang von Steuersignalen von einem externen MQTT-Server 
* Direkte Kopplung von zwei oder mehr CCUs
* Kopplung von zwei oder mehr CCUs über einen zentralen MQTT-Server

Durch die virtuellen MQTT-Geräte des CCU-Jacks können beliebige MQTT-Nachrichten erzeugt werden und auch auf beliebige MQTT-Nachrichten reagiert werden. Die virtuellen Geräte können direkt in CCU-Programmen angesteuert und auch abgefragt werden.

_In Arbeit_

## Geräte-Surrogat für ein physisches Gerät einer anderen CCU

Mit der MQTT-Brücke können physische Geräte einer entfernten CCU als virtuelle lokale Geräte verwendet werden. Beide CCUs können in CCU-Programmen das eine physische Gerät abfragen und auch ansteuern.

_In Arbeit_
