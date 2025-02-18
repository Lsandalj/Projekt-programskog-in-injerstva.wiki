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
Specifikacija dizajna programskog proizvoda <br> za <br> Sustav za praćenje narudžbi u studentskom restoranu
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
Datum: 19.04.2024.

## 2.1. OPIS SLUČAJEVA KORIŠTENJA
Uz pomoć dijagrama slučajeva korištenja su prikazane sve funkcionalnosti ove aplikacije. Ovaj dijagram preciznije pokazuje odnos između korisnika, a to su student i zaposlenik i njihovih funkcionalnosti. Detaljnije će u nastavku biti prikazane dvije funkcionalnosti ovog sustava. 
![Untitled(1) vpd(2)](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/77d6a3da-162e-4fb9-bede-df2fce1489e3)





## 2.2. SPECIFIKACIJA SLUČAJA KORIŠTENJA PRAĆENJE STATUSA NARUDŽBE
### 2.2.1. Detaljna specifikacija Praćenje statusa narudžbe
Prvi odabrani slučaj korištenja se odnosi na mogućnost praćenja statusa narudžbe od strane studenta. Preciznije je u detaljnim specifikacijama prikazano tko su sudionici procesa, kako se isti okida, te stanja i koraci samog procesa.
**Naziv** | **Praćenje statusa narudžbe** 
-| -
**Kratki opis** | Sustav omogućuje studentima praćenje statusa njihove narudžbe 
**Sudionici** | Student
**Okidači** | Student naručuje odabranu hranu
**Preduvjet za uspješno izvršenje** | Student je prijavljen u aplikaciju
**Stanje sustava nakon uspješnog izvršenja** | Student ima uvid u status svoje narudžbe
**Iznimke** | Narudžba nije procesuirana ili prihvaćena od strane studentskog restorana
**Stanje sustava nakon pojave iznimke** | Student nije naručio jelo
**Standardni proces** | 1. Korisnik se prijavljuje u sustav kao student.<br>2. Student pregledava ponudu a la cart jela <br>3. Student kreira narudžbu željenog jelo.<br>4. Student potvrđuje stavke i plaća narudžbu.<br>5. Student prati status svoje narudžbe.
**Alternativni proces** | **Alternativni proces 1**<br>1. Korisnik se prijavljuje u sustav kao student.<br>2. Student pregledava ponudu a la cart jela<br>3. Student kreira narudžbu željenog jelo.<br>4. Student dodaje druga jela u narudžbu.<br>5. Student potvrđuje stavke i plaća narudžbu.<br>6. Student se obavještava o prekoračenju dnevnih limita studentske subvencije<br>7.Student smanjuje količinu naručenih jela<br>**Alternativni proces 2**<br>1. Korisnik se prijavljuje u sustav kao student.<br>2. Student pregledava ponudu a la cart jela<br>3. Student kreira narudžbu željenog jelo.<br>4. Student odustaje od svoje narudžbe.<br>**Alternativni proces 3**<br>1. Korisnik se prijavljuje u sustav kao student.<br>2. Student pregledava ponudu a la cart jela<br>3. Student kreira narudžbu željenog jelo.<br>4. Student dodaje obavijest o određenom alergenu na hranu.<br>5. Student potvrđuje stavke i plaća narudžbu.<br>6. Zaposlenik studentskog restorana odbija narudžbu jer nije moguće isporučiti hranu bez navedenog sastojka.<br>**Alternativni proces 4**<br>1. Korisnik se prijavljuje u sustav kao student.<br>2. Student želi pregledati ponudu a la cart jela<br>3. Sustav javlja studentu kako je restoran zatvoren, te kako nije moguće naručiti jelo.


### 2.2.2. Skice ekrana uključenih u Praćenje statusa narudžbe
***Skice zaslona za odabir korisnika i prijave u aplikaciju***
<br>
![Pocetni_zaslon](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/c2e0d5bb-7124-44de-925b-500fbc4e0f15)
![Prijava](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/a00f284e-b6bd-48a5-8fc4-562eed25c98b)
<br>
<br>
***Skice početnog zaslona i zaslona za pregled jela***
<br>
![Izbornik](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/a6f6da2d-d7fc-4ba9-a94f-2076b3ee5afb)
![Izbornik2(1)](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/2ca95a9f-bdf3-43c0-a634-ac1a58d46816)
<br>
<br>
***Skice zaslona za odabir jela i naručivanje***
<br>
![OdabirJela](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/1cb7c214-d534-4bb1-a9a9-08742c7a59f5)
![Narudžba](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/334ffe57-40b0-4b28-bef8-467cc3563a43)
<br>
<br>
***Skice zaslona za plaćanje i praćenje statusa narudžbe***
<br>
![Plačanje(3)](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/f1e10cfb-7dfe-415d-bc91-e33827f4dc80)
![StatusNarudžbe](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/541ee657-ce67-4a02-857c-46652ed44d0d)




### 2.2.3. Dijagram slijeda Praćenje statusa narudžbe
Na sljedećoj slici je prikazan dijagram slijeda za funkcionalnost praćenje statusa narudžbe. Proces započinje prijavom korisnika u ulozi studenta, te se odabirom forme naruči pristupa odabiru željenog jela. Prilikom odabira jela, student ispunjava formu za naručivanje i plaćanje, odnosno bira količinu hrane i način plaćanja. U trenutku plaćanja, zaposlenik studentskog restorana dobiva obavijest o zahtjevu za narudžbom, te ukoliko je proces standardan, prihvaća ju i tada sustav ažurira status narudžbe studenta. Status narudže je zatim studentu vidljiv u obliku vremenskog odbrojavanja, kao što je vidljivo na zadnjoj skici sučelja.
![DIjagram slucaeva1](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/cf51df96-35ab-4bca-bd5d-8f8fd026346a)

