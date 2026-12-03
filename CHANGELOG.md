# Änderungsprotokoll / Changelog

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
