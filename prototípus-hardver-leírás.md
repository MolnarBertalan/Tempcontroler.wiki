# Mikrokontroller
A vezérlési feladat elvégzéséhez NodeMCU v2 nevű programozható mikrokontrollert választottam. Segítségével a munka során egy laboratóriumban használható kisméretű vezérlőrendszert alakítok ki. Ehhez egy ellenálláshőmérőn eső feszültség mérését, illetve egy MOSFET tranzisztor ki-be kapcsolását végzi a mikrovezérlő. 

A NodeMCU mikrokontroller különlegessége, hogy alapja egy ESP8266 chip, ami egy beépített WiFi modult tartalmaz, így képes a fent említett funkciók mellett vezeték nélküli TCP/IP kommunikációra is. Tehát a mikrovezérlőnek WiFi hálózaton keresztül, távolról is utasításokat adhatunk. Továbbá összekapcsolhatjuk más eszközökkel, így ezek akár az együttműködésre is képessé tehetőek. Egy ilyen chip által vezérelt eszköz az ipar 4.0 elveinek megfelelő rendszer része is lehet.

# Hőmérő alrendszer
A fent leírt folyamatok során a szigorú követelmények miatt elengedhetetlen a hőmérséklet nyomon követése. Erre a célra leggyakrabban PT100 vagy PT1000 típusú ellenálláshőmérőt alkalmaznak. A munka során kisebb áramigény, és így kisebb hőfejlődés miatt PT1000 mellett döntöttem. 

## Ellenállás hőmérő
A használt PT1000 gyakorlatilag egy vékony platina lemez, aminek ellenállása erősen változik a hőmérséklettel. A nevét anyagáról, illetve arról a tulajdonságáról kapta, hogy 0°C-on 1000Ω az ellenállása. Ahogy a lenti értékeken is látható 1°C változás közel 3,8Ω ellenállás növekedést okoz.

| T [°C] | 0   | 10  | 20  | 30  | 40  | 50  | 60  | 70  | 80  | 90  |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|R [Ω]|	1000|	1039|	1078|	1117|	1155|	1194|	1232|	1271|	1309|	1347|

| T [°C] | 100 | 110  | 120  | 130  | 140  | 150  | 160  | 170  | 180  | 190  |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|R [Ω]	|1385	|1423	|1461	|1498	|1536	|1573	|1610	|1648	|1685	|1722|

| T [°C] | 200   | 210  | 220  | 230  | 240  | 250  | 260  | 270  | 280  | 290  |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|R [Ω]	|1759	|1795	|1832	|1868	|1905	|1941	|1977	|2013	|2049	|2085|

Illesztett függyvény: **R=3,7762℃/ΩxT+1000Ω**

Ha a PT1000 elé, egy előtétellenállást teszünk, akkor a hőmérséklet függvényében PT1000-n eső feszültség is változni fog. Ezt a feszültséget átalakítások után NodeMCU A0 lábára vezetve mérhetjük. Az ellenállások és a rendszerre adott teljes feszültség ismeretében a mért érték megfelelő számításokkal visszavezethető hőmérséklet értékekre.

PT1000 használati útmutatója alapján a mérési áram erősségét javasolt 0,1-0,5mA között tartani. Ugyan a melegedési hatás tovább csökkenthető ha a hőmérőt egy ki-be kapcsolható feszültségforrásra kötjük és csak a mérés idejében juttatunk rá áramot, a mérési eredmények stabilitása érdekében azonban állandó 5V feszültségforráshoz kötöttem a hőmérő rendszert.

5V hatására a hőmérőre önmagában 5mA áramerősség jutna, amely az elfogadható érték több mint 10 szerese. A platina lemez ezért erőteljesen melegedne, illetve rövid időn belül tönkre is menne. Ennek elkerülése érdekében 33kΩ-os előtétellenállás választottam. Így a hőmérőre közelítően 0,14-0,15mA jut. Tapasztalatok alapján túl alacsony <0,1mA áramerősség esetén a hőmérőn egyáltalán nem folyik át áram, így mérni sem lehet vele. 33kΩ-os ellenállással azt is biztosítjuk, hogy az áramerősség nagyobb hőfokokon se essen 0,1mA alá.

