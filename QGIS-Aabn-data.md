Af: **Saskia Gooding**, Frederiksberg Kommune  
Med bidrag fra:

**Indhold:**

Udeover at åben data fra ’Tilføj lag’ menuen, som blev beskrevet i ’Quick Start Guide’, kan du bruge de følgende metoder. Punkt 2, 3 og 5 er især relevante hvis du skal veksle data med f.eks. eksterne konsulenter.

I denne guide vil du lære at:

1. [Genkende de vigtigste filtyper](#filformater)
2. [Åben GIS data filer fra mappestruktur](#aabn_mappe)
3. [Åben GIS data fra databasen](#aabn_database)
4. [Fjerne lag fra kortet](#fjern)
5. [Gem data som Shape eller Tab fil](#gem)

I løbet af guiden vil der være blå temabokse, som forklarer specifikke emner mere dybtgående. Du behøver ikke læse disse, men de kan være med til at øge din forståelse for QGIS og GIS generelt.

I løbet af guiden vil der være **grå tekster**, som forklarer specifikke emner mere dybtgående. Du behøver ikke læse disse, men de kan være med til at øge din forståelse for QGIS og GIS generelt.

**Fed bogstaver** viser de handlinger som du skal udføre.

<a name="filformater"></a>
###1. GIS grafik- og filformater

(Se også **\Oevelse\_data\GIS\_data\_diagram.pdf** og **GIS_sammenligning.pdf**)

I bund og grund, bruger GIS (og de fleste grafik programmer) to måder at repræsenterer data grafisk: Vektor og Raster (se faktaboks [’Vektor vs Raster’](#vekras)). Det er godt at forstår forskelle da man skal oft vide om en fil er vektor eller raster for at åbne den i QGIS.

Men GIS data kommer i utallige filformater, og QGIS kan åben mange af dem.
Der er heldigvis kun få filtyper som bliver brugt regelmæssigt i vores arbejde: ’Shape’, ’Tab’, og i en mindre grad, ’.ecw’ filer (se faktaboks [’Filtyper’](#filtyper)).

Udeover det, kan vi åben data fra vores database (se faktaboks [’Databaser’](#databaser)).

<a name="vekras"></a>
>####Vektor vs Raster
>
>**Vektorgrafik** er opbygget af punkter og vektorer (linjer), som computeren uderegner til punkter, linjer og polygoner (arealer). Vektorgrafik kan skaleres uden at udseende ændrer sig.  
Det er det oftest brugt form for data i vores GIS arbejde.
>
>**Rastergrafik** er opbygget af et gitter bestående af millioner pixels (foto). Det giver et højt detaljeniveau, men skalerer ikke pænt.  
Det bruges primær til orthofoto.

>![1
>vek_ras](images/3_Aabn_data/1_vek_ras.gif)  
Billede fra: http://kelseypromo.com/CatalogEngine/GeneralInfo.cfm?ProgramID=2476

<a name="aabn_mappe"></a>
###2. Åbn raster fil (f.eks. orthofoto) fra mappestruktur

**a.** Klik på ’Tilføj rasterlag’.  
![4_raster](images/3_Aabn_data/4_raster.jpg)

**b.** Naviger frem til dine ortofoto.

**c.** Vælg ’x.ecw’ i vinduet (1).

**d.** Klik ’Åbn’ (2).  
![5_aabn](images/3_Aabn_data/5_aabn.jpg)

Nu er der raster data synligt i kortvinduet og i lagvinduet.  
![6_lag](images/3_Aabn_data/6_lag.jpg)


<a name="filtyper"></a>
>####Filtyper
>
>Selv om en GIS datafil vises som et enkelt element i QGIS, er de ofte opbyggede af flere filer med samme navn, men forskellige filendelser.

>**Det er meget vigtig at alle filer er med, når filen flyttes, kopieres, omdøbes eller sendes.**

>**SHAPE fil:**  
*Primær filendelse:* .SHP  
*Sekundære filendelser:* .DBF .PRJ .QIX .QPJ .SHX  
*Grafiktype:* Vektor (punkter, linjer eller polygoner - men aldrig en kombination af disse).  
*Brug:* Mest almindelig filtype i QGIS  
![2_shp](images/3_Aabn_data/2_shp.jpg)

>**TAB fil:**  
*Primær filendelse:* .TAB  
*Sekundære filendelser:* .DAT .MAP .ID .IND  
*Grafiktype:* Vektor eller raster  
*Brug:* Mest almindelig filtype i MapInfo, kanåbnes i QGIS, men ikke redigeres.  
![3_tab](images/3_Aabn_data/3_tab.jpg)

>**ECW fil:**  
*Primær filendelse:* .ECW  
*Sekundære filendelser:* .TAB .EWW  
*Grafiktype:* Raster  
*Brug:* Hovedsageligt brugt til orthofoto (luftfoto).

<a name="aabn_mappe"></a>
###3. Åbn vektor fil (Tab, Shape m.v.) fra mappestruktur.

**a.** Klik på ’Tilføj vektorlag’.  
![7_vektor](images/3_Aabn_data/7_vektor.jpg)

**b.** Klik på ’Gennemse’ (1).  
![8_alle](images/3_Aabn_data/8_alle.jpg)

**c.** Ved ’Filtype’ vælg ’Alle filer’ (2).

**d.** Naviger frem til **\Oevelse_data\layers** (her er der både Tab og Shape filer).
Det ser ude som om der rigtig mange filer, og mange med det samme navn (se faktaboks ’Filtyper’).

**e.** I stedet for ’Alle filer’, vælg ’Mapinfo-fil...’ ved ’Filtype’ (2).

Nu er der en list med cirka 10 .tab filer med individuelle navne.

**f.** Nu skift til ’ESRI Shapefiles...’ ved ’Filtype’ (2).  
![9_filtype](images/3_Aabn_data/9_filtype.jpg)

Nu er der kun en .shp fil synligt.

####For at åbne en eller flere filer fra denne mappe:

**g.** Skift evt. til ’alle filer' igen (2)

**h.** Vælg fil(er) som ender med .shp eller .tab i vinduet (3).

**i.** Klik ’Åbn’ (4).

**j.** I næste vinduet klik ’Åbn’ igen.

Nu er der vektor data synligt i kortvinduet og i lagvinduet.  
![10_lag](images/3_Aabn_data/10_lag.jpg)

<a name="databaser"></a>
>####Databaser:
>
>En database er et program som styrer data og muliggør hurtig lagring og genfinding af disse data.

>Disse databaselagret data er ikke i en bestemt filformat som .tab eller .shp, hvilke betyder at forskellige programmer kan få adgang til det samme datasæt, uden at det skal konverteres mellem filtyper.

<a name="aabn_database"></a>
###4. Åben GIS data fra databasen

**a.** Klik på ’Tilføj MSSQL Spatiallag’.  
![11_mssql](images/3_Aabn_data/11_mssql.jpg)

**b.** Klik på ’Forbind’ (1).

**c.** Fold en af grupperne ude (2). Her kan du se lidt nyttig information:  
Lagets gruppe (3),  
Lagets navn (4),  
Lagets vektortype - punkt/linje/polygon (5).

>NB. Disse lag har ikke en filtype som Tab eller Shape, man de kan gemmes et andet sted som en af disse (eller noget andet).

**d.** Vælg et eller flere lag som du vil tilføje til kortet.
(Du behøver ikke at holde ’shift’ eller ’ctrl’ nede for at vælge flere. Klik igen på et lag for at fjern det fra valget).

**e.** Klik ’Tilføj’ (6).  
![12_database](images/3_Aabn_data/12_database.jpg)

Nu har du data fra databasen synligt i kort- og lagvinderne.

<a name="fjern"></a>
###5. Fjern lag fra kortet

**a.** Højreklik på laget i Lagvinduet, og klik ’Fjern’.  
![13_fjern](images/3_Aabn_data/13_fjern.jpg)

<a name="gem"></a>
###6. Gem vector lag som Shape fil til videre brug i QGIS m.m.

Hvordan du gemmer din data kommer lidt an på hvad du skal bruge det til.
Hvis det er til en konsulent, spørg ind til:

* Hvilke filtype de skal bruge - Tab, Shape, andet.
* Hvilke CRS de bruger f.eks. EPSG:25832 eller ESPG:4326

**a.** Højreklik på et lag i lagvinduet og vælg ’Gem som...’.  
![14_gem_som](images/3_Aabn_data/14_gem_som.jpg)

**b.** Vælg ’ESRI Shapefile’ fra listen ’Format’ (1).

**c.** Vælg hvor du vil gemme filen ved at klikke på ’Gennemse’ (2) og navigere frem til den rigtige mappe. Giv det et navn og tryk ’Gem’.

>Hvis der **ikke** står ’ETRS89 / UTM zone 32N’ ved ’CRS’:

>**d.** Klik på ’Gennemse’ (3).

>**e.** Tast ’25832’ ved ’Filter’.

>**f.** Klik på ’ESPG:25832’ i en af listerne over koordinatsystemer.  
(Der skal stå ’ETRS89 / UTM zone 32N’ ved ’Valgt CRS’.)

>**g.** Klik ’OK’.

Hvis du vil tilføje den nye lag til kortet (kan anbefales, da man kan tjekke om gemmeprocessen er lykkedes som planlagt):  
**h.** Sæt et flyben ved ’Føj gemt fil til kort’ (4).

Afslut gemmeprocessen:  
**i.** Klik ’OK’.  
![15_gem_shp](images/3_Aabn_data/15_gem_shp.jpg)

###7. Gem vector lag som Tab fil til brug i Mapinfo bl.a.

**a.** Højreklik på et lag i lagvinduet og vælg ’Gem som...’.  
![14_gem_som](images/3_Aabn_data/14_gem_som.jpg)

**b.** Vælg ’Mapinfo TAB’ fra listen ’Format’ (1).

**c.** Vælg hvor du vil gemme filen ved at klikke på ’Gennemse’ (2) og navigere frem til den rigtige mappe.  
>Sørg for at der står ’ETRS89 / UTM zone 32N’ ved ’CRS’, eller det CRS som konsulenten har bedt om:

>**d.** Klik på ’Gennemse’ (3).

>**e.** Vælg den ønskede CRS fra listen.

>**f.** Klik ’OK’.

Afslut gemmeprocessen:  
**g.** Klik ’OK’.  
![16_gem_tab](images/3_Aabn_data/16_gem_tab.jpg)


**Nu er du færdig med at åbn og gemme data, og kan fortsætte med den næste øvelse: ['Tegningsguide'](https://github.com/kosgis/QGIS-vejledning/wiki/QGIS-Tegningsguide "Øvelse 4 - QGIS - Tegningsguide").**











