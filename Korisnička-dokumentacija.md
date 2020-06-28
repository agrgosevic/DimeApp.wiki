# Uvod
Aplikacija "Dime" namijenjena je kao programska potpora upravljanju košarkaškog kluba za mlađe uzraste. Aplikacijom bi upravljale ovlaštene osobe, odnosno treneri kluba. Glavni cilj aplikacije bio bi lakše upravljenje igračima, upravljanje aktivnostima kluba i igrača, upravljanje treninzima i utakmicama, praćenje osobne statistike igrača i kluba, kao i uvid u plaćene članarine. Ovom aplikacijom bi se prethodno navedene opcije mogle jednostavno i lagano pohranjivati i ažurirati te bi svi podaci bili na jednom mjestu.

***

# Izgled aplikacije
## Prijava
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Prijava.JPG?token=AI3YTIUUBTSQGLJM3WBC4I25DEN4E)

Prije svega korisnik mora unijeti svoje korisničko ime i lozinu kako bi se prijavio i počeo rad u aplikaciji. Ukoliko korisnik nema svoj račun, drugi korisnik ga može registrirati. Nakon što se unesu podaci za prijavu prelazi se na glavni izbornik.

## Glavni izbornik
![](https://github.com/foivz/r19008/blob/master/dokumentacija/Forma%20Glavni%20izbornik.PNG?raw=true)

Slika prikazuje glavni izbornik koji se otvara nakon uspješne prijave u aplikaciju. Klikom na gumb "Igrači" otvara se nova forma koja je vezana za sve igrače kluba. Klikom na gumb "Korisnici" otvara se nova forma koja je vezana za sve korisnike aplikacije. Klikom na gumb "Treninzi" otvara se nova forma koja prikazuje sve termine treninga kluba. Klikom na gumb "Utakmice" otvara se nova forma koja prikazuje sve termine utakmica kluba. Klikom na gumb "Statistika" otvara se nova forma koja prikazuje statistiku pojedine utakmice i pojedinih igrača. Klikom na gumb "Aktivnosti" otvara se nova forma gdje je vidljiv popis održanih treninga i popis članarina. U nastavku će navedene funkcionalnosti biti detaljnije objašnjene. 

## Popis korisnika
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Korisnik%20prikaz.JPG?token=AI3YTISTJ35SYXRH6I5RLO25DEN5O)
Na zaslonu korisnici nalazi se kompletan popis korisnika s njihovim podacima. Korisnik ima tri opcije na ovom prozoru. Može dodati novog korisnika klikom na gumb „Dodaj korisnika“. Klikom na „Uredi korisnika“ otvara se prozor na kojem se određeni podaci mogu izmijeniti. Moguće je obrisati bilo kojeg korisnika klikom na „Obriši korisnika“.

### Dodavanje korisnika
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Korisnik%20Dodaj.JPG?token=AI3YTIQZNKA6WNIXEZ3MYYK5DEN5E)

Na prozoru za dodavanje i uređivanje korisnika upisuju se podaci o korisniku. Ime, prezime, e-mail, korisničko ime i lozinka te se odabire uloga u padajućem izborniku koji sadrži sve moguće uloge. Podaci se spremaju klikom na gumb „Spremi“.

## Popis igrača
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Igra%C4%8D%20prikaz.JPG?token=AI3YTIWKNNSZFJC7OWCWTMK5DEN5W)
Na zaslonu igrači nalazi se kompletan popis igrača s njihovim podacima. Korisnik ima tri opcije na ovom prozoru. Može dodati novog igrača klikom na gumb „Dodaj igrača“. Klikom na „Uredi igrača“ otvara se prozor na kojem se određeni podaci mogu izmijeniti. Moguće je obrisati bilo kojeg igrača klikom na „Obriši igrača“.

### Dodavanje igrača
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Igra%C4%8D%20dodaj.JPG?token=AI3YTIUIVP7H4BMDPLIHUVC5DEN54)

Na prozoru za dodavanje i uređivanje igrača upisuju se podaci o igraču. Ime, prezime, datum rođenja, visina, težina, i broj igrača. Podaci se spremaju klikom na gumb „Spremi“.

