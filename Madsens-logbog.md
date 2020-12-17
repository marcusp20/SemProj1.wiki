Emil Madsen, logbog til refleksion og noter omkring projektet. 


logbog 22/9/20

Gruppen har været igang med at få gruppeprojekt kontakten lavet. Herefter startet  vi med, at finde hvilken af de FN-verdensmål der så interessante ud individuelt. Hvor vi efterfølgende diskuteret og begrænset hvilken FN verdensmål, som var interessant at arbejde med. Til alle de begrænset FNs verdensmål der var, lavet vi et problemtræ, hvor vi startet med ideer og hvilken problemer der kan være.


logbog 29-09-2020

Hvad har gruppe lavet i dag? 

Gruppen startede ud klokken 930 med at lave en brainstorm over de problemer der er på det valgte verdensmål. 

Derefter gik vi igang med at lave et problemtræ for at strukturere vores problemer og udvælge bestemte problemer. 
Argumenter for at skære visse ting fra.

Personlige erfaringer hertil: 

Havde ikke selv gjort det store forberedelsesarbejde, hvilket tydeligt kunne mærkes, da man følte sig forvirret over hvad der skulle gribes an først. 


01-10-2020:

Her mødtes gruppen for at færdiggøre problemformuliering og sprøgsmål dertil. Vores posters design tog jeg ansvaret for at lave, da jeg havde mest styr på at lave grafik, apperently. Det skulle vise sig at blive en sværere opgave end forventet. Føler også at posteren er overflødig hvis ikke man har evnerne til at lave den. 
03-11-2020

Mødte klokken 12 i gruppen ved uni. Vi startede med at snakke om hvordan tidsplanen for forløbet skulle være. 
Havde konstant en fornemmelse om, at vores projekts ambitioner var sat alt for højt, i forhold til de ting vi gerne ville have med i spillet. En ting er, at sidde og snakke om de ting man gerne vil have med, en anden ting er faktisk at finde løsningerne og implementere de muligheder vi gerne ville have i spillet. 








27/10-2020

Vi begyndte for alvor at komme i gang med at skrive lidt kode, og finde ud af, hvordan vi kunne repræsentere items og interactebles. Samt vores spiller inventory. Jeg tænkte at det smarteste lige foreløbig, ville være at lave hashmap over inventory, i String -Boolean format. Det vil sige, at hvis du køber en skovel, vil værdien for ”shovel” i mappet blive sat til True. Denne løsning ville være fin, i forhold til at skulle bruge en arrayliste af items, da vi slipper for at loope igennem, for at tjekke om vores item findes. Det gjorde også, at vi ikke skulle tænke på duplicates eller på om vi skulle slette items eller tilføje dem igen.
Igen, kan vi nå det hele, er min største bekymring. 

05/11-2020:

Jeg arbejde i godt og vel en 4-5 timer på at lege lidt rundt med field objektet, som mig og phillip har ansvar for. 
Vi havde nogle spørgsmål der skulle svares på, før vi gik i gang. 
Hvad kan man gøre på Field Interactable objektet? 
-	Så frø/afgrøder
-	Vande mark 









12-11-2020

Crops skal sættes til false i hashmap, efter hvert brug. 
Når man købte i store, skulle værdien i hashmap på player, på det item key man havde, ændres til true. I store itemlist skulle itemmet fjernes helt når det var købt, medmindre item’et startede med ”bag of”. 
Dette skulle vise sig at være en god idé, da vi ikke laver nye objekter af items. For havde vi gjort det, ville vi pludseligt have mange item objekter fyldt op i inventory, da playeren kan købe uendelige mængder af clover. 
Fik lavet mere på vores kildekode, dog ikke gået i gang med vores GUI endnu. Det bliver meget spændende om vi når det hele. Synes indtil videre spillet er ved at være nogenlunde 
Unknown 




03-12-2020

Hvordan kan vi give Feedback til brugeren, når vi interagerer med et objekt i GUI?
Overfør console output fra system.out til en Label. 
Ved hjælp af klassen ByteArrayInputStream, kan vi fange vores konsol output ved hjælp af dens Tostring metode, som printer det gemte data i en buffer. 

Aaaaaaaaaaaaaaaaaaaaaaaaaa

logbog 3/12-2020

Vi havde aftalt et møde ind over discord og merge vores alles projekter sammen til 1. Dette var der lidt små problemer med, man da vi havde nogle rutinerede (markus) gik det forholdsvist godt. Der var ingen major bugs. Derefter skrev vi os på i trello og gik i gang med opgaver todos. 


