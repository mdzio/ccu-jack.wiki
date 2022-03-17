## Geräte-Surrogate für physische Geräte anderer CCUs

Mit der [MQTT-Brücke](MQTT-Bridge) können physische Geräte einer entfernten CCU als virtuelle lokale Geräte verwendet werden. Beide CCUs können in der Web-UI und in CCU-Programmen das eine physische Gerät abfragen und auch ansteuern. Dies wird durch die Kombination von den zwei Funktionalitäten MQTT-Brücke und virtuelle MQTT-Geräte des CCU-Jacks ermöglicht. Auf beiden CCUs muss natürlich der CCU-Jack installiert sein. Auf der lokalen CCU müssen die virtuellen Geräte des CCU-Jacks aktiviert werden.

### Beispiel für einen Schaltaktor

Folgender Schaltaktor einer entfernten CCU soll in der lokalen CCU als zusätzliches Gerät verwendet werden können:

![Reales Gerät](media/surrogate-real-actor.png)

Dafür müssen als erstes die _MQTT-Topics_ für den Status und das Setzen ermittelt werden. Diese werden im CCU-Jack-Navigator bei dem Gerät angezeigt:

![Geräte-Topics](media/surrogate-topics.png)

Mit einem MQTT-Client (z.B. [MQTT Explorer](http://mqtt-explorer.com)) kann auch der zuletzt gesendete Wert angeschaut werden:

![Topics im MQTT-Explorer](media/surrogate-topics-explorer.png)

Als nächstes muss im lokalen CCU-Jack eine MQTT-Brücke zur entfernten CCU eingerichtet werden (s.a. [Beschreibung der MQTT-Brücke](MQTT-Bridge)). Im entfernten CCU-Jack ist dafür noch ein Benutzer anzulegen.

Folgende vereinfachte Konfiguration, es werden alle Geräte übertragen,  wird für dieses Beispiel verwendet:

```json
{
  ...
  "MQTT": {
    ...
    "Bridge": {
      "Enable": true,
      "Address": "IP-Adresse der entfernten CCU",
      "Port": 1883,
      "Username": "Benutzername",
      "Password": "Passwort",
      "ClientID": "Local-CCU",
      "CleanSession": true,
      "Incoming": [
        {
          "Pattern": "#",
          "LocalPrefix": "remote-ccu/recv/",
          "RemotePrefix": "",
          "QoS": 0
        }
      ],
      "Outgoing": [
        {
          "Pattern": "#",
          "LocalPrefix": "remote-ccu/send/",
          "RemotePrefix": "",
          "QoS": 0
        }
      ]
    }
  }
  ...
}
```

Hinweis: Die Konfigurationsdatei des CCU-Jacks darf nur geändert werden, wenn der CCU-Jack gestoppt ist.

Im lokalen CCU-Jack ist dann ein virtuelles Gerät mit einem Kanal vom Typ _MQTT Schaltaktor mit Rückmeldung_ anzulegen:

![Virtuelles Gerät anlegen](media/surrogate-virt-actor-create.png)

Das Gerät erscheint dann im _Posteingang_ der CCU und muss konfiguriert werden:

![Geräteliste](media/surrogate-local-ccu-devices.png)

Das neue Gerät muss wie folgt eingestellt werden:

Paramter | Wert
-|-
COMMAND_TOPIC | remote-ccu/send/device/set/HEQ0xxxxxx/1/STATE
RETAIN | _Aus_
ON_PAYLOAD | true
OFF_PAYLOAD | false
FEEDBACK_TOPIC | remote-ccu/recv/device/status/HEQ0xxxxxx/1/STATE
ON_PATTERN | true
OFF_PATTERN | false
MATCHER | _CONTAINS_

![Konfiguration virtuelles Gerät](media/surrogate-virt-actor-config.png)

**Ab jetzt kann das eine physische Gerät von beiden CCUs gesteuert und abgefragt werden. Dies ist sowohl in der CCU-Web-UI als auch in CCU-Programmen möglich. Statusänderungen des Gerätes, auch durch Steuerung direkt am Gerät, sind sofort in beiden CCUs sichtbar.**

![Virtuelles Gerät](media/surrogate-virt-actor.png)
