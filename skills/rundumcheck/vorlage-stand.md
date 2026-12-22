# Vorlage für das Übersichts-Issue

Ohne GitHub-Issues dieselbe Vorlage als `docs/rundumcheck/stand.md`, dann mit einer Tabelle aller Funde.

```markdown
- Begonnen: <Datum>, Commit <hash>, Modell <Name>
- Paketfassung: <Commit von builtui/cloud-setup oder Datum>
- Umfang: <ganzes Projekt | Schwerpunkt | nur prüfen | Änderungen seit Commit …>
- Arbeitsordner: <Pfad>
- Runde: <n>, Status: <läuft | abgeschlossen>
- **Nächster Schritt:** <ein Satz, so genau, dass eine neue Sitzung sofort weitermachen kann>

## Projekt
Zweck, Nutzer, Versprechen. So startet und bedient man es: <Befehle, Testkonten ohne Passwörter>.
Ausgangszustand: Build <…>, Tests <…>.
Repos und Labels: <Repo, abweichende Labelnamen>
Gemeinsam genutzter Code: <Ordner, Quell-Repo, Stand der Kopie, weitere Projekte, die ihn nutzen>

## Vollständige Listen
Links zu den Kommentaren mit Seiten und Ansichten, Endpunkten und Webhooks, Hintergrundaufgaben, Rollen, Daten, fremden Diensten.
Je Eintrag dort: zuletzt geprüft in Runde <n> bei Commit <hash>, oder offen.

## Abdeckung
| Bereich | Funktion | Login | Schnittst. | Sicherheit | Daten | Architektur | Qualität | Bedienung | Vollständig |
Werte: offen, R<n> geprüft, teilweise (Grund), nicht prüfbar (Grund), trifft nicht zu (Grund)

## Zusatz-Skills und Launch
Je Skill, je Zeile aus technik.md und angriffe.md und je Punkt aus launch.md: Stand und Beleg.

## Mac-Teil (nur Swift)
Je Schritt: offen, läuft, grün oder Fehler, mit Commit, Gerät und Systemversion.

## Funde
Im eigenen Repo: alle Issues mit Label `rundumcheck`. Hier nur, was dort nicht steht:
- Issues in anderen Repos: <Links>
- Verdachtsfälle und Widerlegtes: <Links zu den Kommentaren>
- Vertrauliche Funde, nur bei öffentlichem Repo: <Nummern>

## Runden
| Runde | Zeitraum | Abgedeckt | Neue Funde kritisch / hoch / mittel / niedrig |

## Entscheidungen
Selbst Entschiedenes mit Grund.

## Beobachtungen
Was auch anderswo nützen könnte: Anlass, Zusammenhang, Beleg, wofür es nicht gilt. Keine Regeln.
Weitere Ablage: <nur falls die Projektregeln einen Ort für gemeinsames Wissen nennen, sonst nur hier>

## Braucht den Nutzer
Angaben, Entscheidungen, rechtliche Hinweise als Links auf ihre Issues. Blockiert den Launch: ja oder nein.

## Endurteil
Erst am Ende, für Commit <hash>: launchbereit oder noch nicht, weil …
```
