# taak rond het verstaan van conditions en lussen samen met hun gebruik.

Bekijk eerst de theorie, omschrijf vervolgens in eigen woorden. Maak zelf een toepassing.

## vb: if

if staat voor ALS, gevolgd door een condition tussen de ronde haakjes.

syntax:

```code
if (condition) { // uit te voeren code}
```

uitleg: als de condition een 'true' opleverd, dan word de uit te voeren code uitgevoerd, anders niet.

voorbeeldcode:

```code
const a = 0
const b = 5

if (a > b) {
    console.log("a is groter dan b")
}
```

> > maak dit voor elk van onderstaande vergelijkingen of lussen

IF/ELSE

uitleg:
    Als dan en doe iets anders als dit niet zo is.

syntax:
    if(condition){uitgevoerde code}
    else(condition){uitgevoerde code}

uitleg:
    hij voert het uit als het true is

voorbeeldcode:
    let getal = 6

    if (getal >= 5) {
    console.log("Je bent geslaagd");
    }
    else{
    console.log("Je bent niet geslaagd");
    
    }







IF/ELSE IF/ ELSE

uitleg:
     als de code dit is dan doe dit, zo niet doe dit en anders doe je gewoon dit.

syntax:
    
    if (condition) {
    uitgevoerde code
    
    }
    else if (condition) {
    uitgevoerde code
    
    }
    else{
    uitgevoerde code
    }

uitleg:
    Hij kijkt naar de condition die geldt voor hem.

voorbeeldcode:
    let getal = 1

    if (getal > 5) {
    console.log("HET IS GROTER DAN 5");
    
    }
    else if (getal < 5) {
    console.log("HET IS KLEINER DAN 5");
    
    }
    else{
    console.log("HET IS GELIJK AAN 5");
    
    }






FOR

uitleg:
    als je weet vooraf dat je iets veel moet herhalen.


syntax:
    for (initialisatie; conditie; stap) {uitgevoerde code}

uitleg:
    zolang de waarde true blijft, blijft de lus doorgaan.

voorbeeldcode:

    for (let i = 0; i < 5; i++) {
    console.log(i);
    
    }






WHILE

uitleg:
    blijft de code herhalen zolang de waarde true blijft.

syntax:
    while(condition){uitgevoerde code}

uitleg:
    als de condition van de waarde true blijft, krijg je de waarde. 

voorbeeldcode:
    let afteller = 5

    while (afteller > 0) {
    console.log(afteller);afteller--
    
    }








DO WHILE

uitleg: doe dit terwijl je ook dit doet. Code wordt altijd minimaal één keer uitgevoerd.

syntax:
do{
    code
}
while(condition);

uitleg:
    de code wordt minimaal 1 keer afgedrukt ook al is de condition false.

voorbeeldcode:
   let getal = 5

    do {
    console.log("getal is gelijk aan 5");
    
    } while (getal < 5);









BREAK

uitleg:
     direct stoppen

syntax:
    for(...)
    if (condition) {
    
    };
    break;

uitleg: 
    de lus stopt

voorbeeldcode:
    for (i = 0; i < 5; i++) {
    
if (i === 3) {
   console.log("HET GETAL IS 3");
   break;
}

console.log(i);

}






CONTINUE

uitleg: 
    stap overslaan

syntax:
    for(...)
    if(condition){

    };
    continue;

uitleg:
    Met continue ga je naar de volgende ronde en slaat de huidige ronde over.

voorbeeldcode:


for (i = 0; i < 5; i++) {

if (i === 3) {
    continue
}
console.log(i);

}


















## Doorheen het eerste trim. heb je verschillende reeksen van oefeningen gekregen. Maak deze opnieuw

Opgelet: Probeer ze EERST zelf uit te werken, vergelijk DAARNA wat AI maakt van de opgave.

plaats teksens EERST de opgave in commentaar, eronder maak je de oplossing.

https://github.com/hdktsaam/2627LussenJavascript

https://github.com/hdktsaam/26275ADBLussen2

https://github.com/hdktsaam/2627LussenJS 

https://github.com/hdktsaam/2627ADBOverhoringLussen 
