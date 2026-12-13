# Übergabe NubeRerum

Stand: 13. Dezember 2026. Grundlage: Repository auf Branch `main` (HEAD `6e44842` vor dieser Übergabe) und die Claude-Code-Session vom 10. und 15. November 2026. Aus der Session liegt nichts nach dem 15. November vor. Was dazwischen passiert ist, ist unbekannt.

## Ziel des Projekts

NubeRerum ist ein selbst gehostetes Web-Frontend für Things 3 über Things Cloud, inoffiziell und ohne offizielle API. Das Go-Backend startet `things-cli` (aus `arthursoares/things-cloud-sdk` plus lokalem Patch) als Kindprozess. Das Frontend in `public/` ahmt die Mac-App nach: Listen, Projekte, Bereiche, Editor, Tastenkürzel, Drag and Drop. Der Betreiber nutzt ausschließlich dieses Repository. Das alte Repository `things-cloud-app` ist archiviert.

Lesen Sie zuerst `AGENTS.md`, `docs/architecture.md` und `docs/limitations.md`. Die Invarianten zur Today-Liste stehen in `AGENTS.md` unter „Invariants“ und sind durch Tests abgesichert.

## Aktueller Stand

- `main` ist sauber und synchron mit `origin/main`. Die Produktion läuft laut Session auf `main`.
- Letzter Release-Tag ist `v0.2.0` vom 2. November 2026. Der Abschnitt `[Unreleased]` in `CHANGELOG.md` enthält seither mehrere Funktionen (siehe unten). Sie sind nicht getaggt.
- Funktionen seit v0.2.0, alle in `[Unreleased]` dokumentiert:
  - Bereichsfilter („All“ und die Bereiche der Liste) für Today, Upcoming, Anytime und Someday, pro Liste im Browser gespeichert.
  - Liste einfügen in „New To-Do“: eine Zeile wird ein To-do, Semikolons trennen.
  - Stern bei To-dos in Today, Mond bei This Evening.
  - Today als eine Liste mit Umsortieren über Projekte hinweg; Schalter „Group by project“.
  - Bereichsansicht: Projekte eingeklappt, leere Projekte ausgeblendet, Projekte per Maus umordnen.
  - „When…“ mit Cmd/Ctrl+S: Today, This Evening, Kalender, Someday, Clear und Tippen zum Filtern.
- Tests laufen laut Session grün: 58 Playwright-Tests, Go mit Race-Lauf über `scripts/check.sh`. In dieser Übergabe wurde nichts ausgeführt, weil nur Dokumentation geändert wurde.

## Was zuletzt passiert ist

- **10. November 2026:** Die Funktionen wurden als PRs #6 (Bereichsfilter), #7 (Liste einfügen) und #8 (Stern und Today-Reihenfolge) nach `main` gemergt und deployt. Die Bereichsansicht und „When…“ wurden zuerst nur lokal deployt, ohne Push, auf Wunsch des Betreibers.
- **10. November 2026, Vorfall:** Beim Aufräumen eines Testservers wurde `pkill -f nubererum` ausgeführt. Dabei wurde auch der Produktions-Container beendet. Docker startete ihn nach wenigen Sekunden neu, im Log gab es keine Fehler.
- **15. November 2026:** Die lokalen Commits der Bereichsansicht und von „When…“ wurden als PR #10 per Rebase nach `main` gemergt und deployt. Die Squash-Merges #6 bis #8 tragen als Autor eine andere Adresse als die noreply-Adresse. Dieser Verlauf lässt sich nicht umschreiben.
- **15. November 2026:** Das lokale Archiv `things-cloud-app` wurde nach `~/Projects/_archive/things-cloud-app` verschoben. Auf GitHub war es bereits privat und archiviert (seit 1. November). In Gitea gab es kein Repository dieses Namens. Die vier gemergten Feature-Branches waren auf GitHub schon gelöscht. Übrig ist `main` und ein Dependabot-Branch für Playwright 1.65.0.

## Offene Aufgaben

