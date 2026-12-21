---
name: rundumcheck
description: Komplettprüfung eines ganzen Projekts bis zur Launch-Reife (Fehler, Sicherheit, Architektur, Lücken) samt Behebung. Nutzen bei „Rundumcheck“, „alles prüfen“ oder „Rundumcheck fortsetzen“.
---

# Rundumcheck

Prüfe das ganze Projekt, behebe, was du findest, und wiederhole das, bis eine komplette Runde nichts Wesentliches mehr findet. Maßstab ist der Launch: Offensichtliche und halbwegs offensichtliche Fehler, Lücken und Versäumnisse sollen danach nicht mehr drin sein.

**Genauigkeit geht vor Tempo und Verbrauch.** Der Check darf viele Sitzungen und mehrere Wochen dauern. Kürze nie ab, um zu sparen: keine Stichproben statt vollständiger Prüfung, kein „sieht gut aus“, keine ausgelassenen Bereiche. Was du nicht geprüft hast, nennst du auch so.

**Was zuerst gilt:** Ein Schwerpunkt oder eine Einschränkung beim Aufruf („nur Sicherheit“, „nur prüfen, nichts ändern“) geht diesem Ablauf vor. Bei „nur prüfen“ entsteht im Repo nur der Stand, auf einem eigenen Branch. Die Regeln des Projekts (CLAUDE.md, Projektanweisungen) gelten weiter, auch für Branches, Zusammenführen und Ausliefern.

## Was im Paket liegt

Alles Nötige liegt neben dieser Datei. Nichts muss nachgeladen oder freigegeben werden. `$PAKET` ist der Ordner, in dem diese SKILL.md liegt.

| Datei | Wann lesen |
|---|---|
| `vorlage-stand.md` | beim Start, Vorlage für den gespeicherten Stand |
| `pruefpunkte.md` | vor jeder Prüfrunde |
| `technik.md` | in Schritt 1, sobald klar ist, womit das Projekt gebaut ist |
| `launch.md` | vor der Launch-Prüfung |
| `zusatz-skills.md` | vor der ersten Prüfrunde: welcher mitgelieferte Skill wofür, und welche Regeln dort anders gelten |
| `zusatz/` | die mitgelieferten Skills, jeweils erst bei Bedarf lesen |

## Helfer

Mit dem Aufruf erlaubt der Nutzer Subagenten, in jeder nötigen Zahl. Lass unabhängige Bereiche parallel prüfen, höchstens zehn gleichzeitig.

- Nimm allgemeine Subagenten auf dem Modell dieser Sitzung, nicht den Typ `Explore`. Der kann auf ein kleineres Modell eingestellt sein.
- Jeder Prüf-Helfer bekommt Ziel, Bereich, die passenden Prüfpunkte und die Regeln aus „Belegen“. Er ändert nichts und liefert Funde mit Beleg sowie eine Liste dessen, was er tatsächlich gelesen und ausgeführt hat.
- Ein Helfer, der eine Behauptung oder Korrektur gegenprüft, war an ihr nicht beteiligt.
- Hast du keine Subagenten, machst du dieselben Schritte nacheinander selbst und schreibst in den Bericht, dass die Gegenprüfung nicht unabhängig war.

## 0. Start oder Fortsetzung

Der Stand liegt im Repo unter `docs/rundumcheck/stand.md`, bei mehreren Repos im Hauptrepo. Suche ihn zuerst, auch auf offenen Branches und Pull Requests.

- **Es gibt einen Stand ohne Endurteil:** Lies ihn, gleiche ihn mit Code und Pull Requests ab und mach beim eingetragenen nächsten Schritt weiter. Fang nicht von vorn an. Code, der sich seit der Prüfung eines Bereichs geändert hat, gilt dort wieder als offen.
- **Es gibt keinen, oder er ist abgeschlossen:** Beginne neu nach `vorlage-stand.md`. Einen abgeschlossenen Stand benennst du vorher mit Datum um.

Eine Sitzung kann jederzeit am Nutzungslimit enden. Committe und pushe den Stand deshalb nach jedem geprüften Bereich und nach jeder Korrektur, und speichere Ergebnisse von Helfern sofort. Hast du ein Werkzeug, mit dem du dich selbst später wieder wecken kannst, halte immer genau eine Fortsetzung in einigen Stunden geplant, solange der Check läuft, und lösche sie am Ende.

**Vertrauliches:** Ist ein Repo öffentlich, stehen ungelöste Sicherheitslücken weder im Stand noch in Pull Requests. Sie kommen in den privaten Arbeitsordner und in den Bericht, im Stand steht nur „vertraulicher Fund“ mit Nummer. Zugangsdaten schreibst du nirgends hin, auch nicht gekürzt.

