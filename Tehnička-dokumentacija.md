# 1. Uvod
Specifikacija softverskih zahtjeva (Software Requirements Specifications) napravljena je prema IEE Std 830-1998 standardu. Specifikacija softverskih zahtjeva opisuje se kroz sljedeća poglavlja: svrha, opseg, definicije i reference.

## 1.1. Svrha
Svrha ovog dokumenta je pokazati opis programskog rješenja koji pomaže košarkaškom klubu. Biti će objašnjene funkcionalnosti aplikacije, izgled sustava i kako taj sustav radi. Specifikacija zahtjeva namijenjena je kao pomoć svim budućim korisnicima, kao i razvojnom timu.

## 1.2. Opseg
Aplikacija "Dime" namijenjena je kao programska potpora upravljanju košarkaškog kluba za mlađe uzraste. Aplikacijom bi upravljale ovlaštene osobe, odnosno treneri kluba. Treneri kluba mogu dodavati nove igrače te imati uvid u sve igrače kluba. Aplikacija omogućuje i uvid u raspored treninga i utakmica, statistike igrača i mjesečne uplate članarina po pojedinim igračima. Svi prethodno navedeni aspekti bi se ovom aplikacijom mogli lakše pohranjivati i ažurirati. Samim time bi svi ti podaci bili na jednom mjestu.

## 1.3. Definicije, akronimi, kratice
* Dime - naziv aplikacije
* Trener - administrator
* Igrač - svaki igrač kluba
* Roster - svi igrači kluba 

## 1.4. Reference
IEEE Software Engineering Standards Committee, “IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications”, October 20, 1998.

## 1.5. Pregled
Nastavak dokumentacije sadrži opis aplikacije koji je detaljnije opisan kroz sljedeća poglavlja: funkcionalnosti aplikacija, arhitektura sustava, karakteristike korisnika i ograničenja. 

# 2. Opis aplikacije

## 2.1 Perspektiva proizvoda
Naše skromno iskustvo vezano uz rad košarkaških klubova pokazalo nam je da nema programa za potporu upravljanju košarkaškog kluba za mlađe uzraste te smo u tome vidili priliku te odlučili popuniti tu prazninu. Naša aplikacija će biti samostalna i neće ovisiti o drugim aplikacijama te će sa svojim funkcionalnostima poboljšati rad košarkaških klubova za mlađe uzraste. Zbog manjka sličnih aplikacija ova će aplikacija definitivno biti korisna za ciljano tržište. Ovo je početna, osnovna, verzija aplikacije koja će, u slučaju veće zainteresiranosti, biti unaprijeđena u sljedećim verzijama.

## 2.2. Funkcionalnosti aplikacije
* **Prijava i registracija korisnika** - Prilikom pokretanja aplikacije trener se prijavljuje sa svojim korisničkim imenom i lozinkom kako bi započeo s radom. Nakon što se trener prijavio dobiva pristup aplikaciji i njezinim funkcionalnostima. Također trener ima mogućnost registrirati nove trenere.
* **Upravljanje igračima** - ova funkcionalnost se ostvaruje kroz formu za upravljanje igračima koja omogućuje uvid u kompletni roster igrača kluba, kao i dodavanje novih igrača te ažuriranje i brisanje postojećih igrača kluba. Podaci o igračima se unose u bazu podataka. 
* **Upravljanje utakmicama kluba** - ova funkcionalnost omogućuje vođenje rasporeda kluba u obliku dodavanja, ažuriranja i brisanja termina utakmica. Također omogućuje i odabir kategorije utakmice kao što su službena ili prijateljska. 
* **Upravljanje treninzima kluba** - preko ove funkcionalnosti možemo pregledati, dodati i ažurirati termine treninga za igrače. Također mogu se dodati određene napomene u vezi teme treninga (kondicijski, taktički).
* **Upravljanje statistikama** - ova funkcionalnost omogućuje pregled, dodavanje i ažuriranje na dvije razine. Na prvoj razini, razini igrača, prikazuje aktivne igrače na pojedinim utakmicama, njihove minutaže te broj postignutih poena. Na drugoj razini, razini kluba, prikazuje omjer pobjeda i poraza  te razliku primljenih i postignutih poena. 
* **Upravljanje aktivnostima igrača** - ova funkcionalnost omogućuje pregled i upravljanje prisustva na treninzima, kao i pregled mjesečnih uplata članarina po pojedinim igračima.

## 2.3. Karakteristike korisnika
Kako bi pravilno koristili aplikaciju, korisnici moraju biti digitalno pismeni, odnosno moraju imati opće znanje rada na računalu i preporučljivo je da imaju prijašnje iskustvo u radu s računalom.

