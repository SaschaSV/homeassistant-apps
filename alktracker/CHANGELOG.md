# Änderungen

## 1.0.11

- Getränkevorlagen und KI-Chat stehen oben auf der Übersicht. Über „Nachtragen“ lässt sich für ein anderes Datum jede aktive Vorlage auswählen.
- „Eingabe“ öffnet auf jeder Seite ein eigenes Fenster mit dem aktuellen Entwurf. Der erste Tipp beim Wechsel in die eingebettete App bleibt erhalten.
- Der Jahresvergleich zeigt Gramm Reinalkohol bis heute und die gleichen Zeiträume der beiden Vorjahre. Ein Tipp auf einen Balken öffnet die zugehörige Auswertung.
- Die Eingabe bleibt bei verzögerten oder fehlgeschlagenen Statistiken verfügbar. Laufende KI-Aufträge werden nach dem Neuladen weiter abgefragt.
- Korrekturen bei Datumsfeldern, Standardwerten, Löschmeldungen und Rücknahmen.

## 1.0.9

- Zweites privates Profil über die stabile Home-Assistant-Benutzer-ID in `secondary_user_id`, ohne zusätzliche Anmeldung.
- Getrennte Datenbanken, Körperprofile, Vorlagen, KI-Einstellungen, Aufträge, Exporte, Berichte, Importvorschauen und lokale Sicherungen.
- Bestehender Bestand bleibt beim bisherigen Konto; das zweite Profil startet ohne persönliche Einträge.
- Sichtbarer eigener Profilname und Sperre offener Ansichten beim Home-Assistant-Kontowechsel.
- Geschützte Einrichtungsseite zeigt einem noch nicht freigeschalteten Konto nur seine eigene Benutzer-ID.

## 1.0.8

- Statistik startet standardmäßig mit dem aktuellen Kalenderjahr bis heute; aktive Zeitvorgaben wechseln beim Jahreswechsel automatisch mit. Frei gewählte Zeiträume bleiben erhalten.
- Bezugsjahr direkt an den Kennzahlen auf Übersicht und Statistik sichtbar.
- Der aktuelle Monat zeigt Gramm und gerundete Bieräquivalente und bleibt auch bei Auswahl eines historischen Dashboardjahres eindeutig beschriftet.
- Rechenbasis der Bieräquivalente verdeutlicht: Alkoholmenge geteilt durch 20 g, anschließend ganzzahlig gerundet.
- Fünf längste alkoholfreie Streaks seit dem 01.01.2024 mit Jahr, Beginn, Ende, Dauer und laufendem Status, unabhängig vom Statistikfilter.

## 1.0.7

- Neuer Analysebericht unter Auswertung → Bericht & Gesundheit: Jahres- und Monatsvergleiche, gleiche Vergleichszeiträume, Trinktagmengen, Kalender und längste Trinkpausen.
- Aktuelles Mengenprofil der letzten 28 und 90 Tage mit DGE-Orientierung, hohen Tagesmengen und höchster Summe in sieben aufeinanderfolgenden Tagen.
- Gesundheitliche Einordnung nach aktuell geprüften DGE-/WHO-Quellen mit sichtbarem Fachstand und Rechenbasis. Keine Diagnose oder individuelle Erkrankungswahrscheinlichkeit.
- Bericht lokal berechnet und bei Nachträgen aktualisiert; ausschließlich Konsummuster werden verwendet.
- Eigene Druckdiagramme für A4/PDF sowie ein eigenständig lesbarer HTML-Bericht zum Speichern und Drucken.

## 1.0.6

