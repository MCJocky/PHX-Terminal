<p align="center"><img src="assets/phx-logo.png" width="145" alt="PHX Terminal phoenix"></p>

# PHX Terminal

An Android kiosk app for fixed displays, web terminals and industrial stations. PHX displays a configured website in Android WebView and can monitor a separate network device such as a PLC.

Eine Android-Kiosk-App für stationäre Displays, Webterminals und Industriestationen. PHX zeigt eine konfigurierte Website in Android WebView an und kann ein separates Netzwerkgerät wie eine SPS überwachen.

**Version 1.1 · Build 10 · Android 12+ · Deutsch / English**

> **Download on hold / Download pausiert.** Version 1.1 is undergoing an Android installation review. / Die Android-Installation von Version 1.1 wird geprüft.

[Releases](https://github.com/MCJocky/PHX-Terminal/releases) · [Installation and setup / Einrichtung](INSTALLATION.md) · [Release notes / Versionshinweise](RELEASE-NOTES.md) · [Support](SUPPORT.md)

## Features / Funktionen

| English | Deutsch |
|---|---|
| Full-screen WebView, optional screen-always-on mode and five orientation settings | WebView im Vollbild, optional dauerhaft aktives Display und fünf Ausrichtungsoptionen |
| Automatic page refresh and website recovery after outages | Automatische Seitenaktualisierung und Wiederverbindung nach Website-Ausfällen |
| Independent device monitoring via ICMP, TCP or HTTP(S), with adjustable intervals, timeout and failure limit | Separate Geräteüberwachung per ICMP, TCP oder HTTP(S) mit einstellbarem Intervall, Zeitlimit und Fehlergrenze |
| Optional automatic terminal shutdown, startup grace period, countdown and maintenance pause | Optionale automatische Terminalabschaltung mit Startverzögerung, Countdown und Wartungspause |
| Android Home integration where supported, administrator PIN and bilingual interface | Android-Startbildschirm-Integration auf unterstützten Geräten, Administrator-PIN und zweisprachige Oberfläche |
| Separate website, device and system diagnostics, optional support email draft and integrated updater | Getrennte Website-, Geräte- und Systemdiagnose, optionaler Support-E-Mail-Entwurf und integrierter Updater |

## Screenshots / Bildschirmaufnahmen

PHX Terminal 1.1 on an Android 15 tablet emulator. The website and health endpoint use local demo data. The emulator has standard non-root access.

PHX Terminal 1.1 auf einem Android-15-Tablet-Emulator. Website und Prüfadresse verwenden lokale Beispieldaten. Der Emulator läuft mit regulärem Zugriff ohne Root.

<table>
  <tr>
    <td align="center"><strong>Terminal</strong><br><a href="screenshots/1.1/tablet/terminal.png"><img src="screenshots/1.1/tablet/terminal.png" width="440" alt="PHX Terminal showing a neutral demo website"></a></td>
    <td align="center"><strong>General / Allgemein</strong><br><a href="screenshots/1.1/tablet/general.png"><img src="screenshots/1.1/tablet/general.png" width="440" alt="Website, fullscreen and screen orientation settings"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Monitoring / Überwachung</strong><br><a href="screenshots/1.1/tablet/monitoring.png"><img src="screenshots/1.1/tablet/monitoring.png" width="440" alt="Independent monitoring method, address and timing settings"></a></td>
    <td align="center"><strong>Power / Energie</strong><br><a href="screenshots/1.1/tablet/power.png"><img src="screenshots/1.1/tablet/power.png" width="440" alt="Power settings with automatic shutdown disabled and root access unavailable"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Diagnostics / Diagnose</strong><br><a href="screenshots/1.1/tablet/diagnostics.png"><img src="screenshots/1.1/tablet/diagnostics.png" width="440" alt="Website and device monitoring diagnostics"></a></td>
    <td align="center"><strong>Updates</strong><br><a href="screenshots/1.1/tablet/updates.png"><img src="screenshots/1.1/tablet/updates.png" width="440" alt="In-app updates showing version 1.1"></a></td>
  </tr>
</table>

[Support dialog / Supportdialog](screenshots/1.1/tablet/support.png) · [Portrait mode / Hochformat](screenshots/1.1/tablet/portrait.png)

## Compatibility / Systemanforderungen

Android 12 or later (API 31+) and an available Android WebView. The package includes ARM64, ARMv7, x86 and x86-64 native components. Websites, local networking and Android Home behavior depend on the device and firmware. Root access is needed for terminal shutdown. The browser, monitoring and standard Android installer also work without root.

Android 12 oder neuer (API 31+) und ein verfügbarer Android WebView. Das Paket enthält native Komponenten für ARM64, ARMv7, x86 und x86-64. Website-Kompatibilität, Netzwerk und Android-Startbildschirm hängen von Gerät und Firmware ab. Für die Terminalabschaltung ist Root erforderlich. Website-Anzeige, Überwachung und der Android-Paketinstaller funktionieren auch ohne Root.

PHX Terminal is not a safety-rated controller. A reachability check reports the result of a network probe. Test shutdown and autostart on each target firmware before use.

PHX Terminal ist keine sicherheitsgerichtete Maschinensteuerung. Eine Erreichbarkeitsprüfung zeigt das Ergebnis des jeweiligen Netzwerktests. Prüfe Abschaltung und Autostart vor dem Einsatz auf der Zielfirmware.

## Licence / Lizenz

This is the distribution repository. The [PHX Terminal APK licence](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md) apply to their respective components.

Dies ist das Distributions-Repository. Für die jeweiligen Komponenten gelten die [PHX-Terminal-APK-Lizenz](LICENSE) und die [Drittanbieterhinweise](THIRD_PARTY_NOTICES.md).

