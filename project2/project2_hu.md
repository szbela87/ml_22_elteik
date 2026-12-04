# 2. projektfeladat – Mágneses alkatrészek automatizált minőségellenőrzése U-Nettel

**Félév:** 2026/2027. tanév, őszi félév  
**Beadási határidő:** 2026. december 18., 23:59  
**Beadandó:** egy lefuttatott Jupyter-notebook, `project2_XY.ipynb` néven. Az `XY` helyére a neved nagybetűs monogramját írd, például Kovács Anna esetén `project2_KA.ipynb`.

## A feladat célja

Mágneses alkatrészek gyártása során a felületen apró repedések, üregek, törések vagy egyenetlenségek keletkezhetnek. Egy kamerás minőségellenőrző rendszer feladata, hogy a gyártósoron áthaladó alkatrészekről készült felvételek alapján felismerje ezeket a hibákat. Nem elegendő azonban minden képre annyit mondani, hogy az alkatrész hibás vagy hibamentes: azt is célszerű megállapítani, hogy a hiba pontosan hol található, és mekkora területet érint. Egy vékony repedés könnyen elveszhet a felület textúrájában, míg a megvilágításból származó intenzitásváltozás akár téves riasztást is okozhat.

![A kamerás minőségellenőrzés folyamata: felvétel, U-Net, valószínűségi térkép, hibamaszk és ellenőrzési döntés.](figures/01_minosegellenorzes.png)

*1. ábra. A képpontszintű hibafelismerés és a képszintű minőségellenőrzési döntés kapcsolata. Szemléltető folyamatábra.*

A projektben olyan neurális hálót tanítasz, amely minden képpontról eldönti, **hogy felületi hibához tartozik-e vagy sem**. Összehasonlítod a klasszikus U-Netet a skip connectionök nélküli változatával, megvizsgálod a bemeneti képfelbontás, a veszteségfüggvény és a tanulási ráta ütemezésének hatását. A tanulási görbék alapján megállapítod, hány tanítási körig (*epochig*) érdemes tanítani a hálót. Végül hibafajtánként is kiértékeled a kiválasztott modellt, és megvizsgálod, hogy a rendszer hány hibás felvételt engedne át, illetve hány hibamentes felvételt küldene fölöslegesen kézi ellenőrzésre.

### Egyéni munka és segédeszközök

Ez egyéni projekt. Használhatod az órai példakódot, a könyvtárak dokumentációját, a szakirodalmat és generatív AI-eszközöket is. A notebookban hivatkozz a felhasznált forrásokra, és röviden jelezd, mely munkarészekhez használtál AI-t. A kísérleteket futtasd le, és a következtetéseidet a saját táblázataid, görbéid és képi példáid alapján fogalmazd meg.

## Részfeladatok

### 1. Ismerd meg az adathalmazt és a hibamaszkokat

A projekt alapjául a **Magnetic Tile Surface Defects** adathalmaz szolgál, amelyet Yibin Huang és munkatársai mágneses alkatrészek felületi hibáinak felismeréséhez tettek közzé. Az adathalmaz szürkeárnyalatos jellegű, változó felbontású felvételeket és bináris hibamaszkokat tartalmaz. Öt hibafajta és egy hibamentes kategória különböztethető meg.

