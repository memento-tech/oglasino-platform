# Kako da povežete svoju WooCommerce prodavnicu sa platformom Oglasino

Imate veb prodavnicu. Oglasino može automatski da prikazuje vaše proizvode kao oglase. Podesite jednom, i posle toga se cene, fotografije i zalihe ažuriraju same.

Ovaj vodič vas vodi kroz sve, korak po korak. Ne treba vam nikakvo tehničko znanje. Ako umete da koristite WooCommerce admin stranicu, umete i ovo.

Ako negde zapnete, pišite nam: **support@oglasino.com**.

## Šta je uvoz prodavnice?

Uvoz prodavnice povezuje vašu WooCommerce prodavnicu sa platformom Oglasino. Evo cele ideje u četiri rečenice:

1. U svojoj prodavnici stavite **oznaku** (malu etiketu, na engleskom "tag") na svaki proizvod koji želite na Oglasino.
2. Oglasino čita te proizvode iz vaše prodavnice i pravi oglase od njih.
3. Od tada Oglasino redovno proverava vašu prodavnicu. Ako promenite cenu ili fotografiju, ili se proizvod rasproda, oglas se ažurira sam.
4. Više nikada ne morate ručno da unosite proizvode.

Dve važne stvari pre nego što počnete:

- **Oglasino može samo da čita vašu prodavnicu. Nikada ne može da je menja.** Napravićete poseban ključ koji dozvoljava samo čitanje ("Read"). Ništa što mi radimo ne može da dirne vašu prodavnicu.
- **Ništa se ne pojavljuje na Oglasino bez vaše dozvole.** Novi proizvodi prvo prolaze kratak pregled kod našeg tima, a i posle odobrenja _vi_ odlučujete kada postaju vidljivi.

## Pre nego što počnete

Treba vam:

- WooCommerce (WordPress) prodavnica koja je na internetu, sa adresom koja počinje sa `https://`.
- Admin pristup toj prodavnici.
- Oglasino nalog sa **potvrđenom email adresom**.
- Oko 15 do 20 minuta.

Oglasino će vas usput pitati i za dve stvari, ako ih još niste uneli:

- **Vaš status prodavca.** Oglasino mora da zna da li prodajete kao trgovac ili kao fizičko lice. Ako to još niste naveli, bićete pitani pre povezivanja.
- **Vaš podrazumevani grad.** Oglasi iz vaše prodavnice dobijaju vaš podrazumevani grad. Ako ga nemate, videćete obaveštenje **Postavite podrazumevani grad**. Pritisnite **Dodaj/Promeni lokaciju**, izaberite grad i nastavite.

## Brzi početak

Ceo proces, u jednoj listi. Svaki korak je objašnjen niže.

1. U WooCommerce-u napravite oznaku (na primer `oglasino`).
2. Stavite tu oznaku na svaki proizvod koji želite na Oglasino.
3. U WooCommerce-u napravite API ključ sa dozvolom **Read**. Kopirajte oba ključa koja dobijete.
4. Na Oglasino otvorite profil, izaberite **Moja prodavnica** i pritisnite **Poveži WooCommerce**.
5. Unesite adresu prodavnice i nalepite oba ključa.
6. Unesite svoju oznaku.
7. Proverite kategoriju koju Oglasino predlaže za svaku kategoriju vaše prodavnice, i proverite filtere.
8. Pritisnite **Pošalji na pregled** i sačekajte. Naš tim sve proverava.
9. Kada se pregled završi, dobijate obaveštenje. Otvorite **Spremno za sinhronizaciju** i objavite odobrene proizvode.

Od tog trenutka vaša prodavnica i Oglasino ostaju usklađeni automatski.

## Korak 1: Pripremite svoju WooCommerce prodavnicu

Sve u ovom koraku se dešava na vašoj **WooCommerce admin stranici**, ne na Oglasino.

### Napravite oznaku

Oznaka je samo etiketa. Njome kažete "želim _ovaj_ proizvod na Oglasino". Uvoze se samo označeni proizvodi. Sve ostalo u vašoj prodavnici se ignoriše.

