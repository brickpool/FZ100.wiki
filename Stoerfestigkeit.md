Störspannungen, die zur Fehlfunktion führen könnten, werden hauptsächlich kapazitiv in das Gatter eingekoppelt und zwar überwiegend eingangsseitig Aufgrund parallel verlaufender Drähte. Diese Störsignale liegen als Impuls in Form eines exponentiell abnehmenden Signalverlauf vor, der mittels der Zeitkonstante `Tau = Ck*Rk` beschrieben werden, wobei `Ck` den kapazitiven und `Rk` der ohmschen Wert des gestörten Eingangskreises beschreibt<sup name="a1">[1](#f1)</sup>.

In der Praxis ist es schwierig, das beschriebene _typische_ Störungsmuster bereitzustellen, sodass Messungen mit Rechteckimpulsen durchgeführt werden. Alle in den Datenbüchern angegebenen Daten zum Störabstand (_dynamisch_ wie _statisch_) beziehen sich daher ausschließlich auf Prüfschaltungen, welche eingangsseitig ein Rechtecksignal verwenden.

## Statischer Störabstand
Der statische Störabstand charakterisiert die [Störfestigkeit](http://de.wikipedia.org/w/index.php?title=St%C3%B6rfestigkeit) von Störimpulsen, deren Einwirkdauer größer als die Schaltverzögerungszeit ist, ohne dass sich der Pegelzustand am Ausgangs ändert. Diese Störfestigkeit wird durch die jeweilgen Übertragungseigenschaften eines Gatters bestimmt. 

Die zugehörige Prüfschaltung ermittelt Anhand von Spannungsunterschieden die Empfindlichkeit gegenüber statischen Störungen. In der Praxis bedeutet dies das Anschalten konstanter Gleichspannungen am Eingang des Gatters und Vergleichen der zugehörigen Ausgangsspannung. Die bei der Messung aufgenommen Pegelunterschiede zwischen Ein- und Ausgangsspannung werden in relation gesetzt und ergeben eine Kenngröße, die als [statischer Störabstand](http://de.wikipedia.org/wiki/Logikpegel#Pegel) _SSA_<sup name="a2">[2](#f2)</sup> bezeichnet wird. Typischerweise besteht der größere statische Störabstand bei _High_-Pegel.

[[images/Uebertragungskennlinie_TTL-LSL.png]]
>Abb. 2 - Übertragungskennlinie eines Inverters oder NAND-Gatters

Die Abbildung zeigt den Unterschied zwischen Logik-ICs mit Standard-Logik-Pegel ([DTL](http://de.wikipedia.org/wiki/Diode-Transistor-Logik) oder [TTL](http://de.wikipedia.org/wiki/Transistor-Transistor-Logik)) und die verschiedenen LSL-Logik-Pegel für `Us = 12 V` und `Us = 15 V`. Auffällig ist, dass eine höhere Versorgungsspannung störungsfestere Logik-Pegel hervorruft. 

Aufgrund von Fertigungstoleranzen variieren die Übertragungseigenschaften, sodass sowohl der Ausgangsspannungspegel als auch der Eingangsspannungspegel in einem Toleranzbereich angeordnet werden. Für die Praxis wesentlich sind die Grenzen vom Toleranzbereich, da Sie die garantierte Funktion auch bei ungünstigsten Situation beschreiben. Die folgende Abbildung stellt die Spannungsübertragungskennlinien (_SpÜK_) für die untere und obere Grenze der Versorgungsspannung (`Us(min) = 11,4 V` und `Us(max) = 17 V`), sowie für eine typische Spannung `Us = 15V` dar: 

[[images/Uebertragungskennlinie_Us.png]]
>Abb. 3 - Übertragungskennlinie mit Us(min), Us(max) und Us(15V)

Der statische Störabstand kann Anhand der dargestellten Kennlinien bestimmt werden. Folgend ein Beispiel für `Us = 15V`:

Man stelle sich hintereinander verbundene Logik-Gatter vor, wobei _High_ am Ausgang des ersten Gatters anliegt. Im ungünstigsten Fall beträgt die Ausgangsspannung für eine Versorgungsspannung von `Us = 15V` am Gatter `Uoh(min) = 12,5V`. Diese Spannung wird an den Eingang des nächsten Gatters angelegt. Damit _High_ dort sicher erkannt wird, braucht das Gatter eine Eingangsspannung von `Uih(min) = 7,5V`. Somit ist der garantierte Störabstand für _High_ _GSA(H)_<sup name="a5">[5](#f5)</sup>:

    GSA(H) = Uoh(min) - Uih(min) = 12,5 - 7,5 = 5 V

Mit anderen Worten, sofern das Eingangssignal (vom zweiten Gatter) mit einer Störspannung kleiner 5 V überlagert ist, ändert sich der logische Pegel am Ausgang nicht. Der garantierte Störabstand für _Low_ _GSA(L)_<sup name="a5">[5](#f5)</sup> hat einen ähnlichen Ausdruck:

    GSA(L) = Uil(max) - Uol(max) = 4,5 - 1,7 = 2,8 V.

Deutlich wird, dass die Übertragungscharakteristik von der Versorgungsspannung `Us` beeinflusst wird. Eine höhere Versorgungsspannung bietet einen größeren statischen Störabstand<sup name="a3">[3](#f3)</sup> für _High_, da die anderen Spannungswerte im Wesentlichen unverändert bleiben und der Spannungspegel für den Umschaltpunkt sinkt<sup name="a4">[4](#f4)</sup>. Die Kennlinien sind aber auch von der Temperatur (der Spannungspegel für den Umschaltpunkt nimmt bei höheren Temperaturen ab) und der Belastung des Gatters abhängig (bei höheren Lasten wird der obere, fast horizontale Teil der Kurve auf ein niedrigeres Spannungsniveau abgesenkt).

## Dynamischer Störabstand
Dynamische Störungen werden als Störimpulse definiert, deren Dauer kürzer ist als die mittlere Signallaufzeit `tpd`. Besonders zu beachten ist, dass bei einer Impulsdauer kürzer als die Hälfte der mittlere Signallaufzeit, das Störsignal bedeutend sein muss, damit es überhaupt zu einer Unterbrechung kommen kann. Je länger die Gatterlaufzeit ist, desto höher wird der dynamische Störabstand.

Bei dynamischen Störungen darf die maximale Amplitude der Störspannung höher sein, als die oben beschriebene Werte für den statischen Störabstand. Der Grad der Störung wird durch die Größe der Energie vom Störsignal bestimmt, deren tatsächlicher Wert direkt proportional zum Störimpuls ist.

Die für den statischen Störabstand ermittelten Spannungswerte können als Spezialfall für den dynamischen Störabstand _DSA_ angesehen werden<sup name="a5">[5](#f5)</sup>. Die Prüfschaltung zur Ermittlung des dynamische Störabstandes wird mittels [Inverter](Inverter) oder [NAND](NAND)-Gatter unter Nutzung von Rechteckimpulsen bestimmt, deren Amplitude und Länge voneinander unabhängig, kontinuierlich geändert werden.

Das Verhalten des Gatters bei dynamischen Störungen kann besser durch Kurven als durch Kennwerte veranschaulicht werden. Hierzu wird die [Amplitude](https://de.wikipedia.org/wiki/Amplitude) des (störenden) Impulses in Abhängigkeit zur Zeit dargestellt. Die folgende Abbildung zeigt solch speziellen Kurven für _High_, wobei sich die obere auf die LSL-Serie und die untere auf eine Standard-TTL-Serie bezieht:

[[images/Uebertragungskennlinie_DSA.png]]
>Abb. 4 - DSA-Übertragungskennlinie (Quelle: in Anlehnung an Figure XI.83 und XI.84 aus _Integrierte Schaltungen in Digitalen Systemen, Band 2_<sup name="a5">[5](#f5)</sup>)

Bei positiver Logik stören nur die negativen Impulse den Zustand _High_ und für _Low_ nur die positiven Impulse. Zu beachten ist, dass kurze Impulse mit hoher Amplitude zwar die Übertragungseigenschaft des Gatters nicht beeinflussen, jedoch im Extremfall können hohe positive Spannungen größer _High_ bzw. negative Spannungen kleiner _Low_ den Baustein zerstören.

## Literatur
* W. Hilberg: _Grundlagen elektronischer Schaltungen_. 2. Auflage. Oldenbourg Verlag, 1992, ISBN 3486217623, S. 188-192 ([online](https://books.google.de/books?id=JhuBDwAAQBAJ&pg=PA188#v=twopage&q&f=false)).

## Einzelnachweise
1. <b name="f1"></b>[^](#a1)J. Franz: _EMV Störungssicherer Aufbau elektronischer Schaltungen_. 3. Auflage. Springer-Verlag, 2008, ISBN 3834892998,  S. 39-40 ([online](https://books.google.de/books?id=QXgSMh9PHOAC&pg=PA39#v=onepage&q&f=false)).
2. <b name="f2"></b>[^](#a2)A. Shah, M. Saglini, C. Weber: _Integrierte Schaltungen in Digitalen Systemen, Band 1. Schaltungstechnik, Logik, Codierung und Zähler_. Springer-Verlag, 1977, ISBN 3764305886, S. 79 ([online](https://books.google.de/books?id=Q66bBgAAQBAJ&pg=PA79#v=onepage&q&f=false)).
3. <b name="f3"></b>[^](#a3)Siemens (Hrsg.): _Datenbuch 1974/75 Band 1. Digitale Schaltungen MOS_. 1974, S. 382 ([PDF-Datei; 2,4 MB](https://www.mikrocontroller.net/attachment/60068/Digitale_Schaltungen_1974_75.pdf)).
4. <b name="f4"></b>[^](#a4)Siemens (Hrsg.): _Datenbuch 1974/75 Band 1. Digitale Schaltungen MOS_. 1974, S. 161 ([PDF-Datei; 14,4 MB](http://www.fecegypt.com/uploads/dataSheet/1481030311_fzh171-etc.pdf)).
5. <b name="f5"></b>[^](#a5)A. Shah, M. Saglini, C. Weber: _Integrierte Schaltungen in Digitalen Systemen, Band 2: Speicher, Rechenschaltungen und Verdrahtungsprobleme_. Springer-Verlag, 1977, ISBN 3034857438, S. 334-335 ([online](https://books.google.de/books?id=LDmoBgAAQBAJ&pg=PA334#v=onepage&q&f=false)).
