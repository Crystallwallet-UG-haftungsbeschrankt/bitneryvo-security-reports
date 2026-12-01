# BitNeryvo - Erste erfolgreiche RNG-Messung

**1. Dezember 2026**

## Rohdatenaufnahme auf der Laborplatine

Die erste vollständige Aufnahme des Hardware-Zufallszahlengenerators gelang auf einer separaten Laborplatine. Das Laborprogramm lief im Arbeitsspeicher. Es erfasste im Modus RAW100_STREAM 1.000.128 Rohbits in 125.016 Byte. Die Aufnahme enthielt 511.989 Nullbits und 488.139 Einsbits. Sie wies keine verworfenen Proben, keine gemeldeten Fehlerflags und keine wiederholten 192-Bit-Blöcke aus. Am PC wurden Prüfsummen und Probenzähler aus den Aufnahmedaten separat berechnet und mit dem Messprotokoll verglichen.

Im Rohdatenmodus waren die internen Health-Tests und die interne Aufbereitung des Zufallszahlengenerators umgangen. Der Sammler prüfte weiterhin Status, Konfiguration, Datenmenge und Zeitlimits.

## Explorative Auswertung

Bei der Auswertung dieser Aufnahme mit dem offiziellen NIST-Non-IID-Werkzeug lieferte der Kompressionsschätzer den niedrigsten Wert von H_original = 0,793137 Bit pro Rohprobe.

Für eine Quellenqualifizierung nach NIST SP 800-90B fehlen unter anderem die Bestätigung der physikalischen Probenreihenfolge, ein Quellenmodell, echte Neustartserien und die Bewertung von Betriebsbedingungen und Konditionierung. Die Zuordnung der Rohproben zum Produktionspfad ist noch unbestätigt. Diese einzelne Aufnahme liefert eine explorative Schätzung und belegt keine 256 Bit physikalische Min-Entropie für die 32-Byte-Wallet-Ausgabe.

## Öffentliche Referenzen

- [NIST SP 800-90B zu Entropiequellen](https://doi.org/10.6028/NIST.SP.800-90B)
- [NIST-Werkzeug zur Entropiebewertung nach SP 800-90B](https://github.com/usnistgov/SP800-90B_EntropyAssessment)

Die Messwerte stammen aus dem Laborprotokoll vom 1. Dezember 2026.

© 2026 Crystallwallet UG (haftungsbeschränkt) · TEDDYSOLUTIONS
