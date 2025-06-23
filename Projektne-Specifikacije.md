
<h2 align="center">1.1 Namen projekta</h2>

Projekt **SOS-Navigator** se osredotoča na izboljšanje odzivnosti nujnih služb (gasilci, reševalci, policija) z naprednim simulacijskim orodjem. Cilj rešitve je podpreti infrastrukturne načrtovalce pri optimizaciji razporeditve enot in predlogih za nove postaje na podlagi realnih in hipotetičnih situacij.

Uporabnik lahko v sistemu izvede:
- simulacijo posamezne nesreče in preveri, katera enota bi bila najhitrejša,
- napredno simulacijo z več hkratnimi nesrečami (npr. prometne konice, naravne nesreče),
- primerjavo odzivnih časov glede na obstoječe in virtualno dodane postaje,
- analizo učinkovitosti obstoječega omrežja v različnih pogojih.

Aplikacija združuje podatke iz javnih virov in omogoča analizo odzivnosti prek interaktivnega zemljevida in statističnih prikazov. Z uporabniku prijaznim vmesnikom omogoča testiranje "kaj-če" scenarijev in s tem prispeva k boljšemu načrtovanju infrastrukture.

---

<h2 align="center">1.2 Ciljni uporabniki in njihove potrebe</h2>

Rešitev je namenjena strokovni javnosti, zlasti:

- urbanistom in infrastrukturnim načrtovalcem,
- analitikom in strokovnjakom za logistiko,
- mentorjem in akademskemu osebju,
- razvijalcem, ki želijo projekt nadgraditi.

Uporabniki pričakujejo:

#### Visoko prioritetne funkcije:
- interaktivni zemljevid z vsemi postajami in možnostjo filtracije po tipu službe,
- vnos lokacije nesreče in izpis optimalne poti do nje,
- grafični prikaz odzivnosti z uporabo vizualnih elementov (čas, razdalja),
- vizualizacija toplotnih kart (heatmap) glede na zgodovinske podatke,
- pregled pokritosti območij in identifikacija kritičnih regij,
- poročila o učinkovitosti po regijah.

#### Srednje pomembne zahteve:
- možnost simulacije vpliva dodatnih (virtualnih) postaj,
- možnost prikaza več hkratnih nesreč za testiranje odzivnosti sistema,
- preprost uporabniški vmesnik z jasnimi podatki in prikazi.

#### Manj kritične (nizko prioritetne) funkcije:
- generiranje poročil v PDF formatu,
- izvoz podatkov v CSV za nadaljnjo analizo,
- podpora za različne jezike uporabniškega vmesnika.

---

<h2 align="center">1.3 Rešitve in tehnologije</h2>

Funkcionalnosti sistema so bile implementirane z uporabo več programskih komponent:

- **Scraper modul** (Kotlin): pridobiva podatke o lokacijah postaj s spletnih virov (npr. bolnišnice, policijske postaje, gasilske enote).
- **Namizna aplikacija** (Jetpack Compose): omogoča uvoz, urejanje in ustvarjanje simulacijskih podatkov, ki se pošljejo v sistem.
- **Spletna aplikacija** (React + Node.js + Express): prikazuje podatke na zemljevidu ter omogoča vse uporabniške interakcije in analize.
- **Docker + GitHub Actions:** zagotavljata avtomatsko posodabljanje in uvajanje sistema v produkcijsko okolje.
- **GeoJSON generator:** lastni skript, ki omogoča pretvorbo mestnih podatkov v format, združljiv z zemljevidnimi knjižnicami.

---

<h2 align="center">1.4 Ključne funkcionalnosti in sistemske zahteve</h2>

#### Glavne funkcionalnosti:
- dinamična vizualizacija najhitrejše poti do nesreče,
- možnost simuliranja različnih scenarijev,
- grafi odzivnosti po regijah in tipih enot,
- upravniški nadzor nad bazo postaj, uporabnikov in simulacij,
- interaktivno filtriranje postaj po vrsti in območju.

#### Sistemske zahteve:
- Za uporabnike: sodoben spletni brskalnik z JavaScript podporo (Chrome, Firefox, Edge ipd.).
- Za razvijalce: 10+ GB prostora, vsaj 4 GB RAM, podpora za Docker in Node.js okolje.
- Za produkcijo: gostovanje na strežniku s podporo za Docker in CI/CD integracijo.
