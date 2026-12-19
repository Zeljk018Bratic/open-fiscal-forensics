Tehnička specifikacija sustava HRVATSKA 360


1. Pregled arhitekture

Sustav HRVATSKA 360 spaja dva forenzička toka u jedinstveni, deterministički sustav nadzora:
1. Fizički i okolišni sloj (Dosje Koromačno): podaci o emisijama, gospodarenju otpadom, prostornim planovima, SPUO odlukama i koncesijama.
2. Financijski i institucionalni sloj (Open Fiscal Forensics): podaci o javnoj nabavi, transakcijama > 5.000 EUR, aneksima ugovora, vlasničkim strukturama i učinku javnih funkcija.
Cilj integracije je automatsko unakrsno povezivanje fizičkog zahvata u prostoru s financijskim tragom i zakonskom procedurom.

2. Podatkovni cjevovod (Data Pipeline)


Faza 1: Prikupljanje i normalizacija (Ingestion)

• Izvori: Elektronički oglasnik javne nabave (EOJN), registri proračuna JLP(R)S, prostorni planovi (ISPU), okolišne dozvole, podaci o mjerenju emisija i službeni akti (URBROJ).
• Format: Svi ulazni dokumenti pretvaraju se u strojno čitljive formate (CSV, JSON, GeoJSON) uz očuvanje izvornog PDF/XML dokumenta.

Faza 2: Kriptografski integritet (Hashing & Ledger)

• Svaki dokument, ugovor ili mjerenje dobiva SHA-256 hash u trenutku unosa.
• Svaka tvrdnja unutar sustava automatski nosi metapodatke: ID_DOKUMENTA, URBROJ, DATUM, SHA256_HASH i klasifikacijsku oznaku (FAKT, TVRDNJA, INDIKACIJA, OTVORENO).
• Time se sprječava naknadno brisanje ili izmjena službenih tragova („sustav bez skrivenih vrata“).

Faza 3: Analitički i forenzički motor (Forensic Engine)

Sustav izvršava determinističke algoritme bez ljudske intervencije:
• Benfordova analiza: Provjera distribucije prvih znamenki u financijskim izvješćima i troškovnicima javnih poduzeća radi detekcije umjetno prilagođenih iznosa.
• Shannonov indeks entropije: Mjerenje koncentracije javnih rashoda po dobavljačima (detekcija skrivenih monopola).
• Detektor cijepanja nabave: Grupiranje ugovora ispod zakonskog praga (ZJN 2016) prema istom OIB-u dobavljača, CPV oznaci i vremenskom okviru.
• Prostorno-okolišni korelator: Usporedba prostornih zahvata (> 10 ha) s postojanjem valjanog SPUO-a i infrastrukturnim kapacitetima („Jedan koridor — jedan zahvat“).

Faza 4: Semafor i AI filter (Alerting & Governance)

• Semafor ugovora:
	• 🟢 Zeleno: Ugovor unutar proračuna, proveden otvoreni postupak, potpuna dokumentacija.
	• 🟡 Žuto: Aneks ugovora do 10 %, nabava ispod praga blizu godišnjeg limita.
	• 🔴 Crveno: Aneks > 10 %, prekoračenje godišnjeg limita po subjektu, izostanak obveznog SPUO-a ili statistička anomalija (Benford/Shannon).
• AI filter: Služi isključivo za klasifikaciju dokumenata, izdvajanje entiteta i pripremu nacrta prijava. AI nema ovlast donošenja presuda; svaki izlaz zahtijeva ljudsku verifikaciju primarnog FAKT dokaza.

3. Povezanost s 12 modula sustava

• Moduli 1, 2, 6, 7 (Uprava, Agencije, Zdravstvo, Obrazovanje): Povezani putem Kartice učinka (mjerljivi KPI-jevi) i konsolidiranih registara nabave.
• Moduli 3, 5, 9 (Forenzika novca, Pravosuđe, Javno dobro): Izravno naslonjeni na Hash-registar i Semafor ugovora.
• Moduli 4, 11 (Prostor i Okoliš): Izravno koriste metodologiju Dosjea Koromačno (praćenje tokova otpada, emisija i SPUO akata).
• Moduli 8, 10, 12 (Mediji, Digitalna država, Građanske skupštine): Javno sučelje (Moja Država) koje građanima, novinarima i nasumično odabranim skupštinama servira provjerene FAKT podatke bez posrednika.
