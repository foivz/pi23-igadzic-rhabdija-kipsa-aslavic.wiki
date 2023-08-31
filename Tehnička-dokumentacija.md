# 1. Specifikacija korisničkih zahtjeva 

## 1.1 Namjena dokumenata 

Ovaj dokumente je namijenjen članovima projektnog tima koji su odgovorni za realizaciju funkcionalnosti i provjeru valjanosti cjelokupnog sustava CoffeeApp, ali također i naručitelju aplikacije. Ovaj dokument omogućuje uvid u sve funkcionalne i nefunkcionalne zahtjeve, te detaljno opis svake od njih. 

## 1.2 Korisnici aplikacije 

* Administrator - posjeduje glavnu ulogu u aplikaciji. Ovlast dodjele uloga i uklanjanje istih. Također ima uvid u trenutno stanje zaliha pića i aktivnih narudžbi. 

* Registrirani korisnik - osoba koje je izvršila registraciju u sustav, odnosno kreirala korisnički račun. Korisnik se nalazi u bazi podataka. Korisnici imaju mogućnost prijave u sustav putem QR koda koji će biti dodijeljen prilikom završetka registracije. 

* Glavni konobar - osim funkcionalnosti za pregled naručenih pića za stolove od strane gostiju, također ima uvid u raspored kada koji zaposlenik treba raditi. Omogućuje se pregled zaliha i mogućnost naručivanja novih zaliha. 

* Konobar - osoba koja koristi aplikaciju za pregled naručenih pića i izdavanje računa za goste. 

## 1.3 Funkcionalni zahtjevi

Oznaka | Naziv | Kratki opis 
------ | ----- | -----------  
F01 | Registracija korisnika | Omogućavamo administratoru da regisitra svoje nove konobare i dodjeljuje svakom konobaru (zaposleniku) korisničko ime i lozinku, također korisnici kojima se nudi usluga biti će generiran QR kod s kojim se mogu prijaviti. 
F02 | Prijava u aplikaciju | Registrirani korisnici se početkom rada moraju prijaviti u aplikaciju uz pomoć dobivenog korisničkog imena i lozinke, dok se kupci prijavljuju sa unosom korisničkog imena i lozinke.
F03 | Kreiranje rasporeda za zaposlenike | Glavni konobar će moći krajem svakog tjedna kreirati raspored za zaposlenike kako bi mogli znati koje smjene odrađuje koji zaposlenik. 
F04 | Pregled kataloga proizvoda | Administrator uvijek ima uvid u stanje dostupnih pića na zalihi te uvijek može napraviti ispis trenutnog stanja.
F05 | Plaćanje naručenih pića | Konobar ima pregled narudžbi po stolovima i izradu računa na temelju odabrane narudžbe.
F06 | Upravljanje korisnicima | Administrator se može u bilo kojem trenutku prijaviti i vidjeti koji zaposlenik trenutno radi i može raditi izmjene u slučaju greške i kreirati raspored za zaposlenike.
F07 | Narudžba kupca | Kupac odabire u katalogu željeno piće koje stiže konobaru za izradu.
F08 | Prijava manjka robe i narudžba | Glavni konobar ima mogučnost naručivanje robe koja je manjka na zalihama i ispis narudžbenice. 
F09 | Kupnja karata za posebene događaje | Kupcima omogućujemo kupnju karata za posebene događaje 
F10 | Rezervacija stola | Kupac se prijavi, dobiva uvid slobodnih stolova koji se mogu rezervirati. 
F11 | Slanje obavijesti članskim kupcima o novim promocijama | Članski kupci će primati obavijesti o novim promocijama kafića, kako bi uvijek znali koje su aktualne promocije.
F12 | Inventura | Administrator može provesti inventuru usporedbom prodane robe, trenutnog stanja i početnog, odnosno naručene robe. 

## 1.4 Nefunkcionalni zahtjevi 

Izvedba 

* Aplikacija mora raditi bez iznimka.
* Brza obrada korisničkih podataka.

Pouzdanost 

* Konobar uvijek ima uvid u aktivne narudžbe. 
* Korisnici mogu naručiti piće samo preko skeniranog QR koda iz kataloga pića.
* Glavni konobar uvijek može dorađivati smjene konobara. 

Dizajn 

