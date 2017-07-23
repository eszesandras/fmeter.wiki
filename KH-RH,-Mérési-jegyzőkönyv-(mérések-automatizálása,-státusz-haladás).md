## Ezen a wiki oldalon megtalálhatók az aktuális mérések aktuális státuszai.

A specifikációban meg nem fogalmazott általános megjegyzések:
```diff
+ minimum 5 felhasználó kliensi kapcsolatát kell egy időben biztosítani
- Időbar-ban jelezni, hogy hol tart a sávfoglaltsági mérés
- A mérésnél deklarált értékeket a scheduling view-ban valamennyit meg kell jelenítenünk
- Adatbáziból kitörölhetőnek kell lennie a scheduloknak.
- futó mérés felfüggesztése. 
- méréseknek elnevezhetőnek kell lennie 50 kar max
- a schedulingnál előfordul 20-30 sec várakozási (idő időintervallumtól függően több is lehet)
- a schedulingnál egy időpontra lehet több mérést beütemezni, és sorrenbe teszi és abc sorrend szerint hajtja végre (István mondta)
```

A specifikációban meg fogalmazott általános megjegyzések:

```diff
- az összes szolgáltatásnak a guitól függetlenül a háttérben kell futniuk.
- valamennyi mérésnél képesnek kell tudnunk tűrés értékeket definiálni, ezekhez pedig riasztásokat rendelni.
- A diagrammok gridelve legyenek
? Minden méréstípust deklarálni kell tudnunk, ehhez egy legördülő fület kell tennünk
- A schedulingnál lehet egyszeri illetve periódikus schedulingba is
- A schedulingnak a mérés deklarálásához használt ablakkal közös ablakban kell megnyílnia, ha végrehajtódott a mérés jelezni kell az elkészültét.
- A schedulindban a kezdeti dátum illetve ez egyéb periodicitás, valamint intervallumnak közös ablakban kell lennie.
```

### Sávfoglaltsági mérés NARDA 3000 RX típusú műszerrel

A mérés a faházban törénik, ez a műszer a későbbiekben a HP 8591E spektrumanalizátor jelenlegi funkcióját fogja kiváltani.
A mérőműszer Etherneten keresztül vezérelhető.

#### A mérés során beálltható paraméterek

##### Input paraméterek

```diff
- Ref level: beállítható, default érték: 107 dBuV
+ AVG időre vagy NO-ra átlagoljon: 4-256-ig megadható paraméter
+ VBW: OFF vagy a műszer által felkínált valamennyi érték (0.2MHz..2MHz függ az alkalmazott RBW-től)
+ RBW: a műszer által felkínált valamennyi érték (1MHz..20 MHz 1,2,3,5,10 lépések szerint)
+ No of value: spektrumonkénti minta szám alapértelmezett értéke 6001, egyébként a műszer által felkínált valamennyi érték (21...632891 pontig)(detektor módban csak 21715)
+ Start frekvencia: min=10 kHz, maximum=30 MHz, a műszer által felkínált 1 Hz raszterben megadható érték.
+ Stop frekvencia:  min=10 kHz, maximum=30 MHz, a műszer által felkínált 1 Hz raszterben megadható érték.
+ Statisztikai funkciók: a műszer által felkínált valamennyi statisztikai funkció választásának a lehetősége (ACT, AVG, MAX, MAX_AVG, MIN, MIN_AVG, ALL)
+ Detektor:RMS átlagolási mód
+ Mérés időtartama: másodpercben megadott tetszőleges adat (ez az idő a start és stop triggerelések között értendő) ez a cheduling ablakban állítható
+ Mintavételi periódus: másodpercben megadott a **Mérés időtartama**-nál mindenféleképpen kisebb tetszőleges érték ez a scheduling ablakban állítható
+ K-faktor értéke: Egy dB/m dimenziójú adat, ami a rendszer kalibrálásából fakad, és amely mindenfajta térerősségmérésre érvényes. Azaz a dBµV-ban mért szintértékekhez hozzá kell adni. U[dBuV]=P[dBm]+107[dB/uV],
E[dBuV/m]=U[dBuV]+K
+ Antennatípus:	Szintén fix bemeneti adat, amely a reprezentációban megjelenik.
+ Földrajzi helységnév:	Input adat, TARNOK.
- Földrajzi szélesség:	Input adat: 47.380 , ezeket egy gps vevőből kell kivenni
- Földrajzi hosszúság:	Input adat: 18.877 
- Módosítás: a mérés során a műszerből jövő adatokat a sweep time-nak megfelelő sűrűséggel kell megjeleníteni, de menteni csak a megadott period időközönként kell tudni(az eredeti specifikáció nem tartalmazza) ennek a fizikai lehetőségét megvizsgálásra kerül, a paralell lekérdezést ki kell zárni. 
```
```diff
##### Output paraméterek:

+ A kimeneti spketrumot egy spektrumképen vagy valósidejű vízesésdigrammal jeleníti meg a rendszer.
+ A kimeneti spektrumképnek markerezhetőnek kell lennie.
```
##### Mérési metódus megjegyzés:
```diff
- A már végrehajtott mérési programokat adataikkal együtt törölni kell tudni. Új méréseket lehetőleg egy adott formátumú file-ból beolvasva tudni kell bővíteni. 
+ A méréseket előre definiált ütemezés szerint hajtja végre a rendszer.
+ A mérés triggerelt start illetve stop mérési pontokkal rendelkezik.
+ A rendszer manuális méréseket is végre tud hajtani. 
- A mérésekhez prioritás rendelhető 5 szinten (1:alacsony-5:magas).
- A sweeptime-ot aformon meg kell tudnunk jeleníteni 
```
### Sávfoglaltsági mérés HP 8591 E típusú spektrumanalizátorral

