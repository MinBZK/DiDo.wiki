Gegevens worden vaak periodiek geleverd, bijvoorbeeld maandelijks, kwartaallijks of zelfs dagelijks. In de metagegevens wordt aangegeven wat de frekwentie van de gegevensleveringen is. Als de gegevens worden geleverd dan vertelt de [pakbon](Pakbon) welke gegevenslevering het betreft. Dit is ook meteen eencpntrole: gegevens kunnen maar een keer worden geleverd. Als een levering kwartaallijks is dan kan deze alleen maar voor 2023-Q1, 2023-Q2, 2023-Q3 en 2023-Q4 worden aangeleverd. 

Leveringsperiodes zijn uniek binnen leveringen. Eenmaal aangeleverd dan kan deze niet opnieuw worden aangeleverd. Dan moet eerst de eerdere levering worden verwijderd. Een bijzondere leveringsperiode is de initiele levering. Die wil nog wel eens afwijken van de reguliere levering. Daarom mag voor elke leveringeperiode als eerste levering de initiele levering worden aangeleverd die wordt aangegegeven door jaar-I. Die mag alleen als eerste en precies een keer worden aangeleverd. Voor onregelmatige leveringen bestaat de A(nders) tag die gevolgd mag worden door een willekeurig geheel getal. Echter: elke levering is ook hier uniek.

 |  Kode | Periode | Formaat | Voorbeelden | 
 | ----- | ----- | ----- | ----- | 
 | J | Jaarlijks | YYYY-J | 2023-J, 2024-J | 
 | H | Halfjaarlijks | YYYY-H[1\|2] | 2020-H1, 2023-H2 | 
 | Q | Kwartaallijks | YYYY-Q[1..4] | 2021-Q2 | 
 | M | Maandelijks | YYYY-M[01..12] | 2021-M02, 1992-M11 | 
 | W | Wekelijks | YYYY-W[01..53 | 1997-W01, 2023-W36 | 
 | D | Dagelijks | YYYY-D[001..366] | 2015-D025 | 
 | A | Ad-hoc | YYYY-A[\<elk geheel getal>] | 2019-A4033 | 
 | I | Initieel | YYYY-I | 2019-I | 