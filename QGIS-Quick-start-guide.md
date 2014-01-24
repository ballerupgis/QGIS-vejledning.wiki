Indhold:
I denne guide vil du skabe et kort som viser busstoppesteder og busruter ved Frederiksberg Centret som kan printes i A4. Helt konkret vil du lære at:

1. [Oprette et nyt projekt (kort)](#nytprojekt)
2. [Indlejre et eksisterende kort som baggrund] (#baggrundskort)
3. Åbne flere typer datalag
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

<a name="nytprojekt" />

####1 Åbn ’QGIS Desktop’

Klik på ikonet på skrivebordet eller i menuen start

![Start QGIS](https://raw.github.com/kosgis/QGIS-vejledning/master/vejlednings-skaermdumps/1%20Quick%20start%20guide/start_qgis.png)

####2. Gem filen med et sigende navn.

Vælg ’Projekt’ menu, og derefter ’Gem som...’

![gem som](https://raw.github.com/kosgis/QGIS-vejledning/master/vejlednings-skaermdumps/1%20Quick%20start%20guide/gem_som.jpg)

>TIP: Det er god arbejdsgang at gemme et projekt før man begynder at arbejde i det - så har systemet mulighed for at danne en backup i tilfælde af nedbryd.

**Husk at gemme regelmæssigt mens du arbejder.**

<a name="baggrundskort" />
####3. Indlejr et baggrundskort
Mangler beskrivelse

####4. Navigation
Før du går videre med opbygning af kortet, får du en introduktion til nogle af de mange navigationsmuligheder i QGIS.

**Panorér:**
Vælg ’Berør, zoom og panorér’ væktøjet. Klik og hold knappen ned et sted i kortvinduet og bevæge musen for at flytte kortet.

![panorer](https://raw.github.com/kosgis/QGIS-vejledning/master/vejlednings-skaermdumps/1%20Quick%20start%20guide/Panorer.jpg)

**Zoom:**
Med ’Berør, zoom og panorér’ væktøjet, kan du bruge musens scrollknap for at zoom ind og ud. Hvis du ikke har en scroll knap, kan du vælge ’zoom ind’ eller ’zoom ud’ værktøjerne, og klik på kortet for at zoome.

![zoom](https://raw.github.com/kosgis/QGIS-vejledning/master/vejlednings-skaermdumps/1%20Quick%20start%20guide/zoom.jpg)