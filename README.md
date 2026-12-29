# VioOS

VioOS ist ein eigenes Betriebssystem für Mac und PC mit Startmenü, Taskleiste, App-Laden, VioBrowser, Office, Mail und Updates per Klick. Die fertige `.iso` gibt es unter [VioOS-Updates, Releases](https://github.com/emil-developer/VioOS-Updates/releases/latest).

## Was dein Computer braucht

| | Mindestens | Besser |
|---|---|---|
| Prozessor | Intel oder AMD mit 64 Bit, 2 Kerne | 4 Kerne |
| Arbeitsspeicher | 2 GB | 4 GB oder mehr |
| Festplatte | 20 GB frei, die Platte wird beim Einrichten ganz gelöscht | SSD mit 60 GB |
| Start | UEFI mit 64 Bit, Secure Boot ausgeschaltet | |
| Bildschirm | 1280 x 800 | 1680 x 1050 oder größer |
| USB-Stick | 4 GB, wird beim Beschreiben gelöscht | 8 GB, USB 3 |
| Internet | Netzwerkkabel für das erste Mal, wenn dein WLAN einen Treiber braucht | |

Macs mit M1 oder neuer, Handys, Tablets und PCs, die nur das alte BIOS haben, gehen nicht.

Gebaut ist VioOS für den iMac 20 Zoll, Anfang 2008 (iMac8,1). Dort läuft es. Andere Computer sind noch nicht ausprobiert, dort kann zum Beispiel WLAN oder Ton fehlen.

## Ausprobieren, ohne etwas zu löschen

1. Die `.iso` aus dem Release laden.
2. Mit [balenaEtcher](https://etcher.balena.io) auf den USB-Stick schreiben. Bei Rufus „Im DD-Image-Modus schreiben“ wählen.
3. Computer mit dem Stick starten. Am Mac beim Einschalten die alt-Taste halten und „EFI Boot“ wählen. Am PC das Startmenü öffnen, meistens mit F12, F11, F9 oder Esc.
4. „Erst ausprobieren“ wählen. Dabei wird nichts auf der Festplatte geändert. Nach dem Ausschalten ist alles vom Test weg.

## Einrichten

„Auf diesem Computer einrichten“ löscht die gewählte Festplatte komplett, auch Windows oder macOS. Das passiert erst, wenn du LÖSCHEN eintippst. Sichere vorher deine Dateien.

## Gut zu wissen

- **Schwarzes Bild:** Beim Start gleich Esc drücken und „VioOS mit einfachem Bild starten“ wählen.
- **WLAN:** Kabel anstecken, dann Einstellungen, Netzwerk, WLAN-Treiber laden.
- **Updates:** Einstellungen, Update.
- **Windows-Programme:** Viele `.exe`-Dateien laufen, aber nicht alle.
- **VioOS-Konto:** freiwillig, auf konto.emil-dev.de.

## Lizenzen

Oberfläche, eigene Apps, Logo und Name von VioOS gehören EmilDev, alle Rechte vorbehalten.

VioOS enthält freie Programme mit eigenen Lizenzen, zum Beispiel den Linux-Kern (GPL 2.0) und Pakete aus Ubuntu. Die Lizenzen stehen in VioOS unter Einstellungen, Info, Lizenzen. Den Quellcode dieser Programme gibt es kostenlos beim selben Release: `VioOS-…-Quellen-1.tar`, `-2.tar` und `-3.tar`, die Liste steht in `VioOS-…-Quellen.txt`.

VioOS gehört nicht zu Canonical, Microsoft, Apple oder Google und wird von ihnen nicht unterstützt.
