# Sudoku-Löser

Eine einzelne, in sich geschlossene `index.html` (HTML/CSS/JS, keine Build-Schritte,
keine Abhängigkeiten außer den Google Fonts Manrope/Inter). Läuft komplett lokal
im Browser – keine Daten verlassen das Gerät.

Design nach dem Ru-Services Design-System (Weißraum, Manrope/Inter,
Akzentblau `#2A4CE0`, abgerundete Karten, weiche Schatten).

## Funktionen

- 9×9-Raster mit Tastatur-Navigation (Pfeiltasten, direkte Zifferneingabe 1–9)
- Live-Erkennung von Widersprüchen (doppelte Zahl in Zeile/Spalte/3×3-Block wird
  sofort rot markiert)
- Löser per Backtracking mit MRV-Heuristik (auch für sehr schwere Sudokus schnell,
  z. B. „AI Escargot“ in der Testsuite < 100 ms)
- Klare Meldung, wenn ein Sudoku **nicht lösbar** ist (entweder wegen eines
  Widerspruchs in der Eingabe oder weil es schlicht keine gültige Lösung gibt)
- „Nur Lösung entfernen“ behält die eigenen Eingaben, entfernt aber die vom
  Löser ergänzten Zahlen
- Drei Beispiele zum Testen (leicht, schwer, absichtlich widersprüchlich)

## Lokal öffnen

Einfach `index.html` doppelklicken bzw. im Browser öffnen. Für die Schriftarten
ist beim ersten Laden eine Internetverbindung nötig (Google Fonts); ohne
Verbindung greift automatisch eine Systemschrift als Fallback.

## Auf GitHub veröffentlichen

```bash
git init
git add index.html README.md
git commit -m "Sudoku-Löser"
git branch -M main
git remote add origin <URL deines Repos>
git push -u origin main
```

Optional als GitHub Pages Seite live schalten: Repo-Einstellungen →
**Pages** → Branch `main`, Ordner `/ (root)`.

## Hinweis für eine spätere exe

Die Datei ist bewusst als reines, abhängigkeitsfreies HTML/JS gehalten, damit
sie sich leicht in eine Desktop-App packen lässt, z. B. mit:

- **Tauri** oder **Electron** (`index.html` als Startseite laden)
- **pywebview** (Python): `webview.create_window('Sudoku-Löser', 'index.html')`

Für eine Offline-exe empfiehlt es sich, die Google-Fonts-Dateien lokal
einzubinden statt über den `<link>`-Tag zu laden, damit die Schrift auch ohne
Internetverbindung korrekt dargestellt wird.
