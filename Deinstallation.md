# Deinstallation

Vor einer Deinstallation sind alle eventuell eingerichteten virtuellen Geräte über die Web-UI des CCU-Jacks oder der CCU zu löschen.

### Deinstallation der virtuellen Geräte

Falls alle virtuellen Geräte und die CCU-Jack Geräteschnittstelle aus der CCU-Projektierung entfernt werden sollen, ist wie folgt vorzugehen:
* Alle virtuellen Geräte über die Web-UI des CCU-Jacks oder der CCU löschen.
* Unterstützung für virtuelle Geräte im CCU-Jack deaktivieren.
* CCU neu starten.
* Das HM-Skript (unten) zum Entfernen der Geräteschnittstelle ausführen.

Skript zum Entfernen der Geräteschnittstelle:
```
var i = dom.GetObject('CCU-Jack');
if (i) {
  WriteLine('Entferne ' # i.ID() # ' ' # i.Name());
  dom.GetObject(ID_INTERFACES).Remove(i);
  dom.DeleteObject(i);
  system.Save();
} 
WriteLine('Skript ausgeführt.');
```
