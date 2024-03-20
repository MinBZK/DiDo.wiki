[[_TOC_]]

## Vereisten
Je weet hoe gitlab, vscode en de terminal werken. 

## Inleiding
DiDo gaat over het snel en geautomatiseerd inlezen van tabellen van leveranciers in de [Operationele DataLaag (ODL)](https://github.com/MinBZK/odl/wiki) van een Postgres database. De operationele datalaag (ODL) heeft als doel een uniforme en betrouwbare opslag te organiseren van de gegevens die je van je leverancier krijgt. Die levert eenmalig of vaker tabellen in .csv formaat (gescheiden door punt-komma's). Die tabellen worden in postgres ingelezen op basis van je [configuratiefile](<Config file>). Tevens wordt er dokumentatie gegenereerd die je in de wiki van jouw projekt kunt plaatsen.

**Disclaimer:**
Deze beschrijving zal nog vaak wijzigen omdat het projekt nog vaak verandert en deze beschrijving verouderd blijkt te zijn. Mochten zaken niet duidelijk zijn of niet kloppen maak dan een issue aan.

## Projektfolder
Alle acties van DiDo vinden plaats vanuit een projekt. Die maak je aan in Gitlab/Github als leeg projekt (dat is althans het makkelijkst). Vervolgens moet je dit Gitlab projekt klonen, dat doe je in de shell van vscode. Het beste kun je onder jouw basisfolder (/data/gebruikersnaam) je eigen projectenfolder aanmaken (bijv. `projekten`). In die folder kloon je vervolgens jouw lege projekt. 

De volgende stap is het "DiDo-klaar" maken van de het nieuw gekloonde projekt. Dat doe je met dido_init.py. 

## Leveranciers
DiDo Gaat uit van verschillende leveranciers bij een project die data aanleveren. Het projekt bezettingsgraad kent bijvoorbeeld 4 leveranciers: bdienst, dji, fmh en rws. Er is er altijd minimaal 1. Inventariseer wat je leveranciers zijn omdat je voor iedere leverancier informatie moet klaarzetten.

In dit voorbeeld werken we met het projeckt `voorbeeld` dat een leverancier kent: `voorbeeld_leverancier`.

Pas nu de [Config file](<Config file>), [Schemafile](Schemafile) en [Metafile](Metafile) aan met de gegevens voor jouw projekt. 

## Stappen

1. Maak een leeg projekt aan in Github of Gitlab.

2. Kloon dit projekt in je projektfolder, dat doe je in de shell van vscode. In die folder kloon je vervolgens jouw lege project, bijvoorbeeld
```
cd /data/gebruikersnaam/projekten
git clone voorbeeld
```

3. DiDo vereist minstens een dataleverancier per project. In dit geval is dat `voorbeeld_leverancier`. Die zet je in de -s opties van `dido_init`, naast de -p of --project optie met verwijzing naar de projektfolder. Dan initialiseer je deze folder zo:
```
python3.9 dido_init.py -p /data/gebruikersnaam/projekten/personeel/voorbeeld -s voorbeeld_leverancier
```

4. Er worden 4 folders aangemaakt: config, logs, root en work. In de config folder vind je een [config.yaml](Config file) file. Deze zul je verder moeten bewerken. In root worden een aantal subfolders aangemaakt (data, docs en schemas) en daarin weer de subfolder `voorbeeld_leverancier`. 

    Het aantal folders is lichtelijk overdonderend. Ofschoon het dwaasheid lijkt, zit er methode in: dit is een vaste folderstruktuur die vereist wordt in ieder DiDo-projekt. Ken je er één, dan ken je ze allemaal.

   Het belangrijkste is de `schemas` folder. Daarin moet voor elke leverancier een subfolder worden aangemaakt, in ons geval `voorbeeld_leverancier`. En daarin staat de belangrijkste informatie van Dido, de [schemafile](Schemafile) en de [metafile](Metafile). Dido_init genereert automatisch een erg eenvoudige versie van deze files. Bekijk ze maar doe er nog even niets mee.

   Kijk ook even naar de `work` folder. Als het goed is is dit het summum van oninteressantheid, er staat niets in (als alles goed is verlopen natuurlijk).

5. Draai nu dido_create_tables:
```
python3.9 dido_create_tables.py -p /data/gebruikersnaam/projekten/personeel/voorbeeld
```
6. In principe moet dit goed verlopen. Kijk weer even in de `work` folder. Nu zijn er een groot aantal subfolders in geplaatst. In `schemas` vind je de schemafile weer terug. Als je deze opent dan zie je dat DiDo een groot aantal rijen en kolommen zelf heeft toegevoegd. Van de extra (op dit moment eerste 6) rijen blijf je af. Als je daar in gaat klooien is de kans groot dat DiDo crasht. Maar de kolommen die hij heeft aangevuld voor jouw eigen rijen bevat interessante informatie die ze zelf moet gaan beoordelen, bijvoorbeeld de AVG of veiligheidsklassifikatie.

7. Als je vindt dat de informatie niet klopt kun je hem verbeteren en opnieuw aanleveren. Belangrijk is om te weten hoe DiDo werkt: **Dido is eenrichting verkeer van `root` naar `work`**. Wil je zaken veranderen, verander dan de schemafile in de `root`, nooit in `work`. Als je blij bent met alle nieuwe informatie dan kun je de schemafile in`work` kopieren naar `root` en die vervolgens aanpassen. Zie [informatie over schemafiles](Schemafile) hoe je de schemafile kunt aanpassen. 

   Heb je de schemafile in `root` aangepast dan kun je `dido_create_tables` nog een keer draaien. Dit proces herhaal je totdat je tevrden bent.

8. run `psql` om de informatie in de test_database van de ontwikkelserver te zetten, bijvoorbeeld:
```
cd /data/gebruiker/projekten/personeel/voorbeeld/work/sql
psql -h 10.10.12.12 -U gebruikersnaam -f create-tables.sql test_database
```

9. Dit gaat vermoedelijk fout. Dat komt omdat er vermoedelijk geen schema `voorbeeld` bestaat of dat er al een is aangemaakt. Ga praten met je databasebeheerder. Kom je tot de conclusie dat er een andere schemanaam moet worden gekozen, verander dan het POSTGRES_SCHEMA van de DATA_SERVER_CONFIG in [config/config.yaml](<Config file>). Herhaal de stappen vanaf 6.

10. **Vergeet niet in `work/docs` te kijken**. daar vind je de file `create-docs.md`. Dit is een beschrijving van de informatie die je in je schemafile hebt gespecificeerd. Heb je geen beschrijving dan weigert `dido_create_tables` te draaien. De file `create-docs.md` kun je kopieren naar je projekt wiki. Maak daar een lege pagina aan, kopieer en plak de markdown in de wiki pagina, update de pagina en voila: je hebt een leesbare dokumentatie van de data.




