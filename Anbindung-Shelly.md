# Anbindung von Shelly-Geräten

## Allgemeine Konfiguration der CCU

Dafür wird auf die [Installationsbeschreibung des CCU-Jacks](Installation-AddOn) verweisen.

## Allgemeine Konfiguration des CCU-Jacks

Im CCU-Jack müssen als erstes die virtuellen Geräte aktiviert werden. Nach der Aktivierung muss ein Neustart der CCU durchgeführt werden:

![Allgemeine CCU-Jack-Konfiguration](media/shelly-ccujack-common.png)

Für die Shelly-Geräte sollte noch ein separater Benutzer im CCU-Jack angelegt werden.

## Allgemeine Konfiguration der Shelly-Geräte

Auf anzubindenden Shelly-Geräten ist der CCU-Jack als MQTT-Server einzustellen. Falls es sich nicht um ein Shelly **Pro** oder **Plus** handelt, wird die Cloud-Funktionalität des Gerätes deaktiviert. **Als Adresse muss die IP-Adresse der CCU eingetragen werden.**

MQTT-Konfiguration eines Shellies **Pro** oder **Plus**:

_Generic status update over MQTT_ muss aktiviert melden. Das MQTT-Präfix kann bei Bedarf angepasst werden.

![Allgemeine Shelly-Konfiguration Plus](media/shelly-pro-mqtt.png)

MQTT-Konfiguration eines Shellies der ersten Generation:

![Allgemeine Shelly-Konfiguration](media/shelly-common.png)

## MQTT-Topics

Die _Topics_ eines Shelly-Gerätes beginnen, wenn dies in der Gerätekonfiguration nicht geändert worden ist, wie folgt: shellies/_Gerätetyp_-_Seriennr._

Die Seriennummer kann auf der Web-Oberfläche des Shelly-Gerätes unter _Settings_ → _Device Info_ → _Device ID_ ermittelt werden. Es ist die erste Darstellung (in Hex) der _Device ID_ zu verwenden.

## Anbindung Shelly Dimmer 2

Für die Anbindung muss ein virtuelles Gerät mit einem _MQTT Dimmmer_-Kanal angelegt werden.

Der virtuelle Kanal ist auf der CCU folgendermaßen einzustellen:

| Parameter      | Wert                                                                         | Bemerkungen                                                   |
| -------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------- |
| RANGE_MIN      | 0.0                                                                          |                                                               |
| RANGE_MAX      | 100.0                                                                        |                                                               |
| COMMAND_TOPIC  | shellies/shellydimmer2-_Seriennr._/light/0/set                               | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| RETAIN         | _Nicht Gesetzt_                                                              |                                                               |
| TEMPLATE       | {{if eq . 0.0}}{"turn":"off"}{{else}}{"brightness":{{.}},"turn":"on"}{{end}} |                                                               |
| FEEDBACK_TOPIC | shellies/shellydimmer2-_Seriennr._/light/0/status                            | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| PATTERN        | {{with parseJSON .}}{{if .ison}}{{.brightness}}{{else}}0{{end}}{{end}}       |                                                               |
| EXTRACTOR      | _TEMPLATE_                                                                   |                                                               |
| REGEXP_GROUP   | 0                                                                            | Nicht relevant                                                |

Die Geräteoberfläche in der CCU entspricht der eines realen HM-Dimmers.

Wichtig: _RETAIN_ sollte bei Geräten, die über WLAN angebunden sind, **nicht** gesetzt werden. Ansonsten kann es zu geisterhaften Schaltungen bei WLAN-Neuverbindungen kommen.

## Anbindung Shelly Dimmer 1 (Vorgängergerät)

Für den Shelly Dimmer 1 sind leicht geänderte _Topics_ gegenüber den Shelly Dimmer 2 zu verwenden:

| Parameter      | Wert                                                                         | Bemerkungen                                                   |
| -------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------- |
| COMMAND_TOPIC  | shellies/shellydimmer-_Seriennr._/light/0/set                                | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| FEEDBACK_TOPIC | shellies/shellydimmer-_Seriennr._/light/0/status                             | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |

## Anbindung Shelly Dimmer Gen4

