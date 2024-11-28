## Brief presentation:
Det är många som har frågat om vad som ska sägas på redovisningarna. Taken är att ni preseterar ert projekt och ert arbete. Vad jag vill se är:

* Att spelet funkar, spela igenom det live under reodvisningen. 
* Övergripande skisser över arkitekturen (med de viktigaste klasserna och ett flödesdiagram som visar hur datat flödar) Tänk på att de andra i klassen inte är så instta i ert projekt, en arketektorisk överblick är guld värd så att alla kan hänga med.
* Lagom mycket kod, välj ut de mest intressanta delarna och visa upp. Ni behöver inte gå igenom allt.
* Er Trello-board, berätta något om hur det har gått att bryta ner delmomenten och jobba med boarden
* Et git-hub, visa och berätta hur ni har jobbat med mergning och branchning 
* Hur det har gått att jobba i grupp
* Lärdomar, både positiva och negativa. Vad gjorde ni som var bra och finns det något ni aldrig kommer att göra om?

## Vår presentation:

1. **VICTOR (Aka LuckyLudo):
Att spelet funkar, spela igenom det live under redovisningen.**
    1. Kör ett helt spel med 3 rundor
    2. Byt properties, och starta ett nytt spel
    3. Starta två klienter till för att visa att det funkar
    4. Avbryt spelet mitt i
2. **YLVA:
Övergripande skisser över arkitekturen (med de viktigaste klasserna och ett flödesdiagram som visar hur datat flödar) Tänk på att de andra i klassen inte är så instta i ert projekt, en arketektorisk överblick är guld värd så att alla kan hänga med.**
    1. I Figma visa våra klasser och övergripande vad varje klass gör.
3. **TOMAS:
Lagom mycket kod, välj ut de mest intressanta delarna och visa upp. Ni behöver inte gå igenom allt.**
    1. Visa vår prefix-modell för att visa hur vi hanterar data mellan klient och server.
    2. Client: tar emot data från server
    3. ClientController: skickar data med prefix
    4. Game: i metoden handleClientRequest tar vi emot meddelanden med prefix
    5. run()-metoden i Game hanterar spelets gång
4. **VIKTOR: 
Er GitHub-projekt-board, berätta något om hur det har gått att bryta ner delmomenten och jobba med boarden**
    1. Visa våra tickets och upplägg med sprints
    2. Visa Figma
    3. Visa git-branchning och mergning i IntelliJ, visa och berätta hur ni har jobbat med mergning och branchning. Feature-branches, develop, main.
5. **VIKTOR, fortsätter från 4, andra fyller i: 
Hur det har gått att jobba i grupp. Lärdomar, både positiva och negativa. Vad gjorde ni som var bra och finns det något ni aldrig kommer att göra om?**
    1. Bra lärdomar: 
        1. GitHub-projektvyn stor hjälp, även Figma.
        2. Vi har lagt mycket energi på att visualisera saker och förklara för varandra så alla förstår. Därav Figma.
        3. Normala arbetsdagar tidsmässigt.
    2. Svåra saker:
        1. Svårt att vara nya i gamet och att gå in i ett sånt här projekt med andra där alla är nya. Man har dels lite olika kunskapsnivåer, men framförallt har man mentala bilder som skiljer sig, just eftersom allt är väldigt nytt.
        2. Saknar viss vokabulär. Svårare att effektivt måla upp en gemensam bild.
        3. När man jobbar på sina egna brancher och kommer tillbaka och projektet har utevcklats vidare på andra håll, kan det vara svårt att uppdatera sig själv på vart man är.