* User-friendly dizajn - jednostavan dizajn i lako snalaženje u aplikaciji. 

Sigurnost 

* Sigurnost osobnih podataka.
* Sigurnost prilikom plaćanja u aplikaciji. 

## 1.5 Korisnička dokumentacija

Na početnoj stranici aplikacije CoffeeApp svaki korisnik ima mogućnost izbora kreiranja vlastitog računa sa kojim pristupa aplikaciji, prijave ukoliko je već postojeći korisnik. Tijekom korištenja aplikacije, korisniku se mogu javiti odgovarajuće poruke sustava:

1. Prilikom registracije: 

* "Unos ne može biti prazan!" - Ukoliko prilikom kreiranja korisničkog profila korisnik klikne na gumb za pohraniti podatke, a bilo koje polje unosa (jedno ili više) ostavi prazno. Dakle, sva polja moraju biti popunjena.
* "Korisnik sa tim username-om već postoji!" - Ukoliko prilikom kreiranja korisničkog profila korisnikov odabran username već postoji u bazi korisnika, ali je korišten od strane drugog korisnika.
* "Lozinke se ne podudaraju!" - Ukoliko prilikom unosa lozinke u polja Lozinka i Ponovljena lozinka korisnik ne unese istu lozinku. Ova procedura je implementirana iz razloga da korisnik prilikom kreiranja profila obrati pažnju da pažljivo unese lozinku, u slučaju da greškom pritisne krivu tipku ili slično.
* "E-mail nije odgovarajućeg formata" - Ukoliko korisnik prilikom kreiranja korisničkog profila u polje za e-mail unese neki niz znakova koji nisu odgovarajućeg oblika. (e-mail mora biti u obliku npr. [ivo.ivic@foi.hr](mailto:ivo.ivic@foi.hr)).

2. Prilikom prijave: 

* "Unos ne može biti prazan!" - Ukoliko prilikom prijave u sustav korisnik klikne na gumb za prijavu, a bilo koje polje unosa (jedno ili više) ostavi prazno. Dakle, sva polja moraju biti popunjena.
* "Korisnik ne postoji!" - Ukoliko prilikom prijave u sustav korisnik klikne na gumb za prijavu, a username koji je unio u polje za username ne postoji u bazi korisnika.
* "Lozinka nije dobra!" - Ukoliko prilikom prijave u sustav korisnik klikne na gumb za prijavu, a lozinka koju je unio ne odgovara korisniku sa username-eom kojim se pokušava prijaviti.

3. Prilikom kreiranja posebnog događaja: 

* "Datum nije odabran" - Prilikom kreiranja događaja moramo odabrati datum na koji će se određeni događaj izvoditi, također ne možemo odbrati datum poslije trenutnog, odnosno sadašnjeg datuma. 
* "Obaveznost karte nije označena" - Na određeni događaj se može staviti je li karta potrebna ili nije. Kako bi omogućili korisnicima kupnju karte, ako je potrebna. 
* "Naziv događaja mora biti unesen" - Prilikom samog kreiranja događaja moramo reći korisnicima o kakvog se događaju radi, putem malog opisa ili samog naslova događaja. 

# 2. Dizajn sustava aplikacije 

## 2.1 Arhitektura sustava

Na fotografiji je prikazana arhitektura sustava koja se sastoji od SQL servera, baze podataka (eng. Database), vidljive aplikacije, računala te korisnika (eng. Users). Zahtjevi za korištenje su računalo koje ima instaliran windows te stabilna internet konekcija.

<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/234605952-5658c947-1f30-405f-9a00-27d5dd14b282.jpg" alt="Arhitektura sustava">
</p>
<p align="center">
Slika 1. Arhitektura sustava
</p>


## 2.2 Dijagram slučajeva korištenja 