Auch für den Shelly Dimmer Gen4 muss ein virtuelles Gerät mit einem _MQTT Dimmer_-Kanal angelegt werden. Gegenüber dem Shelly Dimmer 2 haben sich die _Topics_ und die Nutzdaten geändert.

Der virtuelle Kanal ist auf der CCU folgendermaßen einzustellen:

| Parameter      | Wert                                                                         | Bemerkungen                                                   |
| -------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------- |
| RANGE_MIN      | 0.0                                                                          |                                                               |
| RANGE_MAX      | 100.0                                                                        |                                                               |
| COMMAND_TOPIC  | shellydimmerg4-_Seriennr._/command/light:0                                   | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| RETAIN         | _Nicht Gesetzt_                                                              |                                                               |
| TEMPLATE       | {{if eq . 0.0}}set,false{{else}}set,true,{{printf "%.0f" .}}{{end}}          |                                                               |
| FEEDBACK_TOPIC | shellydimmerg4-_Seriennr._/status/light:0                                    | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| PATTERN        | {{with parseJSON .}}{{if .output}}{{.brightness}}{{else}}0{{end}}{{end}}     |                                                               |
| EXTRACTOR      | _TEMPLATE_                                                                   |                                                               |
| REGEXP_GROUP   | 0                                                                            | Nicht relevant                                                |

Hinweis: Die _Topics_ des Shelly Dimmer Gen4 beginnen standardmäßig direkt mit dem Gerätenamen, also ohne das Präfix _shellies/_. Das MQTT-Präfix kann in der Gerätekonfiguration angepasst werden.

Wichtig: _RETAIN_ sollte bei Geräten, die über WLAN angebunden sind, **nicht** gesetzt werden. Ansonsten kann es zu geisterhaften Schaltungen bei WLAN-Neuverbindungen kommen.

## Anbindung Shelly EM3

Sobald sich der Shelly EM3 mit dem eingebetteten MQTT-Server des CCU-Jacks verbunden hat, sollten Nachrichten auf folgenden MQTT-Topics auftauchen:

![Shelly EM3 Topics](media/shelly-em3-topics.png)