1. U WordPress admin meniju idite na **Products → Tags**.
2. U polje **Name** upišite oznaku koju ćete koristiti za Oglasino. `oglasino` je dobar, jednostavan izbor, ali ime birate sami. Zapamtite ga, trebaće vam kasnije.
3. Kliknite **Add new tag**.
4. Vaša nova oznaka se pojavljuje u listi desno.

![Pravljenje oznake u WooCommerce-u](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/woo-product-tags-page.png)

### Stavite oznaku na proizvode

Sada označite proizvode koje želite na Oglasino. Najbrže je označiti više proizvoda odjednom:

1. Idite na **Products → All Products**.
2. Štiklirajte kućicu pored svakog proizvoda koji želite na Oglasino. Možete štiklirati kućicu na samom vrhu da izaberete celu stranicu.
3. U padajućem meniju **Bulk edit** iznad liste izaberite **Edit**, pa kliknite **Apply**.

![Biranje proizvoda za grupno označavanje](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/woo-bulk-tag-select.png)

4. Iznad proizvoda se otvara panel. Nađite polje **Tags**, upišite svoju oznaku (`oglasino`) i kliknite **Update**.

![Upisivanje oznake u panelu za grupno menjanje](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/woo-bulk-tag-apply.png)

Ti proizvodi su sada označeni za Oglasino.

Za označavanje jednog proizvoda, na primer novog koji dodate sledećeg meseca: otvorite proizvod za izmenu, nađite kutiju **Product tags** sa desne strane, upišite oznaku i ažurirajte proizvod.

![Označavanje jednog proizvoda](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/woo-product-tag-single.png)

### Napravite API ključ

API ključ je kao posebna lozinka. On dozvoljava da Oglasino _pročita_ proizvode iz vaše prodavnice. Napravićete ga samo sa dozvolom **Read**. To znači da Oglasino može da gleda, ali nikada ne može ništa da menja ili briše u vašoj prodavnici.

Ključ dolazi u dva dela: **Consumer key** i **Consumer secret**. Kopiraćete oba i nalepiti ih na Oglasino u Koraku 2.

1. U WordPress admin meniju idite na **WooCommerce → Settings**.
2. Otvorite karticu **Advanced**.
3. Kliknite **REST API keys**.
4. Kliknite **Add key**.

![Gde se pravi API ključ](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/woo-rest-api-page.png)

5. Popunite formu:
   - **Description:** upišite `Oglasino`, da znate čemu ključ služi.
   - **User:** izaberite svoj admin nalog.
   - **Permissions:** izaberite **Read**. Ne "Read/Write", samo **Read**. To je garancija da Oglasino nikada ne može da menja vašu prodavnicu.
6. Kliknite **Generate API key**.

![Popunjavanje forme za ključ](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/woo-api-key-form.png)

7. Sledeća stranica prikazuje vaša dva ključa: **Consumer key** (počinje sa `ck_`) i **Consumer secret** (počinje sa `cs_`). **Kopirajte oba odmah** i nalepite ih negde na sigurno, na primer u belešku na računaru.

**Važno:** WooCommerce prikazuje tajni ključ **samo ovaj jedan put**. Ako napustite stranicu bez kopiranja, ne možete ga vratiti. Morali biste da obrišete ključ i napravite novi. Zato kopirajte oba, odmah.

![Odmah kopirajte oba ključa](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/woo-api-key-generated.png)

Vaša prodavnica je spremna. Sada na Oglasino.

## Korak 2: Povežite prodavnicu na Oglasino

### Otvorite stranicu Moja prodavnica

Prijavite se na Oglasino, otvorite profil i izaberite **Moja prodavnica**. Ta stranica je polazna tačka za sve u ovom vodiču.

Pritisnite **Poveži WooCommerce**. Počinje kratak čarobnjak od pet koraka.

![Moja prodavnica pre povezivanja](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-shop-intro.png)

