Die FZ 100 LSL-Serie ist eine umfangreiche Familie digitaler integrierter Schaltungen in DTLZ-(Diode-Transistor-Logik mit Z-Diode)-Technik. Sie umfasst unter anderem Logikgatter, Pegelumsetzer, Flipflops als auch monostabile Kippstufen.

Die Grundschaltungen dieser Serie wurden in Hinblick auf optimale Störsicherheit, Leistungsaufnahme bei langsamer Arbeitsgeschwindigkeit für die monolitische intergrierte Halbleitertechnik entwickelt. Die Grundschaltung eines Gatters besteht aus der Hintereinanderschaltung eines Diodengatters (UND-Schaltung) und eines Inverters. Das LSL-Gatter realisiert also die logische Verknüpfung NAND. Das folgende Bild zeigt die Grundschaltung eines LSL-Gatters.

[[images/FZH101A.png]]

Die Z-Diode dient zur Verschiebung des Pegels am Ausgang des Diodengatters und bewirkt, dass die Inverterstufe bei Anlegen des L-Potenzials (Low) an mindestens einem Eingang des Diodengatters mit Sicherheit gesperrt ist. Steuert man alle Eingänge, A ... B im Bild, mit dem H-Potenzial (High) an, dann sind alle Gatterdioden gesperrt. Offene Eingänge entsprechen funktionsmäßig solchen, die an High liegen. Die Inverterstufe wird über den 10k Widerstand, die Z-Diode und zwei hintereinander geschalteten Transistoren (Multi-Emitter) durchgesteuert, die zusammen die Eingangsbelastbarkeit (Fan-In) erhöhen.

Die Eingangsschwelle wird durch die Summe der Schwellspannungen von der Z-Diode und den zwei SI-PN-Übergängen der Multi-Emitter-Transistoren gebildet. Zur Erhöhung der Ausgangsbelastbarkeit (Fan-Out) ist am Ausgang eine Gegentaktendstufe vorgesehen. Der Ausgangspegel im L-Zustand entspricht der Summe der Sättigungsspannungen zweier übersteuerten Transistoren. Der Ausgangspegel im H-Zustand wird durch den 390 Ohm Widerstand im Kollektorkreis und die Sättigungsspannung des oberen Transistors (High-Side-Switch Transistor) bestimmt. 

Sämtliche Schaltungen der FZ 100 LSL-Serie wurden im Kunststoff-Steckgehäuse nach DIN 41866 geliefert:

- Kunststoff-Steckgehäuse, 20 A 8, 8 Anschlüsse, DIP
- Kunststoff-Steckgehäuse, 20 A 14, 14 Anschlüsse, DIP
- Kunststoff-Steckgehäuse, 20 A 16, 16 Anschlüsse, DIP
- Kunststoff-Steckgehäuse, 20 A 16, 16 Anschlüsse für Leistungsanwendungen (TO-116)
- Kunststoff-Steckgehäuse, 20 B 18, 18 Anschlüsse, DIP
- Kunststoff-Steckgehäuse, 20 B 28, 28 Anschlüsse, DIP

Die Schaltungen der FZ 100 LSL-Serie sind für mehrere Bereiche der im Betrieb zulässigen Umgebungstemperatur verfügbar:

- Standard Tu = 0 ... +70°C (Kennzeichnung 1 bzw. B)
- Erweitert Tu = -25 ... +85°C (Kennzeichnung 5 bzw. E)
- Miltär Tu = -55 ... +125°C (Kennzeichnung 2 bzw. C)

Die wesentlichen Eigenschaften der FZ 100 LSL-Serie sind:

- breiter Einsatzbereich Speisespannung: 11,4V bis 17V (maximal 20V)
- großer Störspannungsabstand: für Low 5V und für High 8V
- geringe mittlere Leistungsaufnahme: typische 27mW pro Gatter
- Übertragungsverzögerungszeit: typisch 175ns (167ns @ 15V)
- Taktfrequenz bei Flipflops: typisch 500 khz
- geringer Eingangsstrom: bei Low < 1µA und bei High < 1,8 mA

Durch die Verwendung eines aussen anschaltbaren Kondensator kann die dynamische Störsicherheit noch weiter gesteigert werden.

Die integrierten Schaltungen der Serie FZ 100 von Siemens sind kompatibel mit der Serie FZ 100 von Valvo, sowie der Serie MZ 100 von Tesla<sup name="a1">[1](#f1)</sup>
 und teilweise kompatibel mit Schaltungen von Teledyne<sup name="a2">[2](#f2)</sup>
 der Serie 300 sowie Ferranti<sup name="a3">[3](#f3)</sup> in UK.

## Literatur
* W. Hille, O. Schneider, K. Großmann, K. Lensch: _Elektro-Fachkunde 2: Energietechnik_. Springer-Verlag. 2013. [ISBN 3322872092](https://books.google.de/books?id=M-x_BwAAQBAJ&lpg=PA276&dq=dtzl%20lsl&hl=de&pg=PA277#v=onepage&q&f=false)
* Lorenz Borucki: _Digitaltechnik_. Springer-Verlag. 2013. [ISBN 3322918009](https://books.google.de/books?id=udWfBgAAQBAJ&lpg=PA91&dq=dtzl%20lsl&hl=de&pg=PA91#v=onepage&q&f=false)

## Weblinks
* [Langsame störsichere Logik](https://de.wikipedia.org/wiki/Langsame_st%C3%B6rsichere_Logik) - (Wikipedia)

## Einzelnachweise
1. <b name="f1"></b>[↑](#a1) [Digital integrate circuits - DTL](http://www.tesla-ic.com/cat/digital/dtl/) Datenblätter von [TESLA Integrated Circuits](http://www.tesla-ic.com)
2. <b name="f2"></b>[↑](#a2) Ingo Sangmeister: [Vergleich der deutschen FZ100-Familie mit der 300er USA-Reihe](http://www.ic-ts-histo.de/fad/ics/lsl/lslvergl.htm) auf [ic-ts-histo.de](http://www.ic-ts-histo.de)
3. <a name="f3"></a>[↑](#a3) Gentlemansparks: [Looking for a functional datasheets of FZH291, FZH305, FZK101](http://control.com/thread/1026198445) @control.com
