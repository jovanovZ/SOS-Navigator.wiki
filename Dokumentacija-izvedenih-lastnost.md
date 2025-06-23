# Spletna aplikacija

## Prijava (Login)

### Namen implementacije

Prijava omogoča uporabnikom varen dostop do aplikacije, njenih funkcij in podatkov.

### Način implementacije

Obrazec v komponenti `Login.jsx` pošlje uporabniško ime in geslo s POST zahtevo /api/user/login.  
Strežnik preveri ustreznost podatkov s podatki v MongoDB. Če so podatki pravilni, vrne JWT žeton z ID uporabnika, s katerim uporabnik lahko dostopa do drugih strani.

### Način uporabe

Uporabnik izbere možnost **Login** v stranskem meniju. Nato vnese uporabniško ime, geslo in klikne na gumb **Login**.  
Če je prijava uspešna, je uporabnik samodejno preusmerjen na domačo stran aplikacije.

---

## Registracija (Register)

### Namen implementacije

Registracija omogoča varno vzpostavitev uporabniškega računa, ki mu omogoča uporabo aplikacije.

### Način implementacije

Obrazec v komponenti `Register.jsx` pošlje vnesene podatke na pot `POST /api/users/register`.  
Strežnik preveri uporabniško ime, e-poštni naslov, in ustvari novega uporabnika. Podatke shrani v podatkovni bazi.  
Če je registracija uspešna, strežnik uporabniku vrne odgovor o uspehu.

### Način uporabe

Uporabnik v stranskem meniju izbere možnost **Register**, izpolni zahtevana polja za registracijo in jo potrdi z gumbom **Register**.  
Po registraciji sistem uporabnika preusmeri na stran za prijavo.

---

## Dodajanje/Brisanje postaje

### Namen implementacije

Namen je uporabniku omogočiti, da na zemljevid doda novo postajo oziroma nujno službo (policijska postaja, bolnišnica ali gasilski dom). Dodana postaja se prikaže na zemljevidu in se ob simulaciji nesreče upošteva pri izračunu poti, če je najbližja izbrani točki dogodka. Uporabnik lahko postajo tudi shrani ali izbriše.

### Način implementacije

Uporabnik najprej izbere tip postaje, ki jo želi dodati. Nato s klikom na zemljevid določi lokacijo postaje. Ta se shrani v **useState** in je začasno prikazana v komponenti stanja (state), brez shranjevanja v podatkovno bazo.  
Če uporabnik klikne na že dodano začasno postajo, se prikaže možnost, da jo s klikom na gumb trajno shrani v podatkovno bazo. Obstoječe postaje lahko uporabnik tudi izbriše. Ob tem

### Način uporabe

Uporabnik izbere želeni tip postaje, klikne na zemljevid za določitev lokacije in začasno doda postajo. Če želi postajo shraniti, klikne nanjo in potrdi s klikom na gumb za shranjevanje v bazo.

---

## Dodajanje nesreče

### Namen implementacije

Uporabniku omogočiti, da na zemljevidu doda lokacijo nesreče ali izrednega dogodka (prometna nesreča, kriminalno dejanje, požar, nujna medicinska pomoč). S tem sproži simulacijo poti do najbližje ustrezne službe.

### Način implementacije

Nesreča se doda na zemljevid in shrani v lokalni **state** aplikacije (npr. z uporabo useState).
Nato se pošlje zahtevek na OpenStreetMaps (API), ki kot odgovor pošlje posamezne lokacije, ki označujejo pot.

### Način uporabe

Uporabnik izbere tip nesreče, klikne na želeno lokacijo na zemljevidu in sproži simulacijo. Če želi dogodek trajno shraniti, klikne gumb za shranjevanje simulacije, s čimer se nesreča skupaj s simulacijo shrani v podatkovno zbirko.

---

## Shranjevanje simulacije

### Namen implementacije

Uporabniku omogočiti, da trajno shrani podatke o ustvarjeni simulaciji v podatkovno bazo, da lahko kasneje pregleda potek, analizira podatke ali ustvari poročilo.

### Način implementacije

Uporabnik po ustvarjeni simulaciji klikne na gumb **SHRANI**, ki se nahaja v levem spodnjem delu aplikacije. Pri tem se na strežnik pošljejo podatki  
Ob kliku se v podatkovno bazo shranijo naslednji podatki:

