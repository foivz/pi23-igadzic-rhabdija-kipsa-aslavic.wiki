# 1. Specifikacija korisničkih zahtjeva 

## 1.1 Namjena dokumenata 

Ovaj dokumente je namijenjen članovima projektnog tima koji su odgovorni za realizaciju funkcionalnosti i provjeru valjanosti cjelokupnog sustava CoffeeApp, ali također i naručitelju aplikacije. Ovaj dokument omogućuje uvid u sve funkcionalne i nefunkcionalne zahtjeve, te detaljno opis svake od njih. 

## 1.2 Korisnici aplikacije 

* Administrator - posjeduje glavnu ulogu u aplikaciji. Ovlast dodjele uloga i uklanjanje istih. Također ima uvid u trenutno stanje zaliha pića i aktivnih narudžbi. 

* Registrirani korisnik - osoba koje je izvršila registraciju u sustav, odnosno kreirala korisnički račun. Korisnik se nalazi u bazi podataka. Korisnici imaju mogućnost prijave u sustav putem QR koda koji će biti dodijeljen prilikom završetka registracije. 

* Glavni konobar - osim funkcionalnosti za pregled naručenih pića za stolove od strane gostiju, također ima uvid u raspored kada koji zaposlenik treba raditi. Omogućuje se pregled zaliha i mogućnost naručivanja novih zaliha. 

* Konobar - osoba koja koristi aplikaciju za pregled naručenih pića i izdavanje računa za goste. 

## 1.3 Funkcionalni zahtjevi

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Registracija korisnika | Omogućavamo administratoru da regisitra svoje nove konobare i dodjeljuje svakom konobaru (zaposleniku) korisničko ime i lozinku, također korisnici kojima se nudi usluga biti će generiran QR kod s kojim se mogu prijaviti. 
F02 | Prijava u aplikaciju | Registrirani korisnici se početkom rada moraju prijaviti u aplikaciju uz pomoć dobivenog korisničkog imena i lozinke, dok se kupci prijavljuju sa dobivenim QR kodom ili unosom korisničkog imena i lozinke.
F03 | Kreiranje rasporeda za zaposlenike | Glavni konobar će moći krajem svakog tjedna kreirati raspored za zaposlenike kako bi mogli znati koje smjene odrađuje koji zaposlenik. 
F04 | Pregled kataloga proizvoda | Administrator uvijek ima uvid u stanje dostupnih pića na zalihi te uvijek može napraviti ispis trenutnog stanja.
F05 | Plaćanje naručenih pića | Konobar ima pregled narudžbi po stolovima i izradu računa na temelju odabrane narudžbe.
F06 | Upravljanje korisnicima | Administrator se može u bilo kojem trenutku prijaviti i vidjeti koji zaposlenik trenutno radi i može raditi izmjene u slučaju greške i kreirati raspored za zaposlenike.
F07 | Narudžba kupca | Kupac odabire u katalogu željeno piće koje stiže konobaru za izradu.
F08 | Prijava manjka robe i narudžba | Glavni konobar ima mogučnost naručivanje robe koja je manjka na zalihama i ispis narudžbenice. 
F09 | Kupnja karata za posebene događaje | Kupcima omogućujemo kupnju karata za posebene događaje 
F10 | Rezervacija stola | Kupac se QR kodom prijavi, dobiva uvid slobodnih stolova koji se mogu rezervirati. 
F11 | Slanje obavijesti članskim kupcima o novim promocijama | Članski kupci će primati obavijesti o novim promocijama kafića, kako bi uvijek znali koje su aktualne promocije.
F12 | Inventura | Administrator može provesti inventuru usporedbom prodane robe, trenutnog stanja i početnog, odnosno naručene robe. 