A műszer GPIB interfészen keresztül lehet vezérelhető, amit a központi hálózattal egy ethernet-GPIB átalakítón keresztül lehet elérni.

#### A mérés során beállítható paraméterek

##### Input paraméterek
```diff
- Ref level: mindig a (képernyő teteje-kfact) , illetve fixen beállítható [dBuV] érték!
+ RBW: a műszer által fölkínált valamennyi érték (1 kHz, 3 kHz, 10 kHz, 30 kHz, 100 kHz, 300 kHz, 1 MHz, 3 MHz)
- VBW/RBW arány: 0.1..10 között állítható, alapértelmezett 3.
+ Start frekvencia: min=10 kHz, maximum=30 MHz 
+ Stop frekvencia:  min=10 kHz, maximum=30 MHz 
+ Detektor: SAMPLE, PEAK
- Sweeptime: visszatérő érték kiadódik a SPAN és az RBW (egy mérési periódusnak nagyobbnak kell lennie egy sweeptime-nál
+ Mérés időtartama: másodpercben megadott tetszőleges adat (ez az idő a start és stop triggerelések között értendő) schedulinghoz tartozik
+ Mintavételi periódus: másodpercben megadott a **Mérés időtartama**-nál mindenféleképpen kisebb tetszőleges érték, schedulinghoz tartozik. 
+ K-faktor értéke:	Egy dB/m dimenziójú adat, ami a rendszer kalibrálásából fakad, és amely mindenfajta térerősségmérésre érvényes. Azaz a dBµV-ban mért szintértékekhez hozzá kell adni. U[dBuV]=P[dBm]+107[dB/uV],
E[dBuV/m]=U[dBuV]+K
+ Antennatípus:	választató input adat, amely a reprezentációban megjelenik.
+ Földrajzi helységnév:	Input adat, TARNOK.
- Földrajzi szélesség:	Input adat: 47.380
- Földrajzi hosszúság:	Input adat: 18.877 
```
##### Output paraméterek
```diff
+ A kimeneti speketrum egy spektrumkép
- valósidejű vízesésdigramm
+ A kimeneti spektrumképnek markerezhetőnek kell lennie.
- teszt mérésnek rendelkeznie kell, visszaadja a sweeptim-ot és megjelenít egy spektrumképet, amit nem ír bele a db-be(specifikáció nem tartalmazza)
- referencia szintek dBuV (műszernek RefLevel[dBuV]-107 t küldjük ki)
- 100 dB a dinamika tartomány,( a megjelenítés teteje a RefLevel , a képernyő alja RefLevel-100)
- a GUI 1/4-t teheti ki a konfig felület, 
- ha a sweeptime nagyobb mint a beállított periódus lekérdezési idő, akkor a próba mérés eredményeképpen jelölje pirossal.
+ dBuV-os megjelenítési lehetőség, (a mérést ott is dBuV/m-ben kell tudni tárolni, de a diagramon figyelmen kívűl hagyjuk a Kfactort)(a specifikáció nem tartalmazza).
```


