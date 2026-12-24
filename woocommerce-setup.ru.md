# Kak podklyuchit' vash magazin WooCommerce k Oglasino

U vas yest' internet-magazin. Oglasino mozhet avtomaticheski pokazyvat' vashi tovary kak obyavleniya. Vy nastraivayete odin raz, i posle etogo tseny, fotografii i ostatki obnovlyayutsya sami.

Eto rukovodstvo provedet vas cherez vse, shag za shagom. Tekhnicheskiye znaniya ne nuzhny. Yesli vy umeyete pol'zovat'sya admin-panel'yu WooCommerce, vy spravites'.

Yesli gde-to zastryanete, napishite nam: **support@oglasino.com**.

## Chto takoye import magazina?

Import magazina svyazyvayet vash magazin WooCommerce s Oglasino. Vsya ideya v chetyrekh predlozheniyakh:

1. V svoyem magazine vy stavite **teg** (nebol'shuyu metku) na kazhdyy tovar, kotoryy khotite videt' na Oglasino.
2. Oglasino chitayet eti tovary iz vashego magazina i sozdayet iz nikh obyavleniya.
3. S etogo momenta Oglasino regulyarno proveryayet vash magazin. Yesli vy izmenite tsenu ili fotografiyu, ili tovar zakonchitsya, obyavleniye obnovitsya samo.
4. Vam bol'she nikogda ne nuzhno vvodit' tovary vruchnuyu.

Dve vazhnye veshchi pered nachalom:

- **Oglasino mozhet tol'ko chitat' vash magazin. Izmenit' yego on ne mozhet nikogda.** Vy sozdadite dlya nas spetsial'nyy klyuch s pravom "Read". Nichto iz togo, chto my delayem, ne mozhet zatronut' vash magazin.
- **Nichto ne poyavlyayetsya na Oglasino bez vashego razresheniya.** Novye tovary snachala prokhodyat korotkuyu proverku nashey komandoy, i dazhe posle odobreniya _vy_ reshayete, kogda oni stanut vidimymi.

## Pered nachalom

Vam nuzhny:

- Magazin WooCommerce (WordPress), kotoryy rabotayet v internete, s adresom, kotoryy nachinayetsya s `https://`.
- Dostup administratora k etomu magazinu.
- Akkaunt Oglasino s **podtverzhdennym adresom email**.
- Primerno 15–20 minut.

Po puti Oglasino sprosit u vas yeshche dve veshchi, yesli vy ikh yeshche ne ukazali:

- **Vash status prodavtsa.** Oglasino dolzhen znat', prodayete vy kak torgovets ili kak chastnoye litso. Yesli vy yeshche ne ukazali eto, vas sprosyat pered podklyucheniyem.
- **Vash gorod po umolchaniyu.** Obyavleniya iz vashego magazina poluchayut vash gorod po umolchaniyu. Yesli yego net, vy uvidite soobshcheniye **Ukazhite gorod po umolchaniyu**. Nazhmite **Ustanovit'/obnovit' mestopolozheniye**, vyberite gorod i prodolzhayte.

## Bystryy start

Ves' protsess odnim spiskom. Kazhdyy shag obyasnen nizhe.

1. V WooCommerce sozdayte teg (naprimer, `oglasino`).
2. Postav'te etot teg na kazhdyy tovar, kotoryy khotite videt' na Oglasino.
3. V WooCommerce sozdayte API-klyuch s pravom **Read**. Skopiruyte oba klyucha, kotorye vy poluchite.
4. Na Oglasino otkroyte profil', vyberite **Moy magazin** i nazhmite **Podklyuchit' WooCommerce**.
5. Vvedite adres magazina i vstav'te oba klyucha.
6. Vvedite svoy teg.
7. Prover'te kategoriyu, kotoruyu Oglasino predlagayet dlya kazhdoy kategorii vashego magazina, i prover'te fil'try.
8. Nazhmite **Na proverku** i podozhdite. Nasha komanda proveryayet vse.
9. Kogda proverka zakonchitsya, vy poluchite uvedomleniye. Otkroyte **Gotovo k sinkhronizatsii** i opublikuyte odobrennye tovary.

S etogo momenta vash magazin i Oglasino sinkhroniziruyutsya avtomaticheski.

## Shag 1: Podgotov'te svoy magazin WooCommerce

Vse v etom shage proiskhodit v vashey **admin-paneli WooCommerce**, ne na Oglasino.

### Sozdayte teg

Teg — eto prosto metka. Im vy govorite: "khochu _etot_ tovar na Oglasino". Importiruyutsya tol'ko tovary s tegom. Vse ostal'noye v vashem magazine ignoriruyetsya.

1. V admin-menyu WordPress pereydite v **Products → Tags**.
2. V pole **Name** vvedite teg, kotoryy budete ispol'zovat' dlya Oglasino. `oglasino` — khoroshiy prostoy variant, no nazvaniye vybirayete vy. Zapomnite yego, ono ponadobitsya pozzhe.
3. Nazhmite **Add new tag**.
4. Vash novyy teg poyavitsya v spiske sprava.

![Sozdaniye tega v WooCommerce](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/woo-product-tags-page.png)

### Postav'te teg na tovary

Teper' otmet'te tovary, kotorye khotite videt' na Oglasino. Bystreye vsego otmetit' srazu mnogo tovarov:

1. Pereydite v **Products → All Products**.
2. Postav'te galochku ryadom s kazhdym tovarom, kotoryy khotite videt' na Oglasino. Mozhno postavit' galochku v samom verkhu, chtoby vybrat' vsyu stranitsu.
3. V vypadayushchem menyu **Bulk edit** nad spiskom vyberite **Edit** i nazhmite **Apply**.

![Vybor tovarov dlya massovogo dobavleniya tega](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/woo-bulk-tag-select.png)

4. Nad tovarami otkroyetsya panel'. Naydite pole **Tags**, vvedite svoy teg (`oglasino`) i nazhmite **Update**.

![Vvod tega v paneli massovogo redaktirovaniya](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/woo-bulk-tag-apply.png)

Eti tovary teper' otmecheny dlya Oglasino.

Chtoby otmetit' odin tovar, naprimer novyy, kotoryy vy dobavite v sleduyushchem mesyatse: otkroyte tovar dlya redaktirovaniya, naydite blok **Product tags** sprava, vvedite teg i obnovite tovar.

![Teg na odnom tovare](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/woo-product-tag-single.png)

### Sozdayte API-klyuch

API-klyuch — eto kak spetsial'nyy parol'. On pozvolyayet Oglasino _chitat'_ tovary iz vashego magazina. Vy sozdadite yego tol'ko s pravom **Read**. Eto znachit, chto Oglasino mozhet smotret', no nikogda ne mozhet nichego izmenit' ili udalit' v vashem magazine.

Klyuch sostoit iz dvukh chastey: **Consumer key** i **Consumer secret**. Vy skopiruyete oba i vstavite ikh na Oglasino na Shage 2.

1. V admin-menyu WordPress pereydite v **WooCommerce → Settings**.
2. Otkroyte vkladku **Advanced**.
3. Nazhmite **REST API keys**.
4. Nazhmite **Add key**.

![Gde sozdayetsya API-klyuch](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/woo-rest-api-page.png)

5. Zapolnite formu:
   - **Description:** vvedite `Oglasino`, chtoby pomnit', dlya chego etot klyuch.
   - **User:** vyberite svoy akkaunt administratora.
   - **Permissions:** vyberite **Read**. Ne "Read/Write", tol'ko **Read**. Imenno eto garantiruyet, chto Oglasino nikogda ne smozhet izmenit' vash magazin.
6. Nazhmite **Generate API key**.

![Zapolneniye formy klyucha](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/woo-api-key-form.png)

7. Sleduyushchaya stranitsa pokazhet vashi dva klyucha: **Consumer key** (nachinayetsya s `ck_`) i **Consumer secret** (nachinayetsya s `cs_`). **Skopiruyte oba pryamo seychas** i sokhranite ikh v nadezhnom meste, naprimer v zametke na komp'yutere.

**Vazhno:** WooCommerce pokazyvayet sekretnyy klyuch **tol'ko odin raz**. Yesli vy uydete so stranitsy, ne skopirovav yego, vernut' yego nel'zya. Pridetsya udalit' klyuch i sozdat' novyy. Poetomu skopiruyte oba srazu.

![Srazu skopiruyte oba klyucha](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/woo-api-key-generated.png)

Vash magazin gotov. Teper' na Oglasino.

## Shag 2: Podklyuchite magazin na Oglasino

### Otkroyte stranitsu Moy magazin

Voydite na Oglasino, otkroyte profil' i vyberite **Moy magazin**. Eta stranitsa — otpravnaya tochka dlya vsego v etom rukovodstve.

Nazhmite **Podklyuchit' WooCommerce**. Nachnetsya korotkiy master iz pyati shagov.

![Moy magazin do podklyucheniya](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-shop-intro.png)

Vy mozhete ostanovit'sya i vernut'sya v lyuboy moment. Nichto ne okonchatel'no, poka v kontse vy ne nazhmete **Na proverku**. Kogda vy vernetes' k nezakonchennomu chernoviku, mozhno prodolzhit' ili nazhat' **Otbrosit' chernovik** i nachat' zanovo. Pered tem kak otbrosit' chernovik, Oglasino prosit podtverzhdeniya.

### Vyberite platformu

Vyberite **WooCommerce** i nazhmite **Dal'she**.

![Vybor WooCommerce](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-shop-platform.png)

### Podklyuchite svoy magazin

Tri polya:

- **URL magazina**: adres vashego magazina, nachinayetsya s `https://`. Naprimer, `https://yourshop.com`.
- **Consumer klyuch**: vstav'te klyuch `ck_...`, kotoryy vy skopirovali na Shage 1.
- **Consumer sekret**: vstav'te klyuch `cs_...`.

Dva polya dlya klyuchey pokazyvayut tochki vmesto togo, chto vy vstavili. Nazhmite na znachok glaza (**Pokazhi znacheniye**), yesli khotite proverit'.

![Vvod adresa magazina i klyuchey](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-wizard-credentials.png)

Pod polyami, v tom zhe shage, nakhodyatsya pereklyuchateli vashego podklyucheniya. Vse ikh mozhno izmenit' pozzhe, poetomu ne zaderzhivaytes' zdes' nadolgo:

- **Avtomaticheski aktivirovat' importirovannye tovary**. Vklyucheno: tovary stanovyatsya vidimymi srazu posle importa. Vyklyucheno: tovary prodolzhayut sinkhronizirovat'sya, no ostayutsya skrytymi, poka vy ikh ne aktiviruyete. Eto ne to zhe samoye, chto Pauza, kotoraya polnost'yu ostanavlivayet sinkhronizatsiyu.
- **Avtomaticheskaya publikatsiya posle pervoy proverki** i **Avtomaticheskaya publikatsiya posle posleduyushchikh proverok**: stanovyatsya li odobrennye tovary vidimymi sami posle proverki ili zhdut vas. Ikh obyasnyayet Shag 4.
- **Interval sinkhronizatsii (minuty)**: kak chasto my proveryayem izmeneniya v vashem magazine. Nachal'noye znacheniye — 360, to yest' kazhdye 6 chasov. Minimum — 60; men'sheye chislo podnimayetsya do 60.

![Pereklyuchateli i interval sinkhronizatsii](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-wizard-switches.png)

Nazhmite **Dal'she**.

### Tegi tovarov

Etot shag nazyvayetsya **Sayty i tegi**. V pole **Tegi tovarov** vvedite teg, kotoryy vy sozdali na Shage 1.

Importiruyutsya tol'ko tovary s etim tegom. Mozhno vvesti neskol'ko tegov cherez zapyatuyu. Podkhodit lyuboy iz nikh.

![Vvod tega](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-wizard-sites-tags.png)

Kogda vy nazhmete **Dal'she**, Oglasino podklyuchitsya k vashemu magazinu i vse proverit. Vy uvidite soobshcheniye „Proverka magazina…“. Yesli chto-to ne tak, vy poluchite ponyatnoye soobshcheniye. Dva samykh chastykh:

- „Magazin otklonil vashi API-klyuchi. Prover'te klyuch i sekret, i chto u klyucha yest' pravo na chteniye.“
- „My ne mozhem poluchit' dostup k vashemu magazinu. Prover'te adres i dostupnost' sayta.“

Odin magazin mozhno podklyuchit' tol'ko k odnomu akkauntu Oglasino. Yesli vash uzhe podklyuchen k drugomu akkauntu, Oglasino soobshchit vam ob etom.

### Sopostavleniye kategoriy

Teper' Oglasino chitayet vashi tovary s tegom i gruppiruyet ikh po kategoriyam _vashego_ magazina. Dlya kazhdoy svoyey kategorii vy ukazyvayete, k kakoy **kategorii Oglasino** otnosyatsya eti tovary. Primer: vasha kategoriya "Sherstyanye noski" idet v kategoriyu Oglasino „Nizhneye bel'ye i noski“.

Chtoby bylo bystreye, Oglasino predlagayet kategoriyu dlya kazhdoy vashey. Na mgnoveniye vy mozhete uvidet' soobshcheniye „AI predlagayet kategorii…“. Zatem kazhdaya stroka pokazyvayet predlozhennuyu kategoriyu s metkoy **Predlozheno**.

![Kategorii vashego magazina s predlozhennymi kategoriyami Oglasino](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-wizard-mapping.png)

Chto delat' na etom shage:

- **Prover'te kazhdoye predlozheniye.** Stroka pokazyvayet tol'ko poslednyuyu chast' nazvaniya kategorii, a odno i to zhe nazvaniye yest' i v zhenskom, i v muzhskom, i v detskom razdele. Nazhmite na stroku, chtoby otkryt' yeye, zatem otkroyte pole pod **Sopostav'te etu kategoriyu s:**, chtoby uvidet', v kakoy gruppe nakhoditsya kategoriya. Izmenite yeye, yesli ona ne podkhodit.
- **Dayte kategoriyu kazhdoy stroke, u kotoroy yeye net.** Takaya stroka pomechena „1 bez kategorii“. Predlozheniye nakhoditsya ne vsegda.
- V otkrytoy stroke vy vidite i yeye tovary. Kategoriya stroki deystvuyet dlya **kazhdogo tovara v ney**, yesli tol'ko vy ne dadite odnomu tovaru **yego sobstvennuyu** kategoriyu. Sobstvennaya kategoriya tovara vsegda vazhneye.

**Dal'she** ostayetsya serym, poka u kazhdogo tovara ne budet kategorii.

**Ne uvereny, kakaya kategoriya podkhodit?** Vyberite tu, kotoraya kazhetsya samoy blizkoy, i prodolzhayte. Vo vremya proverki nasha komanda smotrit kazhdyy tovar i ispravlyayet kategorii tam, gde nuzhno.

### Fil'try

Fil'try — eto nebol'shiye detali, po kotorym pokupateli suzhayut poisk, naprimer sostoyaniye (novoye ili b/u) i dostavka. Obyavleniya s khoroshimi fil'trami nakhodyat chashche.

Fil'try nakhodyatsya vnutri kazhdoy kategorii vashego magazina, pod polem kategorii. Vy zadayete ikh **odin raz na kategoriyu**, i imi pol'zuyetsya kazhdyy tovar v ney.

- Fil'tr s metkoy **Obyazatel'no** dolzhen imet' znacheniye. Vnachale eto **Sostoyaniye**. Ono uzhe vybrano: **Novoye neispol'zovannoye**. Yesli vy prodayete b/u tovary, izmenite yego.
- Fil'tr _nalichiya_ vedetsya avtomaticheski, po ostatkam v vashem magazine. Vy yego nikogda ne nastraivayete.

![Fil'try odnoy kategorii vashego magazina](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-wizard-filters.png)

U otdel'nogo tovara mogut byt' svoi znacheniya. V otkrytoy stroke nazhmite **Izmenit' fil'try** u etogo tovara i izmenite to, chto nuzhno. Znacheniye, kotoroye vy sami zadali u tovara, pomecheno **Izmeneno**, a **Sbrosit' do razdela** vozvrashchayet yego.

![Fil'try odnogo tovara](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-wizard-product-filters.png)

### Prosmotrite i otprav'te

Posledniy shag pokazyvayet svodku: vash magazin, vash teg, skol'ko kategoriy sopostavleno, i vashi pereklyuchateli. I yeshche odnu veshch', prostymi slovami:

> Posle otpravki vashi tovary postupayut k nam na proverku. Nichego ne poyavlyayetsya na sayte, poka ne budet odobreno.

Svodka vas ustraivayet? Nazhmite **Na proverku**.

![Itogovaya svodka](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-wizard-review.png)

## Shag 3: Proverka

Posle otpravki **Moy magazin** pokazyvayet **Ozhidayet proverki**. Vot chto eto znachit:

- Nasha komanda smotrit kazhdyy otpravlennyy tovar: nazvaniya, fotografii, kategorii. Kazhdyy tovar odobryayetsya ili otklonyayetsya s korotkoy prichinoy. Yesli vy gde-to vybrali nevernuyu kategoriyu, my yeye ispravim.
- **Poka proverka otkryta, vse otpravlennoye zablokirovano.** Vy ne mozhete izmenyat' eti tovary i ne vidite resheniy, poka oni prinimayutsya. Vse resheniya prikhodyat **srazu**, kogda proverka zakonchena.
- Vash magazin vse eto vremya rabotayet kak obychno. Proverka kasayetsya tol'ko togo, chto nakhoditsya na Oglasino.

![Poka idet vasha proverka](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-pending-review.png)

Kogda proverka zakonchitsya, vy poluchite uvedomleniye v prilozhenii i po email. Zatem:

- **Odobrennye tovary** gotovy k publikatsii. Smotrite sleduyushchiy shag.
- **Otklonennye tovary**, yesli oni yest', poyavlyayutsya na stranitse **Problemy**, kazhdyy so svoyey prichinoy. Smotrite "Yesli chto-to otkloneno" nizhe.

Inogda my voobshche ne mozhem odobrit' podklyucheniye. Togda **Moy magazin** pokazyvayet „Vashe podklyucheniye ne bylo odobreno“ s nashey prichinoy. Vy mozhete ispravit' to, chto nuzhno, ili nazhat' **Poprosit' povtornuyu proverku**.

## Shag 4: Opublikuyte svoi tovary

Obyavleniye nikogda ne stanovitsya vidimym bez vashego resheniya. Odobreniye nashey komandy — eto ne publikatsiya. Publikuyete _vy_, ili vy vklyuchayete pereklyuchatel', kotoryy publikuyet za vas.

Otkroyte **Gotovo k sinkhronizatsii**. Zdes' zhdet kazhdyy odobrennyy tovar, kotoryy yeshche ne opublikovan.

- Nazhmite **Opublikovat'** u odnogo tovara, otmet'te neskol'ko i nazhmite **Opublikovat' vybrannoye**, ili nazhmite **Opublikovat' vse**. Pered tem kak opublikovat' vse, Oglasino prosit podtverzhdeniya.
- Zatem Oglasino sam zapuskayet sinkhronizatsiyu. Kogda ona zakonchitsya, opublikovannye tovary stanut vidimymi obyavleniyami.
- Inogda stroka otklyuchena s poyasneniyem, naprimer „Po etomu tovaru ozhidayetsya izmeneniye kategorii.“ Zablokirovana tol'ko eta stroka. Vse ostal'noye mozhno publikovat'.

![Publikatsiya so stranitsy Gotovo k sinkhronizatsii](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-ready-for-sync.png)

**Ne khotite nazhimat' kazhdyy raz?** Eto reshayut dva pereklyuchatelya iz Shaga 2:

- **Avtomaticheskaya publikatsiya posle pervoy proverki**: kogda vasha pervaya proverka zakonchitsya, odobrennye tovary srazu stanut vidimymi.
- **Avtomaticheskaya publikatsiya posle posleduyushchikh proverok**: to zhe samoye dlya kazhdoy proverki posle pervoy.

Kogda oba vyklyucheny, vse zhdet vas na stranitse Gotovo k sinkhronizatsii. Pereklyuchateli nakhodyatsya na stranitse **Moy magazin**, v kartochke **Nastroyki sinkhronizatsii**. Izmenite to, chto khotite, i nazhmite **Sokhranit' nastroyki**.

![Vashi nastroyki sinkhronizatsii](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-connection-settings.png)

## Moy magazin posle podklyucheniya

Posle pervoy proverki vashe podklyucheniye aktivno, i **Moy magazin** menyayetsya. Sverkhu vniz stranitsa pokazyvayet:

- vashe podklyucheniye: adres magazina, konets vashego klyucha, vash teg;
- **Poslednyaya sinkhronizatsiya**: kogda Oglasino v posledniy raz proveryal vash magazin i chto on sdelal;
- pyat' stranits: **Tovary magazina**, **Sopostavleniya kategoriy**, **Novye tovary**, **Gotovo k sinkhronizatsii** i **Problemy**. Chislo ryadom s **Problemy** pokazyvayet, skol'ko veshchey zhdet vas tam;
- **Tegi tovarov**, s knopkoy **Redaktirovat'**, gde vy dobavlyayete ili menyayete tegi;
- **Nastroyki sinkhronizatsii**;
- **Zakryt' podklyucheniye**.

![Pyat' stranits na stranitse Moy magazin](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-shop-hub.png)

## Kak rabotayet sinkhronizatsiya

"Sinkhronizatsiya" znachit, chto Oglasino proveryayet vash magazin.

**Chto obnovlyayetsya avtomaticheski v vashikh vidimykh obyavleniyakh:**

- Izmeneniya tseny.
- Izmeneniya nazvaniya, opisaniya i fotografiy.
- Ostatki: tovar, kotoryy zakonchilsya, avtomaticheski snimayetsya. Kogda on snova poyavlyayetsya v nalichii, obyavleniye vozvrashchayetsya.
- Novye tovary s tegom _obnaruzhivayutsya_. Oni poyavlyayutsya na stranitse **Novye tovary** i zhdut vas tam.

**Chto nikogda ne proiskhodit avtomaticheski:** publikatsiya novogo obyavleniya. Novye tovary vsegda prokhodyat proverku, a zatem stranitsu Gotovo k sinkhronizatsii ili vash pereklyuchatel' avtomaticheskoy publikatsii.

**Kak sledit' za sinkhronizatsiyey.** Poka sinkhronizatsiya idet, **Moy magazin** pokazyvayet „Sinkhronizatsiya vypolnyayetsya“. Stranitsu mozhno pokinut'. Kogda ona zakonchitsya, **Poslednyaya sinkhronizatsiya** pokazhet rezul'tat i chisla: sozdano, obnovleno, bez izmeneniy, deaktivirovano, reaktivirovano, udaleno, propushcheno i peresopostavleno. Yesli kakiye-to tovary propushcheny, stroka pod chislami govorit pochemu.

Yesli sinkhronizatsiya ne udalas', vy vidite „Poslednyaya sinkhronizatsiya ne udalas'“ s prichinoy, naprimer „Vash magazin seychas nedostupen. Sinkhronizatsiya budet povtorena pozzhe.“

![Rezul'tat posledney sinkhronizatsii](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-sync-card.png)

**Vremya i upravleniye:**

- Kak chasto my proveryayem, zadayet **Interval sinkhronizatsii** v kartochke **Nastroyki sinkhronizatsii**. Nachal'noye znacheniye — kazhdye 6 chasov. Minimum — 60 minut.
- Ne khotite zhdat'? Nazhmite **Sinkhronizirovat' seychas**. Eto mozhno delat' raz v chas.
- **Priostanovit'** ostanavlivayet sinkhronizatsiyu, poka vy ne nazhmete **Vozobnovit'**.
- Poka sinkhronizatsiya idet, eti knopki otklyucheny.

## Dobavleniye novykh tovarov pozzhe

Eto povsednevnaya rutina, i ona korotkaya:

1. V WooCommerce postav'te svoy teg na novyy tovar. Eto yedinstvennoye, chto vy delayete v svoyem magazine.
2. Pri sleduyushchey sinkhronizatsii tovar poyavitsya na stranitse **Novye tovary**. Tovary sgruppirovany po kategoriyam vashego magazina.
3. Otkroyte gruppu. U kazhdogo tovara obychno uzhe yest' kategoriya, iz vashego sopostavleniya. Izmenite yeye, yesli khotite. Tovar bez kategorii otpravit' nel'zya: „Vyberite kategoriyu pered otpravkoy.“
4. Nazhmite **Izmenit' fil'try** u tovara, yesli yemu nuzhny svoi znacheniya fil'trov.
5. Otmet'te tovary i nazhmite **Otpravit' vybrannoye**.
6. Oni ukhodyat na proverku. Kogda ona zakonchitsya, vy poluchite uvedomleniye, a odobrennye tovary, kak obychno, popadut na stranitsu **Gotovo k sinkhronizatsii**.

![Novye tovary zhdut vas](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-new-products.png)

Mozhno nachat' ispol'zovat' i vtoroy teg. Na stranitse **Moy magazin** nazhmite **Redaktirovat'** ryadom s **Tegi tovarov** i dobav'te yego. Tovary s etim tegom poyavyatsya na stranitse **Novye tovary** posle sleduyushchey sinkhronizatsii.

## Upravleniye obyavleniyami

**Tovary magazina** pokazyvayet kazhdoye obyavleniye, kotoroye prishlo iz vashego magazina. Kazhdaya kartochka pokazyvayet, kogda obyavleniye sinkhronizirovalos' v posledniy raz.

![Obyavleniya iz vashego magazina](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-shop-products.png)

Nazhmite na tovar, chtoby otkryt' **Funktsii**:

- **Predprosmotr tovara**: vy vidite obyavleniye tak, kak yego vidyat pokupateli.
- **Posmotret' v magazine**: otkryvayet tovar v vashem magazine.
- **Zaprosit' smenu kategorii**: smotrite sleduyushchiy razdel.
- **Izmenit' fil'try**: zadayet znacheniya fil'trov tol'ko dlya etogo tovara.

![Funktsii odnogo tovara](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-product-actions.png)

Polezno znat':

- Obyavleniyami, importirovannymi iz vashego magazina, _upravlyayet vash magazin_. Tovar vy menyayete v WooCommerce, ne na Oglasino, a izmeneniya prikhodyat pri sleduyushchey sinkhronizatsii.
- **Chtoby snyat' odno obyavleniye**, uberite s nego teg v svoyem magazine. Ono snimayetsya pri sleduyushchey sinkhronizatsii. Vernite teg, i obyavleniye vernetsya.
- Obyavleniye mozhet imet' metku **Skryto**. Tak byvayet, kogda pri smene kategorii vy vybirayete „Skryt' do resheniya“. Nazhmite **Pokazat'** u nego, chtoby snova pokazat' yego.

## Smena kategorii

Kategoriya opredelyayet, gde pokupateli nakhodyat vash tovar, poetomu nasha komanda podtverzhdayet kazhdoye izmeneniye. Yest' dva vida.

**Smena kategorii odnogo tovara.** Na stranitse **Tovary magazina** nazhmite na tovar i vyberite **Zaprosit' smenu kategorii**. V pole **Novaya kategoriya** vyberite kategoriyu, zadayte fil'try v razdele **Fil'try dlya novoy kategorii** i vyberite, chto proiskhodit, poka zapros zhdet:

- **Ostavit' aktivnym**: obyavleniye ostayetsya aktivnym v tekushchey kategorii, poka my ne reshim. Eto obychnyy vybor.
- **Skryt' do resheniya**: obyavleniye snimayetsya, poka my ne reshim.

Zatem nazhmite **Otpravit' zapros na izmeneniye**. Yesli on odobren, izmeneniye primenyayetsya samo. Yesli otklonen, vse ostayetsya kak bylo, a prichinu vy naydete na stranitse **Problemy**. Poka zapros zhdet, tovar imeyet metku **Na proverke**.

**Smena kategorii dlya odnoy kategorii vashego magazina.** Stranitsa **Sopostavleniya kategoriy** pokazyvayet kazhduyu kategoriyu vashego magazina s yeye kategoriyey po umolchaniyu (**Kategoriya po umolchaniyu**). Yeye poluchayut novye tovary etoy kategorii.

- Nazhmite **Izmenit' kategoriyu po umolchaniyu**, v pole **Novaya kategoriya** vyberite kategoriyu, vyberite **Ostavit' aktivnym** ili **Skryt' do resheniya** i nazhmite **Otpravit' zapros na izmeneniye**.
- Kogda izmeneniye odobreno, obnovlyayutsya i tovary, kotorye uzhe ispol'zuyut etu kategoriyu po umolchaniyu. Tovary, kotorym vy dali sobstvennuyu kategoriyu, ne zatragivayutsya.
- U stroki bez kategorii po umolchaniyu yest' **Zadat' kategoriyu po umolchaniyu**. Eto rabotayet tak zhe.
- Kategoriya po umolchaniyu, kotoruyu podtverdila nasha komanda, imeyet metku **Podtverzhdeno**.
- Poka otkryta proverka, kotoraya kasayetsya etoy stroki, vmesto knopki vy vidite „Zablokirovano, poka idet proverka“.

![Smena kategorii po umolchaniyu dlya odnoy kategorii vashego magazina](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-category-mappings.png)

## Izmeneniye fil'trov pozzhe

Fil'try mozhno menyat' v lyuboy moment. **Izmeneniya fil'trov ne prokhodyat proverku.**

- **Dlya vsey kategorii:** na stranitse **Sopostavleniya kategoriy** nazhmite **Fil'try razdela** v stroke, izmenite znacheniya i nazhmite **Sokhranit' fil'try**. Oni deystvuyut dlya kazhdogo tovara etoy kategorii, krome tovarov so svoimi znacheniyami.
- **Dlya odnogo tovara:** na stranitse **Tovary magazina** nazhmite na tovar i vyberite **Izmenit' fil'try**. Na stranitse **Novye tovary** nazhmite **Izmenit' fil'try** v yego stroke.
- U fil'trov s metkoy **Obyazatel'no** vsegda dolzhno byt' znacheniye. Yego mozhno izmenit', no nel'zya ostavit' pustym.
- Fil'tr _nalichiya_ sleduyet za ostatkami vashego magazina, i menyat' yego nel'zya.

Tak kak izmeneniya fil'trov ne prokhodyat proverku, yest' ogranicheniye na to, skol'ko ikh mozhno sdelat' za korotkoye vremya. Vy zametite yego, tol'ko yesli chto-to s vashey storony otpravit ochen' mnogo izmeneniy srazu.

![Fil'try odnoy kategorii vashego magazina](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-filter-popup.png)

## Yesli chto-to otkloneno

Inogda nasha komanda otklonyayet tovar ili smenu kategorii. Vse, chto trebuyet vashego vnimaniya, nakhoditsya na odnoy stranitse: **Problemy**. Chast' stranitsy pokazyvayetsya, tol'ko kogda v ney chto-to yest'.

- **Otklonennye tovary**, kazhdyy s prichinoy, kotoruyu ukazala nasha komanda.
- **Otklonennye izmeneniya kategorii**, s knopkoy **Zaprosit' izmeneniye snova**.
- **Propushchennye tovary**: tovary, kotorye sinkhronizatsiya ne smogla importirovat'. U kazhdogo yest' prichina i ukazano, za kem khod: chto-to nuzhno ispravit' v vashem magazine, vremennaya problema, kotoraya povtoryayetsya sama, ili chto-to na nashey storone. Isprav'te tovar v svoyem magazine i nazhmite **Povtorit'**, ili podozhdite sleduyushchey sinkhronizatsii.

![Stranitsa Problemy](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/ru/app-issues.png)

**Ne soglasny s resheniyem?** Nazhmite **Poprosit' povtornuyu proverku**. Mozhno dobavit' zametku dlya proveryayushchego, do 500 simvolov. Napishite, chto proveryayushchiy mog upustit'. O rezul'tate vy poluchite uvedomleniye.

Poka vash zapros otkryt, vmesto knopki stoit stroka „U vas uzhe yest' otkrytyy zapros po etomu. Pozhaluysta, dozhdites' resheniya.“ Posle vtorogo otkaza po tomu zhe povodu zaprosit' novuyu proverku mozhno cherez neskol'ko dney.

## Tegi: vse pravila

Teg — eto vash rul'. Vot vse, chto delayet izmeneniye tega:

| Vy delayete eto v svoyem magazine          | Chto proiskhodit na Oglasino                                                                                             |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Dobavlyayete svoy teg na tovar             | On poyavlyayetsya na stranitse **Novye tovary** i zhdet, poka vy otpravite yego na proverku                              |
| Ubirayete teg s vidimogo tovara            | Obyavleniye snimayetsya pri sleduyushchey sinkhronizatsii. Nichego ne udalyayetsya                                       |
| Vozvrashchayete teg                        | Obyavleniye vozvrashchayetsya pri sleduyushchey sinkhronizatsii                                                          |
| Menyayete odin svoy teg na drugoy svoy teg | Nichego ne menyayetsya                                                                                                   |
| Na tovare neskol'ko vashikh tegov          | Vse v poryadke. Podkhodit lyuboy iz nikh                                                                                 |
| Polnost'yu udalyayete tovar v WooCommerce  | Yego obyavleniye na Oglasino tozhe udalyayetsya. Yesli pozzhe vy sozdadite yego snova, on nachnet zanovo kak novyy tovar |

## Pauza ili zakrytiye podklyucheniya

**Priostanovit'**, na stranitse **Moy magazin**, polnost'yu ostanavlivayet sinkhronizatsiyu, poka vy ne nazhmete **Vozobnovit'**. Nichego ne obnovlyayetsya i nichego ne obnaruzhivayetsya. Vashi obyavleniya ostayutsya kak yest'. Ispol'zuyte eto na vremya otpuska ili obsluzhivaniya magazina.

Podklyucheniye mozhet priostanovit'sya i samo:

- **Vashi klyuchi perestali rabotat'**, naprimer potomu, chto klyuch udalen v WooCommerce. **Moy magazin** pokazyvayet „Podklyucheniye k vashemu magazinu perestalo rabotat'“. Vstav'te oba klyucha snova i nazhmite **Proverit' snova**.
- **Ne ukazan vash status prodavtsa.** Vy vidite „Sinkhronizatsiya priostanovlena, poka vy ne ukazhete svoy status prodavtsa.“ Ukazhite yego v svoyem profile, i sinkhronizatsiya prodolzhitsya.

**Zakryt' podklyucheniye** zavershayet vse. Zakrytiye vsegda sprashivayet, chto dolzhno proizoyti s vashimi importirovannymi obyavleniyami, i vybirayete vy. Sredi variantov:

- **Ostavit' moi obyavleniya**: oni ostayutsya na Oglasino i stanovyatsya obychnymi obyavleniyami, kotorye vy redaktiruyete sami; oni bol'she ne svyazany s vashim magazinom.
- **Deaktivirovat' moi obyavleniya**: oni skryty i bol'she ne svyazany s vashim magazinom. Pozzhe ikh mozhno snova aktivirovat' i redaktirovat'.

Dlya podtverzhdeniya vy vvodite slovo **ZAKRYT**. Podklyucheniye nel'zya zakryt', poka idet sinkhronizatsiya.

## Ogranicheniya i pravila

Vse v odnom meste:

- **Pravo API-klyucha:** vsegda **Read**. Oglasino nikogda ne pishet v vash magazin.
- **Adres magazina:** dolzhen nachinat'sya s `https://`.
- **Odin magazin, odin akkaunt.** Magazin mozhno podklyuchit' k odnomu akkauntu Oglasino.
- **Interval sinkhronizatsii:** minimum 60 minut. Nachal'noye znacheniye — kazhdye 6 chasov.
- **Sinkhronizirovat' seychas:** raz v chas.
- **Povtor dlya propushchennykh tovarov:** do 10 tovarov v chas.
- **Ogranicheniye chisla tovarov:** obychno yego net. Oglasino mozhet zadat' ogranicheniye na to, skol'ko tovarov mozhet importirovat' odno podklyucheniye. Tovary sverkh nego poyavlyayutsya v razdele **Propushchennye tovary**.
- **Zametka dlya proveryayushchego:** do 500 simvolov, i ona neobyazatel'na.
- **Nazvaniya i opisaniya:** ochen' dlinnye sokrashchayutsya, chtoby pomestit'sya v obyavleniye: nazvaniya do 80 simvolov, opisaniya do 2000.
- **Izmeneniya fil'trov:** bez proverki, no deystvuyet ogranicheniye.
- **Valyuta magazina:** valyuta vashego magazina dolzhna byt' toy, kotoruyu podderzhivayet Oglasino. Yesli eto ne tak, my soobshchim vam pri podklyuchenii.

## Nuzhna pomoshch'?

Napishite na **support@oglasino.com**. Ukazhite adres svoyego magazina i chto vy pytalis' sdelat', i my razberemsya vmeste.
