# Vorlage für docs/rundumcheck/stand.md

```markdown
# Rundumcheck: Stand

- Begonnen: <Datum>, Commit <hash>, Modell <Name>
- Paketfassung: <Commit aus zusatz/QUELLEN.md oder Datum>
- Arbeitsordner: <Pfad>
- Runde: <n>, Status: <läuft | abgeschlossen>
- **Nächster Schritt:** <ein Satz, so genau, dass eine neue Sitzung sofort weitermachen kann>

## Projekt
Zweck, Nutzer, Versprechen. So startet und bedient man es: <Befehle, Testkonten ohne Passwörter>.
Ausgangszustand: Build <…>, Tests <…>.

## Vollständige Listen
Seiten und Ansichten, Endpunkte und Webhooks, Hintergrundaufgaben, Rollen, Daten, fremde Dienste.
Je Eintrag: zuletzt geprüft in Runde <n> bei Commit <hash>, oder offen.

## Abdeckung
| Bereich | Funktion | Login | Schnittst. | Sicherheit | Daten | Architektur | Qualität | Bedienung | Vollständig |
Werte: offen, R<n> geprüft, teilweise (Grund), nicht prüfbar (Grund), trifft nicht zu (Grund)

## Zusatz-Skills und Launch
Je Skill, je Zeile aus technik.md und je Punkt aus launch.md: Stand und Beleg.

## Mac-Teil (nur Swift)
Je Schritt: offen, läuft, grün oder Fehler, mit Commit, Gerät und Systemversion.

## Funde
| Nr. | Runde | Schwere | Was passiert wann | Beleg | Gegenprüfung | Stand | PR | Korrektur gegengeprüft |
Stand: Verdacht, bestätigt, behoben, behoben und Mac-Test offen, verworfen (Grund), unklar, zurückgestellt (Grund), Vorschlag, vertraulich

## Runden
| Runde | Zeitraum | Abgedeckt | Neue Funde kritisch / hoch / mittel / niedrig |

## Entscheidungen
Selbst Entschiedenes mit Grund.

## Braucht den Nutzer
Angaben, Entscheidungen, rechtliche Hinweise, je mit Vorschlag. Blockiert den Launch: ja oder nein.

## Endurteil
Erst am Ende: launchbereit oder noch nicht, weil …
```
