# **HRVATSKA 360 — Konsolidirani operativni paket (v1.0)**

**Autor:** Željko Bratić (@BajteBrothers)  
**Datum:** 19\. prosinca 2026\.  
**Povezani repozitoriji:** [dosje-koromacno](https://github.com/Zeljk018Bratic/dosje-koromacno) \| [open-fiscal-forensics](https://github.com/Zeljk018Bratic/open-fiscal-forensics)  
**Licencni okvir:** Javni kostur (principi i zakonski prijedlozi): CC BY-SA 4.0 (otvoreno dijeljenje uz navođenje izvora); Interni mozak (algoritamski pragovi i operativni kod): AGPLv3.

# **1\. Metodologija i dvoslojna strategija dokumentacije**

HRVATSKA 360 predstavlja cjelovit, konsolidiran operativni okvir usmjeren na uspostavu mjerljive javne odgovornosti, optimizaciju procesa javne uprave te uvođenje automatiziranih analitičkih alata za nadzor javnih resursa.

Temeljno načelo sustava polazi od pretpostavke: *"Ne gradimo društvo u kojem moramo pronaći savršene ljude. Gradimo društvo u kojem nesavršeni ljudi imaju ograničenu mogućnost napraviti veliku štetu."*

Kako bi se očuvala ravnoteža između potpune demokratske transparentnosti i operativne sigurnosti analitičkih procesa, dokumentacijski sustav strukturiran je u dva komplementarna sloja:

| Sloj | Naziv | Svrha | Publika |
| :---- | :---- | :---- | :---- |
| A. Javni kostur | HR360\_KOSTUR\_v1.0.md | Principi, smjernice, javni poziv i zakonski prijedlozi | GitHub, mediji, građani, Sabor |
| B. Interni mozak | HR360\_MOZAK\_v1.0.md (lokalno) | Detaljni mehanizmi, pragovi, algoritmi, pravila alarma i KPI-jevi | Autor i povjerljivi suradnici |

## **Klasifikacija podataka i stupnjeva pouzdanosti**

Sve činjenične tvrdnje, financijske procjene i statističke metrike u ovom paketu označene su uniformnim sustavom verifikacijskih oznaka:

* **FAKT:** Podatak izravno preuzet iz službenog javnog registra, važećeg zakona, službenih statističkih baza (poput DZS-a) ili verificiranog primarnog dokumenta.  
* **PROCJENA:** Ekonomska, financijska ili operativna projekcija utemeljena na usporednim komparativnim modelima i kalkulacijama.  
* **INDIKACIJA:** Statističko, financijsko ili prostorno odstupanje detektirano analitičkim tehnikama koje zahtijeva formalnu provjeru nadležnih tijela.  
* **OTVORENO:** Varijabla ili podatak koji čeka rješavanje po pravu na pristup informacijama (ZPPI), dovršetak službene revizije ili neovisno terensko mjerenje.

# **2\. Konsolidirani pregled Modula 1–12**

| \# | Modul | Ključni problem | Ključno rješenje | Rok | Procjena učinka |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Lokalna samouprava i administracija | 555 JLS (127 gradova \+ 428 općina) na \~3,86 mil. st.; dupliranje uprava \[FAKT\] | Obvezno dijeljenje administracije za općine \<5.000 st. i regionalna komunalna poduzeća | 36 mj. | 120–180 tis. EUR/općina/god. \[PROCJENA\] |
| 2 | Javne agencije, zavodi i ustanove | 101 BOND institucija, 22 zavoda za javno zdravstvo, 21 županijska ljekarna, monopol CVH \[FAKT\] | Konsolidacija na NUTS 2/regionalnu razinu (1+5 zavoda, 1+12 agencija), razdvajanje ovlasti CVH | 24–48 mj. | \>510 mil. EUR/god. \[PROCJENA\] |
| 3 | Forenzika javnog novca i nabave | Netransparentni PDF podaci, aneksi \>10%, cijepanje nabava ispod praga \[INDIKACIJA\] | Javni semafor ugovora \+ automatizirani nadzor (Benford, Shannon, vlasničke veze) | 36 mj. | \>300 mil. EUR/god. \[PROCJENA\] |
| 4 | Prostorno planiranje i infrastruktura | "Sitne prenamjene" bez SPUO, višestruko kopanje iste trase, gradnja bez kapaciteta | Jedinstveni digitalni katastar radova \+ Elaborat javnog tereta (prag 85% mreže) \+ kumulativni SPUO | 12–36 mj. | \>150 mil. EUR/god. \+ zaštita prostora \[PROCJENA\] |
| 5 | Pravosuđe, policija i javne funkcije | Stranačka imenovanja bez KPI-jeva, dugotrajni postupci, pritisak na mandate | Kartica učinka (Zadano XY / Ostvareno XX), AI filter sukoba interesa, zaštita slobodnog mandata | 12–36 mj. | Integritet sustava \[OTVORENO\] |
| 6 | Zdravstvo i socijalna skrb | 21 uprava ljekarni, 22 zavoda, neiskorištena skupa oprema (MRI/CT) | Regionalne mreže bolnica, zajednička nabava lijekova, 1+5 zavoda, model magistra-vlasnika | 36 mj. | \>150 mil. EUR/god. \[PROCJENA\] |
| 7 | Obrazovanje, mladi i demografija | Rascjepkana mreža škola, zastarjelo strukovno obrazovanje, nejednaki obroci | Regionalni administrativni centri škola, državno financirani besplatni obroci, dualno obrazovanje, bodovni sustav za domove/stipendije | 12–48 mj. | Demografska i socijalna stabilnost \[PROCJENA\] |
| 8 | Mediji i sloboda informiranja | Dezinformacije, pritisci na novinare, netransparentni AI sadržaji | Obvezna oznaka AI sadržaja (EU AI Act), registar izvora, brzi postupak ispravka dokazivih laži | 24 mj. | Demokratski integritet |
| 9 | Javno dobro i tranzicijska pravda | Otuđena javna imovina, nesrazmjer imovine i prihoda, bespravna gradnja | Jedinstveni registar javnog dobra, program dobrovoljnog povrata (12 mj.), automatska provjera nesrazmjera | 12–36 mj. | \>500 mil. EUR jednokratno \[PROCJENA\] |
| 10 | Digitalna država i AI nadzor | Papirologija, PDF skenovi umjesto CSV/JSON, netransparentne AI odluke | Aplikacija "Moja Država", Once-only princip, otvoreni podaci (\>5.000 EUR), nepromjenjiv audit trail | 12–36 mj. | \>90% digitalnih usluga |
| 11 | Okoliš, energija i mikro-zajednice | Gubitak tragova otpada, energetska ovisnost, izostanak kumulativne procjene | Digitalna sljedivost otpada (KBO \+ GPS \+ vaga), PAYT naplata, lokalne energetske zajednice, kontinuirani CEMS | 12–36 mj. | Zaštita zdravlja i okoliša |
| 12 | Izravna demokracija i građanske skupštine | Sudjelovanje samo svake 4 godine, slaba deliberacija | Građanske skupštine (100 nasumično odabranih građana), obvezujući referendumi, 10% participativni budžet | 12–36 mj. | Povjerenje građana \>60% |

# **3\. Detaljna struktura po modulima (Kostur \+ Mozak)**

## **Modul 1: Lokalna samouprava i administracija**

* **Problem:** Fragmentacija na 555 jedinica lokalne samouprave (127 gradova i 428 općina) na \~3,86 milijuna stanovnika \[FAKT, DZS 2021.\]. Prekomjerni fiksni administrativni troškovi po glavi stanovnika u općinama s manje od 5.000 stanovnika guše razvojne investicije.  
* **Uzor:** Danski i slovenski model funkcionalnog povezivanja općinskih uprava uz očuvanje lokalnog političkog predstavništva.  
* **Rješenje (JAVNO):** Obvezno zajedničko obavljanje poslova općih administrativnih, pravnih, računovodstvenih i komunalnih službi (tzv. "Shared Service Centers") za općine ispod 5.000 stanovnika, uz objedinjavanje lokalnih komunalnih poduzeća na razini mikroregija.  
* **Rješenje (INTERNO):** Algoritam definira pragove: ako masa plaća administracije prelazi 18% izvornih prihoda JLS-a, sustav automatski blokira nova zapošljavanja i nameće prelazak na dijeljene službe.  
* **Ključni KPI-jevi:** Smanjenje administrativnih izdataka po općini za 120.000–180.000 EUR godišnje \[PROCJENA\]; 0 ukinutih općinskih vijeća (zadržavanje političkog mandata prema Ustavu RH).  
* **Pravni temelj:** Članak 128\. Ustava RH; dopuna Zakona o lokalnoj i područnoj (regionalnoj) samoupravi.

## **Modul 2: Javne agencije, zavodi i ustanove**

* **Problem:** Proliferacija paralelnih javnih tijela — 101 institucija evidentirana u BOND mreži \[FAKT/PROCJENA\], 22 zasebna zavoda za javno zdravstvo, 21 županijska ljekarna, te regulatorno-tehnički monopol subjekata s javnim ovlastima (npr. Centar za vozila Hrvatske \- CVH \[FAKT\]). Primjer preklapanja: PORA, ENTER i REA u Koprivničko-križevačkoj županiji stvaraju trošak mase plaća veći od 1,62 milijuna EUR godišnje \[FAKT\].  
* **Uzor:** Austrijski sustav integriranih saveznih agencija i estonski digitalni servisi.  
* **Rješenje (JAVNO):** Racionalizacija agencijske mreže na razinu NUTS 2 (konsolidacija na 1 središnju i 4 regionalne razvojne agencije), integracija županijskih zavoda u 1 središnji HZJZ s 5 regionalnih centara te razdvajanje regulatornih od profitnih djelatnosti kod nositelja javnih ovlasti.  
* **Rješenje (INTERNO):** Indeks preklapanja nadležnosti (OVI): institucije s podudaranjem portfelja većim od 60% automatski se spajaju u jedinstvenu operativnu strukturu unutar 12 mjeseci.  
* **Ključni KPI-jevi:** Ušteda u proračunu veća od 510 milijuna EUR godišnje \[PROCJENA\]; smanjenje upravljačkih tijela (upravna vijeća) za 65%.  
* **Pravni temelj:** Zakon o sustavu državne uprave; Zakon o regionalnom razvoju RH; Zakon o ustanovama.

## **Modul 3: Forenzika javnog novca i nabave**

* **Problem:** Otežan nadzor zbog objave podataka u nestrukturiranim (skenirani PDF) formatima, sustavno cijepanje nabava ispod zakonskog praga za primjenu ZJN-a \[INDIKACIJA\], te potpisivanje aneksa ugovora koji prelaze 10% prvotne vrijednosti bez novih postupaka.  
* **Uzor:** Open Contracting Data Standard (OCDS) Ukrajine (ProZorro) i britanski Cabinet Office Crown Commercial Service.  
* **Rješenje (JAVNO):** Uspostava otvorenog digitalnog registra svih ugovora i transakcija u stvarnom vremenu u formatima CSV/JSON iznad 5.000 EUR vrijednosti; standardizirani "Javni semafor javne nabave".  
* **Rješenje (INTERNO):** Primjena Benfordovog zakona za detekciju anomalija u fakturama, Shannonove entropije za analizu disperzije ponuda te algoritama za analizu grafova vlasničke i rodbinske povezanosti članova povjerenstava i ponuditelja.  
* **Ključni KPI-jevi:** Više od 300 milijuna EUR proračunskih ušteda godišnje \[PROCJENA\]; 100% objava ugovora u strojno čitljivom obliku.  
* **Pravni temelj:** Zakon o javnoj nabavi; Direktiva 2014/24/EU; Uredba (EU, Euratom) 2024/2509.

## **Modul 4: Prostorno planiranje i infrastruktura**

* **Problem:** Provedba sukcesivnih "sitnih prenamjena" prostornih planova kojima se izbjegava strateška procjena utjecaja na okoliš (SPUO); nekoordinirani zahvati u trup prometnica s višestrukim prekopavanjima; preopterećenje komunalne infrastrukture novom gradnjom bez planiranja kapaciteta.  
* **Uzor:** Švicarski prostorni planovi (Kanton Zürich) i nizozemski GIS katastri podzemne infrastrukture.  
* **Rješenje (JAVNO):** Uvođenje instituta "Elaborata javnog tereta" (infrastrukturni prag od 85% opterećenosti mreže iznad kojeg nema novih dozvola) te obveza kumulativnog SPUO-a ako sukcesivne izmjene prijeđu 5% površine zone u 24 mjeseca; uspostava Jedinstvenog digitalnog katastra planiranih radova.  
* **Rješenje (INTERNO):** Vremenski moratorij na prekope novouređenih prometnica u trajanju od 60 mjeseci, uz automatsku kaznu od 200% troška obnove za investitore koji prekrše koordinacijski plan.  
* **Ključni KPI-jevi:** Ušteda u komunalnoj koordinaciji \>150 milijuna EUR godišnje \[PROCJENA\]; 0 prenamjena bez kumulativne procjene utjecaja.  
* **Pravni temelj:** Zakon o prostornom uređenju; Zakon o gradnji; Zakon o zaštiti okoliša.

## **Modul 5: Pravosuđe, policija i javne funkcije**

* **Problem:** Dugotrajnost sudskih postupaka, manjak objektivnih mjerila učinka pravosudnih i upravnih dužnosnika, politički pritisak na slobodni zastupnički mandat i imenovanja bez transparentnih kriterija.  
* **Uzor:** Finski model pravosudne transparentnosti i njemački sustav normiranog praćenja predmeta (PEBBÝK).  
* **Rješenje (JAVNO):** Uvođenje javne "Kartice učinka" dužnosnika (jasno iskazan omjer: Zadano XY / Ostvareno XX), jačanje ustavne zaštite slobodnog mandata zastupnika te implementacija automatiziranog registra potencijalnih sukoba interesa.  
* **Rješenje (INTERNO):** Ugrađivanje Sedam antikorupcijskih zabrana u temeljnu arhitekturu državnog IT ekosustava kao "Ustav sustava".  
* **Ključni KPI-jevi:** Skraćivanje trajanja građanskih i trgovačkih postupaka za 40%; eliminacija netransparentnih diskrecijskih imenovanja.  
* **Pravni temelj:** Zakon o sudovima; Zakon o sprječavanju sukoba interesa; Zakon o policijskim poslovima i ovlastima.

### **Sedam antikorupcijskih zabrana (Ustav sustava)**

1. **Nitko ne može kontrolirati cijeli sustav:** Razdvajanje ovlasti i kriptografska podjela administrativnih ključeva (k-of-n enkripcija).  
2. **Nitko ne može sam promijeniti kriterije:** Sve izmjene poslovnih pravila, bodovnih pragova i filtera zahtijevaju višestruko odobrenje neovisnih tijela.  
3. **Nitko ne može izbrisati zapis:** Audit trail je tehnički nepromjenjiv (append-only ledger zaštićen kriptografskim vremenskim žigom).  
4. **Nitko ne može imenovati svog nasljednika:** Imenovanja na ključne funkcije provode se kroz otvorene javne natječaje uz objektivno bodovanje mjerljivih referenci.  
5. **Nitko ne može koristiti javne podatke protiv građana izvan zakonske svrhe:** Striktna primjena GDPR-a, enkripcija upita i zabrana profiliranja građana bez sudskog naloga.  
6. **Svaka odluka mora imati trag:** Svaki upravni, financijski ili tehnički akt u sustavu mora sadržavati digitalni potpis, vremensku oznaku i pravnu osnovu.  
7. **Svaki sustav mora imati pravo provjeravati samoga sebe:** Periodična, automatizirana i vanjska penetracijska te revizijska ispitivanja integriteta podataka i algoritama.

## **Modul 6: Zdravstvo i socijalna skrb**

* **Problem:** Neefikasnost nabave uslijed postojanja 21 samostalne uprave županijskih ljekarni, 22 zavoda za javno zdravstvo, fragmentirane nabave lijekova i medicinskog potrošnog materijala te suboptimalna iskorištenost skupe medicinske dijagnostičke opreme (MRI/CT).  
* **Uzor:** Švedski centralizirani model nabave u zdravstvu i finski regionalni zdravstveni okruzi.  
* **Rješenje (JAVNO):** Uspostava 1 nacionalnog zavoda s 5 regionalnih centara, konsolidacija bolničkih kapaciteta unutar funkcionalnih regija, prelazak županijskih ljekarni na model magistra-koncesionara/vlasnika uz očuvanje dostupnosti u ruralnim krajevima.  
* **Rješenje (INTERNO):** Centralizirana javna nabava skupih lijekova i ugradbenog materijala na nacionalnoj razini s dinamičkim praćenjem zaliha i cjelodnevnom iskorištenošću CT/MRI uređaja (rad u dvije smjene i vikendom uz plaćanje osoblja po učinku).  
* **Ključni KPI-jevi:** Ušteda u sustavu zdravstva \>150 milijuna EUR godišnje \[PROCJENA\]; smanjenje lista čekanja za dijagnostiku za 50%.  
* **Pravni temelj:** Zakon o zdravstvenoj zaštiti; Zakon o obveznom zdravstvenom osiguranju; Zakon o ljekarništvu.

## **Modul 7: Obrazovanje, mladi i demografija**

* **Problem:** Izrazita administrativna rascjepkanost školske mreže (1.600–1.700 matičnih i područnih osnovnih i srednjih škola \[PROCJENA/OTVORENO\]), nedostatna povezanost strukovnog obrazovanja s tržištem rada te socijalne nejednakosti u pristupu školskoj prehrani i studentskim resursima.  
* **Uzor:** Estonski digitalni obrazovni sustav i njemačko-austrijski model dualnog strukovnog obrazovanja.  
* **Rješenje (JAVNO):** Formiranje regionalnih administrativno-računovodstvenih centara za rasterećenje ravnatelja i nastavnika od birokracije; stopostotno državno financirani nutritivno balansirani besplatni obroci; formalno dualno obrazovanje uz plaćenu praksu; strogi algoritamski bodovni sustav za studentske domove i stipendije.  
* **Rješenje (INTERNO):** Standardizacija kurikuluma digitalnih vještina i kritičkog razmišljanja; centralizirana platforma za dodjelu stipendija koja automatski korelira imovinski cenzus kućanstva s Poreznom upravom.  
* **Ključni KPI-jevi:** Povećanje zapošljivosti strukovnih kadrova u prvih 6 mjeseci na \>80%; uklanjanje gladi u školama (obuhvat 100% učenika); administrativno rasterećenje školskog osoblja za 30%.  
* **Pravni temelj:** Zakon o odgoju i obrazovanju u osnovnoj i srednjoj školi; Zakon o visokom obrazovanju i znanstvenoj djelatnosti.

## **Modul 8: Mediji i sloboda informiranja**

* **Problem:** Širenje netransparentnih sponzoriranih i dezinformacijskih sadržaja, netransparentno državno oglašavanje i netransparentna upotreba sintetičkih medija (AI generirani tekstovi, slike i video).  
* **Uzor:** Uredba (EU) 2024/1689 (EU AI Act), Europski akt o slobodi medija (EMFA) i britanski regulatorni okvir Ofcom.  
* **Rješenje (JAVNO):** Obvezno vizualno i metapodatkovno označavanje svih sadržaja generiranih umjetnom inteligencijom; transparentni registar stvarnih vlasnika medija i isplata iz javnog sektora; uspostava brzog izvansudskog mehanizma za ispravak dokazivih faktografskih laži.  
* **Rješenje (INTERNO):** Kriptografsko potpisivanje službenih izjava i priopćenja javnih tijela (Content Credentials / C2PA standard) radi sprječavanja deepfake manipulacija.  
* **Ključni KPI-jevi:** Potpuna transparentnost državnog oglašavanja (100% javnih sredstava vidljivo u realnom vremenu); suzbijanje manipulativnog političkog oglašavanja.  
* **Pravni temelj:** Zakon o medijima; Zakon o elektroničkim medijima; Uredba (EU) 2024/1689.

## **Modul 9: Javno dobro i tranzicijska pravda**

* **Problem:** Neadekvatno evidentirana javna imovina, dugotrajna i masovna bespravna gradnja u zaštićenim obalnim i šumskim područjima te nerazmjer imovine i prijavljenih prihoda pojedinaca bez pravnih posljedica.  
* **Uzor:** Talijanski sustav upravljanja državnom imovinom (Agenzia del Demanio) i austrijski katastar javnih dobara.  
* **Rješenje (JAVNO):** Izrada jedinstvenog javno dostupnog digitalnog Registra javnog dobra (šume, vode, pomorsko dobro, objekti); pokretanje jednokratnog programa dobrovoljnog povrata nelegalno stečene javne imovine u trajanju od 12 mjeseci (uz plaćanje penala i izbjegavanje kaznenog progona za blaže oblike).  
* **Rješenje (INTERNO):** Automatizirano križanje podataka Porezne uprave, zemljišnih knjiga i carine radi detekcije nerazmjera imovine i zakonitih primitaka većeg od 100.000 EUR.  
* **Ključni KPI-jevi:** Fiskalni povrat u proračun veći od 500 milijuna EUR jednokratno \[PROCJENA\]; sanacija i povrat u prvobitno stanje minimalno 70% devastiranog obalnog pojasa.  
* **Pravni temelj:** Zakon o upravljanju nekretninama i pokretninama u vlasništvu RH; Zakon o pomorskom dobru i morskim lukama.

## **Modul 10: Digitalna država i AI nadzor**

* **Problem:** Pretjerana upotreba fizičke dokumentacije i needitabilnih PDF skenova u upravnim tijelima; višekratno traženje istih dokumenata od građana; nedostatak neovisnog nadzora nad javnim algoritmima.  
* **Uzor:** Estonski ekosustav X-Road i finski AuroraAI program.  
* **Rješenje (JAVNO):** Implementacija integrirane aplikacije "Moja Država"; dosljedna primjena načela "Samo jednom" (Once-only principle) kojim se javnim tijelima zabranjuje traženje podataka koje država već posjeduje u registrima; objava svih javnih skupova podataka u formatima CSV/JSON.  
* **Rješenje (INTERNO):** Uspostava obveznog, neizbrisivog zapisa pristupa građanskim podacima (audit trail) — građanin dobiva automatsku notifikaciju svaki put kada službenik ili sustav otvori njegov dosje.  
* **Ključni KPI-jevi:** Više od 90% javnih upravnih usluga dostupno u cijelosti digitalnim putem; smanjenje čekanja na šalterima za 80%.  
* **Pravni temelj:** Zakon o državnoj informacijskoj infrastrukturi; Uredba (EU) 2024/1689.

## **Modul 11: Okoliš, energija i mikro-zajednice**

* **Problem:** Neadekvatna sljedivost opasnog i industrijskog otpada, niska stopa energetske samodostatnosti lokalnih zajednica, te izostanak sustavnih i kumulativnih mjerenja emisija u realnom vremenu (npr. industrijski pogoni i suspaljivanje: slučaj Koromačno/KOdeCO s primjedbama E-015, E-038, E-164, E-169, E-335, E-339, E-342, E-343, E-350 \[FAKT\]).  
* **Uzor:** Njemački sustav energetskih zadruga (Bürgerenergie) i sustav kontinuiranog praćenja emisija u industriji (CEMS).  
* **Rješenje (JAVNO):** Cjelovita digitalizacija tijeka otpada primjenom KBO identifikatora, GPS nadzora transportnih vozila i automatskih vaga; uvođenje sustava naplate prema stvarnom volumenu "Plati koliko baciš" (PAYT); pravno olakšavanje formiranja lokalnih energetskih zajednica s povlaštenim otkupom solarne energije.  
* **Rješenje (INTERNO):** Obveza ugradnje neovisnih CEMS sustava s javnim prijenosom podataka u stvarnom vremenu (1-minutni intervali) bez prava industrijskog operatera na filtriranje sirovih podataka.  
* **Ključni KPI-jevi:** 100% digitalna sljedivost opasnog otpada; smanjenje odlaganja miješanog komunalnog otpada za 40%; 100% otvoren pristup emisijskim podacima.  
* **Pravni temelj:** Zakon o gospodarenju otpadom; Zakon o obnovljivim izvorima energije i visokoučinkovitoj kogeneraciji; Zakon o zaštiti zraka.

## **Modul 12: Izravna demokracija i građanske skupštine**

* **Problem:** Ograničenost demokratske participacije na periodične izborne cikluse svake četiri godine; nedostatak strukturiranog prostora za informiranu građansku deliberaciju; visoki pragovi za lokalne referendume.  
* **Uzor:** Švicarski sustav lokalnih i kantonalnih referenduma te Irske građanske skupštine (Citizens' Assembly).  
* **Rješenje (JAVNO):** Uvođenje instituta Građanskih skupština sastavljenih od 100 nasumično, stratificirano odabranih građana za savjetovanje o strateškim zakonodavnim pitanjima; snižavanje praga za raspisivanje lokalnih referenduma; obvezno uvođenje participativnog budžetiranja (minimalno 10% kapitalnog proračuna JLS-a).  
* **Rješenje (INTERNO):** Digitalna platforma za sigurno e-glasovanje i e-peticije temeljena na kriptografskoj zaštiti i verifikaciji putem sustava e-Građani.  
* **Ključni KPI-jevi:** Povećanje povjerenja građana u javne institucije na \>60%; provedba minimalno 1 građanske skupštine godišnje na nacionalnoj razini.  
* **Pravni temelj:** Članak 1\. i 3\. Ustava RH; Zakon o referendumu i drugim oblicima osobnog sudjelovanja u obavljanju državne vlasti i lokalne i područne (regionalne) samouprave.

# **4\. Pravno ispravljeni i nomotehnički usklađeni prijedlozi zakonskih izmjena za Hrvatski sabor**

## **Nomotehnička i pravna napomena o usklađenosti**

U predloženim zakonskim tekstovima primijenjena su važeća nomotehnička pravila Hrvatskoga sabora:

* Ispravljene su terminološke i tiskarske pogreške iz ranijih skica.  
* Ažurirano je pozivanje na važeće akte Europske unije: umjesto ranije navođenih neprimjenjivih propisa, primijenjena je važeća Financijska uredba EU (Uredba (EU, Euratom) 2024/2509), Direktiva 2014/24/EU o javnoj nabavi, te Uredba (EU) 2024/1689 (EU AI Act).  
* Umjesto pravno neodrživih automatskih AI zabrana ili sankcija bez formalnog pravnog lijeka, predviđena je *privremena obustava postupka s obveznom ljudskom revizijom i pravom na žalbu*, čime su u cijelosti poštovana načela dvostupnosti, prava na pristup sudu i zaštite ustavnih prava (čl. 18\. i 19\. Ustava RH).

## **1\. Prijedlog Zakona o izmjeni i dopuni Zakona o javnoj nabavi (NN 120/16, 114/22)**

### **Članak 1\.**

U Zakonu o javnoj nabavi (»Narodne novine«, br. 120/16. i 114/22.), iza članka 441\. dodaje se članak 441.a koji glasi:

»Članak 441.a  
(1) Središnje tijelo nadležno za politiku javne nabave uspostavlja i održava Automatizirani sustav za forenzičku analizu i rano upozoravanje u javnoj nabavi (u daljnjem tekstu: Sustav).  
(2) Sustav kontinuirano i u realnom vremenu analizira podatke iz Elektroničkog oglasnika javne nabave primjenom matematičko-statističkih metoda i algoritamskih modela, uključujući osobito:

1. analizu distribucije vodećih znamenki u cijenama ponuda sukladno Benfordovom zakonu,  
2. analizu disperzije i informacijske gustoće ponuda primjenom Shannonovog indeksa raznolikosti,  
3. automatiziranu provjeru vlasničke, upravljačke i rodbinske povezanosti između članova stručnog povjerenstva za javnu nabavu, čelnika naručitelja i ponuditelja,  
4. detekciju sukcesivnog sklapanja ugovora čija je pojedinačna vrijednost neposredno ispod propisanih pragova za primjenu ovog Zakona (cijepanje nabave),  
5. kumulativnu vrijednost izmjena i dopuna (aneksa) ugovora koja prelazi 10% prvotne ugovorene vrijednosti.  
   (3) Ako Sustav na temelju kriterija iz stavka 2\. ovoga članka detektira visok stupanj rizika od nepravilnosti ili povrede načela tržišnog natjecanja, postupak javne nabave privremeno se obustavlja po sili zakona na rok od najduže 15 dana.  
   (4) Obavijest o privremenoj obustavi bez odgode se dostavlja naručitelju i Državnoj komisiji za kontrolu postupaka javne nabave (u daljnjem tekstu: Državna komisija).  
   (5) Ovlašteni državni revizor ili stručni djelatnik Državne komisije dužan je u roku iz stavka 3\. ovoga članka provesti stručnu ljudsku reviziju nalaza Sustava, donijeti obrazloženi zaključak o nastavku postupka ili pokrenuti postupak nadzora.  
   (6) Protiv zaključka Državne komisije iz stavka 5\. ovoga članka kojim se nalažu korektivne mjere ponuditelj i naručitelj imaju pravo pokrenuti upravni spor pred Visokim upravnim sudom Republike Hrvatske.«

## **2\. Prijedlog Zakona o izmjeni i dopuni Zakona o lokalnoj i područnoj (regionalnoj) samoupravi (NN 33/01, 60/01, 129/05, 109/07, 125/08, 36/09, 150/11, 144/12, 19/13, 137/15, 123/17, 98/19, 144/20)**

### **Članak 1\.**

U Zakonu o lokalnoj i područnoj (regionalnoj) samoupravi (»Narodne novine«, br. 33/01., 60/01., 129/05., 109/07., 125/08., 36/09., 150/11., 144/12., 19/13., 137/15., 123/17., 98/19. i 144/20.), iza članka 17\. dodaje se članak 17.a koji glasi:

»Članak 17.a  
(1) Općine koje prema službenim rezultatima posljednjeg provedenog popisa stanovništva imaju manje od 5.000 stanovnika dužne su poslove opće uprave, pravne službe, javne nabave, prostornog planiranja, proračunskog računovodstva i komunalnog redarstva obavljati putem zajedničkog upravnog odjela ili zajedničke službe uspostavljene s jednom ili više susjednih jedinica lokalne samouprave.  
(2) Sporazumom o osnivanju zajedničkog upravnog odjela ili službe uređuje se način financiranja, upravljanja i snošenja odgovornosti, pri čemu se rashodi za zaposlene dijele razmjerno broju stanovnika pojedine općine.  
(3) Provedba stavka 1\. ovoga članka ni na koji način ne utječe na pravni status, teritorijalne granice, postojanje općinskog načelnika niti na ovlasti općinskog vijeća zajamčene člankom 128\. Ustava Republike Hrvatske.  
(4) Općine iz stavka 1\. ovoga članka dužne su uskladiti svoje poslovanje i sklopiti sporazume iz stavka 2\. ovoga članka najkasnije u roku od 36 mjeseci od dana stupanja na snagu ovoga Zakona.  
(5) Za jedinice lokalne samouprave koje ne ispune obvezu u roku iz stavka 4\. ovoga članka, ministarstvo nadležno za poslove lokalne samouprave privremeno obustavlja isplatu sredstava fiskalnog izravnanja iz državnog proračuna do ispunjenja zakonske obveze.«

## **3\. Prijedlog Zakona o izmjeni i dopuni Zakona o regionalnom razvoju RH (NN 147/14, 123/17, 118/18)**

### **Članak 1\.**

U Zakonu o regionalnom razvoju Republike Hrvatske (»Narodne novine«, br. 147/14., 123/17. i 118/18.), iza članka 25\. dodaje se članak 25.a koji glasi:

»Članak 25.a  
(1) Radi osiguranja učinkovitog povlačenja sredstava iz fondova Europske unije i racionalizacije javnih rashoda, regionalni koordinatori ustrojavaju se isključivo na razini statističkih regija druge razine (NUTS 2), u pravilu kao jedna središnja agencija za područje pojedine regije.  
(2) Postojeće razvojne agencije osnovane na razini jedinica područne (regionalne) samouprave preoblikuju se u regionalne podružnice ili savjetodavne točke (SPOT točke) regionalnih koordinatora iz stavka 1\. ovoga članka.  
(3) Ukupni administrativni i operativni troškovi poslovanja regionalnih koordinatora ne smiju prelaziti 3% ukupne alokacije operativnih programa kojima to tijelo koordinira.  
(4) Financijska sredstva ušteđena smanjenjem broja pravnih subjekata, upravnih vijeća i rukovodećih radnih mjesta namjenski se usmjeravaju u programe bespovratnih potpora i mikro-kredita za male i srednje poduzetnike te obiteljska poljoprivredna gospodarstva s područja dotične NUTS 2 regije.«

## **4\. Prijedlog Zakona o izmjeni i dopuni Zakona o zdravstvenoj zaštiti (NN 100/18, 125/19, 147/20, 119/22, 156/22, 33/23)**

### **Članak 1\.**

U Zakonu o zdravstvenoj zaštiti (»Narodne novine«, br. 100/18., 125/19., 147/20., 119/22., 156/22. i 33/23.), članak 115\. mijenja se i glasi:

»Članak 115\.  
(1) Djelatnost javnog zdravstva na teritoriju Republike Hrvatske obavlja Hrvatski zavod za javno zdravstvo kao jedinstvena nacionalna javna zdravstvena ustanova.  
(2) Hrvatski zavod za javno zdravstvo poslove iz svoje nadležnosti obavlja neposredno u sjedištu te putem pet regionalnih centara: Regionalni centar Središnja Hrvatska (Zagreb), Regionalni centar Jadranska Hrvatska \- Jug (Split), Regionalni centar Jadranska Hrvatska \- Sjever (Rijeka), Regionalni centar Istočna Hrvatska (Osijek) i Regionalni centar Sjeverna Hrvatska (Varaždin).  
(3) Dosadašnji županijski zavodi za javno zdravstvo danom primjene ovoga Zakona pripajaju se Hrvatskom zavodu za javno zdravstvo i nastavljaju raditi kao područne ispostave i laboratoriji odgovarajućeg regionalnog centra iz stavka 2\. ovoga članka.  
(4) Pripajanjem iz stavka 3\. ovoga članka ne ukidaju se terenske ispostave, mikrobiološki niti epidemiološki laboratoriji na razini županija, a zdravstveni i nezdravstveni radnici u neposrednom pružanju zdravstvene zaštite zadržavaju svoja radna mjesta i prava iz radnog odnosa.«

## **5\. Prijedlog Zakona o dopunama Zakona o prostornom uređenju (NN 153/13, 65/17, 114/18, 39/19, 98/19, 67/23) i Zakona o zaštiti okoliša (NN 80/13, 153/13, 78/15, 12/18, 118/18)**

### **Članak 1\.**

U Zakonu o prostornom uređenju (»Narodne novine«, br. 153/13., 65/17., 114/18., 39/19., 98/19. i 67/23.), iza članka 56\. dodaje se članak 56.a koji glasi:

»Članak 56.a  
(1) Svakom prijedlogu prostornog plana, njegovih izmjena i dopuna, kao i zahtjevu za izdavanje lokacijske dozvole za zahvate s bruto razvijenom građevinskom površinom većom od 2.000 m², obvezno se prilaže Elaborat javnog tereta.  
(2) Elaboratom javnog tereta utvrđuje se utjecaj planiranog zahvata na kapacitete postojeće prometne, vodoopskrbne, odvodne, energetske i društvene infrastrukture (vrtići, osnovne škole, primarna zdravstvena zaštita).  
(3) Nadležno tijelo odbit će izdavanje dozvole ili usvajanje plana ako Elaborat javnog tereta utvrdi da bi realizacija zahvata dovela do iskorištenosti bilo kojeg segmenta komunalne ili prometne mreže iznad 85% njezina projektiranog vršnog kapaciteta, osim ako investitor o vlastitom trošku ne osigura istovremeno proširenje nedostajuće infrastrukture.  
(4) Svi planirani i odobreni zahvati na infrastrukturnim linijskim građevinama obvezno se unose u Jedinstveni digitalni katastar planiranih radova. Zabranjeno je izvođenje radova prekopavanja novoasfaltiranih i saniranih kolnika unutar 60 mjeseci od dana njihova dovršetka, osim u slučaju otklanjanja posljedica više sile i izvanrednih havarija.«

### **Članak 2\.**

U Zakonu o zaštiti okoliša (»Narodne novine«, br. 80/13., 153/13., 78/15., 12/18. i 118/18.), iza članka 64\. dodaje se članak 64.a koji glasi:

»Članak 64.a  
(1) Postupak strateške procjene utjecaja na okoliš (SPUO) obvezan je za sve sukcesivne izmjene i dopune prostornih planova ako zbroj pojedinačnih površina prenamijenjenih u građevinsku, proizvodnu ili industrijsku namjenu unutar razdoblja od 24 uzastopna mjeseca prelazi 5% ukupne površine obuhvaćene važećim osnovnim prostornim planom.  
(2) Zabranjeno je cjepkanje obuhvata prostornoplanskih izmjena radi izbjegavanja provedbe strateške procjene ili ocjene o potrebi strateške procjene utjecaja na okoliš.«

---

## **Obrazloženje**

### **I. Razlozi za donošenje zakona**

Predloženi paket zakonskih izmjena adresira ključne strukturne slabosti javnog sektora Republike Hrvatske: preveliku administrativnu rascjepkanost, multipliciranje agencijskih i upravnih tijela s paralelnim nadležnostima, rizik od netransparentnosti u javnoj nabavi te stihijsko prostorno planiranje koje ne prati infrastrukturne kapacitete.

Usklađivanjem operativnih procesa i primjenom suvremenih analitičkih metoda postiže se viši stupanj pravne sigurnosti, racionalnost trošenja proračunskih sredstava te dosljedna zaštita javnog dobra i prostora kao temeljnog nacionalnog resursa.

### **II. Procjena financijskih učinaka na proračun**

1. **Modul 1 (Zajednička administracija općina):** Procjenjuje se prosječna godišnja ušteda od 120.000 do 180.000 EUR po općini \[PROCJENA\], što na razini obuhvaćenih općina donosi oslobađanje 30 do 45 milijuna EUR za kapitalne i razvojne projekte.  
2. **Modul 2 i 6 (Konsolidacija agencija, ljekarni i zavoda):** Smanjenjem upravljačkih tijela, objedinjavanjem administracije i centraliziranjem nabava procjenjuje se izravna fiskalna ušteda veća od 510 milijuna EUR na godišnjoj razini \[PROCJENA\].  
3. **Modul 3 (Forenzika i javna nabava):** Ranim otkrivanjem neopravdanih aneksa i kartelnih udruživanja procjenjuje se minimalni učinak od preko 300 milijuna EUR godišnje \[PROCJENA\].  
4. **Ukupni procijenjeni učinak:** Provedba predloženih mjera donosi kumulativno fiskalno rasterećenje veće od 960 milijuna EUR godišnje, uz jednokratni potencijal povrata javnih sredstava iz Modula 9 u iznosu većem od 500 milijuna EUR \[PROCJENA\].

### **III. Usklađenost s pravnom stečevinom Europske unije**

Predloženi zakonski akti u potpunosti su usklađeni s temeljnim pravnim poretkom EU:

* Zakon o javnoj nabavi izravno implementira načela Direktive 2014/24/EU i Financijske uredbe (EU, Euratom) 2024/2509.  
* Sustav ranog upozoravanja i automatiziranog nadzora koncipiran je u punom suglasju s Uredbom (EU) 2024/1689 (EU AI Act), osiguravajući da visokorizični analitički sustavi uvijek podliježu konačnoj ljudskoj verifikaciji (*human-in-the-loop*).  
* Odredbe o prostornom planiranju i zaštiti okoliša u cijelosti slijede Direktivu 2001/42/EZ o strateškoj procjeni utjecaja na okoliš (SEA Direktiva).

### **IV. Prijelazne i završne odredbe**

1. Tijela državne uprave, jedinice lokalne i područne (regionalne) samouprave te javne ustanove obuhvaćene ovim paketom dužne su uskladiti svoje statute, pravilnike o unutarnjem redu i opće akte u roku od 12 do 36 mjeseci od dana stupanja na snagu ovih zakona.  
2. Ovi zakoni stupaju na snagu osmoga dana od dana objave u »Narodnim novinama«.

# **5\. Roadmap provedbe (2027.–2028.)**

| Faza | Rok | Ključne aktivnosti |
| :---- | :---- | :---- |
| Faza 1: Javna rasprava | Q1 2027 | Objava HR360\_KOSTUR\_v1.0.md, prikupljanje komentara struke i građana |
| Faza 2: Pravna verifikacija | Q2 2027 | Nomotehnička i ustavna analiza zakonskih prijedloga |
| Faza 3: Pilot | Q3 2027 | Istra / Labinština i Koprivničko-križevačka županija (Moduli 1–4) |
| Faza 4: Podnošenje Saboru | Q4 2027 | Zakonski paket i građanska inicijativa |
| Faza 5: Nadzor | Q1 2028+ | Javni dashboard i godišnja rasprava o učinku |

