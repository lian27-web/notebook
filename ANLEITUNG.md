# Notenbuch auf GitHub Pages

So wird das Notenbuch zu einer eigenen Web-App, die man auf Laptop, Tablet oder Handy installieren kann – ohne Claude-Konto.

**Wichtig vorab:** Auf GitHub liegt nur das Programm selbst. Noten, Namen und Notizen werden nie hochgeladen. Sie bleiben im Browser des jeweiligen Geräts.

## 1. GitHub-Konto anlegen

Auf github.com kostenlos registrieren. Der Benutzername taucht später in der Adresse auf, z. B. `linus-lehrt` → `https://linus-lehrt.github.io/notenbuch/`.

## 2. Repository anlegen

1. Oben rechts auf **+** → **New repository**.
2. Name: `notenbuch`
3. **Public** auswählen (für GitHub Pages im kostenlosen Konto nötig – es liegen ja keine Daten darin).
4. **Create repository**.

## 3. Dateien hochladen

1. Auf der neuen Seite auf **uploading an existing file** klicken.
2. Alle Dateien aus diesem Ordner hineinziehen (nicht den Ordner selbst):
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`
3. Unten auf **Commit changes**.

## 4. GitHub Pages einschalten

1. Im Repository auf **Settings** → links **Pages**.
2. Bei **Source**: *Deploy from a branch*.
3. Branch: **main**, Ordner: **/ (root)** → **Save**.
4. Ein bis zwei Minuten warten. Oben auf der Seite erscheint dann die Adresse, z. B. `https://linus-lehrt.github.io/notenbuch/`.

## 5. Als App installieren

- **Chrome oder Edge (Windows, Mac):** Seite öffnen, oben auf **Als App installieren** klicken – oder auf das kleine Installations-Symbol rechts in der Adressleiste.
- **Safari auf dem Mac:** Menü **Ablage → Zum Dock hinzufügen**.
- **iPad / iPhone:** In Safari auf **Teilen** → **Zum Home-Bildschirm**.
- **Firefox** kann keine Web-Apps installieren; dort einfach als Lesezeichen nutzen.

Die App funktioniert danach auch ohne Internet.

## Updates

Neue Version einfach wieder über **Add file → Upload files** hochladen (gleiche Dateinamen, alte werden ersetzt). Die Noten bleiben erhalten, weil sie im Browser liegen und nicht in den Dateien. Beim nächsten Öffnen mit Internet lädt die App die neue Version.

## Daten mitnehmen

- Aus der Claude-Version oder der Datei `Notenbuch.html`: dort **Sicherung laden**, in der App **Sicherung einspielen**.
- Jedes Gerät hat seinen eigenen Speicher. Für den Wechsel zwischen Laptop und Tablet ebenfalls Sicherung laden und einspielen.
- Mindestens einmal pro Woche eine Sicherung herunterladen – wer die Browserdaten löscht, löscht sonst auch die Noten.
