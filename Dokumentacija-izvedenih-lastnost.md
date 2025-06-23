# Spletna aplikacija

## Prdlaganje optimalne postaje

#### Namen implementacije

Cilj funkcionalnosti je identificirati kritične prometne točke, kjer obstoječa infrastruktura (npr. intervencijske postaje) ne omogoča zadostne odzivnosti. Sistem na podlagi izračunov določi optimalno lokacijo nove postaje, če trenutne postaje ne pokrivajo nesreče v ustreznem času. Tak pristop omogoča podatkovno podprto odločanje in optimizacijo postavitve infrastrukture.

#### Način implementacije

Uporabnik najprej določi število simuliranih nesreč in polmer iskanja, nato izbere točko, katera predstavlja center kroga. Ob potrditvi obrazca aplikacija izvede več korakov:

1. Iskanje postaj v radiju: prek API-ja se pridobijo vse obstoječe postaje znotraj podanega radija od izbrane točke.
2. Generiranje dogodkov: na območju znotraj radija se z ustreznim API klicem naključno generira podano število nesreč za nadaljnjo analizo.
3. Analiza oddaljenosti: sistem izračuna, katera postaja je najdlje za vsako generirano nesrečo.
4. Izračun časa dostopa: za vsako povezavo med izbrano postajo in pripadajočo nesrečo se preko zunanje storitve (OpenRouteService API) določi predviden čas prihoda.
5. Predlaganje nove postaje: če je predvideni čas prihoda večji od npr. 30 minut, sistem izračuna točko ob poti, ki predstavlja ustreznejšo lokacijo za novo postajo. Ta se nato pošlje v API kot nova trajna postaja določene vrste.

#### Način uporabe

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

# Kotlin namizna aplikacija

## Generiranje podatkov

#### Namen implementacije

Omogočiti avtomatizirano generiranje podatkov za potrebe testiranja, razvoja ali prikaza funkcionalnosti aplikacije. Uporabnik lahko preko obrazca določi število primerkov in dodatne parametre (npr. časovni okvir, kategorije, tipi ipd.). S tem se odpravi potreba po ročnem vnosu in pospeši razvoj.

#### Način implementacije

Uporabniški vmesnik omogoča vnos števila entitet ter morebitnih dodatnih nastavitev. Ob kliku na gumb za generiranje aplikacija izvede več korakov:

1. Pridobi potrebne ID-je za povezane entitete prek API GET klicev (npr. /api/xxx/randomId).

2. Na podlagi teh podatkov in naključno generiranih vrednosti sestavi telo zahteve (JSON).

3. Pošlje POST zahtevek na ustrezno pot (npr. /api/xxx/create) za shranjevanje entitete v podatkovno bazo.

V primeru uspeha aplikacija prikaže obvestilo o uspešnem generiranju, v nasprotnem primeru obvesti o napaki.

#### Način uporabe

Uporabnik izbere opcijo "Generate" v meniju. V obrazec vnese število entitet ter dodatne nastavitve, nato klikne gumb "Generate". Aplikacija samodejno izvede vse zahtevane operacije v ozadju. Na koncu se uporabniku prikaže potrditveno sporočilo ali sporočilo o napaki.

## Pridobivanje podatkov (screpanje)

#### Namen implementacije

Sistem omogoča avtomatizirano zbiranje javno dostopnih podatkov iz različnih virov (t.i. "scrapanje") in njihovo shranjevanje v bazo podatkov preko splentega API-ja. Namen je obogatitev sistema z realističnimi in relevantnimi podatki brez ročnega vnosa, kar pospeši razvoj ter omogoča boljše testiranje in demonstracijo funkcionalnosti.

#### Način implementacije

Uporabnik vmesniku izbere tip podatkov, ki jih želi scrapati (npr. policijske postaje, bolnišnice, gasilske enote). Ob potrditvi sistem izvede naslednje korake:

