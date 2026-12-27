# Funcup-Radar

Übersicht offener Boulder-Wettkämpfe in Deutschland, bei denen Hobby- und Breitensportstarts vorgesehen sind. Sortier- und filterbar nach Ü40-Wertung, Startgebühr, Quali-Format, Halle, Ort, Datum, Schwierigkeitsbandbreite und geschätzter Fahrzeit ab Darmstadt-Eberstadt.

Drei Dateien, keine Abhängigkeiten, kein Build. `index.html` im Browser öffnen genügt.

| Datei | Inhalt |
|---|---|
| `index.html` | Seite samt Wettkampfdaten im Datenblock |
| `hallen.js` | 202 Kletter- und Boulderhallen mit Koordinaten, Prüf-URL und Datum des letzten Abrufs |
| `plz.csv` | 8.298 deutsche Postleitzahlen mit Koordinaten, Grundlage der Umkreissuche |
| `logos/` | Favicons der Hallenseiten, 141 Dateien für 167 Hallen |

Die Startseite zeigt eine Deutschlandkarte als Boulderwand: jeder Wettkampf ist ein Griff an seinem Ort, rosa läuft gerade, blau kommt noch. Darunter Karten zum Suchen, Filtern, Sortieren und Merken. Über die eigene Postleitzahl lässt sich ein Umkreis setzen, der für Karte, Wettkampfliste und Hallenliste zugleich gilt.

## Warum es das gibt

Es gibt keinen zentralen Kalender für Funcups in Deutschland. Die Daten entstehen aus drei Wettkampfplattformen plus einem gezielten Scan einzelner Hallenseiten.

Das Kernproblem: **Gerade die Cups mit Ü40-Wertung stehen weder auf der Startseite der Halle noch in den Eventportalen.** Sie laufen über eigene Wettkampf-Subdomains, separate Event-Unterseiten, Vereinsseiten oder Buchungssysteme. Wer nur ein Eventportal liest, sieht genau die Wettkämpfe nicht, die Altersklassen führen.

## Aufbau

Der Datenblock steht in `index.html` zwischen den Kommentaren `=== DATENBLOCK` und `=== ENDE DATENBLOCK` als JavaScript-Array `EVENTS`. Alles darüber ist Layout, alles darunter Render- und Sortierlogik. Vergangene Termine bleiben im Datenblock stehen und werden zur Laufzeit ausgeblendet, der Text oben auf der Seite rechnet sich selbst aus den Daten.

Neue Hallen gehören nach `hallen.js`, inklusive `lat` und `lon`, sonst fehlen sie in der Umkreissuche.

### Logos

Das Feld `logo` nennt eine Datei in `logos/`. Die Dateien sind einmalig geholte Favicons der jeweiligen Hallenseite und liegen lokal im Repo, damit die Seite beim Aufruf nichts von fremden Servern nachlädt und keine Besucherdaten dorthin abfließen. Ketten teilen sich eine Datei, etwa alle Boulderwelt-Standorte.

Fehlt das Feld oder lässt sich die Datei nicht laden, zeigt die Seite ein Namenskürzel in einer aus dem Namen abgeleiteten Farbe. Es bleibt also nie ein leerer Platz.

Die Logos sind Marken der jeweiligen Betreiber und stehen hier allein zur Kennzeichnung der verlinkten Halle.

### Felder je Event

