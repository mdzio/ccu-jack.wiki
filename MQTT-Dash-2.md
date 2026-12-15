# <img src="media/mqttdash2-logo.png" width="48" align="center" alt="Logo von MQTT Dash 2"> MQTT Dash 2 mit dem CCU-Jack verwenden

Mit der Android-App [MQTT Dash 2](https://play.google.com/store/apps/details?id=net.routix.mqttdash2) lässt sich das Smart Home auf dem Smartphone anzeigen und bedienen. Die App zeigt dafür Kacheln auf einem Dashboard an. Die Daten liefert der [CCU-Jack](https://github.com/mdzio/ccu-jack): Er ist ein MQTT-Server für die Smart-Home-Zentrale CCU von eQ-3.

**Inhalt**

1. [Voraussetzungen](#1-voraussetzungen)
2. [So sind die Topics aufgebaut](#2-so-sind-die-topics-aufgebaut)
3. [Dashboard anlegen](#3-dashboard-anlegen)
4. [Kacheln anlegen](#4-kacheln-anlegen)
5. [Beispiele für Kacheln](#5-beispiele-für-kacheln)
6. [Wenn etwas nicht funktioniert](#6-wenn-etwas-nicht-funktioniert)

## 1. Voraussetzungen

- Der CCU-Jack ist auf der CCU installiert und gestartet.
- In der [Firewall der CCU](Installation-AddOn) ist der MQTT-Port freigegeben: **8883** für verschlüsselte oder **1883** für unverschlüsselte Verbindungen.
- Das Smartphone erreicht die CCU über das Netzwerk, zum Beispiel im heimischen WLAN.
- Systemvariablen, die angezeigt werden sollen, enthalten in der CCU im Feld _Beschreibung_ das Wort `MQTT` (_Einstellungen_ → _Systemvariablen_). Nur dann sendet der CCU-Jack ihre Werte automatisch. Nach dem Ändern der Beschreibung kann es bis zu 30 Minuten dauern, bis der CCU-Jack sie neu einliest.

## 2. So sind die Topics aufgebaut

Ein _Topic_ ist die Adresse eines Wertes. Der CCU-Jack gibt die Topics fest vor. Sie bestehen aus drei Teilen:

```
device / status / <Seriennr.>/2/STATE
  │        │        │
  │        │        └─ Welcher Wert?  Seriennummer / Kanal / Parameter
  │        └────────── Was tun?       status = anzeigen, set = ändern
  └─────────────────── Woher?         device = Gerät, sysvar = Systemvariable
```

| Wert | Anzeigen | Ändern |
|---|---|---|
| Gerät | `device/status/<Seriennr.>/<Kanal>/<Parameter>` | `device/set/<Seriennr.>/<Kanal>/<Parameter>` |
| Virtuelles Gerät des CCU-Jacks | `virtdev/status/<Seriennr.>/<Kanal>/<Parameter>` | `virtdev/set/<Seriennr.>/<Kanal>/<Parameter>` |
| Systemvariable | `sysvar/status/<ISE-ID>` | `sysvar/set/<ISE-ID>` |
| Programm | – | `program/set/<ISE-ID>` (`true` startet das Programm) |

Die _ISE-ID_ ist die interne Nummer, unter der die CCU eine Systemvariable oder ein Programm führt.

**Das passende Topic finden:** Im Browser `http://<IP-Adresse der CCU>:2121/ui` öffnen und im _Navigator_ den gewünschten Datenpunkt auswählen. Unter _mqttStatusTopic_ und _mqttSetTopic_ stehen die fertigen Topics zum Kopieren. Fehlt _mqttSetTopic_, kann der Wert nur gelesen werden.

**Was gesendet wird:** Der CCU-Jack verschickt jeden Wert zusammen mit Zusatzangaben im JSON-Format:

```json
{"v": 5836, "ts": 1183228800000, "s": 0}
```

`v` ist der eigentliche Wert, `ts` der Zeitstempel und `s` der Status. Damit die App nur den Wert anzeigt, wird bei jeder Kachel mit Topic als JSON-Pfad **`$.v`** eingetragen. Beim Ändern genügt dagegen der reine Wert, zum Beispiel `true` oder `2`.

## 3. Dashboard anlegen

Nach dem Start zeigt die App die Übersicht aller Dashboards. Mit **+** oben rechts wird ein neues Dashboard angelegt.

<img src="media/mqttdash2-dashboard-uebersicht.png" width="300" alt="Dashboard-Übersicht mit zwei Dashboards und dem Plus-Symbol oben rechts">

Im nächsten Fenster wird die Verbindung zum CCU-Jack eingerichtet:

| Feld | Eintrag |
|---|---|
| Default | Einschalten, wenn die App dieses Dashboard beim Start automatisch verbinden soll. Sinnvoll, wenn es nur eines gibt. |
| Keep screen on … | Der Bildschirm bleibt an, solange das Dashboard verbunden ist. |
| Allow metrics management | Muss an sein, um Kacheln anzulegen und zu ändern. Später ausschalten, um versehentliche Änderungen zu verhindern. |
| Name | Frei wählbarer Name des Dashboards |
| Address | IP-Adresse der CCU |
| Port | `8883` mit Verschlüsselung, `1883` ohne |
| Enable connection encryption | Bei Port 8883 einschalten, bei Port 1883 ausschalten |
| This broker uses self-signed … | Einschalten, wenn der CCU-Jack sein automatisch erzeugtes Zertifikat verwendet. Die App vertraut dem Zertifikat dann ungeprüft. |
| User name, User password | Benutzer und Passwort, wie im CCU-Jack eingerichtet |
| Client ID | Beliebiger Name, der **auf jedem Gerät und in jedem Dashboard anders** sein muss |
| Tile size | Größe der Kacheln |
| Metrics columns count … | Anzahl der Spalten im Hoch- und Querformat (`0` = automatisch) |

Zum Schluss oben rechts auf das **Disketten-Symbol** tippen, um zu speichern.

<img src="media/mqttdash2-dashboard-konfigurieren-gesamt.png" width="300" alt="Alle Einstellungen eines Dashboards">

## 4. Kacheln anlegen

Ein Tipp auf das Dashboard in der Übersicht öffnet es. Mit **+** oben rechts wird eine neue Kachel angelegt. Die App nennt Kacheln _Metrics_.

<img src="media/mqttdash2-dashboard-ansicht.png" width="300" alt="Dashboard mit verschiedenen Kacheln und dem Plus-Symbol oben rechts">

Danach fragt die App unter _Choose type_ nach der Kachelart:

<img src="media/mqttdash2-kachelarten.png" width="300" alt="Auswahl der Kachelart: Text, Switch/button, Range/progress, Multi choice, Image und Color">

Welche Kachelart passt, hängt vom Datentyp ab. _Color_ ist für Farbwerte gedacht und wird in dieser Anleitung nicht verwendet.

| Ich möchte … | Datentyp in der CCU | Kachelart in der App | Beispiel |
|---|---|---|---|
| einen Verlauf als Grafik sehen | – | Image | [5.1](#51-grafik-des-ccu-historian-anzeigen) |
| einen Zustand sehen (offen/zu) | Logikwert, Alarm | Switch/button | [5.2](#52-binärwert-anzeigen) |
| aus mehreren Möglichkeiten wählen | Werteliste | Multi choice | [5.3](#53-mehrfachauswahl) |
| einen Messwert sehen | Zahl | Range/progress | [5.4](#54-messwert-anzeigen) |
| etwas ein- und ausschalten | Logikwert | Switch/button | [5.5](#55-aktor-bedienen) |
| einen Text sehen und ändern | Zeichenkette | Text | [5.6](#56-textvariable-bedienen) |

Diese Felder kommen in fast allen Kacheln vor:

| Feld | Eintrag |
|---|---|
| Name | Überschrift der Kachel |
| Topic (sub) | Das `status`-Topic: Von hier kommt der angezeigte Wert. |
| Extract from JSON path | Immer `$.v` |
| Enable publishing | Einschalten, wenn die Kachel den Wert auch ändern soll. Für eine reine Anzeige ausgeschaltet lassen. |
| Topic (pub) | Das `set`-Topic: Hierhin wird der neue Wert gesendet. Nicht leer lassen, da sich beim CCU-Jack `status` und `set` unterscheiden. |
| Update metric on publish immediately | Ausgeschaltet lassen. Dann zeigt die Kachel erst den Wert an, den die CCU bestätigt hat. |
| Enable intermediate state | Einschalten. Ein drehendes Symbol zeigt an, dass die App auf die Bestätigung wartet. |
| QoS | Übertragungssicherheit: `0` = höchstens einmal, `1` = mindestens einmal, `2` = genau einmal. |
| Retained | Ausgeschaltet lassen. Sonst speichert der MQTT-Server den Schaltbefehl dauerhaft. |
| Blink tile … | Optional: Bedingung, bei der die Kachel blinkt, zum Beispiel `val < 1000` |

Die Schaltflächen _On Receive_, _On Display_ und _On Tap_ sind für eigene JavaScript-Programme gedacht und werden hier nicht benötigt. Auch Kacheln werden mit dem **Disketten-Symbol** gespeichert.

## 5. Beispiele für Kacheln

### 5.1 Grafik des CCU-Historian anzeigen

Der [CCU-Historian](https://github.com/mdzio/ccu-historian) zeichnet Werte der CCU auf und stellt sie als Grafik bereit. Die Kachel lädt diese Grafik direkt von dort. MQTT ist nicht beteiligt, deshalb gibt es hier kein Topic.

| Feld | Eintrag |
|---|---|
| Kachelart (_Choose type_) | Image |
| Bildquelle | _Download image from a static URL (MQTT not involved)_ |
| Image URL | Adresse der Grafik (siehe unten) |
| Refresh interval | Abstand in Sekunden, in dem das Bild neu geladen wird, hier `180` (3 Minuten) |
| Open this URL when image tapped | Optional: Seite, die beim Antippen geöffnet wird |

Die Adresse der Grafik ist so aufgebaut:

```
http://<IP-Adresse>:<Port>/query/trend?w=400&h=800&b=-1D&dp1=10&dp2=12
```

`w` und `h` sind Breite und Höhe in Pixeln, `b` ist der Beginn des Zeitraums (`-1D` = vor einem Tag). `dp1`, `dp2` usw. sind die Historian-IDs der Datenpunkte. Am besten die Adresse zuerst im Browser ausprobieren. Weitere Möglichkeiten beschreibt das [Handbuch des CCU-Historian](https://github.com/mdzio/ccu-historian/wiki).

<img src="media/mqttdash2-anzeige-ccu-historian-grafik.png" width="300" alt="Einstellungen der Kachel Heizung mit einer Grafik des CCU-Historian">

### 5.2 Binärwert anzeigen

Ein Binärwert kennt nur zwei Zustände. Im Beispiel zeigt ein Schloss an, ob die Außenhülle des Hauses offen oder geschlossen ist.

| Feld | Eintrag |
|---|---|
| Kachelart (_Choose type_) | Switch/button |
| Topic (sub) | `sysvar/status/15679` |
| Extract from JSON path | `$.v` |
| Enable publishing | aus, da nur angezeigt wird |
| On | `true`, dazu das geöffnete Schloss |
| Off | `false`, dazu das geschlossene Schloss |

Durch Antippen der Symbole und der Farbfelder darunter lassen sich Symbol und Farbe für jeden Zustand auswählen, zum Beispiel Rot für „offen“.

<img src="media/mqttdash2-anzeige-binaerwert.png" width="300" alt="Einstellungen der Kachel Außenhülle mit Schloss-Symbolen">

### 5.3 Mehrfachauswahl

Diese Kachel passt zu Systemvariablen vom Typ _Werteliste_. Im Beispiel wird damit ausgewählt, wie die Rollläden im Erdgeschoss fahren sollen.

| Feld | Eintrag |
|---|---|
| Kachelart (_Choose type_) | Multi choice |
| Topic (sub) | `sysvar/status/2736` |
| Extract from JSON path | `$.v` |
| Enable publishing | an |
| Topic (pub) | `sysvar/set/2736` |
| Options | Eine Zeile für jede Auswahlmöglichkeit |

Die CCU überträgt bei einer Werteliste nicht den Text, sondern eine **Nummer, die bei 0 beginnt**. Mit _Add option_ wird jeder Nummer ein Text zugeordnet. Die Reihenfolge muss der Werteliste in der CCU entsprechen:

| Wert | Text |
|---|---|
| `0` | alle runter |
| `1` | alle hoch |
| `2` | alle runter a. Terrasse |
| `3` | Sonnenschutz |

<img src="media/mqttdash2-anzeige-mehrfachauswahl.png" width="300" alt="Einstellungen der Kachel Rollladen EG mit vier Auswahlmöglichkeiten">

### 5.4 Messwert anzeigen

Diese Kachel zeigt eine Zahl zusammen mit einem Ring, der sich je nach Wert füllt. Im Beispiel ist es der Füllstand einer Zisterne.

| Feld | Eintrag |
|---|---|
| Kachelart (_Choose type_) | Range/progress |
| Topic (sub) | `sysvar/status/14429` |
| Extract from JSON path | `$.v` |
| Enable publishing | aus, da nur angezeigt wird |
| Min, Max | Wert bei leerem und bei vollem Ring, hier `0` und `6000` |
| Prefix, Postfix | Text vor und hinter der Zahl, hier die Einheit `l` für Liter |
| Precision | Anzahl der Nachkommastellen, hier `0` |
| Display payload value instead of percentage | An: Der Messwert wird angezeigt (5836 l). Aus: Es wird der Prozentwert angezeigt. |
| Progress color | Farbe des Rings |

<img src="media/mqttdash2-anzeige-messwert.png" width="300" alt="Einstellungen der Kachel Zisternenfüllstand">

### 5.5 Aktor bedienen

Ein Aktor ist ein Gerät, das etwas schaltet. Im Beispiel schaltet die Kachel eine Zisternenpumpe beim Antippen ein und aus. Gleichzeitig zeigt sie den aktuellen Zustand an.

| Feld | Eintrag |
|---|---|
| Kachelart (_Choose type_) | Switch/button |
| Topic (sub) | `device/status/<Seriennr.>/2/STATE` |
| Extract from JSON path | `$.v` |
| Enable publishing | an |
| Topic (pub) | `device/set/<Seriennr.>/2/STATE` |
| On | `true`, dazu ein Kästchen mit Haken |
| Off | `false`, dazu ein leeres Kästchen |

Für `<Seriennr.>` wird die Seriennummer des eigenen Geräts eingesetzt, `2` ist der Kanal und `STATE` der Schaltzustand. Die CCU schreibt Seriennummer und Kanal mit Doppelpunkt (`<Seriennr.>:2`), im Topic steht stattdessen ein `/`.

<img src="media/mqttdash2-bedienung-aktor.png" width="300" alt="Einstellungen der Kachel Zisternenpumpe">

### 5.6 Textvariable bedienen

Diese Kachel zeigt den Text einer Systemvariablen vom Typ _Zeichenkette_ an. Nach dem Antippen kann ein neuer Text eingegeben werden. Im Beispiel sind es die Laufzeiten der Bewässerung in Sekunden, getrennt durch Kommas.

| Feld | Eintrag |
|---|---|
| Kachelart (_Choose type_) | Text |
| Topic (sub) | `sysvar/status/20854` |
| Extract from JSON path | `$.v` |
| Enable publishing | an |
| Topic (pub) | `sysvar/set/20854` |
| Prefix, Postfix | Optional: Text vor und hinter dem Wert |
| Main text size, Main text color | Größe und Farbe des Textes. Für lange Texte eignet sich _Small_. |

> **Hinweis:** Besteht der neue Text nur aus einer einzelnen Zahl oder aus `true` oder `false`, muss er in Anführungszeichen eingegeben werden, zum Beispiel `"300"`. Sonst hält der CCU-Jack ihn nicht für einen Text und die Änderung wird nicht übernommen. Eine Liste wie `300,300,300` funktioniert ohne Anführungszeichen.

<img src="media/mqttdash2-bedienung-textvariable.png" width="300" alt="Einstellungen der Kachel Bewässerungszeiten">

## 6. Wenn etwas nicht funktioniert

| Problem | Mögliche Ursache |
|---|---|
| Keine Verbindung | IP-Adresse, Benutzer und Passwort prüfen. Passt der Port zur Verschlüsselung (8883 mit, 1883 ohne)? Ist er in der Firewall der CCU freigegeben? |
| Verbindung bricht immer wieder ab | Die Client ID wird doppelt verwendet, zum Beispiel auf einem zweiten Smartphone. |
| Kachel einer Systemvariablen bleibt leer | In der Beschreibung der Systemvariablen fehlt das Wort `MQTT`, oder der CCU-Jack hat sie noch nicht neu eingelesen. |
| Kachel zeigt `{"v":…}` statt des Wertes | Der JSON-Pfad `$.v` fehlt. |
| Wert wird angezeigt, lässt sich aber nicht ändern | _Enable publishing_ ist aus, oder bei _Topic (pub)_ steht nicht das `set`-Topic. |
| Taster von Homematic IP meldet nichts | Er muss in mindestens einem CCU-Programm vorkommen, notfalls in einem ohne Funktion. |

## Weitere Informationen

- [Web-basierte Benutzerschnittstelle (Navigator)](Web-UI)
- [Topics und Nachrichtenformat des MQTT-Servers](MQTT-Server)