##### Mérési metódus megjegyzés:
```diff
+ A méréseket előre definiált ütemezés szerint hajtja végre a rendszer.
+ A mérés triggerelt start illetve stop mérési pontokkal rendelkezik.
+ A rendszer manuális méréseket is végre tud hajtani. 
- A mérésekhez prioritás rendelhető 5 szinten (1:alacsony-5:magas).
+ A sweeptime csak egy visszaérkező érték, nem tudjuk megadni.
```
### Térerősség mérés HP 8591 E típusú spektrumanalizátorral

A műszer ennél a mérésnél idő tartományban mér (Zero span), azaz egy adott RBW sávszélességű vevőt kapunk és szint-idő mérést végzünk.

#### A mérés során beállítható paraméterek

##### Input paraméterek

```diff
+ vételi frekvencia: 10 kHz és 30 MHz között szabadon választható érték a műszer által megengedett frekvenciák. 
+ span: Zero span
+ RBW: valamennyi lehetőséget felkínálja a program (1 , 3, 10, 30 kHz)
+ VBW/RBW arány: 1..10 között változtatható, alapértelmezett 3. vagy Auto
+ Sweep time: visszatérő érték a span-ből és az RBW-ből adódik
- a sweeptime-ot ki kell tudnunk jelezni
+ Detektor: Sample, Pozitív csúcs (PPeak)
+ Mérés időtartama: A műszer start és stop triggeljelének közti időtartama (a **Sweep time**-nál mindenképp nagyobb érték, ezt a mérés előtt meg kell vizsgálni!)
+ K-factor (antenna factor): keskenysávon konstans adat, hozzárendelhetőnek kell lennie egy antennához.U[dBuV]=P[dBm]+107[dB/uV],E[dBuV/m]=U[dBuV]+K
```
##### Kimeneti paraméterek:
```diff
+ Mért legnagyobb térerősség szint (ezt a 401 képpontból kell kiválasztani).
+ Adott térerősséget időpont-térerősség diagramon kell tudnunk megjeleníteni.
+ A mérés befejeztével statisztikai adatokat kell kiszámítani: MEDIAN, MAXMUM, MINIMUM, RANGE(ezeket a statisztikai értékeket a diagram képpontjaiból tudjuk kiszámítani) 
+ A már elmúlt mérések dátum-idő szerint kiválasztva az online-al megegyező módú megjelenítése.
- Adott mérés kiválasztott paraméterére (pl: AVG) adott időtartamra idődiagramot kell tudni megjeleníteni, kimenteni.
```

##### Mérési metódus megjegyzés:
```diff
+ A kiválasztott időintervallumba eső adatsorok mentése csv file-ba rögzítve a mérés dátumát, idejét, adatsorát, statisztikai értékeit.
+ Figyelem: Az azonos műszerrel történő időzített, vagy manuális mérések esetén vizsgálni kell, hogy az adott műszer foglalt-e már. Ha igen, akkor üzenettel kell jelezni az időbeni átfedést, és az új mérési igényt vissza kell utasítani. A foglaltság után végrehajtható.
- teszt mérést mérés előtt végre kell hajtani, meg kell vizsgálni a minimum sweeptime-ot
+ a diagramot és az adatokat el kell tudni tárolni ki kell tudni listázni ezeket a térerősségméréseket
```

### Térerősség mérés Rohde & Schwarz ESMB típusú műszerrel.

A mérés fő célja, hogy hiteles térerősséget mérjünk vagy egy értéket (a mérés ideje és időtartama megegyezik), vagy a térerősség időbeli lefolyását vizsgáljuk, ilyenkor mérés idő kisebb mint a mérés időtartama. Ilyenkor az időbeli lefolyás statisztikai értékei hordozzák az információt.

#### A mérés során beállítható paraméterek

