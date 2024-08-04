POPIS VERZE BEZ ŠUMU:

Dva sheety Grover_simulace.ods a Grover_simulace.xlsx (liší se jen formátem uložení) umožňují simulaci Groverova algoritmu až na 10 qubitů.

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


POPIS VERZE SE ŠUMEM:

Worksheety "Grover_simulace_se_sumem.ods" a "Grover_simulace_se_sumem.xlsx" jsou verze simulace Groverova algoritmu, které umožňují zadat nepřesnost jednotlivých operací prováděných během algoritmu (čili umožňují zadat šum). Každou operaci na kvantovém registru, čili změnu stavového vektoru kvantového registru, je možné provést pouze s konečnou přesností, která se vyjadřuje mírou nazývanou "fidelity". Tato míra ukazuje, nakolik věrně se stavový vektor po provedení operace liší od stavového vektoru získaného v ideálním případě, kdy by operace proběhla naprosto přesně. Hodnota fidelity je reálné číslo mezi nulou a jedničkou, které nabývá hodnoty jedna pro dva identické vektory (tedy když operace je absolutně přesná), a hodnoty nula pro dva na sebe kolmé vektory (což odpovídá "maximální nepřesnosti" operace). Předpokládá se jednotková délka stavových vektorů, protože délka stavového vektoru je fyzikálně irelevantní.

Komplement k fidelity je pomocná veličina definovaná jako (1-fidelity), určuje tedy naopak rozdílnost dvou vektorů: je nulová pro dva identické vektory a jednotková pro vektory kolmé. 

Zatímco ve verzi bez šumu (tj. ve worksheetech "Grover_simulace.ods" a "Grover_simulace.xlslx") jsou pro každou iteraci vyhrazeny dva sloupce (jeden pro operaci Uf aplikujícího kvantové oracle, a druhý pro inverzi Us kolem počátečního vektoru), tak ve verzích se šumem je v každé operaci sloupců šest: po operaci Uf se aplikuje pseudonáhodný šum (další sloupec), který ale z jednotkového vektoru vyrobí vektor nejednotkový, proto se následně vypočítá vektor s jednotkovou délkou (ještě další sloupec). Analogicky se dva dodatečné sloupce přidají po operaci Us, proto má každá iterace sloupců šest.

Verze se šumem umožňuje sledovat vliv šumu zadávaného jako komplement k fidelity (jinými slovy, zadáváme míru nepřesnosti jednotlivých kvantových operací). Pokud zvolíme míru nepřesnosti jako dostatečně velkou (např. rovnu jedné desetině), pak už pro deset qubitů se tato nepřesnost během výpočtu naakumuluje natolik, že správný výsledek nemusí mít největší míru pravděpodobnosti (jinými slovy, po teoreticky optimálním počtu iterací můžeme s větší pravděpodobností získat jiný než správný výsledek). Pro usnadnění je tato skutečnost indikována v odpovídající buňce jako hodnota "Ano" nebo "Ne".

!!! Důležitá poznámka !!!
Přepočítání sheetu je ve verzích se šumem nutné provádět stiskem Ctrl+Shift+F9, stisknutí pouze F9 vede k chybě - důvodem je zřejmě masové použití funkce RAND() v této verzi (je zde použita v celkem 80*1024+1=81921 buňkách), zatímco ve verzi bez šumu se funkce RAND() používá jen pro volbu dvou vstupních parametrů.
