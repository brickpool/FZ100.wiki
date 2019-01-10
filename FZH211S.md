## FZH211S/215S - Vier NAND-Treiber mit je zwei Eingängen und N-Anschluss
Typ | Temperaturbereich
--- | ---
FZH211S | 0 ... 75 °C
FZH215S | -25 ... +85 °C

## Beschreibung
Dieser Bausteintyp enthält vier getrennte NAND-Treiber mit je 2 Eingängen und [offenem Kollektor](http://de.wikipedia.org/wiki/Open-Collector-Ausgang), davon 2 Gatter mit zusätzlichem Basisanschluss (N-Anschluss) zur Verzögerung.

Bei jedem Gatter wird der Ausgang _hochohmig_ sein (H-Pegel), wenn einer oder beide Eingängen auf _Low_ sind. Sind beide Eingänge _High_, wird der Ausgang _niederohmig_ sein (L-Pegel).

Alle NAND-Gatter können unabhängig voneinander mit positiver Logik verwendet werden.

Die Eingangsschwelle ist umschaltbar auf LSL-, TTL-, und CMOS-Pegel, in Abhängigkeit von der verwendeten Speisespannung. Die zulässige Spannung am Ausgang Q beträgt maximal 30V, der Strom maximal 150mA. Die zulässige Eingangsspannung beträgt 30V.

## Anschlussbild, Ansicht von oben

[[images/FZH111.png]]

## Schaltfunktion
`Q = /(A^B)`

## Funktionstabelle
A | B | Q
--- | --- | ---
H | H | L
x | x | H

## Anwendung
Treiber bis 30V/150 mA, Releaistreiber und Pegelwandler.

Mit den Ausgängen sind [Wired-AND-Verknüpfungen](http://de.wikipedia.org/wiki/Wired-AND) möglich. Bei Wired-AND-Verknüpfung und N-Beschaltung müssen gleichgroße Kapazitäten Cn verwendet werden. Der gemeinsamen Kollektorwiderstandes Rk berechnet sich aus dem Spannungshub und den Eingangs- und Ausgangströmen nach folgender Formel:

  Rk = (Us - Uq) / (n * Iq + N * Ii)
  
Wobei:
* Us = Versorgungsspannung
* Uq = Ausgangsspannung
* Iq = Ausgangsstrom
* Ii = Eingangsstrom
* n = Anzahl der AND-Verknüpfungen (für Low: n = 1 und Iq = 150mA)
* N = Anzahl der angeschlossenen Eingänge

## Technische Daten
Kenndaten<sup name="a1">[1](#f1)</sup> | 12V | 15V | Einheit
--- | --- | --- | ---
Eingangslastfaktor | 1 | 1 | LE
Ausganglastfaktor<sup name="a2">[2](#f2)</sup> | 10 | 10 | LE
Signal-Laufzeit | 175 | 195 | ns
H-Störsicherheit | 5 | 8 | V
L-Störsicherheit | 5 | 5 | V
H-Eingangsstrom<sup name="a3">[3](#f3),</sup><sup name="a4">[4](#f4)</sup> | 1 | 1 | µA
L-Eingangsstrom<sup name="a4">[4](#f4)</sup> | -0,8 | -1 | mA
H-Basisstrom<sup name="a3">[3](#f3),</sup><sup name="a4">[7](#f4)</sup> | 4 | 4 | µA
L-Basisstrom<sup name="a3">[3](#f3),</sup><sup name="a4">[7](#f4)</sup> | -6 | -7,2 | mA
Speisestrom<sup name="a6">[6](#f6)</sup> | 0,4 | 1,4 | mA
Leistungaufnahme<sup name="a6">[6](#f6)</sup> | 18 | 30 | mW

1. <b name="f1"></b>[^](#a1)typische Werte
2. <b name="f2"></b>[^](#a2)untere Grenze
3. <b name="f3"></b>[^](#a3)obere Grenze
4. <b name="f4"></b>[^](#a4)pro Eingang
5. <b name="f5"></b>[^](#a5)pro Ausgang
6. <b name="f6"></b>[^](#a6)pro Gatter
7. <b name="f7"></b>[^](#a7)pro N-Anschluss

## Siehe auch
* [FZH211/215](FZH211)

## Weblinks
* [Datenblatt als PDF](http://radio-hobby.org/uploads/datasheet/11/fzh2/fzh211s.pdf)
