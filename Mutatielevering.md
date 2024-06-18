Standaard worden leveringen als geheel in een tabel gezet. De leveringen worden "gestapeld".Elke levering betreft een bepaalde periode, de [levering rapportageperiode](<Levering rapportageperiode>). Voorbeelden: 
- 2006-M11 - de maandelijkse levering in 2006 voor de maand november
- 2026-H2 - de tweede halfjaarlijkse levering van 2026

De frekwentie van de levering (Maandelijks, Quartaallijks, Dagelijkse, etc.) wordt gespecificeerd in de [metadata](Metafile). 
Elke DiDo tabel kent een kolom `levering-rapportageperiode` die aangeeft welke specifieke levering een rij betreft. Zodoende is het mogelijk om de data van een specifieke levering uit de database te selekteren. 

Er zijn echter leveranciers die niet elke levering een volledige bestand leveren maar alleen de veranderingen van dat bestand. Postcode.nl is een voorbeel van zo'n leverancier. De leveringen zijn maandelijks in de vorm van mutatie-instrukties. De eerste levering is een levering van de volledige tabel. Omdat de eerste levering afwijkt van de latere leveringen wordt dit gezien als een initiele levering, dus aangegeven met 2022-I (of om welk jaar het moge gaan). 

```
DELIVERIES:
  mutations:
    test:
      delivery_2023-I:
        data_file: eerste_levering.csv
        levering_rapportageperiode: 2022-I1
        delivery_type:
          mode: insert
          mutation_key: perceelid
        origin:
          input: <file>
          source: mutations inc

      delivery_2023-D1:
        data_file: mutatie_20230105-20230204.csv
        levering_rapportageperiode: 2023-D1
        delimiter: ','
        delivery_type:
          mode: mutate
          mutation_key: perceelid
          mutation_instructions: [type]
        origin:
          input: <file>
          source: mutations inc
```

Het kopje `delivery_tpe` geeft aan of een levering een mutatie is of niet. Deze kent de volgende opties:
- `mode` - `mutate` of `input` (default). By `mutate` wordt een mutatielevering verwacht waarbij een extra kolom (die niet is gespecificeerd in het schemabestand) wordt gedefinieerd die de mutatie_instructies verwacht. Bij `mutate` moeten nog de volgende opties worden gespecificeerd:
- `mutation_key` - kolomnaam van de index key 
- `mutation_instructions` - een lijst met een kolomnaam die de mutatieinstruktiesbevat. De enige instrukties waar DiDo nu iets mee kan zijn `Insert`, 'Delete` en 'Update`.