- [Az adathalmaz eredeti GitHub-oldala](https://github.com/abin24/Magnetic-tile-defect-datasets.)
- [Az adathalmaz letöltése ZIP-fájlként](https://github.com/abin24/Magnetic-tile-defect-datasets./archive/refs/heads/master.zip)
- [A szerzők eredeti, mind a hat kategóriát bemutató mintaképei és maszkjai](https://raw.githubusercontent.com/abin24/Magnetic-tile-defect-datasets./master/dataset.png)
- [Az adathalmazhoz kapcsolódó tanulmány](https://doi.org/10.1007/s00371-018-1588-5)

| Mappa | Hibafajta | Képek száma |
|---|---|---:|
| `MT_Blowhole` | Üreg, pórus | 115 |
| `MT_Break` | Törés, kitöredezés | 85 |
| `MT_Crack` | Repedés | 57 |
| `MT_Fray` | Felületi, illetve peremsérülés | 32 |
| `MT_Uneven` | Felületi egyenetlenség | 103 |
| `MT_Free` | Hibamentes felület | 952 |
| | **Összesen** | **1 344** |

A táblázat a közzétett kategórialétszámokat tartalmazza (lásd a [2025-ös adatismertetést](https://doi.org/10.1371/journal.pone.0328815)); a ténylegesen felhasználható kép–maszk párok számát az adatbetöltéskor ellenőrizd. Az egyes hibafajták jelentősen különbözhetnek alakjukban, méretükben és láthatóságukban.

![Három példa a Magnetic Tile adathalmazból: repedés, felületi sérülés és hibamentes alkatrész, valamint a hozzájuk tartozó bináris maszkok.](figures/02_kep_maszk_peldak.png)

*2. ábra. Kivonat az adathalmaz készítőinek [eredeti áttekintő ábrájából](https://github.com/abin24/Magnetic-tile-defect-datasets./blob/master/dataset.png), csökkentett felbontásban (64 × 68 képpontos kivágatok, 16 szürkeszintre egyszerűsített felvételek). A fehér képpontok a jelölt hibaterülethez, a feketék a nem hibás területhez tartoznak. Az alsó sor nem modellbecslés, hanem referenciaannotáció.*

![A hat kategória képszám szerinti eloszlása: 952 hibamentes és összesen 392 hibakategóriába sorolt kép.](figures/03_osztalyeloszlas.png)

*3. ábra. Az adathalmaz kategóriáinak eloszlása a közölt képszámok alapján. A hibamentes képek aránya körülbelül 71%.*

#### Adatbetöltés és adatfelosztás

- Az egyes `MT_.../Imgs` mappákban a `.jpg` felvételeket párosítsd az azonos törzsnevű `.png` maszkokkal. Az azonosítóhoz a kategóriamappát is vedd figyelembe. A gyökérmappában található `dataset.jpg` és `dataset.png` összefoglaló ábrák, nem tanítási minták. A képet egycsatornás szürkeárnyalatos képként olvasd be, a maszkot alakítsd binárissá (0: nem hibás, 1: hiba).
- Ellenőrizd a kép és a maszk méretét, a maszk értékkészletét, valamint a mappanév és a maszk összhangját. A `MT_Free` képekhez üres maszk tartozik; ha ezeknél hiányzik a maszkfájl, készíthetsz a képpel azonos méretű, csupa nulla maszkot. A hibakategóriákban talált üres vagy hiányzó maszkot, illetve a hibamentes kategória nem üres maszkját ne kezeld automatikusan helyes címkeként: sorold fel az érintett azonosítókat, és hagyd ki az ilyen ellentmondásos vagy nem felhasználható mintákat a kötelező kísérletekből. Közöld az ellenőrzés eredményét.
- Az ellenőrzött párokat rendezd azonosító szerint, majd oszd fel **70% tanításra, 15% validációra és 15% tesztelésre**, a hat eredeti kategória szerint rétegezve. Használd a `train_test_split` függvényt először `test_size=0.30`, majd a fennmaradó 30%-on `test_size=0.50` beállítással; mindkét lépésben `random_state=42` és `stratify` alkalmazásával. Az így kapott felosztás minden futásban azonos legyen. Ha egyazon felvétel pontos másolatait találod, azokat a felosztás előtt szűrd ki; ha rendelkezésre áll azonos alkatrészhez tartozó csoportazonosító, az egy alkatrészhez tartozó képek ne kerüljenek külön adatrészekbe (ilyen esetben dokumentáld az ennek megfelelő csoportos felosztást).
- Add meg táblázatban a tanító-, validációs és teszthalmaz képszámait kategóriánként. Az eredeti kategóriacímkét őrizd meg a hibafajtánkénti kiértékeléshez, de a kötelező hálók csak két képpontosztályt különböztessenek meg.
- Mutass be legalább egy tanítóképet mind a hat kategóriából, a hozzájuk tartozó referenciamaszkokkal együtt. Legalább két eltérő hibafajtánál az eredeti képre is rajzold rá a maszk körvonalát. Határozd meg a hibás képpontok arányát a valóban hibás tanítóképeken, hibafajtánként is (például mediánnal és interkvartilis tartománnyal). Miért lehet félrevezető a képpontonkénti pontosság (*pixel accuracy*) ebben a feladatban?

#### Előfeldolgozás

- A referenciafutásokban a háló bemenete `1 × 256 × 256`, a kisebb felbontású futásban `1 × 128 × 128` méretű legyen. Skálázd az intenzitásokat a $[0,1]$ intervallumra. Az eredeti képarányt őrizd meg: a képet a választott négyzetbe illeszkedő méretre alakítsd át, majd töltsd ki a fennmaradó részt (padding). A kép átméretezésére használhatsz bilineáris interpolációt, a maszkhoz viszont legközelebbi szomszédos interpolációt alkalmazz.
- A kitöltés ne számítson valódi háttérnek a veszteségfüggvényben vagy a kiértékelésben; erre készíthetsz külön érvényességi maszkot. Jegyezd fel az eredeti méretet és a kitöltés határait, hogy a becslést később vissza tudd alakítani az eredeti képrácsra.
- Mutasd meg ugyanazt a vékony repedést és maszkját mindkét bemeneti felbontáson. Számold meg, hány pozitív tanítómaszk válik üressé az átméretezés után a két felbontáson. Ezeket a mintákat ne hagyd el csak az egyik futásból: az információvesztés is a vizsgálat része.
- Ha adatbővítést alkalmazol, azt kizárólag tanításkor végezd. A képen és a maszkon ugyanazt a geometriai transzformációt alkalmazd; az érvényességi maszkot is alakítsd át vele. Intenzitástranszformációt csak a képen végezz. Valamennyi futásban azonos szabályokat használj.

A teszthalmazt a végső értékelésig ne használd modellválasztásra vagy hiperparaméterek beállítására.

### 2. Vizsgáld meg a skip connectionök szerepét

Készíts két konvolúciós hálót. Mindkettő egycsatornás képet fogadjon, és képpontonként egyetlen nyers kimeneti értéket (*logitot*) adjon. Kiindulásként használhatod a [12. heti szegmentálási notebookot](https://drive.google.com/file/d/1gGmNbnZRIs6G8YLm007tV9mBD9UtHSQH/view?usp=sharing).

| Háló | Hogyan jut el az információ a dekóderhez? |
|---|---|
| Klasszikus U-Net | A dekóder minden felbontási szinten megkapja a kódoló azonos szintű jellemzőtérképét is. A jellemzőtérképek a csatornák mentén összefűzve kerülnek a dekóder megfelelő blokkjába. |
| Skip connectionök nélküli U-Net-változat | A kódolóból kizárólag a legmélyebb rétegen keresztül jutnak el a jellemzők a dekóderhez. A dekóder a felbontást ugyanúgy, szintenként állítja helyre, de nem kapja meg közvetlenül a kódoló nagyobb felbontású jellemzőit. |

![A klasszikus U-Net kódolója, szűk keresztmetszete és dekódolója, az azonos felbontási szinteket összekötő skip connectionökkel.](figures/04_unet.png)

*4. ábra. A háromszintű U-Net jellemzőtérképeinek mérete a 256 × 256-os bemenethez. A skip connectionök nélküli változatban a szaggatott nyilak által jelzett összefűzések maradnak el; a kódoló–dekóder útvonal megmarad.*

Mindkét hálóban használj három felbontáscsökkentő lépést. A kódoló blokkjainak kimeneti csatornaszáma legyen 16, 32 és 64, a legmélyebb blokkban 128; a dekódolóban rendre 64, 32 és 16. Egy blokkban például két 3 × 3-as konvolúciót és ReLU aktivációt használhatsz, a felbontás csökkentésére max poolingot, növelésére transzponált konvolúciót vagy interpolációt követő konvolúciót. A végső 1 × 1-es konvolúció után a háló ne alkalmazzon szigmoidot: a valószínűségeket a veszteségszámítás, illetve a kiértékelés során állítsd elő.

A két háló csak a skip connectionök használatában és az ebből következő dekódoló-bemeneti csatornaszámokban különbözzön. Add meg a tanítható paraméterek számát, és magyarázd meg az eltérést. Az 1. és 2. futás összehasonlításakor mutasd be ugyanazt a hibás validációs képrészletet az eredeti képpel, a referenciamaszkkal és a két modell becslésével. Hol szakad meg egy vékony repedés jelölése, vagy hol terjed túl a becsült hibaterület a valódi hibán?

### 3. Hasonlítsd össze a tanítási beállításokat

Végezd el az alábbi **hét futást**. Az 1. futás a közös referencia, amelyet minden összehasonlításhoz felhasználhatsz. Mindegyik futás tartson **30 epochig**, Adam optimalizálóval, `0.001` kezdeti tanulási rátával és 8-as kötegmérettel (*batch size*). Egy epoch a teljes, rögzített tanítóhalmaz egyszeri feldolgozását jelenti.

| Futás | Architektúra | Bemeneti méret | Veszteségfüggvény | Tanulási ráta |
|---|---|---|---|---|
| 1. | Klasszikus U-Net | 256 × 256 | 0,5 BCE + 0,5 Dice | Állandó |
| 2. | Skip connectionök nélkül | 256 × 256 | 0,5 BCE + 0,5 Dice | Állandó |
| 3. | Klasszikus U-Net | 128 × 128 | 0,5 BCE + 0,5 Dice | Állandó |
| 4. | Klasszikus U-Net | 256 × 256 | BCE | Állandó |
| 5. | Klasszikus U-Net | 256 × 256 | Dice | Állandó |
| 6. | Klasszikus U-Net | 256 × 256 | 0,5 BCE + 0,5 Dice | Koszinuszos |
| 7. | Klasszikus U-Net | 256 × 256 | 0,5 Focal + 0,5 Dice | Állandó |

**Közös mérési feltételek.** Használd a `RANDOM_STATE = 42` kezdőértéket a Python, a NumPy, a PyTorch és az adatbetöltés véletlen műveleteinél. Minden futást új modellel és új optimalizálóval indíts. A klasszikus U-Net futásait ugyanabból a kezdeti súlyállapotból kezdd; a skip connectionök nélküli változatban az azonos alakú közös rétegek kezdeti súlyait is átveheted. Az architektúrán, a képfelbontáson, a veszteségfüggvényen, illetve az ütemezésen kívül ne változtass más beállítást. Ha a 8-as kötegméret nem fér el a GPU memóriájában, válassz kisebb, minden futásban egységes kötegméretet, és közöld az eltérést.

Ha a hét futás túl sok időt igényel, a tanítóhalmazból megtarthatod az összes hibás felvételt és ugyanennyi, egyszer kisorsolt hibamentes felvételt. Ebben az esetben az összes kötelező futást ugyanazon a rögzített részmintán végezd el, az epochot erre a részmintára értsd, és közöld a kiválasztott azonosítókat. A validációs és a teszthalmazt ne egyensúlyozd ki. GPU használata ajánlott (például Google Colab környezetben), a futások eredményeit és a legjobb súlyállapotokat mentsd el.

#### A veszteségfüggvények

A háló nyers kimenetét jelölje $z_i$, a hozzá tartozó valószínűséget $p_i=\sigma(z_i)$, a referencia képpontcímkét pedig $y_i\in\{0,1\}$. A következő képletekben az összegzés csak a valódi, nem kitöltéssel létrehozott képpontokra vonatkozik. A BCE és a Focal Loss esetén a képpontveszteségek átlagát számítsd képenként, majd átlagolj a kötegen; a Dice-veszteséget is képenként számítsd.

**Bináris keresztentrópia (BCE).** Az egyes képpontokon a veszteség

$$
\ell_{\mathrm{BCE},i}=-y_i\log p_i-(1-y_i)\log(1-p_i).
$$

A gyakorlatban a numerikusan stabil `BCEWithLogitsLoss(reduction='none')` függvényt használd, amelynek közvetlenül a logitokat adod át. [PyTorch dokumentáció](https://docs.pytorch.org/docs/stable/generated/torch.nn.BCEWithLogitsLoss.html).

**Dice-veszteség.** A BCE minden képpontot külön értékel, míg a Dice a becsült és a valódi hibaterület átfedését veszi alapul. Tanításkor a folytonos valószínűségeket használd:

$$
L_{\mathrm{Dice}}=1-\frac{2\sum_i p_i y_i+\varepsilon}{\sum_i p_i+\sum_i y_i+\varepsilon},\qquad \varepsilon=1.
$$

A simítótag miatt a kifejezés üres referenciamaszk esetén is értelmezett. A szigmoid kimenetét ne küszöböld a tanítási veszteség számítása előtt, mert a küszöbölés nem biztosít a szokásos visszaterjesztéshez használható gradienst.

**Focal Loss.** A keresztentrópia egy módosítása, amelyben a már jól felismert képpontok kisebb súlyt kapnak. Legyen $p_{t,i}=p_i$ pozitív képpontnál, illetve $p_{t,i}=1-p_i$ negatív képpontnál. Ekkor

$$
\ell_{\mathrm{Focal},i}=-(1-p_{t,i})^\gamma\log(p_{t,i}),\qquad \gamma=2.
$$

A megvalósításhoz először számítsd ki képpontonként a numerikusan stabil BCE-veszteséget, majd ezt szorozd meg a megfelelő $(1-p_{t,i})^2$ tényezővel. Külön osztálysúlyt ne alkalmazz ebben a kísérletben. [A Focal Loss eredeti tanulmánya](https://arxiv.org/abs/1708.02002).

A kombinált veszteségekben a táblázat szerinti súlyokkal add össze a kötegen átlagolt tagokat.

#### Mit mérj minden epochban?

Jegyezd fel a tanítási és a validációs veszteséget, a tanulási rátát, az epoch futásidejét, valamint az alábbi két, minden futásban azonos módon számított validációs mutatót:

- **Átlagos Dice a hibás képeken.** A szigmoid után kapott valószínűségi térképről távolítsd el a kitöltést, bilineáris interpolációval alakítsd vissza az eredeti kép méretére, majd 0,5-ös küszöbbel képezz bináris maszkot. Számítsd ki a Dice-értéket képenként, csak a nem üres referenciamaszkkal rendelkező képeken, és átlagold az értékeket. Egy teljesen kihagyott hiba erre a képre 0 pontot ér. Így a sok helyesen üres maszk nem fedi el a hibás képeken elkövetett hibákat.
- **Tévesriasztási arány a hibamentes képeken.** Egy kép riasztást vált ki, ha az eredeti képrácsra visszaállított valószínűségi térképen legalább egy képpont eléri a 0,5-ös küszöböt. Számítsd ki, hogy a valóban hibamentes képek hány százaléka vált ki riasztást.

A Dice kiértékelési képlete bináris becslésre (pozitív referenciamaszk esetén):

$$
\mathrm{Dice}=\frac{2\lvert P\cap G\rvert}{\lvert P\rvert+\lvert G\rvert},
$$

ahol $P$ a becsült, $G$ a referencia szerinti hibás képpontok halmaza. A kiértékelési mutatóhoz ne add hozzá a tanításnál használt simítótagot.

Minden futásból a legmagasabb validációs Dice-hoz tartozó súlyállapotot őrizd meg. Egyezés esetén a kevesebb téves riasztást adó állapotot, további egyezés esetén a korábbi epochot válaszd.

#### A bemeneti felbontás hatása – 1. és 3. futás

Ábrázold közös tengelyeken a két futás validációs Dice-görbéit. Add meg az egy epochra jutó átlagos futásidőt azonos eszközön. A 128 × 128-as és a 256 × 256-os bemenethez tartozó becsléseket ugyanazon az eredeti képrácson értékeld.

Mutass be ugyanarról a repedésről vagy apró üregről készült két becslést. Van-e olyan részlet, amelyet a kisebb bemeneti felbontással már nem sikerül felismerni? A futásidő és a szegmentálás minősége alapján melyik felbontást választanád egy gyártósori alkalmazáshoz?

#### A veszteségfüggvény hatása – 1., 4., 5. és 7. futás

Ábrázold a négy futás validációs Dice-görbéit közös grafikonon, és hasonlítsd össze a legjobb állapotok tévesriasztási arányát is. Mutass be ugyanazon a két validációs képen (egy apró hibán és egy kiterjedtebb sérülésen) kapott becsléseket mind a négy modellre. Vizsgáld meg, hogy a veszteségfüggvény módosítása befolyásolja-e a kis hibaterületek felismerését és a hibamentes képeken megjelenő téves jelöléseket.

A különböző veszteségfüggvények nyers értékei eltérő skálájúak lehetnek; a modelleket ezért a közös validációs mutatókkal hasonlítsd össze.

#### A koszinuszos ütemezés hatása – 1. és 6. futás

A 6. futásban alkalmazd a PyTorch `CosineAnnealingLR` ütemezőjét `T_max=30` és `eta_min=0.00001` beállítással. Jegyezd fel az adott epoch tanításához ténylegesen használt tanulási rátát, majd az epoch végén egyszer léptesd az ütemezőt.

Ábrázold közös grafikonon az állandó és a koszinuszos tanulási rátát, majd egy másik grafikonon a két validációs Dice-görbét. Hasonlítsd össze a legjobb epochban és a 30. epochban elért értékeket is. Javult-e az eredmény az ütemezés hatására? Ha nem, mit mutatnak a tanulási görbék?

[PyTorch – CosineAnnealingLR](https://docs.pytorch.org/docs/stable/generated/torch.optim.lr_scheduler.CosineAnnealingLR.html)

### 4. Hány epochig érdemes tanítani?

Foglald össze a hét futás eredményét egy táblázatban. Minden futás esetén add meg a legjobb validációs Dice-értéket, a hozzá tartozó epoch sorszámát, az akkori tévesriasztási arányt, a 30. epoch Dice-értékét és az egy epochra jutó átlagos futásidőt.

A validációs eredmények alapján válaszd ki a végső modellt. Elsősorban a hibás képeken elért átlagos Dice-értéket vedd figyelembe, de értelmezd a tévesriasztási arányt is. Ha nem ugyanaz a futás adja a legjobb eredményt a két mutató alapján, indokold meg a választásodat. A teszthalmaz eredményeit ehhez ne használd.

A kiválasztott futásra ábrázold együtt a tanítási és a validációs veszteséget, a validációs Dice-görbén pedig jelöld meg a legjobb epochot. **Nevezz meg egy tanítási hosszt, amelyet a saját méréseid alapján javasolnál.** Mennyit javult a modell az utolsó néhány epoch során? Van-e olyan szakasz, ahol a tanítási veszteség tovább csökken, miközben a validációs eredmény romlik? Ha a 30. epochnál még egyértelmű javulást látsz, indokold meg, miért lenne érdemes hosszabb futással folytatni a vizsgálatot.

### 5. A kiválasztott modell értékelése

Töltsd vissza a kiválasztott futás legjobb súlyállapotát, és a rögzített beállításokkal értékeld a modellt a teljes, elkülönített teszthalmazon. Az eredeti képrácsra visszaállított valószínűségi térképeken a korábbi 0,5-ös küszöböt használd. A teszt eredményei alapján utólag ne módosítsd a modellt vagy a döntési szabályt.

#### 5.1. Hol található a hiba?

A valóban hibás tesztképekre képenként számítsd ki a Dice- és az IoU-mutatót (*Intersection over Union*):

$$
\mathrm{IoU}=\frac{\lvert P\cap G\rvert}{\lvert P\cup G\rvert}.
$$

![A referenciamaszk és a becsült maszk metszete: valódi pozitív, téves pozitív és téves negatív képpontok.](figures/05_maszk_atfedes.png)

*5. ábra. Szemléltető maszkok és átfedésük. A Dice és az IoU ugyanazt az átfedést másképpen viszonyítja a hibaterületek méretéhez. Az ábra nem tényleges modellbecslés.*

Add meg az átlagos Dice- és IoU-értéket az összes hibás tesztképre, majd külön-külön az öt hibafajtára is. Az egyes kategóriáknál tüntesd fel a minták számát. Az összesített átlagot képenkénti értékekből számítsd, ne az öt kategória átlagának egyszerű átlagaként.

Mely hibafajtát találta meg a modell a legpontosabban? Melyik bizonyult a legnehezebbnek? A tanítóképeken mért hibaterületi arányok és a tesztképek vizsgálata alapján mi magyarázhatja a különbségeket? Vedd figyelembe azt is, hogy egyes kategóriákban kevés tesztkép áll rendelkezésre.

#### 5.2. Mely felvételeket küldenéd kézi ellenőrzésre?

Egy felvétel egy ellenőrzési döntésnek felel meg. A valódi képszintű címke pozitív, ha az eredeti referenciamaszk nem üres. A modell döntése pozitív (kézi ellenőrzésre küldés), ha legalább egy eredeti képponton $p_i\geq 0{,}5$.

Készíts képszintű tévesztési mátrixot. Add meg a valóban hibás képek közül kihagyott esetek számát (FN) és a hibamentes képek által kiváltott téves riasztások számát (FP). Számítsd ki a száz hibamentes felvételre jutó téves riasztások és a száz hibás felvételre jutó kihagyások számát:

$$
\mathrm{FPR}_{100}=100\frac{FP}{FP+TN},\qquad
\mathrm{FNR}_{100}=100\frac{FN}{TP+FN}.
$$

Hibafajtánként add meg a valóban hibás képek számát és a kihagyott esetek számát is. Magyarázd meg, mit jelentenek ezek az értékek a minőségellenőr munkája szempontjából. Miért nem azonos a kihagyások és a téves riasztások következménye egy gyártósoron? Miért nem jelenti automatikusan a helyes képszintű riasztás azt, hogy a háló valóban megtalálta a hiba helyét?

#### 5.3. Képi hibaelemzés

Mutass be legalább négy tesztképet: egy pontosan szegmentált hibát, egy kis vagy vékony hibát, amelyet a modell kevésbé pontosan jelölt meg, egy hibamentes képet, valamint egy további tanulságos esetet. Ha előfordult téves riasztás vagy teljesen kihagyott hiba, mindenképpen mutass ilyen példát is. Ha valamelyik típusú tévesztés nem fordult elő, jelezd ezt, és válassz helyette más, tanulságos esetet.

Minden példához jelenítsd meg egymás mellett az eredeti felvételt, a referenciamaszkot, a becsült valószínűségi térképet és a bináris becslést; add meg a képszintű döntést, a hibás képekhez pedig a Dice-értéket is. Az eredeti képen emeld ki a valódi és a becsült hibaterület körvonalát különböző színekkel.

A notebook végén röviden foglald össze, hogy a méréseid alapján milyen hálót, bemeneti felbontást, veszteségfüggvényt és tanítási hosszt javasolnál. Milyen korlátai vannak az eljárásnak, és mit lenne érdemes még vizsgálni a tényleges ipari bevezetés előtt? Az adathalmaz képeinek eloszlása nem feltétlenül egyezik meg egy valódi gyártósor hibagyakoriságával, ezért a mért arányokat ne tekintsd üzemi hibastatisztikának.

## Bónuszfeladat (választható, legfeljebb 10 többletpont)

Az alábbi két lehetőség közül választhatsz egyet. A bónuszfeladatot ugyanazzal a rögzített adatfelosztással végezd; a modellt és a hiperparamétereket a validációs halmazon válaszd ki, majd külön értékeld a teszthalmazon. A kötelező kísérletek eredményeit ne írd felül.

**A) Többosztályos szegmentálás.** Alakítsd át a bináris U-Netet hat képpontosztályt megkülönböztető hálóvá: 0 a nem hibás terület, 1–5 az öt hibafajta. Az eredeti adathalmaz bináris maszkokat ad; a többosztályos célmaszkot úgy képezheted, hogy a nem nulla képpontokat az adott kép kategóriamappájának osztályazonosítójával jelölöd. Ez feltételezi, hogy a kép jelölt hibaterületei mind a mappa szerinti hibafajtához tartoznak; valódi, egymástól független többhibás annotációk nem állnak rendelkezésre. A háló képpontonként hat logitot adjon, tanításhoz használhatsz `CrossEntropyLoss` függvényt (a padding területét hagyd figyelmen kívül), a becsült osztályt pedig `argmax` segítségével határozd meg. Értékeld a hibafajták IoU-ját és az öt hibafajta makroátlagát, közöld az osztályok mintaszámát, és mutass be képi példákat. Az összehasonlítás érdekében a softmax után add össze az öt hibás osztály valószínűségét, állítsd vissza ezt a térképet az eredeti képrácsra, és alkalmazd a kötelező részben megadott 0,5-ös küszöböt. Számítsd ki az így kapott bináris maszkra az 5. részben kért fő mutatókat is. Értelmezd, mely hibafajtákat téveszti össze a háló. [PyTorch – CrossEntropyLoss](https://docs.pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html).

**B) Transfer learning ResNet18-kódolóval.** Készíts U-Net jellegű hálót a `torchvision.models.resnet18` ImageNeten előtanított kódolójával. A szürkeárnyalatos bemenetet három csatornára ismételd meg, és alkalmazd az előtanított súlyokhoz tartozó normalizálást (ne a klasszifikációs transzformáció teljes átméretezési/kivágási műveletsorát). A ResNet megfelelő felbontású jellemzőtérképeit kösd össze a dekódolóval; a kimenet egyetlen logit legyen képpontonként. Elsőként tanítsd a dekódolót befagyasztott kódolóval (a befagyasztott BatchNorm-rétegeket is tartsd kiértékelési módban), majd kisebb tanulási rátával finomhangold a kódolót. Közöld a két tanítási szakasz beállításait, a tanítható paraméterek számát, és hasonlítsd össze a modellt a kötelező referenciafutással a validációs Dice és az egy epochra jutó átlagos futásidő alapján, továbbá a kötelező részben kiválasztott végső modellel a tesztbeli Dice, IoU és tévesriasztási arány alapján. [Torchvision – ResNet18](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html).

## A beadás módja

Egyetlen, elejétől végéig újrafuttatható **`project2_XY.ipynb`** notebookot adj be. Az elején add meg a nevedet, az adatforrást, a szükséges csomagokat, azok verzióit és a futtatás feltételeit. A notebook tartalmazza a kódot, a hét futás eredményeit, a tanulási görbéket, a teszteredményeket, a képi példákat és a szöveges értékelésedet. Az adathalmazt ne kelljen a notebookba beágyazni; a beszerzését és a szükséges mappaszerkezetet egyértelműen dokumentáld. A súlyállapotokat nem szükséges beadnod, de a notebookból legyenek újra előállíthatók. Mentés után nyisd meg a notebookot, és ellenőrizd, hogy a táblázatok és az ábrák újabb futtatás nélkül is olvashatók.

Töltsd fel a notebookot a Google Drive-ra, és a megtekintési jogosultságot biztosító hivatkozást küldd el Teamsben, Canvasben vagy e-mailben **2026. december 18-án 23:59-ig**.

## Értékelési szempontok

| Értékelési terület | Pont |
|---|---:|
| Adatbetöltés, ellenőrzött és rétegzett adatfelosztás, hibamaszkok és előfeldolgozás | 15 |
| A két háló megvalósítása és a skip connectionök hatásának vizsgálata | 20 |
| Felbontás, veszteségfüggvény és ütemezés vizsgálata (10–10–10 pont) | 30 |
| A tanulási görbék értelmezése, modellválasztás és a javasolt tanítási hossz indoklása | 10 |
| Tesztkiértékelés: Dice, IoU, hibafajtánkénti elemzés, képszintű döntések és képi hibaelemzés | 20 |
| Áttekinthetőség, újrafuttathatóság és a források megjelölése | 5 |
| **Összesen** | **100** |
| Választható bónuszfeladat | **+10** |

Az összehasonlításokra akkor is teljes pontot kaphatsz, ha például a Focal Loss vagy a koszinuszos ütemezés nem javítja az eredményt. Az értékelés alapja a helyesen elvégzett kísérlet és az, hogy a következtetéseidet mennyire meggyőzően támasztod alá a saját méréseiddel.

## Hivatkozott szakrodalom:

- [11. heti órai notebook – szegmentálás U-Nettel](../het11/l11_sg.ipynb)
- [Huang és munkatársai – Magnetic Tile Surface Defects, eredeti adathalmaz](https://github.com/abin24/Magnetic-tile-defect-datasets.)
- Huang, Y., Qiu, C., Yuan, K. (2020): [Surface defect saliency of magnetic tile](https://doi.org/10.1007/s00371-018-1588-5). *The Visual Computer*, 36, 85–96.
- [Ronneberger, Fischer és Brox (2015) – U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
- [Lin és munkatársai (2017) – Focal Loss for Dense Object Detection](https://arxiv.org/abs/1708.02002)
- [PyTorch – BCEWithLogitsLoss](https://docs.pytorch.org/docs/stable/generated/torch.nn.BCEWithLogitsLoss.html)
- [PyTorch – CosineAnnealingLR](https://docs.pytorch.org/docs/stable/generated/torch.optim.lr_scheduler.CosineAnnealingLR.html)
- [scikit-learn – train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html)
- [scikit-learn – confusion_matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html)
