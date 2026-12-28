# Inventur Vital-OS/skills-dev (Core Skills)

## App und Einstieg

**Lücken:** `repo/.dashboard/inventory.yml`, `repo/PRODUCT.md`, `repo/apps/*/PRODUCT.md` und `repo/src/views/**/AUDIT.md` fehlen. Es gibt also keine Owner-bestätigte Produkt-Wahrheit zum Abgleich. Ich habe stattdessen `APP.md` und `CLAUDE.md` als Selbstbeschreibung des Repos gelesen. Das sind Behauptungen und keine Owner-Bestätigung. `state/inventory.md` fehlt, daher gibt es keinen Verlauf.

**Einstiege, aus dem Code ermittelt:**
- Standalone: `index.html` → `main.jsx:3,7` rendert `CoreSkills`. `CoreSkills.jsx:2` re-exportiert nur `@vos-sixpack/CoreSkills.jsx`. Der Alias zeigt in `vite.config.js:23,29` auf `.sixpack-dependency` oder `../6pack-dev`. Beide Pfade liegen in diesem Checkout nicht vor. **Die eigentliche Standalone-Hülle ist hier nicht prüfbar.** Sie liegt im Repo 6pack-dev. `tests/core-skills.test.mjs:21-27` zeigt, dass diese Hülle `./embed.jsx`, `./PersistenceStatus.jsx`, `./designs/DesignSwitcher.jsx` und `./designs/index.js` einbindet. Das ist ein Test-Mock, kein Laufzeitbeleg.
- Shell/Host: `embed.jsx:14` exportiert `SkillsEmbed` (Props `route`, `onRouteChange`, `onWorkoutComplete`, `design`). Die Wahl ist `DesignHost` (`embed.jsx:65-72`, Designs A/B/C) oder `SkillsCard` (`embed.jsx:75-80`, Classic). Der Host-Aufrufer liegt außerhalb dieses Repos und ist nicht prüfbar. `docs/apps.json:5-10` beschreibt die App als Core Skills mit 6Pack.
- Routing: Standalone nutzt `?skill=<id>` im Hash (`SkillsCard.jsx:31-45`). Eingebettet gilt `route` / `onRouteChange` (`SkillsCard.jsx:747-776`, `embed.jsx:42-50`). Tastatur und Wischen laufen über `navigation.js:68` (`attachNav`).
- Native: Capacitor (`capacitor.config.json`, `android/`). Laut `APP.md:155` gibt es ein Debug-APK ohne Geräteabnahme.

## Funktionen nach View

