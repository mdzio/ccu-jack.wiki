# Anbindung von Shelly-Geräten

Auf anzubindenden Shelly-Geräten ist der CCU-Jack als MQTT-Server einzustellen. Die Cloud-Funktionalität der Geräte wird dadurch deaktiviert.

## Anbindung Shelly Dimmer 1/2

Für die Anbindung muss ein virtuelles Gerät mit einem _MQTT Dimmmer_-Kanal angelegt werden.

Der virtuelle Kanal ist auf der CCU folgendermaßen einzustellen:

| Parameter      | Wert                                                                            | Bemerkungen                                                   |
| -------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| RANGE_MIN      | 0.0                                                                             |                                                               |
| RANGE_MAX      | 100.0                                                                           |                                                               |
| COMMAND_TOPIC  | shellies/shellydimmer2-_Seriennr._/light/0/command                              | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| RETAIN         | _Gesetzt_                                                                       |                                                               |
| TEMPLATE       | {{if eq . 0.0}}{"turn":"off"}{{else}}{"brightness":{{.}},"turn":"on"}{{end}}    |                                                               |
| FEEDBACK_TOPIC | shellies/shellydimmer2-_Seriennr._/light/0/status                               | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| PATTERN        | {{with parseJSON .}}{{if eq .turn "off"}}0{{else}}{{.brightness}}{{end}}{{end}} |                                                               |
| EXTRACTOR      | _TEMPLATE_                                                                      |                                                               |
| REGEXP_GROUP   | 0                                                                               | Nicht relevant                                                |
