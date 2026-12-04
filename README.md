# lidl-refill-cloud

Bucht bei Lidl Connect automatisch die kostenlose 1-GB-Nachbuchoption, wenn weniger als 0,5 GB übrig sind.
Läuft per GitHub Actions dauerhaft: Ein Lauf prüft ~5,5 Stunden lang alle 45 Sekunden und startet dann selbst den nächsten. Der Zeitplan alle 30 Minuten dient nur als Wächter, falls die Kette abreißt. Zugangsdaten liegen als Repository-Secrets (`LIDL_USER`, `LIDL_PASS`, `STATE_KEY`).

- Pausieren: Actions → lidl-refill → „Disable workflow“
- Testmodus: Repository-Variable `LIDL_DRY_RUN=1`
- Jede Prüfung im Log zeigen: Variable `LIDL_VERBOSE=1`
- Schwelle ändern: Variable `LIDL_THRESHOLD` (Standard 0.5)
- Ereignisse (Nachbuchungen, Fehler) stehen in der Zusammenfassung jedes Laufs; bei Fehlern wird der Lauf rot markiert.

API-Aufrufe nach [majd-abed/lidl-auto-refill](https://github.com/majd-abed/lidl-auto-refill).