U svrhu jasnog prikazivanja funkcionalnosti sustava na način koji je razumljiv korisnicima, izradili smo prikazani dijagram slučajeva korištenja (engl. Use-Case Diagram). Preko dijagrama slučajeva korištenja se opisuje što sustav radi ovisno o perspektivi navedenih uloga, odnosno primarnih učesnika, s lijeve strane dijagrama. Uloge su "Registrirani korisnik", "Konobar", "Glavni konobar" te "Administrator". Svaka uloga ima svoju razinu ovlasti te korisnicima nije bitno kako sustav funkcionira interno. S desne strane dijagrama se nalazi sekundarni učesnik, odnosno baza podataka iz koje se podaci mogu čitati te, ovisno o ulozi, mijenjati i dodavati. Registrirani korisnici mogu pregledati korisničke upute, prijaviti se, generirati QR kod za registraciju, pregledati katalog aktivnih pića, naručiti piće (ili pića), rezervirati stol (ili više njih) te kupiti karte za veće događaje. Konobari samo mogu preuzeti narudžbu kupca, dok glavni konobar može još i kreirati raspored i nabavljati pića ovisno o manjcima na zalihama. Uloga administratora uključuje sve funkcije glavnog konobara te dodatno upravljanje korisnicima, kreiranje većih događaja i inventuru.

<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_UseCase.png" alt="Use case dijagram">
</p>
<p align="center">
Slika 2. Use case diagram
</p>

## 2.3. F01 - Registracija korisnika
Funkcionalnost Registracije u aplikaciju se realizira uz pomoć forme za registraciju, autentikatora koji provjerava unesene podatke, repozitorija korisnika koji predstavlja korisnike upisane u bazu podataka te klase Korisnik koja opisuje strukturu jedne instance korisnika. Za registraciju je potrebno upisati točan username i točnu lozinku, nakon čega se provjeravaju unešeni podaci te uloga korisnika. Ukoliko se krivo unesu podaci, prikazuje se poruka o neispravnom unosu te se ponovno moraju točno unijeti podaci za registraciju.

### 2.3.1. Dijagram aktivnosti za registraciju korisnika
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/RegistracijaKorisnikaDijagramAktivnosti.png">
</p>

### 2.3.2. Dijagram klasa za registraciju korisnika
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/RegistracijaKorisnikaDijagramKlasa.jpg">
</p>

## 2.4. F02 - Prijava u aplikaciju
Funkcionalnost prijave u aplikaciju se realizira uz pomoć forme za prijavu, autentikatora koji provjerava unesene podatke, repozitorija korisnika koji predstavlja korisnike upisane u bazu podataka te klase Korisnik koja opisuje strukturu jedne instance korisnika. Za prijavu je potrebno upisati točan username i točnu lozinku, nakon čega se provjeravaju unešeni podaci te uloga korisnika. Ukoliko se krivo unesu podaci, prikazuje se poruka o neispravnom unosu te se ponovno moraju točno unijeti podaci za prijavu.
### 2.4.1. Dijagram klasa za prijavu u aplikaciju
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_Prijava_Class.png">
</p>

### 2.4.2. Dijagram aktivnosti za prijavu u aplikaciju
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_Prijava_Activity.png">
</p>

## 2.5. F03 - Kreiranje rasporeda za zaposlenike
Funkcionalnost kreiranja rasporeda za zaposlenike se realizira kroz glavnu formu rasporeda, formu s podacima stavke, repozitorijem stavaka koji predstavlja već unesene stavke rasporeda te klasom StavkaRasporeda koja prikazuje strukturu jedne stavke rasporeda. Glavna forma rasporeda prikazuje tablični pregled dana, smjene i zaposlenika u smjeni te može biti prikazana bilo kojem konobaru. Glavni konobar i administrator imaju ovlasti promjene rasporeda te samo oni mogu pristupiti formi s podacima stavke. Ta se forma otvara prilikom unosa nove stavke rasporeda ili pri promjeni postojeće stavke rasporeda.
### 2.5.1. Dijagram klasa za kreiranje rasporeda
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_UnosRasporeda_Class.png">
</p>

### 2.5.2. Dijagram aktivnosti za kreiranje rasporeda
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_UnosRasporeda_Activity.png">
</p>

## 2.6. F04 - Pregled kataloga proizvoda
Korisnik ima mogućnost pregledavanja kataloga proizvoda pri samom otvaranju. Kroz formu PrikazArtikala je omogućen prikaz kataloga, koji sortira sve artikle prema cijeni.

### 2.6.1. Dijagram aktivnosti za pregled kataloga proizvoda
<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/235375537-bfa35ee0-d7e5-491a-a48d-c471c57371e9.jpeg">
</p>

