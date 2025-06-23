# 🚑 Namestitev in Prijava v SOS-Navigator

## 1. Zahteve

Preden začnete, preverite, ali imate nameščene naslednje komponente:

- **Node.js** (priporočena verzija: 18 ali več)
- **npm** (nameščen skupaj z Node.js)
- **MongoDB** (lokalna ali oblačna instanca)
- **Kotlin** (za namizne administrativno aplikacijo)
- **Git** (za kloniranje repozitorija)

## 2. Kloniranje repozitorija

Odprite terminal in zaženite:

```bash
git clone <https://github.com/jovanovZ/SOS-Navigator.git>
cd SOS-navigator
```

## 3. Nastavitev okolja

### Backend

1. Premaknite se v mapo backend:

```bash
cd backend
```

2. Namestite odvisnosti:

```bash
npm i
```

3. Ustvarite datoteko .env z naslednjo vsebino:

```
PORT=3002
MONGO_URI=<vaš mongodb URI>
```

### Frontend

1. Premaknite se v mapo frontend:

```bash
cd frontend
```

2. Namestite odvisnosti:

```bash
npm i
```

3. Ustvarite datoteko .env z naslednjo vsebino:

```
REACT_APP_IP=http://localhost:3002
```

## 4. Zagon aplikacije

### Backend

V mapi `/backend` zaženite

```bash
npm start
```

Privzet naslov za strežnik je http://localhost:3002

### Frontend

V mapi `/frontend` zaženite

```bash
npm start
```

Privzet naslov za strežnik je http://localhost:3000

## 5. Prva prijava v sistem

- Odprite brskalnik in pojdite na http://localhost:3000.

- Prikaže se login stran.

- Vnesite svoje uporabniško ime in geslo.

- Če še nimate računa, kliknite Registracija in si ustvarite nov račun.

- Po uspešni prijavi boste preusmerjeni na glavno stran aplikacije.

## 6. Namizna aplikacija (Kotlin)

Namizna aplikacija je del **Kotlin Multiplatform** projekta in se nahaja v mapi `/desktop`.

### Zahteve

- **Java Development Kit (JDK)** – Verzija 17 ali novejša
- **Gradle** – lokalno nameščen ali uporaba priloženih skript `gradlew`/`gradlew.bat`
- **Kotlin Multiplatform** projekt – podprto z IntelliJ IDEA ali Android Studio

### Nastavitev okolja

V mapi `desktop` ustvarite datoteko `.env`, ki naj vsebuje naslednje vrstice:

```
LOCATION_API_KEY=<vaš kjuč>
BACKEND_URL="http://<vaš IP naslov>:3002"
```

**LOCATION_API_KEY** pridobite na spletni strani [https://opencagedata.com/api](https://opencagedata.com/api). Ustvarite brezplačen račun, nato pa pridobite API ključ.

### Zagon aplikacije

> **Opomba:** Pred zagonom namizne aplikacije mora biti backend strežnik že zagnan. Navodila za zagon backenda se nahajajo zgoraj bod točko 4.

1. Odprite terminal in se premaknite v glavno mapo projekta (če uporabljate `gradlew` iz root-a):

```bash
cd desktop
```

2. Aplikacijo lahko zaženete na enega izmed naslednjih načinov:

- Ukazna vrstica (Unix/MacOS):

```bash
./gradlew :desktop:run
```

- Ukazna vrstica (Windows)::

```
gradlew.bat :desktop:run
```

- IntelliJ IDEA:
  - Odprite projekt v IntelliJ IDEA.
  - V projektu poiščite datoteko `src/main/kotlin/Main.kt`
  - Z desnim klikom nanjo izberite Run 'MainKt' ali uporabite zelen gumb za zagon