- Podatki o nesreči (lokacija in tip nesreče)
- Pot simulacije (array s koordinatami poti, kjer so longitude in latitude povezani v pare)
- Osnovni podatki o simulaciji (ime simulacije, tip nesreče, vrsta nujne službe, čas ustvarjanja simulacije)

### Način uporabe

Uporabnik po zaključku simulacije klikne gumb **SHRANI**, s čimer zagotovi, da so podatki shranjeni v bazi in dostopni za kasnejši vpogled ali izdelavo poročila.

---

## Urejanje profila

### Namen implementacije

Namen te funkcionalnosti je omogočiti uporabniku, da spremeni svoje osnovne podatke, kot so uporabniško ime, e-poštni naslov, geslo in profilna slika.

### Način implementacije

Uporabnik lahko ureja različne podatke na naslednje načine:

- Profilna slika: Ko uporabnik izbere novo sliko, se ta naloži v oblak, ki ustvari javni URL slike. Ta URL se vrne uporabniku, ki ga nato pošlje strežniku, kjer se URL shrani v podatkovno bazo.
- Uporabniško ime in e-poštni naslov: Ob spremembi se na strežnik pošlje zahtevek, ki vključuje nove podatke in JWT žeton. Strežnik na podlagi žetona preveri avtorizacijo uporabnika in v primeru uspešne validacije podatke posodobi v bazi.
- Geslo: Uporabnik najprej vnese trenutno geslo, nato pa novo geslo, ki ga mora zaradi varnosti vnesti dvakrat. Primerjava obeh vnosov novega gesla se izvede na strani odjemalca, pri čemer je pošiljanje obrazca na strežnik omogočeno šele, ko se vnosa ujemata. Obrazec skupaj z JWT žetonom prejme strežnik, ki z uporabo middleware preveri avtorizacijo. Če so podatki pravilni, strežnik spremembo potrdi in pošlje odgovor o uspešni posodobitvi.

### Način uporabe

Uporabnik na profilni strani izbere podatek, ki ga želi spremeniti. Po vnosu nove vrednosti spremembo potrdi s klikom na kljukico ali jo prekliče s klikom na križec. Če spreminja geslo, mora najprej vnesti trenutno geslo in nato dvakrat enako novo geslo ter potrditi spremembo, da se ta izvede.

---

## Statistični prikaz podatkov

### Namen implementacije:

Uporabnikom želimo omogočiti vpogled v statistične podatke o nesrečah, zbranih skozi simulacije. Sistem prikazuje število vseh evidentiranih nesreč, razvrščenih po tipu (gasilci, policija, reševalci), pri čemer so podatki dodatno razdeljeni glede na posamezne postaje. Na ta način lahko analiziramo obremenjenost postaj in učinkovitost odziva.

### Način implementacije:

Statistike se izračunajo na podlagi zbranih simulacij, ki se hranijo v podatkovni bazi. Backend strežnik (Node.js + Express) vsebuje namenski endpoint, ki vrne združene statistike v JSON obliki. Vsaka statistika vključuje:

- skupno število simulacij,
- razdelitev po tipu enote (gasilci, policija, NMP),
- statistiko ločeno po posamezni postaji (ID, ime, število odzivov).

### Način uporabe:

Uporabnik dostopa do statističnega prikaza preko spletne aplikacije v zavihku Statistika. V uporabniškem vmesniku lahko vidi:

- tabeli s številom odzivov po postajah,
- stolpčnem grafikonu, kjer so prikazane razlike med tipi enot,
- krožnem grafikonu (pie chart) za pregled deležev po tipu enote

---

## Prdlaganje optimalne postaje

### Namen implementacije

Cilj funkcionalnosti je identificirati kritične prometne točke, kjer obstoječa infrastruktura (npr. intervencijske postaje) ne omogoča zadostne odzivnosti. Sistem na podlagi izračunov določi optimalno lokacijo nove postaje, če trenutne postaje ne pokrivajo nesreče v ustreznem času. Tako omogočamo optimizacijo postavitve infrastrukture.

### Način implementacije