Možete stati i vratiti se kad god želite. Ništa nije konačno dok na kraju ne pritisnete **Pošalji na pregled**. Kada se vratite na nezavršen nacrt, možete nastaviti, ili pritisnuti **Odbaci nacrt** i početi ispočetka. Oglasino traži potvrdu pre nego što odbaci nacrt.

### Izaberite platformu

Izaberite **WooCommerce** i pritisnite **Nastavi**.

![Biranje WooCommerce platforme](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-shop-platform.png)

### Povežite svoju prodavnicu

Tri polja:

- **URL prodavnice**: adresa vaše prodavnice, počinje sa `https://`. Na primer `https://vasaprodavnica.rs`.
- **Consumer ključ**: nalepite ključ `ck_...` koji ste kopirali u Koraku 1.
- **Consumer tajna**: nalepite ključ `cs_...`.

Dva polja za ključeve prikazuju tačke umesto onoga što nalepite. Pritisnite ikonicu oka (**Prikaži vrednost**) ako želite da proverite.

![Unošenje adrese prodavnice i ključeva](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-wizard-credentials.png)

Ispod polja, u istom koraku, nalaze se prekidači vaše veze. Sve ih možete promeniti kasnije, zato se ovde ne zadržavajte dugo:

- **Automatski aktiviraj uvezene proizvode**. Uključeno: proizvodi postaju vidljivi čim se uvezu. Isključeno: proizvodi se i dalje sinhronizuju, ali ostaju sakriveni dok ih ne aktivirate. To nije isto što i Pauza, koja u potpunosti zaustavlja sinhronizaciju.
- **Automatsko objavljivanje posle prve provere** i **Automatsko objavljivanje posle kasnijih provera**: da li odobreni proizvodi posle pregleda postaju vidljivi sami, ili čekaju vas. Korak 4 ih objašnjava.
- **Interval sinhronizacije (minuti)**: koliko često proveravamo promene u vašoj prodavnici. Počinje od 360, što je na svakih 6 sati. Minimum je 60; manji broj se podiže na 60.

![Prekidači i interval sinhronizacije](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-wizard-switches.png)

Pritisnite **Nastavi**.

### Oznake proizvoda

Ovaj korak se zove **Sajtovi i oznake**. U polje **Oznake proizvoda** unesite oznaku koju ste napravili u Koraku 1.

Uvoze se samo proizvodi koji nose tu oznaku. Možete uneti više oznaka, odvojenih zarezima. Važi bilo koja od njih.

![Unošenje oznake](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-wizard-sites-tags.png)

Kada pritisnete **Nastavi**, Oglasino se povezuje sa vašom prodavnicom i sve proverava. Vidite poruku „Provera prodavnice…“. Ako nešto nije u redu, dobijate jasnu poruku. Dve najčešće:

- „Prodavnica je odbila vaše API ključeve. Proverite ključ i tajnu, i da li ključ ima dozvolu za čitanje.“
- „Ne možemo da pristupimo vašoj prodavnici. Proverite adresu i da li je sajt dostupan.“

Jedna prodavnica može biti povezana samo sa jednim Oglasino nalogom. Ako je vaša već povezana sa drugim nalogom, Oglasino vam to javlja.

### Povezivanje kategorija

Sada Oglasino čita vaše označene proizvode i grupiše ih po kategorijama _vaše_ prodavnice. Za svaku svoju kategoriju kažete kojoj **Oglasino kategoriji** ti proizvodi pripadaju. Primer: vaša kategorija "Vunene čarape" ide u Oglasino kategoriju „Donji veš i čarape“.

Da bi išlo brže, Oglasino predlaže kategoriju za svaku vašu. Na trenutak možete videti poruku „AI predlaže kategorije…“. Zatim svaki red prikazuje predloženu kategoriju sa oznakom **Predloženo**.

![Kategorije vaše prodavnice sa predloženim Oglasino kategorijama](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-wizard-mapping.png)

Šta radite u ovom koraku:

