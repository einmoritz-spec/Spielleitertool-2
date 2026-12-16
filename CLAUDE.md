# Spielleitertool-2 – Hinweise für Claude

Teil-Repo des Spielleitertools. Hier liegen nur die System-Ordner: cosmere, daggerheart.

- Gemeinsamer Code (`shared/`, `js/`, `css/`, `assets/`, `bookviewer/`, `icons/`, `toolmenu.js`, `sw.js`, `manifest.webmanifest`), die Übersicht (`start/`), alle Pläne (`plan/`) und Quellen (`quellen/`) liegen im Haupt-Repo **einmoritz-spec/Spielleitertool**. Dessen `CLAUDE.md` gilt auch hier – zuerst lesen.
- Welcher Ordner in welchem Repo liegt, steht in `repos.json` im Haupt-Repo.
- Neue Dateien, die offline gebraucht werden, im Haupt-Repo in `FILES` von `sw.js` eintragen. `VERSION` muss hier nicht erhöht werden (wird beim Veröffentlichen automatisch ergänzt).
- Zum Testen beide Repos holen und zusammensetzen: `python3 ../spielleitertool/tools/seite_bauen.py --haupt ../spielleitertool --teil . --out /tmp/web/Spielleitertool-2` (Haupt-Seite ebenso nach `/tmp/web/Spielleitertool`), dann in `/tmp/web` einen Server starten und `http://127.0.0.1:PORT/Spielleitertool-2/<system>/` öffnen.
- Commits ohne `Co-Authored-By`- und `Claude-Session`-Zeilen. Antworten auf Deutsch.
