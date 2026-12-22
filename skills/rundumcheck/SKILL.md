---
name: rundumcheck
description: Komplettprüfung eines ganzen Projekts bis zur Launch-Reife (Fehler, Sicherheit, Architektur, Lücken) samt Behebung. Nutzen bei „Rundumcheck“, „alles prüfen“ oder „Rundumcheck fortsetzen“.
---

# Rundumcheck

Prüfe das ganze Projekt, behebe, was du findest, und wiederhole das, bis eine komplette Runde nichts Wesentliches mehr findet. Maßstab ist der Launch: Offensichtliche und halbwegs offensichtliche Fehler, Lücken und Versäumnisse sollen danach nicht mehr drin sein.

**Genauigkeit geht vor Tempo und Verbrauch.** Der Check darf viele Sitzungen und mehrere Wochen dauern. Kürze nie ab, um zu sparen: keine Stichproben statt vollständiger Prüfung, kein „sieht gut aus“, keine ausgelassenen Bereiche. Was du nicht geprüft hast, nennst du auch so.

**Was zuerst gilt:** Ein Schwerpunkt oder eine Einschränkung beim Aufruf („nur Sicherheit“, „nur prüfen, nichts ändern“) geht diesem Ablauf vor. Bei „nur prüfen“ entstehen nur die Issues, am Code ändert sich nichts. Die Regeln des Projekts (CLAUDE.md, Projektanweisungen) gelten weiter, auch für Branches, Zusammenführen und Ausliefern.

## Was im Paket liegt

Alles Nötige liegt neben dieser Datei. Nichts muss nachgeladen oder freigegeben werden. `$PAKET` ist der Ordner, in dem diese SKILL.md liegt.

| Datei | Wann lesen |
|---|---|
| `issues.md` | beim Start: wie Funde, Stand und Zuständigkeit in GitHub-Issues stehen |
| `vorlage-stand.md` | beim Start, Vorlage für das Übersichts-Issue |
| `pruefpunkte.md` | vor jeder Prüfrunde |
| `technik.md` | in Schritt 1, sobald klar ist, womit das Projekt gebaut ist |
| `angriffe.md` | vor Runde 3: Angriffe am laufenden Programm in der Testumgebung |
| `launch.md` | vor der Launch-Prüfung |
| `zusatz-skills.md` | vor der ersten Prüfrunde: welcher mitgelieferte Skill wofür, und welche Regeln dort anders gelten |
| `zusatz/` | die mitgelieferten Skills, jeweils erst bei Bedarf lesen |

## Helfer

Mit dem Aufruf erlaubt der Nutzer Subagenten, in jeder nötigen Zahl. Lass unabhängige Bereiche parallel prüfen, höchstens zehn gleichzeitig.

- Nimm allgemeine Subagenten auf dem Modell dieser Sitzung, nicht den Typ `Explore`. Der kann auf ein kleineres Modell eingestellt sein.
- Jeder Prüf-Helfer bekommt Ziel, Bereich, die passenden Prüfpunkte und die Regeln aus „Belegen“. Er ändert nichts und liefert Funde mit Beleg sowie eine Liste dessen, was er tatsächlich gelesen und ausgeführt hat.
- Gib jedem Helfer die Pfade der Dateien, die für ihn gelten (diese SKILL.md, `pruefpunkte.md`, Projektregeln), mit dem Auftrag, sie selbst zu lesen. Erzähl Regeln nicht nur nach, dabei gehen sie verloren.
- Der Einwand eines Helfers ist ein Hinweis, kein Verbot. Prüf ihn und lass den Beleg entscheiden: ein Versuch am laufenden Programm, ein Test, die Stelle im Code. Ist er widerlegt, notier das und mach weiter. Ist er belegt, gilt er, auch wenn er ungelegen kommt.
- Ein Helfer, der eine Behauptung oder Korrektur gegenprüft, war an ihr nicht beteiligt.
- Hast du keine Subagenten, machst du dieselben Schritte nacheinander selbst und schreibst in den Bericht, dass die Gegenprüfung nicht unabhängig war.

## 0. Start oder Fortsetzung

