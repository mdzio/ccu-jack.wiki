# Konfiguration

Die Konfiguration des CCU-Jacks erfolgt über die Datei `ccu-jack.cfg`, die im Installationsverzeichnis zu finden ist. Viele Konfigurationsoptionen können bereits über das Web-UI geändert werden. Ansonsten kann diese Datei mit einem Texteditor angepasst werden, während der CCU-Jack nicht gestartet ist. Das Format der Datei ist [JSON](https://de.wikipedia.org/wiki/JavaScript_Object_Notation). Bei einer Installation als Add-On auf der CCU muss in der Regel die Konfigurationsdatei nicht angepasst werden.

Beispielkonfigurationsdatei:
```
{
  "CCU": {
    "Address": "192.168.0.10",
    "Interfaces": [
      "BidCosRF",
      "HmIPRF",
      "VirtualDevices"
    ],
    "InitID": "CCU-Jack"
  },
  "Host": {
    "Name": "",
    "Address": "192.168.0.11"
  },
  "Logging": {
    "Level": "INFO",
    "FilePath": "ccu-jack.log"
  },
  "HTTP": {
    "Port": 2121,
    "PortTLS": 2122,
    "CORSOrigins": [
      "*"
    ]
  },
  "MQTT": {
    "Port": 1883,
    "PortTLS": 8883,
    "BufferSize": 0,
    "Bridge": {
      "Enable": false,
      "Address": "",
      "Port": 1883,
      "BufferSize": 0,
      "UseTLS": false,
      "CACertFile": "",
      "Insecure": false,
      "Username": "",
      "Password": "",
      "ClientID": "",
      "CleanSession": true,
      "Incoming": [],
      "Outgoing": [],
      "WillTopic": "",
      "WillPayloadConnected": "",
      "WillPayloadDisconnected": "",
      "WillQoS": 0,
      "WillRetain": false
    }
  },
  "BINRPC": {
    "Port": 2123
  },
  "Certificates": {
    "AutoGenerate": true,
    "CACertFile": "cacert.pem",
    "CAKeyFile": "cacert.key",
    "ServerCertFile": "svrcert.pem",
    "ServerKeyFile": "svrcert.key"
  },
  "Users": {},
  "VirtualDevices": {
    "Enable": false,
    "NextSerialNo": 0,
    "Devices": {}
  }
}
```

Folgende zwei Optionen müssen mindestens vor dem ersten Start angepasst werden. Die IP-Adresse der CCU muss mit der Option `CCU.Address` gesetzt werden. Die IP-Adresse des Rechners, auf dem der CCU-Jack gestartet wird, muss mit der Option `Host.Address` gesetzt werden. Beide Optionen können auf `127.0.0.1` gesetzt werden, wenn der CCU-Jack direkt auf der CCU gestartet wird.

Log-Meldungen werden auf der Fehlerausgabe (STDERR) oder in die mit der Option `Logging.FilePath` angegebenen Datei ausgegeben, wenn sie mindestens die mit der Option `Logging.Level` gesetzte Dringlichkeit (OFF, ERROR, WARNING, INFO, DEBUG oder TRACE) besitzen.

`MQTT.BufferSize` und `MQTT.Bridge.BufferSize` beeinflussen die maximal mögliche Größe der MQTT-Payload (Einheit: Bytes). Wenn kein Wert gesetzt ist (0), dann werden automatisch 262144 Bytes verwendet.

Ab Version **2.13.0** unterstützt die MQTT-Bridge die Konfiguration eines Last Will und Status-Topics. Damit können Abonnenten auf dem entfernten Broker erkennen, ob die Bridge verbunden ist. Wenn die Option `MQTT.Bridge.WillTopic` gesetzt ist, wird nach einer erfolgreichen Verbindung die mit `MQTT.Bridge.WillPayloadConnected` angegebene Payload veröffentlicht. Zudem wird `MQTT.Bridge.WillPayloadDisconnected` als MQTT Last Will registriert, das vom Broker automatisch veröffentlicht wird, wenn die Verbindung unerwartet abbricht. Die QoS-Ebene kann mit `MQTT.Bridge.WillQoS` (0, 1 oder 2) und das Behalten der Nachricht mit `MQTT.Bridge.WillRetain` (true/false) konfiguriert werden.