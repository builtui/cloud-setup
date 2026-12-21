# Prüfungen je Technologie

Stelle in Schritt 1 fest, was im Projekt steckt, und trag die passenden Zeilen in die Übersicht ein. Ein Projekt kann mehrere haben, zum Beispiel eine iOS-App mit Cloudflare-Server. Die Skills liegen unter `zusatz/technik/<name>/`. Für sie gelten dieselben Abweichungen wie in `zusatz-skills.md`.

**Für jedes Werkzeug und jeden Skill gilt:** Eine Meldung ist ein Verdacht, kein Fund. Sie geht durch „Belegen“ wie alles andere. Regeln für neue Projekte sind kein Grund, funktionierenden Code umzubauen. Entscheidend sind die Versionen, die das Projekt einsetzt, nicht die neuesten.

| Erkennbar an | Skills | Werkzeuge |
|---|---|---|
| `react` oder `next` in `package.json` | `react-best-practices` | React Doctor, ESLint und TypeScript des Projekts |
| `*.xcodeproj`, `*.xcproj`, `Package.swift` | siehe „Swift“ | auf dem Mac, siehe dort |
| `wrangler.toml` oder `wrangler.jsonc` | `workers-best-practices`, bei Durable Objects auch `durable-objects` | `wrangler types` abgleichen, `wrangler deploy --dry-run` |
| `composer.json` | `php-security-audit` | `composer validate`, `composer audit`, PHPStan des Projekts |
| dazu `typo3/cms-*` | `typo3-conformance` für eigene Erweiterungen | siehe „PHP“ |
| dazu `shopware/*` | keiner, siehe „PHP“ | siehe „PHP“ |
| sonstiges | keiner | übliche Prüfwerkzeuge der Sprache, Lücken-Abgleich der Pakete |

Für alle: vorhandene Prüfwerkzeuge des Projekts in strengster sinnvoller Einstellung einmal laufen lassen und unterdrückte Warnungen durchsehen. Für eine Technologie ohne eigene Zeile nimmst du die offizielle Doku der eingesetzten Version als Maßstab und nennst das im Bericht.

## React

```bash
react-doctor <app-ordner> --no-telemetry --no-supply-chain -y --blocking none --verbose --no-respect-inline-disables --json-out <arbeitsordner>/react-doctor.json
```

Fehlt der Befehl: `npx -y react-doctor@0.9.23 …` mit denselben Angaben. Das Werkzeug nicht im Projekt installieren, auch wenn es das vorschlägt. Pakete prüft der Schritt zur Sicherheit, deshalb `--no-supply-chain`. Nach den Korrekturen erneut laufen lassen und vergleichen.

## Cloudflare

Zusätzlich prüfen: Zugriffsrechte jeder Bindung (D1, R2, KV, Queues), öffentliche R2-Ordner, Migrationen auf einer Kopie, Verhalten an den Grenzen des gebuchten Tarifs, geplante Aufgaben, die doppelt oder gar nicht laufen. Nichts am Live-System ändern oder ausliefern, um etwas zu testen. `skill-feedback.md` in den Skills nicht ausführen.

## PHP, TYPO3, Shopware

- `php-security-audit`: `references/` passend zum Projekt lesen (`php-security-features`, `typo3-*`, `symfony-security` auch für Shopware, dazu Uploads, Login, Deserialisierung). `scripts/security-audit-dispatcher.sh <projekt>` sucht nur nach Textmustern und liefert viele Fehlalarme: als Hinweisliste nutzen.
- TYPO3: Version noch mit Sicherheitsupdates versorgt? Extension Scanner, eigene ViewHelper und `f:format.raw`, TypoScript mit Nutzereingaben, Rechte von Redakteuren, erreichbares Install Tool, `trustedHostsPattern`, Fehleranzeige im Live-Betrieb. `typo3-conformance` gilt für Erweiterungen, nicht für ganze Websites.
- Shopware: Version noch versorgt? Eigene Plugins und Apps: Store-API und Admin-API mit fremden Kennungen, Rechte im Admin, Preis- und Warenkorbberechnung, Steuern und Rundung, Regeln, Bestellstatus, Zahlungsrückmeldungen doppelt und verspätet, `|raw` in Vorlagen, Migrationen, Deinstallation. Ist `shopware-cli` vorhanden, `shopware-cli extension validate` für eigene Erweiterungen.
- Nie gegen den echten Shop bestellen oder die echte Datenbank verändern.