## Treninzi
![](https://github.com/foivz/r19008/blob/master/dokumentacija/FormaUpravljanjeTreninzima.PNG?raw=true)

Slika prikazuje formu koja dohvaća sve treninge iz baze podataka. Klikom na gumb „Dodaj trening“ otvara se nova forma u kojoj trener može dodati novi trening u aplikaciju. Klikom na gumb „Izmijeni“ otvara se nova forma u kojoj trener može izmijeniti podatke o već postojećem treningu. Selektiranjem određenog treninga i klikom na gumb „Obriši“ trener može obrisati selektirani trening. Klikom na gumb „Pomoć(F1)“ ili pritiskom tipke F1 na tipkovnici otvara se forma koja sadržava upute za korištenje trenutne forme. 

### Dodaj trening
![](https://github.com/foivz/r19008/blob/master/dokumentacija/FormaDodajTrening.PNG?raw=true)

Slika prikazuje formu koja služi za dodavanje novog treninga. Korisnik treba unijeti datum i vrijeme, napomenu, izabrati tip treninga i korisnika. Klikom na gumb „Spremi“ dodaje se novi trening u aplikaciju. Klikom na gumb „Odustani“ forma se zatvara i vraća se na formu za upravljanje treninzima. Klikom na gumb „Pomoć(F1)“ ili pritiskom tipke F1 na tipkovnici otvara se forma koja sadržava upute za korištenje trenutne forme.

### Izmijeni trening
![](https://github.com/foivz/r19008/blob/master/dokumentacija/FormaIzmijeniTrening.PNG?raw=true)

Slika prikazuje formu koja služi za izmijenu podataka već postojećeg treninga. Nakon što trener izmijeni(ili ostavi kakvi su bili podaci) podatke, klikom na gumb „Spremi“ sprema promjene. Klikom na gumb „Odustani“ forma se zatvara i vraća se na formu za upravljanje treninzima. Klikom na gumb „Pomoć(F1)“ ili pritiskom tipke F1 na tipkovnici otvara se forma koja sadržava upute za korištenje trenutne forme.

## Utakmice
![](https://github.com/foivz/r19008/blob/master/dokumentacija/FormaUpravljanjeUtakmicama.PNG?raw=true)

Slika prikazuje formu koja dohvaća sve utakmice iz baze podataka. Klikom na gumb „Dodaj utakmicu“ otvara se nova forma u kojoj trener može dodati novu utakmicu u aplikaciju. Klikom na gumb „Izmijeni“ otvara se nova forma u kojoj trener može izmijeniti podatke o već postojećoj utakmici. Selektiranjem određene utakmice i klikom na gumb „Obriši“ trener može obrisati selektiranu utakmicu. Klikom na gumb „Pomoć(F1)“ ili pritiskom tipke F1 na tipkovnici otvara se forma koja sadržava upute za korištenje trenutne forme.

### Dodaj utakmicu
![](https://github.com/foivz/r19008/blob/master/dokumentacija/FormaDodajUtakmicu.PNG?raw=true)

Slika prikazuje formu koja služi za dodavanje nove utakmice. Korisnik treba unijeti datum i vrijeme, opis, zabijene poene, primljene poene, izabrati tip utakmice, protivnika i korisnika. Klikom na gumb „Spremi“ dodaje se nova utakmica u aplikaciju. Klikom na gumb „Odustani“ forma se zatvara i vraća se na formu za upravljanje utakmicama. Klikom na gumb „Pomoć(F1)“ ili pritiskom tipke F1 na tipkovnici otvara se forma koja sadržava upute za korištenje trenutne forme.

### Izmijeni utakmicu
![](https://github.com/foivz/r19008/blob/master/dokumentacija/FormaIzmijeniUtakmicu.PNG?raw=true)

Slika prikazuje formu koja služi za izmijenu podataka već postojeće utakmice. Nakon što trener izmijeni(ili ostavi kakvi su bili podaci) podatke, klikom na gumb „Spremi“ sprema promjene. Klikom na gumb „Odustani“ forma se zatvara i vraća se na formu za upravljanje utakmicama. Klikom na gumb „Pomoć(F1)“ ili pritiskom tipke F1 na tipkovnici otvara se forma koja sadržava upute za korištenje trenutne forme.

## Upravljanje statistikom

### Popis odigranih utakmica
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Popis%20odigranih%20utakmica.PNG?token=AI3YS7RBMJOZLXWZOGESU725DFBF6)

Za prikaz statistike određene utakmice korisnik najprije odabire utakmicu sa popisa odigranih utakmica zatim klikne na gumb "Odaberi". Nakon klika na gumb "Odaberi" otvara se novi prozor sa pregledom statistike odabrane utakmice.

Za izlaz iz upravljanja statistikama i povratak nazad u glavni izbornik treba kliknuti na "X" u gornjem desnom kutu prozora.

### Pregled statistike odabrane utakmice
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Statistika%20odabrane%20utakmice.PNG?token=AI3YS7VKIJJJO3TJGZUT5WK5DFBJ6)

U gornjem lijevom kutu je osnovna statistika i informacije sa odabrane utakmice, dok je na desnom dijelu prozora statistika odabranog igrača sa popisa aktivnih igrača na odabranoj utakmici. Za promjenu prikaza statistike igrača korisnik odabire drugog igrača sa popisa te se statistika sa desne strane automatski osvježava.

Za dodavanje igrača u statistiku utakmice korisnik mora najprije kliknuti na gumb "Dodaj igrača", za izmjenu mora prvo odabrati igrača sa popisa te zatim stisnuti na gumb "Izmjeni statistiku" te za brisanje igrača sa popisa također ga treba prvo označiti i zatim stisnuti na gumb "Obriši igrača".

Legenda statistike:
* SB% - postotak realizacije slobodnih bacanja
* 2P% - postotak realizacije poena za 2
* 3P% - postotak realizacije poena za 3

Za povratak nazad na popis odigranih utakmica treba kliknuti na "X" u gornjem desnom kutu prozora.

### Dodavanje i izmjenjivanje statistike igrača
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Dodaj-izmjeni%20statistiku%20igraca.PNG?token=AI3YS7R2OPSLHFFLLEEANXC5DFBLC)

Ako korisnik dodaje novog igrača treba ga prvo izabrati iz padajućeg izbornika te popuniti sva polja vezana za statistiku igrača te stisnuti na gumb "Spremi" da bi se statistika spremila.

Ako korisnik izmjenjuje statistiku igrača jednostavno treba samo izmjeniti polja koje treba te stisnuti na gumb "Spremi" da bi se statistika spremila.

Za povratak nazad na prikaz statistika treba kliknuti na "X" u gornjem desnom kutu prozora.

## Upravljanje aktivnostima

### Popis održanih treninga i mjesečnih članarina
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Popis%20aktivnosti.PNG?token=AI3YS7QDOAPDYNBGVIKPVH25DFBL6)

Na lijevoj strani prozora moguć je uvid u popis održanih treninga dok je na desnoj strani uvid u mjesečne članarine. Crveno obojane članarine su one članarine koje još uvijek sadrže dužnike za platiti dok su zeleno obojane članarine one članarine koje su u cijelosti plaćene. Bijelo obojanje članarine su one koje još ne sadrže igrače na svojim popisima.

Za prikaz evidencije prisustva igrača određenog treninga ili evidencije članarina za određeno razdbolje korisnik najprije mora odabrati željeni trening/članarinu sa popisa te stisnuti na gumb "Odaberi" ispod popisa treninga/članarina i otvoriti će se novi prozor s evidencijom.

Za dodavanje novih članarina u popis članarina korisnik mora kliknuti na gumb "Kreiraj članarinu", za izmjenu roka uplate određene članarine mora označiti članarinu s popisa te stisnuti na gumb "Izmjeni članarinu" te za brisanje članarine sa popisa također ju mora označiti i stisnuti na gumb "Obriši članarinu".

Za povratak nazad na glavni izbornik treba kliknuti na "X" u gornjem desnom kutu prozora.

### Upravljanje evidencijom odabranog treninga
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Evidencija%20prisustva.PNG?token=AI3YS7WPHNXRYLANQUYQBG25DFBNG)

Za izmjenu prisustva pojedinog igrača na treningu korisnik prvo odabire igrača s popisa te odabire jednu od dviju opcija: "Prisutan" ili "Odsutan" te mora stisnuti na gumb "Spremi" kako bi se informacija spremila.

Za dodavanje igrača na evidenciju korisnik prvo odabire igrača iz padajućeg izbornika te mora stisnuti na gumb "Dodaj igrača na popis".

Za brisanje igrača sa evidencije korisnik prvo odabire igrača sa popisa te mora stisnuti na gumb "Obriši igrača s popisa".

Za povratak nazad na popis aktivnosti treba kliknuti na "X" u gornjem desnom kutu prozora.

### Upravljanje evidencijom stanja odabrane članarine za pojedine igrače
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Evidencija%20stanja%20clanarina.PNG?token=AI3YS7WJHZWUBHHB5ZIBYWC5DFBN4)

