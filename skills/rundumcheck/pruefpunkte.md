# Prüfpunkte

Jeder Bereich des Projekts mal jeder Punkt. Was nicht zutrifft, wird in der Übersicht mit Grund als „trifft nicht zu“ eingetragen, nicht stillschweigend ausgelassen.

## Funktion

- Jeder Ablauf von Anfang bis Ende im laufenden Programm, nicht nur im Code.
- Falsche, leere, sehr lange und ungewöhnliche Eingaben, Umlaute, Emojis, sehr große Zahlen, Null, negative Werte.
- Doppelklick, Zurück-Taste, Neuladen mitten im Vorgang, zwei Tabs, abgelaufene Sitzung.
- Verbindungsabbruch und langsame Verbindung, Wiederholung nach Fehler: Entsteht etwas doppelt?
- Verspätete Antworten: Zwei Anfragen kurz nacheinander auslösen und die erste künstlich langsamer beantworten lassen als die zweite, etwa beim schnellen Tippen in einer Suche, beim Wechsel von Filter, Tab oder Datensatz und beim automatischen Speichern. Bleibt das neuere Ergebnis stehen, oder überschreibt das alte es?
- Zwei Personen ändern gleichzeitig dasselbe.
- Rundung und Geldbeträge, Zeitzonen, Sommerzeit, Monats- und Jahreswechsel, Schaltjahr.
- Erster Eintrag, letzter Eintrag, kein Eintrag, sehr viele Einträge.
- E-Mails, Exporte, Downloads, Druck: Inhalt stimmt und kommt an.

## Login und Rechte

- Registrierung, Anmeldung, Abmeldung, Passwort-Reset, Einladung, E-Mail-Änderung, zweiter Faktor, Kontolöschung.
- Ablauf und Entzug von Sitzungen, Tokens und Links. Gilt ein alter Zugang nach Passwortwechsel oder Rechteentzug noch?
- Für jede Rolle und jeden Endpunkt: Kommt jemand an fremde Daten, wenn er Kennungen austauscht? An Funktionen, die nicht für ihn gedacht sind? Wird auf dem Server geprüft?
- Schutz gegen Durchprobieren von Passwörtern und gegen das Herausfinden, welche Konten es gibt.

## Schnittstellen

- Jeder Endpunkt und Webhook aus der Liste einzeln: Anmeldung, Rechte, Eingabeprüfung, Begrenzung, Fehlerantwort ohne Interna. Welcher ist schwächer geschützt als seine Nachbarn?
- Webhooks: Signatur geprüft, doppelte und verspätete Zustellung verkraftet?
- Fremde Dienste: Zeitlimit, Wiederholung, Ausfall, geänderte oder kaputte Antwort.

## Weitere Sicherheit

- Eingeschleuster Code (Datenbank, HTML, Befehle, Vorlagen, Pfade), gefälschte Anfragen über fremde Seiten, Abrufe interner Adressen über den Server, offene Weiterleitungen.
- Datei-Uploads: Typ, Größe, Name, Ablageort, Auslieferung.
- Zugangsdaten im Code, in der Git-Historie, im ausgelieferten Browser-Code, in Logs und Fehlermeldungen.
- Pakete mit bekannten Lücken, unsichere Voreinstellungen, Sicherheits-Header, Cookies, Cross-Origin-Freigaben, offene Verwaltungsseiten und Testzugänge.
- Missbrauch ohne Einbruch: massenhafte Anmeldungen, Spam über Formulare und Einladungen, mehrfach genutzte Testphasen und Gutscheine.
- KI-Funktionen: Können fremde Inhalte die KI zu Aktionen oder zur Herausgabe von Daten verleiten? Sind Kosten je Nutzer begrenzt?

## Daten

- Datenverlust, verschluckte Fehler, halbe Schreibvorgänge ohne Transaktion, falsche Reihenfolge.
- Regeln in der Datenbank statt nur in der Oberfläche: Eindeutigkeit, Pflichtfelder, Verweise.
- Migrationen auf leerem und auf gefülltem Bestand, Rückweg bei Fehlern.
- Umstieg von der Version, die gerade live ist, auf die neue: mit gefülltem Bestand, offenen Sitzungen und alten Clients oder App-Versionen, die noch eine Weile mit dem neuen Server reden.
- Neustart oder Absturz mitten in der Arbeit, mehrere Instanzen gleichzeitig: Läuft eine Aufgabe doppelt, oder geht sie verloren?
- Löschen und Export: vollständig, auch in Dateien, Suchindex, Zwischenspeichern und bei fremden Diensten?

## Architektur

- Ist dieselbe Logik, Komponente, Prüfung, Typ-Definition, derselbe Text oder Design-Wert mehrfach geschrieben, statt einmal vorhanden und wiederverwendet?
- Hat jede Information eine einzige Quelle, oder können zwei Stellen auseinanderlaufen?
- Sind Oberfläche, Logik und Daten getrennt, und ist klar, welcher Teil wofür zuständig ist?
- Wird dieselbe Aufgabe an verschiedenen Stellen unterschiedlich gelöst? Gilt dieselbe Geschäftsregel überall gleich?
- Muss man für einen einzigen Gedanken durch viele kleine Dateien springen? Löschprobe: Verschwindet die Komplexität, wenn ein Baustein wegfällt, war er überflüssig. Taucht sie an vielen Stellen wieder auf, hat er sich gelohnt.
- Zu große Dateien, Abhängigkeiten im Kreis, unnötige Pakete und Zwischenschichten.
- Trägt der Aufbau das, was als Nächstes geplant ist?

## Qualität und Tempo

- Toter oder unnötig komplizierter Code, unterdrückte Warnungen, vergessene TODOs, Debug-Ausgaben, Platzhalter.
- Langsame Stellen gemessen, nicht geschätzt. Abfragen pro Listeneintrag, fehlende Indizes, Listen ohne Grenze, Speicher, der nur wächst. Mit realistisch vielen Daten testen.
- Wichtige Abläufe ohne Test. Tests, die auch dann grün bleiben, wenn man den Code absichtlich kaputt macht: stichprobenartig ausprobieren und zurücksetzen.
- Veraltete oder falsche Doku.

## Bedienung

- Jede Ansicht bei 320 px, Handy, Tablet und Desktop, Hell und Dunkel, mit Screenshot.
- Lade-, Leer-, Fehler- und Erfolgszustand jeder Ansicht. Fehlermeldungen sagen, was zu tun ist.
- Komplett mit Tastatur bedienbar, Beschriftungen für Screenreader, Kontrast, 200 % Zoom, reduzierte Bewegung.
- Aktuelle Versionen von Chrome, Safari und Firefox, soweit verfügbar. Bei Apps die ältesten unterstützten Systemversionen.
- Verständliche, einheitliche Texte ohne Tippfehler, vollständige Übersetzungen, passende Datums- und Zahlenformate.
- Endgültige Aktionen fragen nach oder lassen sich rückgängig machen.

## Vollständigkeit

- Alles, was Oberfläche, Website, Doku oder offene Aufgaben versprechen: vorhanden und funktionierend?
- Knöpfe, Links und Menüpunkte ohne Funktion, halb fertige Ansichten, Beispieldaten im echten Produkt.
- Was fehlt im Alltag, das Nutzer eines solchen Produkts selbstverständlich erwarten?
