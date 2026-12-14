# SmartSeacrch — Windows-Download

Stabile Dateinamen, ohne Versionsnummer. Kein Git, kein Node.js, kein GitHub-Konto auf dem Zielrechner.

Gebaut aus [fnnl/smartseacrch](https://github.com/fnnl/smartseacrch) `main` (`0dddb8a`). Der Updater und die Startprüfung laden von diesem Repo. `SmartSeacrch-update.json` nennt den Commit und die SHA-256 der beiden Pakete.

Die Dateien liegen hier als **Git LFS**. GitHub liefert den echten Inhalt über die Raw-Links, nicht den LFS-Pointer.

## SmartSeacrch-Setup.exe

**Direkter Download:**  
https://github.com/fnnl/smartseacrch-downloads/raw/main/SmartSeacrch-Setup.exe

- NSIS-Installer für Windows (64 Bit)
- Startmenü- und Desktop-Verknüpfung
- Unterlagen bleiben lokal (`%APPDATA%\smartseacrch\data\`)

## SmartSeacrch-Portable.exe

**Direkter Download:**  
https://github.com/fnnl/smartseacrch-downloads/raw/main/SmartSeacrch-Portable.exe

Eine Datei kopieren und doppelklicken. Optional `SmartSeacrch-Daten` daneben legen.

Bei der Windows-Warnung: **Weitere Informationen** → **Trotzdem ausführen** (nicht signiert).

Beim Start prüft die App dieses Paket und fragt auf Deutsch, ob jetzt aktualisiert werden soll. In der App: Zahnrad → **Jetzt aktualisieren**. Ein Klick lädt die passende Datei von den Links oben.

Quellcode: https://github.com/fnnl/smartseacrch
