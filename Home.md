## Allgemeine Beschreibung

Die FZ 100 LSL-Serie ist eine umfangreiche Familie digitaler integrierter Schaltungen in DTLZ-(Diode-Transistor-Logik mit Z-Diode)-Technik. Sie umfasst unter anderem Logikgatter, Pegelumsetzer, Flipflops als auch monostabile Kippstufen.

Die Grundschaltungen dieser Serie wurden in Hinblick auf optimale Störsicherheit, Leistungsaufnahme bei langsamer Arbeitsgeschwindigkeit für die monolitische intergrierte Halbleitertechnik entwickelt. Die Grundschaltung eines Gatters besteht aus der Hintereinanderschaltung eines Diodengatters (UND-Schaltung) und eines Inverters. Das LSL-Gatter realisiert also die logische Verknüpfung NAND. Das folgende Bild zeigt die Grundschaltung eines LSL-Gatters.

![Aufbau eines FZH101A](https://commons.wikimedia.org/wiki/File:FZH101A_Circuit.svg)
Lizenzhinweis: [30px](https://de.wikipedia.org/wiki/Bild:Transistor_Hazard.svg) [MovGP0](https://de.wikipedia.org/wiki/Benutzer:MovGP0), [FZH101A Circuit](https://commons.wikimedia.org/wiki/File:FZH101A_Circuit.svg), [CC BY-SA 2.0 DE](https://creativecommons.org/licenses/by-sa/2.0/de/legalcode)

Die Z-Diode dient zur Verschiebung des Pegels am Ausgang des Diodengatters und bewirkt, dass die Inverterstufe bei Anlegen des L-Potenzials (Low) an mindestens einem Eingang des Diodengatters mit Sicherheit gesperrt ist. Steuert man alle Eingänge, A ... C im Bild, mit dem H-Potenzial (High) an, dann sind alle Gatterdioden gesperrt. Offene Eingänge entsprechen funktionsmäßig solchen, die an High liegen. Die Inverterstufe wird über den 10k Widerstand, die Z-Diode und zwei hintereinander geschalteten Transistoren (Multi-Emitter) durchgesteuert, die zusammen die Eingangsbelastbarkeit (Fan-In) erhöhen.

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

- wahlweiser Einsatz der Versorgungsspannung: 12V oder 15V
- großer Störspannungsabstand: typisch 5V (6,5V @ 15V)
- geringe mittlere Leistungsaufnahme: typische 16mW pro Gatter (27mW @ 15V)
- Übertragungsverzögerungszeit: typisch 175ns (167ns @ 15V)
- Zählfrequenz: 0,5 bis 2 Mhz
- geringer Eingangsstrom: bei Low < 1µA und bei High < 1,8 mA

Durch die Verwendung eines außen anschaltbaren Kondensator kann die dynamische Störsicherheit noch weiter gesteigert werden.

Die integrierten Schaltungen der Serie FZ 100 von Siemens sind kompatibel mit der Serie FZ 100 von Valvo, sowie der Serie MZ 100 von Tesla und teilweise kompatibel mit Schaltungen von Teledyne der Serie 300 sowie Ferranti in UK.

## Quellen und weiterführende Links

- Wikipedia; [Langsame störsichere Logik](https://de.wikipedia.org/wiki/Langsame_störsichere_Logik)
- Elektro-Fachkunde 2: Energietechnik; von W. Hille, O. Schneider, K. Großmann, K. Lensch; [Kap 10.2 Schaltkreisfamilien](https://books.google.de/books?id=M-x_BwAAQBAJ&lpg=PA276&dq=dtzl%20lsl&hl=de&pg=PA277#v=onepage&q&f=false)
- Digitaltechnik; von Lorenz Borucki; [Kap 6.4 Schaltkreisfamilien](https://books.google.de/books?id=udWfBgAAQBAJ&lpg=PA91&dq=dtzl%20lsl&hl=de&pg=PA91#v=onepage&q&f=false)
- TESLA Integrated Circuits; [MZ100 Datenblätter](http://www.tesla-ic.com/cat/digital/dtl/)
- ic-ts-histo.de; von Ingo Sangmeister; [Vergleich der deutschen FZ100- Familie mit der 300er USA-Reihe](http://www.ic-ts-histo.de/fad/ics/lsl/lslvergl.htm)
- control.com; by Gentlemansparks; [Looking for a functional datasheets of FZH291, FZH305, FZK101](https://control.com/thread/1026198445)FZK101](https://control.com/thread/1026198445)