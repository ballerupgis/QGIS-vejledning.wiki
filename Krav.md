##Når du skriver en guide:
###Indhold og struktur
Se [Quick start guide](https://github.com/kosgis/QGIS-vejledning/wiki/QGIS-Quick-start-guide) for et godt eksempel.

####Øvelsen må gerne består af:

1. Kort, beskrivende overskrift
2. Kort sætning/paragraf om øvelsens indhold/mål
3. Indholdsfortegnelse/liste over øvelsens delmål/trin (som kan bruges til at lave genveje)
4. Trin for trin beskrivelse af øvelsens process
5. Illustrative skærmdumps
6. Evt. korte forklaringer af tekniske ord/teorier

####Kvalitetskontrol
Når du har skrevet en guide, bed en kollega om at prøve at køre det igennem trin for trin, for at fange de værste kontinuitetsfejle og misforståelser. 


###Aflevering til os
Når materialerne er klar til at blive offentliggjort, vil de følgende gøre publiceringsprocessen relativt nemt:

####Tekst:
* En word/pdf fil med øvelsens tekst 
* Meget enkelt formatering/styling f.eks: Punkter/numeralske lister, **fed**, *kursiv*, op til 3 overskriftsniveauer.
* Der hvor der skal indsættes et billede skal billedfilens navn står på en ny linje f.eks: 

>Eksempel:  
>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean pulvinar hendrerit magna. Integer a justo vitae sapien mattis consectetur. Donec nisl velit, mattis in ante a, mattis auctor ipsum.  
>**01_eksempel.jpg**

>Curabitur porttitor semper place...

####Billeder:
* Gerne jpegs, men .png m.fl. kan også lade sig gøre
* Giv billedet et tal som svarer til rækkefølgen i guiden, og et kort, beskrivende navn
* Navnet må ikke indeholde mellemrum eller æ å ø

>Gode eksempler:  
`01_klik_ok.jpg`   
`02_roed_knap.jpg`  
`03_aabn_attributtabel.jpg` 

####Andre filer: (skal forklares bedre)
#####GIS data:
* Filerne (shp, tab, osv) skal gemmes i en mappe 'layers'

#####QGIS projektfiler:
* Projektet skal gemmes så at den refererer til filerne i mappen 'layers'