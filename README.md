# Pluto PCBs

Platinen für den Roboterhund Pluto von WGG Robotics (Willibald-Gluck-Gymnasium Neumarkt).

| Platine | Stand | Status |
|---|---|---|
| [Verteilerplatine](verteilerplatine/) | v0.8 | Entwurf, noch nicht gebaut oder getestet |

## Ordner je Platine
- `kicad/`: Quelldateien, hier wird gearbeitet
- `fertigung/`: Gerber, Stückliste und Positionsdaten für den Hersteller
- `doku/`: Schaltplan, Bestückungsplan 1:1 und Stückliste

## So arbeiten wir
1. Vor dem Bearbeiten den neuesten Stand holen (`git pull`).
2. Immer nur eine Person bearbeitet gleichzeitig dieselbe Platine. KiCad-Dateien lassen sich schlecht zusammenführen.
3. Vor jedem Commit ERC im Schaltplan und DRC in der Platine laufen lassen.
4. Bei jeder Änderung an der Platine die Versionsnummer erhöhen und die Dateien in `fertigung/` und `doku/` neu erzeugen.
5. Den bestellten Stand als Tag markieren, zum Beispiel `verteiler-v0.8`.

## Lizenz
Apache License 2.0, siehe [LICENSE](LICENSE).