- **Proverite svaki predlog.** Red prikazuje samo poslednji deo naziva kategorije, a isti naziv postoji i pod ženama, i pod muškarcima, i pod decom. Pritisnite red da ga otvorite, pa otvorite polje ispod **Povežite ovu kategoriju sa:** da vidite u kojoj grupi je kategorija. Promenite je ako nije dobra.
- **Dajte kategoriju svakom redu koji je nema.** Takav red nosi oznaku „1 bez kategorije“. Predlog se ne nađe uvek.
- U otvorenom redu vidite i njegove proizvode. Kategorija reda važi za **svaki proizvod u njemu**, osim ako jednom proizvodu date **njegovu** kategoriju. Kategorija samog proizvoda uvek ima prednost.

**Nastavi** ostaje sivo dok svaki proizvod ne dobije kategoriju.

**Niste sigurni koja kategorija odgovara?** Izaberite onu koja vam deluje najbliže i nastavite. Naš tim tokom pregleda proverava svaki proizvod i ispravlja kategorije gde treba.

### Filteri

Filteri su sitni detalji po kojima kupci sužavaju pretragu, kao što su stanje (novo ili korišćeno) i isporuka. Oglasi sa dobrim filterima se češće pronalaze.

Filteri se nalaze unutar svake kategorije vaše prodavnice, ispod polja za kategoriju. Podešavate ih **jednom po kategoriji**, i svaki proizvod u njoj ih koristi.

- Filter sa oznakom **Obavezno** mora imati vrednost. Na početku je to **Stanje**. Ono stiže već podešeno na **Novo nekorišćeno**. Ako prodajete korišćenu robu, promenite ga.
- Filter _dostupnosti_ se vodi automatski, prema zalihama u vašoj prodavnici. Njega nikada ne podešavate.

![Filteri jedne kategorije vaše prodavnice](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-wizard-filters.png)

Jedan proizvod može imati svoje vrednosti. U otvorenom redu pritisnite **Izmeni filtere** na tom proizvodu i promenite šta treba. Vrednost koju sami postavite na proizvodu nosi oznaku **Izmenjeno**, a **Vrati na sekciju** je vraća.

![Filteri jednog proizvoda](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-wizard-product-filters.png)

### Pregledajte i pošaljite

Poslednji korak prikazuje sažetak: vašu prodavnicu, vašu oznaku, koliko je kategorija povezano, i vaše prekidače. I još jednu stvar, jasno napisanu:

> Kada pošaljete, vaši proizvodi idu nama na pregled. Ništa se ne pojavljuje na sajtu dok ne bude odobreno.

Zadovoljni ste sažetkom? Pritisnite **Pošalji na pregled**.

![Završni sažetak](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-wizard-review.png)

## Korak 3: Pregled

Kada pošaljete, **Moja prodavnica** prikazuje **Čeka pregled**. Evo šta to znači:

- Naš tim gleda svaki proizvod koji ste poslali: nazive, fotografije, kategorije. Svaki se odobrava, ili odbija uz kratak razlog. Ako ste negde izabrali pogrešnu kategoriju, mi je ispravljamo.
- **Dok je pregled otvoren, sve što ste poslali je zaključano.** Ne možete da menjate te proizvode, i ne vidite odluke dok se donose. Sve odluke stižu **odjednom**, kada se pregled završi.
- Vaša prodavnica sve vreme radi normalno. Pregled se tiče samo onoga što je na Oglasino.

![Dok vaš pregled traje](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-pending-review.png)

Kada se pregled završi, dobijate obaveštenje u aplikaciji i emailom. Zatim:

- **Odobreni proizvodi** su spremni za objavljivanje. Pogledajte sledeći korak.
- **Odbijeni proizvodi**, ako ih ima, pojavljuju se na stranici **Problemi**, svaki sa svojim razlogom. Pogledajte "Kada nešto bude odbijeno" niže.

Ponekad vezu ne možemo da odobrimo uopšte. Tada **Moja prodavnica** prikazuje „Vaša veza nije odobrena“ sa našim razlogom. Možete ispraviti šta treba, ili pritisnuti **Zatraži još jedan pregled**.

## Korak 4: Objavite svoje proizvode

