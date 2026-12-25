# BitNeryvo · RNG measurement report

Crystallwallet UG (haftungsbeschränkt) · TEDDYSOLUTIONS

## Deutsch

Am 1. Dezember 2026 haben wir erstmals Rohdaten des Hardware-Zufallszahlengenerators auf einer separaten Laborplatine aufgezeichnet. Unser Bericht beschreibt diese Messung und ihre explorative Auswertung.

- [Bericht lesen](reports/2026-12-01/REPORT-DE.md)
- [Bericht als PDF](reports/2026-12-01/BitNeryvo-RNG-DE.pdf)

Mit dieser Messung haben wir weder 256 Bit physikalische Entropie nachgewiesen noch die gesamte Firmware freigegeben.

## English

On 1 December 2026 we recorded our first raw sample from the hardware random number generator on a separate laboratory board. Our report describes that measurement and our exploratory analysis.

- [Read the report](reports/2026-12-01/REPORT-EN.md)
- [Download the PDF](reports/2026-12-01/BitNeryvo-RNG-EN.pdf)

This measurement establishes neither 256 bits of physical entropy nor approval of the full firmware.

## Measurement record

[Messdaten und Datensatz-Hashes / Measurement record and dataset hashes](reports/2026-12-01/EVIDENCE.json) · [Dateiprüfsummen / File checksums](reports/2026-12-01/SHA256SUMS.txt)

**Deutsch** · Für die deutsche PDF vergleiche ich die Ausgabe des ersten Befehls mit der Zeile für `BitNeryvo-RNG-DE.pdf` in `SHA256SUMS.txt`. Die Datensatz-Hashes in `EVIDENCE.json` beziehen sich auf die Messdaten.

**English** · For the English PDF I compare the second command’s output with the `BitNeryvo-RNG-EN.pdf` entry in `SHA256SUMS.txt`. The dataset hashes in `EVIDENCE.json` refer to the measurement data.

```powershell
Get-FileHash .\BitNeryvo-RNG-DE.pdf -Algorithm SHA256
Get-FileHash .\BitNeryvo-RNG-EN.pdf -Algorithm SHA256
```

[Crystallwallet](https://crystallwalletug.com/) · [About TEDDYSOLUTIONS](https://crystallwalletug.com/about-us/)

© 2026 Crystallwallet UG (haftungsbeschränkt) · TEDDYSOLUTIONS
