# Agrishare

App zum Buchen von Gemeinschaftsmaschinen – läuft als **Android-App (APK)**, als **Webseite** im Browser und am **iPhone** über „Zum Home-Bildschirm“.

- Anmeldung mit E-Mail-Adresse + Passwort, dazu ein eindeutiger Nickname
- Wer sich als Erster anmeldet, gründet die Gemeinschaft und wird Verwalter
- Neue Mitglieder brauchen den Beitrittscode des Verwalters
- Maschinen mit Status (frei / belegt / Wartung / defekt), Standort, Betriebsstunden
- Buchen mit Überschneidungs-Prüfung, Plan nach Tagen, eigene Buchungen, Storno
- Rückgabe, Wartung und Schadensmeldung mit Logbuch

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App (oben die Firebase-Zugangsdaten eintragen) |
| `icon.png` | App-Symbol |
| `firestore.rules` | Sicherheitsregeln – in Firebase unter Firestore → Regeln einfügen |
| `.github/workflows/build.yml` | Baut bei jeder Änderung die APK und veröffentlicht die Webseite |

## Einrichtung

### 1. Firebase (Datenbank + Anmeldung, gratis)
1. https://console.firebase.google.com → **Projekt hinzufügen** → Name `agrishare` → Google Analytics ausschalten.
2. **Authentication** → Loslegen → Anbieter **E-Mail-Adresse/Passwort** aktivieren.
3. **Firestore Database** → Datenbank erstellen → Standort **europe-west3 (Frankfurt)** → **Produktionsmodus**.
4. In Firestore auf **Regeln** → alles durch den Inhalt von `firestore.rules` ersetzen → **Veröffentlichen**.
5. **Projektübersicht** → Symbol `</>` (Web-App hinzufügen) → Name `Agrishare` → Firebase Hosting **nicht** anhaken.
   Den angezeigten Block `const firebaseConfig = { … }` kopieren und in `index.html` ganz oben den Platzhalter-Block damit ersetzen.

### 2. GitHub
1. Neues Repository `agrishare` anlegen, **Public** (sonst können Mitglieder die APK nicht herunterladen).
2. **Settings → Pages → Source: GitHub Actions** einstellen.
3. Dateien hochladen: `index.html`, `icon.png`, `README.md`, `firestore.rules`.
4. **Add file → Create new file**, als Name `.github/workflows/build.yml` eintippen und den Inhalt der Datei einfügen → Commit.

Danach baut GitHub automatisch (Reiter **Actions**, ca. 5 Minuten).

### 3. Verteilen
- **Android:** `https://github.com/DEINNAME/agrishare/releases/latest` → `Agrishare.apk` herunterladen → öffnen. Beim ersten Mal „Installation aus unbekannten Quellen“ für den Browser erlauben.
- **Browser:** `https://DEINNAME.github.io/agrishare/`
- **iPhone:** Webseite in **Safari** öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.

Jede Änderung an `index.html` erzeugt automatisch eine neue APK und aktualisiert die Webseite. Neue APK einfach über die alte installieren – die Daten bleiben erhalten, sie liegen in Firebase.