Oglas nikada ne postaje vidljiv bez vaše odluke. Odobrenje našeg tima nije objavljivanje. Objavljujete _vi_, ili uključite prekidač koji objavljuje umesto vas.

Otvorite **Spremno za sinhronizaciju**. Ovde čeka svaki odobren proizvod koji još nije objavljen.

- Pritisnite **Objavi** na jednom proizvodu, štiklirajte nekoliko i pritisnite **Objavi izabrano**, ili pritisnite **Objavi sve**. Pre nego što objavi sve, Oglasino traži potvrdu.
- Oglasino zatim sam pokreće sinhronizaciju. Kada se završi, objavljeni proizvodi su vidljivi oglasi.
- Ponekad je red onemogućen uz napomenu, na primer „Izmena kategorije je na čekanju za ovaj proizvod.“ Blokiran je samo taj red. Sve ostalo može da ide.

![Objavljivanje sa stranice Spremno za sinhronizaciju](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-ready-for-sync.png)

**Ne želite da pritiskate svaki put?** Dva prekidača iz Koraka 2 to rešavaju:

- **Automatsko objavljivanje posle prve provere**: kada se vaš prvi pregled završi, odobreni proizvodi odmah postaju vidljivi.
- **Automatsko objavljivanje posle kasnijih provera**: isto, za svaki pregled posle prvog.

Kada su oba isključena, sve vas čeka na stranici Spremno za sinhronizaciju. Prekidači su na stranici **Moja prodavnica**, u kartici **Podešavanja sinhronizacije**. Promenite šta želite i pritisnite **Sačuvaj podešavanja**.

![Vaša podešavanja sinhronizacije](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-connection-settings.png)

## Moja prodavnica, kada ste povezani

Posle prvog pregleda vaša veza je aktivna i **Moja prodavnica** se menja. Od vrha ka dnu prikazuje:

- vašu vezu: adresu prodavnice, kraj vašeg ključa, vašu oznaku;
- **Poslednja sinhronizacija**: kada je Oglasino poslednji put proverio vašu prodavnicu i šta je uradio;
- pet stranica: **Proizvodi prodavnice**, **Mapiranja kategorija**, **Novi proizvodi**, **Spremno za sinhronizaciju** i **Problemi**. Broj pored stranice **Problemi** kaže koliko stvari vas tamo čeka;
- **Oznake proizvoda**, sa dugmetom **Uredi**, gde dodajete ili menjate oznake;
- **Podešavanja sinhronizacije**;
- **Zatvori vezu**.

![Pet stranica na stranici Moja prodavnica](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-shop-hub.png)

## Kako radi sinhronizacija

"Sinhronizacija" znači da Oglasino proverava vašu prodavnicu.

**Šta se automatski ažurira na vašim vidljivim oglasima:**

- Promene cene.
- Promene naziva, opisa i fotografija.
- Zalihe: proizvod koji se rasproda automatski se sklanja. Kada se vrati na zalihe, vraća se i oglas.
- Novi označeni proizvodi se _otkrivaju_. Pojavljuju se na stranici **Novi proizvodi** i tamo vas čekaju.

**Šta se nikada ne dešava automatski:** objavljivanje novog oglasa. Novi proizvodi uvek prolaze pregled, a zatim stranicu Spremno za sinhronizaciju ili vaš prekidač za automatsko objavljivanje.

**Praćenje sinhronizacije.** Dok sinhronizacija traje, **Moja prodavnica** prikazuje „Sinhronizacija je u toku“. Možete napustiti stranicu. Kada se završi, **Poslednja sinhronizacija** prikazuje rezultat i brojeve: kreirano, ažurirano, nepromenjeno, deaktivirano, ponovo aktivirano, uklonjeno, preskočeno i ponovo mapirano. Ako su neki proizvodi preskočeni, red ispod brojeva kaže zašto.

Ako sinhronizacija ne uspe, vidite „Poslednja sinhronizacija nije uspela“ sa razlogom, na primer „Vaša prodavnica trenutno nije dostupna. Sinhronizacija će biti ponovljena kasnije.“

