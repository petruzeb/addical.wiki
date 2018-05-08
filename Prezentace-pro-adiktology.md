Licence a práva k užívání:

Projekt addical explicitně počítá s rozlišením práv a kontroly nad zdrojovým kódem a nastavením. Nastavení (konfigurace) projektu, tedy samotný dotazník je plně pod kontrolou a v rukou adiktologů, nebude k dispozici pro nikoho mimo projektový team ani online ani v žádné jiné podobě.

Proces vložení definice dotazníku:

1) Projektový team si vytvoří jednoduchou excelovskou tabulku (dle templatu)
2) Vyexportuje ve formě csv souboru
3) V admin rozhraní vybere nový soubor
4) Nahraje nový soubor do AWS (Amazon Cloudu)

Při nahrání dojde ke kontrole konzistence formátu, inicializaci všech interaktivních prvků a reinicializaci služeb. Poté je již možné vyplňovat data v novém formátu. Původní data (pokud existují) se nekonvertují a zůstávají v původním formátu dostupné pro revize, analýzu atd. 

Role v rámci případu užití

Adiktolog má právo:

- měnit dotazník
- vytvářet, modifikovat a rušit konta klientů
- přistupovat k datům klientů

Klient:

- vytvářet, modifikovat a rušit svoje konto
- vkládat, odebírat souhlas opravňující Adiktologův přístup ke svým datům
- vkládat svá data
- zobrazit svá data
- upravit nastavení konta (heslo, souhlas, atd.)

