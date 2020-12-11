Beslutninger taget hen af vejen:

**TEKSTBASERET**

1. FN-verdensmål 15, vi besluttede fælles efter kort gennemgang af de 17-verdensmål at lave et farmerspil via FN-15. I denne process benyttede vi os af brainstorm og idegenerering (vi fandt alle på en måde at lave noget ifht. verdensmålet og gennemgik det fælles).

2. Derefter brugte vi vidensindsamlingsmetoden til at finde noget information på emnet og lavede et problemtræ for at få overblik over emnet.
Vi diskuterede hvilke afgrænsninger der skulle laves på emnerne og hvilke der passede bedst til vores vision for produktet.

3. Efter at have valgt vores verdensmål og nedskærpet idéerne lidt kørte vi en brainstorm på de tilbageværende ideer. Dette gav os et godt overblik over hvilke ting vi skulle gå i dybden med for at få faglig relevant viden ifht. produktet.

4. Ørkendannelse konkluderede vi ikke var relevant for vores idé/vision for spillet, da det pegede mod et farmerspil på daværende tidspunkt.

5. Vi diskuterede om co^2 skulle være med, men da det ikke er relevant for vores kerneproblem (det bæredygtige landbrug), derudover er det svært at måle på, valgte vi ikke at inkludere dette.

6.  Emnet invasive arter blev også sorteret fra, da det ikke virkede relevant ifht. problemstilling.

7. Herefter gik selve opgaven på at lave problemformulering og få formuleret underspørgsmål og delspørgsmål. Vi kom frem til 2 problemformuleringer, og måtte herfra tage en beslutning om at vælge mellem 2, eller at formulere en helt tredje.

* Hvordan kan vi videreformidle de handlingsmuligheder, den enkelte landmand har, via et formidlingsspil, for at undgå skader i økosystemet?

* Hvordan kan man videreformidle viden omkring bæredygtig landbrug, gennem et formidlingsspil, for at forebygge ødelæggelse af vores økosystem?

* Hvordan kan man reducere den virkning som landbruget har på dets økosystemer uden at forværre vilkårene, ved hjælp af et formidlingsspil?

Efter nærmere kig på opgavebeskrivelsen dannede vi en 3. problemformulering som overholdte kravene bedre ifht. de forrige udkast. 

Vi endte med følgende:
Kan vi forøge viden om bæredygtigt landbrug, og handlemuligheder for landmænd i et formidlings spil?  

Efter en masse indbyrdes dialog og konsultation med vores vejleder mht. vores problemformulering, blev det til det endelige resultat.

8. Efter kodning begyndte, diskuterede vi hvilke rum vores produkt skulle indeholde, altså hvad der virkede relevant ifht. verdensmålet (FN-15).
Vi diskuterede hvordan vi implementerer inventar og objektshåndtering. der var 2 muligheder.

* Samle ting op, altså du har en carrying capacity, og kan smide ting igen.

* Objekter som brugeren får muligheder for at bruge, afhængigt af hvilke rum de befinder sig i, og disse objekter er ikke lagrede på spillerens inventar?

Produktet endte med at være baseret på mulighed nummer 2, da vi kunne kombinere en række kommandoer, afhængigt af hvilket rum vi befandt os i.

9. Vi brainstormede over alle de ting som vi associerede med en farm, og derfra lavede vi en liste med ting man skulle kunne interegere med (interactables), samt hvilke rum spillet skulle indeholde **(henvis til vores krav)** og hvilke items.

10. Vi begyndt at kigge på "layout af rum", og valgte HQ som midtpunkt, da det er "starten", også byggede vi ud efter det. 

Inventory har vi diskuteret om hvordan den skal virke forhold til Store... Vi har valgt at lave en liste med true/false forhold til hvis item er false, dukker den op i store, og hvis den er true, vil den være i inventory. Dette gøres med Hashmap på Player klassen. (listitems).

Vi er ikke helt enige omkring at kører alt farming ud fra fields rummet, så den vender vi tilbage til når vi kan prøve programmet.

11. Efter at have idéen til spillet på plads, og en god række tanker til implementeringen, satte vi en række krav til vores spil (**KIG PÅ FUNKTIONELLE OG IKKE FUNKTIONELLE**). 
* Bevægelse mellem rummene. 
* Liste over spillerinventar. 
* Ventetid på høstning. 
* Ved spilstart, skal mayor sige noget bestemt.
* Spillerens input skal have konsekvenser (da dette reflekterer godt i et formidlingsspil)
* Konsekvenser skal formidles, så der dannes et sammenhæng for spilleren.
* Det skal være muligt at save/load game så man ikke mister progress.

12. Vi beslutter os for at holde overblik over vores process (hvilke ting der skal ordnes og hvem der står for hvad) at benytte resourcen Trello(find det reelle navn på denne type resource (kanban board?)) til dette.

13. Efter en længere tidsperiode, hvor arbejdet ikke virkede optimalt besluttede vi os for at splitte os op i mindre gruppe og arbejde på det uafhængigt af hinanden med hver vores område for spillet. Dette satte tempoet en hel del op for selve programmeringsdelen.

**GUI**
Vi satte en bunke krav til vores GUI, heriblandt funktionelle og ikke-funktionelle, samt nogle grund-ideer.
* Man skal kunne bevæge sig rundt på scenen.
* Der skal være nogle npc'er tilstede i rummene (som man kan interegere med)
* Når man går fra at så med skovl, til trakter kommer der ingen visuel ændring.
* Det visuelle skal opdateres, i takt med at spillet forløber.
* Spillerens input kan ændre tilstanden på vores objekter (interactables).
* Der laves en dialog box
* Der skal være en tutorial (man guides)
* Der skal være en help button til basics (denne er især relevant, da spillets målgruppe var farmers og de ikke nødvendigvis er særlig computer vante) (Vi har overvejet at bruge piltaster istedet for WASD)
* Man skal kunne se hvad man har i sin inventar.
* Efter mange playthroughs, blev det tydeligt at det var monotont, kun at kunne have 1 af visse ting, og derfor blev det gjort muligt at have flere af visse ting.
* Vi startede ud med at intentioner om 7 rum, men shed blev sorteret fra, da denne skulle fungere som visuel inventory, men det ville ikke tilføje noget til spillet.
* Der skal være fiksede punkter, hvor man kan gå fra scene til scene. Dermed skal der også være Collisionboxes.
* Spillet må ikke være for avanceret, men skal indeholde de basale farming-ting.
* 