##### Input paraméterek
```diff
+ vételi frekvencia: 10 kHz és 30 MHz között szabadon válsztható érték (1 Hz lépésközzel)
+ sávszélesség: a műszer által fölkínált értékek (0.15, 1.5, 2.5, 3.0, 4.0, 6.0, 8.0, 9.0 kHz)
+ K faktor: keskenysávon konstans adat, hozzárendelhetőnek kell lennie egy antennához.U[dBuV]=P[dBm]+107[dB/uV],
E[dBuV/m]=U[dBuV]+K
+ Bemeneti osztó: Low Noise, Normal, Low Distortion
+ Mérési idő: az az időtartam, amíg a mérés történik. Default érték 0.2 sec.(műszeren beállítható érték) 
+ Teljes mérés időtartama: A mérés időtartama/ mérési idő megadja a mért minták számát. Időtartam maximum: 900 sec.
+ Detektor mód:	PEAK, AVG, FAST, RMS
+ Demodulációs mód: AM, CW, USB, LSB, ISB
```
##### Kimeneti paraméterek
```diff
+ Adott térerősséget idő-térerősség diagramon jeleníti meg a rendszer.
+ A mérés befejeztével statisztikai adatokat kell kiszámítani: MEDIAN, AVG, MAXMUM, MINIMUM, RANGE(ezeket a statisztikai értékeket a diagram képpontjaiból számítja a rendszer) Adott mérés kiválasztott paraméterére (pl: AVG) adott időtartamra idődiagramot kell tudni megjeleníteni, kimenteni. 
+ A historikus mérések időbélyeg szerint kiválasztva az online-al megegyező módú megjelenítése.
```
##### Mérési metódus megjegyzés
```diff
- A kiválasztott időintervallumba eső adatsorokat a rendszer CSV állományba menti, rögzítve a mérés dátumát, idejét, adatsorát, statisztikai értékeit.
+ Figyelem: Az azonos műszerrel történő időzített, vagy manuális mérések esetén vizsgálni kell, hogy az adott műszer foglalt-e már. Ha igen, akkor a rendszer az operátornak jelzi az átfedést.
+ mérési holtidőt kell hagynunk (ESMB-nél jellemző)
+ statisztikai adatok idő alapú megjelenítése
```

### R & S ESMB mérővevővel és ADVANTEST R9211 típusú FFT spektrumanalizátorral történő térerősség mérés



Az ESMB mérővevő a KHRH számítógép alhálózatára közvetlenül csatlakozik a 10.0.1.6-os címen, az Advantest R9211C típusú FFT analizátor a GPIB átalakítóra csatlakozik a 8-as GPIB címen. A mérés nem hajtható végre egyidejűleg a **Térerősség mérés Rohde & Schwarz ESMB típusú műszerrel** méréssel. A vevő 10.7 MHz-es KF-je 75 kHz-re van lekeverve, az FFT analizátor a 75 kHz-en végez 800 pontos ZOOM-FFT-t. A mérés alkalmas azonos csatornán üzemelő műsorszóró adók térerősségmérésére. A végeredmény egy térerősséghelyes spektrumkép.

Frekvencia kalibrálás: Az ESMB vevő GPS jelről van megtáplálva, de az FFT analizátornak nincs 10 MHz-es referencia bemenete, ezért definiált időben a német DCF-77 hívójelű adóra kell elvégezni egy spektrumfelvételt, referencia frekvenciamérést, és ami frekvenciahibát itt a rendszer kimér, azt minden spektrum felvételénél, megjelenítésénél figyelembe veszi korrekciós tényezőként, ezzel az eltolással jeleníti meg a spektrumot. Egy kalibrálás által indikált hibát a következő sikeres kalibrálásig veszi figyelembe a szoftver. Mivel a hiba a 75kHz mérésénél keletkezik, ezért a kalibrálás során kiszámolt hibával korrigálni kell a mérési eredményeket. Mivel a Hanning függvénnyel mért spektrumból a frekvencia számítható, ezt kell korrigálni a kalibrálásnál kimért hibával (pl: +1.7E-7).

A mérés során kezelni kell az ESMB mérővevőt, és ezzel összhangban az FFT analizátort. A vevő RF bemenete és a 75kHz-en mért jelszint közötti konverziót konfigurálni kell tudni.
Hiba:  "Az összes szoftvercsatorna-cím használatának általában csak egy módja (protokoll/hálózat cím/port) engedélyezett!!"

A méréshez egyedi méréseket kell tudni definiálni (pl:SOLT_540), ezek külön-külön beállíthatóak és ütemezhetőek kell legyenek.