Uporabnik najprej določi število simuliranih nesreč in polmer iskanja, nato izbere točko, katera predstavlja center kroga. Ob potrditvi obrazca aplikacija izvede več korakov:

1. Iskanje postaj v radiju: prek API-ja se pridobijo vse obstoječe postaje znotraj podanega radija od izbrane točke.
2. Generiranje dogodkov: na območju znotraj radija se z ustreznim API klicem naključno generira podano število nesreč za nadaljnjo analizo.
3. Analiza oddaljenosti: sistem izračuna, katera postaja je najdlje za vsako generirano nesrečo.
4. Izračun časa dostopa: za vsako povezavo med izbrano postajo in pripadajočo nesrečo se preko zunanje storitve (OpenRouteService API) določi predviden čas prihoda.
5. Predlaganje nove postaje: če je predvideni čas prihoda večji od npr. 30 minut, sistem izračuna točko ob poti, ki predstavlja ustreznejšo lokacijo za novo postajo. Ta se nato pošlje v API kot nova trajna postaja določene vrste.

### Način uporabe

Uporabnik v vmesniku izbere:

- Radij, znotraj katerega želi analizirati pokritost,
- Središčno točko ,
- Tip nesreče (npr. prometna, požar, zdravstveni primer – na podlagi tega se določi vrsta predlagane postaje, kot so gasilska enota, policijska postaja ali bolnišnica),
- Število nesreč, ki jih želi simulirat

Ob kliku na gumb "SUBMIT" sistem samodejno:

- Pridobi in prikaže vse obstoječe postaje znotraj določenega radija,
- Generira zahtevano število nesreč v določenem območju,
- Za vsako nesrečo določi najbolj oddaljeno ustrezno postajo,
- Preko zunanje navigacijske storitve izračuna čas dostopa do posamezne nesreče,
- V primerih, kjer je dostopni čas daljši od 30 minut, izračuna optimalno točko na poti in predlaga novo postajo.

Sistem tako omogoča dinamično in podatkovno podprto načrtovanje infrastrukture glede na dejanske razmere. Uporabniku se na zemljevidu prikažejo predlagane nove postaje, ki jih lahko uporabi za obdrži ali pa ob kliku na njih izbriše.

---

# Kotlin namizna aplikacija

## Generiranje podatkov

### Namen implementacije

Omogočiti avtomatizirano generiranje podatkov za potrebe testiranja, razvoja ali prikaza funkcionalnosti aplikacije. Uporabnik lahko preko obrazca določi število primerkov in dodatne parametre (npr. časovni okvir, kategorije, tipi ipd.). S tem se odpravi potreba po ročnem vnosu in pospeši razvoj.

### Način implementacije

Uporabniški vmesnik omogoča vnos števila entitet ter morebitnih dodatnih nastavitev. Ob kliku na gumb za generiranje aplikacija izvede več korakov:

1. Pridobi potrebne ID-je za povezane entitete prek API GET klicev (npr. /api/xxx/randomId).
2. Na podlagi teh podatkov in naključno generiranih vrednosti sestavi telo zahteve (JSON).
3. Pošlje POST zahtevek na ustrezno pot (npr. /api/xxx/create) za shranjevanje entitete v podatkovno bazo.

V primeru uspeha aplikacija prikaže obvestilo o uspešnem generiranju, v nasprotnem primeru obvesti o napaki.

### Način uporabe

Uporabnik izbere opcijo "Generate" v meniju. V obrazec vnese število entitet ter dodatne nastavitve, nato klikne gumb "Generate". Aplikacija samodejno izvede vse zahtevane operacije v ozadju. Na koncu se uporabniku prikaže potrditveno sporočilo ali sporočilo o napaki.

---

## Pridobivanje podatkov (screpanje)

### Namen implementacije

Sistem omogoča avtomatizirano zbiranje javno dostopnih podatkov iz različnih virov (t.i. "scrapanje") in njihovo shranjevanje v bazo podatkov preko splentega API-ja. Namen je obogatitev sistema z realističnimi in relevantnimi podatki brez ročnega vnosa, kar pospeši razvoj ter omogoča boljše testiranje in demonstracijo funkcionalnosti.

### Način implementacije

