# Änderungsprotokoll / Changelog

## 2026-12-09 · Relevantere Suche

- Suchen nach Bedienelementen zeigen passende Tastenkombinationen zuerst. Bei Bedienaufgaben stehen passende Befehle vor Abschnitts- und Detailtreffern.
- Gängige deutsche Zusammensetzungen, englische Varianten und typische Bedienformulierungen sind suchbar. Die Beschreibungen zum Duplizieren in P3 und CK zeigen konkret, wie die Patternlänge mit dem Inhalt wächst.
- Anführungszeichen suchen eine genaue, groß-/kleinschreibungsunabhängige Phrase. Ein vorangestelltes Minus schließt ein Wort oder eine Phrase aus.

## 2026-12-03 · Tabellenzeilen und Lernstand

- Jede Tabellenzeile in **Nachschlagen** hat eigene Aktionen für Notizen, erneutes Ausprobieren, Favoriten und erfolgreiche Tests. Lernfilter berücksichtigen Zeilen unabhängig von der Markierung des übergeordneten Abschnitts.
- **Nach Untermenü** ist die Standardansicht des Lernstands. Gespeicherte Einträge erscheinen in der Originalreihenfolge und Hierarchie. Bei Tabellen bleiben die Originalspalten erhalten.
- Rote, gelbe und grüne Aktionen entfernen die jeweilige Markierung. **Alles entfernen** löscht nach Bestätigung sämtliche Notizen und Lernmarkierungen eines Eintrags. Der Reset wird in JSON-Backups übernommen.
- Die neuen Tabellenzeilen haben dieselben IDs in beiden Sprachversionen. Bereits gespeicherte Einträge verwenden ihre bisherigen IDs.

## 2026-12-03 · Lernfilter, Suche und Sprungverlauf

### Neu

- Lernfilter in der deutschen und englischen Referenz. Bekannte Funktionen lassen sich ausblenden. Weitere Ansichten zeigen nur Einträge zum erneuten Ausprobieren, Favoriten, erfolgreiche Tests oder Einträge ohne Testergebnis.
- Der Filter gilt für Befehle, Nachschlageabschnitte und Suchtreffer. AUX-Unterabschnitte verwenden ihre eigene Markierung. Änderungen aus der Referenz, dem Lernstand und einem JSON-Import werden sofort berücksichtigt.

### Suche und Navigation

- Treffer werden nach Hauptbereichen, Unterbereichen, Befehlen und Details angeordnet. Die Suche markiert ganze Worttreffer und erkennt geläufige deutsche und englische Entsprechungen. `Bar` trifft beispielsweise auch `Takt`, während `sonderbar` bei dieser Suche übersprungen wird.
- **Enter** fixiert das Suchergebnis. Der aktive Suchbegriff wird angezeigt. Der Suchbereich kann zusätzlich auf Bereiche, Befehle oder Details eingegrenzt werden.
- Zurück und Vorwärts stellen beim Navigieren Suchbegriff, Fixierung, Filter und Scrollposition wieder her, auch direkt nach dem ersten Klick auf einen Treffer.

### English summary

Added a learning filter for shortcuts, reference sections and search results. Search supports bilingual technical terms, whole-word highlights, pinned queries and a scope selector. Back and forward restore the search, filters and scroll position.
