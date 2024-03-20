## Leveringen
Per leverancier kunnen leveringen worden gespecificeerd. Er kunnen verschillende leveringen worden onderscheiden, bijvoorbeeld omdat de eerste levering een initiele, bijzondere, aanlevering is terwijl de rest een standaard patroon volgt. Dat kan als volgt worden aangegeven:

```
  delivery-1:
    delimiter: ','
    # instructies voor levering 1

  delivery-2:
    delimiter: ';'
    # instructies voor levering 2

  delivery-*:
    delimiter: ';'
    # instructies voor alle andere leveringen. Deze moet altijd voorkomen
    # desnoods als enige levering.
```

Opties zijn:
- data_file: de naam van de datafile, als die voorafgegaan wordt door s3:// dan wordt hij gezocht in de s3 bucket. Als het geen absolute padnaam is dan wordt hij gezocht onder root_directory/data/leverancier/data_file
- data_check: yes = de data wordt gecontroleerd, no = dus niet. Indien `input` gelijk is aan `<table>` (zie verderop) dan is `data_check` altijd `no`
- data_encoding: naam van erkende ISO encoding, bijvoorbeeld `utf8` of `CP850` 
- delimiter: schedingsteken van een .csv file
- levering_rapportageperiode: de levering_rapportageperiode waaraan de pakbon moet voldoen
- delivery_type: specifeert het type van de levering met additionele parameters:
  - mode: deze is `insert` of `mutation`
  - mutation_key: een unieke sleutel voor een record; hij is uniek voor een geschiedenis van een record. Er bestaat er echter maar maximaal een die nu geldig is, als het record is verwijderd dan is er geen record met dit recordnummer dat geldig is
  - mutation_instructions: indien de `mode` `mutation` is, dan is dit een lijst met de namen van de kolommen die het type van de mutat ie aangeven. Bijvoorbeeld voor postcodes is dit een kolom `type` waarin `insert`, `delete` of `mutate` de opties van de mutatie zijn. Voor andere api's kan dit een andere betekenis hebben.
- origin: geeft aan waar de data vandaan komt. Kent een aantal opties:
  - input: `<file>`, `<table>` of `<api>`
  - source: de naam van de bron
  - table_name ???: naam van de table indien `input` is `<table>`
  - voor `<api>` gelden nog een aantal opties die de toeging tot de api regelen. Bij vrijwel alle API's dient er ingelogd te worden. De specifieke credentials voor die API moet worden gespecificeerd in de .env file in de config directory van het projekt.
    - url_account: een account waar de credentials te vinden zijn
    - url_delivery: het url waar de gegevens kunnen worden opgehaald
    - start_date: datum vanaf wanneer de gegevens kunnen worden opogehaald in YYYY-MM-DD formaat

Niet altijd is het gewenst de leveringen van alle leveranciers op te halen gedurende een import run. Dit kan worden aangegevens met de optie `SUPPLIERS_TO_PROCESS: [<lijst van te verwerken leveranciers>]`. Als de lijst leeg is ([]) dan worden alle leveranciers verwerkt.
