# 🚢 MacPorts Repository für MKIT-DomQuery (macOS Intel & Apple Silicon)

**🤖 Transparenzhinweis gemäß EU AI Act (Verordnung (EU) 2024/1689, Art. 50):**  
Dieses Repository und das zugehörige MacPorts-`Portfile` wurden unter Einsatz von Künstlicher Intelligenz (**AI GENERATED**) erstellt und gepflegt. **Verwende Code mit Vorsicht.**

Offizielles MacPorts-Repository für **[MKIT-DomQuery](https://github.com/Only4Demo/MKIT-DomQuery)** ([DomQuery.de](https://domquery.de)) – das modulare CLI-Toolkit mit **41 Befehlen** zur Domain-Verfügbarkeitsprüfung (RDAP/WHOIS), DNS/SSL-Audits, Markenrecherche (DPMA/EUIPO/WIPO) und Pitch-Exposés.

---

## 📍 Wo wird was eingegeben? (Schritt-für-Schritt)

### Schritt 1: Terminal öffnen
Drücke auf deinem Mac **`Cmd + Leertaste`**, tippe **`Terminal`** ein und bestätige mit **`Enter`**.

### Schritt 2: MacPorts-Quellendatei (`sources.conf`) bearbeiten
Öffne die Konfigurationsdatei mit Administratorrechten im Terminal-Editor `nano`:

```bash
sudo nano /opt/local/etc/macports/sources.conf
```

*(Gib dein Mac-Passwort blind ein – es erscheinen keine Sternchen – und drücke **`Enter`**.)*

### Schritt 3: Repository-Zeile in `sources.conf` eintragen
Scrolle mit den Pfeiltasten ganz nach unten (direkt **über** die Zeile `rsync://rsync.macports.org/...`) und füge exakt folgende Zeile ein:

```text
file:///opt/local/var/macports/sources/github.com/Only4Demo/macports-mkit-domquery [nosync]
```

*(Hinweis: Das `.git` sowie `[nosync]` am Zeilenende sind für MacPorts technisch erforderlich.)*  
Speichere die Datei mit **`Ctrl + O`**, bestätige mit **`Enter`** und schließe den Editor mit **`Ctrl + X`**.

### Schritt 4: Synchronisieren, installieren & einrichten (im Terminal)
Führe anschließend diesen Befehl im Terminal aus:

```bash
PDIR="/opt/local/var/macports/sources/github.com/Only4Demo/macports-mkit-domquery"
sudo mkdir -p "$(dirname "$PDIR")" && sudo git clone https://github.com/Only4Demo/macports-mkit-domquery.git "$PDIR" && (cd "$PDIR" && sudo portindex)
sudo port install mkit-domquery && domquery-setup
```

Lade danach deine Shell einmal neu (oder öffne ein neues Terminal-Fenster):

```bash
source ~/.zshrc
```

---

## 🔄 Updates & Deinstallation (im Terminal)

* **Toolkit aktualisieren:**
  ```bash
  PDIR="/opt/local/var/macports/sources/github.com/Only4Demo/macports-mkit-domquery"
sudo git -C "$PDIR" pull && (cd "$PDIR" && sudo portindex) && sudo port upgrade mkit-domquery && domquery-setup
  ```
* **Toolkit wieder entfernen:**
  ```bash
  domq-uninstall && sudo port uninstall mkit-domquery
  ```

---

## 🔗 Weiterführende Links

* **Hauptprojekt & vollständige 41-Befehle-Übersicht:** [https://github.com/Only4Demo/MKIT-DomQuery](https://github.com/Only4Demo/MKIT-DomQuery)
* **Website & Live-Befehls-Konfigurator:** [https://domquery.de](https://domquery.de)
* **Lizenz:** MIT-Lizenz (siehe Haupt-Repository)