(Az Advantest R9211 típusú FFT analizátor 85dBuV bemeneti bemeneti szint fölött automatikusan bekapcsolja  a bemeneti csillapítóját, és lefelé 80dBuV-nál kapcsolja ki. A rendszer ahhoz, hogy tudja, be van-e kapcsolva a csillapító, csillapító státusz lekérdezést kell alkazmazzon.  Az ESMB és az FFT által mért szinteknek közel kell lenniük egymáshoz. Gyakorlatban ez azt jelenti majd, hogy két egyenlet fogja leírni az RF bemenet-FFT mérési eredménye közötti konverziót, és a megfelelőt kell alkalmazni.)


#### A mérés során beállítható paraméterek

##### Input paraméterek
```diff
+ ESMB vételi frekvencia: 10 kHz és 30 MHz között szabadon válsztható érték (1 Hz lépésközzel)
+ ESMB sávszélesség: a műszer által felkínál sávszélességek (mindig nagyobbnak kell lennie az FFT analizátor spanjénél)
+ ESMB Bemeneti osztó: Low Noise, Normal, Low Distortion
+ ESMB Mérési idő: Mérési idő: az az időtartam, amíg a mérés történik. Default érték 0.2 sec.(műszeren beállítható érték
+ ESMB Detektor mód:	PEAK, AVG, FAST, RMS
+ ESMB Demodulációs mód: AM, CW, USB, LSB, ISB
+ R9211C FFT SPAN: Mindig kisebb, mint az ESMB KF sávszélessége. 1Hz-10kHz között az 1, 2, 5 raszter szerint.
+ R9211C FFT ablakfüggvény:Default érték Hanning, ezen kívül a műszer által fölkínált (MINIMUM, FLATPASS, RECT)
+ R9211C átlagolási mód: Lineáris, MaxHold
+ R9211C FFT átlagolási idő: Másodpercben megadható, max 900sec.
+ R9211C FFT center frekvencia (zoom), mindig 75 kHz(a GUI-n nem kell, hogy megjelenjen)
+ Az átlagolást a vezérlőprogram végzi(a műszer nem megfelelő működése miatt, a specifikáció nem tartalmazza), a megjelenített adat a mérés folyamán folyamatosan frissül

+ ESMB, K faktor: keskenysávon konstans adat, hozzárendelhetőnek kell lennie egy antennához.U[dBuV]=P[dBm]+107[dB/uV],
E[dBuV/m]=U[dBuV]+K- Teljes mérés időtartama: A mérés időtartama/ mérési idő megadja a mért minták számát.
+ R9211 FFT, U[dBuV]=U[dBV]+120
+ Mérési időtartam: secundumban megadható érték megegyezik az AVG time értékével
+ Teljesítmény sávszélesség %:	Default érték 99% a teljes FFT sávszélességben mérhető jelteljesítményhez képest.
+ a mérési indítást közvetlen konfiguráció követi, az első adatkinyerés időpontjának nem kell megegyezni a mérés indításának időpontjával
+ Az ESMB-nél 10 MHz-es referencia jelet kell rákötni.
+ Az FFT korrekciónál deklarálni kell tudnunk egy referencia adót, amiről vesszük az etalon jelet, ezt periódikusan automatizálva kell végeznünk és a mérés végén el kell tárolni ezt a frekvencia korrekciós értéket
 ```

