<br>
<br>
<br> 
<br>
<br>
<br>
<br>
<br> 
<br>
<br>
<h1 align="center">
Specifikacija softverskih zahtjeva <br> za <br> Sustav za praćenje narudžbi u studentskom restoranu
</h1>
<br>
<br>
<br> 
<br>
<br>
<br>
<br>
<br> 
<br>
<br>
<br>
<br>
<br> 
<br>
<br>
<br>
<br>
<br>
<p align="right">  
Kolegij: Programsko inženjerstvo
<p align="right">  
Akademska godina: 2023./2024.
<p align="right">  
Autor: Luka Sandalj
<p align="right">  
Datum: 23.03.2024.

## 1. UVOD

### 1.1 Svrha
Ovaj SRS dokument ima svrhu da na jednom mjestu članovi razvojnog tima koji će raditi na razvoju i modeliranju softvera specifikacije funkcionalnih zahtjeva imaju sve potrebne podatke i funkcionalnosti. Također, uz pomoć ovog dokumenta tim će moći razumijeti kakva će tražena aplikacija biti i što sustav odnosno proizvod treba izvršavati, ondosno koja mu je svrha. Koristit će se kao alat za planiranje i razvoj sekvenci posla. SVe ukupno ova dokumentacija daje opis strukture i i funkcionalnosti budućeg sustava.
### 1.2 Opseg
Rate IT je potpuno novo softversko rješenje, dizajnirano da olakša proces naručivanja i recenziranja hrane u studentskom restoranu. Također će omogućiti osoblju restorana da učinkovito upravlja narudžbama i pruži bolju uslugu korisnicima. Očekuje se da će Rate IT aplikacija donijeti niz dobrobiti i unaprjeđenja, uključujući smanjenje vremena čekanja za korisnike, poboljšanu koordinaciju između osoblja restorana, povećanu efikasnost u isporuci narudžbi te poboljšano zadovoljstvo korisnika.
### 1.3 Definicije, akronimi i skraćenice
* **Interoperabilnost** - Sposobnost sustava, postrojbi ili snaga za pružanje i primanje usluga od drugih sustava, postrojbi ili snaga, te uporaba tako razmijenjenih usluga za učinkovito međusobno djelovanje
* **ISSP** – Informacijski sustav studentskih prava
* **GDPR** – General Data Protection Regulation (opća uredba o zaštiti podataka) 
* **SCVŽ** – Studentski centar Varaždin
* **X-ica** - Identifikacijski dokument kojim se dokazuje status studenta
* **à la carte** - izbor jela s jelovnika od strane gosta


