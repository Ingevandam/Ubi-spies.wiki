#Prototypen dinsdag 16 februari
## Arduino vs. Q Edison (voldoende)
### Laat de LED knipperen op de Q Edison én op de ingebouwde LED op een Arduino.
* laat bij beiden de LED snel knipperen
code Arduino:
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
code Arduino:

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

Wendy: 
* Temperature Sensor - TMP36 
SEN-10988 ROHS
Prijs: $1.50
Temperatuur sensor
Moeilijkheid: ★
Temperatuur verschillen meten in verschillende situaties.
Gegevens:
- Voltage Input: 2.7 V to 5.5 VDC
- 10 mV/°C scale factor
- ±2°C accuracy over temperature
- ±0.5°C linearity
- Operating Range: −40°C to +125°C

* Fingerprint Scanner - 5V TTL (GT-511C1R)
SEN-13007
Prijs: $31.95
Vinger afdruk scanner
Moeilijkheid: ★★
Je kunt vinger afdrukken opslaan en bijvoorbeeld een signaaluitzetten wanneer jou vinger afdruk wordt gescand.
Gegevens:
High-Speed, High-Accuracy Fingerprint Identification using the SmackFinger 3.0 Algorithm
- Download Fingerprint Images from the Device
- Read and Write Fingerprint Templates and Databases
- Simple UART protocol (Default 9600 baud)
- Capable of 1:1 Verification and 1:N Identification
- 360° Fingerprint Recognition

* Sound Detector SEN-12642 ROHS
Prijs: $10.95
Geluidssensor
Moeilijkheid: ★★
Wanneer er geluid gedetecteerd wordt, bijvoorbeeld klappen kan er een signaal gestuurd worden.

* PIR Motion Sensor (JST)SEN-13285 ROHS
Prijs: $9.95
Bewegingssensor
Moeilijkheid: ★★
Als er een beweging is of juist een bepaalde tijd geen beweging, dan kun je hier op inspelen door een signaal te sturen.
Werkt met 5 tot 12V

* Mini Photocell SEN-09088 ROHS
Prijs: $9.95
Licht sensor
Moeilijkheid: ***
Meet hoeveel licht er is, wanneer er bijvoorbeeld geen licht is kun je een signaal laten uit sturen.
Light resistance : ~1k Ohm
Dark resistance : ~10k Ohm
Max voltage : 150V
Max power: 100mW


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