Za izmjenu stanja članarine pojedinog igrača s popisa korisnik prvo odabire igrača s popisa te odabire jednu od dviju opcija: "Plaćeno" ili "Nije plaćeno" te mora stisnuti na gumb "Spremi" kako bi se informacija spremila.

Za dodavanje igrača na evidenciju korisnik prvo odabire igrača iz padajućeg izbornika te mora stisnuti na gumb "Dodaj igrača na popis".

Za brisanje igrača sa evidencije korisnik prvo odabire igrača sa popisa te mora stisnuti na gumb "Obriši igrača s popisa".

Za povratak nazad na popis aktivnosti treba kliknuti na "X" u gornjem desnom kutu prozora.

### Dodavanje i izmjenjivanje članarina
![](https://raw.githubusercontent.com/foivz/r19008/master/dokumentacija/Dodaj-izmjeni%20clanarinu.PNG?token=AI3YS7URDQOCDFPKCA6VNAK5DFBOK)

Ako korisnik dodaje novu članarinu najprije mora ispuniti sva polja te stisnuti na gumb "Spremi" da bi se članarina spremila.

Ako korisnik izmjenjuje rok uplate članarine jednostavno samo mora izmjeniti datum roka te stisnuti na gumb "Spremi" da bi se članarina spremila.

Za povratak nazad na popis aktivnosti treba kliknuti na "X" u gornjem desnom kutu prozora.


