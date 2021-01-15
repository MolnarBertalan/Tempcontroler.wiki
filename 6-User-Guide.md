# Útmutató

Jelen oldal a prototípus használatához ad útbaigazítást.

## NodeMCU szerver indítása
Az szerver indításához elegendő csatlakoztatni a mikrokontrollert az áramköri laphoz, majd a prototípust áram alá helyezni 12V feszültséget generáló egyenáramú táppal. 

Induláskor a mikrokontroller beépített lede 20 másodpercig világít. Ezzel jelezve a megfelelő indulást. Amíg a led világít lehetőségünk van Station vagy Access Point módok közül választani. Ehhez rendelkeznünk kell egy soros porton történő kommunikációra képes programra, és csatlakoztatnunk kell a prototípust a PC-nkhez mikroUSB kábel segítségével. 

A soros porton a következő üzenet jelenik meg: "Wifi mode? 0:AP 1:STA" 0 bevitele az Acces Point működést, míg 1 a Station működést váltja ki. 
* Station: A mikrokontroller saját Wifi hálózatot hoz létre, amire csatlakozhatunk a PC-nkkel.
* AP: A mikrokontroller az előre definiált WiFi hálózatra próbál meg csatlakozni. Ennek megbízható működéséhez érdemes a forráskódban megadnunk a hálózatunk nevét és jelszavát, majd feltölteni az módosított programot.

Ezt követően a soros porton információt kapunk a mikrokontroller IP címéről aminek segítségevel csatlakoztathatjuk majd a klienst. Amennyiben nincs módunk a soros port figyelésére a **prototípus alapértelmezetten Station módban indul. Ekkor a hálózat neve "NodeMCU", jelszó nincs, az alapértelmezett IP cím pedig: 192.168.4.1**

## Kliens indítása
Töltsük le a [TempControlerClient.py](https://github.com/MolnarBertalan/Tempcontroler/blob/main/TempControlerClient.py) fájlt.

Amennyiben szeretnénk Email üzenetet kapni a mérés adataival, a fájlt szövegszerkesztőben megnyitva adjuk meg az email címünket, valamint egy Gmail címet és jelszót. Ezen a küldő fiókon a [külső alkalmazások hozzáférése](https://myaccount.google.com/lesssecureapps) engedélyezve kell, hogy legyen.

Indítsuk el a parancssort, majd másoljuk be a .py fájl elérési útvonalát pl: _E:\SZE\Mikroelek\TempControlerClient.py_ majd futtassuk a parancsot. Az alábbi ablaknak kell megjelennie:

![GUI](https://user-images.githubusercontent.com/77465523/104769104-0ca41b80-576f-11eb-9f59-7ddfd459e9d1.JPG)

Csatlakozzunk a PC-nkel a megfelelő WiFi hálózatra. (alapértelmezett: NodeMCU)
A felső mezőkbe a mikrokontroller IP címét beírva (Port ajánlott 80) majd aConnect gombra nyomva csatlakozhatunk a vezérlőhöz.
Ekkor megjelennek a vezérlő beállított paraméteri. 

## Paraméterek megadása, lekérdezése
A paramétereket bármikor átállíthatunk, ha beírjuk a mezőbe a kívánt értéket, és megnyomjuk a mellette található "Set" gombot. A paraméterk egyszerre történő beállítása is lehetséges a "Set All" gombbal. 

A "Get All" gombbal lekérdezhetjük a pillanatnyi paramétereket. 
Az "off" "manual" "auto" rádiógombokkal válthatunk kikapcsolt/manuális/automatikus vezérlés között.

Lehetőségünk van egyéni parancs küldésére is az alsó mező, és a Send gomb segítségével. Az üzenet első karaktere a végrehajtandó utasítást jelöli. A második karakter egy elválasztó, és a harmadik karkatertől kezdődően egy lebegőpontos számot adhatunk meg. 

Az elfogadható utasításjelölők: 

|Előtag|utasítás|
| --- | --- |
| 'M' | Az üzemmód beállítása 0->kikapcsolt 1->manuális 2->automatikus |
| 'm' |Az üzemmód lekérdezése|
|'P'| P tag beállítása|
|'p'| P tag lekérdezése|
|'I'| I tag beállítása|
|'i'| I tag lekérdezése|
|'D'| D tag beállítása|
|'d'| D tag lekérdezése|
|'O'| Kimenet beállítása|
|'o'| Kimenet lekérdezése|
|'S'| Alapjel beállítása|
|'s'| Alapjel lekérdezése|
|'n'| Idő lekérdezése [s]|
|'t'| Hőmérséklet lekérdezése|

## Adatok fogadása

Manuális és automatikus üzemmódban a mikrokontroller másodpercenként elküldi a mért adatokat. Ezek megjelennek a jobb oldali grafikonon. A garfikon feletti sorban, valamint kiíródnak egy Excel táblázatba.

## Kilépés
A folyamat végeztével az Exit gombra kattintva kiléphetünk. **Ez nem állítja le a vezérlő működését, ezért kilépés előtt célszerő kikapcsolt állapotba állítani (ha már nincs szükségünk a vezérlésre).**

Kilépéskor Az excel táblázat elmentésre kerül egy időbélyeggel ellátott fájlnévvel.
Ez a fájl a korábban megadott Email címre kerül elküldésre, amennyiben az sikeres. A fájlt a .py fájllal azonos mappában találjuk meg.

A vezérlő kikapcsolásához elegendő azt áramtalanítani.

