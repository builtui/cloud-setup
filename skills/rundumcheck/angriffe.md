# Angriffe am laufenden Programm

Die Sicherheitsprüfung aus `zusatz/security-audit` liest den Code. Hier wird ausprobiert, ob das laufende Programm wirklich hält. Gehört zu Runde 3 und läuft vor dem Urteil noch einmal für alles, was sich seitdem geändert hat.

**Nur in der eigenen Testumgebung,** mit Testdaten und Testkonten. Nie am Live-System, nie gegen fremde Dienste: Zahlung, Mail, KI und Ähnliches laufen im Testmodus oder werden nachgestellt. Prüf vor dem ersten Versuch, wohin die Testumgebung Anfragen schickt und welche Datenbank sie benutzt. Gibt es keine getrennte Umgebung, baust du eine lokal auf.

**Vorbereitung:** zwei normale Konten in getrennten Kunden oder Firmen, eins je weitere Rolle, ein Zugriff ohne Anmeldung. Grundlage ist die vollständige Liste der Endpunkte und Abläufe aus Schritt 1. Zusätzlich angreifen, was nur im Browser-Code oder in der Doku auftaucht.

**Ergebnis je Zeile und Endpunkt:** *gelungen* mit Anfrage, Antwort und sichtbarer Folge, *abgewehrt* mit dem, was versucht wurde, oder *trifft nicht zu* mit Grund. Eine Fehlermeldung allein ist noch kein Einbruch, und „der Code sieht sicher aus“ ist keine Abwehr. Sieh nach jedem schreibenden Versuch in den Daten nach, was wirklich passiert ist. Gelungenes geht den üblichen Weg: Gegenprüfung, Issue, Korrektur, danach derselbe Angriff noch einmal.

## Rechte

- Jeden Endpunkt ohne Anmeldung, mit abgelaufener Anmeldung und mit der falschen Rolle aufrufen.
- Mit Konto A die Kennungen von Konto B einsetzen, getrennt für Lesen, Ändern, Löschen, Export, Dateien und Suche.
- Bei Registrierung, Profil und Einladung zusätzliche Felder mitschicken, etwa Rolle, Firma oder Freigabestatus.
- Nach Abmeldung, Passwortwechsel, Rechteentzug und Kontolöschung mit der alten Sitzung weitermachen.

## Geld und Abläufe

- Preis, Summe, Menge, Rabatt, Steuer und Währung in der Anfrage ändern. Null, negative, sehr große und gebrochene Werte einzeln versuchen.
- Schritte überspringen, vertauschen und wiederholen: Bestellung ohne Zahlung, Freigabe ohne Prüfung, Download vor dem Kauf, Erfolgsseite direkt aufrufen.
- Alles, was nur einmal gehen darf, 20-mal gleichzeitig auslösen: Gutschein, Testphase, Auszahlung, letzter Artikel, Einladung, Rechnungsnummer.
- Zahlungsmeldungen fälschen, doppelt schicken und in falscher Reihenfolge schicken.
- Grenzen des Tarifs umgehen: direkt über die Schnittstelle, mit mehreren Konten, durch Herabstufen nach der Nutzung.

## Anmeldung

- Viele falsche Passwörter und Codes schnell hintereinander, an einem Konto und über viele Konten verteilt.
- Links zum Zurücksetzen und Einladen: zweimal benutzen, nach Ablauf, für ein anderes Konto, nach Änderung der E-Mail-Adresse. Steht der Code in einer Antwort oder im Protokoll?
- Antworten und Antwortzeiten für vorhandene und nicht vorhandene Konten vergleichen.
- Sitzungsdaten verändern: Inhalt, Signatur, Ablaufzeit. Cookie-Eigenschaften in der echten Antwort ansehen.

## Eingaben

- In jedes Feld, das später irgendwo erscheint, harmlosen Testcode setzen und **jede** Stelle ansehen, die es anzeigt: Verwaltung, Mail, PDF, Export, Vorschau.
- Such-, Sortier- und Filterwerte, Dateinamen und Pfade mit Zeichen füllen, die Datenbank, Befehle oder Pfade verändern könnten.
- Adressen, die der Server abruft, auf einen eigenen Testempfänger und auf interne Adressen zeigen lassen, auch über Weiterleitungen.
- Uploads: falscher Typ mit richtigem Namen, aktiver Inhalt, riesige und ineinander gepackte Dateien. Danach die ausgelieferte Datei öffnen.
- Schreibende Anfragen von einer fremden Seite aus auslösen. Ziele für Weiterleitungen auf eine fremde Adresse setzen.

## Preisgabe

- Rohe Antworten lesen, nicht nur die Oberfläche: Passwort-Hashes, Codes, interne Notizen, Daten anderer Personen.
- Fehler auslösen und nach internen Pfaden, Abfragen und Einstellungen in Antwort und Protokoll suchen.
- Bekannte Adressen für Verwaltung, Diagnose, Quelltext-Karten und Sicherungen aufrufen.
- Hat das Programm KI-Funktionen: Anweisungen in Dokumenten, Mails und Profilfeldern verstecken und versuchen, fremde Daten oder Aktionen zu bekommen.
