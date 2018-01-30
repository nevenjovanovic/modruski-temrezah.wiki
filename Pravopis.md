# Kolacioniranje djela Nikole Modruškog: odstupanja od pravopisne norme

Pravopisne razlike u odnosu na današnju normu latinskog označavamo ondje gdje su odstupanja vrlo velika, na granici greške.

Razlike označavamo tako da unutar elementa [w](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-w.html) dodamo element [orig](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-orig.html), "contains a reading which is marked as following the original, rather than being normalized or corrected".

Primjer:

```xml

<w>Ita<lb/>liae</w>
<w><orig>ginnasiis</orig></w>
<w>aut</w>

```

Mjesta pravopisnih odstupanja mogu se pronaći npr. pomoću sljedećeg XPath izraza:

```xpath

//text//w[orig]

```

ODD shema ograničena je tako da je element `orig` dozvoljen samo kao "dijete" elementa `w`.