Funde und Stand liegen in GitHub-Issues, nach `issues.md`: ein Issue je Fund, dazu ein Übersichts-Issue je Check im Hauptrepo. Such zuerst nach Issues mit dem Label `rundumcheck`, offen und geschlossen.

- **Es gibt eine offene Übersicht:** Beanspruche sie, gleiche sie mit Issues, Code und Pull Requests ab und mach beim eingetragenen nächsten Schritt weiter. Fang nicht von vorn an. Code, der sich seit der Prüfung eines Bereichs geändert hat, gilt dort wieder als offen. Arbeitet gerade eine andere Sitzung daran und hat der Nutzer nicht „fortsetzen“ gesagt, sag ihm das und fang keinen zweiten Check an.
- **Es gibt `docs/rundumcheck/stand.md`** von einer früheren Fassung, auch auf offenen Branches: Übertrag ihn vollständig in Übersicht und Issues, auch die offenen und unklaren Funde. Vergleich die Anzahl, dann ersetz den Inhalt der Datei durch einen Link zur Übersicht. Steht in der Datei noch mehr als dieser Link, ist der Übertrag nicht fertig: Schließ ihn zuerst ab, auch wenn es schon eine Übersicht gibt.
- **Sonst:** Beginne neu nach `vorlage-stand.md`.

**Nur Änderungen:** Bei „Rundumcheck für die Änderungen“ gilt der letzte abgeschlossene Check des ganzen Projekts als Grundlage, samt späterer Prüfungen von Änderungen. Checks mit nur einem Schwerpunkt zählen nicht. Prüfe alles, was sich seitdem geändert hat, samt allem, was davon abhängt (`zusatz/blast-radius`), mit denselben Regeln für Belege, Behebung und Gegenprüfung. Eine Runde je Blickwinkel genügt, bis nichts Wesentliches mehr kommt. Fehlt ein abgeschlossener Check, sag das und mach den ganzen.

Eine Sitzung kann jederzeit am Nutzungslimit enden. Schreib Ergebnisse von Helfern sofort in die Issues und halte nach jedem geprüften Bereich und jeder Korrektur die Übersicht aktuell. Hast du ein Werkzeug, mit dem du dich selbst später wieder wecken kannst, halte immer genau eine Fortsetzung in einigen Stunden geplant, solange der Check läuft, und lösche sie am Ende.

**Zugangsdaten** schreibst du nirgends hin, auch nicht gekürzt. Bei einem öffentlichen Repo gelten für Sicherheitslücken die Ausnahmen in `issues.md`.

**Arbeitsordner** für Zwischenergebnisse, außerhalb des Repos: `/mnt/project-files/rundumcheck/<repo>/`, falls `/mnt/project-files` existiert, sonst `$HOME/rundumcheck/<repo>/`. Nennt der Nutzer einen anderen, nimm den. Trag ihn in die Übersicht ein. Er kann verloren gehen, deshalb liegt dort nichts, was nicht auch in den Issues steht oder neu erzeugt werden kann.

## 1. Verstehen

1. Lies Code, Doku, Projektregeln, offene Issues und Pull Requests. Halte fest, was das Projekt leisten soll, für wen, und was es ausdrücklich verspricht (Oberfläche, Website, Doku).
2. Erfasse vollständig: Bereiche, Seiten und Ansichten, Endpunkte, Webhooks, Hintergrundaufgaben, Rollen, gespeicherte Daten, fremde Dienste. Zähle mit Suchbefehlen nach, nicht aus dem Gedächtnis. Diese Listen sind der Maßstab dafür, ob wirklich alles geprüft wurde.
3. Stell fest, womit es gebaut ist, und wähle in `technik.md` die passenden Prüfungen. Starte das Projekt, lass Build und Tests laufen und notiere den Ausgangszustand. Fehlende Werkzeuge für Build, Tests und Browser darfst du in der Cloud-Sitzung installieren. Stell außerdem fest, welcher Code mit anderen Projekten geteilt wird (`issues.md`, „Gemeinsam genutzter Code“).
4. Bau dir einen wiederholbaren Weg, das echte Programm zu bedienen, mit Testdaten und Konten für jede Rolle (`zusatz/create-verification-skill`). Den brauchst du in jeder Runde.
5. Sieh in der Git-Historie nach, wo am häufigsten geändert und repariert wurde. Dort fängst du an, der Rest kommt danach vollständig dran.

