# Web-basierte Benutzerschnittstelle

Die web-basierte Benutzerschnittstelle des CCU-Jacks ist über die Adressen `http://<host>:2121/ui` und `https://<host>:2122/ui` zu erreichen. `<host>` ist durch den Rechnernamen oder die IP-Adresse des Rechners zu ersetzen, auf dem CCU-Jack gestartet worden ist. Wenn es der lokale Rechner ist, kann auch `localhost` verwendet werden.

Mit Hilfe des Navigators können alle verfügbaren Datenpunkte erkundet werden:

![Navigator](media/web-ui-navigator.png)

Bei Variablen wird ebenfalls der Wert angezeigt und aktuell gehalten:

![Navigator mit Variable](media/web-ui-navigator-var.png)

Durch Klick auf das Stift-Symbol kann der Wert eines Datenpunktes geändert werden:

![Wert setzen](media/web-ui-navigator-set.png)

Variablen können für die Überwachung ausgewählt werden. Es werden in Echtzeit die aktuellen Werte angezeigt und Wertänderungen hervorgehoben:

![Überwachung](media/web-ui-watcher.png)

Für eine nahtlose Integration in die Logik-Schicht der CCU (ReGaHss) unterstützt der CCU-Jack *virtuelle Geräte*:

![Virtuelle Geräte](media/web-ui-virtualdevices.png)

Die wichtigsten Konfigurationsoptionen des CCU-Jacks können über die Web-Oberfläche geändert werden:

![Konfiguration](media/web-ui-config.png)

Die Diagnoseseite hilft bei der Fehlersuche weiter:

![Diagnose](media/web-ui-diagnostics.png)