(Werkzeug: [MQTT Explorer](http://mqtt-explorer.com/))

Hinweis: Die MQTT-Topics können sich je nach Firmware unterscheiden.

Als nächstes ist im CCU-Jack ein virtuelles Gerät mit 9 MQTT-Analogwertempfängern und einem MQTT-Schaltaktor mit Rückmeldung anzulegen:

![Shelly EM3 Gerät anlegen](media/shelly-em3-virtdev.png)

Nach dem Erstellen erscheint das Gerät im Posteingang der CCU und nach einer weiteren Bestätigung in der Geräteliste. Dort können das Gerät und die Kanäle benannt werden:

![Shelly EM3 Gerät](media/shelly-em3-virtdev-2.png)

Die Kanäle 1 bis 9 müssen folgendermaßen konfiguriert werden:

![Shelly EM3 Kanal 1](media/shelly-em3-channel1.png)

Liste der Topics für die Kanäle 1 bis 9:

| Kanal                 | Topic                                                  |
| --------------------- | ------------------------------------------------------ |
| Wirkleistung Phase 1  | shellies/shellyem3-_Seriennr._/emeter/0/power          |
| Blindleistung Phase 1 | shellies/shellyem3-_Seriennr._/emeter/0/reactive_power |
| Spannung Phase 1      | shellies/shellyem3-_Seriennr._/emeter/0/voltage        |
| Wirkleistung Phase 2  | shellies/shellyem3-_Seriennr._/emeter/1/power          |
| Blindleistung Phase 2 | shellies/shellyem3-_Seriennr._/emeter/1/reactive_power |
| Spannung Phase 2      | shellies/shellyem3-_Seriennr._/emeter/1/voltage        |
| Wirkleistung Phase 3  | shellies/shellyem3-_Seriennr._/emeter/2/power          |
| Blindleistung Phase 3 | shellies/shellyem3-_Seriennr._/emeter/2/reactive_power |
| Spannung Phase 3      | shellies/shellyem3-_Seriennr._/emeter/2/voltage        |

Bei Kanal 10 handelt es sich um einen Schaltaktor. Er ist folgendermaßen zu konfigurieren:

![Shelly EM3 Schaltaktor](media/shelly-em3-switch.png)

Liste der Topics für den Kanal 10 (Schaltaktor):

| Parameter      | Topic                                          |
| -------------- | ---------------------------------------------- |
| COMMAND_TOPIC  | shellies/shellyem3-_Seriennr._/relay/0/command |
| FEEDBACK_TOPIC | shellies/shellyem3-_Seriennr._/relay/0         |

Die Geräteoberfläche sieht dann in der CCU folgendermaßen aus:

![Shelly EM3 Gerätebedienung](media/shelly-em3-virtdev-3.png)

Hinweis: Alle analogen Eingänge werden mit der Bezeichnung _Eingangsspannung_ angezeigt, bzw. der Kanalparameter heißt immer _VOLTAGE_. Dies ist dadurch bedingt, dass die virtuellen Kanäle von einem realen HmIP-MIO16-PCB abgeleitet wurden. Dadurch wird die höchste Kompatibilität zur CCU-Software erreicht.

## Anbindung Shelly Plus 1PM (ab Firmware V0.14.0)

Im folgenden Bild sind die Verbindungseinstellungen zu finden:

![Shelly Plus 1PM Verbindungseinstellungen](media/shelly-plus-1pm-conn.png)

Sobald sich der Shelly Plus 1PM mit dem eingebetteten MQTT-Server des CCU-Jacks verbunden hat, sollten Nachrichten auf folgenden MQTT-Topics auftauchen:

![Shelly Plus 1PM Topics](media/shelly-plus-1pm.png)

Als nächstes ist im CCU-Jack ein virtuelles Gerät mit einem _MQTT-Schaltaktor mit Rückmeldung_ und z.B. drei _MQTT-Analogwertempfängern_ anzulegen. Je nach Anforderung können aber mehr oder weniger Messwerte angebunden werden. Das Gerät taucht dann im Posteingang der CCU auf und muss folgendermaßen konfiguriert werden. _XXXX_ ist durch die Seriennummer des Gerätes zu ersetzen:

| Kanal | Parameter      | Wert                                         |
| ----- | -------------- | -------------------------------------------- |
| 1     | TOPIC          | shellies/shellyplus1pm-XXXX/status/switch:0  |
| 1     | PATTERN        | {{(parseJSON .).apower}}                     |
| 1     | EXTRACTOR      | TEMPLATE                                     |
| 2     | TOPIC          | shellies/shellyplus1pm-XXXX/status/switch:0  |
| 2     | PATTERN        | {{(parseJSON .).aenergy.total}}              |
| 2     | EXTRACTOR      | TEMPLATE                                     |
| 3     | TOPIC          | shellies/shellyplus1pm-XXXX/status/switch:0  |
| 3     | PATTERN        | {{(parseJSON .).temperature.tC}}             |
| 3     | EXTRACTOR      | TEMPLATE                                     |
| 4     | COMMAND_TOPIC  | shellies/shellyplus1pm-XXXX/command/switch:0 |
| 4     | ON_PAYLOAD     | on                                           |
| 4     | OFF_PAYLOAD    | off                                          |
| 4     | RETAIN         | nicht gesetzt                                |
| 4     | FEEDBACK_TOPIC | shellies/shellyplus1pm-XXXX/status/switch:0  |
| 4     | ON_PATTERN     | "output":true                                |
| 4     | OFF_PATTERN    | "output":false                               |
| 4     | MATCHER        | CONTAINS                                     |

## Anbindung Shelly Plus 1PM (Gen2+ Protokoll)

Alternativ kann auch das Gen2+ Protokoll für die Ansteuerung verwendet werden.
Die meisten Parameter sind identisch zu den obigen. Folgende sind abzuändern:

| Kanal | Parameter      | Wert                                                                                                            |
| ----- | -------------- | --------------------------------------------------------------------------------------------------------------- |
| 4     | COMMAND_TOPIC  | shellies/shellyplus1pm-XXXX/rpc                                                                                 |
| 4     | ON_PAYLOAD     | {"id":0, "src":"shellies/shellyplus1pm-XXXX/rpc-response", "method":"Switch.Set", "params":{"id":0,"on":true}}  |
| 4     | OFF_PAYLOAD    | {"id":0, "src":"shellies/shellyplus1pm-XXXX/rpc-response", "method":"Switch.Set", "params":{"id":0,"on":false}} |
