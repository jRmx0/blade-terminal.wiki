# Zonos padengimo kelio planavimo simuliacinės įrangos internetinės sąsajos projektavimas, kūrimas ir diegimas.

## ĮVADAS

Šioje atskaitoje aprašomi mokomosios praktikos, atliktos Vilniaus universiteto Duomenų mokslo ir skaitmeninių technologijų institute, iškelti tikslai, atlikti uždaviniai ir gauti rezultatai.

### Tikslas

Mokomosios praktikos tikslas — suprojektuoti, sukurti ir įdiegti internetinę sąsają skirtą vizualiai simuliuoti zonos padengimo kelio planavimo algoritmų veikimą.

### Uždaviniai

Praktikos uždaviniai:
1. Egzistuojančių [ZPKP](Santrupų-ir-terminų-žodynas#zpkp) algoritmų analizė.
2. Funkcinių ir nefunkcinių reikalavimų identifikavimas ir aprašymas.
3. Internetinės sąsajos:
   1. Dizaino kūrimas. 
   2. Projektavimas.
   3. Programavimas. 
   4. Testavimas.
4. Dokumentacijos parengimas.

## ANALITINĖ DALIS

Mokomosios praktikos metu siekiama sukurti simuliacinę aplinką, skirtą tirti bei testuoti zonos padengimo kelio planavimo (angl. Coverage Path Planning, CPP) algoritmus. Zonos padengimo kelio planavimo (toliau — ZPKP) algoritmų tikslas — nustatyti maršrutą, kurį robotas sekdamas padengtų visą tikslinę sritį (angl. Area of Interest), vengdamas kliūčių. Ši užduotis yra esminė daugelyje robotikos taikymų [109], tokių kaip valymas [1], žolės pjovimas [3], konstrukcijų inspektavimas [4], žemės ūkis [6] bei stebėjimas [8], įskaitant tyrinėjimą, žemėlapių braižymą, paiešką ir gelbėjimą [9].

Viename iš ankstyviausių darbų apie ZPKP [13] buvo apibrėžti reikalavimai, kuriuos robotas turi įvykdyti, kad padengimo užduotis būtų atlikta. Šie reikalavimai aprašyti dvimatei aplinkai, tačiau tie patys kriterijai taikomi ir kitiems padengimo scenarijams:

1. Robotas turi aplankyti visus tikslinės srities taškus, visiškai ją padengdamas.
2. Robotas turi padengti tikslinę sritį be persidengiančių maršrutų.
3. Reikalinga nepertraukiama ir nuosekli operacija be jokio maršruto pasikartojimo.
4. Robotas turi išvengti visų kliūčių.
5. Turi būti naudojamos paprastos judėjimo trajektorijos (pvz., tiesios linijos ar apskritimai), kad būtų paprastesnis roboto valdymas.
6. Esamomis sąlygomis pageidaujamas „optimalus“ maršrutas.

Tačiau ne visada įmanoma tenkinti visas šias sąlygas sudėtingose aplinkose, todėl kartais tenka taikyti prioritetinį vertinimą.

Pagal padengimo užduoties reikalavimus galima išskirti kokybinius rodiklius, kuriais būtų galima įvertinti ZPKP algoritmus:

1. Tikslinės srities padengimas.
2. Maršruto persidengimas.
3. Posūkių skaičius.
4. Maršruto vykdimo laikas.
5. Energijos sunaudojimas.

Pagal [103], [106], norint sugeneruoti optimalų maršrutą, ypač bepiločiams orlaiviams (angl. UAV — Unmanned Aerial Vehicle), dažniausiai minimizuojamas posūkių (brangios judėjimo operacijos, dėl kurių robotui reikia stabdyti ir akseleruoti) skaičius. Tai leidžia sumažinti bendrą maršruto ilgį, o taip ir vykdymo laiką bei energijos sąnaudas, nesumažinant tikslinės srities padengimo.

ZPKP algoritmai skirstomi į klasikinius (garantuojančius visišką padengimą [1 pav., a)](#fig1)) ir euristinius (ieškančius pakankamai gero sprendimo greičiau [1 pav., b)](#fig1)). Nepriklausomai nuo to, pagal klasifikaciją, kurią pasiūlė Choset [104], algoritmai gali būti skirstomi į neprisitaikančius (angl. off-line) arba prisitaikančius (angl. on-line). Neprisitaikantys algoritmai remiasi tik stacionaria informacija, o aplinka laikoma iš anksto žinoma. Tačiau prielaida, kad aplinka visiškai žinoma iš anksto, daugelyje scenarijų gali būti nerealistiška. Tuo tarpu prisitaikantys algoritmai nesiremia išankstinėmis žiniomis apie aprėpiamą aplinką ir naudoja realaus laiko jutiklių matavimus, kad padengtų tikslinę sritį. Todėl šie algoritmai dar vadinami jutikliais pagrįstais padengimo algoritmais (angl. sensor-based coverage algorithms).

<a id="fig1"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-9-The-two-prominent-classes-of-cellular-decomposition-approaches.png" height="200">
  <br>
  <b>Pav. 1.</b> Dvi pagrindinės ląstelinės dekompozicijos klasės: a) — aproksimuota, b) — tiksli, [106].
