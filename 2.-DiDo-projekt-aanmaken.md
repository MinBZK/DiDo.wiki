# Inleiding
Data wordt in DiDo aangeleverd en in tabellen gezet. Elke tabel vereist een projekt. Dat projekt wordt in Gitlab aangemaakt. Gitlab en de database zijn op dezelfde manier ingericht. Elke tabel in ODL is een projekt waarvan de data geleverd wordt door een leverancier. Deze struktuur wordt strikt gehandhaafd in Postgres, Gitlab en, als je verstandig bent, ook in jouw eigen projekten. 

DiDo werkt met leveranciers endataleveranties die in projekten verwerkt worden. Voor een nieuw projekt moet je het volgende doen:
- *Nieuw Gitlab projekt*: maak in Gitlab een leeg projekt met README aan in Gitlab onder `Techniek > DataStromen > ODL > \<leveranciersnaam> > \<projektnaam>
- *Leveranciers directory*: Maak in een terminal van codeserver de directory /projects/odl/\<leveranciersnaam> aan
- *Kloon Gitlab projekt*: Kloon jouw Gitlab project in de net aangemaakte directory
- *Run dido_init*: Maak een launcher aan in codeserver en run dido_init.py

In de voorbeelden hieronder gaan we uit van leverancier `spendportaal` en projekt `spend`. 

# Nieuw Gitlab projekt
In Gitlab ga je naar de groep `Techniek`, vervolgens naar de subgroep `DataStromen` en dan naar `ODL`. Onder Odl vindt je een een lijst met subgroepen van leveranciers, bijvoorbeeld `pdirekt`, `shuttel` en `co2consortium`. Staat jouw leverancier er niet tussen maak dan een nieuwe subgroep aan met jouw leverancier. Soms is er geen leverancier: voor CO2 data worden de gegevens van websites gehaald. Er is toen gekozen voor co2consortium om maar een leveranciersnaam te hebben. Hetzelfde geldt voor de spend gegevens: daar is gekozen voor spendportaal. Voorbeeld:

```
Techniek
  DataStromen
    ODL
      spendportaal
        spend
```

Onder de juiste leverancier maak je een projekt aan. Het is een leeg projekt met een README file. Namen van projekten mogen uitsluitend uit letters en cijfers bestaan, beginnend met een letter. Alle andere tekens, inclusief een liggend streepje (_) zijn verboden. DiDo kan erg de mist ingaan (lees: hard crashen) als andere tekens dan uitsluitens alfanumerieke tekens worden gebruikt. Het liggende streepje gebruikt DiDo om in een tabelnaam leverancier en projekt (en nog meer zaken) te onderscheiden. Deze mag in kolomnamen wel gebruikt worden.

# Leveranciers directory
Met codeserver heb je toegang tot je eigen, lokale dataomgeving. Start een terminal in codeserver. Maak daarin een `projects` directory, daarin de directory `odl` en selekteer dan een directory met de leveranciersnaam, bijvoorbeeld `spendportaal`. Voorbeeld:
```
data
  jouwvoornaamachternaam
    projects
      odl
        spendportaal
```

In die directory van de leverancier kloon je het projekt dat je in DiDo hebt aangemaakt. 

# Kloon Gitlab projekt
Ga naar je Gitlab projekt en klik op de blauwe knop `Code` rechtsboven. Selekteer `Clone with SSH`. Ga weer naar de terminal
en kloon je projekt, bijvoorbeeld:

```
git clone git@gitlab.dgdoobi.rijkscloud.nl:techniek/datastromen/odl/spendportaal/spend.git
```

Als alles goed gaat  heb je nu het projekt gekloond onder de leverancier `spendportaal` en projekt `spend`. De file struktuur ziet er dan als volgt uit:

```
data
  jouwvoornaamachternaam
    projects
      odl
        spendportaal
          spend
```


# Run dido_init
DiDo verwacht een bepaalde directory struktuur in je projekt met specifieke files. Die wordt aangemaakt met `dido_init.py` kompleet met templates voor [`config.yaml`](https://github.com/MinBZK/DiDo/wiki/Config-file), [`delivery.yaml`](https://github.com/MinBZK/DiDo/wiki/Leveringen), [schemafile](https://github.com/MinBZK/DiDo/wiki/Schemafile) en [metafile](https://github.com/MinBZK/DiDo/wiki/Metafile). 

Begin met het aanmaken van een launcher onder codeserver. Klik in de meest linker balk met ikonen op het vierde ikoon ("bug" met pijltje) en vervolgens op de tandwieltje in het venster (Run and Debug) dat rechts van de knop verschijnt. De file `launch.json` opent. Je ziet zoiets als het onderstaande. 

```
    "configurations": [
        {
            "name": "DiDo: Current File",arnoldreinders
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": true
        }
```
Kopieer deze informatie en plak dat achter deze (vergeet geen koma te plaatsen). Pas deze aan aan je nieuwe projekt (we nemen even `spend` als voorbeeld):

```
    "configurations": [
        {
            "name": "Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": true
        },
        {
            "name": "Spend",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "args": [
                "-p", "/data/jouwvoornaamachternaam/projects/odl/spendportaal/spend",
                "-d", "delivery.yaml"
            ],
            "console": "integratedTerminal",
            "justMyCode": true
        }
```
Er is voor DiDo geen manier om te weten waar je projekt staat. Daarom moet je een launcher aanmaken waarin als argument het absolute pad naar je projektdirectory wordt vermeld. 
De *volledige* padnaam naar het projekt kun je snel opvragen door `pwd` in de terminal in te tikken:

```
$ pwd
/data/jouwvoornaamachternaam/projects/odl/spendportaal/spend
```

Selekteer de output van `pwd`, klik met je rechtermuisknop op de geselekteerde tekst en selekteer `Copy`. Nu kun je de padnaam in de launcher plaatsen. Save `launch.json` en sluit deze. Kies in het `Run and Debug` window voor de optie `Spend` (die je er nu hebt bijgemaakt). Open dido_init.py en run deze. Er worden een paar vragen gesteld en vervolgens worden de noodzakelijke directories gegenereerd.

# DiDo en de database
DiDo projekten komen in de database `Data` terecht in schema `odl`. Dit doet het programma `dido_create`. Voor elk projekt worden tabellen geproduceerd die beginnen met `leveranciersnaam_projektnaam`. Dit wordt gevolgd door type tabel (`schema`, `meta`, `datakwaliteit` en `levering`), bijvoorbeeld `spendportaal_spend_schema`. Elke tabel heeft een tabel die de data bevat: `spendportaal_spend_schema_data` en de beschrijving van de tabel: `spendportaal_spend_schema_description`. Per projekt worden er 8 tabellen in de database gezet. 