1. Scrapanje vsebine – prek knjižnice skrape.it se pridobi HTML vsebina strani.
2. Parsanje podatkov – iz HTML strukture se z uporabo CSS selektorjev izluščijo relevantni podatki (ime, naslov, mesto itd.).
3. Geolokacija – za vsako postajo se naslov pošlje API-ju za geolokacijo, ki vrne koordinate (lat/lng).
4. Shranjevanje v bazo – s pomočjo POST zahtevkov se podatki (vključno s koordinatami in dodatnimi metapodatki) pošljejo na strežnik.
5. Vizualna povratna informacija – uporabniku se prikaže status izvajanja in rezultat (uspešno / neuspešno).

#### Način uporabe

1. Uporabnik izbere vrsto enot za scrapanje (npr. “Policija”, “Gasilci”, “Bolnišnice”) preko izbirnega menija.
2. Po potrditvi aplikacija samodejno zažene postopek scrapanja in shranjevanja.
3. Ob koncu postopka se prikaže modalno obvestilo o uspehu (ali morebitni napaki).

| Tip enote          | Vir podatkov                                                                                                                                                                                                                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Policijske postaje | [https://www.policija.si/o-slovenski-policiji/organiziranost/policijske-uprave…](https://www.policija.si/o-slovenski-policiji/organiziranost/policijske-uprave…)                                                                                                                   |
| Gasilske postaje   | [http://zspg112.si/gasilske-enote/](http://zspg112.si/gasilske-enote/)                                                                                                                                                                                                             |
| Bolnišnice         | [https://www.gov.uk/government/publications/slovenia-list-of-medical-facilities/list-of-medical-facilities-and-practitioners-in-slovenia](https://www.gov.uk/government/publications/slovenia-list-of-medical-facilities/list-of-medical-facilities-and-practitioners-in-slovenia) |

## Pregled in urejanje podatkov

#### Namen implementacije

Omogočiti uporabniku pregled, spreminjanje in brisanje posameznih podatkovnih zapisov v aplikaciji. Ta funkcionalnost podpira ročno upravljanje nad vsebino baze prek uporabniškega vmesnika, brez potrebe po neposredni interakciji z bazo. Namen je poenostaviti testiranje ter omogočiti osnovno administracijo podatkov.

#### Način implementacije

Uporabniški vmesnik omogoča prikaz obstoječih podatkovnih enot. Vsaka entiteta se prikaže z osnovnimi informacijami in pripadajočimi akcijskimi gumbi za urejanje in brisanje. V primeru urejanja se entiteta preklopi v urejevalni način, kjer se vrednosti prikazujejo v obrazcih za besedilni vnos. Ob kliku na gumb za shranjevanje se izvedejo naslednji koraki:

1. Validacija vnosnih polj (npr. zahtevana polja niso prazna, pravilna oblika ID-jev ipd.).
2. Sestava zahteve v JSON obliki s posodobljenimi podatki.
3. Pošiljanje HTTP PUT zahtevka na ustrezno pot API-ja (npr. /api/xxx/update/{id}).
4. Po uspešni posodobitvi se lokalni prikaz podatkov sinhronizira z novo vrednostjo.

V primeru brisanja se izvede HTTP DELETE zahtevek, po katerem se entiteta odstrani iz prikaza. Implementacija je prilagojena tako, da omogoča tudi prihodnjo razširitev za vstavljanje novih entitet (prek POST zahtevka), čeprav ta funkcionalnost morda še ni aktivna.

#### Način uporabe

Uporabnik v vmesniku izbere podatkovno entiteto, ki jo želi pregledati ali urejati. Ob kliku na gumb "Edit" se omogoči vnos podatkov, ki jih je nato mogoče potrditi s klikom na "Save". V primeru napačnih ali nepopolnih vnosov aplikacija izpiše opozorilo.

Če uporabnik izbere možnost "Delete", se entiteta izbriše iz sistema, pri čemer se uporabniku prikaže potrditev ali morebitno opozorilo o napaki. Celoten proces poteka brez potrebe po osvežitvi strani in omogoča takojšen odziv aplikacije na spremembe.
