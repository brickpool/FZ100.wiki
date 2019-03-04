## Interfaceschaltungen
Typ | Funktion
--- | ---
[FZH161/165](FZH161) | 4 **Pegelwandler LSL-TTL** mit zusätzlichen Basisanschlüssen
FZH181/185 | 4 **Pegelwandler TTL-LSL**
[FZH211S/215S](FZH211S) | 4 **NAND-Treiber/Pegelwandler** mit je 2 Eingängen und offenem Kollektor, davon 2 Gatter mit zusätzlichem Basisanschluss

## Beschreibung

In der Mehrzahl der Anwendungen arbeiten Steuergeräte in der Nähe von schweren Maschinen oder Geräten, die gleichzeitig als Störquelle angesehen werden können. Oft liegen Steuergeräte in Hybridausführung vor, die so aufgebaut sind, dass Sie an Ein- und Ausgängen aus LSL-Bausteinen und für die (interne) Schaltunglogik aus TTL-Bauteilen oder einem Mikroprozessoren bestehen.

Eine zusätzliche Anforderung hierbei ist, dass der digitale Schaltungsteil mit TTL-Pegel so einfach wie möglich an Komponenten mit höherer Leistungsanforderung anggeschaltet werden kann.

Die LSL-Serie FZ 100 besitzt hierfür spezielle integrierte Schaltkreise (sogenante Interfaceschaltungen), die die notwendigen (Pegel-)Anpassung zwischen den LSL-Elementen und internen Schaltelementen mit TTL-Pegel vornehmen, sowie gesonderte Treiberstufen zur direkten Anschaltung der Peripherie (z.B. Relais, Anzeigelampen usw.).

## Literatur
* A. Shah., Saglini, Weber: _Integrierte Schaltungen in Digitalen Systemen - Band 2: Speicher, Rechenschaltungen und Verdrahtungsprobleme_. Springer-Verlag. 1977. [ISBN 9783034857420](https://books.google.de/books?id=LDmoBgAAQBAJ&lpg=PA334&dq=978-3-0348-5742-0&hl=de&pg=PA340#v=onepage&q&f=false)