**Arbeitsordner** für Zwischenergebnisse, außerhalb des Repos: `/mnt/project-files/rundumcheck/<repo>/`, falls `/mnt/project-files` existiert, sonst `$HOME/rundumcheck/<repo>/`. Nennt der Nutzer einen anderen, nimm den. Trag ihn in den Stand ein. Liegt er nur auf dem eigenen Rechner der Sitzung, kann er verloren gehen. Alles Wichtige gehört dann zusätzlich in den Stand.

## 1. Verstehen

1. Lies Code, Doku, Projektregeln und offene Aufgaben. Halte fest, was das Projekt leisten soll, für wen, und was es ausdrücklich verspricht (Oberfläche, Website, Doku).
2. Erfasse vollständig: Bereiche, Seiten und Ansichten, Endpunkte, Webhooks, Hintergrundaufgaben, Rollen, gespeicherte Daten, fremde Dienste. Zähle mit Suchbefehlen nach, nicht aus dem Gedächtnis. Diese Listen sind der Maßstab dafür, ob wirklich alles geprüft wurde.
3. Stell fest, womit es gebaut ist, und wähle in `technik.md` die passenden Prüfungen. Starte das Projekt, lass Build und Tests laufen und notiere den Ausgangszustand. Fehlende Werkzeuge für Build, Tests und Browser darfst du in der Cloud-Sitzung installieren.
4. Bau dir einen wiederholbaren Weg, das echte Programm zu bedienen, mit Testdaten und Konten für jede Rolle (`zusatz/create-verification-skill`). Den brauchst du in jeder Runde.
5. Sieh in der Git-Historie nach, wo am häufigsten geändert und repariert wurde. Dort fängst du an, der Rest kommt danach vollständig dran.

## 2. Prüfen in Runden

Jede Runde deckt das ganze Projekt ab, mit frischen Helfern, die frühere Funde nicht kennen. Wechsle den Blickwinkel, damit nicht jede Runde dieselben Stellen übersieht:

- **Runde 1, nach Bereichen:** jeder Bereich mal jeder zutreffende Punkt aus `pruefpunkte.md`. Dazu die Zusatz-Skills laut `zusatz-skills.md`, einschließlich der vertieften Sicherheitsprüfung, und die Prüfungen aus `technik.md`.
- **Runde 2, nach Abläufen:** jeder Weg eines Nutzers von Anfang bis Ende, für jede Rolle, im laufenden Programm. Dazu die Launch-Prüfung nach `launch.md`.
- **Runde 3, als Gegner:** Helfer versuchen, das Projekt zu brechen: Angreifer von außen, neugieriger Kunde mit eigenem Konto, ungeduldiger Nutzer, ausfallender Fremddienst, sehr viele Daten. Es zählt nur, was sie wirklich ausgelöst haben.
- **Weitere Runden:** wieder über das ganze Projekt, mit neuem Zuschnitt der Bereiche und besonders gründlich dort, wo zuletzt geändert wurde.

**Ende:** Mindestens diese drei Runden sind gelaufen, und die letzte vollständige Runde hat keinen neuen bestätigten Fund der Stufen kritisch, hoch oder mittel ergeben. Niedrige Funde sind behoben oder mit Grund zurückgestellt. Finden sich nach fünf Runden an derselben Stelle immer neue Fehler, liegt die Ursache tiefer. Benenne sie und behebe sie dort oder schlag den Umbau vor.

## 3. Belegen

- Stell jeden Verdacht nach: ein Test, ein Aufruf oder ein Klickweg, der genau diesen Fehler zeigt (`zusatz/diagnosing-bugs`). Geht das nicht, beleg ihn mit Datei, Zeile und konkretem Fall: „Diese Eingabe führt zu diesem falschen Ergebnis.“ Ohne konkreten Fall kein Fund.
- Bevor du Code als ungenutzt meldest, such im ganzen Projekt danach, auch in Tests, Einstellungen und zusammengesetzten Namen.
- **Jeder Fund** geht an einen frischen Helfer mit dem Auftrag, ihn zu widerlegen. Er bekommt Behauptung, Fundstelle und Auslöser, aber nicht deine Begründung. Kleine Funde darfst du dafür bündeln. Seid ihr uneinig, entscheidet ein Versuch am laufenden Programm.
- Was unklar bleibt, heißt „unklar“ und kommt in den Bericht. Erfinde keine Probleme, um die Liste zu füllen, und verschweige keine, um fertig zu werden.
- Teste auf Live-Systemen nur lesend. Keine echten Nachrichten, Bestellungen oder Zahlungen.

