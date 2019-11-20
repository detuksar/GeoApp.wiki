# Korisnička dokumentacija
## GeoApp aplikacija

***

## Sadržaj 
[1. Uvod](#uvod)  
* [1.1. Korisnički podaci](#korPodaci)
 
[2. Funkcionalnosti aplikacije](#funk)  
* [2.1. Prijava](#prijava)
* [2.2. Registracija](#registracija)
* [2.3. Početna forma](#pocetna)
* [2.4. Unos uređaja i opreme](#unos)
* [2.5. Ažuriranje uređaja i opreme](#azuriranje)
* [2.6. Naručivanje uređaja i opreme](#narucivanje)
* [2.7. Odobravanje narudžba](#odobravanje)
* [2.8. Uređivanje uloga](#ovlasti)
    
***

<a name="uvod"/>

## 1. Uvod
GeoApp je aplikacija kojoj je cilj olakšati proces nabave i servisiranja geodetskih uređaja i opreme. Namijenjena je radnicima GeoCentra i potencijalnim kupcima. 

<a name="korPodaci"/>

### 1.1. Korisnički podaci
### Administrator
**Korisničko ime:** admin

**Lozinka:** admin

### Zaposlenik
**Korisničko ime:** zaposlenik

**Lozinka:** zaposlenik

### Kupac
**Korisničko ime:** kupac

**Lozinka:** kupac

<a name="funk"/>

## 2. Funkcionalnosti aplikacije

<a name="prijava"/>

### 2.1. Prijava
Prilikom pokretanja aplikacije, pokreće se forma koja zahtijeva unos korisničkog imena i lozinke za prijavu. Kako bi koristio aplikaciju, korisnik mora unijeti ispravne podatke za prijavu. Ukoliko se upiše pogrešno korisničko ime ili lozinka, javlja se poruka o grešci. Klikom na gumb "Registriraj se" otvara se forma za registraciju. 
<div align="center">
  <img src="https://i.imgur.com/aXlNPvU.png" width="400" />
  
  _Slika 1. Prijava_ 
</div>

<a name="registracija"/>

### 2.2. Registracija
Korisnik mora unijeti podatke ime, prezime, OIB, adresa, e-mail, broj telefona, korisničko ime, lozinka i ponovoljena lozinka. OIB mora imati 11 znamenki, e-mail mora biti ispravnog formata, to se provjerava regexom. Provjerava se i da li korisničko ime i e-mail već postoje. Lozinke se moraju podudarati.

<div align="center">
  <img src="https://i.imgur.com/2TYaD92.png" width="400" />
  
  _Slika 2. Registracija_
</div>

<a name="pocetna"/>

### 2.3. Početna forma
Ako je unos pri prijavi ispravan, otvara se početna forma, a forma za prijavu se zatvara. Na početnoj formi nalaze se gumbi kojima pristupamo ostalim funkcionalnostima aplikacije. Na vrhu se nalazi gumb za odjavu, a lijevo korisničko ime i uloga prijavljenog korisnika. Na slici 3 vidimo početnu formu kad je prijavljen korisnik u ulozi administratora, na slici 4 kad je prijavljen korisnik u ulozi zaposlenika, a na slici 5 korisnik u ulozi kupca. Administrator može pristupiti svim funkcionalnostima aplikacije, dok su neke funckionalosti nedostupne korisnicima u ulozi zaposlenika i kupca.

<div align="center">
  <img src="https://i.imgur.com/VtY1skp.png" width="400" />
  
  _Slika 3. Početna administrator_
</div>

<div align="center">
  <img src="https://i.imgur.com/XRxzXrz.png" width="400" />
  
  _Slika 4. Početna zaposlenik_
</div>

<div align="center">
  <img src="https://i.imgur.com/IBrzYdc.png" width="400" />
  
  _Slika 5. Početna kupac_
</div>

<a name="unos"/>

### 2.4. Unos uređaja i opreme
Pritiskom na gumb "Unos uređaja i opreme" otvara se novi prozor za unos. Unosimo naziv, opis, proizvođač, cijenu i serijski broj artikla. Klikom na gumb "Unesi", ako je forma ispravno popunjena, prikazuje se poruka da je unos uspješan te se artikl unosi u bazu. Ako je forma neispravno popunjena, prikazuje se poruka s greškom.   
<div align="center">
  <img src="https://i.imgur.com/auP9euU.png" width="400" />
  
  _Slika 6. Unos uređaja i opreme_
</div>

<a name="azuriranje"/>

### 2.5. Ažuriranje uređaja i opreme
Klikom na gumb "Ažuriranje uređaja i opreme" otvara se prozor za ažuriranje. U tablici su prikazani oprema i uređaji koji se nalaze u bazi. Informacije u selektiranom uređaju prikazuju se u tekstualnim poljima iznad tablice. Informacije se mogu izmijeniti i potom ažurirati klikom na gumb "Ažuriraj". Klikom na gumb "Izbriši", selektirani artikl se briše iz baze. Postoji i mogućnost pretraživanja artikla koji se nalaze u bazi pomoću tekstualnog polja "Pretraži".

 
<div align="center">
  <img src="https://i.imgur.com/t4f8qw4.png" width="600" />
  
  _Slika 7. Ažuriranje uređaja i opreme_
</div>

<a name="narucivanje"/>

### 2.6. Naručivanje uređaja i opreme
Klikom na gumb "Naručivanje uređaja i opreme" otvara se nova forma za naručivanje. U gornjoj tablici su artikli koji se nalaze u bazi. Artikle je moguće pretraživati pomoću tekstualnog polja. Informacije o selektiranom artiklu nalaze se i desno u tekstualnim poljima. U donjoj tablici nalaze se artikli koje dodamo u košaricu. Artikle dodamo u košaricu tako da selektiramo artikl koji želimo staviti u košaricu, upišemo željenu količinu i kliknemo na gumb "Dodaj u košaricu". Klikom na gumb "Izbriši iz košarice", selektirani uređaj briše se iz košarice. Na dnu prozora možemo vidjeti ukupnu cijenu naručenih artikla. Pritiskom na gumb "Naruči" kreira se narudžba koju zaposlenik mora kasnije odobriti ili odbaciti. 

<div align="center">
  <img src="https://i.imgur.com/svvzcva.png" width="800" />
  
  _Slika 8. Naručivanje uređaja i opreme_
</div>

Klikom na gumb "Prikaz svih artikla", prikazuje se izvještaj sa svim artiklima.

<div align="center">
  <img src="https://i.imgur.com/dC53yPf.png" width="600" />
  
  _Slika 9. Izvještaj svih artikla_
</div>

<a name="odobravanje"/>

### 2.7. Odobravanje narudžba
Gumbom "Odobravanje narudžba" otvara se forma za odobravanje narudžba. Forma se sastoji od dvije tablice u kojima se nalaze informacije o ID-u narudžbe, ID-u korisnika koji je kreirao narudžbu te datum i vrijeme kreiranja narudžbe. U gornjoj tablici nalaze se narudžbe koje imaju status 0, odnosno one narudžbe koje nisu odobrene. Zaposlenik može odobriti selektiranu narudžbu klikom na gumb "Odobri narudžbu". Klikom na gumb "Detalji narudžbe" prikazuju se detalji selektirane narudžbe, a klik na "Odbaci narudžbu" odbacuje narudžbu te ju briše iz baze. U tablici ispod, nalaze se odobrene narudžbe. "Poništi narudžbu" vraća narudžbu u gornju tablicu s neodobrenim narudžbama, a gumb "Detalji narudžbe" prikazuje detalje narudžbe.

<div align="center">
  <img src="https://i.imgur.com/ZEHVMkH.png" width="400" />
  
  _Slika 10. Odobravanje narudžbe_
</div>

Klikom na gumb "Detalji narudžbe" otvara se forma koja prikazuje detalje selektirane odobrene narudžbe ili neodobrene narudžbe. Ovdje vidimo stavke narudžbe te ukupnu cijenu.

<div align="center">
  <img src="https://i.imgur.com/1Ipj2gx.png" width="700" />
  
  _Slika 11. Detalji narudžbe_
</div>

<a name="ovlasti"/>

### 2.8. Uređivanje uloga
Klikom na gumb "Uređivanje uloga" otvara se forma koja pokazuje sve korisnike aplikacije. Administrator može dodati, ažurirati ili izbrisati zaposlenika te njemu promjeniti ulogu koju ima na aplikaciji.

<div align="center">
  <img src="https://i.imgur.com/nZUG7Sm.png" width="700" />
  
  _Slika 12. Uređivanje uloga_
</div>

Korisniku aplikacije, klikom na gumb "Dodaj zaposlenika" otvara se forma za dodavanje korisnika gdje on upiše njegove podatke. Uloga se dodaje tako da korisnik odabere jedan RadioButton i pritisne gumb "Promijeni ulogu" da se spreme promjene. Gumb "Prikaži zaposlenike" filtrira sve korisnike i prikazuje samo zaposlenike u poduzeću, ponovnim pritiskom na taj gumb prikažu se svi korisnici. 

<div align="center">
  <img src="https://i.imgur.com/NLdjTQS.png" width="400" />
  
  _Slika 13. Dodavanje zaposlenik_
</div>


Pritiskom na gumb "Ažuriraj/Izbriši korisnika" otvara se forma s korisnikovim podacima.


<div align="center">
  <img src="https://i.imgur.com/kNeBBlh.png" width="400" />
  
  _Slika 14. Ažuriranje/brisanje zaposlenika_
</div>

Administrator je u mogućnosti promjeniti korisnikove podatke ili ga u cijelosti izbrisati iz baze podataka.