1. **Release entscheiden (Priorität hoch).** `[Unreleased]` enthält mehrere Funktionen und ist nicht getaggt. Nächster Schritt: den Betreiber fragen, ob und wann v0.3.0 erscheinen soll. Dann laut `AGENTS.md` unter „Releases“ eine Release-PR vorbereiten: Abschnitt umbenennen, Compare-Links aktualisieren, nach dem Merge taggen.
2. **Today-Reihenfolge am echten Konto prüfen.** Die Reihenfolge wird als Things-Today-Reihenfolge (`todayIndex`) geschrieben, ist aber nur mit Stand-ins getestet. Nächster Schritt: Der Betreiber probiert es in den Things-Apps. Der Agent schreibt nicht in das echte Konto, siehe „Entscheidungen“.
3. **Projekte in der Bereichsansicht auch per Touch umordnen.** Das fehlt bisher und steht in `docs/limitations.md`. Nächster Schritt: Griff wie bei den To-dos vorsehen und den Test in `tests/app.spec.js` erweitern.
4. **Dependabot-Branch `dependabot/npm_and_yarn/playwright/test-1.65.0`.** Ob dazu ein offener PR existiert, ist unbekannt (vermutet ja). Nächster Schritt: offene PRs prüfen und nach grüner CI nach `main` mergen, im Rebase-Verfahren.
5. **Upstream-PR `arthursoares/things-cloud-sdk#43`** (Fork `frewie/things-cloud-sdk`). Nach Merge und Release die Patch-Teile aus `patches/things-cloud-sdk-arthursoares.patch` entfernen und die SDK-Version anheben. Nächster Schritt: Status des PRs prüfen.
6. **Live-Versuche des Betreibers** (laut privaten Notizen): Repeat… an einem Wegwerf-To-do, Taggen eines Bereichs, Schreibgeschwindigkeit.

## Entscheidungen und Begründungen

- **Today-Zugehörigkeit kommt nur aus `things-cli today`.** Cache-Felder bestimmen nur die Reihenfolge. Die Tests `TestApplyCLIToday*` und `TestCompletedTodayStaysInTodayAfterCLIToday` sichern das.
- **Die Today-Reihenfolge wird nicht in die Projekte geschrieben.** Things trennt beides. Würde jedes Umsortieren in Today auch die Projekte umordnen, wäre das unerwartet.
- **Bereichsfilter und Ansichtsoptionen werden im Browser gespeichert,** nicht auf dem Server. So bleibt die Wahl nach Seitenwechsel und Neuladen erhalten, ohne Serverzustand.
- **Der Agent schreibt nicht in das echte Things-Konto.** Lesen (Sync, Verlauf ohne Titel und Notizen) ist erlaubt. Testcontainer mit echtem Konto laufen mit `APP_READ_ONLY=1`. Der Betreiber probiert Schreibfunktionen selbst aus. Das stammt aus den privaten Notizen des Betreibers.
- **Merge per Rebase, nicht per Squash.** So bleibt die noreply-Adresse als Autor erhalten, siehe `AGENTS.md`.
- **Lokal deployen vor dem Push** war der Wunsch des Betreibers am 10. November. Am 15. November wurde nachgezogen.
- **Deploy nach jedem gemergten Change ist erlaubt,** laut privaten Notizen des Betreibers. Der Container muss danach geprüft werden: `/login` antwortet mit 200 und das Log enthält keine WARN- oder ERROR-Meldungen.

## Entwickeln, Testen, Deployen

Befehle aus dem Repository-Root:

```sh
go build -o nubererum ./cmd/nubererum        # Build
go test ./... && go vet ./...                 # Go-Tests (ohne Docker, mit lokalem Go)
scripts/check.sh --race                       # alle Prüfungen, vor jedem Commit laut Betreiber, braucht Docker
npm install && npx playwright install chromium
npm run test:e2e                              # Browser-Tests
npm run test:parity                           # Parity-Unit-Tests
```

Deploy (vermutet, außerhalb des Repositorys): `deploy.sh` im Dienstverzeichnis außerhalb des Repositorys. Es aktualisiert den Klon `app/` auf `main`, baut, startet und prüft den Container. Wichtig: `app/` muss auf `main` stehen. Ein losgelöster Commit lässt `deploy.sh` mit `pull --ff-only` scheitern.