## 2. Prüfen in Runden

Jede Runde deckt das ganze Projekt ab, mit frischen Helfern, die frühere Funde nicht kennen. Wechsle den Blickwinkel, damit nicht jede Runde dieselben Stellen übersieht:

- **Runde 1, nach Bereichen:** jeder Bereich mal jeder zutreffende Punkt aus `pruefpunkte.md`. Dazu die Zusatz-Skills laut `zusatz-skills.md`, einschließlich der vertieften Sicherheitsprüfung, und die Prüfungen aus `technik.md`.
- **Runde 2, nach Abläufen:** jeder Weg eines Nutzers von Anfang bis Ende, für jede Rolle, im laufenden Programm. Dazu die Launch-Prüfung nach `launch.md`.
- **Runde 3, als Gegner:** Helfer versuchen, das Projekt zu brechen: Angreifer von außen, neugieriger Kunde mit eigenem Konto, ungeduldiger Nutzer, ausfallender Fremddienst, sehr viele Daten. Dazu vollständig die Liste aus `angriffe.md`, nur in der Testumgebung. Es zählt nur, was sie wirklich ausgelöst haben.
- **Weitere Runden:** wieder über das ganze Projekt, mit neuem Zuschnitt der Bereiche und besonders gründlich dort, wo zuletzt geändert wurde.

**Ende:** Mindestens diese drei Runden sind gelaufen, und die letzte vollständige Runde hat keinen neuen bestätigten Fund der Stufen kritisch, hoch oder mittel ergeben. Niedrige Funde sind behoben oder mit Grund als Issue offen. Finden sich nach fünf Runden an derselben Stelle immer neue Fehler, liegt die Ursache tiefer. Benenne sie und behebe sie dort oder schlag den Umbau vor.

## 3. Belegen

- Stell jeden Verdacht nach: ein Test, ein Aufruf oder ein Klickweg, der genau diesen Fehler zeigt (`zusatz/diagnosing-bugs`). Geht das nicht, beleg ihn mit Datei, Zeile und konkretem Fall: „Diese Eingabe führt zu diesem falschen Ergebnis.“ Ohne konkreten Fall kein Fund.
- Bevor du Code als ungenutzt meldest, such im ganzen Projekt danach, auch in Tests, Einstellungen und zusammengesetzten Namen.
- **Jeder Fund** geht an einen frischen Helfer mit dem Auftrag, ihn zu widerlegen. Er bekommt Behauptung, Fundstelle und Auslöser, aber nicht deine Begründung. Kleine Funde darfst du dafür bündeln. Seid ihr uneinig, entscheidet ein Versuch am laufenden Programm.
- **Bestätigt heißt: sofort ein Issue,** nach vorheriger Suche nach Doppelten (`issues.md`).
- Was unklar bleibt, bekommt ein Issue mit „unklar“ und kommt in den Bericht. Erfinde keine Probleme, um die Liste zu füllen, und verschweige keine, um fertig zu werden.
- Lehnt das Modell einen Prüfschritt aus Sicherheitsgründen ab oder bricht eine Schutzsperre ihn ab, umgeh sie nicht durch Umformulieren. Trag den Schritt als „nicht geprüft, vom Modell abgelehnt“ in die Übersicht ein, prüf den Punkt, soweit es geht, durch Lesen des Codes und mach mit dem Rest weiter. Im Bericht steht er unter dem, was offen ist. Hat dabei ein anderes Modell übernommen, nenn auch das.
- Teste auf Live-Systemen nur lesend. Keine echten Nachrichten, Bestellungen oder Zahlungen.

