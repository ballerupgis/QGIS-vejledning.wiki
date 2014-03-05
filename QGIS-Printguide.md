Af: **Saskia Gooding**, Frederiksberg Kommune  
Med bidrag fra:

**Indhold:**
Der er uendelige mange valgmuligheder når man laver et printlayout. Denne guide gennemgår første en hurtig, enkelt opsætning baserede på en eksisterende printskabelon. Derefter vil den forklare  nogle af de mange andre muligheder.

I [del 1](#1) af denne guide vil du lære at:

1. [Oprette en printlayout med en printskabelon](#layout)
2. [At navigere i printlayout](#navigere)
2. [Ændre kortudsnit og måleforhold](#flyt)
3. [Ændre tekst](#tekst)
4. [Eksporter til forskellige filformater](#eksport)
5. [Printe](#print)

I [del 2](#2) vil du lære at:

1. [Oprette en tom printlayout](#tom_layout)
2. [Ændre papirstørrelse](#papir_st)
3. [Oprette gitter](#gitter)
4. [Tilføje kort](#kort)
5. [Tilføje overskrift](#overskrift)
6. [Tilføje billede](#billede)
7. [Tilføje signaturforklaring](#signatur)
8. [Tilføje målestok](#målestok)
9. [Tilføje oversigtskort](#oversigt)
10. [Gemme en printskabelon](#print_skabelon)

**Fed bogstaver** viser de handlinger som du skal udføre.

<a name="1"></a>

##DEL 1

<a name="layout"></a>

###1. Opret printlayout

####Opsætning:

Lidt som autocad, har QGIS et andet vindue hvori man forbereder et kort til print: en ’printlayout’ (autocad’s paperspace). Her vil du arrangere kortet, nordpile, overskrift mm på et ’lærred’.

Printskabeloner er færdiglavede printlayouts som du kan bruge med alle dine kort.

**a.** Åbn projektfilen **’\Oevelse\_data\Lokalplan\_opsætning’**.

**b.** Klik på ikonet ’Layoutstyring’.  
![1_layoutstyring](images/2_Printguide/1_layoutstyring.jpg)

Dette vindue giver et overblikke over hvilke printlayouts er oprettede, og giver mulighed
for at oprette flere.

Opret en ny printlayout med en eksisterende skabelon:

**c.** I dropdownlisten (1) vælg ’Specifik’ (det betyder at du vil vælge en skabelon).

**d.** Klik på ’...’ (2), navigere frem til skabelonfilen: **'\Oevelse\_data\print\_composer\lokalplan.qpt’** og klik ’Åbn’.

**e.** Klik ’Tilføj’ (3).

**f.** Giv det et sigende navn og klik ’OK’.

**g.** Klik ’Vis’ (4) for at se den nye printlayout og lukke denne vindue.  
![2_layoutstyring](images/2_Printguide/2_layoutstyring.jpg)

<a name="navigere"></a>

###2. Navigation

**a.** Brug de andre zoomværktøjer (+ og -) til at zoom ind og ude.  
![3_zoom](images/2_Printguide/3_zoom.jpg)

**b.** Brug ’Fuld zoom’ værktøjet til at vise hele siden i vinduet.  
![3_fuld_zoom](images/2_Printguide/3_fuld_zoom.jpg)

**c.** Brug ’Gentegn’ værktøjet til at genfrisk lærredet og alt det indeholder.  
![4_gentegn](images/2_Printguide/4_gentegn.jpg)

**d.** Gem regelmæssigt - denne knap gemmer hele projektet.  
![5_gem_projekt](images/2_Printguide/5_gem_projekt.jpg)

**e.** Brug ’Vælg/flyt objekt’ værktøjet når du vil ændre et objekts størrelse, position eller egenskaber.  
![6_valg_objekt](images/2_Printguide/6_valg_objekt.jpg)

**f.** Brug ’Flyt elementindhold’ værktøjet når du vil ændre kortets udsnit, indenfor sin ramme.  
![7_flyt_indhold](images/2_Printguide/7_flyt_indhold.jpg)

<a name="flyt"></a>

###3. Ændre kortets måleforhold

**a.** Med ’vælg/flyt’ værktøjet valgt, klik én gang på kortet (så den er aktiv), vælg fanen ’Elementegenskaber’ (1).

**b.** Tast ’1500’ i feltet ved ’Skala’ (2) og tryk
Enter på tastaturet.

Læg mærk til at målestokken har ændret sig automatisk (3).  
![8_maaleforhold](images/2_Printguide/8_maaleforhold.png)

**c.** Hvis nødvendigt, gencentrere kortet med ’Flyt elementindhold’ værktøjet.  
![7_flyt_indhold](images/2_Printguide/7_flyt_indhold.jpg)

<a name="tekst"></a>

###4. Ændre tekst

Man kan ikke ændre teksten direkt på lærredet, det skal gøres i fanen til venstre.

**a.** Klik én gang på teksten på lærredet, som skal ændres, f.eks. ’Kort bilag 2’.

**b.** Vælg fanen ’Elementegenskaber’ (1).

**c.** Skriv en alternativ tekst i boksen (2).

**d.** Vælg fonttype og størrelse ved at klikke på ’Font’ (3).

**e.** Vælg farve ved at klikke på ’Fontfarve’ (4).

**f.** Udforske de andre muligheder for at ændre baggrundsfarve, justering m.m. (5).  
![9_tekst](images/2_Printguide/9_tekst.jpg)

<a name="eksport"></a>

###5. Exportér

####Som .pdf:

Vector billedeformat til print, online, email mm.

**a.** Brug ’Eksportér som PDF’ knappen, eller vælge den samme funktion fra ’Layout’ menuen i øverste venstre hjørne.  
![10_eksporter_pdf](images/2_Printguide/10_eksporter_pdf.jpg)

**b.** Vælg destination, navngiv filen og klik
’Gem’.

####Som .svg:

Vector billedeformat til redigering i programmer som Inkscape eller Adobe Illustrator mm.

>NB: Denne funktion er ikke optimalt endnu, da den ikke bibeholder kortets lagopdelinger, og nogengang slet ikke virker.

**c.** Brug ’Eksportér som SVG’ knappen, eller vælg den samme funktion fra ’Layout’ menuen.  
![11_eksporter_svg](images/2_Printguide/11_eksporter_svg.jpg)

>Hvis du får en fejllignende dialogboks op:  
>**i.** Sæt et flyben ved 'Vis ikke igen'  
>**ii.** Klik 'OK'  
>Så burde gemning af filen fortsæt:

**d.** Vælg destination, navngiv filen og klik ’Gem’.

####Som .jpg .bmp .png eller andet:

Rasterbilledeformat til brug i Powerpoint, Word, online, email mm.

**e.** Brug ’Eksportér som billede’ knappen, eller vælg den samme funktion fra ’Layout’ menuen.  


**f.** Husk at vælg den ønskede filtype i gemmedialogvinduet.
 
>NB: Gem som rasterbillede kan være meget langsomt med kort større end A2.  
![13_filtype](images/2_Printguide/13_filtype.jpg)

<a name="print"></a>

###6. Udskriv

**a.** Brug ’Udskriv’ knappen, eller vælg den
samme funktion fra ’Layout’ menuen.

>TIP: Det kan godt betale sig at exportér som pdf, og print derfra, da man bedre kan vurdere den endelige printresultat i en pdf, end i QGIS’s printlayout.

>Det er især relevant når man skal plotte store plancher - lave en pdf, åben pdf’en og sæt zoomniveauet til 100%, kigge lidt rundt i dit kort, for at se om alt er som det skal være, før du sender den til plotteren.

####Resultat:  
![15_resultat](images/2_Printguide/15_resultat.jpg)

<a name="2"></a>

##DEL 2

<a name="tom_layout"></a>

###7. Opret nyt tomt layout

**a.** Åbn kortet du lige har lavet over busruterne.

**b.** Klik på ikonet ’Layoutstyring’.  
![1_layoutstyring](images/2_Printguide/1_layoutstyring.jpg)

**c.** Klik ’Tilføj’ (1).

**d.** Giv det et sigende navn og klik ’OK’.

**e.** Klik ’Vis’ (2).  
![16_Layoutstyring](images/2_Printguide/16_Layoutstyring.jpg)

Nu er der et nyt vindue - det er dit tømt printlayout.

<a name="papir_st"></a>

###8. Vælg papirstørrelse:

**f.** I fanen ’Sideopsætning’ (4) kan du vælge en prædefinerede sidestørrelse, eller indtast selv bredde og højde i mm.  
![17_papir](images/2_Printguide/17_papir.jpg)

<a name="gitter"></a>

###9. Tilføj gitter
Et gitter kan hjælp med at placere kortelementerne på siden.

**a.** Klik på fanen 'Sideopsætning' (1).

**b.** Sæt flyben ved ’Fastgør til gitter’ (2)

**c.** Ændre ’Mellemrum’ til ’5’ (3).

**d.** Ændre ’Penbredde’ til ’0,1’ (4).  
![18_gitter](images/2_Printguide/18_gitter.jpg)

Så er gitteret ikke så iøjnefaldende. Gitteret kommer ikke med i printet eller pdf’en.

<a name="kort"></a>

###10. Tilføj kort

**a.** Klik på ’Indsæt ny kortramme’ ikonen.  
![19_kortramme](images/2_Printguide/19_kortramme.jpg)

**b.** Klik og drag en firkant på lærred.

####Ændre kortets størrelse:

**c.** Brug ’Vælg/flyt objekt’ værktøjet til at ændre størrelsen og position af kortet  
![6_valg_objekt](images/2_Printguide/6_valg_objekt.jpg)

Og **husk** at ’Flyt elementindhold’ værktøjet flytter kortet **indenfor sin ramme**.  
![7_flyt_indhold](images/2_Printguide/7_flyt_indhold.jpg)

<a name="overskrift"></a>

###11. Tilføj overskrift

**a.** Brug ’Tilføj ny label’ værktøjet.  
![20_label](images/2_Printguide/20_label.jpg)

**b.** Klik en gang på læredet hvor du vil indsæt overskriftet.

NB: Man kan ikke skrive tekst direkte i boksen som du lige har indsat - redigering forgår i fanen til højre (2).

**c.** Sørg for at fanen ’Elementegenskaber’ er valgt (1).

**d.** Skrive lidt tekst i feltet til højre (2).

**e.** Klik på ’Font’ knappen (3), og ændre skrifttypen. Klik ’OK’.  
![21_font](images/2_Printguide/21_font.jpg)

**f.** Brug ’Vælg/flyt objekt’ værktøjet til at gøre tekstboksen på lærredet stor nok til at se alle teksten (og evt. endnu større).  
![6_valg_objekt](images/2_Printguide/6_valg_objekt.jpg)

<a name="billede"></a>

###12. Tilføj billede:

**a.** Brug ’Tilføj billede’ værktøjet.  
![22_billede](images/2_Printguide/22_billede.jpg)

**b.** Klik en gang på læredet hvor du vil indsæt
et billede, f.eks. et logo.

**c.** Find et billede på din computer ved hjælp
af ’...’ knappen (1), eller vælg et ikon under
pilen ’Søgemapper’ (2).

**d.** Ændre størrelsen med ’vælg/flyt’ værktøjet,
eller ved at bruge felterne under ’Position og
størrelse’ pilen (3).  
![23_billedeegenskaber](images/2_Printguide/23_billedeegenskaber.jpg)

<a name="signatur"></a>

###13. Tilføj signaturforklaring:

**a.** Brug ’Tilføj ny tegnforklaring’ værktøjet.  
![24_tegneforklaring](images/2_Printguide/24_tegneforklaring.jpg)

**b.** Klik en gang på læredet hvor du vil indsæt
tegnforklaringen.

Signaturforklaring er også ét af elementerne i QGIS som kræver lidt tilpasning, då det starter altid med at vise alt. Det er sjældent man behøver at forklare hver eneste element i kortet.  
![25_tegneforklaring_liste](images/2_Printguide/25_tegneforklaring_liste.jpg)

**c.** Fjern, ændre eller behold titlen 'Tegnforklaring' (1).

Listevinduet (2) viser de kortlag som vises i signaturforklaringen.  


**d.** Markér et uønsket lag og tryk på
minusknappen (3), for at fjern den fra listen, og dermed fra lærredet.

(Hvis du fjerner for mange lag, kan du tilføje dem igen med ’+’ knappen.)

**e.** Markér et lag i listevinduet (2), og tryk på
redigereknappen (4). Omdøb det og tryk ’OK’.

**f.** Under pilen ’Fonte’ (5): Klik på ’Elementfont’ og ændre stilen.

(Ved mere komplekse signaturforklaringer med flere niveauer, vil man også bruge de andre fontknapper).

**g.** Prøv evt. at eksperimentere med indstillinger under pilerne ’Symbol’ og ’Mellemrum’ (6), som angiver hvor meget luft der er mellem elementerne.  
![26_tegneforklaring_egenskaber](images/2_Printguide/26_tegneforklaring_egenskaber.jpg)

<a name="målestok"></a>

###14. Tilføj målestok

**a.** Brug ’Tilføj ny målestok’ værktøjet.  
![27_maalestok](images/2_Printguide/27_maalestok.jpg)

**b.** Klik en gang på læredet hvor du vil indsæt målestokken.

NB: Målestok dannede på denne måde bliver opdateret automatisk hvis du ændrer måleforhold i dit kort.

>Der er flere typer målestok at vælge imellem, og mange aspekter som man kan justere. Det kan derfor godt betale sig at eksperimentere, for at finde en løsning som passer dit kort bedst.

**c.** Sørg for at fanen ’Elementegenskaber’ er valgt (1).

Under pilen ’Hovedegenskaber’ (2):  
**d.** Fra dropdownboksen ’Stil’ (3), vælg ’Linjemærker oppe’.

Under pilen ’Enheder’ (4):  
**e.** Sørg for at ’Enheder’ er ’Meter’; ’Label’ er
’m’; og ’Kortenheder pr. linjeenhed’ er ’1’.

Under pilen ’Segmenter’ (5):  
**f.** Sæt ’Segmenter’ til ’venstre 0’ og ’højre 5’.
Sæt ’Størrelse’ til ’50, og ’Højde’ til ’2mm’.

Under pilen ’Visning’ (6):  
**g.** Sæt ’Labelmargen’ til ’2mm’; sæt
’Linjebredde’ til ’0,2mm’.

Under pilen ’Fonte og farver’ (7):  
**h.** Klik på ’Font’. Skift til Calibri, Normal, 8  
![28_maalestok_egenskaber](images/2_Printguide/28_maalestok_egenskaber.jpg)

**i.** Brug ’Vælg/flyt objekt’ værktøjet til at flytte målestokken til et passende sted på lærredet.

**j.** Tilføj en anden målestok til lærredet. Denne gang vælg ’Numerisk’ fra dropdownboksen ’Stil’ (under pilen ’Hovedenskaber’).

**k.** Under pilen ’Fonte og farver’, ændre fonten til Calibri, 12.

**l.** Brug ’Vælg/flyt objekt’ værktøjet til at tilpas rammen omkring den nye målestok og flytte den til et passende sted på lærredet. 

Det burde se sådan ud:  
![29_skala](images/2_Printguide/29_skala.jpg)

<a name="oversigt"></a>

###15. Tilføj oversigtskort

Et oversigtskort kan hjælpe en læser forstår hvor i verden et kortudsnit er taget henne. Det er ikke så nødvendigt i vores lille kommune, men det er et godt værktøj at kende til.

**a.** Klik på ’Indsæt ny kortramme’ igen.  
![19_kortramme](images/2_Printguide/19_kortramme.jpg)

**b.** Klik og drag en lille firkant på lærred.

**c.** Brug ’Flyt elementindhold’ værktøjet og evt. ’Skala’ funktion i fanen til højre, til at vise hele kommunen i den lille kortvindue.  
![7_flyt_indhold](images/2_Printguide/7_flyt_indhold.jpg)

**d.** Klik på ’Oversigtskort’ (1) i ’Elementegenskaber’ fanen.
![30_oversigt](images/2_Printguide/30_oversigt.jpg)

**e.** Ved ’Vælg oversigtskort’ brug dropdownlisten (2) til at vælge ’kort 0’.

>Det kan godt være det hedder noget andet, eller at der er flere at vælge imellem, hvis f.eks. du har mere end 2 kort i dit layout.

Nu er der en farvede firkant som viser hvilke del af kommunen er vist i det andet kort

**f.** Klik på ’Skift...’ (3) ved ’Oversigtsstil’ for at ændre farven og gennemsigtighed af placeringsmarkeringen.

**g.** Sæt et flyben ved ’Ramme’ (4) og sæt linjebredden til ’0,1’.  
![31_oversigt_egenskaber](images/2_Printguide/31_oversigt_egenskaber.jpg)

<a name="print_skabelon"></a>

###15. Printskabeloner

Som nævnt i starten af denne guide, kan man bruge printskabeloner til at genbruge den samme printlayout flere gang - enten i samme projekt, eller over flere projekter. Kortet i layoutet bliver automatisk udskiftet med projektets kort.

Det sparer dig og dine kollegaer tid, og sørger for at dine kortmaterialer har sammenhæng.

####Opret printskabelon:

Når du har et printlayout åben, som du er tilfreds med, og vil genbruge:

**a.** Tryk på ’Gem som skabelon’ knappen, eller vælge samme funktion fra ’Layout’ menuen.  
![32_skabelon](images/2_Printguide/32_skabelon.jpg)

**b.** Giv det et sigende navn f.eks. ’A4_med_logo’.

**c.** Vælg et sted at gemme det som er tilgængelig for alle som skal bruge skabelonen.

**d.** Klik ’Gem’.  
![33_gem_skabelon](images/2_Printguide/33_gem_skabelon.jpg)


**Nu er du færdig med at opsætte printlayouts, og kan fortsætte med den næste øvelse: ['Åbn data'](https://github.com/kosgis/QGIS-vejledning/wiki/QGIS-Aabn-data "Øvelse 3 - QGIS - Åbn data").**