Uporabnik vmesniku izbere tip podatkov, ki jih želi scrapati (npr. policijske postaje, bolnišnice, gasilske enote). Ob potrditvi sistem izvede naslednje korake:

1. Scrapanje vsebine – prek knjižnice skrape.it se pridobi HTML vsebina strani.
2. Parsanje podatkov – iz HTML strukture se z uporabo CSS selektorjev izluščijo relevantni podatki (ime, naslov, mesto itd.).
3. Geolokacija – za vsako postajo se naslov pošlje API-ju za geolokacijo, ki vrne koordinate (lat/lng).
4. Shranjevanje v bazo – s pomočjo POST zahtevkov se podatki (vključno s koordinatami in dodatnimi metapodatki) pošljejo na strežnik.
5. Vizualna povratna informacija – uporabniku se prikaže status izvajanja in rezultat (uspešno / neuspešno).

### Način uporabe

1. Uporabnik izbere vrsto enot za scrapanje (npr. “Policija”, “Gasilci”, “Bolnišnice”) preko izbirnega menija.
2. Po potrditvi aplikacija samodejno zažene postopek scrapanja in shranjevanja.
3. Ob koncu postopka se prikaže modalno obvestilo o uspehu (ali morebitni napaki).

| Tip enote          | Vir podatkov                                                                                                                                                                                                                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Policijske postaje | [https://www.policija.si/o-slovenski-policiji/organiziranost/policijske-uprave…](https://www.policija.si/o-slovenski-policiji/organiziranost/policijske-uprave…)                                                                                                                   |
| Gasilske postaje   | [http://zspg112.si/gasilske-enote/](http://zspg112.si/gasilske-enote/)                                                                                                                                                                                                             |
| Bolnišnice         | [https://www.gov.uk/government/publications/slovenia-list-of-medical-facilities/list-of-medical-facilities-and-practitioners-in-slovenia](https://www.gov.uk/government/publications/slovenia-list-of-medical-facilities/list-of-medical-facilities-and-practitioners-in-slovenia) |

---

## Pregled in urejanje podatkov

### Namen implementacije

Omogočiti uporabniku pregled, spreminjanje in brisanje posameznih podatkovnih zapisov v aplikaciji. Ta funkcionalnost podpira ročno upravljanje nad vsebino baze prek uporabniškega vmesnika, brez potrebe po neposredni interakciji z bazo. Namen je poenostaviti testiranje ter omogočiti osnovno administracijo podatkov.

### Način implementacije

Uporabniški vmesnik omogoča prikaz obstoječih podatkovnih enot. Vsaka entiteta se prikaže z osnovnimi informacijami in pripadajočimi akcijskimi gumbi za urejanje in brisanje. V primeru urejanja se entiteta preklopi v urejevalni način, kjer se vrednosti prikazujejo v obrazcih za besedilni vnos. Ob kliku na gumb za shranjevanje se izvedejo naslednji koraki:

1. Validacija vnosnih polj (npr. zahtevana polja niso prazna, pravilna oblika ID-jev ipd.).
2. Sestava zahteve v JSON obliki s posodobljenimi podatki.
3. Pošiljanje HTTP PUT zahtevka na ustrezno pot API-ja (npr. /api/xxx/update/{id}).
4. Po uspešni posodobitvi se lokalni prikaz podatkov sinhronizira z novo vrednostjo.

V primeru brisanja se izvede HTTP DELETE zahtevek, po katerem se entiteta odstrani iz prikaza. Implementacija je prilagojena tako, da omogoča tudi prihodnjo razširitev za vstavljanje novih entitet (prek POST zahtevka), čeprav ta funkcionalnost morda še ni aktivna.

### Način uporabe

Uporabnik v vmesniku izbere podatkovno entiteto, ki jo želi pregledati ali urejati. Ob kliku na gumb "Edit" se omogoči vnos podatkov, ki jih je nato mogoče potrditi s klikom na "Save". V primeru napačnih ali nepopolnih vnosov aplikacija izpiše opozorilo.

Če uporabnik izbere možnost "Delete", se entiteta izbriše iz sistema, pri čemer se uporabniku prikaže potrditev ali morebitno opozorilo o napaki. Celoten proces poteka brez potrebe po osvežitvi strani in omogoča takojšen odziv aplikacije na spremembe.