A számítások alapján, ilyen konstrukció mellett a hőmérőn eső feszültségváltozás: **ΔU=0,556 mV/℃**

## Műveleti erősítő
Sajnos ez a változás jóval kisebb, mint a NodeMCU mérési felbontása (10bit). 
A maximális mérhető feszültség 3,3V, ehhez a 10 bit felbontás alapján 1024 mért egység tartozik.: **3300mV/1024=3,223mV**

Ilyen formában a mérési pontosság csupán **3,223mV/(0,556 mV/℃)≈5,8℃**. Ez a jelenlegi célra közel sem elegendő. A mérés pontosságának növeléséhez el kell érni, hogy ΔU nagyobb értéket vegyen fel. Ehhez növelni kell a hőmérőn eső feszültséget, amit differenciáló erősítővel tettem meg.

Az ellenállásokat úgy választottam meg, hogy a 0pont 0°C-hoz essen. A kapható ellenállásokat figyelembe véve 22szeres erősítést választottam, így az 1024 egység 290°C-hoz tartozik. 22szeres erősítést sokféleképpen létre lehet hozni, források és próbálkozások alapján végül **220kΩ és 10kΩ** ellenálláspár mellett döntöttem.
A korábbiak alapján az előtétellenállás **33kΩ**, a referencia ellenállás pedig azonos a PT1000 0°C on vett ellenállásával, azaz **1000Ω**. Az erősítő kimeneti feszültségét az A0 lábra juttatva mérhetjük azt.