Logbog 2/12-2020
Sygdom denne dag, måtte blive i sengen. 
Men det betyder ikke, at man ikke kunne komme med en smart løsning: 
Da alt vores feedback i det tekstbaserede, blev udskrevet til konsollen gennem system.out. Skulle vi have denne feedback styret over på et label i grafikken. Jeg måtte længe lede efter en løsning på nettet til, hvordan jeg styrede outputtet. Dog fandt jeg løsningen. 

Logbog 25/11-2020
Vi mødte omkring 15 og gik i gang med rapport og to do’s. Det var primært mig og oliver der stod for at få GUI implementeret mens de andre lavede andre opgaver. GUI var virkeligt frustrerende da jeg ingentid forstod om det i starten. Men kæmpede mig ihærdigt igennem tutorial hell, og med olivers hjælp fik vi kommet nogenlunde i gang. 
Logbog 24/11-2020
Mere GUI, det er mest bare arbejde arbjede arbjde på nuværende tidspunkt. 
Gruppens samarbejde gik fint. 

Logbog 17/11-2020

Gruppen havde aftalt, at alle brugte noget af weekenden på at skrive rapport. Det var lidt frustrerende at møde op, og være den eneste der havde skrevet noget på rapporten… 
Der var ved at blive lidt stress på. Gui var ekstremt svært at komme i gang med, fordi jeg ikke følte jeg havde den nødvendige viden omkring javafx eller scenebuilder. Godt  nok havde vi haft om det i undervisningen, men der var på ingen måde gået i dybden med det. 

Logbog 12/11/2020

Hvad har vi lavet:
Idag har snakket om GUI, og gjort os nogle overvejelser omkring hvordan det skal se ud. Fx vores playersprites og vores baggrundbilleder, samt hvordan vi visuelt skulle vise ting som NPC dialog og feedback fra vores 
Vi har fået udfyldt vores Trello omkring Todo's og mangler.

aftalt spillereglerne for Trello , samt diskuteret lektier, Alle skal have skrevet noget til rapporten til næste tirsdag hvor vi mødes igen, vi har indset vi er lettere bagud, og skal have indhentet det sidste.

Logbog 10/11/2020
Blev ramt af noget influenza her. Vores 
Logbog 05/11/2020
Skal laves før pres (forhåbentlig)
Merge vores arbejde, mange konflikter på min gren med masteren, da jeg ikke havde pushed i lang tid. Vi fik dog hurtigt styr på det. 
logbog 03/11/2020

Gruppen mødte ind klokken 12 ved uni. Jeg kunne godt se, at den tekstbaserede version af spillet, ikke var helt funktionel endnu, men vi skulle snart først aflevere om en uge. Vi fik lagt en tidsplan for hvad der skulle nås. 
logbog 27/10-2020

Vi planlagde hvad vi skal have færdig til næste gang: ...
Vi snakkede også om room-layout. Jeg tog ansvar for at sætte det op med hashmapsne. 
derudover gik vi igang med at snakke om hvad de forskellige rum skulle indeholde.

Alle var mødt op, og samarbejdet gik godt.



logbog 22-10-2020
Generelt meget forvirring. 

Kodningen gik ikke super godt, det var svært at få fodfæste, når man stadig ikke helt forstod det udleverede kildekode. Vi prøvede at lave UML diagrammer for at få noget struktur. Det hjalp heller ikke meget, når nogle af gruppen sad over discord og andre fysisk fremmødt. 
logbog 20/10/2020

Dagen startede sløvt, og det var svært at forestille sig, hvordan vi skulle løse dette problem vi stod med. Nødvendig viden til formidling og ideer til selve designet af spillet blev diskuteret. Ingne kodning 
Vi gav os selv lektier for til 22/10/2020 hvor vi mødes igen, og skal fremlægge for hinanden hvilken viden der er vigtigt at have med i spillet.

logbog 6/10/2020
logbog 1/10/2020

Gruppen mødte ind klokken 10, enten gennem et virtuelt medie(discord) eller fysisk tilstedeværelse. Vi fik færdiglavet problemformulering. Færdiglavet poster tekst indhold. - korrikturskrivning Udkast til kunsten og artworket på poster. Vi har lavet tidsplan, Gants tidsplan.
Hvordan gik samarbejdet: Fint. Produktive. 