### 2.6.2 Dijagram klasa za pregled kataloga proizvoda
<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/235375576-f8841294-db03-4057-b2ab-a0375fa2852f.jpeg">
</p>

### 2.6.2 Dijagram slijeda za pregled kataloga proizvoda
<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/235375593-54b98670-bc94-48d7-90ea-aca3091fcf63.jpeg">
</p>


## 2.7. F05 - Plaćanje naručenih pića
Funkcionalnost plaćanja naručenih pića tj. narudžbi se realizira kroz formu Plaćanja Narudžbe, repozitorija narudžbi te klase narudžba koja predstavlja jednu instancu objekta narudžba. Forma prikazuje tablicu aktivnih narudžbi, nakon što korisnik odabere neku od ponuđenih narudžbi omogućava mu se da klikne na gumb Plati narudžbu te se status te narudžbe mijenja iz statusa "aktivno" u "placeno".

### 2.7.1. Dijagram aktivnosti za plaćanje naručenih pića
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/Pla%C4%87anjeNarudzbeDijagramAktivnosti.jpg">
</p>

### 2.7.2. Dijagram klasa za plaćanje naručenih pića
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/Pla%C4%87anjeNarudzbeDijagramKlasa.jpg">
</p>

### 2.7.3. Dijagram slijeda za plaćanje naručenih pića
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/PlacanjeNarudzbeDijagramSlijeda.jpg">
</p>

## 2.8. F06 - Upravljanje korisnicima
Funkcionalnost Upravljanja korisnicima se realizira kroz 5 formi (glavne-Upravljanje korisnicima, forme za raspored, forme za korisnike, te 2 forme za unos/izmjenupodataka od rasporeda/korisnika), 2 repozitorija(jedan za rasporede i jedan za korisnike) i dvije klase(Korisnik, Raspored) koje sluze za instanciraje samih objekata. Na glavnoj formi se odabire želi li se ulaziti u formu za raspored ili u formu za korisnike. Na svakoj od te dvije forme se može vidjeti tablica njihovih objekata te se može otvoriti nova forma za Unos/izmjenu podataka.

### 2.8.1. Dijagram aktivnosti za upravljanje korisnicima
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/UpravljanjeKorisnicimaDijagramAkivnosti.jpg">
</p>

### 2.8.2. Dijagram klasa za upravljanje korisnicima
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/UpravljanjeKorisnicimaDijagramKlasa.jpg">
</p>

### 2.8.3. Dijagram slijeda za upravljanje korisnicima
<p align="center">
<img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/UpravljanjeKorisnicimaDijagramSlijeda.jpg">
</p>

## 2.9. F07 - Narudžba kupca
Kupac ima mogućnost naručivanja pića kroz formu koja prikazuje katalog trenutno aktivnih pića. Katalog se prikazuje uz pomoć klase repozitorija svih artikla, u kojima su navedeni naziv artikla, jedinična cijena artikla te vrsta artikla. Kupac ima mogućnost odjednom naručiti više istih artikla uz pomoć numeričke kontrole na formi te može naručiti različite artikle koje dodaje u cjelokupnu narudžbu. Dok je kupac spreman naručiti, šalje narudžbu u repozitorij, gdje ju dalje preuzima zaposlenik.
### 2.9.1. Dijagram klasa za narudžbu kupca
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_NarudzbaKupca_Class.png">
</p>

### 2.9.2. Dijagram aktivnosti za narudžbu kupca
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_NarudzbaKupca_Activity.png">
</p>

## 2.10. F08 - Prijava manjka robe i narudžba
Glavni konobar i administrator imaju mogućnost pregleda manjkova robe te nabave robe koje manjka. Forma za manjke robe prikazuje sve artikle kojima je količina na zalihi manja ili jednaka 5 jedinica, te klikom na gumb "Naruči sve" se generira i ispisuje narudžbenica za sve artikle koje je potrebno nabaviti.
### 2.10.1. Dijagram klasa za prijavu manjka robe i narudžbu
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_PrijavaManjkaNarudzba_Class.png">
</p>

### 2.10.2. Dijagram aktivnosti za prijavu manjka robe i narudžbu
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/CoffeeApp_PrijavaManjkaNarudzba_Activity.png">
</p>

