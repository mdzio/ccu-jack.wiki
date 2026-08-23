# CCU-Dateitransfer und Konsolenzugriff

## Aktivierung des SSH-Zugangs auf der CCU

In der Web-UI der CCU unter _Einstellungen_ → _Systemsteuerung_ die Schaltfläche _Sicherheit_ betätigen. 

Im folgenden Dialog SSH aktivieren und ein sicheres Passwort einstellen:
![SSH-Einstellungen](media/ccu-ssh.png)

## Dateitransfer mit WinSCP

Unter MS Windows kann der Dateitransfer mit dem Programm [WinSCP](https://winscp.net/eng/download.php) erfolgen.

Folgende Verbindungseinstellungen sind zu wählen:

![WinSCP-Einstellungen](media/ccu-filetransfer-winscp.png)

Danach wird auf einer Seite das lokale Dateisystem und auf der anderen Seite das Dateisystem der CCU angezeigt:

![WinSCP-Fenster](media/ccu-filetransfer-winscp-2.png)

Verzeichnisse können nun ausgewählt und Dateien zwischen den Systemen transferiert werden.

## Konsolenzugriff

Unter MS Windows kann der Konsolenzugriff mit dem Programm [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) erfolgen.

Folgende Verbindungseinstellungen sind zu wählen:

![PuTTY-Einstellungen](media/ccu-console-putty.png)

Die Verbindungseinstellungen können als _Session_ gespeichert werden. Mit der Schaltfläche _Open_ wird die Verbindung hergestellt. Als Login-Name ist _root_ anzugeben:

![PuTTY-Konsole](media/ccu-console-putty-2.png)

Auf der Linux-Konsole der CCU3 können die üblichen Linux-Befehle verwendet werden. In folgender Tabelle sind einige häufig verwendete Befehle zu finden:

Befehl                                | Funktion
--------------------------------------|----------------------------------------------
**cd** _Verzeichnispfad_              | Wechsel des aktuellen Verzeichnisses
**ls**                                | Inhalt des aktuellen Verzeichnisses auflisten
**cat** _Dateipfad_                   | Inhalt einer Textdatei (z.B. Log-Datei) ausgeben
**tail** -f _Dateipfad_               | Ende einer Log-Datei verfolgen (Abbruch mit Strg-C)
**vi** _Dateipfad_                    | [Vorinstallierter Texteditor VI](https://de.wikipedia.org/wiki/Vi) (z.B. für Konfigurationsdateien)

Besondere Befehle für die CCU3/[OpenCCU](https://openccu.de):

Befehl                                | Funktion
--------------------------------------|----------------------------------------------
**mount -o remount,rw /**             | Schreibschutz vom Hauptdateisystem entfernen

## Texteditor VI

Mit dem Kommando **vi** _Dateipfad_ kann ein einfacher Texteditor auf der Konsole gestartet werden. Der Texteditor startet im Kommandomodus. Erst nach Auswahl eines Kommandos kann z.B. Text eingefügt werden. Der Kommandomodus wird mit ESC erneut aktiviert.

In folgender Tabelle sind einige häufig verwendete Kommandos zu finden:

Kommando/Taste                        | Funktion
--------------------------------------|----------------------------------------------
i                                     | Text vor dem Cursor eingeben
A                                     | Text an die Zeile anhängen
x                                     | Zeichen ausschneiden/löschen
dd                                    | Zeile ausschneiden/löschen
_n_ dd                                | _n_ Zeilen ausschneiden/löschen
yy                                    | Zeile kopieren
_n_ yy                                | _n_ Zeilen kopieren
p                                     | Ablage hinter Cursor einfügen
P                                     | Ablage vor Cursor einfügen
u                                     | Letzte Änderung zurücknehmen
U                                     | Zeile wiederherstellen
J                                     | Zwei Zeilen zusammen fassen
r                                     | Überschreibe Zeichen
R                                     | Überschreibe bis ESC
0 (Null)                              | Zeilenanfang
$                                     | Zeilenende
_n_ G                                 | Gehe zu Zeile _n_
/ _Suchmuster_                        | Suche nach dem _Suchmuster_
n                                     | Nächste Fundstelle
N                                     | Vorherige Fundstelle
: / _Suchmuster_ / _Text_ /           | Ersetze _Suchmuster_ durch _Text_ einmal in der Zeile
: / _Suchmuster_ / _Text_ / g         | Ersetze _Suchmuster_ durch _Text_ in der ganzen Zeile
: % / _Suchmuster_ / _Text_ / g       | Ersetze _Suchmuster_ durch _Text_ in allen Zeilen
.                                     | Letzten Befehl wiederholen
:q!                                   | Beenden ohne Speichern
:wq                                   | Beenden mit Speichern

Bei dem _Suchmuster_ handelt es sich um einen [regulären Ausdruck](https://www-user.tu-chemnitz.de/~hot/VIM/VIM/regexp.html).