</div>

Vieni iš pirmųjų darbų, susijusių su darbinės zonos padengimu [12], naudojo maršrutą, kuris būdavo iš anksto užprogramuojamas robote. Jame nebuvo naudojamas algoritmas, kuris sugeneruotų padengimo kelią — maršrutas buvo įrašomas rankiniu būdu. Tam, kad būtų palengvintas kelio įrašymas, buvo naudojami maršruto šablonai, tačiau jie nebuvo tinkami tais atvejais, kai darbinis plotas turėjo kliūčių, kurių reikėdavo vengti.

Kitas paprastas būdas — atsitiktinis maršrutas [111]. Tam tikrais atvejais tai gali būti tinkamas problemos sprendimo būdas. Jei grindys ilgą laiką valomos atsitiktine tvarka, jos turėtų būti švarios. Privalumas tas, kad tokios sistemos įgyvendinimas nėra sudėtingas — nereikia sudėtingų lokalizacijos jutiklių ir brangių skaičiavimo resursų. Tačiau dengiant dideles teritorijas, ypač povandenines ar oro, elektros energijos ir laiko sąnaudos būtų per didelės. Todėl praktikoje dažniausiai taikomi labiau struktūrizuoti metodai, kurie leidžia sistemingai padengti visą aplinką.

### Klasikiniai algoritmai

