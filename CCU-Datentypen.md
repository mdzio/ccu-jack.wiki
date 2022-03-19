# Abbildung der CCU-Datentypen

Der Datentyp eines CCU-Datenpunktes kann der Eigenschaft `type` entnommen werden. Anhand der folgenden Tabelle kann der zu nutzende JSON-Datentyp ermittelt werden:

`type`-Eigenschaft | JSON-Datentyp
-------------------|--------------
BOOL               | boolean (z.B. false, true)
ACTION             | boolean (nur true ist sinnvoll)
INTEGER oder ENUM  | number (nur ganzzahlige Werte sind sinnvoll, z.B. 2)
FLOAT              | number (Fließkommazahl, z.B. 0.123)
STRING             | string (z.B. "abc")

Bei den Datentypen INTEGER, ENUM oder FLOAT sollte der zu setzende Wert größer oder gleich der `minimum`-Eigenschaft sein und kleiner oder gleich der `maximum`-Eigenschaft.
