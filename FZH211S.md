## FZH211S/215S - Vier NAND-Treiber mit je zwei Eingängen und N-Anschluss
Typ | Temperaturbereich
--- | ---
FZH211S | 0 ... 75 °C
FZH215S | -25 ... +85 °C

## Beschreibung
Dieser Bausteintyp enthält vier getrennte NAND-Treiber mit je 2 Eingängen und [offenem Kollektor](http://de.wikipedia.org/wiki/Open-Collector-Ausgang), davon 2 Gatter mit zusätzlichem Basisanschluss (N-Anschluss) zur Verzögerung.

Bei jedem Gatter wird der Ausgang _hochohmig_ sein (H-Pegel), wenn einer oder beide Eingängen auf _Low_ sind. Sind beide Eingänge _High_, wird der Ausgang _niederohmig_ sein (L-Pegel).

Alle NAND-Gatter können unabhängig voneinander mit positiver Logik verwendet werden.

Die Eingangsschwelle ist umschaltbar auf LSL-, TTL-, und CMOS-Pegel, in Abhängigkeit von der verwendeten Speisespannung. Die zulässige Spannung am Ausgang Q beträgt maximal 30V, der Strom maximal 150mA. Die zulässige Eingangsspannung beträgt 30V. Die Summe der Ausgangsströme pro Gehäuse darf bei **FZH211S** 400mA und 350mA bei **FZH215S** nicht überschreiten. 

## Anschlussbild, Ansicht von oben

[[images/632.png]]
> Quelle: in Anlehnung an Pro Electron Datenbuch, _Integrierte Schaltungen (digital)_. 4. Ausgabe 1982

## Schaltfunktion
`Q = /(A ^ B)`

## Funktionstabelle
A | B | Q
--- | --- | ---
H | H | L
x | x | H

## Anwendung
Treiber bis 30V/150 mA, Relaistreiber und Pegelwandler.

Mit den Ausgängen sind [Wired-AND-Verknüpfungen](http://de.wikipedia.org/wiki/Wired-AND) möglich. Bei Wired-AND-Verknüpfung und N-Beschaltung müssen gleichgroße Kapazitäten Cn (typische Werte für Cn > 20nF) verwendet werden. Der gemeinsame Kollektorwiderstand Rk berechnet sich aus dem Spannungshub und den Eingangs- und Ausgangströmen nach folgender Formel:

`Rk = (Us - Uq) / (n * Iq + N * Ii)`
  
Wobei:
* Us = Versorgungsspannung von Rk
* Uq = Ausgangsspannung
* Iq = Ausgangsstrom
* Ii = Eingangsstrom
* n = Anzahl der AND-Verknüpfungen
* N = Anzahl der angeschlossenen Eingänge

## Technische Daten
Kenndaten<sup name="a1">[1](#f1)</sup> | 5V | 12,15,24V | Einheit
--- | --- | --- | ---
Speisespannung<sup name="a2">[2](#f2),</sup><sup name="a3">[3](#f3),</sup><sup name="a4">[4](#f4)</sup> | 4..7 | 9..30 | V
Eingangslastfaktor | 1 | 1 | LE
Ausganglastfaktor<sup name="a2">[2](#f2)</sup> | 10 | 10 | LE
H-Eingangsspannung<sup name="a2">[2](#f2)</sup> | 2 | 8 | V
L-Eingangsspannung<sup name="a3">[3](#f3)</sup> | 0,8 | 6 | V
Statische Störsicherheit | 1 | 5 | V
L-Ausgangsspannung | 0,7 | 1 | V
H-Eingangsstrom<sup name="a3">[3](#f3),</sup><sup name="a5">[5](#f5)</sup> | 1 | 1 | µA
L-Eingangsstrom<sup name="a5">[5](#f5)</sup> | -5 | -5 | µA
H-Ausgangssstrom<sup name="a3">[3](#f3)</sup> | 50 | 50 | µA
Speisestrom<sup name="a4">[4](#f4)</sup> | 3 | 3 | mA
R-Signal-Laufzeit<sup name="a6">[6](#f6)</sup> | ./. | 550 | ns
F-Signal-Laufzeit<sup name="a6">[6](#f6)</sup> | ./. | 200 | ns

1. <b name="f1"></b>[^](#a1)typische Werte
2. <b name="f2"></b>[^](#a2)untere Grenze
3. <b name="f3"></b>[^](#a3)obere Grenze
4. <b name="f4"></b>[^](#a4)pro Gehäuse
5. <b name="f5"></b>[^](#a5)pro Eingang
6. <b name="f3"></b>[^](#a3)Prüfschaltung 3

## Siehe auch
* [FZH161/165](FZH161)
* [FZH181/185](FZH181)

## Weblinks
* [Datenblatt als PDF](http://pdf.datasheetcatalog.com/datasheets/120/493248_DS.pdf)
