Die FZ 100 LSL-Serie ist eine umfangreiche Familie digitaler integrierter Schaltungen in DTLZ-(Diode-Transistor-Logik mit Z-Diode)-Technik. Sie umfasst unter anderem Logikgatter, Pegelumsetzer, Flipflops als auch monostabile Kippstufen.

Die Grundschaltungen dieser Serie wurden in Hinblick auf optimale Störsicherheit, Leistungsaufnahme bei langsamer Arbeitsgeschwindigkeit für die monolitische intergrierte Halbleitertechnik entwickelt. Die Grundschaltung eines Gatters besteht aus der Hintereinanderschaltung eines Diodengatters ([UND-Schaltung](http://de.wikipedia.org/wiki/Und-Gatter)) und eines [Inverters](http://de.wikipedia.org/wiki/Nicht-Gatter). Das LSL-Gatter realisiert also die logische Verknüpfung [NAND](http://de.wikipedia.org/wiki/NAND-Gatter). Das folgende Bild zeigt die Grundschaltung eines LSL-Gatters<sup name="a1">[1](#f1)</sup>.

[[images/Grundschaltung.png]]
>Quelle: Siemens Datenbuch 1974/75 Band 1. Digitale Schaltungen MOS

Die Z-Diode dient zur Verschiebung des Pegels am Ausgang des Diodengatters und bewirkt, dass die Inverterstufe bei Anlegen des L-Potenzials (_Low_) an mindestens einem Eingang des Diodengatters mit Sicherheit gesperrt ist. Steuert man alle Eingänge, A ... B im Bild, mit dem H-Potenzial (_High_) an, dann sind die zugehörigen Gatterdioden gesperrt. Offene Eingänge entsprechen funktionsmäßig solchen, die an _High_ liegen. Die Inverterstufe wird über den 10k Widerstand, die Z-Diode und zwei hintereinander geschalteten Transistoren (Multi-Emitter) durchgesteuert, die zusammen die Eingangsbelastbarkeit ([Fan-In](http://de.wikipedia.org/wiki/Fan-Out#Fan-In)) erhöhen.

Die Eingangsschwelle wird durch die Summe der Schwellspannungen von zwei SI-PN-Übergangen des Diodengatters, der Z-Diode und den zwei SI-PN-Übergängen der Multi-Emitter-Transistoren gebildet. Zur Erhöhung der Ausgangsbelastbarkeit ([Fan-Out](http://de.wikipedia.org/wiki/Fan-Out)) ist am Ausgang eine [Gegentaktendstufe](http://de.wikipedia.org/wiki/Gegentaktendstufe#Quasi-Komplementärendstufe) vorgesehen. Der Ausgangspegel im L-Zustand entspricht der Summe der Sättigungsspannung eines übersteuerten Transistoren und eines SI-PN-Überganges. Der Ausgangspegel im H-Zustand wird durch den 390 Ohm Widerstand im Kollektorkreis und die Sättigungsspannung des Transistors vom [Emitterfolger](http://de.wikipedia.org/wiki/Transistorgrundschaltungen#Kollektorschaltung_(Emitterfolger)) der Gegentaktendstufe bestimmt. 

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
- Militär Tu = -55 ... +125°C (Kennzeichnung 2 bzw. C)

Die wesentlichen Eigenschaften der FZ 100 LSL-Serie sind:

- breiter Einsatzbereich Speisespannung: 11,4V bis 17V (maximal 20V)
- großer Störspannungsabstand: für _Low_ 5V und für _High_ 8V (5V @ 12V)
- geringe mittlere Leistungsaufnahme: typische 27mW pro Gatter
- Übertragungsverzögerungszeit: typisch 175ns (167ns @ 15V)
- Taktfrequenz bei Flipflops: typisch 500 khz
- geringer Eingangsstrom: bei _Low_ < 1µA und bei _High_ < 1,8 mA

Durch die Verwendung eines aussen anschaltbaren Kondensator kann die dynamische Störsicherheit noch weiter gesteigert werden.

Die integrierten Schaltungen der Serie FZ 100 von [Siemens](http://de.wikipedia.org/wiki/Infineon#Geschichte) wurden über fast zwei Jahrzehnte produziert (ca. 1964<sup name="a2">[2](#f2)</sup> bis 1987<sup name="a3">[3](#f3)</sup>) und sind kompatibel mit der Serie FZ 100<sup name="a4">[4](#f4)</sup> (Reihe 30) von [Valvo](http://de.wikipedia.org/wiki/Valvo) sowie der Serie MZ 100<sup name="a5">[5](#f5)</sup> von [Tesla](https://de.wikipedia.org/wiki/Tesla_a.s.).

Weitere gebräuchliche Namen bzw. Marken digitaler integrierter Schaltkreisfamilien mit ähnlichen Kenndaten zur LSL-Schaltkreisfamilie lauten: DTLZ = Dioden-Transistor-Logik mit Zenerdioden (Zenerdioden-DTL-System), HLL = High Level Logic-Familie (Hochpegel-Logikfamilie), HTL = High Level Transistor Logic (Hochpegel-Transistorlogik), HNIL = High Noise Immunity Logic (Logik für hohe Störfestigkeit).

Hiezu zählen die nur in Teilen kompatiblen integrierten Schaltkreise von [Motorola](http://de.wikipedia.org/wiki/Freescale_Semiconductor) der Serie MC 660<sup name="a6">[6](#f6)</sup>, [ITT Semiconductor](https://de.wikipedia.org/wiki/Intermetall) der Serie 300<sup name="a7">[7](#f7)</sup>, [AEG-Telefunken](http://de.wikipedia.org/wiki/Telefunken_Semiconductors) der Serie FP 100<sup name="a8">[8](#f8)</sup>, [Texas Instruments](http://de.wikipedia.org/wiki/Texas_Instruments) der Serie SN 15300<sup name="a9">[9](#f9)</sup>, [Teledyne Semiconductor](http://en.wikipedia.org/wiki/Teledyne_Technologies#History) der Serie 300<sup name="a10">[10](#f10)</sup>, Serie H100/H200<sup name="a11">[11](#f11)</sup> der italienischen Elektronikfirma [SGS-ATES](https://en.wikipedia.org/wiki/STMicroelectronics#History) sowie die integrierten Schaltkreise<sup name="a12">[12](#f12)</sup> von [Ferranti](https://de.wikipedia.org/wiki/Ferranti).

## Literatur
* W. Hille, O. Schneider, K. Großmann, K. Lensch: _Elektro-Fachkunde 2: Energietechnik_. Springer-Verlag, 1991, ISBN 3322872092, S. 277 ff. ([online](https://books.google.de/books?id=M-x_BwAAQBAJ&lpg=PA276&dq=dtzl%20lsl&hl=de&pg=PA277#v=onepage&q&f=false)).
* L. Borucki: _Digitaltechnik_. Springer-Verlag, 1989, ISBN 3322918009, S. 91 ff. ([online](https://books.google.de/books?id=udWfBgAAQBAJ&lpg=PA91&dq=dtzl%20lsl&hl=de&pg=PA91#v=onepage&q&f=false)).
* F. Gütter: _Bausteine der langsamen störsicheren Logik-Serie FZ 100 in integrierter Halbleitertechnik_. In: Siemens Zeitschrift, Band 43, Teil 1, 1969, S. 21-24 ([online](https://books.google.de/books?hl=de&id=0nb2l5XUqAwC&dq=siemens+zeitschrift+1969&focus=searchwithinvolume&q=LSL)).
* Pro Electron (Hrsg.): _Datenbuch. Halbleiter / Semiconductors / Semiconducteurs. 1975/1976_. Ausgabe 4. Franzis Verlag GmbH, 1975, ISBN 3772359426.

## Weblinks
* [Dual in-line package](http://de.wikipedia.org/wiki/Dual_in-line_package) - Wikipedia
* [Langsame störsichere Logik](https://de.wikipedia.org/wiki/Langsame_st%C3%B6rsichere_Logik) - Wikipedia

## Einzelnachweise
1. <b name="f1"></b>[^](#a1)Siemens AG (Hrsg.): _Datenbuch 1974/75 Band 1. Digitale Schaltungen MOS_. 1974, S. 384 ([PDF-Datei; 2,4 MB](https://www.mikrocontroller.net/attachment/60068/Digitale_Schaltungen_1974_75.pdf)).
2. <b name="f2"></b>[^](#a2)R. Hahn: _SIMATIC - Erfolg mit System: Vom Transistor zur Totally Integrated Automation_. Publicis MCD Verlag, April 2001, ISBN 3895781150, S. 71 ([online](https://books.google.de/books?id=WmnqMTNC25wC&lpg=PP1&hl=de&pg=PA71#v=onepage&q&f=false)).
3. <b name="f3"></b>[^](#a3)R. Knäpper: _LSL Logikbaustein FZH251_. April 2003, Mediendatei Wikipedia, ([online](http://de.wikipedia.org/wiki/Langsame_st%C3%B6rsichere_Logik#/media/File:LSL_Logikbaustein_FZH251_IMGP5364.jpg)).
4. <b name="f4"></b>[^](#a4)Valvo GmbH (Hrsg.): _Produktprogramm. Professionelle Integrierte Schaltungen, Mikroprozessoren_. April 1983, S. 52-53 ([PDF-Datei; 18,4 MB](https://www.ims-refacciones-industriales.com/datasheet/FZH111.pdf)).
5. <b name="f5"></b>[^](#a5)TESLA Integrated Circuits (Hrsg.): [Digital integrate circuits - DTL](https://web.archive.org/web/20210508154437/http://www.tesla-ic.com/cat/digital/dtl/), Archiv vom 8. Mai 2021.
6. <b name="f6"></b>[^](#a6)Motorola Semiconductor Products Inc (Hrsg.): _The Integrated Circuit Data Book. MHTL Integrated Circuits_. 1968, Section 3 ([online](https://archive.org/details/bitsavers_motoroladactronics03MHTL_2135309)).
7. <b name="f7"></b>[^](#a7)ITT Semiconductors (Hrsg.): _Product Catalog 1974, High Noise Immunity Logic (Hi-Nil) IC_. 1974, Section 5, 1-56 ([online](https://archive.org/details/bitsavers_ittdataBootorProductCatalog_54440015/page/n433)).
8. <b name="f8"></b>[^](#a8)AEG-Telefunken, Fachbereich Halbleiter (Hrsg.): _Integrierte Halbleiter-Schaltungen DTLZ System, FP-Familie_. 1967
9. <b name="f9"></b>[^](#a9)Texas Instruments Inc (Hrsg.): _1971 Integrated Circuit Catalog. High-Noise-Immunity Logic (HNIL) Summary_. 1971, Section 13 ([online](https://archive.org/details/bitsavers_tidataBookrcuits13_180953)).
10. <b name="f10"></b>[^](#a10)Ingo Sangmeister: [Vergleich der deutschen FZ100-Familie mit der 300er USA-Reihe](http://www.ic-ts-histo.de/fad/ics/lsl/lslvergl.htm). In: Webseite [ic-ts-histo.de](http://www.ic-ts-histo.de), abgerufen am 18. Februar 2019.
11. <a name="f11"></a>[^](#a11)SGS-Ates Componenti elettronici S.p.A (Hrsg.): _SGS-ATES Professional Semiconductors Databook 2. 1975/76_. Mai 1975, S. 339-470 ([PDF-Datei; 6,6 MB](http://www.introni.it/pdf/SGS%20Professional%20Semiconductor%20Databook%202%20-%20Bipolar%20ICs%20-%201975%201976.pdf)).
12. <a name="f12"></a>[^](#a12)Gentlemansparks: [Looking for a functional datasheets of FZH291, FZH305, FZK101](http://control.com/thread/1026198445). In: Forumseintrag 1026198445 bei [control.com](http://control.com), abgerufen am 18. Februar 2019.