### 2.2.4. Dijagram aktivnosti Praćenje statusa narudžbe
U nastavku je vidljiv dijagram aktivnosti koji također prati korake procesa praćenja statusa narudžbe. Ključan događaj u ovom dijagramu je trenutak kada sustav provjerava jesu li zadovoljeni uvjeti plaćanja, odnosno je li student prekoraćio dnevni limit subvencije i je li postavljen ispravan naćin plaćanja. Ukoliko je ovaj korak uspješan, šalje se zahtijev za narudžbom, te je zaposlenik može prihvatiti ili odbiti. Krajnji događaj ove aktivnosti je samo praćenje statusa narudžbe.
![Dijagram aktivnosti1](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/2a74a7e1-7326-4167-b196-c4b51e44dca2)



### 2.2.5. Dijagram klasa Praćenje statusa narudžbe
![DijagramKlasa1](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/7f5517cf-09f1-4f36-9a7f-5fd53abaf310)


## 2.3. SPECIFIKACIJA SLUČAJA KORIŠTENJA DODAVANJE JELA U BAZU
### 2.3.1. Detaljna specifikacija Dodavanje jela u bazu
Aplikacija sadrži bazu podataka jela koju je moguće ručno modificirata kako bi u buduićnosti zaposlenici mogli slagati dnevne jelovnike. Prilikom pregledavanja svih jela unutar aplikacije, odnosno baze podataka svih jela zaposlenik ima mogućnost dodavanja novog jela u bazu pšodataka. 
**Naziv** | **Dodavanje jela u bazu** 
-| -
**Kratki opis** | Sustav omogućuje zaposlenicima studentskog restorana dodavanje novih jela u bazu podataka
**Sudionici** | Zaposlenik studentskog restorana
**Okidači** | Zaposlenik studentskog restorana ima pristup popisu jela u bazi podataka
**Preduvjet za uspješno izvršenje** | Zaposlenik je prijavljen u aplikaciju
**Stanje sustava nakon uspješnog izvršenja** | Zaposlenik ima uvid novih jela u bazi podataka
**Iznimke** | Nije primjenjivo
**Stanje sustava nakon pojave iznimke** | Nije primjenjivo
**Standardni proces** | 1. Zaposlenik odabire gumb za dodavanje novog jela u bazu <br>2. Zaposlenik ispunjava opisne stavke novog jela.<br>3. Zaposlenik potvrđuje stavke i pohranjuje novo jelo u bazu.
**Alternativni proces** | 1. Zaposlenik odabire gumb za dodavanje novog jela u bazu <br>2. Zaposlenik ispunjava opisne stavke novog jela.<br>3. Zaposlenik potvrđuje stavke i pohranjuje novo jelo u bazu.<br>4.Sustav javlja da novo jelo već postoji u bazi podataka.


### 2.3.2. Skice ekrana uključenih u Dodavanje jela u bazu
***Skica zaslona za prijavu u aplikaciju***
![Untitled-2_pages-to-jpg-0014](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/98226eea-8d21-41d6-854a-e1f0a1fcccb0)
<br>
<br>
***Skica zaslona sa bazom pohranjenih jela***
![Untitled-2_pages-to-jpg-0015](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/93554852-f939-4fb8-a293-b5f3997f0078)
<br>
<br>
***Skica zaslona za dodavanje novog jela u bazu***
![Untitled-2_pages-to-jpg-0016](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/76ec2f43-55c1-4d32-80ae-af2099b1565d)


### 2.3.3. Dijagram slijeda Dodavanje jela u bazu
Nakon što se zaposlenik prijavi u sustava, ima mogučnost dohvaćanja podataka iz baze podataka. Prilikom pregledavanja baze, također ima i mogućnost modificiranja iste. Odnosno, zaposlenik ručno može ispuniti formu za dodavanje novog jela u sustav.
![DijagSljeda_BAZA_PODATAKA](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/50e3cd6c-0512-43b2-8f03-3e80cc1a206c)


### 2.3.4. Dijagram aktivnosti Dodavanje jela u bazu
Dijagram aktivnosti prolaženjem kroz događaje u procesu dodavanja jela u bazu prikazuje rješenje problema u slučaju da je jelo koje zaposlenik želi dodati u bazu, već postojeće u nju. U tom slučaju, ukoliko je jelo postojeće, baza vraća povratnu poruku kako bi obavijestila zaposlenika i vraća ga korak unazad, odnosno na ponovni unos informacija o jelu. Ukoliko jel ne postoji u bazi, isto se pohranjuje i dobiva se potvrda o novo unesenom jelu. Završni događaj ovog dijagrama je uspiješno dodano jelu i ažurirana baza podataka jela.
![DijagramAktivnosti2](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/8ddfcf67-e8c8-4b74-a284-1067ab4a10a2)


### 2.3.5. Dijagram klasa Dodavanje jela u bazu
![DijagramKlasa2](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/d6d1c766-c528-4816-bdef-92c146f47a57)

## 2.4. KOMPLETAN DIJAGRAM KLASA
Kompletna klasa dijagrama se sastoji od spoja prethodna dva prikazana dijagrama klasa u spoju sa prepoznavanjem i definiranjem klasa potrebnih za sve preostale funkcionalnosti ovog sustava.
![ZajednickiDIjagramKlasa](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/8b3f637a-32ec-4915-876c-591e2bc0b64c)

## 2.5. KOMPLETAN MODEL PODATAKA (ERA dijagram)
![ERAmodelPI](https://github.com/foivz/pi2024-zadace-Lsandalj/assets/127499230/c3b07192-6fc0-4fb2-95cb-3dc2baf19940)
