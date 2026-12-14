# plugin-lotse – Spickzettel für Claude

Claude-Code-Plugin, das andere Plugins findet, mit einer Ampel 🟢🟡🔴 prüft und für Nicht-Profis erklärt. Es besteht nur aus Markdown und JSON, Programmcode gibt es nicht.

## Wo was liegt
- `.claude-plugin/plugin.json`, `marketplace.json`: Name und **Version** (in beiden Dateien gleich halten)
- `skills/plugin-lotse/SKILL.md`: das Herzstück. Suche, Bewertung und Ampel, Plugin-Karte, Lernen (2b), Geheimtipps (4b), Projekt-Signale (4c), Regeln. Alle Befehle verweisen darauf.
- `skills/project-tip/SKILL.md`: kleiner Zähler, der nach dem 1. und ca. 6. Plan auf `/plugin-lotse:project` hinweist
- `commands/*.md`: ein Befehl pro Datei (`/plugin-lotse:<name>`), die Anweisungen sind auf Deutsch
- `vorlagen/weekly-routine.md`: Vorlage für die Cloud-Routine des Weeklys (Platzhalter `<WEEKLY_REPO>`)
- `evals/<fall>/`: Tests (`prompt.md` und `graders/criteria.md`)
- `README.md` (Englisch, kommt zuerst), `README.de.md`, `PRIVACY.md`: bei neuen Funktionen alle drei anpassen

## Harte Regeln
- **Keine Hooks, keine Skripte, keine `agents/`-Dateien.** Erlaubt sind nur md, txt, json, yaml und Bilder, keine Datei beginnt mit `#!`. Sonst lehnt das Anthropic-Verzeichnis das Plugin ab (wir sind keine verifizierte Firma).
- **Kein `$1`, `$2` … in Befehlen und Skills**, weil Claude Code das durch Argumente ersetzt. In awk deshalb `$(1)` schreiben.
- **Keine persönlichen Daten und keine festen Repo-Namen** (kein Daten-Repo und kein `daten/`-Ordner). Jeder Nutzer hat sein eigenes privates Daten-Repo.
- Das Plugin **installiert und entfernt nie selbst etwas**. Nach außen gehen nur allgemeine Suchbegriffe, nie Projektinhalte. Geheime Dateien (`.env*`, Schlüssel …) werden nie gelesen.
- Antworten in der Sprache des Nutzers, locker und ohne Fachchinesisch

## Prüfen
- `claude plugin validate .`
- Die Checks aus `.github/workflows/tests.yml` lokal laufen lassen: den `run:`-Block in eine Datei kopieren und mit `sh` ausführen
- `claude plugin eval . -j 3` (alle Fälle) oder `--case <name>`. Der Projekt-Scan braucht 4–5 Minuten.

## Veröffentlichen
- Jeder **Push auf main** schickt per Webhook eine neue Version zur Prüfung an Anthropic. Deshalb Änderungen sammeln und nicht für jede Kleinigkeit pushen.
- Bei einem Release: Version in beiden JSON-Dateien hochzählen, Commit-Nachricht auf Englisch, danach `gh release create vX.Y.Z`