## Swift (iOS, iPadOS, macOS)

Was in der Cloud geht, läuft in der Cloud. Was einen Mac braucht, läuft im selben Check automatisch auf dem Mac des Nutzers. Beides gehört zu jeder Runde, der Nutzer muss den Mac-Teil nicht extra anstoßen.

**In der Cloud:** alles, was sich am Code belegen lässt.

| Skill | Wann |
|---|---|
| `swiftui-pro` | Runde 1, alle Ansichten |
| `swiftui-expert-skill` | Runde 2, unabhängiger zweiter Durchgang |
| `swift-concurrency-pro` | alles mit `async`, Aktoren, Tasks, Threads |
| `swiftdata-pro` / `core-data-expert` | je nach Speicher; `core-data-expert` auch für CloudKit-Abgleich |
| `swift-security-expert` | Schlüsselbund, Face ID, Verschlüsselung, Zugangsdaten |
| `swift-testing-pro` | vorhandene und neue Tests |

Zusätzlich: CloudKit-Rechte, geteilte Daten und deren Absender, Konflikte zwischen zwei Geräten, was Widgets und Mitteilungen auf dem Sperrbildschirm zeigen, Datenschutz-Manifest und Berechtigungstexte, Vollständigkeit aller Übersetzungen, Käufe samt Wiederherstellung, Migration von der zuletzt veröffentlichten Version. Ein eigener Server der App wird wie jedes andere Projekt vollständig geprüft.

**Auf dem Mac:** Läuft die Sitzung schon auf einem Mac, führst du die Schritte direkt aus. Sonst startest du sie über Remote Control. Nimm dafür den Ordner, der in der Geräteliste schon als freigegeben steht, auch wenn das Projekt in einem Unterordner davon liegt, denn dann ist keine neue Bestätigung nötig. Gib einen genauen Auftrag mit: Branch und Commit, Befehle, Geräte, erwartete Ergebnisse, und was als Ergebnis zurückkommen soll. Vorher pushen. Auf dem Mac in einem eigenen Git-Worktree arbeiten, nie im Arbeitsordner des Nutzers mit offenen Änderungen, und am Ende nur Eigenes aufräumen.

1. Sauberer Build ohne neue Warnungen, statische Analyse, alle Tests, danach mit Thread Sanitizer.
2. Alle Abläufe im Simulator: kleinstes und größtes unterstütztes Gerät, älteste und neueste unterstützte Systemversion, Hell und Dunkel, größte Schrift, VoiceOver-Beschriftungen, längste Sprache, ohne Netz.
3. Aktualisierung von der zuletzt veröffentlichten Version mit vorhandenen Daten.
4. Nach Korrekturen: der Test dazu und alles, was sie berühren kann. Korrekturen bündeln, statt für jede einzeln zu starten.
5. Was nur ein echtes Gerät zeigt (Käufe, Mitteilungen, CloudKit zwischen zwei Geräten, Kamera), kommt als kurze Liste zu „Braucht den Nutzer“.

Fehlt ein Simulator für eine schon installierte Systemversion, leg ihn an und lösch ihn am Ende wieder. Weitere Systemversionen lädst du nicht ungefragt herunter, sie sind mehrere Gigabyte groß: in der Übersicht als Lücke nennen und unter „Braucht den Nutzer“ vorschlagen. Pro Check nur ein Build und ein Simulator gleichzeitig. Wie viele Projekte parallel laufen, steuert der Nutzer. Ergebnisse nach jedem Schritt in der Übersicht speichern.

**Mac nicht erreichbar oder Freigabe fehlt:** Mach mit allem anderen weiter, trag den Mac-Teil als offen ein und versuch es bei jeder Fortsetzung erneut. Eine nötige Freigabe nennst du dem Nutzer einmal. Korrekturen heißen bis dahin „behoben, Mac-Test offen“ und werden erst nach grünem Mac-Test zusammengeführt, außer die Projektregeln sagen etwas anderes. Ohne Mac-Teil lautet das Urteil „Noch nicht, weil die Tests auf dem Mac offen sind“.