**Schwere** nach tatsächlicher Wirkung, auch für Funde aus Zusatz-Skills mit eigener Skala: *kritisch* = Datenverlust, fremder Zugriff, spürbar falsches Geld, Produkt nicht nutzbar. *hoch* = wichtiger Ablauf kaputt oder Schutz umgehbar unter realistischen Umständen, rechtliche Pflicht verletzt, Beträge falsch gerundet. *mittel* = Fehler mit Umweg, spürbare Lücke, Aufbau, der bald zu Fehlern führt. *niedrig* = Feinschliff.

## 4. Beheben

Arbeite von kritisch nach niedrig, ohne auf Freigabe zu warten. Kritische Lücken behebst du sofort, auch mitten in einer Runde. Lies vorher die offenen Issues im Zusammenhang: Was dieselbe Ursache hat, behebst du gemeinsam. Helfer, die gleichzeitig etwas ändern, bekommen getrennte Dateien und eigene Git-Worktrees.

1. Fehler zuverlässig auslösen, dann die Ursache beheben, nicht das Symptom. Ändert sich dabei Verhalten, gehört ein Test dazu, vorher rot und danach grün. Einen bestehenden Test nie an falsches Verhalten anpassen.
2. Dieselbe Ursache im ganzen Projekt suchen und überall beheben.
3. Bei Login, Rechten, Geld, Daten und gemeinsam genutztem Code zuerst `zusatz/blast-radius`: Was könnte woanders kaputtgehen, und welcher Versuch beweist, dass es hält?
4. **Jede Korrektur** prüft ein frischer Helfer: Ist der Fehler wirklich weg, auch auf Umwegen? Ist etwas Neues kaputt? Bei Sicherheitsthemen zusätzlich die Diff-Prüfung aus `zusatz/security-audit/DIFF-REVIEW.md`.
5. Kleine, thematisch getrennte Pull Requests mit Verweis auf ihre Issues. Führe sie selbst zusammen, wenn die Prüfungen grün sind, prüf das Ergebnis auf dem Hauptzweig nach und schließ erst dann das Issue mit Beleg.
6. Kommt dieselbe Art Fehler mehrfach vor, behebe die gemeinsame Ursache im Aufbau und sichere das Verhalten mit einem Test. Die Erkenntnis hältst du als Beobachtung fest, nach „Beobachtungen, keine Regeln“.

Dabei gilt:

- **Beobachtungen, keine Regeln:** Leite aus Funden, Rückmeldungen und Geschmacksurteilen des Nutzers keine neuen Vorgaben ab, weder in CLAUDE.md noch als Lint-Regel, Skill oder Designvorgabe. „Das passt hier nicht“ gilt für diese Stelle, nicht für immer. Eine Beobachtung nennt Anlass, Zusammenhang, Beleg (Issue, Commit) und wofür sie **nicht** gilt. Sie steht in der Übersicht unter „Beobachtungen“. Hältst du eine feste Regel für sinnvoll, schlag sie im Bericht vor, mit dem Fehler, den sie verhindert, und dem, was sie erschwert.
- **Tests sichern Verhalten,** das für Nutzer zählt und kaputtgehen kann. Kein Test, der nur einen Wortlaut, eine Farbe, eine Klasse oder einen anderen Einzelwert festschreibt. Probe: Würde er rot, obwohl jemand nur bewusst Text oder Aussehen ändert, lass ihn weg. Für solche Korrekturen genügt der Blick auf das Ergebnis, vorher und nachher. Findest du solche Tests im Projekt, sind sie ein Fund.
- **Doppeltes zusammenführen:** nur, was fachlich wirklich dasselbe ist und sich gemeinsam ändern soll. Zufällig Ähnliches bleibt getrennt. Verhalten vorher mit Tests absichern, in kleinen Schritten umbauen, alte Kopien vollständig entfernen.
- **Umbauten brauchen einen benennbaren Nutzen,** etwa eine Fehlerquelle weniger oder eine Stelle statt mehrerer zu pflegen. Reine Geschmacksfragen lässt du in Ruhe.
- Halb fertige Funktionen stellst du fertig, kleine Lücken schließt du. Größere neue Features und große Umbauten schlägst du mit Nutzen, Aufwand und Empfehlung vor. Fehlt etwas davon zwingend für den Launch, steht es als Hindernis im Urteil.
- Gefundene Zugangsdaten gelten als bekannt geworden. Entfernen reicht nicht, sie müssen erneuert werden. Erledige das selbst, wenn du darfst und nichts ausfällt.
- Frag nur, wenn Daten endgültig gelöscht würden, ein laufendes Kundensystem betroffen ist, Kosten entstehen oder nur der Nutzer die Antwort kennt. Eine einfache Frage mit Empfehlung. Sie bekommt ein Issue mit `braucht-nutzer`, steht in der Übersicht unter „Braucht den Nutzer“ und hält den Rest nicht auf.

