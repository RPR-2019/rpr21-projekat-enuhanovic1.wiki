# Tema: "Sistem za upravljanje ljudskim resursima kompanije (HRM)"
## Pitanja:
1. Zahtijeva li ova aplikacija autorizovani pristup, to jest traži li se od korisnika login? Ako se traži, koje informacije je potrebno unijeti (je li dovoljno korisničko ime i šifra)?
1. Je li moguća registracija novih korisnika? Ako je moguća, koje je informacije potrebno unijeti za registraciju?
1. Da li se korisniku omogućava da kreira kompaniju i puni je podacima, ili su podaci o kompaniji predefinirani na nekom mjestu? Da li je za kompaniju definirana hijerarhija uposlenika, odjeli, poslovi, lokacija? Mogu li se po potrebi neki poslovi i odjeli dodavati ili ukidati?
1. Šta je potrebno znati za jednog uposlenika kompanije, je li to naprimjer ime, prezime, telefon, ili još nešto?
1. Da li je potrebno rasporediti uposlenike po odjelima? Može li jedan uposlenik raditi u više odjela? Ima li odjel jednog ili više menadžera (zamjenici menadžera)?
1. Da li je potrebno implementirati funkcionalnost promjene odjela uposlenika? Treba li promjenu onemogućiti u nekim situacijama (naprimjer da tim činom broj zaposlenih u određenom odjelu padne ispod minimuma)?
1. Da li je potrebno rasporediti uposlenike po poslovima? Može li jedan uposlenik raditi više poslova?
1. Da li je potrebno implementirati funkcionalnost promjene posla uposlenika? Treba li promjenu onemogućiti u nekim situacijama?
1. Treba li omogućiti unapređenje uposlenika?
1. Treba li se bilježiti historija rada uposlenika (staž, vrijeme provedeno na određenoj poziciji)? Treba li omogućiti korisniku uvid u te informacije?
1. Da li je potrebno planirati radno vrijeme za uposlenike, raspoređivati ih po smjenama?
1. Treba li omogućiti korisniku da dodijeli neki posao određenim uposlenicima? Da li se takav neki posao može dodijeliti samo uposlenicima sa odgovarajućim kvalifikacijama i iskustvom?
1. Da li je potrebno pratiti koliko vremena treba uposleniku da obavi zadani posao?
1. Bilježe li se bolovanja, slobodni dani, itd?
1. Da li je potrebno implementirati funkcionalnost zapošljavanja kandidata? Na osnovu kojih kriterija se odlučuje koji će kandidati biti zaposleni?
1. Da li je potrebno implementirati funkcionalnost davanja otkaza uposlenicima? Pod kojim okolnostima će uposlenik biti otpušten? Treba li onemogućiti pokušaj davanja otkaza određenim uposlenicima? Može li se odabrati više uposlenika koji će biti otpušteni u isto vrijeme?
1. Šta sve utiče na platu (je li to naprimjer broj radnih sati, pozicija)? Obračunava li se porez na platu? Da li se plata isplaćuje sedmično, mjesečno, po obavljenom poslu/projektu, ili po nekom drugom kriteriju?
1. Treba li omogućiti korisniku ručnu isplatu plate uposlenicima ili se to treba vršiti automatski?
1. Treba li omogućiti korisniku povećanje ili smanjenje plate uposlenicima? Treba li za tu svrhu unijeti novčani iznos ili procent? Postoji li neki limit do kojeg se plata može povećavati/smanjivati?
1. Treba li omogućiti davanje izvještaja korisniku? Kakve vrste izvještaja se mogu dati, i kakve informacije trebaju sadržavati?

## Odgovori:
1. Ova aplikacija zahtijeva autorizovani pristup. Dovoljno je unijeti korisničko ime i lozinku.
2. Postoje dvije vrste korisnika, korisnik koji ima ulogu HR-a i uposlenici kompanije. HR ne treba imati mogućnost registracije. Njemu se na samom početku rada trebaju dati pristupni podaci. Ostali uposlenici se mogu registrovati, kako bi preko ovog sistema mogli tražiti slobodne dane, otvarati bolovnje i slično. 
3. HR je taj koji popunjava informacije. On kreira odjele, dodaje uposlenike i sve ostale potrebne informacije. Kako je moguće dodavati odjele i poslove, tako ih je moguće brisati i ažurirati.
4. Potrebno je imati neke lične informacije, poput imena, prezimena, datuma rođenja, datuma zaposlenja, adrese stanovanja, kontakt podatke i sl.
5. Jedan radnik može raditi u samo jednom odjelu i jedan odjel ima samo jednog menadžera.
6. Recimo da svaki odjel ima specificiranu početnu platu ili neke slične informacije. Tada je moguće editovati odjel da se te informacije mijenjaju i u skladu s tim da se ažuriraju podaci o uposlenicima. Moguće je mijenjati naziv odjela, njegovog menadžera itd.
7. Jedan uposlenik može raditi više poslova.
8. Omogućite promjenu posla uposlenika. Ne postoji nikakva ograničenja prilikom te promjene.
9. Da, neka svaki odjel ima određenu hijerarhiju (npr. 3 moguće pozicije koje se kreću od najniže, sa najnižom platom, do najviše). Funkcionalnost unaprijeđena uposlenika bi uposlenika prebacila na višu poziciju u odnosu na kojoj je trenutno.
10. Historija uposlenika se može bilježiti i to na način da se čuvaju informacije o pozicijama koje je uposlenik mijenjao u toku svog rada, kao i vremenski periodi za te angažmane.
11. Ne.
12. HR doda uposlenika u određeni odjel, a taj odjel ima već predefinisane poslove. Nakon toga se može odrediti konkretan posao za uposlenika.
13. Ne.
14. Da, takvi dani se bilježe i odobravaju. Uposlenik zatraži slobodan dan ili bolovanje, a onda HR šalje informaciju da li je to odobreno ili ne.
15. Ukoliko želite aplikacija može imati dio koji služi za bilježenje intervjua i potencijalnih uposlenika. Tu bi se nalazile informacije o tome u koliko sati i kojeg datuma HR ima intervju. Neke informacije o kandidatu bi dobro došle. Možda i do kojeg se koraka došla u tom procesu zapošljavanja (hr interview, tech interview, offer i sl.). Može se bilježiti da li je intervju završen.
16. Možete dodati funkcionanost prekida ugovora sa nekim uposlenikom (== otkaz). Nakon toga tog uposlenika prebacujete u arhivirane uposlenike.
17. Možete definisati kolika je dnevnica za svaki posao u svakom odjelu i na osnovu broja dana odrediti platu za uposlenika. Tu možete uračunati da li je bilo slobodnih dana i bolovanja. Slobodni dani se odbijaju od ukupne plate, a bolovanje se računa kao 80% dnevnice.
18. Uposlenik npr. može vidjeti svoju platnu listu (u vidu izvještaja) za zadnjih godinu dana i to je sve što se tiče plate.
19. Plata se mijenja sa promjenom odjela ili posla. Na nju utječu i slobodni dani i bolovanja. (Usput, treba definisati i koliko koji odjel dozvoljava slobodnih dana)
20. Treba omogućiti kreiranje izvještaja za platne liste uposlenika. Tu funkcionalnost imaju samo uposlenici. 