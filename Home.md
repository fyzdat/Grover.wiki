Dva sheety (ve formátu .ods a .xlsx) umožňují simulaci Groverova algoritmu až na 10 qubitů.

Sheety obsahují dva vstupní parametry, oba jsou zadány pseudonáhodnou funkcí, ale mohou být přepsány ruční hodnotou. První parametrem je počet qubitů (pseudonáhodná funkce ho volí v rozmezí 4 až 10 qubitů), druhým parametrem je index hodnoty, pro kterou funkce f(x) vrací hodnotu 1 (pseudonáhodná funkce ho volí v celém povoleném rozmezí hodnot, tedy v rozmezí 1 až odmocnina z 2^n, kde n je aktuálně zvolený počet qubitů). Pokud tyto parametry zůstanou zadávány pseudonáhodnou funkcí, pak stačí pouze tisknout F9, což zvolí nové pseudonáhodné hodnoty a přepočítá celý sheet.

Datové sloupce sheetu jsou tyto:

- číslo položky
- hodnota funkce f(x), která pro jednu položku vrací 1, zatímco pro všechny ostatní 0
- hodnoty souřadnic iniciálního vektoru v Groverově algoritmu (tento sloupec může být chápán jako výsledek nulté iterace)
- 1. iterace: aplikace operátoru Uf (oracle)
- 1. iterace: aplikace Groverova operátoru Us
- 2. iterace: aplikace operátoru Uf (oracle)
- 2. iterace: aplikace Groverova operátoru Us (podbarveno zeleně)
...
- 42. iterace: aplikace operátoru Uf (oracle)
- 42. iterace: aplikace Groverova operátoru Us (podbarveno zeleně)

Cílem Groverova algoritmu je z původně identických hodnot souřadnic (iniciální vektor, tj. nultá iterace) maximalizovat souřadnici správné hodnoty za současné minimalizace všech ostatních souřadnic. Tím dojde k maximalizaci pravděpodobnosti, že Groverův algoritmus dá správnou odpověď (tj. najde právě tu položku, pro kterou funkce f(x) vrací hodnotu 1). K této maximalizaci dojde pro optimální počet iterací, který lze nalézt buďto vzorcem (pi/4)*2^(n/2), anebo na základě simulace v řádku nadepsaném "Hodnota souřadnice odpovídající správné položce". Tato hodnota osciluje s počtem iterací, Groverův algoritmus dává její první maximum.

Podrobný popis Groverova algoritmu viz https://en.wikipedia.org/wiki/Grover's_algorithm.