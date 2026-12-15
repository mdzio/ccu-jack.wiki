# Android-Apps

### _MQTT Dash 2_

Mit der kostenlosen Android App [MQTT Dash 2 (IoT, Smart Home)](https://play.google.com/store/apps/details?id=net.routix.mqttdash2&hl=de_DE) können Dashboards erstellt und über den CCU-Jack an die CCU angebunden werden. Die Einrichtung ist in einer bebilderten Anleitung beschrieben: [MQTT Dash 2 mit dem CCU-Jack verwenden](MQTT-Dash-2)

### _HTTP Request Shortcuts_

CCU-Jack ermöglicht der ebenfalls kostenlosen Android App [HTTP Request Shortcuts](https://play.google.com/store/apps/details?id=ch.rmy.android.http_shortcuts&hl=de_DE) einfachen Zugriff auf die Datenpunkte der CCU. So können beispielsweise Geräte direkt vom Home-Screen geschaltet werden. Im Folgenden werden zwei Beispiele gezeigt.

![Übersicht](media/httpshortcuts_overview.png)

## Aktor ein-/ausschalten

In diesem Beispiel wird gezeigt, wie eine Lampe ein- und ausgeschaltet werden kann.

### Variable anlegen

![Variable anlegen 1](media/httpshortcuts_1_var.png)

### Shortcut anlegen

![Shortcut anlegen 1](media/httpshortcuts_1_create.png)

### Allgemeine Einstellungen

In der Web-UI der CCU kann unter _Einstellungen_ → _Geräte_ die Seriennummer des Kanals ermittelt werden. Der `:` in der Seriennummer muss duch `/` ersetzt werden. Der Parametername ist beispielsweise  _STATE_ bei einem Schaltaktor oder _LEVEL_ bei einem Rollladenaktor.

![Allgemeine Einstellungen 1](media/httpshortcuts_1_pref.png)

### Request Body

![Request Body 1](media/httpshortcuts_1_reqbody.png)

## Systemvariable lesen

In diesem Beispiel wird gezeigt, wie eine Systemvariable ausgelesen und der Wert in einem Dialog angezeigt werden kann.

### Shortcut anlegen

![Shortcut anlegen 2](media/httpshortcuts_2_create.png)

### Allgemeine Einstellungen

Die ISE-ID der Systemvariablen (hier 14429) kann über die Adresse `http://a.b.c.d:2121/sysvar` (a.b.c.d durch die IP der CCU ersetzen) mit einem Web-Browser ermittelt werden.

![Allgemeine Einstellungen 2](media/httpshortcuts_2_pref.png)

### Aktion nach Request-Ausführung

Über JavaScript wird hier aus der VEAP-Antwort ein JSON-Objekt erstellt. Dieses besitzt in der Eigenschaft `v` den aktuellen Wert der Systemvariablen. Der Wert wird dann in einem Dialog angezeigt.

![Aktion nach Request-Ausführung 2](media/httpshortcuts_2_action.png)

