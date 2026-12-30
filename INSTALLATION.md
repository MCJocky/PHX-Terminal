# Installation and setup / Installation und Einrichtung

## English

1. Download `PHX-Terminal.apk` from the official [releases](https://github.com/MCJocky/PHX-Terminal/releases) and compare its SHA-256 with the checksum attached to that release. Android may ask you to allow installation from your browser or file manager.
2. Open **Settings → General**, set the website URL (for example `https://kiosk.example.com/display`), use **Test website**, then save. From the terminal, swipe in from the left grip or use the Android Back key to open settings.
3. Under **Monitoring**, choose a separate target if you want to monitor a network device. ICMP takes a host or IP address, TCP takes a host and a port, and HTTP(S) takes a complete URL. Example values are `controller.example.net`, TCP port `443` or `https://controller.example.net/health`. Replace these placeholders with your own endpoints. Test the connection and save.
4. Under **Power**, inspect root status and choose startup and shutdown delays. Enable automatic shutdown only after confirming local shutdown support on the target device. Maintenance mode pauses automatic shutdown while checks continue.
5. For optional autostart, use **General → Set up autostart** and select PHX Terminal in Android's Home settings where supported.

### Updates

Open **Settings → Updates → Check for updates**. If an update is offered, download it in the app, confirm installation and follow Android's prompts. Android may ask you to allow PHX Terminal to install apps from this source. Reopen PHX after installation and confirm the installed version.

An in-place update retains the app's settings when Android accepts the package and matching certificate. Older test installations signed with a debug certificate require a one-time migration to the production installation. Record your settings and contact [support](SUPPORT.md) before changing an existing installation. Check device-specific launch and shutdown behavior again after the transition.

## Deutsch

1. `PHX-Terminal.apk` aus den offiziellen [Releases](https://github.com/MCJocky/PHX-Terminal/releases) herunterladen und den SHA-256-Wert mit der Prüfsumme des Releases vergleichen. Android kann die Installationsfreigabe für Browser oder Dateimanager anfordern.
2. Unter **Einstellungen → Allgemein** die Website eintragen, beispielsweise `https://kiosk.example.com/display`. **Website testen**, speichern und zur Terminalansicht zurückkehren. Die Einstellungen lassen sich über den linken Wischgriff oder die Android-Zurück-Taste öffnen.
3. Unter **Überwachung** ein eigenes Ziel für die Geräteprüfung auswählen. ICMP erwartet einen Hostnamen oder eine IP-Adresse. TCP benötigt zusätzlich einen Port. HTTP(S) erwartet eine vollständige URL. Beispielwerte sind `controller.example.net`, TCP-Port `443` oder `https://controller.example.net/health`. Die Platzhalter durch eigene Werte ersetzen, Verbindung testen und speichern.
4. Unter **Energie** Root-Status und Verzögerungen prüfen. Die automatische Abschaltung erst nach bestätigter Geräteprüfung aktivieren. In der Wartungspause laufen die Verbindungsprüfungen weiter.
5. Für optionalen Autostart unter **Allgemein → Autostart einrichten** PHX Terminal als Android-Startbildschirm auswählen, soweit die Firmware dies unterstützt.

### Aktualisierungen

Unter **Einstellungen → Updates** auf **Auf Updates prüfen** tippen. Angebotene Updates in der App herunterladen, die Installation bestätigen und den Android-Dialogen folgen. Android kann die Installationsfreigabe für PHX Terminal anfordern. Anschließend die App öffnen und die installierte Version prüfen.

Beim Update über die bestehende Installation bleiben die Einstellungen erhalten, sofern Android das Paket und das übereinstimmende Zertifikat akzeptiert. Ältere Testinstallationen mit Debug-Zertifikat benötigen eine einmalige Umstellung auf die Produktionsinstallation. Vor einem Installationswechsel die Einstellungen sichern und bei Bedarf den [Support](SUPPORT.md) kontaktieren. Autostart und Abschaltfreigabe anschließend am Gerät prüfen.

