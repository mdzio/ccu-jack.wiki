# Beschreibung der VEAP-Dienste/REST-API

Für den Zugriff auf die Datenpunkte wird das [Very Easy Automation Protocol](https://github.com/mdzio/veap) vom CCU-Jack implementiert.

Mit dem [Kommandozeilenwerkzeug CURL](https://curl.haxx.se), das praktisch für alle Betriebssysteme und Plattformen verfügbar ist, können alle VEAP-Dienste (z.B. Datenpunkte lesen und setzen) des CCU-Jacks genutzt werden. Die Beschreibung ist auf einer [eigenen Seite](CURL) zu finden.

Die Abbildung der CCU-Datentypen auf JSON ist [ebenfalls auf einer eigenen Seite](CCU-Datentypen) zu finden.

### Vereinfachter Zugriff

Für HTTP-Clients mit eingeschränkter Funktionalität, werden _zusätzlich_ folgende Vereinfachungen unterstützt: 

Das Schreiben eines Datenpunktes kann zusätzlich durch ein HTTP-GET mit dem URL-Parameter `writepv` erfolgen.

Beispiele: 

Die nötigen Datenpunktadressen können über den [Navigator des CCU-Jacks](Web-UI) ermittelt werden.
```
GET /number_datapoint/~pv?writepv=123.456
GET /boolean_datapoint/~pv?writepv=true
GET /string_datapoint/~pv?writepv="ABC+abc"
```
(Hinweis: In URL-Parametern das Pluszeichen für ein Leerzeichen verwenden.)

Zudem kann der aktuelle Datenpunktwert als reiner Text abgefragt werden, sodass eine Dekodierung von JSON nicht mehr nötig ist. Der Zeitstempel und der Status werden in diesem Fall nicht zurückgegeben.

Beispiele:
Anfrage | Ergebnis
--------|---------
GET /number_datapoint/~pv?format=simple | 123.456
GET /boolean_datapoint/~pv?format=simple | true
GET /string_datapoint/~pv?format=simple | ABC abc