Lokal starten: `scripts/start-nubererum.sh`. Der Server verlangt bei Basic Auth außerhalb von localhost ein `APP_PASSWORD` mit mindestens 16 Zeichen.

## Branches

- Nur `main`, geschützt: Die CI-Checks `test` und `docker` müssen grün sein. Kein Force-Push, kein Löschen.
- Kurzlebige Branches pro Änderung (`feature/…`, `fix/…`, `docs/…`), Merge per PR. Nach dem Merge Branch löschen.
- Auf GitHub gibt es laut Session nur noch `main` und den Dependabot-Branch.

## Zugangsdaten

Nur Orte, keine Werte:

- Things-Zugang und Passwörter: Umgebungsdatei im Dienstverzeichnis außerhalb des Repositorys (`.env`, Modus 600). Nicht ausgeben, nicht in Befehle schreiben.
- Passkeys und Setup-Codes: Datenverzeichnis des Dienstes (`passkeys.json`, `passkey-setup.json`). Nicht committen.
- CLI-Cache `things-cli-state-v8.json`: enthält eine vollständige Kopie der Aufgabenmetadaten. Nicht committen.
- Private Betriebsdetails (Hosts, Tunnel, Ports): `CLAUDE.local.md` im Repository. Die Datei ist per `.git/info/exclude` ignoriert. Sie darf nicht in Commits oder Dokumente übernommen werden.

## Bekannte Probleme und Fallen

- **Nie Prozesse per Name beenden.** `pkill -f nubererum` hat am 10. November den Produktions-Container gestoppt.
- **Squash-Merge ändert den Autor.** Verwenden Sie Rebase-Merge.
- **Feste Kalenderdaten in Tests** brachen am 10. November einen Go-Test auf `main`. Daten immer relativ zur Testzeit bilden.
- **Bei einem neuen CLI-Stand-Format** die Cache-Datei umbenennen (`things-cli-state-vN.json`) und alle Stellen per `grep -rn things-cli-state` anpassen, auch in der Produktions-Compose-Datei außerhalb des Repositorys.
- **Lesen ohne CLI geht nicht.** Ohne `things-cli` antworten die CLI-Routen mit 424.
- **Parallele CLI-Läufe konkurrieren um die Cache-Datei.** Parallele Schreibvorgänge führen zu `409 OutdatedAncestor`. Wiederholt wird nur nach Fehlern, bei denen sicher nichts geschrieben wurde.
- **`APP_READ_ONLY=1` blockiert alle Pfade in `writePaths`** (`cmd/nubererum/edits.go`) mit 403. Neue Schreib-Endpunkte müssen dort eingetragen werden.
- **Die Login-Prüfung läuft vor der Sitzung.** Abgelehnte Logins legen keine Sitzung an.
- **Repeat-Vorlagen** lassen nur bestimmte `rr`-Formen zu (`validateRepeatRule` im Patch). Andere werden mit 409 und Erklärung abgelehnt.
- **Tastenkürzel** (`public/shortcuts.js`) folgen Things for Mac. „Mod“ ist Cmd auf dem Mac und Ctrl auf anderen Systemen. Neue Kürzel in die Tabelle und in `docs/DEPLOYMENT.md` eintragen.

## Offene Fragen an den Nutzer

1. Soll v0.3.0 bald getaggt werden, und welche Änderungen gehören hinein?
2. Stimmt die Today-Reihenfolge mit der Things-App am echten Konto überein?
3. Soll die Reihenfolge der Projekte in der Bereichsansicht auch per Touch änderbar sein?
4. Darf der Dependabot-Branch (Playwright 1.65.0) nach grüner CI gemergt werden?
5. Gab es nach dem 15. November Änderungen, die nicht in dieser Übergabe stehen?

## Empfohlener erster Schritt

`CHANGELOG.md` lesen und `scripts/check.sh --race` auf einem Branch laufen lassen, um die Ausgangslage zu bestätigen. Danach die Release-Frage (Offene Frage 1) an den Betreiber stellen, bevor eine Release-PR vorbereitet wird.
