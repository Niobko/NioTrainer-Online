# NioTrainer

Trainer pre **single-player** hry. Stačí jeden súbor `NioTrainer.exe`. Zoznam hier, cheaty aj aktualizácie
si stiahne sám z tohto repozitára a pred použitím overí ich digitálny podpis.

## Stiahnutie

1. Nainštaluj [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0), ak ho ešte nemáš.
   Bez neho Windows pri spustení ponúkne jeho stiahnutie.
2. Stiahni `NioTrainer-<verzia>.exe` z priečinka [releases](releases) a spusti ho. Súbor môžeš premenovať.
3. Windows SmartScreen môže upozorniť, že aplikácia nie je známa (EXE nemá komerčný podpis kódu).
   Pokračuješ cez **Ďalšie informácie** a tlačidlo na spustenie.

## Použitie

Vyber hru vľavo, klikni na **Aktivovat trainer** a spusti hru. Jazyk (čeština/angličtina) prepneš tlačidlami **CZ** a **EN** vpravo hore. Modul hry sa stiahne až pri aktivácii.
Cheaty fungujú iba v režime pre jedného hráča – v multiplayeri a co-op sa automaticky pozastavia.
Výnimka je Palworld: cheaty fungujú aj vo vlastnom svete, do ktorého sa pripoja priatelia. Na cudzom serveri sa pozastavia.

Cheaty sú rozdelené do kategórií vľavo, hľadať ich môžeš podľa názvu aj popisu. Často používané si označ hviezdičkou,
nájdeš ich v kategórii **Obľúbené**.

## Aktualizácie

Trainer pri každom štarte skontroluje nové hry, nové verzie herných modulov aj novú verziu samého seba
a nainštaluje ich automaticky. Bez internetu použije naposledy stiahnuté a overené súbory.

## Obsah repozitára

Iba distribučné súbory: `keys.json` a `catalog.json` s podpismi (`.sig`), herné moduly `releases/*.nio`
a `releases/NioTrainer-<verzia>.exe`. Súbory needituj ručne – zmenený súbor neprejde overením podpisu.
