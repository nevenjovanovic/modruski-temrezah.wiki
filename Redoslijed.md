# Kolacioniranje izvora djela Nikole Modruškog: drugačiji redoslijed

Za drugačiji redoslijed u tiskanim i rukopisnim izvorima koristimo se oznakom [sic](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-sic.html), "contains text reproduced although apparently incorrect or inaccurate". Element `sic` sadrži barem dva "djeteta" [w](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-w.html), te elemente `pc` po potrebi.

Element `sic` sadrži i atribut `resp`, s VIAF identifikacijskim brojem priređivača kritičkog izdanja.

Primjer:

```xml

	<w>omnium</w>
    <sic resp="#viaf6913774">
	<w>deo</w>
    <w>rectore</w>
	</sic>
    <w>futurus</w>

```

Ovakva je mjesta moguće naći pomoću sljedećeg XPath izraza:

```xpath

//text//sic[w[2]]

```