### 1.4. Reference
1. IEEE 830-198 SRS
2. Poveznica na web-stranicu SCVŽ-a: [https://www.scvz.unizg.hr/](https://www.scvz.unizg.hr/)
3. Poveznica na web-stranicu ISSP-a: [https://issp.srce.hr/](https://issp.srce.hr/)  
4. Dokument opisa korisničkih zahtjeva


### 1.5. Struktura dokumenta
Dokument je strukturiran i raspodijeljen na 5 poglavlja, poćevši redom prvo od uvoda, opčenitog opisa, poglavlja vezanih uz specificiranje funkcionalnih i nefunkcionalnih zahtjeva, te u zadnjem poglavlju opisa i prikaza sučelja aplikacije, odnosno prikaza skica zaslona.
## 2. OPĆENITI OPIS

### 2.1. Perspektiva proizvoda
Naše rješenje je samostalno, ali je u izravnoj interakciji sa Studentskim centrom Varaždin. Korist od ove aplikacije imaju svi studenti koji pohađaju varaždinske fakultete ili posječuju varaždinski restoran. Prema funkcionalnostima slične aplikacije našem proizvodu su aplikacij za naručivanje hrane poput Glova ili Bolta, ali imaju različitu ciljanu skupinu i u funkcioniraju u partnerskim odnosima s drugim restoranima, dok bi varaždinski restoran imao samostalnu aplikaciju za svoju menzu. Aplikacija je namjenjena za dvije vrste korisnika, studente koji mogu naručivat hranu preko mobitela, recenzirati ju, te sakupljati bodove za popust i zaposlenike studentskog restorana koji imaju mogućnost stvaranja kataloga i ponude, te pračenje zahtjeva, recenzija i komentara vezanu uz hranu koju nude sve u svrhu povečavanja kvalitete pružene usluge. Također, studentski restoran će na zahtjev SCVŽ-a izrađivati statističke izvještaje o najpopularnijoj hrani, najlošijoj hrani i vremenskom peridou potrebnom za pripremu različitih jela. Ime aplikacije je Rate IT.
### 2.2. Funkcije proizvoda
Budući korisnici aplikacije će imati mogućnost korištenja usluga koji će raditi uz pomoće **sljedećih funkcija**:
* Studenti imaju mogućnost recenziranje hrane 
* Studenti imaju mogućnost opcionalnog davanja komentara za određeno jelo  
* Studenti imaju mogućnost prikupljanja poklon bodova u svrhu nagrađivanja kuponima 
* Studenti imaju mogućnost naručivanja hrane putem aplikacije 
* Studenti imaju mogućnost pračenja statusa narudžbe 
* Studentima imaju opciju prijave u aplikaciju pomoću x-ice ili JMBAG-a i unaprijed zadane lozinke 
* Zaposlenici imaju uvid najpopularnijih jela za taj dan/tjedan/mjesec 
* Zaposlenici mogu pregledavati izvještaje o brzini pripreme hrane 
* Zaposlenici imaju mogućnost unosa jela u sustav 
* Zaposlenici imaju mogućnost definiranje kataloga svih dostupnih jela 
### 2.3. Karakteristike korisnika
Softversko rješenje, odnosno aplikacija će biti najmjenjena dvijema grupama korsnika, a to su zaposlenici studnentsko restorana u skolpu SCVŽ-a i studenti. Specifičnije grupa zaposlenici se odnosi na osoblje na blagajni, kuhare i ostalo osbolje koje ćini tim zaposlenika studentskog restorana. Zaposlenici će imati mogućnost pregleda svih komentara i recenzija jela, uređivanje i pregled statusa narudžbi, prikaz samih narudžbi, te modeliranje i upravljanje ponudom jela i menija. Studenti će imati mogućnost naručivanja, recenziranja i komentiranja jela, te samo narudžbu à la carte jela putem mobilne aplikacije. Također studenti će imati pristup prikazu isključivo svojih poklon bodova i kupona.
### 2.4. Ograničenja
Na razvoj softverskog rješenja mogu ograničavajuće djelovati nekoliko aspekta sa zakonske i hradverske strane. Prema zakonskoj regulativi treba se poštovati GDPR odredbe svakog studenta, te pažljivo i sigurno pohranjivati podatke studenata kako ne bi došlo do zlouporabe  i curenja povjerljivih informacija, te kvalitetnom sigurnošću i izgradnjom softvera se može postići potpuna anonimnost korisnika prilikom izražavanja svojeg mišljenja putem recenzija i ostavljanja komentara. Sa hardverskog pogleda ograničavajuća može biti tehnička opremljenost studentskog restorana i računalnih uređaja kojima upravljaju zaposlenici studentsko restorana, te ukoliko su oni u korak sa razvojem tehnologije ova stavka nebi trebala predstavljati veliko ograničenje.  
### 2.5. Pretpostavke i ovisnosti
U budućnosti se sam softver neće mnogo izmjenjivati, te jedina iznimka koja bi mogla uzorkovati promjene je da se studentska x-ica u potpunosti digitalizira. Takva okolnost bih mogla dovesti do potrebe za promjenom funkcionalnosti skeniranja x-ice prilikom prijave u aplikaciju, te bi u tom slučaju ta funkcionalnost postala bespotrebna i ukidala bi se.
### 2.6.Ostalo
Nema identificiranih ostalih aspekata problemske domene.
## 3. FUNKCIONALNI ZAHTJEVI

Identifikator | Zahtjev za recenzijom 
-| -
**Zahtjev** | Sustav će omogućiti studentima ocjenjivanje hrane i ostavljanje recenzija 
**Obrazloženje** | Zahtjev postoji u svrhu poboljšavanja hrane u studenskom restoranu, te kao takav studentima omogućuje efikasan i efektivan način davanja povratnih informacija studentskom restoranu i zaposlenicima o isporučenoj hrani u obliku ocjena od 1 do 5 koje se temelje prema okusu i količini dobivene hrane
**Način provjere** | Ostavljanje recenzije se provjerava pregledom narudzbi i imali ta narudzba ocjenu studenta
**Prioritet [1-5]** | 1
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za komentare
-| -
**Zahtjev** | Sustav će omogućiti  studentima davanje komentara za određeno jelo
**Obrazloženje** | Aplikacija će omogućiti studentima davanje komentara za određeno jelo u svrhu pružanja preciznije povratne informacije restoranu kako bih se ukazalo na specifićnije zahtijeve  i primjedbe studenata.
**Način provjere** | Ostavljanje komentara se provjerava pregledom narudzbi i imali ta narudzba komentar studenta
**Prioritet [1-5]** | 2
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za prikupljanje bodova
-| -
**Zahtjev** | Sustav će omogućiti studentima prikupljanje poklon bodova u obliku kupona za popuste
**Obrazloženje** | Zahtjev postoji u obliku nagrađivanja u svrhu poticanja studenata na davanje povratne informacije 
**Način provjere** | Prikupljanje bodova se provjerava ostavljanjem ocjene i komentara, te se poslje toga provjerava je li student nagrađen za prethodnu radnju u obliku poklon bodova, odnosno kupona za popust
**Prioritet [1-5]** | 5
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za naručivanje
-| -
**Zahtjev** | Sustav će omogućiti studentima naručivanje à la carte narudžbi iz restorana putem mobilne aplikacije
**Obrazloženje** | Zahtjev postoji kako bi se postigla brža narudžba određenog dijela ponude, te bi uzork toga bilo stvaranje manjih gužva u samom studentskom restoranu 
**Način provjere** | Student odabirom na željeno jelo šalje zaposleniku narudžbu, koju on može odobriti ili odbiti, te ukoliko je narudžba odobrone prelazi u sljedeće status čekanja narudžbe
**Prioritet [1-5]** | 2
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za praćenje narudžbe
-| -
**Zahtjev** | Sustav će omogućiti studentima praćenje statusa njihove narudžbe
**Obrazloženje** | Zahtjev postoji kako bih studenti imali uvid koji je status njihove narudžbe, preciznije je li narudžba zadana, je li u obradi, je li obrok pripremlje ili je poslužen
**Način provjere** | Pračenje statusa narudžbe se provjerava na način da zaposlenik prihvaća narudžbu, te provjerava je li status narudžbe postavio na Narudžba zadana, te tako za svaki od četiri stanja statusa narudžbe (narudžba zadana, u obradi, jelo pripremljeno, posluženo)
**Prioritet [1-5]** | 2
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za Login
-| -
**Zahtjev** | Sustav će omogućiti studentima prijavu u aplikaciju pomoću x-ice ili JMBAG-a i unaprijed zadane lozinke
**Obrazloženje** | Zahtjev postoji kako bih omogućavao siguran pristup i prijavu studentima u sustav uz pomoć akademskog akreditiranja kao glavnog izvora provjere je li određen korisnik ima pravo pristupa sustavu. Pristup se vrši putem x-ice ili JMBAG-a studenta
**Način provjere** | Skeniranjem ispravne X-ice ili upisom ispravnih podataka o korisniku treba rezultirati uspješnom autentifikacijom, te u supronom slučaju unosa neispravnih korisničkih podataka treba biti neuspješna autentifikacija
**Prioritet [1-5]** | 2
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za praćenje podataka
-| -
**Zahtjev** | Sustav će omogućiti zaposlenicima praćenje najpopularnijih jela u određenom vremenskom razdoblju
**Obrazloženje** | Zahtjev postoji u svrhu prikaza i pračenje ključnih podataka o popularnosti jela za određeni dan, tjedan ili mjesec, te se ovim zahtjevo stvara mogućnost izrade statističkih podataka i analize istih
**Način provjere** | Pračenje najpopularnijih jela se provjerava na način da zaposlenik pregledava recenzije za sva jela za određeni dan, tjedan ili mjesec, te se automatskim skaliranjem prema najvišoj prosječnoj ocjeni stvara lista popularnih jela od najpopularnijih prema najmanje popularnima. Zaposlenici vide ovu statistiku, dok sutentima najpopularnija jela su ponuđena prva na aplikaciji
**Prioritet [1-5]** | 1
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za izradu izvještaja
-| -
**Zahtjev** | Sustav će omogućiti zaposlenicima pregleda izvještaja o brzini pripreme hrane
**Obrazloženje** | Zahtjev postoji kako bi ukazao na segmente pripreme hrane oko kojih bi se mogli ubrzati 
**Način provjere** | Kriterij provjere ili testni scenarij koji će omogućiti utvrđivanje je li zahtjev ispunjen ili nije
**Prioritet [1-5]** | 4
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za unos podataka
-| -
**Zahtjev** | Sustav će omogućiti zaposlenicima pohranu dostupnih jela u bazu podataka
**Obrazloženje** | Zahtjev postoji kako bi zaposlenici mogli dodatvati nova jela u sustva, te pomoću ovog zahtjeva mogu kreirati menije i ponudu
**Način provjere** | Pohrana i unos podataka se provjeravaju u bazi podataka nakon ručnog dodavanja. Ukoliko se dodana jela nalaze na popisu dostupnih jela, onda je testni scenarij uspješan
**Prioritet [1-5]** | 1
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

Identifikator | Zahtjev za oblikovanje podataka
-| -
**Zahtjev** | Sustav će omogućiti zaposlenicima definiranje kataloga svih dostupnih jela
**Obrazloženje** | Zahtjev postoji u svrhu da zaposlenici mogli povezati jela iz baze s ponudom menija za studente, te se izradom kataloga povećava pružanje informacija o dostupnim jelima krajnjem korisniku. Ovim zahtjevom zaposlenik može definirati meni prema sljedećim stavkama: juha, glavno jelo, prilog i desert
**Način provjere** | Zaposlenik studentskog restorana (voditelj restorana) treba imati detaljan raspored i plan koji jasno definira jelovnik za svaki dan, pružajući studentima unaprijed informacije o tome što će biti ponuđen
**Prioritet [1-5]** | 2
**Izvor/Porijeklo** | Djelatinci SCVŽ-a

### 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera biti će realizirani zahjtevi višeg prioriteta:
* Zahtjev za recenzijom - Sustav će omogućiti studentima ocjenjivanje hrane i ostavljanje recenzija 
* Zahtjev za komentare - Sustav će omogućiti  studentima davanje komentara za određeno jelo
* Zahtjev za naručivanje - Sustav će omogućiti studentima naručivanje à la carte narudžbi iz restorana putem mobilne aplikacije
* Zahtjev za praćenje narudžbe - Sustav će omogućiti studentima praćenje statusa njihove narudžbe
* Zahtjev za Login - Sustav će omogućiti studentima prijavu u aplikaciju pomoću x-ice ili JMBAG-a i unaprijed zadane lozinke
* Zahtjev za praćenje podataka - Sustav će omogućiti zaposlenicima praćenje najpopularnijih jela u određenom vremenskom razdoblju
* Zahtjev za unos podataka - Sustav će omogućiti zaposlenicima pohranu dostupnih jela u bazu podataka
* Zahtjev za oblikovanje podataka - Sustav će omogućiti zaposlenicima definiranje kataloga svih dostupnih jela

U narednim verzijama je planirana nadogradnja i realizacija preostalih zahtjeva:
* Zahtjev za prikupljanje bodova - Sustav će omogućiti studentima prikupljanje poklon bodova u obliku kupona za popuste
* Zahtjev za izradu izvještaja - Sustav će omogućiti zaposlenicima pregleda izvještaja o brzini pripreme hrane
## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1. Izgled softvera
**Zahtjev za stil** – Sustav će  biti definiran formalnim, korporativnim stilom
### 4.2. Upotrebljivost softvera
**Zahtjev za odabir jezika** – Sustav će omogućiti promjenu i prilagodbu jezika namjenjenu stranim korisnicima i studentima na razmijeni
### 4.3. Performanse softvera
**Zahtjev za dostupnost** - Sustav će biti dostupan tijekom cijele akademske godine za studente, te svakog dana u godini  za zaposlenike kako bih u svakom trenutku imali pristup funkcionalnostima namjenjenim za njihovo korištenje i informiranje.
**Zahtjev za brzinom** – Sustav će unatoč velikoj gužvi moći prosljeđivati veliki broj zahtjeva u vrlo kratkim rokovima kako bi se mogle pratiti narudžbe i njihov redosljed
### 4.4. Izvođenje softvera i okruženje
**Zahtjev za interoperabilnošću** - Sustav će omogućiti rad na  mobilnim uređajima s Android  i IOS operativnim sustavom
### 4.5. Sigurnost i privatnost
**Zahtijev za privatnost studenata** – Sustav će omogućiti anonimnost svakog studenta prilikom recenziranja i ocijenjivanja hrane
### 4.6. Ostalo
Nema identificiranih ostalih nefunkcionalnih zahtjeva
## 5. SKICE ZASLONA
### 5.1 Skica početnog zaslona
![Pocetni_zaslon](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/b6d6611e-6ea2-4363-a68d-cc9390f00c0e)
### 5.2 Skica Prijave u sustav
![Prijava](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/7668d828-d133-437e-a8a8-384aaa272665)
### 5.3 Skice recenziranja i ostavljanja komentara
![Recenzija_okusa](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/5cb92a8d-22db-4f16-b05e-683ef35013ae)
![Recenzija_kolicine_hrane](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/1dedc19a-40ee-41fa-b595-54b867f0119f)
![Komentar](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/78b59cb9-284e-49ad-98c9-47136f50745d)
### 5.4 Skice izbornika
![Izbornik](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/e2176dad-7785-4d4c-acbe-59ca14b83910)
![Narudžba](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/1fdc0ee4-7f31-48f9-ba8c-37b588b3ff7b)