##### Kimeneti paraméterek:
```diff
+ a spektrumanalizátor által kiadott spektrum
- az FFT spektrumban markerezési lehetőséget biztosít a rendszer, mely markereket a rendszer időbélyegükkel tárol.
+ a kiválasztott teljesítmény sávszélességhez tartozó sávot a rendszer spektrumképen ábrázolja.
+ a mért eredményeket [dBuV/m]-ben ábrázolja a rendszer. U[dBuV]=P[dBm]+107[dB/uV],E[dBuV/m]=U[dBuV]+K az ESMB esetében
+ R9211-nél a kimeneti szint [dBV]-ban kerül megadásra a spektrumképet [dBuV]-ban kell kijelezni U[dBuV]=U[dBV]+120 
+ A mérés befejeztével statisztikai adatokat számít a rendszer: Medián, MAXMUM, MINIMUM, RANGE(ezeket a statisztikai értékeket az ESMB által mért térerősség pontokból tudjuk kiszámítani) 
+ spektrum teljesítménysávszélességében számított [dBm]
- a végeredményben megjelenített frekvenciapontokat az ESMB vevőfrekvencia alapján kell kiszámítania a programnak, ezzel gyakorlatilag korrigálva a keverés miatti frekvencia tolást. (fc a végső számításnál fesmb )
+ a szoftvernek az FFT spektrumból meg kell határoznia a beállított érték szerinti teljesítmény sávszélességet.
- az OBW mérés előtt markerekkel kell jelölnünk a kívánt OBW vizsgálati tartományt, a későbbiekben e két marker között kerül kiszámításra az OBW
- +/- 2bin-es (5 adatpontból álló interpolációt kell használni a keresett frekvencia pontos meghatározásához) ezt a markert a méréskezelőnek kell beállítani és ott kell interpolációval kiszámítani a lehetséges legnagyobb értéket
```
##### Mérési metódus megjegyzés:
```diff
- Internal server error hibát jelez, jelen állapotban egyetlen schedulált ESMB-FFT mérés sem fut le!!!
+ az ESMB mérővevőhöz a referencia jelet 10 MHz-es meinberg típusú referencia generátor szolgáltatja, ennek a generátornak az állapotát periodikusan lekérdezi a rendszer, mely állapotokat időbélyegükkel együtt tárolja, hiba esetén riasztást ad a rendszer.
+ A kiválasztott időintervallumba eső spektrum adatsorok mentése csv file-ba rögzítve a mérés dátumát, idejét, a markerekhez tartozó adatokkal együtt. Ugyancsak menteni kell a markerezett spektrumképeket csv és jpg fileokban
+ A mérés kikapcsolható kell legyen.
- A markerekhez tartozó remarkokat a csv file-nak tartalmaznia kell.
+ Az ESMB csillapítójának státuszát le kell kérdezni és a megfelelő korrekciót hozzá kell adni az FFT szintjéhez (státusz lekérdezés: "INPut:ATTenuation:STATe?" ha visszatérő érték 0 akkor nincs beiktatva csillapító, ha 1 akkor be van iktatva,), az ESMB a saját mért szintet kikorrigálja a korrekció csak a KF kimenetre vonatkozik! a csillapító értéke 30 dB ezt a korrekciót hozzá kell adni, ha egy a státusz.
+ ki kell számolni az első átlagolás idejét mérés megkezdése előtt, ez ahhoz szükséges, hogy az FFT analizátor kiszámolja a kívánt pontokat
+ ezek nem időzített mérések, hanem általában manuális mérések
+ Teljesítmény sávszélesség %:	 default érték 99% a teljes FFT sávszélességben mérhető 
jelteljesítményhez képest.
- teljesítmény sávszélesség "ON" vagy  "off" funkciója 
+ Adatpontok száma 1 2 5 raszternél 800
+ Az FFT analizátor számítási sebessége függ a spantől ezt le kell tudnunk kezelni
+ Az ESMB bemeneti csillapítóját, ha nagyobb 85 dBuV-nál akkor ki kell kapcsolni az auto-t, ha kisebb akkor be kell kapcsolni az auto csillapítót, a szükséges korrekció értéket hozzá kell tudnunk adni
+ a span-nek legördülő menüben kell lennie 1,2,5 minta szerint

```

### Frekvenciamérés EK895 típusú mérővevővel és Advantest R9211C típusú FFT analizátorral


A vevőből egyenes fekvésben 12kHz névleges KF értéken érkezik a jel az FFT analizátorra, azt ZOOM FFT-vel méri a szoftver tetszőleges sávszélességben. A vevő érzékenységét egy mérés során kell AGC módban megmérni, majd utána fixen kell az érzékenységet beállítani, mivel az FFT-s mérés során nem lehet AGC bekapcsolva. 
Figyelembe kell venni az ek 891 kalibrációs tábláját, és a mért értékeket ennek megfelelően korrigálni kell.

#### A mérés során beállítható paraméterek:

