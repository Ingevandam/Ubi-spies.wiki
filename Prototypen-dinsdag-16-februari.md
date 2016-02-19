#Prototypen dinsdag 16 februari
## Arduino vs. Q Edison (voldoende)
### Laat de LED knipperen op de Q Edison én op de ingebouwde LED op een Arduino.
* laat bij beiden de LED snel knipperen

Code Arduino:

void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}

* laat bij beiden de LED een morse-code bericht uitzenden

Code Arduino:


int ledPin =  12;    // LED verbind met pin 12


void setup()   {                
  
  pinMode(ledPin, OUTPUT);
}

void loop()                     
{
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(3000);                
  digitalWrite(ledPin, HIGH);   
  delay(1000);                  
  digitalWrite(ledPin, LOW);    
  delay(500);   
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(500);
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(3000);                 
  digitalWrite(ledPin, HIGH);
  delay(3000);                 
  digitalWrite(ledPin, LOW);
  delay(500);
  digitalWrite(ledPin, HIGH);
  delay(3000);
  digitalWrite(ledPin, LOW);
  delay(500);
  digitalWrite(ledPin, HIGH);
  delay(3000);                   
  digitalWrite(ledPin, LOW);
  delay(3000);                  
  digitalWrite(ledPin, HIGH);   
  delay(1000);                  
  digitalWrite(ledPin, LOW);    
  delay(500);   
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(500);
  digitalWrite(ledPin, HIGH);
}


* wat zou je nodig hebben om de LEDs op de Q Edison en Arduino synchroon te laten knipperen? Elke student verzint en beschrijft één andere oplossing

Wendy:

Een startmoment dat voor beide apparaten het zelfde is, bijvoorbeeld als er wordt geklapt.

Mitchel:
Beide apparaten op het zelfde moment aanzetten.

Levin:

Inge:

* Wat zijn de overeenkomsten en verschillen tussen de Q Edison en de Arduino? Elke student beschrijft één verschil of overeenkomt.

Wendy:
De Edison maakt gebruik van zijn eigen programmering door middel van een programma, de Arduino programmeer je door middel van INO code, hierdoor is de manier van programmeren voor beide apparaten verschillend.
Wat overeenkomst is dat beide apparaten via de computer zijn te programmeren.

Mitchel:
De Edison sneller gebruikers klaar dan de Arduino, bij de Arduino moet je zelf nog elementen er aan koppelen.


Levin:
De Edison heeft al een eigen stroomvoorziening door middel van een batterij, de Arduino heeft standaard alleen een vaste stroomvoorziening (met een kabel), dit kun je zelf nog uitbreiden.


Inge:
Overeenkomst is dat ze beide sensoren hebben.
Verschil is dat de Edison heeft een beperkt aantal sensoren, bij de Arduino kun je deze toevoegen.



* Als team: In welke situatie kies je voor een Q Edison, in welke voor een Arduino-gebaseerde oplossing?
<br><br>
We zouden kiezen voor de Edison wanneer het gaat om het testen van een simpele opdracht, waarbij gebruik wordt gemaakt van dingen die de Edison al kan (Zoals rijden/volgen).
We zouden kiezen voor de Arduino wanneer we meer complexe dingen willen testen en de mogelijkheid willen hebben tot het uitbreiden van de de test onderdelen.


**Definition of Done**
* code voor het knipperen van de LED in de Arduino, met commentaar
* individueel: een korte beschouwing van wanneer jij voor een Arduino zou kiezen en waarom

## Arduino: can you feel me?
* kijk op deze pagina: http://playground.arduino.cc/Main/InterfacingWithHardware
* kijk op deze pagina: https://www.sparkfun.com/categories/23?sort_by=popular&per_page=250
* kies per persoon vijf concrete sensoren om te verkennen. Beschrijf wat ze kunnen en wat je ermee zou kunnen voor jouw concept.

[Wendy](https://github.com/WendyBakker/ubipsych/wiki/Week-2----Prototypen-Arduino:-can-you-feel-me%3F-%2313)
* Temperatuur meter, dit kan gebruikt worden om de temperatuur in de ruimte waar iemand slaapt te meten.
* Vinger afdruk scanner, dit kan gebruikt worden om de toegang tot bepaalde personen te beperken.
* Geluid detector, dit kan gebruikt worden om te ontdekken wanneer iemand slaapt, als er geen geluid is.
* Bewegingssensor, dit kan gebruikt worden om te ontdekken wanneer of hoe diep iemand slaapt, aan de hand van beweging.
* Lichtsensor, dit kan gebruikt worden om in te spelen op het verschil tussen dag en nacht.

Mitchel

Levin

Inge

* kies als team een set sensoren om te kopen
<br><br>
**Definition of done**
individueel: per sensor:<br>


* typenummer en fabrikant
* prijs
* soort sensor
* moeilijkheidsgraad in één, twee of drie sterren
* grenswaarden en nauwkeurigheid
* mogelijkheden binnen het concept