# PHX Terminal 1.1 · Build 10

## What's new

- Website display and device monitoring now run independently. The terminal can keep displaying a website while monitoring a separate PLC or network device.
- Choose ICMP, TCP or HTTP(S). Set the interval, timeout, failure limit, startup delay and shutdown delay.
- A successful device check clears consecutive failures and cancels a pending shutdown. A missing or changed local connection also cancels the countdown.
- Diagnostics now have separate website, monitoring and system sections. Support can include a diagnostic snapshot in an email draft.

## Neu

- Website-Anzeige und Geräteüberwachung laufen unabhängig. Das Terminal kann eine Website anzeigen und gleichzeitig eine separate SPS oder ein anderes Netzwerkgerät prüfen.
- ICMP, TCP oder HTTP(S) stehen zur Auswahl. Prüfintervall, Zeitlimit, Fehlergrenze, Start- und Abschaltverzögerung sind einstellbar.
- Eine erfolgreiche Geräteprüfung setzt den Fehlerzähler zurück und bricht eine ausstehende Abschaltung ab. Fehlendes oder gewechseltes lokales Netz bricht den Countdown ebenfalls ab.
- Die Diagnose enthält getrennte Bereiche für Website, Geräteüberwachung und System. Ein Support-E-Mail-Entwurf kann eine Momentaufnahme der Diagnose enthalten.

## Installation and updates / Installation und Updates

- Android 12+ (API 31+). Package / Paket `de.phx.terminal`. Release asset / APK-Datei `PHX-Terminal.apk`. See / Siehe [Installation](INSTALLATION.md).
- Existing explicit HTTP checks retain their settings in a signature-compatible update. Previous implicit website-based shutdown requires explicit configuration. / Explizite HTTP-Prüfungen behalten bei einem signaturkompatiblen Update ihre Einstellungen. Eine frühere implizite Website-Abschaltung muss ausdrücklich neu eingerichtet werden.
- Test builds with debug certificates require a one-time transition to a production installation. / Test-Builds mit Debug-Zertifikat benötigen eine einmalige Umstellung auf die Produktionsinstallation.

## Known limitations / Bekannte Einschränkungen

- Root shutdown and Android Home behavior vary by firmware. / Root-Abschaltung und Android-Startbildschirm hängen von der Firmware ab.
- Monitoring runs while PHX Terminal is in the foreground, including its settings. / Die Überwachung läuft bei PHX Terminal im Vordergrund, einschließlich der Einstellungen.
- A failed ping or health check does not establish a PLC's operating state. / Eine fehlgeschlagene Prüfung gibt den tatsächlichen SPS-Betriebszustand nicht an.


## Production signature / Produktionssignatur

APK SHA-256: `8ddf09b6f21baabc4d4c5b966f2752806954e90088c7a673d1ceee36dfe0e851`

Signing certificate SHA-256 / Signaturzertifikat: `acb0027c4a20886dfbfeb08c78a94ac03d8f289b51a358f6e48cd66e6ece3e00`
