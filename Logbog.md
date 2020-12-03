## logbog 3/12-2020

Alle i gruppen mødte ind online over discord, hvor vi gik igang med at merge vores forskellige grene til master. Der var lidt konflikter i merging og nogle uventede små problemer, men ellers blev det klaret og vi har alle en updatet master der er nogenlunde bugfree. Gruppen blev enige om, at fortsætte hver især på egen hånd med kodning, hvor vi skriver os på en to do fra Trello. Efter dette ville gruppen mødes igen senere på dagen og snakke om de ting de har fået lavet, evt diskutere de beslutninger der er foretaget. 

## Logbog 2/12-2020

Joachim, Claus og Olver mødte fysisk, og Marcus var med på discord. Dre blev arbejdet på field visuals, quiz dialog og npc i gui. Næste gang skal der merges fra andre branches.

## Logbog 25/11-2020

Vi mødte op kl 15 og gik igang med at arbejde, Claus gik igang med at skrive rapport.
Oliver og Emil gik igang med at arbejde med GUI, og få implementeret, Oliver havde succes med at lave kollision så vi kan styre hvor
player må gå, og ikke må gå.
derudover fik Emil og Oliver gik også igang med at få styr på "start screen (new game / Load game)" 

Joachim gik igang med at ryde op i GITHUB, da vores logbøger og vejleder referater lå i øst og vest.


Fremmødte:
Alle på nær af Marcus og Philip var mødt op. de to udebliver var desværre syge.

Samarbejdet gik fint.


## Logbog 24/11-2020
Hvad har vi lavet:
Idag har vi været igang med at få styr på GUI, samt skrevet noget rapport.
derudover har vi snakket om hvor langt vi er, og hvordan vi kommer i mål.

ellers har vi lagt en dagsplan:

TODO:
1. Få styr på GITHUB (ryd op).
2. Logbøger - FÅ STYR PÅ DEM.
3. Layout - Scenebuilder.
4. Få GUI?? Objekter - Visuel præsentation.
5. Fix bugs and todo's
6. afgræns

Fremmødte:
Alle var mødt op og glade.
Samarbejdet gik fint.




## Logbog 12/11/2020
Hvad har vi lavet:

Idag har snakket om GUI, og gjort os nogle overvejelser omkring hvordan det skal se ud.

Vi har fået udfyldt vores Trello omkring Todo's og mangler.

aftalt spillereglerne for Trello, så ingen er i tvivl, samt diskuteret lektier,
Alle skal have skrevet noget til rapporten til næste tirsdag hvor vi mødes igen, dette skyldes at vi har indset vi er lettere bagud,
og skal have indhentet det sidste.


Fremmødte:
Alle på nær af Oliver er mødt op ude på skolen,
Oliver har desværre været i nærheden af en Corona Konstateret, og derfor deltog han over Discord.
###
.

## Logbog 10/11/2020

Pres...

## Logbog 05/11/2020

