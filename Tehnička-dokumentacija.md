# Tehnička dokumentacija

***

## Sadržaj 
[1. Uvod](#uvod)  
* [1.1. Svrha](#svrha)
* [1.2. Djelokrug](#djelokrug)
* [1.3. Definicije](#definicije)
* [1.4. Reference](#reference)
* [1.5. Pregled dokumenta](#pregled)
 
[2. Opći opis](#opci)  
* [2.1. Perspektiva proizvoda](#perspektiva)
* [2.2. Pregled funkcionalnosti](#funkcionalnosti)
* [2.3. Karakteristike korisnika](#karakteristike)
* [2.4. Ograničenja](#ogranicenja)
* [2.5. Pretpostavke i ovisnosti](#pretpostavke)

[3. Specifični zahtjevi](#specificni)  
* [3.1. Zahtjevi performansi](#zahtjeviPerf)
* [3.2. Logički zahtjevi nad bazom](#zahtjeviLog)
* [3.3. Ograničenja dizanja](#ogranicenjaDizajna)
* [3.4. Obilježja aplikacije](#obiljezjaAplikacije)

[4. Opis dizajna sustava](#dizajnSustava)  
* [4.1. Use Case dijagram](#useCase)
* [4.2. Dijagram klasa](#dijagKlasa)
* [4.3. ERA model](#era)
* [4.4. Funkcionalnosti aplikacije](#funkAplikacije)
  
  - [4.4.1. Funckionalnost - Registracija i prijava u sustav](#funkPrijava)
  - [4.4.2. Funckionalnost - Unos zaposlenika i uređivanje njegovih prava](#funkZaposlenik)
  - [4.4.3. Funckionalnost - Unos i ažuriranje geodetskih uređaja](#funkUnos)
  - [4.4.4. Funckionalnost - Naručivanje proizvoda te odobravanje narudžbe](#funkNarucivanje)
  - [4.4.5. Funckionalnost - Obavještavanje kupca i označavanje robe](#funkObavjestavanje)
  - [4.4.6. Funckionalnost - Narudžba za servis uređaja](#funkServis)
***

<a name="uvod"/>

# 1. Uvod
"GeoApp" aplikacija ima namjenu biti glavni alat za upravljanje radom, servisiranjem i održavanjem geodetske opreme. Ovaj dokument prikazuje tehničku dokumentaciju projekta. Tehnička dokumentacija predstavlja detaljnu specifikaciju korisničkih zahtjeva. Pri izradi tehničke dokumentacije korišten je IEEE Std 830-1998.

<a name="svrha"/>

## 1.1. Svrha
Ovaj dokument je namijenjen naručitelju aplikacije te programerima kako bi mogli dobiti opću sliku same aplikacije  i informacije o izradi aplikacije. U dokumentaciji su opisane softverske i tehničke specifikacije te su definirani korisnički zahtjevi. Uključuje i opis same aplikacije i funkcionalnosti iste, obuhvaćena su i ograničenja te su opisani slučajevi korištenja.

<a name="djelokrug"/>

## 1.2. Djelokrug
Krajnji korisnici aplikacije su radnici GeoCentra i potencijalni kupci geodetskih uređaja i njemu pripadne opreme. GeoCentar kao poduzeće ima različite aktivnosti u radu s geodetskim instrumentima. Aplikacija koju bi razvili olakšala bi i poboljšala proces nabave i servisiranja geodetskih uređaja. Kupcima bi olakšala naručivanje željenih geodetskih proizvoda i opreme, te naručivanje za servis uređaja. Zaposlenicima bi omogućavala unos geodetskih uređaja i opreme te ažuriranje i brisanje istih. U aplikaciji bi na jednom mjestu bili dostupni podaci o svim klijentima koji su zatražili servis, podaci o servisiranim uređajima, procjene, zapisnici o kvaru, potvrde, certifikati, a moguć bi bio i uvid u naplate, račune i otpremnice. 
Isporučeni sustav sastoji se od:
* Desktop aplikacije namijenjene zaposlenicima GeoCentra te kupcima. Moguća bi bila prijava u sustav u ulozi kupca, administratora ili zaposlenika.
* Baze podataka kojoj se pristupa iz desktop aplikacije

<a name="definicije"/>

## 1.3. Definicije
Definicije termina korištenih u dokumentu: 
* Administrator - djelatnik koji ima sve ovlasti u aplikaciji. Naručivanje uređaja i opreme, servis, ažuriranje, brisanje, dodavanje, uređivanje uloga, odobravanje narudžba.
* Zaposlenik - djelatnik koji u aplikaciji ima ovlasti unosa, ažuriranja i brisanja, odobravanja narudžba te naručivanja uređaja i opreme i servisa.
* Kupac - osoba koja u aplikaciji ima samo ovlasti naručivanja uređaja i opreme i naručivanja za servis.


<a name="reference"/>

## 1.4. Reference
1. IEEE Software Engineering Standards Committee, "IEEE Std 830-1998", IEEE Recommended Practice for Software Requirements Specifications”, October 20, 1998.

<a name="pregled"/>

## 1.5. Pregled dokumenta
U narednim poglavljima opisano je sljedeće:
* Opći opis i perspektivu proizvoda
* Pregled funkcionalnosti koje aplikacija pruža
* Karakteristike korisika - korisnici aplikacije i njihova prava
* Ograničenja aplikacije 
* Pretpostavke i ovisnosti - pretpostavke za uspješan rad aplikacije i o kojim komponentama aplikacija ovisi
* Specifični zahtjevi

<a name="opci"/>

# 2. Opći opis
U ovom dijelu opisane su osnovne funkcije aplikacije te način na koji aplikacija funkcionira s vanjskim okruženjem.

<a name="perspektiva"/>

## 2.1. Perspektiva proizvoda
Sustav je zamišljen kao desktop aplikacija. Osim toga, sastoji se i od baze podataka koja se nalazi na udaljenom serveru s kojom desktop aplikacija komunicira. Aplikacija je bazirana na klijent-server modelu arhitekture. Sastoji se od nekoliko forma u kojima korisnik može unositi podatke i mijenjati ih, ovisno o ulozi. Svi ti podaci koji se koriste kroz rad aplikacije spremljeni su u bazu podatka.

<a name="funkcionalnosti"/>

## 2.2. Pregled funkcionalnosti
* Prijava i registracija - Da bi koristio aplikaciju, svaki korisnik se najprije mora registrirati. Kako bi se registrirao, korisnik mora ispravno popuniti sva polja u formi za registraciju. Nakon toga, u aplikaciju se prijavljuje na formi za prijavu tako da unese ispravne podatke, odnosno korisničko ime i lozinku.
* Unos geodetskih uređaja i opreme - Korisnik u ulozi administratora ili zaposlenika može unositi geodetske uređaje i opremu na načina da ispuni sva polja u formi za unos uređaja i opreme. Ako je korisnik ispravno ispunio formu, uređaj se unosi u bazu. U suprotnom, javlja se poruka o pogrešci.
* Ažuriranje i brisanje uređaja i opreme - Osim unosa, korisnik u ulozi administratora ili zaposlenika može ažurirati i brisati željene uređaje. U formi za ažuriranje bira željeni proizvod te ga zatim ažurira ili briše. Proizvode je moguće pretraživati pomoću tekstualnog polja za pretraživanje.
* Naručivanje uređaja i opreme - Kupac može naručivati proizvode u formi za naručivanje. Željene proizvode može staviti u košaricu ili ih brisati iz košarice, može birati količinu proizvoda kojeg želi naručiti te pretraživati sve proizvode koji se nalaze u bazi. Narudžbu potvrđuje klikom na gumb "Naruči".
* Odobravanje narudžba - Korisnik u ulozi administratora ili zaposlenika u formi za odobravanje narudžba može odbriti ili odbaciti narudžbe. Isto tako, u ovoj formi može vidjeti i detalje odabrane odobrene ili neodobrene narudžbe klikom na gumb "Detalji narudžbe".
* Uređivanje uloga - Korisnik u ulozi administratora može vidjeti i uređivati uloge odabranog korisnika.
* Obavještavanje kupca i označavanje robe - Slanje e-mail poruke kada naručeni uređaj stigne, zatim mail 1h prije dogovorenog termina, te mail kada je roba servisirana i spremna za isporuku. Opcija generiranja i ispisa QR koda za uređaj koji stigne na servis, te se po tom kodu do kraja servisa otvaraju i ažuriraju radni nalozi za taj uređaj
* Narudžba za servis uređaja
Kupac može preko aplikacije predbilježiti svoj uređaj za servis, kod unosa kvara aplikacija nudi već najčešće kvarove i sl. Kupac odmah dobiva slobodne termine kad može donijeti uređaj.

<a name="karakteristike"/>

## 2.3. Karakteristike korisnika
Aplikacija bi omogućavala prijavu u ulozi kupca, administratora i zaposlenika. Svaka uloga imala bi dostupne različite funkcionalnosti aplikacije. 

U ulozi kupca, u aplikaciji bi bile dostupne sljedeće funkcionalnosti: 
* Registracija i prijava u aplikaciju u ulozi kupca
* Naručivanje geodetskih uređaja i opreme
* Narudžba za servis uređaja

U ulozi administratora, u aplikaciji bi bile dostupne sljedeće funkcionalnosti:
* Prijava u aplikaciju u ulozi administratora
* Uređivanje uloga korisnika
* Potpuni pristup bazama podataka
* Može sve što i zaposlenik i kupac

U ulozi zaposlenika, u aplikaciji bi bile dostupne sljedeće funkcionalnosti:
* Prijava u aplikaciju u ulozi zaposlenika
* Unos i ažuriranje geodetskih uređaja i dodatnog pribora
* Odobravanje narudžbe
* Pristup bazama podataka
* Može sve što i kupac

<a name="ogranicenja"/>

## 2.4. Ograničenja
Za pravilan rad aplikacije potrebno je računalo na kojem je instaliran .NET Framework 4.0, stalna internetska veza zbog veze s bazom podataka, miš i tipkovnica za upravljanje računalom i aplikacijom.

<a name="pretpostavke"/>

## 2.5. Pretpostavke i ovisnosti
Aplikacija je namijenjena za rad na operacijskim sustavima Windows i na x86 arhitekturi. 

<a name="specificni"/>

# 3. Specifični zahtjevi

<a name="zahtjeviPerf"/>

## 3.1. Zahtjevi performansi
Ako aplikacija zadovoljava sve osnovne zahtjeve, ako je dostupna stalna internetska veza, ne bi trebalo biti problema s performansama. Ne bi trebalo doći do problema sa slanjem i dohvaćanjem podataka iz baze, budući da klijent nema potrebe za slanjem velikih podataka. 

<a name="zahtjeviLog"/>

## 3.2. Logički zahtjevi nad bazom
ERA model s opisom prikazan je [ovdje](#era).

<a name="ogranicenjaDizajna"/>

## 3.3. Ograničenja dizajna
Dizajn aplikacije je jednostavan, funkcionalan, a navigacija kroz aplikaciju je razumljiva i user-friendly. Font i boje prilagođeni su kako bi čitljivost bila što bolja. Na početnoj formi nalaze se gumbi s glavnim funkcionalnostima aplikacije. Klikom na određenu funkcionalnost, otvara se nova forma. Zatvaranjem forme ponovno se otvara početna forma.

<a name="obiljezjaAplikacije"/>

## 3.4. Obilježja aplikacije
* Pouzdanost - Aplikacija prolazi kroz testiranje, otkrivaju se svi mogući nedostaci i pogreške koje programeri nastoje ispraviti prije isporuke klijentu. Ukoliko korisnik uoči nove pogreške i nepravilnosti, prijavljuje ih te se one nastoje otkloniti u što kraćem vremenu.
* Dostupnost - Ako je baza podataka dostupna i uz stalnu internetsku vezu, postoji mala mogućnost da dođe do kvara i nedostupnosti aplikacije ili baze. Aplikacija nije dostupna jedino za vrijeme održavanja sustava. 
* Sigurnost - Neovlašteno korištenje podataka i aplikacije riješeno je postojanjem prijave za svakog korisnika aplikacije te korisničkim ulogama. Mala je vjerojatnost da dođe do neovlaštenog korištenja aplikacije i podataka i zbog same namjene aplikacije.
* Održavnaje - Aplikacija ne zahtijeva veliko održavanje. Eventualno dodavanje novih funkcionalnosti može se napraviti u dogovoru s korisnikom. Ispravak mogućih grešaka i nedostaka u radu aplikacije ispravljaju se novom isporukom nove verzije aplikacije.
* Pokretnost - Aplikacija mora biti instalirana na računalu korisnika. Dostupna je na Windows operacijskim sustavima. Aplikacija nije optimizirana za rad s ostalim operacijskim sustavima.

<a name="dizajnSustava"/>

# 4. Opis dizajna sustava

<a name="useCase"/>

## 4.1. Use Case dijagram 
Za aplikaciju smo napravi jedan Use Case dijagram. Svrha dijagrama je pobliže opisati korištenje aplikacije. 
Prema dijagramu korisnici sustava su Kupac, Administrator i Zaposlenik. Administrator može uređivati uloge korisnika te izvršavati CRUD (Create, read, update, delete) operacije nad korisnicima aplikacije i dodavati zaposlenike. Administrator nasljeđuje sve karakteristike zaposlenika i kupca. Aplikacija već ima predefiniranog Administratora koji ima mogućnost dodati zaposlenika u organizacijsku jedinicu servisiranja. Unos i ažuriranje geodetskih uređaja će se provoditi u ulozi zaposlenika. Zaposlenik osim unosa i ažuriranja, u aplikaciji može odobravati i odbacivati narudžbe. Zaposlenik nasljeđuje sve karakteristike kupca. Kupac preko aplikacije može predbilježiti svoj uređaj za servis, kod unosa kvara aplikacija nudi već najčešće kvarove i sl. Odmah dobiva slobodne termine kad može donijeti uređaj. Isto tako može naručivati geodetske uređaje i pribor.  

<div align="center">
  <img src="https://i.imgur.com/0c58WWI.png" width="650" />
  
  _Slika 1. Use Case dijagram_ 
</div>



<a name="dijagKlasa"/>

## 4.2. Dijagram klasa

<div align="center">
    <img src="https://i.imgur.com/YAR2ibJ.png" width="1920" />

  _Slika 2. Dijagram klasa_ 
</div>

<a name="era"/>

## 4.3. ERA model
ERA model sastoji se od šest entiteta. To su: Korisnik, Uloga, Narudžba, Artikl, Uređaj_Servis i Stavke narudžbe. U tablici korisnik nalaze se korisnici aplikacije i oni su opisani sljedećim atributima: Uloga, Ime, Prezime, OIB, Adresa, E-mail, Broj telefona, Korisničko ime i lozinka. Svaki korisnik ima ulogu. Uloga ima atribute: Naziv i Opis. Uloge mogu biti: Administrator, Zaposlenik i Kupac. U tablici Artikli spremaju se geodestki uređaji i oprema. Atributi su: Naziv, Opis, Proizvođač, Cijena, Serijski broj. Stavke narudžbe spremaju se u tablici Stavke narudžbe, čiji atributi su: ID narudžbe, ID Artikl i Količina. U tablici Narudžba nalazi se ID korisnika, Datum i Vrijeme narudžbe te Status narudžbe koji je 0 ako narudžba nije odobrena ili 1 ako je narudžba odobrena. Tablica Uređaj_Servis sadrži informacije u uređaju koji je donešen na servis. Atributi tablice su: ID korisnika, Naziv, Model, Proizvođač, Serijski broj, Opis kvara i QR kod.

<div align="center">
  <img src="https://i.imgur.com/Ih61mIe.png" width="700" />
  
  _Slika 3. ERA model_ 
</div>
 
<a name="funkAplikacije"/>

## 4.4. Funkcionalnosti aplikacije

<a name="funkPrijava"/>

## 4.4.1 Funckionalnost - Registracija i prijava u sustav
 
### Dijagram slijeda "Registracija i prijava u sustav"
Da bi se koristila aplikacija svaki korisnik se prvo mora registrirati u sustav. Korisnik šalje zahtjev za registraciju te mu se prikazuje forma za registraciju u sustav. Kako bi se uspješno registrirao u sustav potrebno je unijeti svoje podatke kao što su ime, prezime, korisničko ime, lozinka... Ukoliko nešto nije popunio javlja se greška i vraća ga opet na formu za registraciju da popuni nedostajaće polje. Kada se korisnik uspješno registrirao vraća se na početnu formu gdje se nalazi forma za prijavu korisnika. Korisnik upiše svoje korisničko ime i lozinku koju je naveo u registraciji. Ako korisnik unese pogrešne podatke javlja se greška i vraća ga na prijavu. Kad je ispravno unio svoje podatke korisnik može koristiti aplikaciju.

<div align="center">
  <img src="https://i.imgur.com/MgBQ6zN.png" width="700" />
  
  _Slika 4. Dijagram slijeda "Registracija i prijava u sustav"_ 
</div>

### Dijagram aktivnosti „Registracija i prijava u sustav“
Kako bi se započelo korištenje aplikacije „GeoApp“ potrebno je na početku obaviti registraciju u sustav. Iz dijagrama aktivnosti „Registracija i prijava u sustav“ vidljivo je da se počinje od korisnika aplikacije. Korisnik postavlja zahtjev za registraciju u sustav. Inicijalizira se forma za registraciju. Kod registracije je potrebno unjeti odgovarajuće podatke. Popunjava se baza podataka sa unjetim podacima i vraća korisnika na formu za prijavu. Kod prijave je potrebno unjeti odgovarajuće podatke. Ukoliko je uneseno pogreško korisničko ime ili lozinka prikazuje se poruka o greški prilikom prijave. Ukoliko je sve u redu i korisnik može koristiti aplikaciju može se preći na forme za unos geodetskih uređaja.

<div align="center">
  <img src="https://i.imgur.com/qegyxLB.png" width="700" />
  
  _Slika 5. Dijagram aktivnosti „Registracija i prijava u sustav"_ 
</div>

<a name="funkZaposlenik"/>

## 4.4.2 Funckionalnost - Unos zaposlenika i uređivanje njegovih prava
### Dijagram slijeda "Unos zaposlenika i uređivanje njegovih prava"
Korisnik, koji ima prava administratora u aplikaciju se prijavljuje sa svojim korisničkim imenom i lozinkom. Odabire formu za unos zaposlenika te se mu otvora obrazac za registraciju korisnika. Kada je uspješno popunio sva polja zaposlenik se sprema u bazu podataka. Administrator vidi popis svih zaposlenih s pripadnim pravima. Ima mogućnost promjeniti ulogu svakog zaposlenika te obrisati zaposlenika. 

<div align="center">
  <img src="https://i.imgur.com/7w664Yh.png" width="700" />
  
  _Slika 6. Dijagram slijeda "Unos zaposlenika i uređivanje njegovih prava"_ 
</div>

### Dijagram aktivnosti "Unos zaposlenika“
U aplikaciji administrator vrši unos zaposlenika. Otvara formu za unos zaposlenika gdje popunjava prazna polja s odgovarajućim podacima. Popunjava se baza podataka te dodaje se zaposlenik pa otvara se forma za uređivanje prava korisnika. U toj formi nalazi se popis svih korisnika aplikacije koje je moguće ažurirati ili brisati.

<div align="center">
  <img src="https://i.imgur.com/0lWgl61.png" width="700" />
  
  _Slika 7. Dijagram aktivnosti Unos zaposlenika“_ 
</div>

### Dijagram aktivnosti "Ažuriranje/Brisanje korisnika i promjena uloga"
Administrator otvara formu za promjenu uloga korisnika gdje označuje korisnika kojemu želi ažurirati podatke ili obrisati ga iz baze podataka. Kada se otvori forma za ažuriranje korisnika, administrator samo promjeni željena polja i pritisne gumb "Spremi".Da bi administrator mogao obrisati korisnika, korisnik ne smije imati aktivne narudžbe. Program pita administratora da li želi otvoriti formu za odbacivanje nardužbi. Kada je otvori, administrator odbacuje sve narudžbe pa zatvara aktivnu formu te mu se otvara forma na kojoj je lista korisnika. Opet odabere tog korisnika i pritisne gumb "Izbriši" te napokon se korisnik izbriši iz baze. Kako bi promjenio ulogu korisniku, administrator mora označiti ulogu ispod popisa korisnika te pritisnuti gumb "Promjeni ulogu". Ta promjena se sprema odmah u bazi podataka.

<div align="center">
  <img src="https://i.imgur.com/8bXuhjz.png" width="700" />
  
  _Slika 7. Dijagram aktivnosti Ažuriranje/Brisanje korisnika i promjena uloga“_ 
</div>

<a name="funkUnos"/>

## 4.4.3 Funckionalnost - Unos i ažuriranje geodetskih uređaja

### Dijagram slijeda "Unos geodetskih uređaja"
Zaposlenik najprije odabire formu za unos, inicijalizira se objekt i prikazuje se forma za unos. Zaposlenik tada unosi podatke o uređaju. Ako su podaci ispravno uneseni aplikacija ih prenosi modulu za bazu, inače se javlja poruka o grešci. Zatim se izvršava upit za unos prosljeđenih podataka u bazu. Kad je unos izvršen, zaposlenik se obavještava o uspješnom unosu. Na kraju se forma zatvara i objekt se dealocira.  

<div align="center">
  <img src="https://i.imgur.com/umC9nYS.jpg" width="700" />
  
  _Slika 8. Dijagram slijeda "Unos geodetskih uređaja“_ 
</div>

### Dijagram slijeda "Ažuriranje geodetskih uređaja"
Zaposlenik najprije odabire formu za ažuriranje, inicijalizira se objekt i prikazuje se forma za ažuriranje. Zatim se prikazuju postojeći unosi koji se nalaze u bazi podataka. Zaposlenik tada odabire želi li ažurirati ili obrisati uređaj. Kod ažuriranja, ukoliko su podaci ispravno uneseni, aplikacija ih prenosi modulu za bazu, inače se javlja poruka o grešci. Zatim se izvršava upit za ažuriranje prosljeđenih podataka u bazi. Kad je ažuriranje izvršeno, zaposlenik se obavještava o uspješnom ažuriranju. Ukoliko je odabrano brisanje uređaja, prosljeđuje se uređaja koji se želi obrisati te se on briše iz baze. Na kraju se forma zatvara i objekt se dealocira.  

<div align="center">
  <img src="https://i.imgur.com/2DRJ3nV.png" width="700" />
  
  _Slika 9. Dijagram slijeda "Ažuriranje geodetskih uređaja“_ 
</div>

### Dijagram aktivnosti "Unos geodetskih uređaja"
Korisnik u ulozi zaposlenika u aplikaciji unosi geodetske uređaje i pribor. Najprije otvara formu za unos geodetskih uređaja i pribora i popunjava prazna polja podacima. Provjerava se ispravnost unesenih podataka. Spaja se na bazu te se ista popunjava podacima o geodetskom uređaju ili priboru. 

<div align="center">
  <img src="https://i.imgur.com/Bslzv7S.jpg" width="700" />
  
  _Slika 10. Dijagram aktivnosti "Unos geodetskih uređaja"_ 
</div>

### Dijagram aktivnosti "Ažuriranje geodetskih uređaja"
U formi za ažuriranje zaposlenik može izmjeniti podatke o odabranom geodetskom uređaju ili priboru ili ga obrisati. Najprije se dohvaćaju svi artikli iz baze te zaposlenik odabire željeni artikl. Ako se odabrani artikl ažurira, unose se podaci koji se žele izmijeniti te se provjerava ispravnost podataka. Ako su ispravni, vrši se Update nad tablicom Artikl. Ako se odabrani artikl briše, traži se potvrda brisanja te se vrši Delete upit nad tablicom artikl, na kraju se osvježava prikaz artikla.

<div align="center">
  <img src="https://i.imgur.com/r0UgYTF.jpg" width="900" />
  
  _Slika 11. Dijagram aktivnosti "Ažuriranje geodetskih uređaja"_ 
</div>

<a name="funkNarucivanje"/>

## 4.4.4 Funckionalnost - Naručivanje proizvoda te odobravanje narudžbe
### Dijagram slijeda "Naručivanje proizvoda"
Prilikom kreiranja novih narudžbi kupac najprije odabire formu za narudžbu. Zatim se prikazuje forma za kreiranje narudžbe i iz baze podataka dohvaća se lista artikla. Nakon toga kupac odabire artikle. Stavke se dodaju na narudžbu i pohranjuju se. Kad su unešeni željeni artikli, narudžba se potvrđuje te se sprema u bazu. Na kraju se forma zatvara i objekt se dealocira.

<div align="center">
  <img src="https://i.imgur.com/8Ii60uL.png" width="700" />
  
  _Slika 12. Dijagram slijeda "Naručivanje proizvoda"_ 
</div>

### Dijagram slijeda "Odobravanje narudžbe"
Prilikom odobravanja narudžbi zaposlenik najprije odabire formu za odobravanje. Zatim se prikazuje forma za odobravanje i iz baze podataka dohvaća se lista narudžba. Nakon toga kupac odabire narudžbe koje želi odobriti ili odbaciti. Prosljeđuje se odabrana narudžba i mijenja se status narudžbe, odnosno izvršava se upit nad tablicom Narudžba kojim se mijenja status narudžbe. Ako se narudžba odbacuje, izvršava se upit brisanja odabrane narudžbe iz baze. kraju se forma zatvara i objekt se dealocira.

<div align="center">
  <img src="https://i.imgur.com/GN8RwwI.jpg" width="700" />
  
  _Slika 13. Dijagram slijeda "Odobravanje narudžbe"_ 
</div>

### Dijagram Aktivnosti "Naručivanje proizvoda"
Najprije se odabire forma za naručivanje proizvoda. Dohvaćaju se podaci o svim artiklima iz baze. Kupac odabire željene artikle i stavlja ih u košaricu. Na kraju potvrđuje narudžbu. Narudžba se unosi u bazu Insert upitom. 

<div align="center">
  <img src="https://i.imgur.com/yhZa1e9.png" width="700" />
  
  _Slika 14. Dijagram aktivnosti "Naručivanje narudžbe"_ 
</div>

### Dijagram Aktivnosti "Odobravanje narudžbe"
Odabire se forma za odobravanje narudžba. Dohvaćaju se sve narudžbe iz baze Select upitom. Zaposlenik odabire narudžbu koju želi odobriti ili odbaciti. Ako se narudžba odobrava, vrši se Update upit nad tablicom Narudžba, odnosno mijenja se status neodobrene narudžbe. Ako se narudžba odbacuje, traži se potvrda o odbacivanju te se vrši Delete upit nad tablicom narudžba, odabrana narudžba briše se iz baze.


<div align="center">
  <img src="https://i.imgur.com/XtRvHBx.jpg" width="900" />
  
  _Slika 15. Dijagram aktivnosti "Odobravanje narudžbe"_ 
</div>

<a name="funkObavjestavanje"/>

## 4.4.5 Funckionalnost - Obavještavanje kupca i označavanje robe


<a name="funkServis"/>

## 4.4.6 Funckionalnost - Narudžba za servis uređaja