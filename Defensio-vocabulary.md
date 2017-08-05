# Defensio ecclesiasticae libertatis - a vocabulary analysis

## A list of unique word forms

Create a list of unique word forms with the XQuery script [defensio-create-word-list.xq](). At the same time, normalise for capital letters and v / u, j / i.

The result is in [vocabulary/defensio-word-list.txt]().

## LEMLAT results

Analyse with the XQuery script [call-local-LEMLAT-defensio.xq]().

The program analysed a list of unique forms (see above).

The analysis of 6,396 forms took 56 seconds.

* No Worforms: 	6396
* No Unknown: 	359
* No Analysed: 	6037

## Process the results into unambiguous and ambiguous analyses

Use the TEI scheme elements.

Call the LEMLAT XML results file (after correcting the double quote in lemma atribute value) with the script [LEMLAT-xml-into-TEI-fragment-defensio.xq]().
