Kako doprinijeti projektu HRVATSKA 360

Dobrodošli u otvorenu arhitekturu sustava HRVATSKA 360 (Open Fiscal Forensics + Dosje Koromačno). Ovaj projekt nije stranačka platforma i ne počiva na autoritetu pojedinca, već na provjerljivim podacima, otvorenom kodu i zakonskoj preciznosti.

1. Zlatno pravilo: Forenzička disciplina

Svaki doprinos (analiza, prijedlog zakonske izmjene, novi podatak ili kod) mora poštovati četiri razine klasifikacije:
1. [FAKT] — Potvrđeno primarnim službenim izvorom (Zakon, Narodne novine, URBROJ, EOJN zapis, službeni katastar) uz priloženi SHA-256 hash dokumenta.
2. [TVRDNJA] — Logički zaključak izveden iz više FAKT podataka, ali bez izravnog službenog akta koji ga potvrđuje.
3. [INDIKACIJA] — Matematički ili proceduralni obrazac (npr. odstupanje po Benfordovom zakonu ili ponavljanje istog dobavljača ispod praga) koji zahtijeva daljnju istragu.
4. [OTVORENO] — Nacrt, prijedlog reforme ili nedovršeni pravni članak otvoren za stručnu i javnu raspravu.
Stroga zabrana pripisivanja namjere: U dokumentaciji opisujemo isključivo mehanizme, propuste i brojke. Ne koristimo klevetničke kvalifikacije niti nagađamo o osobnim motivima aktera.

2. Područja doprinosa

• Pravna analiza (Modul 5 i Sabor paket): Popunjavanje oznaka [OTVORENO] točnim člancima postojećih zakona (ZJN 2016, Zakon o prostornom uređenju, Zakon o sprječavanju sukoba interesa itd.).
• Podatkovni inženjering i kod: Razvoj parsera za javne registre, unaprjeđenje algoritama za Benfordovu i Shannonovu analizu te vizualizacija Semafora ugovora.
• Terenska forenzika (Dosje Koromačno model): Prikupljanje javno dostupnih okolišnih dozvola, prostornih planova i odluka o SPUO na lokalnoj razini.
• Recenzija modula (1–12): Kvantitativna provjera izračuna ušteda i indikatora učinka.

3. Postupak slanja doprinosa (Pull Request)

1. Forkajte repozitorij i kreirajte novu granu (feature/naziv-modula ili law/naziv-zakona).
2. Ne učitavajte osobne podatke građana (GDPR) — objavljuju se isključivo podaci javnih dužnosnika u okviru obnašanja dužnosti, pravnih osoba i službenih akata.
3. Svaki novi dokument u mapi /dokazi mora sadržavati izvorni naziv, datum preuzimanja i generirani SHA-256 hash.
4. Otvorite Pull Request s jasnim opisom što se mijenja i kojom klasifikacijom (FAKT / OTVORENO) je doprinos označen.

4. Licenciranje (Open Source Governance)

Kako bi sustav nadživio svog tvorca i ostao trajno javno dobro, primjenjuje se dvojno otvoreno licenciranje:
• Izvorni kod i algoritmi: licencirani pod MIT / GNU AGPLv3 licencom (slobodno korištenje, uvid i nadogradnja uz obvezu da sve izvedene verzije za javni nadzor ostanu otvorenog koda).
• Tekstovi povelje, moduli i forenzičke analize: licencirani pod Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) licencom.
Istina ne treba vođu — potrebni su joj otvoreni kod i provjerljivi dokazi.