| Bereich | Einstieg / Nutzeraufgabe | Stand | Was fehlt | Beleg |
|---|---|---|---|---|
| Skill-Liste (Classic) | Standard-Ansicht; Skills nach Kategorie, Fortschritt je Skill sehen, Zeile öffnen | benutzbar | Der Standalone-Rahmen liegt außerhalb des Repos | `SkillsCard.jsx:66-148,861`; `data/catalog.js:3`; `public/skills-catalog.v1.json` |
| Skill-Detail (Classic) | Zeile öffnen; aktuelle Stufe, Technik, Ziel, EXP-Balken, Video | benutzbar | – | `SkillsCard.jsx:595-745,850-860` |
| Skill-Wechsel per Wischen/Pfeil/Pager | ←/→, Wischen, Esc, Pager; Liste mit ↑↓ | benutzbar; bei laufendem Workout gesperrt | Eingebettet wird `current` aus der Shell-Route gespeist; Host nicht prüfbar | `navigation.js:68-120`; `SkillsCard.jsx:808-820`; `tests/navigation.test.mjs` |
| Workout-Runner | „Workout starten“; Sätze per Stoppuhr, Hold/Reps (Slider), Pause, Teiltraining, Fortsetzen, RPE, Speichern | benutzbar | Keine Geräteabnahme (`APP.md:155,178`); Thenics-Werte laut `APP.md:145-147` unverifiziert | `SkillsCard.jsx:238-368`; `runner/engine.js`; `runner/blocks.js`; `runner/lifecycle.js`; `runner/view.js` |
| Unterbrochenes Workout | Fortsetzen oder Verwerfen | benutzbar | – | `SkillsCard.jsx:644-656`; `runner/lifecycle.js` |
| Zusammenfassung / Speichern | EXP-Anzeige, RPE, speichern, danach optional Host-Callback | benutzbar | – | `SkillsCard.jsx:369-416,787-806`; `data/workoutCompletion.js:9` |
| Hold-Timer (frei) | Nur bei Hold-Stufen: Haltezeit stoppen und loggen | benutzbar | Nur im Classic-Design vorhanden | `SkillsCard.jsx:173-227,684-690` |
| Archiv und Diagramme | Frühere Sessions, Stufenverlauf, Volumen (recharts) | benutzbar | Nur im Classic-Design vorhanden (`APP.md:95`) | `SkillsCard.jsx:417-594,678-681` |
| Progression / EXP | Stufe wird nur bei 100 % EXP freigeschaltet, keine manuelle Änderung | benutzbar | – | `data/exp.js`; `data/model.js`; `tests/exp.test.mjs` |
| Übungsvideos | Demo in Vorschau und Runner, Tutorials auf Wunsch | benutzbar | Quellen und Prüfgrenzen siehe `docs/EXERCISE-VIDEOS.md` | `ExerciseVideo.jsx:14`; `exerciseVideos.json`; `SkillsCard.jsx:287,663,721` |
| Design A/B/C | Per Switcher (`?design=`/`skills:design`) oder Prop `design` | halb fertig. Liste, Detail und Runner laufen; Charts, Hold-Timer und Archiv fehlen. Der Switcher wird im Standalone-Rahmen eingebunden, nicht in diesem Repo. `CLAUDE.md` sieht die Löschung der unterlegenen Varianten vor | Entscheidung für ein Design; im Store-Build ausgeblendet | `designs/index.js:7,10-21`; `designs/DesignHost.jsx:10`; `designs/a-iron-room.js:8,142`; `designs/b-gravity-map.js`; `designs/c-riso-climb.js`; `designs/core.js`; `storeBuild.js:3` |
| Design-Switcher | Schwebender Button zum Wechseln des Designs | im Repo nur Komponente; Einbindung außerhalb (nur Test-Mock) | Rahmen nicht prüfbar | `designs/DesignSwitcher.jsx:13-19`; `tests/core-skills.test.mjs:21-27` |
| Konto / Sync | Google-Login, Auto-Sync (Firestore), „Skills-Daten löschen“ | benutzbar als Komponente; Einbindung außerhalb des Repos | Native Anmeldung und Kontolöschung offen (`docs/ANDROID-RELEASE.md`) | `PersistenceStatus.jsx:9-28`; `data/cloud.js:10-20`; `data/store.js`; `firestore/` |
| Lokale Daten | IndexedDB, localStorage, Offline-Precache | benutzbar | – | `data/local.js`; `data/store.js`; `public/skills-sw.js`; `tests/local.test.mjs` |
| Host-Übergabe | Abschluss an Fitness/VitalOS (`onWorkoutComplete`, Event `skills:workout-completed`) | benutzbar im Repo; Host-Seite nicht prüfbar | Annahme im Host nicht belegt | `data/workoutCompletion.js:1-47`; `data/designProgress.js:29`; `designs/DesignHost.jsx:59-64`; `embed.jsx:75-80` |
| Rechtsseiten | Datenschutz und Konto löschen (statisch) | benutzbar | – | `public/datenschutz.html`; `public/konto-loeschen.html`; `tests/legal-pages.test.mjs` |
| Release-/Update-Dialog | Changelog bei neuem Release | Einbindung nicht belegt. Das Plugin ist in der Vite-Konfig. Eine UI-Einbindung gibt es weder in `main.jsx` noch in `embed.jsx`; `APP.md:57` sagt, die Shell zeige den Changelog | – | `vite.config.js:33`; `scripts/vos-changelog/` |

## Nicht erreichbare oder unklare Views

- **Standalone-Rahmen `CoreSkills.jsx`:** Der Code liegt in `@vos-sixpack` (6pack-dev) und nicht im Checkout. Account-Bereich, Switcher und 6Pack-Teile (`tests/core-skills.test.mjs:21-27`) sind hier nicht belegbar. Eine Prüfung braucht den Checkout von 6pack-dev.
- **`SkillsCard.jsx:751-754`:** Die States `techniqueConfirmed`, `bothSidesConfirmed`, `assistance` und `addedLoadKg` werden gesetzt und ins Session-Event geschrieben (`SkillsCard.jsx:795-799`). Es gibt dafür keine Eingabe-UI mehr. `APP.md:176` sagt, die Eingaben seien entfernt worden. Das ist ein Rest und kein Feature.
- **`data/catalog.js:7-22` (`assessStage`):** Die Funktion verwendet die alten Aufstiegsregeln, die laut `APP.md:165-166` nicht mehr gelten. Sie wird nur von Tests und Skripten importiert (`tests/progression.test.mjs`, `scripts/test-design-integration.mjs`) und nicht von der Laufzeit. Das ist verwaister Code.
- **`runner/blocks.js.bak2`:** Backup-Datei ohne Referenz, verwaist.
- **`designs/`:** Die Erreichbarkeit hängt vom Host ab (Prop `design` in `embed.jsx:21,51` oder Switcher im externen Rahmen). Im Store-Build sind die Designs aus (`designs/index.js:12`).
- **`docs/apps.json` / `docs/apps.html`:** Beschreibung und Pages-Seite zur App. Sie sind kein Teil der App-Oberfläche.

## Änderungen seit letzter Inventur

Entfällt: `state/inventory.md` existiert nicht. Dies ist die erste Inventur. In `state/` liegen nur `README.md`, `dashboard.json`, `index.html` und `inventory.meta.json`. Ich habe sie nicht ausgewertet.
