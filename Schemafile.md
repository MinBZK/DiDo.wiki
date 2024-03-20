**Verouderd, moet worden aangepast**

De schemafile bevat een beschrijving van alle attributen die in een levering voorkomen + nog een aantal andere. De schema file wordt ook gebruikt om de tabel aan te maken voor de opslag van de lveringen. Voor elk attribuut moeten een groot aantal meta-attributen worden gedefinieerd. De gebruiker kan volstaan met enkele, minimaal verplichte attributen en die door `d3g-begin` laten aanvullen. Het is aan de gebruiker om te controleren of die defaults kloppen.

De minimaal verplichte attributen zijn `kolomnaam`, `datatype` en `beschrijving`. 
- code_attribuut_sleutel - een samenvoeging van `code_brondbestand` met `code_attribuut`
- code_attribuut - een uniek identifikatienummer
- code_bronbestand - een unieke identifikatie voor de leverancier, deze wordt gehaald uit de meta.csv file       
- kolomnaam - De `kolomnaam` is een valide postgres kolomnaam. Als deze ontbreekt dan wordt gekeken of deze voorkomt in `leverancier_kolomnaam`. Zo ja dan wordt deze gekopieerd, anders wordt het programma afgebroken. Een postgresnaam bevat uitsluitend alfanumerieke tekens en een '_', begint met een letter, hoofdletters worden kleine letters, alle andere tekens worden geconverteerd naar '_', meerdere voorkomens van '_' worden er een. Leidt dit tot niets dan wordt een `kolom_` gevolgd door een random nummer van 4 cijfers gegenereerd. 
- datatype - Voor `datatype` geldt dat er slechts een beperkt aantal mogen worden gebruikt (zie [bootstrao-program.yaml](Nieuw projekt)). Als die ontbreekt dan wordt gekeken naar `leverancier_kolomtype`. Als deze voorkomt wordt deze geconverteerd volgens de instructies in `config/config.yaml` en naar datatype gekopieerd.
- leverancier_kolomnaam - kan gebruik worden als reminder of als basis voor een postgres kolomnaam
- leverancier_kolomtype - idem als bij leverancier_kolomnaam
- keytype - PK (Primary Key), FK (Foreign Key) of niets
- constraints - niets, NOT NULL, UNIQUE            
- domein - niets, lijst [1,2,4] ['a','b','c'] of min:max of re:\<reguliere expressie\>                 
- verstek - default waarde, wordt nog niet gebruikt                
- positie - automatische gegenereerde positie van attribuut
- avg_classificatie -  1 = geen (default), 2 = persoonsgegeven, 3 = bijzonder persoonsgegeven
- veiligheid_classificatie - 1 = geen, 2 = departementaal vertrouwelijk, 3 = staatsgeheim gehein, 4 = staatsgeheim zeer geheim, 5 = staatsgeheim top secret (mag niet digitaal worden opgeslagen)
- datum_start - datum vanaf wanneer het attribuut geldig is (default 2023-06-01)
- datum_eind - uiterste geldigheidsdatum van attribuut (default 9999-12-31)
- beschrijving - verplicht attribuut