Klasikiniai tikslūs sritinės dekompozicijos metodai (angl. Classical exact cellular decomposition methods) remiasi geometrine struktūra, kuri yra nesikertančių posričių visuma, sudaranti tikslinę sritį. Kiekviena posritis vadinama ląstele, o ląstelių sąjunga užpildo visą aplinką. Kiekvienoje ląstelėje padengimo maršrutą galima lengvai nustatyti, pavyzdžiui, paprastais judėjimais pirmyn ir atgal [(2 pav.)](#fig2), todėl padengimo maršruto planavimas sumažinamas iki judėjimo planavimo iš vienos ląstelės į kitą.

<a id="fig2"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-1-Boustrophedon-Path.png" height="200">
  <br>
  <b>Pav. 2.</b> Bustrofedono kelias [102].
</div>

Dvi ląstelės laikomos gretimomis (angl. adjacent), jei jos turi bendrą ribą. Gretimumo grafas (angl. adjacency graph) gali būti naudojamas ląstelinės dekompozicijos atvaizdavimui: grafo viršūnės žymi ląsteles, o briaunos — gretimumo ryšius tarp jų [(3 pav.)](#fig3).
Tikslias ląstelines dekompozicijas galima sudaryti braukiant per erdvę tiesę (pvz., iš kairės į dešinę). Ląstelių ribos formuojamos tada, kai braukiančioji tiesė (angl. sweep line) susiduria su tam tikru įvykiu. Pavyzdžiui, įvykiu gali būti laikoma kliūties ar tikslinės srities viršūnė.

<a id="fig3"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-2-Trapezoidal-decomposition-of-an-example-workspace-with-its-corresponding-adjacency-graph.png" height="250">
  <br>
  <b>Pav. 3.</b> Tikslinės srities suskaidymas ląstelėmis ir gretimumo grafo sudarymas naudojant Trapecinės dekompozicijos metodą [101].
</div>

Paprastai, algoritmai, paremti tikslios sritinės dekompozicijos metodais, padengimo maršrutą sugeneruoja per 2 žingsnius. Pirmiausia, tikslinė sritis suskaidoma į ląsteles ir dekompozicija išsaugoma kaip gretimumo grafas. Toliau, apskaičiuojama seka per gretimumo grafą, kuri aplanko kiekvieną grafo viršūnę tiksliai vieną kartą. Gauta seka nėra faktinis maršrutas, kiekvienai ląstelei ir keliui tarp ląstelių yra generuojamas atskiras, konkretus maršrutas.

Toliau bus aptariami skirtingi dekompozicijos metodai. Trapecinė dekompozicija (angl. Trapezoidal decomposition) ir Bustrofedono dekompozicija (angl. Boustrophedon decomposition), tai du puikiai žinomi neprisitaikantys ląstelinės dekompozicijos metodai, kurie padėjo pagrindus ZPKP uždavinio sprendime. Iškiloji dekompozicija (angl. Convex Decomposition), tai metodas [105], kurio neriboja braukimo tiesė, nes ląstelės skaidomas pagal vidinių kampų geometriją.

#### Trapecinė dekompozicija

Trapecinės dekompozicijos metodas [110] remiasi tuo, kad vertikali linija, vadinama pjūviu (angl. slice), braukiama iš kairės į dešinę per apribotą aplinką, kurioje yra poligoninių kliūčių. Ląstelės formuojamos atliekant atidarymo ir uždarymo operacijų seką, kurios įvyksta, kai pjūvis susiduria su įvykiu, t. y. kai pjūvis kerta poligono viršūnę. Yra trys įvykių tipai: IN, OUT ir MIDDLE. IN įvykio metu esama ląstelė uždaroma (taip užbaigiama jos konstrukcija) ir atidaromos dvi naujos ląstelės (taip pradedama jų konstrukcija) [(4 pav.)](#fig4). OUT įvykis yra atvirkščias: dvi ląstelės uždaromos, o viena nauja atidaroma [(5 pav.)](#fig5). IN įvykį galima suvokti kaip vienos ląstelės suskaidymą į dvi, o OUT įvykį — kaip dviejų ląstelių susijungimą į vieną. MIDDLE įvykio metu esama ląstelė uždaroma ir suformuojama nauja. Šių operacijų rezultatas — apribota aplinka, suskaidyta į trapecines ląsteles.

<a id="fig4"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-3-In-Event.png" height="200">
  <br>
  <b>Pav. 4.</b> IN įvykis [102].
</div>

<a id="fig5"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-4-Out-Event.png" height="200">
  <br>
  <b>Pav. 5.</b> OUT įvykis [102].
</div>

Trapecinės dekompozicijos metodui būdinga tai, kad dėl pilno aprėpties užtikrinimo robotui tenka atlikti daug perteklinių judesių pirmyn ir atgal. Kairėje [(6 pav.)](#fig6) paveikslo pusėje matyti, jog robotui reikia atlikti dar vieną papildomą išilginį judesį, kad padengtų likusią trapecinės ląstelės dalį. Tokį judesį galima laikyti tam tikra „kaina“, leidžiančia garantuoti visos aplinkos išsamų padengimą. Jeigu poligoninės kliūtys ar apribota aplinka turi daug viršūnių, tarp kurių susidaro už robotą mažesni tarpai, tuomet sukuriama daug tarpusavyje nepersidengiančių ląstelių, tačiau roboto aprėptis vis tiek persidengia ir yra perteklinė. Kitas trapecinės dekompozicijos trūkumas yra tas, kad ši technika taikoma tik poligoninėms aplinkoms.

<a id="fig6"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-5-Fewer-cells-is-better.png" height="200">
  <br>
  <b>Pav. 6.</b> Mažiau ląstelių yra geriau [102].
</div>

<a id="fig7"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-6-Trapezoidal-decomposition.png" height="200">
  <br>
  <b>Pav. 7.</b> Trapecinė dekompozicija [102].
</div>

#### Bustrofedono dekompozicija

Bustrofedono ląstelinė dekompozicija yra trapecinės dekompozicijos patobulinimas, sukurtas siekiant sumažinti perteklinių išilginių judesių skaičių. Kaip ir trapecinė dekompozicija, šis metodas daro prielaidą, jog kliūtys yra poligoninės, o aplinka iš anksto žinoma, todėl jis priskiriamas prie neprisitaikančių metodų. 

Visos ląstelės tarp IN ir OUT įvykių sujungiamos į vieną ląstelę. Palyginus trapecinę dekompoziciją [(7 pav.)](#fig7) paveiksle su Bustrofedono dekompozicija [(8 pav.)](#fig8) paveiksle, matyti kad Bastrofedono dekompozicija turi mažesnį ląstelių skaičių.

<a id="fig8"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-7-Boustrophedon-decomposition.png" height="200">
  <br>
  <b>Pav. 8.</b> Bustrefedono dekompozicija [102].
</div>

Užuot naudojus poligonų struktūrą IN ir OUT įvykiams nustatyti, šiame metode remiamasi pjūvio (angl. slice) jungiamumo pokyčiais, kuriais nustatomas įvykis (angl. event). Toks įvykis paprastai vadinamas kritiniu tašku (angl. critical point), ir jis taikomas įvairiose maršruto planavimo metodikose. Naudodamas kritinius taškus robotas gali atlikti zonos padengimą ir kreivose, diskretizuotose aplinkose [(9 pav.)](#fig9).

<a id="fig9"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-8-critical-points-are-points-where-the-connectivity-of-a-slice-changes-ie-they-are-events.png" height="200">
  <br>
  <b>Pav. 9.</b> Kritiniai taškai yra taškai, kuriuose pasikeičia pjūvio būsena, pvz. iš dviejų pjūvio atkarpų susijungia į vieną [102].
</div>

Šį metodą riboja tai, kad naudojama tik viena pjūvio kryptis. Kompleksiškose aplinkose vienos krypties pjūvis, būtų optimalus tik daliai ląstelių, todėl nukenčia bendras rezultatas. Rezultatui pagerinti yra atliekama metodo modifikacija [112], kuri parenka optimalų pjūvio tiesės kampą, minimizuojant dengiamąjį plotą dalijančių ląstelių skaičių ir atliekant gautų ląstelių apjugimą [(10 pav.)](#fig10), kas leidžia sumažinti persidengiančio kelio ilgį.

<a id="fig10"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-13-Optimized-cellular-decomposition.png" height="200">
  <br>
  <b>Pav. 10.</b> (a) Zona su kliūtimis, žalia spalva pažymėtas dengiamas plotas, juoda — kliūtys, (b) Dengiamas plotas padalintas į 12 ląstelių, naudojant 36° pjūvio kryptį, (c) galutinis rezultatas po ląstelių apjungimo į 5 dalis [112].
</div>

Bendrai, pjūviu pagrįstos dekompozicijos metodai turi pritaikymo apribojimą. Jie nepritaikyti situacijoms, kai daugiau nei viena viršūnė kerta pjūvio tiesę, todėl visos viršūnės turi būti unikalios pjūvio krypties atžvilgiu. Kai aplinka sudaryta iš sudėtingų daugiakampių, tai pasunkina optimalios kripties paiešką, nes ne visos kryptys gali būti naudojamos. 

#### Iškiloji dekompozicija

Iškiliosios dekompozicijos metodas [105] išvengia pjūvio tiesės apribojimų, atliekant dekompoziciją pagal aplinkos geometriją. Algoritmas susideda iš keturių žingsnių:

1. Nustatomi daugiakampių vidiniai (nukreipti į dengiamą plotą) kampai, viršijantys 180°.
2. Šiuos kampus sudarančios kraštinės pratęsiamos dengiamame plote tol, kol pasiekia jo ribą arba susiduria su kliūtimi [(11 pav.)](#fig11). Tokiu būdu dengiamasis plotas padalijamas į iškiluosius daugiakampius (daugiakampius, kurių visi vidiniai kampai mažesni nei 180°).
3. Iš gautų daugiakampių [(12 pav.)](#fig12) sukuriamas rinkinys, su visais įmanomais iškilaisiais daugiakampiais, kurie gali būti sudaryti iš daugiakampių gautų antrame žingsnyje.
4. Išrenkamas toks rinkinio poaibis [(13 pav.)](#fig13), kuris padengia visą plotą be persidengimų ir minimizuoja bendrą daugiakampių plotį (angl. width – trumpiausią atstumą tarp dviejų lygiagrečių tiesių, kurios pilnai aprėpia daugiakampį).

<a id="fig11"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-10-Interior-extension-of-edges.png" height="200">
  <br>
  <b>Pav. 11.</b> Kraštinių pratęsimas [105].
</div>

<a id="fig12"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-11-Initial-sub-polygon-set-with-identifiers.png" height="200">
  <br>
  <b>Pav. 12.</b> Dengiamojo ploto suskaidymas į iškiliuosius daugiakampius [105].
</div>

<a id="fig13"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-12-Final-solution-of-the proposed-method.png" height="200">
  <br>
  <b>Pav. 13.</b> Galutinis rezultatas, radus optimalų apjungtų daugiakampių poaibį [105].
</div>

Trečiajame žingsnyje skaičiavimo laikas auga eksponentiškai dėl visų įmanomų kombinacijų tikrinimo. Todėl sudėtingose aplinkose būtina taikyti euristikomis grįstus metodus.

### Euristikomis grįsti algoritmai

#### Iškiloji dekompozicija

Iškilosios dekompozicijos metodo modifikacija [105] sugeneruotų daugiakampių apjungimui naudoja algoritmą, kuris, vietoj visų galimų daugiakampių kombinacijų tikrinimo, kuria kiekvieno dydžio *i* junginius tik iš dviejų mažesnių, vienodo dydžio $\frac{i}{2}$ junginių. Tai drastiškai sumažina paieškos erdvę, pagreitina skaičiavimus ir vis tiek duoda beveik optimalius rezultatus, nors kartais praleidžiamos geriausios kombinacijos.

#### Prisitaikantis zonos padengimo kelio planavimas

Ne visada aplinka žinoma iš anksto ar būna statiška, todėl atsiranda poreikis naudoti prisitaikančius (angl. on-line) metodus. Tokie metodai dažnai susidaro iš 2 dalių. Viena dalis atsakinga už zonos padengimą ir oriantacinių (angl. backtracking) taškų žymėjimą, o kita dalis — maršruto paieškai tarp kritinių taškų, kurie susidaro, kai sustabdomas zonos dengimas, ir orientacinių taškų.

[113] pasiūlytas skaičiavimams nebrangus ir efektyvus prisitaikantis zonos padengimo kelio planavimo metodas. Padengimo užduotis atliekama taikant boustrofedoninį judėjimą kartu su efektyvia grįžimo (angl. backtracking) technika [(14 pav.)](#fig14), vadinama dvikrypte artumo paieška (angl. Two-Way Proximity Search, TWPS). 

<a id="fig14"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-14-B-TWPS-map.png" height="275">
  <br>
  <b>Pav. 14.</b> Žemėlapis su sugeneruotu padengimo keliu ir TWPS maršrutu [113].
</div>

Siūlomas algoritmas yra godžios (angl. greedy) strategijos variacija, paremta Witkowskio algoritmu [114], kuri sugeneruoja trumpiausią įmanomą grįžimo kelią [(15 pav.)](#fig15).

<a id="fig15"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/jRmx0/Blade/Figs/Fig-15-TWPS-backtracking.png" height="275">
  <br>
  <b>Pav. 15.</b> Sugeneruotas kelias tarp 2 taškų naudojant TWPS algoritmą [113].
</div>

Norint pilnai pritaikyti šį algoritmą aplinkoms su dinamiškomis kliūtimis, reiktų modifikuoti grįžimo algoritmą, kad galėtų rasti maršrutą su pasikeitusiu žemėlapiu.

## METODINĖ DALIS

## ĮGYVENDINIMO DALIS

## REZULTATAI IR APIBENDRINIMAS

## LITERATŪRA

[1] H.H.Viet, V.-H. Dang, M. N. U. Laskar, and T. Chung, BA: Anonline completecoveragealgorithmforcleaningrobots, Int.J.SpeechTechnol., vol. 39, no. 2, pp. 217235, Sep. 2013.
 
[2] H. V. Pham and T. N. Lam, A new method using knowledge reasoning techniques for improving robot performance in coverage path planning, Int. J. Comput. Appl. Technol., vol. 60, no. 1, pp. 5764, Apr. 2019.

[3] I. A. Hameed, Coverage path planning software for autonomous robotic lawn mower using Dubins curve, in Proc. IEEE Int. Conf. Real-time Comput. Robot. (RCAR), Okinawa, Japan, Jul. 2017, pp. 517522.

[4] E. Galceran, R. Campos, N. Palomeras, D. Ribas, M. Carreras, and P. Ridao, Coverage path planning with real-time replanning and surface reconstruction for inspection of three-dimensional underwater structures using autonomous underwater vehicles, J. Field Robot., vol. 32, no. 7, pp. 952983, Oct. 2015.

[5] C. Peng and V. Isler, Visual coverage path planning for urban environments, IEEE Robot. Autom. Lett., vol. 5, no. 4, pp. 59615968, Oct. 2020.

[6] I. A. Hameed, Intelligent coverage path planning for agricultural robots and autonomous machines on three-dimensional terrain, J. Intell. Robotic Syst., vol. 74, nos. 34, pp. 965983, Jun. 2014.

[7] K. Wang, Z. Meng, L. Wang, Z. Wu, and Z. Wu, Practical obstacle avoidance path planning for agriculture UAVs, in Advances and Trends in Artificial Intelligence. From Theory and Practice (Lecture Notes in Computer Science), vol. 11606, F. Wotawa, G. Friedrich, I. Pill, R. Koitz-Hristov, and M. Ali, Eds. Cham, Switzerland: Springer, 2019, pp. 196203.

[8] N. Basilico and S. Carpin, Deploying teams of heterogeneous UAVs in cooperative two-level surveillance missions, in Proc. IEEE/RSJ Int. Conf. Intell. Robots Syst. (IROS), Hamburg, Germany, Sep. 2015, pp. 610615.

[9] D.Jia, M. Wermelinger, R. Diethelm, P. Krusi, and M. Hutter, Coverage pathplanningforleggedrobotsinunknownenvironments, inProc.IEEE Int. Symp. Saf., Secur., Rescue Robot. (SSRR), Lausanne, Switzerland, Oct. 2016, pp. 6873.

[10] E. Galceran and M. Carreras, Efficient seabed coverage path planning for ASVs and AUVs, in Proc. IEEE/RSJ Int. Conf. Intell. Robots Syst., Vilamoura, Portugal, Oct. 2012, pp. 8893.

[12] J. Colegrave and A. Branch. A Case Study of Autonomous Household Vacuum Cleaner. In AIAA/NASA CIRFFSS, 1994.

[13] Z.L.Cao,Y.Huang,E.L.Hall Region filling operations with random obstacle avoidance formobile robotics, Journal of Robotic Systems 5 (2) (1988) 87–102.

[15] J. Palacin, T. Palleja, I. Valganon, R. Pernia, J. Roca,Measuring coverage performances of a floor cleaning mobile robot using a vision system, in: Proceedings of the 2005 IEEE International Conferenceon, Robotics and Automation, 2005. ICRA 2005. 2005,pp.4236–4241.

[101] Galceran, E., & Carreras, M. (2013). A survey on coverage path planning for robotics. Robotics and Autonomous systems, 61(12), 1258-1276. Prieiga: https://doi.org/10.1016/j.robot.2013.09.004.

[102] Choset, H., & Pignon, P. (1998). Coverage path planning: The boustrophedon cellular decomposition. In Field and service robotics (pp. 203-209). London: Springer London. Prieiga: https://www.ri.cmu.edu/pub_files/pub4/choset_howie_1997_3/choset_howie_1997_3.pdf.

[103] Li, Y., Chen, H., Er, M. J., & Wang, X. (2011). Coverage path planning for UAVs based on enhanced exact cellular decomposition method. Mechatronics, 21(5), 876-885. Priega: https://doi.org/10.1016/j.mechatronics.2010.10.009. 

[104] Choset, H. (2001). Coverage for robotics–a survey of recent results. Annals of mathematics and artificial intelligence, 31(1), 113-126. Prieiga: https://link.springer.com/content/pdf/10.1023/A:1016639210559.pdf.

[105] Nielsen, L. D., Sung, I., & Nielsen, P. (2019). Convex Decomposition for a Coverage Path Planning for Autonomous Vehicles: Interior Extension of Edges. Sensors, 19(19), 4165. Prieiga: https://doi.org/10.3390/s19194165.

[106] Höffmann, M., Patel, S., & Büskens, C. (2024). Optimal guidance track generation for precision agriculture: A review of coverage path planning techniques. Journal of Field Robotics, 41(3), 823-844. Prieiga: https://doi.org/10.1002/rob.22286.

[107] Jiao, Y. S., Wang, X. M., Chen, H., & Li, Y. (2010, June). Research on the coverage path planning of UAVs for polygon areas. In 2010 5th IEEE Conference on Industrial Electronics and Applications (pp. 1467-1472). IEEE. Prieiga: https://ieeexplore.ieee.org/abstract/document/5514816.

[108] Li, Y., Chen, H., Er, M. J., & Wang, X. (2011). Coverage path planning for UAVs based on enhanced exact cellular decomposition method. Mechatronics, 21(5), 876-885. Prieiga: https://doi.org/10.1016/j.mechatronics.2010.10.009. 

[109] Tan, C. S., Mohd-Mokhtar, R., & Arshad, M. R. (2021). A comprehensive review of coverage path planning in robotics using classical and heuristic algorithms. IEEE Access, 9, 119310-119342. Prieiga: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9523743.

[110] Latombe, J. C. (2012). Robot motion planning (Vol. 124). Springer Science & Business Media. Prieiga: https://books.google.lt/books?hl=en&lr=&id=nQ7aBwAAQBAJ&oi=fnd&pg=PR9&dq=Robot+Motion+Planning+Jean&ots=7qmXj1kKc4&sig=VyJalPUXJ9_jF8_vMQUiVXnQf0I&redir_esc=y#v=onepage&q=Robot%20Motion%20Planning%20Jean&f=false. 

[111] Rottmann, N., Denz, R., Bruder, R., & Rueckert, E. (2021, August). A probabilistic approach for complete coverage path planning with low-cost systems. In 2021 European Conference on Mobile Robots (ECMR) (pp. 1-8). IEEE. Prieiga: https://ieeexplore.ieee.org/document/9568847. 

[112] Shah, N., Dey, U., & Nishimiya, K. (2025). End-to-End Framework for Robot Lawnmower Coverage Path Planning using Cellular Decomposition. arXiv preprint arXiv:2506.06028. Prieiga: https://arxiv.org/pdf/2506.06028. 

[113] Khan, A., Noreen, I., Ryu, H., Doh, N. L., & Habib, Z. (2017). Online complete coverage path planning using two-way proximity search. Intelligent Service Robotics, 10(3), 229-240. Prieiga: https://link.springer.com/article/10.1007/s11370-017-0223-z.

[114] Witkowski, C. M. (1983, August). A parallel processor algorithm for robot route planning. In Proceedings of the Eighth international joint conference on Artificial intelligence-Volume 2 (pp. 827-829). Prieiga: https://www.ijcai.org/Proceedings/83-2/Papers/055.pdf. 