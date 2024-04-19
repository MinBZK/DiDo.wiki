De schemafile bevat een beschrijving van alle attributen die in een levering voorkomen. De schema file wordt ook gebruikt om de tabel aan te maken voor de opslag van de leveringen. Voor elk attribuut moeten een aantal meta-attributen worden gedefinieerd. De gebruiker kan volstaan met enkele, minimaal verplichte attributen en die door `dido_create` laten aanvullen. Het is aan de gebruiker om te controleren of die defaults kloppen.

De schemafile wordt als beschrijving van de database opgeslagen als \<leverancier>_\<projektnaam>\_schema_description. De data van de gebruiker wordt opgeslagen onder de naam \<leverancier>_\<projektnaam>\_schema_data. De kolombeschrijving wordt ook opgeslagen (samen met de [metainformatie](Metafile)) als markdown in de file `work/docs/create-tables.md`. Deze file is geschikt om op te slaan in de Wiki.

De minimaal verplichte attributen zijn `kolomnaam`, `datatype` en `beschrijving`. Een lijst met alle attributen volgt hieronder:
- kolomnaam - De `kolomnaam` is een valide postgres kolomnaam. Als deze ontbreekt dan wordt gekeken of deze voorkomt in `leverancier_kolomnaam`. Zo ja dan wordt deze gekopieerd, anders wordt het programma afgebroken. Een postgresnaam bevat uitsluitend alfanumerieke tekens en een '_', begint met een letter, hoofdletters worden kleine letters, alle andere tekens worden geconverteerd naar '_', meerdere voorkomens van '_' worden er een. Leidt dit tot niets dan wordt `kolom_` gevolgd door een random nummer van 4 cijfers gegenereerd. 
- code_attribuut - een uniek identifikatienummer voor deze tabel.
- code_bronbestand - een unieke identifikatie voor de tabel, deze wordt gehaald uit de [meta data](Metafile) file  .     
- code_attribuut_sleutel - een samenvoeging van `code_bronbestand` met `code_attribuut`.
- datatype - Voor `datatype` geldt dat er slechts een beperkt aantal mogen worden gebruikt (zie [bootstrap-program.yaml](Nieuw projekt)). Als die ontbreekt dan wordt gekeken naar `leverancier_kolomtype`. Als deze voorkomt wordt deze geconverteerd volgens de instructies in de [config.yaml file](<Config file>) en naar datatype gekopieerd.
- leverancier_kolomnaam - kan gebruik worden als reminder of als basis voor een postgres kolomnaam, zie kolomnaam.
- leverancier_kolomtype - idem als bij leverancier_kolomnaam, zie datatype.
- leverancier_info_1 - vrij in te vullen informatie, DiDo doet hier niets mee
- leverancier_info_2 - vrij in te vullen informatie, DiDo doet hier niets mee
- keytype - PK (Primary Key), FK (Foreign Key) of niets.
- constraints - niets, NOT NULL, UNIQUE            
- domein - niets, lijst [1,2,4] ['a','b','c'] of min:max of re:\<reguliere expressie\>. Indien een lijst, dan wordt gecontroleerd of een waarde in de lijst voorkomt tijdens dido_import. Zo niet, dan wordt een foutmelding gegenereerd. Indien min:max dan wordt gecontroleerd of de waarde tussen min en max ligt (inklusief min en max). Indien een reguliere expressie dan wordt elke waarde van de kolom gematcht met de reguliere expressie. Indien deze niet matcht dan wordt een foutmelding gegenereerd.
- verstek - default waarde, wordt nog niet gebruikt.           
- positie - automatische gegenereerde positie van attribuut, wordt nog niet gebruikt.
- avg_classificatie -  1 = geen (default), 2 = persoonsgegeven, 3 = bijzonder persoonsgegeven
- veiligheid_classificatie - 1 = geen (default), 2 = departementaal vertrouwelijk, 3 = staatsgeheim gehein, 4 = staatsgeheim zeer geheim, 5 = staatsgeheim top secret (mag niet digitaal worden opgeslagen).
- gebruiker_info_1 - vrij in te vullen informatie, DiDo doet hier niets mee.
- gebruiker_info_2 - vrij in te vullen informatie, DiDo doet hier niets mee.
- gebruiker_info_3 - vrij in te vullen informatie, DiDo doet hier niets mee.
- kolom_expiratie_datum - datum vanaf wanneer de data in de kolom niet meer mag bestaan.
- attrribuut_datum_begin - datum vanaf wanneer het attribuut geldig is (default 2023-06-01).
- attrribuut_datum_eind - uiterste geldigheidsdatum van attribuut (default 9999-12-31).
- beschrijving - beschrijving van de kolom inhoud. Verplicht attribuut.
