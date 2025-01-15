# Možnosti ukládání dat v Android aplikacích

## SharedPreferences


### Použití 
SharedPreferences slouží k ukládání menšího množství jednoduchých dat, jako jsou uživatelské preference nebo nastavení aplikace, ve formátu klíč-hodnota. Nevýhodou tohoto řešení je, že není vhodné pro ukládání velkých objemů dat ani pro práci se složitějšími strukturovanými daty.


## Interní úložiště

Interní úložiště je privátní úložiště specifické pro danou aplikaci. Data v něm uložená jsou chráněná jsou a dostupná pouze aplikaci, která je vytvořila. 

Interní úložiště je ideální pro ukládání citlivých dat, jako jsou přihlašovací údaje nebo konfigurace aplikace. Systém také automaticky odstraňuje data z interního úložiště, když je aplikace odinstalována.

Mezi nevýhody patří omezený prostor dostupný pro data a nevhodnost pro sdílení dat mezi aplikacemi.




