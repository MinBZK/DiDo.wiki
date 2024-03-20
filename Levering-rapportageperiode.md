Gegevens worden vaak periodiek geleverd, bijvoorbeeld maandelijks, kwartaallijks of zelfs dagelijks. In de metagegevens wordt aangegeven wat de frekwentie van de gegevensleveringen is. Als de gegevens worden geleverd dan vertelt de [pakbon](Pakbon) welke gegevenslevering het betreft. Dit is ook meteen eencpntrole: gegevens kunnen maar een keer worden geleverd. Als een levering kwartaallijks is dan kan deze alleen maar voor 2023-Q1, 2023-Q2, 2023-Q3 en 2023-Q4 worden aangeleverd. 

Leveringsperiodes zijn uniek binnen leveringen. Eenmaal aangeleverd dan kan deze niet opnieuw worden aangeleverd. Dan moet eerst de eerdere lvering worden verwijderd.

 |  Kode | Periode | Formaat | Voorbeelden | 
 | ----- | ----- | ----- | ----- | 
 | J | Jaarlijks | YYYY-J | 2023, 2024 | 
 | H | Halfjaarlijks | YYYY-H[1\|2] | 2020-H1, 2023-H2 | 
 | Q | Kwartaallijks | YYYY-Q[1..4] | 2021-Q2 | 
 | M | Maandelijks | YYYY-M[01..12] | 2021-M02, 1992-M11 | 
 | W | Wekelijks | YYYY-W[01..53 | 1997-W01, 2023-W36 | 
 | D | Dagelijks | YYYY-D[001..366] | 2015-D025 | 
 | A | Ad-hoc | YYYY-A[\<elk geheel getal>] | 2019-A4033 | 