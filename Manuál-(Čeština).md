# Outer Space
Outer Space je tahová strategie typu 4X, hraná online. Vaším cílem je dosáhnout zvolení galaktickým císařem, a nezáleží zda zvolíte diplomatickou cestu domluvy s ostatními hráči, nebo zužitkujete ekonomickou či vědeckou převahu vaší říše. A pokud všechno selže, vždy si své sousedy můžete podmanit za pomoci majestátných flotil a strategického důvtipu.

## Instalace
Outer Space ke své funkci vyžaduje ```python2.7``` a knihovnu ```pygame```. Python lze stáhnout na [oficiálních stránkách](https://www.python.org/downloads/release/python-2713/), ```pygame``` si dokáže hra obstarat sama, popřípadě využije ten co je na systému. Ke správnému fungování vyžaduje alespoň verzi ```pygame-1.9.1```

Samotná hra nemá instalátor, stačí stáhnout a rozbalit zip archív s [nejnovější vydanou verzí](https://github.com/ospaceteam/outerspace/releases), a spustit soubor ```outerspace.py```.

## Jak začít
Při prvním spuštění hra umožní vytvoření účtu. Po nalogovaní se přichází na řadu dialog pro výběr hráčské pozice. Je pravděpodobné, že žádná nebude k dispozici a proto je možné si tlačítkem ```Book position``` otevřít funkci objednávání. Zde je možné označit se jako zájemce o různé typy galaxií. Jakmile je zájem o daný typ galaxie dostatečný (60%), tak server galaxii vygeneruje a všechny zájemce do ní přihlásí.
> Pozor! Ve verzi ```0.5.69``` hráč není nikterak upozorněn že byla galaxie vygenerována. Zjistí to pouze přihlášením do hry, kdy se mu místo nabídky volných pozic otevře hvězdná mapa.

Doporučovaná varianta je zvolit galaxii pro jednoho hráče, ta se vygeneruje a spustí okamžitě, a hru si v ní vyzkoušet. Na případnou velkou galaxii se poté domluvit s ostatními pomocí globálního kanálu ve hře, či jinými, mimoherními, prostředky.