![Rezultat poslednje sinhronizacije](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-sync-card.png)

**Vreme i kontrola:**

- Koliko često proveravamo određuje **Interval sinhronizacije** u kartici **Podešavanja sinhronizacije**. Počinje od svakih 6 sati. Minimum je 60 minuta.
- Ne želite da čekate? Pritisnite **Sinhronizuj sada**. To možete jednom na sat.
- **Pauziraj** zaustavlja sinhronizaciju dok ne pritisnete **Nastavi**.
- Dok sinhronizacija traje, ova dugmad su isključena.

## Dodavanje novih proizvoda kasnije

Ovo je svakodnevna rutina, i kratka je:

1. U WooCommerce-u stavite svoju oznaku na novi proizvod. To je jedino što radite u svojoj prodavnici.
2. Pri sledećoj sinhronizaciji proizvod se pojavljuje na stranici **Novi proizvodi**. Proizvodi su grupisani po kategorijama vaše prodavnice.
3. Otvorite grupu. Svaki proizvod obično već ima kategoriju, iz vašeg mapiranja. Promenite je ako želite. Proizvod bez kategorije ne može da se pošalje: „Izaberite kategoriju pre slanja.“
4. Pritisnite **Izmeni filtere** na proizvodu ako mu trebaju njegove vrednosti filtera.
5. Štiklirajte proizvode i pritisnite **Pošalji izabrano**.
6. Oni idu na pregled. Kada se završi, dobijate obaveštenje, a odobreni proizvodi stižu na **Spremno za sinhronizaciju**, kao i obično.

![Novi proizvodi vas čekaju](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-new-products.png)

Možete početi da koristite i drugu oznaku. Na stranici **Moja prodavnica** pritisnite **Uredi** pored **Oznake proizvoda** i dodajte je. Proizvodi sa tom oznakom pojavljuju se na stranici **Novi proizvodi** posle sledeće sinhronizacije.

## Upravljanje oglasima

**Proizvodi prodavnice** prikazuje svaki oglas koji je došao iz vaše prodavnice. Svaka kartica pokazuje kada je oglas poslednji put sinhronizovan.

![Oglasi iz vaše prodavnice](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-shop-products.png)

Pritisnite proizvod da otvorite **Funkcije**:

- **Pregledaj proizvod**: vidite oglas onako kako ga vide kupci.
- **Pogledaj u prodavnici**: otvara proizvod u vašoj prodavnici.
- **Zatraži promenu kategorije**: pogledajte sledeći odeljak.
- **Izmeni filtere**: podešavate vrednosti filtera samo za ovaj proizvod.

![Funkcije jednog proizvoda](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-product-actions.png)

Dobro je znati:

- Oglasima uvezenim iz vaše prodavnice _upravlja vaša prodavnica_. Proizvod menjate u WooCommerce-u, ne na Oglasino, a promene stižu pri sledećoj sinhronizaciji.
- **Da sklonite jedan oglas**, skinite mu oznaku u svojoj prodavnici. Sklanja se pri sledećoj sinhronizaciji. Vratite oznaku i oglas se vraća.
- Oglas može nositi oznaku **Sakriveno**. To se dešava kada u promeni kategorije izaberete „Sakrij do odluke“. Pritisnite **Prikaži** na njemu da ga ponovo prikažete.

## Promena kategorije

Kategorija određuje gde kupci nalaze vaš proizvod, zato naš tim potvrđuje svaku promenu. Postoje dve vrste.

**Promena kategorije jednog proizvoda.** Na stranici **Proizvodi prodavnice** pritisnite proizvod i izaberite **Zatraži promenu kategorije**. U polju **Nova kategorija** izaberite kategoriju, podesite filtere pod **Filteri za novu kategoriju**, i izaberite šta se dešava dok zahtev čeka:

- **Ostavi aktivno**: oglas ostaje aktivan u trenutnoj kategoriji dok ne odlučimo. Ovo je uobičajen izbor.
- **Sakrij do odluke**: oglas se sklanja dok ne odlučimo.

