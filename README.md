# Code of Conduct

Project Claim the Relics!, examenportfolio Software Developer, ROC van Twente

Afspraken tussen Leroy en Dylan, versie 2, vastgesteld op 07/12/2026.

## Hoofdregels

We houden ons aan deze afspraken en spreken elkaar erop aan als iets niet lekker loopt. Komt een afspraak steeds weer in het gedrang, dan bespreken we dat met de docent, die samen met ons bepaalt wat er dan gebeurt.

## Sociale afspraken

* We gaan respectvol met elkaar om en spreken elkaar aan op gedrag dat het werk in de weg zit.
* We richten ons op ons eigen werk en geven andere groepen de ruimte.
* Tijdens het werk houden we sociale media, Netflix en games weg.
* We zijn op tijd en melden het zo vroeg mogelijk als we later komen of niet kunnen.
* Loopt een deadline in gevaar, dan zeggen we dat voordat de deadline verstrijkt.
* Feedback gaat over het werk en niet over de persoon.
* We weten van elkaar waar we mee bezig zijn.

## Codeafspraken

### Samenwerken aan de code

* Voor je naar develop pusht, test je de game in Unity.
* Voor je jouw branch naar develop merget, haal je eerst develop op en controleer je of alles nog werkt.
* We gebruiken AI voor het opzoeken van informatie en voor kleine stukjes code.
* We passen code van een ander alleen aan na overleg.
* We helpen elkaar en gunnen elkaar de ruimte om te leren. Loop je vast, vraag dan om hulp.

### Clean Code: Unity

* We gebruiken `[SerializeField]` om fields in de Inspector instelbaar te maken.
* We gebruiken liever geen tags. Is het echt nodig, dan overleggen we er even over.
* We passen layers correct toe en gebruiken daarvoor geen hardcoded vergelijkingen.
* We houden de Hierarchy netjes en geven GameObjects een beschrijvende naam.

### Clean Code: C#

* We gebruiken PascalCase en camelCase consequent en geven variabelen een beschrijvende naam.
* We gebruiken lokale variabelen waar dat kan en maken pas een field als het nodig is.
* We houden fields private en gebruiken properties waar dat past.
* We vermijden diep geneste if statements en houden methods kort, met een duidelijke taak.
* Waarden die je wilt instellen zetten we in de Inspector of in een ScriptableObject, niet hardcoded in de code.
* We gebruiken static alleen als het nodig is. Een singleton mag, als we kunnen uitleggen waarom die er is.
* We houden Unity Event Functions zoals Update kort: die roepen vooral andere methods aan.
* De belangrijkste methods staan bovenaan, in de volgorde Fields, Properties, Constructors, Methods.
* We schrijven comments waar de code niet vanzelf spreekt, dus niet bij elke regel.
* We letten op prestaties: we hergebruiken gegevens en referenties en vergelijken niet onnodig op tekst.

## Overige afspraken

* Waar mogelijk heeft iedereen toegang tot de projectbestanden.
* Weet je niet wat je kunt doen, vraag het dan aan de groep.
* Een korte pauze mag; je gaat daar zelf verantwoordelijk mee om.
* Iedereen is verantwoordelijk voor het eigen werk.
* User stories hebben een Definition of Done.
* We zetten onze daily standup binnen het eerste halfuur van de dag in het stamgroepkanaal.
* Aan het einde van de week houden we een retrospective over wat goed ging en wat beter kan.
