**Indhold:**
I denne guide vil du skabe et kort som viser busstoppesteder og busruter ved Frederiksberg Centret som kan printes i A4. Helt konkret vil du lære at:

1. [Oprette et nyt projekt (kort)](#nytprojekt)
2. [Indlejre et eksisterende kort som baggrund](#baggrundskort)
3. [Navigere i kortvinduet](#navigation)
4. Åbne flere typer datalag
4. Ændre stil på lagene
5. Tilføje etiketter
6. Oprette en printskabelon
7. Printe som pdf

I løbet af guiden vil der være **grå tekster**, som forklarer specifikke emner mere dybtgående. Du behøver ikke læse disse, men de kan være med til at øge din forståelse for QGIS og GIS generelt.

***

> ####Vigtige QGIS begreber

>**Projekt:** Et QGISprojekt er en fil som fortæller programmet hvad det skal vise når det åbner. Det indeholder ikke selv kortdata, men information om hvor QGIS skal finde det (f.eks. R-drev), og hvordan det skal styles (f.eks. blå prikker), og meget mere. Det er denne filtype du vil gemme til og åbne fra, når du arbejder med QGIS.

>**Lag:** Eller datalag eller kortlag. Et element, eller samling af elementer som vises i QGIS, og kan redigeres. F.eks. et punktlag med træer.

>**Attributtabel:** En (excel-lignende) tabel som indeholder lagets data (f.eks. adresse, navn, antal osv). Her er det muligt at ændre, tilføje eller fjerne data, samt lave mere komplekse beregninger.

>**Kort:** En sammensætning af lag som giver en grafisk repræsentation af data, tilknyttet geografi (dvs, på Frederiksberg)

>**Indlejrede kort:** Der er flere måder man kan tilføje lag til QGIS. Indlejring af projekter er en meget nem og sikker måde at bruge et standardiseret kort i mange projekter.  
>Fordel:  
+ Indlerede lag er uredigerebare. Der er ingen risiko for at det oprindelige kort bliver ændret.  
+ Ved at ændre i det oprindelige kort, vises ændringerne automatisk i alle projekter som har kortet indlejret.
***


####1 Åbn ’QGIS Desktop’ <a name="nytprojekt"></a>

**a.** Klik på ikonet på skrivebordet eller i menuen start  
![Start QGIS](images/1_Quick_start_guide/start_qgis.png)

####2. Gem filen med et sigende navn.

**a.** Vælg ’Projekt’ menu, og derefter ’Gem som...’  
![gem som](images/1_Quick_start_guide/gem_som.jpg)

>TIP: Det er god arbejdsgang at gemme et projekt før man begynder at arbejde i det - så har systemet mulighed for at danne en backup i tilfælde af nedbryd.

**Husk at gemme regelmæssigt mens du arbejder.**


####3. Indlejr et baggrundskort <a name="baggrundskort"></a>
Vi i IT og GIS har skabt baggrundskort til forskellige formål, for
at gøre jeres arbejdsprocesser hurtigere og nemmere.
Disse kan bruges som færdiglavede kort, som baggrund
til andre data, eller til at tegne efter når man opretter nye
objekter.

QGIS projekterne findes her: XXX

**a.** Vælg ’Lag’ menu, og derefter ’Indlejr lag og grupper...’  
![Indlejr lag](images/1_Quick_start_guide/indlejr.jpg)

**b.** Klik på ’...’  
![punkter](images/1_Quick_start_guide/punkter.jpg)

**c.** Vælg ’Gundkort_A3_Grå...’ og klik på ’Åbn’  
![grundkort_A3](images/1_Quick_start_guide/grundkort_A3.jpg)

**d.** Klik én gang på ’Gundkort grå A3’ og klik på ’OK’.  
![grundkort_ok](images/1_Quick_start_guide/grundkort_ok.jpg)

**(OBS! Indlejring virker ikke hvis du ikke klikker på og markér navnet i den hvide boks)**

>Ved at dobbeltklikke på navnet, eller klik på krydset, kan man se hvilke lag kortet er dannet af. Det gøre det muligt at vælge hvilke lag bliver indleret.

Hvis der ikke er et kort synlig i vinduet efter et par sekunder:

**e.** Klik en gang på + til venstre for ’grundkort grå A3’.

**f.** Højreklik på et lag og vælg ’Zoom til kortudsnit’.  
![zoom_kortudsnit](images/1_Quick_start_guide/zoom_kortudsnit.jpg)

Nu har du et gråt kort over Frederiksberg synligt i ’kortvinduet’, og en laggruppe i ’lagvinduet’.  
![kort_og_lagvinduet](images/1_Quick_start_guide/kort_og_lagvinduet.jpg)

>Husk: indlejrede lag kan ikke redigeres. Navnene på indlejrede lag i lagvinduet er altid kursive, så man kan skelne mellem dem og redigerebare lag.

####4. Navigation <a name="navigation"></a>

Før du går videre med opbygning af kortet, får du en introduktion til nogle af de mange navigationsmuligheder i QGIS.

#####Panorér:

**a.** Vælg ’Berør, zoom og panorér’ væktøjet. Klik og hold knappen ned et sted i kortvinduet og bevæge musen for at flytte kortet.  
![panorer](images/1_Quick_start_guide/Panorer.jpg)

#####Zoom:

**b.** Med ’Berør, zoom og panorér’ væktøjet, kan du bruge musens scrollknap for at zoom ind og ud. Hvis du ikke har en scroll knap, kan du vælge ’zoom ind’ eller ’zoom ud’ værktøjerne, og klik på kortet for at zoome.  
![zoom](images/1_Quick_start_guide/zoom.jpg)

**c.** Et klik på knappen ’Fuld zoom’ zoomer ud, så hele kortet kan ses i kortvinduet.  
![fuld_zoom](images/1_Quick_start_guide/fuld_zoom.jpg)

**d.** Vælg et specifikt målforhold ved at taste det i boksen, eller vælg fra listen under kortvinduet.  
![maalforhold](images/1_Quick_start_guide/maalforhold.jpg)

**e.** Højreklik på på en gruppe eller et lag i lagvinduet f.eks. på ’Gundkort grå A3’.

**f.** Vælg ’Zoom til gruppe’ eller ’Zoom til kortudsnit’.  
Så passer zoom automatisk til et niveau hvor hele gruppen, eller hele laget kan ses i kortvinduet.  
![zoom_gruppe](images/1_Quick_start_guide/zoom_gruppe.jpg)

#####Lagvinduet:

**g.** Klik på ’+’ ved en gruppe for at folde den ude, og se gruppens lag.

**h.** Klik på ’+’ ved et af lagene for at se hvordan stilen ser ude.

**i.** Klik på ’x’ for at gøre et lag eller gruppe usynlig i kortvinduet.  
![lagvinduet](images/1_Quick_start_guide/lagvinduet.jpg)