Zatim pritisnite **Pošalji zahtev za promenu**. Ako je odobren, promena se primenjuje sama. Ako je odbijen, sve ostaje kako je bilo, a razlog nalazite na stranici **Problemi**. Dok zahtev čeka, proizvod nosi oznaku **Na proveri**.

**Promena kategorije za jednu kategoriju vaše prodavnice.** Stranica **Mapiranja kategorija** prikazuje svaku kategoriju vaše prodavnice sa njenom podrazumevanom kategorijom (**Podrazumevana kategorija**). Nju dobijaju novi proizvodi te kategorije.

- Pritisnite **Promeni podrazumevanu kategoriju**, u polju **Nova kategorija** izaberite kategoriju, izaberite **Ostavi aktivno** ili **Sakrij do odluke**, i pritisnite **Pošalji zahtev za promenu**.
- Kada se promena odobri, ažuriraju se i proizvodi koji već koriste tu podrazumevanu kategoriju. Proizvodi kojima ste dali njihovu kategoriju se ne diraju.
- Red bez podrazumevane kategorije ima **Postavi podrazumevanu kategoriju**. Radi na isti način.
- Podrazumevana kategorija koju je naš tim potvrdio nosi oznaku **Potvrđeno**.
- Dok je otvoren pregled koji se tiče tog reda, umesto dugmeta vidite „Zaključano dok provera traje“.

![Promena podrazumevane kategorije jedne kategorije vaše prodavnice](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-category-mappings.png)

## Promena filtera kasnije

Filtere možete menjati u bilo kom trenutku. **Promene filtera ne idu na pregled.**

- **Za celu kategoriju:** na stranici **Mapiranja kategorija** pritisnite **Filteri sekcije** u redu, promenite vrednosti i pritisnite **Sačuvaj filtere**. Važe za svaki proizvod te kategorije, osim za proizvode koji imaju svoje vrednosti.
- **Za jedan proizvod:** na stranici **Proizvodi prodavnice** pritisnite proizvod i izaberite **Izmeni filtere**. Na stranici **Novi proizvodi** pritisnite **Izmeni filtere** u njegovom redu.
- Filteri sa oznakom **Obavezno** moraju uvek imati vrednost. Možete je promeniti, ali ne možete je ostaviti praznu.
- Filter _dostupnosti_ prati zalihe vaše prodavnice i ne može se menjati.

Pošto promene filtera ne idu na pregled, postoji ograničenje koliko ih možete napraviti za kratko vreme. Primetićete ga samo ako nešto sa vaše strane pošalje veoma mnogo promena odjednom.

![Filteri jedne kategorije vaše prodavnice](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-filter-popup.png)

## Kada nešto bude odbijeno

Ponekad naš tim odbije proizvod ili promenu kategorije. Sve što traži vašu pažnju nalazi se na jednoj stranici: **Problemi**. Deo stranice se prikazuje samo kada u njemu nečega ima.

- **Odbijeni proizvodi**, svaki sa razlogom koji je naš tim naveo.
- **Odbijene promene kategorije**, sa dugmetom **Ponovo zatraži promenu**.
- **Preskočeni proizvodi**: proizvodi koje sinhronizacija nije mogla da uveze. Svaki ima svoj razlog i kaže na kome je potez: nešto što treba ispraviti u vašoj prodavnici, privremeni problem koji se sam pokušava ponovo, ili nešto na našoj strani. Ispravite proizvod u svojoj prodavnici i pritisnite **Pokušaj ponovo**, ili sačekajte sledeću sinhronizaciju.

![Stranica Problemi](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/sr/app-issues.png)

**Ne slažete se sa odlukom?** Pritisnite **Zatraži još jedan pregled**. Možete dodati napomenu za pregledača, do 500 znakova. Napišite šta je pregledač možda propustio. O rezultatu dobijate obaveštenje.

Dok je vaš zahtev otvoren, umesto dugmeta stoji red „Već imate otvoren zahtev za ovo. Sačekajte odluku.“ Posle drugog odbijanja iste stvari, novi pregled možete zatražiti za nekoliko dana.