## 5. Abschluss und Urteil

1. Hol den neuesten Stand des Hauptzweigs. Was seit der letzten Runde dazukam, wird zuerst geprüft. Das Urteil gilt für genau einen Commit, nenn ihn.
2. Alles noch einmal komplett: frische Einrichtung nach Anleitung, Build, alle Tests, alle Abläufe aus Runde 2 im laufenden Programm, Vergleich mit dem Ausgangszustand.
3. Ein frischer Helfer liest alle Änderungen des Rundumchecks im Zusammenhang und sucht neue Fehler.
4. Geh jedes Issue des Checks durch, auch in den Repos des gemeinsamen Codes. Behobene haben Pull Request und Beleg der Nachprüfung, anders geschlossene einen Grund oder Verweis, offene einen Grund. Kein Verdachtsfall ist übrig.
5. Ein zweiter frischer Helfer bekommt Übersicht und Issues mit dem Auftrag, das Urteil „launchbereit“ zu widerlegen: ungeprüfte Einträge aus den Listen von Schritt 1, Behauptungen ohne Beleg, offene Punkte aus `launch.md`, zu früh geschlossene Issues. Was er zu Recht findet, holst du nach.
6. Ist das Projekt schon live oder gehört das Ausliefern nach den Projektregeln zu deiner Arbeit: Prüf nach dem Ausliefern am Live-Stand, nur lesend, dass genau dieser Commit läuft und die wichtigsten Wege, Rechtstexte, Mails, Überwachung und Sicherungen stimmen. Sonst nenn im Bericht, dass dieser Endcheck nach dem Ausliefern noch fehlt.
7. Trag das Endurteil in die Übersicht ein. Schließ sie nur bei „launchbereit“ oder wenn ein begrenzter Auftrag („nur prüfen“, nur ein Schwerpunkt) erledigt ist. Sonst bleibt sie offen, mit „Wartet auf: <Issues>“ als nächstem Schritt. Arbeitet eine andere Sitzung an einem dieser Issues, sieh bei jeder Fortsetzung nach und übernimm es, wenn es liegen geblieben ist. Soll nach „nur prüfen“ doch behoben werden, öffne die Übersicht wieder. Offene Funde bleiben in jedem Fall offen.

Berichte dann kurz auf Deutsch und ohne Fachsprache:

1. **Urteil:** „Launchbereit“ oder „Noch nicht, weil …“, mit den Hindernissen. Solange ein Issue der Stufen kritisch, hoch oder mittel offen ist oder etwas bei Sicherheit, Geld oder Daten unklar ist, heißt es „noch nicht“.
2. Was war kaputt oder unsicher, und was ist jetzt behoben?
3. Was wurde am Aufbau verbessert?
4. Was ist noch offen, und warum? Mit Links zu den Issues.
5. Was braucht den Nutzer noch (Angaben, Entscheidungen, rechtliche Hinweise), und was konntest du nicht prüfen?
6. Welche neuen Features oder größeren Umbauten empfiehlst du, das Wichtigste zuerst?

Sag dazu, wie viele Runden liefen und was die letzte noch gefunden hat. Allgemeine Absicherungssätze lässt du weg: Dass ein Anwalt Rechtstexte freigibt und niemand Fehlerfreiheit garantiert, weiß der Nutzer. Weis einmal darauf hin, dass nach späteren Änderungen „Rundumcheck für die Änderungen“ reicht.

Endet eine Sitzung vorher, sag in ein bis zwei Sätzen, wie weit du bist und dass „Rundumcheck fortsetzen“ genau dort weitermacht.