## 2.11. F09 - Kupnja karata za posebne događaje
Funkcionalnost kupnje karata se realizira kroz jednu formu, repozitorij i klasu. Na formi se odabire u tablici jedan od dostupnih događaja za koji se želi kupiti karta, te se klikom na gumb "Kupi kartu" dodaje nova karta u repozitorij karti.
### 2.11.1. Dijagram aktivnosti za kupnju karata za posebne događaje
Pregled, kreiranje i mijenjanje događaja od strane administratora
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/assets/78971394/18f0786b-f23e-4505-adf6-66e6c7bb4eb9">
</p>

Pregled događaja i kupnja karata te poništavanje kupljenih karata od strane korisnika
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/assets/78971394/f96ca8ce-6f64-4ad7-862c-28288437e825">
</p>


### 2.11.2. Dijagram klasa za kupnju karata za posebne događaje
Dodavanje događaja od strane Administratora
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/assets/78971394/0c4f86e8-54ba-43f3-8283-7ce9b2c25c1e">
</p>
Kupnja karata i poništavanje karata od strane korisnika


### 2.11.3. Dijagram slijeda za kupnju karata za posebne događaje
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/KupnjaKarataDijagramSlijeda.jpg">
</p>

## 2.12. F10 - Rezervacija stola
Funkcionalnost rezervacije stolaa se realizira kroz jednu formu, repozitorij i klasu. Na formi se odabire u tablici jedan od dostupnih stolova za koji se želi uzeti rezervacija, te se klikom na gumb "Rezerviraj stol" mijenja status stola iz "dostupno" u "rezervirano".

### 2.12.1. Dijagram aktivnosti za rezervaciju stola
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/RezervacijaStolaDijagramAktivnosti.jpg">
</p>

### 2.12.2. Dijagram klasa za rezervaciju stola
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/RezervacijaStolaDijagramKlasa.jpg">
</p>

### 2.12.3. Dijagram slijeda za rezervaciju stola
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/RezervacijaStolaDijagramSlijeda.jpg">
</p>

## 2.13. F11 - Slanje obavijesti članskim kupcima o novim promocijama
Funkcionalnost dodavanje obavijesti od strane administratora. Obavijesti poprimaju atribute ime, opis te datum i vrijeme objavljivanja obavijesti te se one kao takve prikazuju administratoru te se šalju korisnicima.

### 2.13.1. Dijagram aktivnosti za slanje obavijesti članskim kupcima o novim promocijama

Od strane administratora
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/assets/78971394/eb2615e1-a95a-4174-9c44-ef2ae6caa9bd">
</p>

Od strane korisnika
<p align="center">
 <img widht="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/assets/78971394/0d20d846-519d-47ef-90b7-b3f3121af894"
</p>



### 2.13.2. Dijagram klasa za slanje obavijesti članskim kupcima o novim promocijama

<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/235376778-4fce3798-6437-45e9-9dc6-abbf2272d679.jpeg">
</p>


### 2.13.3. Dijagram slijeda za slanje obavijesti članskim kupcima o novim promocijama

<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/235376805-177c2c16-549a-419f-a510-444f60e638f9.jpeg">
</p>


## 2.14. F12 - Administracija radnog vremena kafića
Funkcija gdje administrator može za svaki dan vidjeti određeno radno vrijeme, također može za pojedini dan odrediti od kad do kad kafić radi.
Uz to, korisnik ima pregled radnog vremena

### 2.14.1 Dijagram aktivnosti za radno vrijeme

Od strane administratora
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/assets/78971394/53ff0296-eafb-4e07-bc34-0da0ff9af977">
</p>
Od strane korisnika
<p align="center">
 <img width="100%" src="https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/assets/78971394/7ed91b0c-72c9-4937-bd61-b85a69524389">
</p>




### 2.14.2 Dijagram klasa za inventuru

<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/235376408-322f580a-7bca-4674-9344-c1305b2067c0.jpeg">
</p>

### 2.14.3. Dijagram slijeda za inventuru
<p align="center">
 <img width="100%" src="https://user-images.githubusercontent.com/78971394/235376738-d72d6bba-b048-4580-aafe-cf59c8625def.jpeg">
</p>


## 3. ERA Model

![ERA Model](https://github.com/foivz/pi23-igadzic-rhabdija-kipsa-aslavic/blob/master/Documentation/ERA_Model.png)