## Oznake: sva pravila

Oznaka je vaš volan. Evo svega što promena oznake radi:

| Ovo uradite u svojoj prodavnici                   | Šta se dešava na Oglasino                                                                             |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Dodate svoju oznaku na proizvod                   | Pojavljuje se na stranici **Novi proizvodi** i čeka da ga pošaljete na pregled                        |
| Skinete oznaku sa vidljivog proizvoda             | Oglas se sklanja pri sledećoj sinhronizaciji. Ništa se ne briše                                       |
| Vratite oznaku                                    | Oglas se vraća pri sledećoj sinhronizaciji                                                            |
| Zamenite jednu svoju oznaku drugom svojom oznakom | Ništa se ne menja                                                                                     |
| Proizvod nosi više vaših oznaka                   | U redu je. Važi bilo koja od njih                                                                     |
| Potpuno obrišete proizvod u WooCommerce-u         | Uklanja se i njegov Oglasino oglas. Ako ga kasnije ponovo napravite, kreće ispočetka kao nov proizvod |

## Pauziranje ili zatvaranje veze

**Pauziraj**, na stranici **Moja prodavnica**, u potpunosti zaustavlja sinhronizaciju dok ne pritisnete **Nastavi**. Ništa se ne ažurira i ništa se ne otkriva. Vaši oglasi ostaju kakvi jesu. Koristite to za godišnji odmor ili održavanje prodavnice.

Veza može i sama da se pauzira:

- **Vaši ključevi su prestali da rade**, na primer zato što je ključ obrisan u WooCommerce-u. **Moja prodavnica** prikazuje „Veza sa vašom prodavnicom je prestala da radi“. Ponovo nalepite oba ključa i pritisnite **Ponovo proveri**.
- **Nedostaje vaš status prodavca.** Vidite „Sinhronizacija je pauzirana dok ne navedete svoj status prodavca.“ Navedite ga na svom profilu i sinhronizacija se nastavlja.

**Zatvori vezu** završava celu stvar. Zatvaranje uvek pita šta treba da se desi sa vašim uvezenim oglasima, i vi birate. Među izborima su:

- **Zadrži moje oglase**: ostaju na Oglasino i postaju obični oglasi koje sami uređujete, više nisu vezani za vašu prodavnicu.
- **Deaktiviraj moje oglase**: sakriveni su i više nisu vezani za vašu prodavnicu. Kasnije ih možete ponovo aktivirati i uređivati.

Za potvrdu ukucate reč **ZATVORI**. Veza ne može da se zatvori dok sinhronizacija traje.

## Ograničenja i pravila

Sve na jednom mestu:

- **Dozvola API ključa:** uvek **Read**. Oglasino nikada ne piše u vašu prodavnicu.
- **Adresa prodavnice:** mora da počinje sa `https://`.
- **Jedna prodavnica, jedan nalog.** Prodavnica može biti povezana sa jednim Oglasino nalogom.
- **Interval sinhronizacije:** minimum 60 minuta. Počinje od svakih 6 sati.
- **Sinhronizuj sada:** jednom na sat.
- **Ponovni pokušaj za preskočene proizvode:** do 10 proizvoda na sat.
- **Ograničenje broja proizvoda:** obično ga nema. Oglasino može da postavi ograničenje koliko proizvoda jedna veza sme da uveze. Proizvodi preko njega pojavljuju se pod **Preskočeni proizvodi**.
- **Napomena za pregledača:** do 500 znakova, i nije obavezna.
- **Nazivi i opisi:** veoma dugi se skraćuju da stanu u oglas: nazivi na 80 znakova, opisi na 2000.
- **Promene filtera:** bez pregleda, ali važi ograničenje.
- **Valuta prodavnice:** valuta vaše prodavnice mora biti ona koju Oglasino podržava. Ako nije, to vam javljamo pri povezivanju.

## Treba vam pomoć?

Pišite na **support@oglasino.com**. Navedite adresu svoje prodavnice i šta ste pokušavali da uradite, i rešićemo to zajedno.