### Skal laves før pres (forhåbentlig)
* Merge all branches (@EmilBrach i'm looking at you)
* Clean up code. (Move methods, move code to methods, other general fixes ie. spelling & grammar)
* Add confirmation messages
* No exit from store


## logbog 03/11/2020

Mødte klokken 12 i gruppen ved uni. Vi startede med at snakke om hvordan tidsplanen for forløbet skulle være. 
Plan for denne uge til næste uge: Tirsdag 03-11 skal der skrives lidt rapport, og efter det. Kode, kode, kode, kode, kode... Vi stopper torsdag eftermiddag og så skal vores tekstbaserede stort set være funktionelt og klar til brug så vi kan fremlægge det tirsdag den 10. nov. Weekenden skal bruges lidt på rapport, men ellers er gruppen enige om, at vores kildekode kontra rapport skulle have mest fokus. 

Ting vi gerne ville have lavet, og problemer: 

Bevægelse mellem rummene. Liste over spillerinventar. Ventetid på høstning. Ved spilstart, skal mayor sige noget bestemt. NPC's skal laves færdige. Hvordan skal vi kæde rum, interactebles, NPC's og vores player? Hvordan skal den viden, vi har indsamlet til landbrug, helt præcist formidles? 

Mødereferat: 
Powerpoint præsentation: Sørg for at vores pp bruges til at understøtte det vi siger. 

Hvad laver vi? Problem? Hvordan løser vi? Målsætninger? Reflekteringer? hvad har vi lært? hvad sker der nu, hvad skal vi efter GUI? Underholdende. 

Overvej LateX. 

## logbog 27/10-2020

Vi planlagde hvad vi skal have færdig til næste gang:
...


Vi begyndt at kigge på "layout af rum", og valgte HQ som midtpunkt, da det er "starten", også byggede vi ud efter det.
Emil meldte sig frivilligt til at få styr på exits, og rum til næste gang.

derudover gik vi igang med at snakke om hvad de forskellige rum skulle indeholde.

Inventory har vi diskuteret om hvordan den skal virke forhold til Store... Vi har valgt at lave en liste med true/false forhold til hvis item er false, 
dukker den op i store, og hvis den er true, vil den være i inventory.
Dette gøres med Hashmap på Player klassen. (listitems).


Vi er ikke helt enige omkring at kører alt farming ud fra fields rummet, så den vender vi  tilbage til når vi kan prøve programmet.


Alle var mødt op, og samarbejdet gik godt.


## logbog 22-10-2020

Dagen startede ud klokken 12 hvor halvdelen mødtes op på uni og den anden halvdel deltog over discord. Vi var lidt forvirrede over hvordan vi lige skulle gribe opgaven an og hvordan vi i det hele taget skulle komme i gang. Vejen fra idéer til kode er en svær process hvor mange overvejelser og designchoices skulle gennemgås. Vi gik herefter i gang med at opridse hvilke slags items, Rooms, og interactebles vi skulle have i vores spil, og lavede UML diagrammer ud fra dette. Vi er dog ikke kommet i gang med at skrive på vores kildekode. 

## logbog 20/10/2020

Dagen startede meget sløvt, der var lidt forvirring omkring hvordan vi skulle gribe opgaven an og hvornår vi skulle starte med at kode løs. Vi tænkte, at vi kunne begynde at udarbejde hvordan vores spil skulle virke, og hvilke rum og objekter vi skulle have implementeret i spillet, samt hvordan de bruges i spillet. Vi undersøgte også nærmere vores underspørgsmål til vores problemformulering, da vi skulle anskaffe viden omkring bæredygtigt landbrug, og hvordan vi formidler det i vores produkt.  
Vi gav os selv lektier for til 22/10/2020 hvor vi mødes igen, og skal fremlægge for hinanden hvilken viden der er vigtigt at have med i spillet. 

Vi diskuterede hvordan vi implementerer inventar og objektshåndtering. 
der var 2 muligheder. 
1. Samle ting op, altså du har en carrying capacity, og kan smide ting igen. 

2. Objekter som brugeren får muligheder for at bruge, afhængigt af hvilke rum de befinder sig i, og disse objekter er ikke lagrede på spillerens inventar? 


## logbog 6/10/2020

Gruppen mødte klokken 9, med 1 sygemeldt.
Træffet poster valg.
Uddelt poster dele til præsentation.
Lavede sidste rettelser til poster.



## logbog 1/10/2020

Gruppen mødte ind klokken 10, enten gennem et virtuelt medie(discord) eller fysisk tilstedeværelse. 
Vi fik færdiglavet problemformulering.
Færdiglavet poster tekst indhold. - korrikturskrivning 
Udkast til kunsten og artworket på poster. 
Vi har lavet tidsplan, Gants tidsplan. 

### Hvordan gik samarbejdet. 
Fint samarbejde, ingen problemer. 


## logbog 29-09-2020

### Hvad har gruppe lavet i dag?
Gruppen startede ud klokken 930, Vi startede med at kigge på de ting verdensmål vi havde besluttet at kigge nærmere på, og endte ud med FN verdensmål 15, da alle i gruppen var enige om
at dette kunne blive et interessant emne.
derfra begyndte vi at lave en brainstorm over de problemer der er på det valgte verdensmål. 



Derefter gik vi igang med at lave et problemtræ for at strukturere vores problemer og udvælge bestemte problemer. 
Argumenter for at skære visse ting fra.
Ørkendannelse: Ikke relevant for vores idé til spillet, går imod. 
Co2: Ikke nok kød på. Ikke super relevant for vores kerneproblem samt, komplekst og svært at måle på.  
Invasive arter: Ikke relevant i forhold til problemet. 



Herefter gik selve opgaven på at lave problemformulering og få formuleret underspørgsmål og delspørgsmål. Vi kom frem til 2 problemformuleringer, og måtte herfra tage en beslutning om at vælge mellem 2, eller at formulere en helt tredje. 

* Hvordan kan vi videreformidle de handlingsmuligheder, den enkelte landmand har, via et formidlingsspil, for at undgå skader i økosystemet?

* Hvordan kan man videreformidle viden omkring bæredygtig landbrug, gennem et formidlingsspil, for at forebygge ødelæggelse af vores økosystem?

* Hvordan kan man reducere den virkning som landbruget har på dets økosystemer uden at forværre vilkårene, ved hjælp af et formidlingsspil? 

Vi kiggede på kravet til problemformuleringen i e-tivitet 04 og herefter besluttede vi for at formulere en tredje stilling som havde kravene opfyldt. 


Starten på vores Poster blev begyndt. Herunder introduktion, udgangspunkt, problemanalyse, problemformulering, underspørgsmål, samt kort om metoder. 


### Hvordan gik samarbejdet

Alle i gruppen mente at samarbejdet gik super fint. 
Vi har ramt en fin balance af at dele opgaverne op og snakke i fællesskab om det. 



## logbog 22/9/20

Hvad har gruppet lavet idag:
Gruppen har været igang med at få gruppeprojekt kontakten lavet. Herefter startet  vi med, at finde hvilken af de FN-verdensmål der så interessante ud individuelt. Hvor vi efterfølgende diskuteret og begrænset hvilken FN verdensmål, som var interessant at arbejde med. Til alle de begrænset FNs verdensmål der var, lavet vi et problemtræ, hvor vi startede med ideer og hvilken problemer der kan være.



### Hvordan gik samarbejdet:
Samarbejdet gik godt, da vi hurtigt fik gruppeprojekt kontakten færdig. Hermed fik vi også startet på at lave problemtræer hvor alle kom med ideer og eventuelle problemer. 