![hőmérő áramköri rajza](https://user-images.githubusercontent.com/77465523/104730750-e5335b80-573a-11eb-9943-c02d6bb44ab4.png)

Ezen konstrukció mellett a hőmérséklet-mért feszültségegység függvény a következőképp alakul: **T=9003,76E/(33129.4-E)℃**

# Pumpa vezérlése
A reagensek adagolására egy perisztaltikus pumpát választottam, ez tulajdonképpen egy speciális fejjel ellátott DC motor. Ennek előnye, hogy könnyen tisztítható, valamint agresszívebb vegyszerek adagolására is alkalmas. Az adagolandó anyag egy szilikon csőben halad, ami dugulás, esetleges szivárgás esetén könnyen és olcsón cserélhető.

Az elektromotor sebességét ún. PWM (pulse width modulation) módszerrel szabályozhatjuk. Ennek lényege, hogy a motorra jutó feszültséget „ki-be” kapcsolgatjuk adott frekvencián

Az elvégzett kísérletek alapján a vezérlési frekvencia erőteljesen befolyásolja a mérési eredmények szórását, és mivel ez a feladat szempontjából ez kritikus tényező, végül 1000Hz-re állítottam a PWM jel frekvenciáját.

Persze a motor induktivitása miatt az áram folyásában bekövetkező változások nem pillanatszerűek. Ezért gondoskodnunk kell arról, hogy az áram kikapcsolt állapotban is ideiglenesen folyhasson tovább. Ezt egy ún. „flyback” diódával oldhatjuk meg. Ez a motorral párhuzamosan van kapcsolva és az áram ellentétes irányú folyását teszi lehetővé. Bekapcsolásnál a töltéshordozók gyorsabb elindulását pedig egy kondenzátor [470mikroF] teszi lehetővé.

A választott elektromotor 12V DC feszültséget, valamint 200-300mA áramerősséget igényel a működéshez. Az eddigiek alapján NodeMCU kimenetként csak 3,3V feszültséget képes létrehozni, illetve a lábain folyó áramerősség is igencsak korlátozott. Ezért a motort közvetlenül a külső adapterről látom el árammal. Az áramkörbe pedig egy N-típusú MOSFET-et építek be. Ezt a NodeMCU lábairól érkező 3,3V-os PWM jel kapcsolja, és így a 12V-os áramkört is az adott jel szerint szakítja meg.
![Elektromotor vezérlése](https://user-images.githubusercontent.com/77465523/104732836-13ff0100-573e-11eb-9274-97a4722337a2.png)

A tapasztalatok alapján az adagoló pumpa minimum ~26%-os Duty cycle esetén indul el megbízhatóan, így a vezérlő algoritmus ezt az értéket rendeli a 0%-os parancshoz. Ennek megfelelően a továbbiakban említett értékek 26-100% közötti tartományra vonatkoznak, tehát például 1% adagolási sebesség 26,1%-os Duty cycle-nak felel meg.

# Áramellátás
A korábbiak alapján, a jelenlegi motortípus alkalmazása esetén, az áramkörünk 12V, 5V, 3,3V feszültségű részekből áll. Szerencsére a NodeMCU GPIO lábaira 3,3V feszültség adható, így nekünk csak 12V és 5V szinteket kell megteremteni. A korábbihoz egyszerűen egy 12V-on 1,5A leadására képes adaptert választottam. Ez látja majd el a motort közvetlenül, valamint az alacsonyabb feszültségű áramköröket egy regulátoron keresztül.
 
Még biztosítani kell a műveleti erősítő, a hőmérő, illetve mikrovezérlő működéséhez szükséges tápfeszültséget. A mikrovezérlő beépített regulátora 5-9V közötti tápfeszültséget tud kezelni, tehát a minimum 5V-os feszültség szükséges. Ez bőven elegendő az erősítőnek is, így célszerű ekkora feszültséget előállítani. A fentiek alapján a mérési eredmények stabilitása érdekében a hőmérő részáramkört szintén közvetlenül 5V feszültségforrásra kötöttem.

Ezt egy külön lineáris regulátor beépítésével oldottam meg, amely az adapterből érkező 12V-DC áramot 5V-DC-vé alakítja. Zajszűrés miatt, mind a 12V-os, mind az 5V-os oldalon egy-egy kondenzátor [4,7mikroF,100nF] is helyet kapott. A regulátor által létrehozott kimeneti 5V pedig a mikrovezérlő VIN, az erősítő VCC lábaihoz, valamint a hőmérő részáramkörhöz van csatlakoztatva tápfeszültségként.

Persze a felesleges teljesítmény nagy része így a regulátoron távozik hőként, és túlmelegedés esetén ez leállhat. Ekkor kikapcsol a mikrovezérlő ami szabályzás során veszélyes lehet. A regulátorra ezért egy bordás hűtőt szereltem, ami segít elvezetni a fejlődő hőt. Működés közben még így is melegebb, ezért a többi alkatrésztől távolabb helyeztem el.

# Végleges áramkör
A végleges áramkört egy NYÁK lapra forrasztottam. Az alkatrészek elhelyezésekor törekedtem a minimális helyigényre, valamint az átláthatóságra. A drágább alkatrészek megfelelő csatlakozókon és aljzatokon keresztül kapcsolhatók a rendszerhez, így ezek más áramkörökben is felhasználhatóak később.  A mikrovezérlő elhelyezése során helyet hagytam a microUSB csatlakozója előtt, így egy új kód feltöltéséhez nem kell kivenni azt a vezérlőrendszerből. 

A flyback diódát kompatibilitási okok miatt a motor csatlakozóihoz forrasztottam, ezért a pumpa csatlakoztatása során figyelni kell a megfelelő polaritásra, ezt segítendő a pumpához vezető kábelek színkódoltak, a megfelelő polaritást a csatlakozón jelöltem, illetve a vele egy sorban elhelyezett kondenzátor jeleiből is felismerhetjük.
![teljes áramköri rajz](https://user-images.githubusercontent.com/77465523/104734237-3a25a080-5740-11eb-9194-5ee57cdd44d3.jpg)
![](https://user-images.githubusercontent.com/77465523/104734365-6d682f80-5740-11eb-9247-b7b3ab89b59a.jpg)
![](https://user-images.githubusercontent.com/77465523/104734366-6e00c600-5740-11eb-945e-c89847b5aef3.jpg)
![](https://user-images.githubusercontent.com/77465523/104734368-6e995c80-5740-11eb-8b0b-6d3a2ea204b4.jpg)
