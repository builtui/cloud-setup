# Mitgelieferte Skills

Sie liegen unter `zusatz/<name>/SKILL.md`. Lies sie dort als Datei, auch wenn ein gleichnamiger Skill installiert ist, denn diese Fassungen sind geprüft. Verweist ein Skill auf einen anderen aus der Tabelle, nimm die Datei von hier. Verweise auf alle übrigen Skills (`arena`, `unslop`, `how`, `why`, `grilling`, `domain-modeling`, `interface-review`, `variant`, `state-machine`, `interrogate` und andere) übergehst du.

| Skill | Schritt | Wofür |
|---|---|---|
| `create-verification-skill` | 1 | wiederholbarer Weg, das echte Programm zu starten und zu bedienen |
| `ponytail-audit` | 2, jede Runde | unabhängiger Blick auf das ganze Projekt durch einen frischen Helfer |
| `security-audit` | 2, Runde 1; vor dem Urteil erneut für geänderten Code | vertiefte Sicherheitsprüfung |
| `improve-codebase-architecture` mit `codebase-design` | 2, Runde 1 | Schwächen im Aufbau finden; Umbauten sauber zuschneiden |
| `better-interface` mit allen `better-*` | 2, Runde 1 | jede Ansicht gegen feste Regeln für Bedienung und Barrierefreiheit |
| `viewport-audit` | 2, Runde 2 | jede Seite bei jeder Breite |
| `break` | 2, Runde 3 | wichtige Bausteine mit extremen Inhalten |
| `diagnosing-bugs` | 3 und 4 | Fehler zuverlässig auslösen und Ursache finden |
| `blast-radius` | 4 | Folgen einer Änderung an anderer Stelle |

Projekte ohne Oberfläche lassen die Skills für Oberflächen weg, reine Apps für iPhone und Mac die für Web-Oberflächen. Skills für bestimmte Technologien stehen in `technik.md`.

## Was hier anders gilt

Bei Widerspruch gilt der Rundumcheck. Das betrifft vor allem:

- **Nachfragen und Freigaben:** Die Skills halten teils an und fragen den Nutzer. Der Aufruf des Rundumchecks ist die Zustimmung zu allem, was unten steht. Entscheide selbst und schreib es in die Übersicht.
- **Höchstzahl an Funden** (20, 15 und ähnlich) gilt nicht. Alle belegten Funde werden erfasst.
- **„Nur ansehen, nichts beheben“, „nur ein Durchgang“, „ein Ablauf genügt“** gilt für den Helfer im jeweiligen Schritt, nicht für den Rundumcheck. Teile große Projekte auf, bis alles abgedeckt ist.
- **Berichte:** keine eigenen HTML-Berichte, keine Dateien auf dem Schreibtisch, keine englischen Berichte an den Nutzer. Funde werden Issues, Bildschirmfotos in den Arbeitsordner.
- **Hilfsseiten** von `break` und Testaufbauten löschst du nach der Auswertung wieder. Sie dürfen nie ausgeliefert werden.
- `.cursor/skills/` heißt hier `.claude/skills/`. Den dort erzeugten Prüf-Skill darfst du im Projekt behalten, er hilft später weiter.
- `improve-codebase-architecture`: nur Schritt 1 (Erkunden) und die Bewertung der Kandidaten. Kein HTML-Bericht, keine Fragerunde.

## Vertiefte Sicherheitsprüfung (`security-audit`)

Standard, sobald das Projekt Login, Schnittstellen nach außen, Zahlungen, Datei-Uploads oder personenbezogene Daten hat. Im Zweifel ja. Eine reine statische Seite ohne all das braucht nur die Punkte aus `pruefpunkte.md`.

Kopiere den Ordner zuerst in den Arbeitsordner und nutze die Kopie als `SKILL_DIR`, sonst liest die Prüfung im Zweifel ihre eigenen Dateien mit. Folge dann `UNIT-REVIEW.md`, „Quick start“, ab `advise.cjs`. Benötigt `node`. Gib alle Pfade absolut an. Lies in `UNIT-REVIEW.md` neben „Quick start“ auch „Steps“, „Second check“, „Second unit pass“ und „Cross-unit pass“, dort stehen die Befehle. Reihenfolge:

1. `advise.cjs`, dann Bedrohungsmodell, dann `plan-units.cjs`
2. alle Einheiten prüfen, Antworten nach `results/`
3. zweiter Durchgang über alle Einheiten, Antworten nach `results-2/`
4. `merge-units.cjs` mit beiden Ordnern, dann Gegenprüfung aller Funde
5. Durchgang über Einheiten hinweg, dann die weiteren Durchgänge in der Reihenfolge von `advise.cjs`
6. `final-report.cjs`; „INCOMPLETE“ oder Exit 3 heißt: genannte Lücken nachholen

Die Zeitschätzung von `advise.cjs` gilt für mittleren Aufwand und liegt hier zu niedrig.

Hast du keine Subagenten, übernimmst du die Rollen nacheinander selbst, obwohl die Anleitung das ausschließt. Die Antworten kommen in dieselben Dateien (`results/u001.json`, `check-results/check-001.json`). Im Bericht steht dann, dass die Gegenprüfung nicht unabhängig war.

Die Antworten auf die Rückfragen stehen fest:

| Frage | Antwort |
|---|---|
| Zahl der Helfer und Dauer | Ja, so viele wie berechnet. Nicht aus Sparsamkeit mit `--scope` oder `--exclude` verkleinern. |
| Modell und Aufwand | Modell der Sitzung, Aufwand hoch |
| Zweiter Durchgang über die Einheiten | Ja, alle Einheiten |
| Weitere Durchgänge, die `advise.cjs` nennt | Ja, alle |
| Paketnamen und Versionen an OSV und öffentliche Verzeichnisse senden | Ja, nur öffentliche Pakete |
| Quellcode öffentlicher Pakete laden | Ja, nur lesen, nichts daraus ausführen |
| Symbolische Links im Repo | Nicht folgen (`--skip-symlinks`), im Bericht nennen |
| Bedrohungsmodell fehlt | Zuerst als Entwurf im Arbeitsordner anlegen und mit `--threat-model` übergeben |
| Andere Repos, die Tokens ausstellen | Lesen, wenn sie angehängt sind, sonst als Lücke nennen |
| Keine abgeschottete Umgebung erkannt | In der Cloud-Sitzung weitermachen, sie ist eine Wegwerf-Umgebung. Auf dem eigenen Rechner ebenfalls, denn diese Prüfung liest nur. |

- Ergebnisse liegen im Arbeitsordner. Nach einem Abbruch startest du nur Einheiten ohne gespeichertes Ergebnis.
- Die Einheiten liest ein Helfer nur. Nachstellen übernimmst du danach in der eigenen Testumgebung, nie am Live-System.
- Bestätigte und unklare Funde aus `FINAL-REPORT.md` werden Issues nach `issues.md`. Der Bericht selbst kommt nicht ins Repo.