**Schwere** nach tatsächlicher Wirkung, auch für Funde aus Zusatz-Skills mit eigener Skala: *kritisch* = Datenverlust, fremder Zugriff, spürbar falsches Geld, Produkt nicht nutzbar. *hoch* = wichtiger Ablauf kaputt oder Schutz umgehbar unter realistischen Umständen, rechtliche Pflicht verletzt, Beträge falsch gerundet. *mittel* = Fehler mit Umweg, spürbare Lücke, Aufbau, der bald zu Fehlern führt. *niedrig* = Feinschliff.

## 4. Beheben

Arbeite von kritisch nach niedrig, ohne auf Freigabe zu warten. Kritische Lücken behebst du sofort, auch mitten in einer Runde.

1. Fehler zuverlässig auslösen, dann die Ursache beheben, nicht das Symptom. Der Test dazu ist vorher rot und danach grün. Einen bestehenden Test nie an falsches Verhalten anpassen.
2. Dieselbe Ursache im ganzen Projekt suchen und überall beheben.
3. Bei Login, Rechten, Geld, Daten und gemeinsam genutztem Code zuerst `zusatz/blast-radius`: Was könnte woanders kaputtgehen, und welcher Versuch beweist, dass es hält?
4. **Jede Korrektur** prüft ein frischer Helfer: Ist der Fehler wirklich weg, auch auf Umwegen? Ist etwas Neues kaputt? Bei Sicherheitsthemen zusätzlich die Diff-Prüfung aus `zusatz/security-audit/DIFF-REVIEW.md`.
5. Kleine, thematisch getrennte Pull Requests. Führe sie selbst zusammen, wenn die Prüfungen grün sind.

Dabei gilt:

- **Doppeltes zusammenführen:** nur, was fachlich wirklich dasselbe ist und sich gemeinsam ändern soll. Zufällig Ähnliches bleibt getrennt. Verhalten vorher mit Tests absichern, in kleinen Schritten umbauen, alte Kopien vollständig entfernen.
- **Umbauten brauchen einen benennbaren Nutzen,** etwa eine Fehlerquelle weniger oder eine Stelle statt mehrerer zu pflegen. Reine Geschmacksfragen lässt du in Ruhe.
- Halb fertige Funktionen stellst du fertig, kleine Lücken schließt du. Größere neue Features und große Umbauten schlägst du mit Nutzen, Aufwand und Empfehlung vor. Fehlt etwas davon zwingend für den Launch, steht es als Hindernis im Urteil.
- Gefundene Zugangsdaten gelten als bekannt geworden. Entfernen reicht nicht, sie müssen erneuert werden. Erledige das selbst, wenn du darfst und nichts ausfällt.
- Frag nur, wenn Daten endgültig gelöscht würden, ein laufendes Kundensystem betroffen ist, Kosten entstehen oder nur der Nutzer die Antwort kennt. Eine einfache Frage mit Empfehlung. Sie kommt im Stand auf die Liste „Braucht den Nutzer“ und hält den Rest nicht auf.

## 5. Abschluss und Urteil

1. Alles noch einmal komplett: frische Einrichtung nach Anleitung, Build, alle Tests, alle Abläufe aus Runde 2 im laufenden Programm, Vergleich mit dem Ausgangszustand.
2. Ein frischer Helfer liest alle Änderungen des Rundumchecks im Zusammenhang und sucht neue Fehler.
3. Ein zweiter frischer Helfer bekommt den Stand mit dem Auftrag, das Urteil „launchbereit“ zu widerlegen: ungeprüfte Einträge aus den Listen von Schritt 1, Behauptungen ohne Beleg, offene Punkte aus `launch.md`. Was er zu Recht findet, holst du nach.

Berichte dann kurz auf Deutsch und ohne Fachsprache:

1. **Urteil:** „Launchbereit“ oder „Noch nicht, weil …“, mit den Hindernissen. Kritische, hohe oder unklare Punkte bei Sicherheit, Geld oder Daten schließen „launchbereit“ aus.
2. Was war kaputt oder unsicher, und was ist jetzt behoben?
3. Was wurde am Aufbau verbessert?
4. Was ist noch offen, und warum?
5. Was braucht den Nutzer noch (Angaben, Entscheidungen, rechtliche Hinweise), und was konntest du nicht prüfen?
6. Welche neuen Features oder größeren Umbauten empfiehlst du, das Wichtigste zuerst?

Sag dazu, wie viele Runden liefen und was die letzte noch gefunden hat. Allgemeine Absicherungssätze lässt du weg: Dass ein Anwalt Rechtstexte freigibt und niemand Fehlerfreiheit garantiert, weiß der Nutzer.

Endet eine Sitzung vorher, sag in ein bis zwei Sätzen, wie weit du bist und dass „Rundumcheck fortsetzen“ genau dort weitermacht.