##### Input paraméterek:
```diff
+ EK895 demodulációs mód: AM, CW, LSB, USB
+ EK895 KF sávszélesség: 150, 300, 600, 1000, 1500, 2400, 2700, 3100, 4000, 4800, 6000, 8000 Hz
+ EK895 vételi frekvencia: 10 000 … 30 000 000 Hz között
+ R9211C FFT sávszélesség (span): Mindig kisebb, mint az EK895 KF sávszélessége. 1Hz-10kHz között az 1, 2, 5 raszter szerint.
+ R9211C FFT ablakfüggvény: Default érték Hanning, ezen kívül a műszer által fölkínált (MINIMUM, FLATPASS, RECT)
+ R9211C átlagolási mód: Lineáris, MaxHold
+ R9211C FFT átlagolási idő: Másodpercben megadható, max 900sec.
+ R9211C FFT center frekvencia (zoom) 12kHz
+ Teljesítmény sávszélesség %:	 érték 99% a teljes FFT sávszélességben mérhető 
jelteljesítményhez képest.
+ OBW státusz Off, vagy ON default
```

##### Kimeneti paraméterek:
```diff
+ R9211 spektrumkép [dBuV]
+ Csúcsértékhez tartozó frekvenciát (frekvenciákat) a rendszer megkeresi +/- 2binből kiszámolja, és a markerral automatikusan rááll , A visszaadott érték maga a frekvencia és a mért szint.
- A Advantest R9211 kimeneti spektrumképének center frekvenciáját az EK895 bemeneti frekvenciája adja, a spektumkép többi frekvenciájának értékét pedig a centerfrekvencia és a span ismeretében számíthatjuk ki, hiszen a képpontok száma fix 801.
+ A rendszernek a mérés ideje alatt folyamatosan frissíteni kell az R9211 FFT analizátor által szolgáltatott spektrumképet.
+ Mivel a spektrumanalizátor felbontása véges frekvenciatartományban ezért burkológörbével el kell látnunk a legnagyobb értéknél lévő frekvencia környezetét (+/- 2 bin) és ebből ki kell számolnia a programnak a közelítő függvény segítségével a legnagyobb számított amplitúdóértéknél lévő frekvenciát. 
+ a szoftvernek az FFT spektrumból meg kell határoznia a beállított érték szerinti OBW-t.
- meg kell tudni adni két markert, ami között vizsgálja  az OBW-t
- A kiválasztott időintervallumba eső spektrum adatsorok mentése csv file-ba rögzítve a mérés dátumát, idejét, a markerekhez tartozó adatokkal együtt. Ugyancsak menteni kell a markerezett spektrumképeket csv és jpg fileokban
```
##### Mérési metódus megjegyzés:
```diff
+ A rendszer a méréseket előzetes ütemezés szerint hajtja végre.
- A kiválasztott időintervallumba eső spektrum adatsorok mentése csv file-ba rögzítve a mérés dátumát, idejét, a markerekhez tartozó adatokkal együtt. Ugyancsak menteni kell a feliratozott spektrumképeket jpg fileokban.
- Az EK-895 vevő GPS jelről van megtáplálva. Az R9211 FFT analizátornak nincs 10 MHz-es referencia bemenete, ezért definiált időben a német DCF-77 hívójelű adóra végzi el a szoftver a referencia  frekvenciamérést, és ami frekvenciahibát kimér a 12kHz-en, azt minden spektrum felvételénél, megjelenítésénél figyelembe kell venni korrekcióként, ezzel az eltolással kell a spektrumot megjeleníteni. Egy kalibrálás által indikált hibát a következő sikeres kalibrálásig figyelembe veszi a szoftver.
+ A teljesítmény sávszélesség értékének megfelelő spektrumrészt jelölni kell, a mért érték numerikusan is meg kell jelenjen.
+ A kimeneti spektrumképnek nem kell szinthelyesnek lennie . 
- Az r9211 kimeneti spektrumkép értékei [dBuV]-ban vannak megadva
?? A mérésnél figyelembe kell venni sz EK895 korrekcióját, aminek a karakterisztikáját tárolnunk kell a programban.
- a schedulingban nem szabad külön ábrázolni az EK895-t, mint külön mérést!
```

FFT referencia mérés.
```diff
- Ezt a mérést periódikusan kell végrehajtani, ennek az eredménye egy frekvencia korrekció érték,amit a későbbi méréseknél korrekcióként hozzá kell adni.
- 20 Hz sávszélességű spektrumot mérünk
- DF77 adó jelét kell referenciűul vennünk ott kell megkeresni, az x koordinátához tartozó pozíciót.
```

GPS161 pozíció lekérdezés
```diff
- RS232-n le kell kérdeznünk az adott GPS pozíciókat.
```