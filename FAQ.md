# FAQ – Häufig gestellte Fragen (Allgemein)

Hier findest du Antworten auf typische Fragen rund um Softwareentwicklung, Linux-Systemdienste, Python-Umgebungen, Hardwareintegration und Best Practices. Die FAQ ist bewusst allgemein gehalten und nicht auf ein bestimmtes Projekt beschränkt.

---

## Inhaltsverzeichnis
- [Python-Umgebung & Virtual Environments](#python-umgebung--virtual-environments)
- [Systemd-Userdienste & Services](#systemd-userdienste--services)
- [Modelle & Downloads](#modelle--downloads)
- [Audio & Hardware](#audio--hardware)
- [UI/Frontend](#uifrontend)
- [Fehlerbehandlung & Troubleshooting](#fehlerbehandlung--troubleshooting)
- [Sicherheit & Best Practices](#sicherheit--best-practices)
- [Hardware: FireWire/USB-Festplatten & Standby](#hardware-firewireusb-festplatten--standby)

---

### Python-Umgebung & Virtual Environments

**Frage:** Warum sollte ich ein Python Virtual Environment (venv) verwenden?

**Antwort:**
Ein venv isoliert Abhängigkeiten für ein Projekt. So vermeidest du Konflikte mit Systempaketen und kannst verschiedene Projekte mit unterschiedlichen Paketversionen betreiben.

**Frage:** Wie aktiviere ich ein venv?

**Antwort:**
Mit `source <venv-verzeichnis>/bin/activate` (Linux/Mac) bzw. `<venv-verzeichnis>\Scripts\activate.bat` (Windows).

---

### Systemd-Userdienste & Services

**Frage:** Was ist der Unterschied zwischen System- und User-Services bei systemd?

**Antwort:**
System-Services laufen als root oder dedizierter Systemuser und werden beim Booten gestartet. User-Services laufen im Kontext eines eingeloggten Benutzers und werden beim Login gestartet.

**Frage:** Warum startet mein systemd-Userdienst nicht?

**Antwort:**
Typische Fehlerquellen sind: falsche Pfade, fehlende Ausführungsrechte, fehlerhafte Service-Unit (z.B. User=/Group= in User-Services), nicht durchgeführtes `daemon-reload` oder Umgebungsprobleme (z.B. venv nicht aktiviert).

---

### Modelle & Downloads

**Frage:** Wo speichere ich große Modelle (z.B. für STT/TTS) am besten?

**Antwort:**
Immer außerhalb des Git-Repos, z.B. in einem Cache- oder Datenverzeichnis. Große Modelle sollten in `.gitignore` stehen und nicht mit versioniert werden.

---

### Audio & Hardware

**Frage:** Was tun, wenn mein Audiogerät in Python nicht erkannt wird?

**Antwort:**
Mit `sounddevice.query_devices()` kannst du verfügbare Devices anzeigen. Prüfe, ob der User in der Gruppe `audio` ist und ob das Gerät korrekt angeschlossen ist.

**Frage:** Wie binde ich ein Bluetooth-Headset ein?

**Antwort:**
Kopple das Headset über das Systemmenü und trage die MAC-Adresse ggf. in die Konfiguration der Anwendung ein.

---

### UI/Frontend

**Frage:** Was tun bei Fehlern im Web-Frontend?

**Antwort:**
- Browser-Konsole (F12) und Netzwerk-Tab prüfen
- Caches leeren, Seite neu laden
- Fehler im Backend/Server-Log suchen

---

### Fehlerbehandlung & Troubleshooting

**Frage:** Was sind die ersten Schritte bei „Service startet nicht“?

**Antwort:**
- Logs mit `journalctl -u <service>` prüfen
- Rechte und Pfade kontrollieren
- Abhängigkeiten/venv prüfen
- Nach Änderungen an Service-Units: `systemctl daemon-reload`

**Frage:** Wie gehe ich mit Modell- oder Downloadfehlern um?

**Antwort:**
- Download-Links und Speicherorte prüfen
- Dateigröße und Integrität kontrollieren
- Pfade in der Anwendung anpassen

---

### Sicherheit & Best Practices

**Frage:** Wie sichere ich meine Anwendungen und Daten?

**Antwort:**
- Keine sensiblen Daten ins Git
- Dienste möglichst als nicht-root-User betreiben
- Backups und Rechtekonzepte beachten

---

### Hardware: FireWire/USB-Festplatten & Standby

**Frage:** Wie kann ich eine externe Festplatte unter Linux automatisch ein- und aushängen und in den Standby schicken?

**Antwort:**
- Für automatisches Mounten: `autofs` verwenden
- Standby meist durch interne Firmware geregelt (z.B. WD-Platten nach 10 Minuten)
- `udisksctl power-off` funktioniert nur mit USB/SATA, nicht mit FireWire
- Für FireWire: Hardware-Schalter oder Smart-Plug nutzen

**Frage:** Warum funktionieren manche Tools (z.B. hdparm) nicht mit FireWire?

**Antwort:**
FireWire und USB sind technisch unterschiedlich. Viele Tools (hdparm, udisksctl) unterstützen nur USB/SATA, nicht FireWire. Für FireWire gibt es meist keine Softwarelösung für Power-Off.

---

**Noch Fragen offen?**
Ergänzungen und weitere Themen können jederzeit aufgenommen werden!
