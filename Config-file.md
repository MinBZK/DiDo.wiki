[[_TOC_]]

Bevat configuratie-opties voor DiDo programma's. Te vinden in `<projekt folder>/config/config.yaml`.

Config.yaml bevat een aantal sekties met specifikaties.

## Projekt specs
De naam van het project wordt gebruikt in tabeldefinities en dokumentatiefiles. Zorg ervoor dat het een woord is, beginnend met een letter, verder alleen letters, cijfers en underscores (liever niet). De ROOT_DIR en WORK_DIR zijn subdirectories zijn relatief t.a.v. de PROJECT_DIRECTORY zoals gespecificeerd de -p/--project optie bij het opstarten van het programma.

```
PROJECT_NAME: voorbeeld
ROOT_DIR: root
WORK_DIR: work
```

## Leveranciers
Specificeer de leveranciers en per leverancier de file waarin de specifikatie van de de tabel staat. 

```
SUPPLIERS:
  leverancier_1:
    schema_file: Bronanalyse_Leverancier_1
  leverancier_2:
    schema_file: Bronanalyse_Leverancier_2
  leverancier_3:
    schema_file: Bronanalyse_Leverancier_3
```

In het bovenstaande voorbeeld is er een leverancier `leverancier_1` met als als schemafile `Bronanalyse_Leverancier_1`. Dat betekent een aantal zaken:
- de root directory bevat een subdirectory `leverancier_1`
- deze bevat twee files
  - de [schemafile](Schemafile) `Bronanalyse_Leverancier_1.schema.csv`
  - de [metafile](Metafile) `Bronanalyse_Leverancier_1.meta.csv`


## Datatype conversie
DiDo staat een beperkt aantal postgrestypes toe. Welke types dat zijn wordt gedefinieerd in de [dido.yaml file](DiDo bootstrap file) in de config ditrectory van het dido projekt zelf (dus niet jouw voorbeeldprojekt dat we nu aan het nespreken zijn). De DiDo-beheerder kan de types naar jouw wens aanpassen. 

Het kan zijn dat je datadefinities hebt uit bijvoorbeeld MSSQL of MariaDB die geconverteerd moeten worden naar postgres. Dit kan in beperkte mate worden gespecificeerd met de key DATATYPES gevolgd door een lijst met onder elkaar staande types als  \<leverancier datatype>:\<postgres datatype>. Een 1-op-1 conversie is niet zo moeilijk, complexere conversies zul je met de hand moeten doen.

Datatype conversie vindt alleen plaats als in de schemafile de kolom `datatype` leeg is en `leverancier_kolomtype` een waarde bevat. In dat geval wordt de waarde van `leverancier_kolomtype` vertaald naar `datatype`. Mocht je een afwijkend datatype willen voor een bepaalde rij in de [schemafile](Schemafile) dan hoef je deze alleen maaar te specificeren in `datatype`. Een vertaling vindt alleen plaats als `datatype` leeg is.

Voorbeeld van de conversie van SAP-HANA data definities naar Postgres definities.
```
# Allows conversion from leverancier_kolomtype to datatype when datatype is empty
DATATYPES:
    CHAR: text
    CUKY: text
    UNIT: text
    NUMC: numeric 
    DATS: date     # gaat dit goed met inladen? 
    QUAN: numeric
    DEC:  numeric  # float?
    CURR: numeric  # float?
```

## Database servers
DiDo onderscheidt drie databasestromen:
1. de ODL database, dat is de database waar de templates van de ODL tabellen van worden opgehaald
2. de DiDo database waar alle leveringen met hun verwerkingsinformatie in worden opgeslagen
3. de foreign database, die bevat de tabellen indien een tabel in DiDo moet worden geimporteerd

Voorbeeld:
```
SERVER_CONFIGS:
  ODL_SERVER_CONFIG:
    POSTGRES_PORT: 5432
    POSTGRES_DB: techniek
    POSTGRES_SCHEMA: datamanagement

  # database credentials for storing the data. _USER and _PW will be added from .env
  DATA_SERVER_CONFIG:
    POSTGRES_PORT: 5432
    POSTGRES_DB: ruimte
    POSTGRES_SCHEMA: geo

  # database credentials for xtracting the data. _USER and _PW will be added from .env
  FOREIGN_SERVER_CONFIG:
    POSTGRES_PORT: 5432
    POSTGRES_DB: ruimte
    POSTGRES_SCHEMA: geo

# select server to use as POSTGRES_HOST
HOST: development
```
De [credentials](Credentials) worden als volgt opgehaald: eerst worden gekeken naar de .pgpass file in de user home directory. Indien .pgpass niet bestaat dan worden de credentials opgehaald uit de .env file in de config directory (POSTGRES_USER en POSTGRES_PASSWORD). 

De gebruiker kan een development server gebruiken of de productieserver. Dat wordt aangegeven met `HOST:` gevolgd door `production` of `development`. Wat de adressen van deze servers zijn wordt gespecificeerd in de [dido.yaml file](DiDo bootstrap file).

## Dokumentatie
DiDo genereert op basis van de schema- en metafiles dokumentatie in markdown formaat. In principe worden alle kolommen getoond in die dokumentatie. Als je behoefte hebt aan slechts een beperkt aantal kolommen in de dokumentatie, of kolommen in een andere volgorde, specificeer dan welke kolommen je wilt zien in welke volgorde in de columns optie. Als deze een sterretje is ('*') is worden alle kolommen getoond.     

```
# columns to show in documentation
COLUMNS:  ['*']
```

## Tabel specificaties
**Deze informatie is slechts ter volledigheid, negeer deze. Editing kan voor grote schade zorgen**

De TABLES specificatie definieert de tabellen. De betekenis van de keys is als volgt:
- table_root - wordt gfebruikt om iedere tabelnaam te construeren
- comment - indien <odl> dan wordt het uit de odl gehaald
- schema - \<self> = wordt ingelezen vanuit file, \<odl> = wordt ingelezen vanuit odl
- create_description - yes = genereer beschrijving in markdown formaat
- create_data - de datum van deze create-begin run
- table - yes = maak een postgres tabel aan
- data - yes = er is een datafile meegeleverd die gebruikt wordt om de tabel te vullen
- prefix - markdown file in docs die gebruikt wordt om voor de tabel te zetten
- suffix - idem als bij prefix, maar dan na de tabel

```
TABLES:
  schema:               
    table_root: attribuut_meta
    template: yes
    comment: <odl>
    schema: <self>
    create_description: yes
    create_data: yes
    table: yes
    data: no
    prefix: ''
    suffix: ''

  meta:                 
    table_root: bestand_meta
    template: meta
    comment: <odl>
    schema: <odl>
    create_description: yes
    create_data: yes
    table: yes
    data: no
    prefix: ''
    suffix: ''

  datakwaliteit_feit:   
    table_root: datakwaliteit_feit
    template: no
    comment: <odl>
    schema: <odl>
    create_description: yes
    create_data: yes
    table: yes
    data: no
    prefix: ''
    suffix: ''

  levering_feit:
    table_root: levering_feit
    template: no
    comment: <odl>
    schema: <odl>
    create_description: yes
    create_data: yes
    table: yes
    data: no
    prefix: ''
    suffix: ''
```