## 2.4. Ograničenja
Za rad na aplikaciji potrebno je računalo na kojem je instalirana aplikacija i .NET Framework 4.0. Također potrebni su i miš i tipkovnica kako bi mogli upravljati računalom. 

## 2.5. Use case
### 2.5.1. Use case dijagram trener
![](https://github.com/foivz/r19008/blob/master/dokumentacija/UseCase%20dijagram.jpeg?raw=true)
<p align="center"> Slika 1. Use case dijagram</p>
Dijagram slučaja korištenja za trenera kluba detaljno prikazuje sve ovlasti i mogućnosti trenera.

# 3. Specifikacija zahtjeva

## 3.1. Arhitektura sustava
Sustav prikazuje korisnika, kao jednog od vanjskog izvora, koji koristi računalo na kojem je instalirana aplikacija. Korisnik proslijedi sve izabrane akcije modulu za obradu podataka. Zatim on obradi sve korisnikove zahtjeve i proslijedi ih modulu za komunikaciju s bazom. Modul za komunikaciju s bazom prosljeđuje korisnikove upite i vraća vrijednosti ovisno o korisnikovom zahtjevu. Modul za prezentaciju rješenja ima zadatak prikazati povratne vrijednosti na ekranu računala.
<p align="center"> 
<img src="https://github.com/foivz/r19008/blob/master/dokumentacija/arhitektura_sustava.jpeg?raw=true">
</p>
<p align="center">Slika 2. Arhitektura sustava</p>

## 3.2. Zahtjevi vanjskog sučelja
Glavna poveznica aplikacije sa vanjskim sustavom je baza podataka koja pohranjuje brojne podatke o korisnicima aplikacije (treneri), igračima kluba, utakmicama te treninzima kluba. Dizajn baze podataka prikazan je na priloženom ERA modelu:

![](https://github.com/foivz/r19008/blob/master/dokumentacija/ERA_model.png?raw=true)
<p align="center"> Slika 3. ERA model</p>

Sami ERA model se sastoji od 12 povezanih tablica od kojih 9 čine jaki entiteti dok su ostala 3 slabi entiteti.

## 3.3. Slučajevi korištenja
### 3.3.1 Slučaj korištenja Prijava i registracija korisnika
"Prijava i registracija korisnika" je slučaj korištenja u kojem se trener prijavljuje sa svojim korisničkim imenom i lozinkom i zatim može započeti sa radom. Prijavom u aplikaciju trener dobiva pristup aplikaciji i svim njezinim funkcionalnostima.

![](https://github.com/foivz/r19008/blob/master/dokumentacija/Dijagram%20aktivnosti%20prijava%20i%20registracija.png?raw=true)
<p align="center"> Slika 4. Prijava korisnika i registracija novog korisnika</p>
Administrator, odnosno trener unosi korisničko ime i lozinku na formi za login i ukoliko su uneseni podaci ispravni otvara se početna forma koja dohvaća podatke iz baze i prikazuje podatke o registriranim trenerima na kojoj trener može registrirati novog trenera. Prilikom registracije novog trenera u formi za registraciju trenera unose se podaci o novom treneru te se ti podaci spremaju u bazu. Zatim se ta forma zatvara i vraća se na početnu formu.

### 3.3.2. Slučaj korištenja Upravljanje utakmicama
Za ovaj slučaj prethodno je bilo potrebno da se korisnik prijavi u sustav, te da odabere u glavnom izborniku opciju Upravljanje utakmicama. Slučaj korištenja "Upravljanje utakmicama" omogućuje vođenje rasporeda utakmica u obliku dodavanja, ažuriranja i brisanja termina utakmica.

![](https://github.com/foivz/r19008/blob/master/dokumentacija/DijagramAktivnosti_IzmjenaOdabraneUtakmice.png?raw=true)
<p align="center"> Slika 5. Izmijena odabrane utakmice</p>
Pokretanjem forme za upravljanje utakmicama kluba nam se dohvaćaju podaci o svim utakmicama iz baze podataka. Zatim se prosljeđuju na formu i tamo prikazuju. Prikazom svih utakmica trener odabire željenu utakmicu te ju može izmijeniti. Izmjenom odabrane utakmice otvara se nova forma za izmjenu utakmice. Zatim se dohvaćaju i proslijeđuju podaci aplikaciji gdje je vidljiv prikaz odabrane utakmice. Nakon toga korisnik izmjenjuje podatke o odabranoj utakmici te sprema promjene. Promjene se spremaju u bazu podataka i zatvara se forma za izmjenu utakmice te se otvara početna forma za upravljanje svim utakmicama.

### 3.3.3. Slučaj korištenja Upravljanje statistikom
Za ovaj slučaj prethodno je bilo potrebno da se korisnik prijavi u sustav, te da odabere u glavnom izborniku opciju Upravljanje statistikom. Ovaj slučaj korištenja omogućuje pregled, dodavanje i ažuriranje na razini igrača i razini kluba. Na razini igrača prikazuje aktivne igrače na pojedinim utakmicama, njihove minutaže i broj postognutih poena. Na razini kluba prikazuje omjer pobjeda i poraza te razliku primljenih i postignutih poena.

![](https://github.com/foivz/r19008/blob/master/dokumentacija/Dijagram%20aktivnosti%20za%20prikaz%20statistike%20igraca%20na%20utakmici.png?raw=true)
<p align="center"> Slika 6. Pregled statistike igrača na određenoj utakmici</p>
Pokretanjem forme za upravljanjem statistikom aplikacija dohvaća podatke o svim odigranim utakmicama iz baze podataka. Nakon toga se navedeni podaci prosljeđuju nazad korisniku u čitljivom obliku na formi. Zatim, kada korisnik odabere utakmicu sa popisa aplikacija inicijalizira posebnu formu za prikaz statistike odabrane utakmice te dohvaća statistiku utakmice i popis igrača kao i statistiku pojedinog igrača na toj utakmici iz baze podataka te ih prikazuje korisniku koji nakon pregleda ima mogućnost odabira igrača sa popisa aktivnih igrača na utakmici te forma osvježava prikaz statistike igrača ovisno o korisnikovom odabiru.

### 3.3.4 Slučaj korištenja Upravljanje aktivnostima
Za ovaj slučaj prethodno je bilo potrebno da se korisnik prijavi u sustav, te da odabere u glavnom izborniku opciju Upravljanje aktivnostima. Slučaj korištenja "Upravljanje aktivnostima" omogućuje pregled upravljanje prisustvima na treninzima i pregled mjesečnih uplata po pojedinim igračima.
 
![](https://github.com/foivz/r19008/blob/master/dokumentacija/Dijagram%20slijeda%20evidentiranja%20stanja%20clanarina%20igraca.png?raw=true)
<p align="center"> Slika 7. Evidentiranje stanja članarina pojedinih igrača za odabranu članarinu</p>
Kada trener pokrene formu za prikaz aktivnosti i odabere članarinu s popisa pokreće se i prikazuje forma s evidencijom stanja članarina pojedinih igrača koje se dohvaćaju iz baze podataka. Trener zatim ima mogućnosti izmjene članarine za pojedinog igrača, dodavanje novog igrača na evidenciju te brisanje odabranog igrača sa evidencije. Ovisno o odabiru forma za prikaz stanja članarina izvršava upit nad bazom podataka te osvježava prikaz podataka na formi sa ažuriranim podacima.

 
![](https://github.com/foivz/r19008/blob/master/dokumentacija/Dijagram%20slijeda%20za%20upravljanje%20prisustvom%20na%20treningu.png?raw=true)
<p align="center"> Slika 8. Upravljanje prisustvom igrača na treningu</p>
Na korisnikov zahtjev za upravljanjem prisustvom igrača na treninzima aplikacija prvobitno otvara popis održanih treninga koji se dohvaća iz baze podataka i prikazuje korisniku na formi. Nakon odabira treninga otvara se nova forma koja dohvaća odabrani trening te popis svih igrača od kojih se očekuje prisustvo na treningu. Navedeni podaci se prikazuju korisniku na formi te nakon odabir igrača sa popisa korisnik ima mogućnost ažurirati status njegovog prisustva na treningu. Nakon promjena podaci se ažuriraju u bazi i te se korisniku prikazuju osvježeni podaci.

### 3.3.5. Upravljanje treninzima
Za ovaj slučaj prethodno je bilo potrebno da se korisnik prijavi u sustav, te da odabere u glavnom izborniku opciju Upravljanje treninzima. Slučaj korištenja "Upravljanje treninzima" omogućuje pregled, dodavanje i ažuriranje termina treninga za igrače.

![](https://github.com/foivz/r19008/blob/master/dokumentacija/DijagramSlijeda_BrisanjeTreninga.png?raw=true)
<p align="center"> Slika 9. Brisanje selektiranog treninga</p>
Na trenerov zahtjev za upravljanjem treninzima aplikacija otvara formu za upravljanje treninga na kojem je vidljiva lista svih treninga koja se dohvaća iz baze podataka. Trener selektira željeni trening te bira opciju za brisanje selektiranog treninga. Trening se u bazi podataka obriše pa se forma za upravljanje treninga osvježi te se prikaže novo ažurirana forma.

## 3.4. Dijagram klasa
Dijagram klasa aplikacije prikazuje kompletan uvid u klase i njihovu povezanost u aplikaciji.
![](https://github.com/foivz/r19008/blob/master/dokumentacija/Dijagram%20klasa.jpeg?raw=true)
<p align="center"> Slika 10. Dijagram klasa aplikacije</p>