# Inleiding

Uitgangspunt van DiDo is dat alle data wordt opgeslagen als een of meer tabellen in Postgres. Daartoe moet eerst die tabel worden gedefinieerd. Daar zijn de volgende onderdelen voor nodig:
- Een DiDo projekt in Gitlab. Dat projekt wordt gekloond in jouw `projects` directory. Lees hoe je snel zo'n [projekt kunt aanmaken](2.-DiDo-projekt-aanmaken).
- Elk DiDo programma verwijst vervolgens met de -p(roject) parameter naar die gekloonde directory
- In die project directory is een `config` directory met daarin een [`config.yaml`](3.1-Config-file) file. Daarin vindt je verwijzingen naar [dataschema](3.2-Schemafile), [metafile](3.3-Metafile) en [database servers](Database-servers).
- Er is een [dataschema](3.2-Schemafile) met de beschrijvingen van de kolommen van de tabel.
- Er is een [metafile](3.3-Metafile) waarin gegevens over de in te richten tabel te vinden zijn.
- Met het programma `dido_create_tables.py` kun je de tabellen aanmaken. Je moet aan `dido_create_tables` de `-p` parameter opgeven gevolgd door het pad waar het projekt is te vinden (het projekt dat je hebt gekloond in jouw `projects` directory).

Van elke tabel moet minstens worden gedefinieerd:

- de naam en betekenis van de tabel
- De namen van elke kolom
- Het datatype van elke kolom
- De beschrijving van elke kolom

Dit zijn de minimum vereisten. DiDo vult de rest automatisch in. 

Een datamodelleur en een analist vullen de DiDo defaults aan, denk aan:
- Minimum en maximum waarden per kolom
- het al dan niet toestaan van NULL waarden
- Lijsten met toegestane waarden
- Frekwentie van de levering (Jaarlijks, maandelijks, etc.)
- Het wijzigen van waarden (bijvoorbeeld 00000000 -> 9999-12-31)

Goede controle op de definitie belangrijk. Wijzigen achteraf is (nog) niet mogelijk.

![data-definitie.drawio](uploads/5454dc7eed87b95d50d042566b0681b4/data-definitie.drawio.png)

*Overzicht van het Data Definitie Proces*

# Data inlezen

Data wordt als een levering aangeleverd door een leverancier en opgeslagen in een s3-bucket. Elke levering moet voldoen aan de definities zoals die zijn opgeslagen in de database. In de [leveringsfile](4.-Leveringen) worden de specifieke eigenschappen beschreven van deze levering, zoals de datum waarop deze geleverd is, de tekenset, etc.

Vervolgens leest DiDo de data in. De data *moet* voldoen aan de data-definitie. Tijdens het inlezen wordt daarop gecontroleerd.

- Kontrole of het aantal kolommen en de namen van de kolommen ervan korrekt zijn
- Kontrole of datatypes, min/max, etc. korrekt is
- Data wordt gewijzigd indien dat wordt gespecificeerd
- etc.

Foutmeldingen worden gegenereerd in .csv, markdown en sql formaat. Naar aanleiding van de foutmeldingen kun je beslissen om de data al dan niet op te slaan. In principe worden fouten niet opgeslagen, maar DiDo laat in bepaalde gevallen toe als je dat wilt.

![data-inlezen.drawio](uploads/d174cd003ce4916276488bbf6947ffc9/data-inlezen.drawio.png)

*Overzicht van het Data Inlezen Proces*

# Metadata

DiDo slaat de data op, maar ook veel zaken eromheen, denk aan:

- historie
- welke periode de levering betreft
- datum waarop de data is opgeslagen
- leverancier van de data
- kwaliteit van de data
- etc.

Dit gebeurt allemaal op de achtergrond. Dat maakt het mogelijk specifieke leveringen terug te vinden en achteraf aan te passen. 

# En verder...

- [Inrichten van een eigen project voor DiDo](2.-DiDo-projekt-aanmaken)
- [Definieren van de data van je projekt](3.-Data-definitie)
- [Inlezen van een levering](https://github.com/MinBZK/DiDo/wiki/4.-Leveringen) - Een nieuwe levering door DiDo laten controleren en opslaan in de database
- Files - [schemafile](https://github.com/MinBZK/DiDo/wiki/3.2-Schemafile), [metafile](3.3-Metafile), [bootstrapfile](dido.yaml), [configfile](3.1-Config-file)
- [Logisch model ODL](https://github.com/MinBZK/odl/wiki/Inleiding-Logisch-Model) - Datamodel van de Operationele DataLaag.
