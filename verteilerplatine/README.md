# Verteilerplatine v0.8

**Entwurf, noch nicht gebaut oder getestet.** Die Platine verteilt Akkustrom und CAN an zwölf Motoren und trägt den NUCLEO-G431KB für Fußsensoren und Akkumessung.

![Platine von oben](doku/platine_v0.8.png)

## Eckdaten
- 100 × 136 mm, 4 Lagen, 1,6 mm
- Kupfer außen 2 oz (1 oz ist vertretbar), **innen 1 oz**, nicht die üblichen 0,5 oz
- 6S-LiPo, höchstens 25,2 V, Hauptsicherung 40 A und Not-Aus liegen außerhalb der Platine
- Zwölf Motorabgänge, je 15 A Mini-Flachsicherung
- Zwei CAN-Busse: A für M7 bis M12, B für M1 bis M6. JP1 und JP2 gesteckt ergeben einen gemeinsamen Bus.
- JP3 bis JP6 schalten die 120-Ω-Abschlüsse zu

## Stecker
| Stecker | Belegung ab Pin 1 (eckiges Lötpad) |
|---|---|
| J1 bis J12, XT30 | Minus, Plus |
| J101 bis J112, JST XA | CAN-H, CAN-L |
| J17, J18, Schraubklemme | CANable für Bus A und B |
| J19 bis J22, JST XH | 3,3 V, Signal, GND (Fußsensor 1 bis 4) |
| J15, JST XH | 5 V, Daten, GND (LED-Augen, vorerst nicht einlöten) |
| J16, JST XH | 5 V, geschaltetes Minus (Lüfter) |
| J23, JST XH | 3,3 V, GND, SDA, SCL |
| J24, Stiftleiste | 3,3 V, GND, TX, RX, D2 |
| J25, Stiftleiste 2 × 4 | D10, D6, D12, D13, A4, A5, 3,3 V, GND |

**Achtung:** J15 führt 5 V und hat dieselbe Bauform wie die Fußsensor-Stecker. An J23, J24 und J25 nur 3,3-V-Signale anschließen.

## Bestellen bei JLCPCB
1. `fertigung/Gerber_v0.8.zip` hochladen, 4 Lagen, Innenkupfer 1 oz
2. Bestückung oben, dann BOM und CPL hochladen
3. In der Vorschau prüfen: Pin 1 von U1, Q1, D17 und D18 muss oben links sein. Die Drehung ist im CPL schon korrigiert.

## Vor der ersten Bestellung
- [ ] ERC in KiCad mit v0.8 (v0.6 hatte 0 Fehler)
- [ ] Bestückungsplan mit 100 % drucken und echte Bauteile auflegen
- [ ] Sicherungshalter Keystone 3568: 15 A dauerhaft, höchstens 20 mm hoch
- [ ] Aderbelegung der Motorkabel: CAN-H und CAN-L

## Erste Inbetriebnahme
- [ ] Ohne Motoren und Jetson auf Kurzschluss zwischen Plus und Minus messen
- [ ] Labornetzteil mit 24 V und 0,5 A Strombegrenzung, 5 V am Wandler messen
- [ ] Einen Motor anschließen und testen, dann die weiteren
- [ ] Unter Last die Temperatur an M10, M3 und M9 messen
