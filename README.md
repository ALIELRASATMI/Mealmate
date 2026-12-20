# MealMate

Vegetarischer Wochenplaner (Deutsch/English) mit Einkaufsliste, Meal Prep und Vorrat. Läuft komplett lokal im Browser, ohne Konto und ohne Server.

## Auf GitHub veröffentlichen und auf dem iPhone installieren

1. Auf github.com ein neues Repository anlegen (z. B. `mealmate`).
2. **Add file → Upload files**: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` und den Ordner `icons` hochladen, dann **Commit changes**.
3. **Settings → Pages**: Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`, speichern. Nach ca. einer Minute erscheint die Adresse `https://DEIN-NAME.github.io/mealmate/`.
4. Diese Adresse auf dem iPhone in **Safari** öffnen, **Teilen → Zum Home-Bildschirm**.

## Hinweise

- Die Daten liegen nur auf dem jeweiligen Gerät. Safari und die App vom Home-Bildschirm haben getrennten Speicher: Nach der Installation Daten über ⚙ → Export/Import übertragen. Mach gelegentlich ein Backup per Export.
- Nach Änderungen an `index.html` in `sw.js` die Version (`mealmate-v3` → `mealmate-v4`) erhöhen.
- Protein-Werte sind Schätzungen aus Durchschnittswerten pro 100 g.