- Tage ohne Alkoholmenge gelten bis einschließlich heute automatisch als alkoholfrei. Manuelle Tagesbestätigung entfernt; Nachträge und Löschungen aktualisieren Kalender und Statistiken.
- Wochentagsmuster berücksichtigt alle Tage und zeigt Gesamtmenge, Durchschnitt sowie Trinktage statt nur manuell abgeschlossener Tage.
- Aktueller alkoholfreier Streak und Bieräquivalente direkt auf dem Dashboard. Ein Bieräquivalent entspricht 20 g Reinalkohol. Verbrauchswerte werden als ganze Zahlen angezeigt; Daten und Exporte bleiben exakt.
- KI-Timeout ohne obere Eingabegrenze; Sekundenanzeige während der Bearbeitung und Statusabfrage für längere Hintergrundaufträge.
- Export mit vorbereitetem Download, Dateifreigabe auf unterstützten Geräten und vollständiger Textansicht als Alternative innerhalb der Home-Assistant-Webansicht.

## 1.0.5

- Ein ausdrücklich bereitgestellter Verlauf wird beim ersten Start des privaten Updates automatisch in den bestehenden Bestand übernommen.
- Vorhandene Modellprofile, Einstellungen und Vorlagen bleiben erhalten. Bereits übernommene Daten werden bei Neustarts nicht erneut angelegt.
- Einträge werden vor der Übernahme validiert und die Datenbank automatisch lokal gesichert. Die Übernahme erfolgt gemeinsam in einer Transaktion.

## 1.0.4

- Speichern und Öffnen der Formulare funktionieren auch ohne `crypto.randomUUID`, etwa in älteren Android-WebViews und bei lokalem HTTP-Zugriff.
- Modellprofile zeigen beim erneuten Öffnen die gespeicherten Körperdaten; eine wiederholte Anfrage nach Verbindungsabbruch erzeugt keine doppelte Profilversion.
- Vorlagen zeigen Menge und Stärke sowie beschriftete Aktionen zum Bearbeiten, Ein-/Ausblenden und Sortieren. Die Reihenfolge wird gemeinsam und konfliktsicher gespeichert.
- Dateiauswahl ohne einschränkenden Android-Typfilter; klare Trennung zwischen Hinzufügen und vollständiger JSON-Wiederherstellung mit Vorschau.
- Alcotrack-Pro-Tagesexport mit Tage, Getränke und Alkoholkonsum [g] wird als Tagesmenge importiert. Ausgaben werden ignoriert. Keine erfundenen ml, Vol.-% oder Uhrzeiten; wiederholter Import erkennt bereits übernommene Tage.
- Tagesmengen bleiben in Auswertungen, Bearbeitung, Rücknahme und Export erhalten. Nullmengen bestätigen nicht automatisch alkoholfreie Tage.
- Datenbank- und JSON-Format unterstützen Tagesmengen; bestehende Daten werden erhalten und vor dem Update gesichert. Alte JSON-Exporte bleiben lesbar.

## 1.0.3

## Erste vollständige Anwendung

- Deutsches Tagebuch mit bearbeitbaren Getränkevorlagen, Komponentenmodus, Nachträgen und Rücknahme.
- Jahresübersicht, Kalender, freie Zeiträume, Abdeckung und nachvollziehbare Durchschnittswerte.
- Optionale Modellkurve mit Aufnahme, gemeinsamem Abbau und versionierten Profilen.
- OVHcloud-Texteingabe mit validierten Aktionen, atomaren Batches und Idempotenz.
- CSV/JSON-Transfer, Importvorschau, Sicherungspunkte und geschützter Ingress-Zugang.
- Automatische geprüfte Bereitstellung privater ARM64-/AMD64-Images.
- Vergrößerte Schrift, verschachtelte Ingress-Pfade und Netzwerkwiederholungen ohne Doppelbuchung geprüft.
- Tagesdetails und Revisionsprüfung nach Rücknahmen verbessert; Changelogversion und Historie werden automatisch ergänzt.
- Sicherungspunkte werden nach tatsächlichem Alter aufbewahrt; alte zeitlich irrelevante Einträge blockieren keine neue Modellkurve.
- Bei Mischgetränken zeigt die KI-Rückmeldung die tatsächlichen Bestandteile und bekannte Mengen.
- Registry-Verbindungs- und Authentifizierungsfehler stoppen die Veröffentlichung, statt vorhandene Tags als fehlend zu behandeln.

Keine Installation oder Aktualisierung auf Home Assistant ohne Auswahl des Nutzers.
