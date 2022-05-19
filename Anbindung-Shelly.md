# Anbindung von Shelly-Geräten

## Allgemeine Konfiguration der CCU

Dafür wird auf die [Installationsbeschreibung des CCU-Jacks](Installation-AddOn) verweisen.

## Allgemeine Konfiguration des CCU-Jacks

Im CCU-Jack müssen als erstes die virtuellen Geräte aktiviert werden. Nach der Aktivierung muss ein Neustart der CCU durchgeführt werden:

![Allgemeine CCU-Jack-Konfiguration](media/shelly-ccujack-common.png)

Für die Shelly-Geräte sollte noch ein separater Benutzer im CCU-Jack angelegt werden.

## Allgemeine Konfiguration der Shelly-Geräte

Auf anzubindenden Shelly-Geräten ist der CCU-Jack als MQTT-Server einzustellen. Die Cloud-Funktionalität der Geräte wird dadurch deaktiviert. Als Adresse muss die IP-Adresse der CCU eingetragen werden:

![Allgemeine Shelly-Konfiguration](media/shelly-common.png)

## Anbindung Shelly Dimmer 1/2

Für die Anbindung muss ein virtuelles Gerät mit einem _MQTT Dimmmer_-Kanal angelegt werden.

Der virtuelle Kanal ist auf der CCU folgendermaßen einzustellen:

| Parameter      | Wert                                                                         | Bemerkungen                                                   |
| -------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------- |
| RANGE_MIN      | 0.0                                                                          |                                                               |
| RANGE_MAX      | 100.0                                                                        |                                                               |
| COMMAND_TOPIC  | shellies/shellydimmer-_Seriennr._/light/0/command                            | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| RETAIN         | _Gesetzt_                                                                    |                                                               |
| TEMPLATE       | {{if eq . 0.0}}{"turn":"off"}{{else}}{"brightness":{{.}},"turn":"on"}{{end}} |                                                               |
| FEEDBACK_TOPIC | shellies/shellydimmer-_Seriennr._/light/0/status                             | _Seriennr._ ist mit der Seriennummer des Gerätes zu ersetzen. |
| PATTERN        | {{with parseJSON .}}{{if .ison}}{{.brightness}}{{else}}0{{end}}{{end}}       |                                                               |
| EXTRACTOR      | _TEMPLATE_                                                                   |                                                               |
| REGEXP_GROUP   | 0                                                                            | Nicht relevant                                                |

Die Geräteoberfläche in der CCU entspricht der eines realen HM-Dimmers.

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

Kanal | Topic
------|------
Wirkleistung Phase 1 | shellies/shellyem3-_Seriennr._/emeter/0/power
Blindleistung Phase 1 | shellies/shellyem3-_Seriennr._/emeter/0/reactive_power
Spannung Phase 1 | shellies/shellyem3-_Seriennr._/emeter/0/voltage
Wirkleistung Phase 2 | shellies/shellyem3-_Seriennr._/emeter/1/power
Blindleistung Phase 2 | shellies/shellyem3-_Seriennr._/emeter/1/reactive_power
Spannung Phase 2 | shellies/shellyem3-_Seriennr._/emeter/1/voltage
Wirkleistung Phase 3 | shellies/shellyem3-_Seriennr._/emeter/2/power
Blindleistung Phase 3 | shellies/shellyem3-_Seriennr._/emeter/2/reactive_power
Spannung Phase 3 | shellies/shellyem3-_Seriennr._/emeter/2/voltage

Bei Kanal 10 handelt es sich um einen Schaltaktor. Er ist folgendermaßen zu konfigurieren:


![Shelly EM3 Schaltaktor](media/shelly-em3-switch.png)

Liste der Topics für den Kanal 10 (Schaltaktor):

Parameter | Topic
----------|------
COMMAND_TOPIC | shellies/shellyem3-_Seriennr._/relay/0/command
FEEDBACK_TOPIC | shellies/shellyem3-_Seriennr._/relay/0

Die Geräteoberfläche sieht dann in der CCU folgendermaßen aus:

![Shelly EM3 Gerätebedienung](media/shelly-em3-virtdev-3.png)

Hinweis: Alle analogen Eingänge werden mit der Bezeichnung _Eingangsspannung_ angezeigt, bzw. der Kanalparameter heißt immer _VOLTAGE_. Dies ist dadurch bedingt, dass die virtuellen Kanäle von einem realen HmIP-MIO16-PCB abgeleitet wurden. Dadurch wird die höchste Kompatibilität zur CCU-Software erreicht.