| Feld | Bedeutung |
|---|---|
| `start`, `end` | ISO-Datum, steuert Sortierung und das Aussortieren vergangener Termine |
| `dateLabel`, `dateSpan` | Anzeigetext, z. B. `28.11.` und `10:00–21:00` |
| `event`, `url`, `note` | Name, Quelle, zwei bis drei Sätze aus der Ausschreibung |
| `hall`, `city`, `state` | Halle, Ort, Bundesland-Kürzel |
| `ue40` | `true` / `false` / `null` — nur `true`, wenn eine Altersklassenwertung tatsächlich ausgeschrieben ist |
| `quali` | `true` bei Qualifikation mit Finale, `false` bei offenem Start, `null` wenn unklar |
| `levels`, `lvl8` | ausgeschriebene Schwierigkeitsbandbreite, `lvl8` nur `true`, wenn die Skala nachweislich bis Level 8 reicht |
| `fee`, `feeSort` | Euro, `0` für kostenlos, `null` wenn nicht veröffentlicht |
| `drive`, `km` | geschätzte Fahrzeit in Minuten und Straßenkilometer ab Darmstadt-Eberstadt |

## Regeln für die Datenpflege

Diese Regeln sind aus konkreten Fehlern entstanden und sollten nicht aufgeweicht werden.

- **Nichts erfinden.** Fehlende Angaben bleiben `null`. Die Seite zeigt dann „offen" beziehungsweise „nicht veröffentlicht". Keine geschätzten Gebühren.
- **Ausschreibungsseiten vollständig lesen, bis zum Ende.** Startklassen und Gebühren stehen fast immer im unteren Drittel. Gravitation 12 und der Nürnberger Bouldercup standen beide wochenlang falsch auf „Ü40 offen", weil nur der obere Abschnitt gelesen wurde.
- **Einträge mit offenen Feldern erneut abrufen.** Ausschreibungen wachsen nach: Klassen und Preise erscheinen oft erst, wenn die Voranmeldung startet.
- **Preise aus Vorjahren** gehören nicht ins `fee`-Feld, sondern als datierter Hinweis in `note`.
- **Bei Preisstaffeln** gehört die aktuell gültige Stufe in `fee`, die ganze Staffel mit Stichtagen in `note`.
- **Widersprüche nicht stillschweigend auflösen,** sondern in `note` benennen. Mehrere Portale führen falsche Jahreszahlen.
- **Levelskalen sind hallenspezifisch** und nicht vergleichbar. Level 8 in der einen Halle ist nicht Level 8 in der anderen. Niemals umrechnen.
- **Bei als geschlossen angekündigten Wettkämpfen prüfen,** ob daneben ein offenes Format läuft. Das Stuntmoves Finale war genau so ein Fall und wurde zunächst fälschlich aussortiert.
- **Disziplin zuerst bestimmen.** Einige Veranstalter schreiben nicht dazu, ob Bouldern oder Seilklettern gemeint ist.

## Quellen

Plattformen: [blocsport.net](https://blocsport.net/contests/), [kletter-event.de](https://kletter-event.de/eventuebersicht/) (am besten über die Event-Sitemap, die Übersichtsseite paginiert nicht zuverlässig), [bouldersport.de](https://bouldersport.de/wettkaempfe/alle-wettkaempfe/), [boulder-bundesliga.de](https://boulder-bundesliga.de/)

Hallen mit Altersklassenwertung: Boulder Olymp Bexbach, Einstein Köln, ROCK INN Würzburg, Rocklands Saarlouis, Rainbow Rocket Kempten, Boulderhaus Darmstadt, DAV Aschaffenburg

## Stand und Einschränkungen

- **Fahrzeiten sind Schätzungen** aus Straßendistanz, ohne Verkehr. Für belastbare Werte braucht es einen Routing-Dienst.
- **Die Liste ist nie vollständig.** Was nur auf Instagram angekündigt wird, fehlt systematisch.
- **Die Aktualisierung läuft nicht automatisch.** Ein geplanter Wochenscan existiert, hat die Seite aber noch nie fertig aktualisiert. Stand 27.12.2026: 14 Läufe seit September, alle mit Status „stopped", keiner mit „succeeded". Die Läufe seit November arbeiten bis zu 74 Minuten und brechen dann vor dem Schreibschritt ab. Jede bisherige Aktualisierung erfolgte von Hand. Wann die Daten zuletzt aktualisiert wurden, steht in der Kopf- und Fußzeile der Seite.
