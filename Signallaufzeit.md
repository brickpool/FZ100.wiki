## Mittlere Signallaufzeit
Die mittlere Signallaufzeit bzw. [Gatterlaufzeit](http://de.wikipedia.org/wiki/Gatterlaufzeit) (abgekürzt mit `tpd`) ist ein wichtiges Merkmal zur Beurteilung der digitalen Schaltkreise. Diese Zeit ist nicht nur hinsichtlich der Betriebsgeschwindigkeit, sondern auch hinsichtlich der Störungsbedingungen von Bedeutung.

Ändert sich der logische Pegel am Eingang eines digitalen Gatters, dann wird die Änderung erst nach einer gewissen Zeitverzögerung am Ausgang sichtbar. Typischerweise ist die Steilheit der [Ausgangsflanke](http://de.wikipedia.org/wiki/Signalflanke) nicht vergleichtbar mit der vom Eingang. Ursache hierfür ist der kombinierte Effekt der [Eigenkapazitäten](http://de.wikipedia.org/wiki/Millereffekt) (Ct) der internen Schaltungskomponenten und der externen Beschaltung am Ausgang. Die Definition der Gatterlaufzeit soll Anhand der folgenden Abbildung beschreiben werden:

[[images/Gatterlaufzeit.png]]

Die Abbildung zeigt die beiden Zeiten `tpdl` und `tpdh`, wobei typischerweise `tpdh > tpdl` ist. Die beiden Zeitwerte werden durch Referenzpunkte definiert, welche in der Abbildung den Spannungwert `Uref` besitzen. Für die Eingangsspannung liegt der Spannungswert für den Referenzpunkt bei 6V, was der mittleren Spannung der beiden Grenzwerte für die Eingangsspannung (`Uil(max) = 4,5V` und `Uih(min) = 7,5V`) der FZ100 LSL Serie entspricht. Für die Ausgangsspannung wird eine von der verwendeten Speisespannung (`Us = 12V` oder `Us = 15V`) abhängige Referenzspannung (`Us(12V) = 6V ` bzw. `Us(15V) = 7,5V`) verwendet.

Um die durchschnittliche bzw. mittlere Signallaufzeit `tpd` zu ermitteln werden die beiden Zeitwerte `tpdf` und `tpdh` wie folgt verwendet:
    tpd = (tpdl+tpdh)/2

Die Gatterlaufzeit ist die Summe verschiederner Signallaufzeiten (u.a. Speicherzeit und Verzögerungszeit) welche von der Größe der Versorgungsspannung des Logikelements, dem Wert der geschaltetetn Kapazität, der ohmschen Last am Ausgang und in Teilen von der Temperatur abhängt. Wenn die kapazitive Belastung zunimmt (insbesondere Werte über 100 pF), nehmen die Zeitwerte zu, während eine höhere ohmschen Last zu einer Zeitverkürzung führt. Wobei das Erhöhen der Last in der Praxis eine Erhöhung der Leistungsaufnahme bedeutet. Auch wenn die Betrachtung der Leistungsaufnahme wichtiger ist, so wird letztendlich eine Veränderung der Zeitwerte sichtbar.

Die Produktkataloge der Hersteller geben normalerweise bei allen Zeitangaben mit an, welche Prüfschaltung zugrunde liegt, sprich mit welchen Kapazitäten, bei welcher ohmschen Last und mit welchen Spannungswerten gemessen wurden. Die Messungen werden normalerweise mit einem Rechtecksignal mit einer Frequenz von 100 kHz und 1 MHz durchgeführt, wobei die [Anstiegszeit](http://de.wikipedia.org/wiki/Anstiegs-_und_Abfallzeit) `tf` bzw. [Abfallzeit](http://de.wikipedia.org/wiki/Anstiegs-_und_Abfallzeit) `tr` des Messsignals zwischen 5 und 50 ns liegt. Da die Eingangflanke am Umschaltpunkt eine relativ hohe Steigung besitzt, ist die Änderung des Ausgangspegels nahezu unabhängig von der Änderungsrate des Eingangssignals. 

Wenn die Differenz zwischen den Zeitwerten `tpdl` und `tpdh` nicht groß ist, ist auch der arithmetische Mittelwert `tpd` annährend gleich. In den verschiedenen Berechnungen kann man daher die mittlere Signallaufzeit `tpd` anstatt die Abfall- und Anstiegsverzögerungszeit nutzen. Wenn jedoch ein erheblicher Unterschied zwischen den beiden Werten besteht, sollte die Verwendung von `tpd` überdacht werden.

Im Ergebnis zeigt sich, dass bei LSL-Logik-Gattern die gemessenen Zeitwerte in der Größenordnung von einigen hundert ns (`Ct = 10-100pF`) liegen. Zum Vergleich: die typische Gatterlaufzeit bei digitalen Standard-Logik-Gattern (z.B. für [TTL-Schaltkreise](http://de.wikipedia.org/wiki/Logikfamilie#Weitere_Logikfamilien)) liegt bei wenigen zehn ns (`Ct = 10-50pF`).

## Literatur
* Siemens: Datenbuch 1974/75 Band 1 - Digitale Schaltungen MOS. Archiv der [Siemens AG](http://www.siemens.com/shi). 1974.
* U. Tietze, C. Schenk: _Halbleiter-Schaltungstechnik_. 9. Ausgabe. Springer-Verlag. 1989. [ISBN 3662119412](https://books.google.de/books?id=Ycp_BwAAQBAJ&lpg=PA219&dq=Gatterlaufzeit&hl=de&pg=PA167#v=onepage&q&f=false)
