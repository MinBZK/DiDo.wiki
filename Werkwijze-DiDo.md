# Inleiding
DiDo werkt met leveranciers endataleveranties die in projekten verwerkt worden. Voor een nieuw projekt moet je het volgende doen:
- *Nieuw Gitlab projekt*: maak in Gitlab een leeg projekt met README aan in Gitlab onder `Techniek > DataStromen > ODL > \<leveranciersnaam> > \<projektnaam>
- *Leveranciers directory*: Maak in een terminal van codeserver de directory /projects/odl/\<leveranciersnaam> aan
- *Kloon Gitlab projekt*: Kloon jouw Gitlab project in de net aangemaakte directory
- *Run dido_init*: Maak een launcher aan in codeserver en run dido_init.py

Data wordt in DiDo aangeleverd en in tabellen gezet. Elke tabel vereist een projekt. Dat projekt wordt in Gitlab aangemaakt. Omdat DiDo uitsluitend de Operationele DataLaag (ODL) zijn Gitlab en de database op dezelfde manier ingericht. Elke tabel in ODL is een projekt waarvan de data geleverd wordt door een leverancier. Deze struktuur wordt strikt gehandhaafd in Postgres, Gitlab en, als je verstandig bent, ook in jouw eigen projekten. 

# Nieuw Gitlab projekt
In Gitlab ga je naar de groep `Techniek`, vervolgens naar de subgroep `DataStromen` en dan naar `ODL`. Onder Odl vindt je een een lijst met subgroepen van leveranciers, bijvoorbeeld `pdirekt`, `shuttel` en `co2consortium`. Staat jouw leverancier er niet tussen maak dan een nieuwe subgroep aan met jouw leverancier. Soms is er geen leverancier: voor CO2 data worden de gegevens van websites gehaald. Er is toen gekozen voor co2consortium om maar een leveranciersnaam te hebben. Hetzelfde geldt voor de spend gegevens: daar is gekozen voor spendportaal. 

Onder de juiste leverancier maak je een projekt aan. Het is een leeg projekt met een README file. Namen van projekten mogen uitsluitend uit letters en cijfers bestaan, beginnend met een letter. Alle andere tekens, inclusief een liggend streepje (_) zijn verboden. DiDo kan erg de mist ingaan (lees: hard crashen) als andere tekens dan uitsluitens alfanumerieke tekens worden gebruikt. Het liggende streepje gebruikt DiDo om in een tabelnaam leverancier en projekt (en nog meer zaken) te onderscheiden. Deze mag in kolomnamen wel gebruikt worden.

# Leveranciers directory
Met codeserver heb je toegang tot je eigen, lokale dataomgeving. Start een terminal in codeserver. Maak daarin een `projects` directory, daarin de directory `odl` en selekteer dan een directory met de leveranciersnaam, bijvoorbeeld `pdirekt`. In die directory van de leverancier kloon je het projekt dat je in DiDo hebt aangemaakt. 

# Kloon Gitlab projekt
Ga naar je Gitlab projekt en klik op de blauwe knop `Code` rechtsboven. Selekteer `Clone with SSH`. Ga weer naar de terminal
en kloon je projekt, bijvoorbeeld:

```
git clone git@gitlab.dgdoobi.rijkscloud.nl:techniek/datastromen/odl/spendportaal/spend.git
```

Als alles goed gaat  heb je nu het projekt gekloond onder de leverancier `spendportaal` en projek `spend`. 

# Run dido_init
DiDo verwacht een bepaalde directory struktuur in je projekt met specifieke files. Die wordt

De *volledige* padnaam naar het projekt heb je nodig voor codeserver. Die kun je opvragen door `pwd` in de terminal in te tikken:

```
$ pwd
/data/arnoldreinders/projects/odl/spendportaal/spend
```

Selekteer de output van `pwd`, klik met je rechtermuisknop op de geselekteerde tekst en selekteer `Copy`. 

