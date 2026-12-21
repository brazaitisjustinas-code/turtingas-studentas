# „Turtingiausias studentas“: GitHub Pages versija

Žaidimo puslapis yra **GitHub Pages**, o mokinių duomenys keliauja į tavo **Google lentelę** per nedidelį Apps Script serverį. Todėl žaidžia visa klasė vienu metu, mokytojo skydas mato visus mokinius, o viršuje nebėra Apps Script juostos.

Failai (repozitorijos aplanke `turtingas-studentas/`):
- `index.html`: žaidimas (keliauja į GitHub).
- `config.js`: viena eilutė su serverio adresu (keliauja į GitHub).
- `Code.gs`: serveris (keliauja į Apps Script).

Diegti reikia vieną kartą, tai užtrunka apie 10 minučių.

## 1. Serveris Google lentelėje
1. Atsidaryk https://sheets.new ir pavadink lentelę, pvz., „Turtingiausias studentas“.
2. Meniu pasirink **Plėtiniai → Apps Script**.
3. Ištrink `Code.gs` turinį ir įklijuok viską iš šio aplanko failo **Code.gs**. HTML failo čia kurti nereikia.
4. Eilutėje `MOKYTOJO_PIN = '1234'` įrašyk savo PIN kodą.
5. Eilutėje `TRUMPA_NUORODA` palik savo TinyURL nuorodą, bet ją reikės nukreipti į GitHub adresą (žr. 3 žingsnį). Jei trumpos nuorodos nenori, palik `''`.
6. Spausk 💾, tada **Diegti → Naujas diegimas → Žiniatinklio programa**. „Vykdyti kaip“: **Aš**, „Kas turi prieigą“: **Bet kas**. Spausk **Diegti** ir leisk prieigą.
7. Nukopijuok adresą, kuris baigiasi `/exec`. Atsidarius jį naršyklėje turi pasirodyti tekstas „Turtingiausio studento serveris veikia“.

> Jau turi seną (v2) diegimą? Gali naudoti tą pačią lentelę: pakeisk `Code.gs` turinį šiuo failu ir paskelbk naują versiją (**Diegti → Tvarkyti diegimus → ✏️ → Versija: nauja versija → Diegti**). Adresas `/exec` nepasikeis. Senas `index` HTML failas nebereikalingas.

## 2. Puslapis GitHub'e
1. Prisijunk prie https://github.com ir spausk **New repository**. Pavadinimas, pvz., `turtingiausias-studentas`, pasirink **Public**, spausk **Create repository**.
2. Spausk **uploading an existing file** ir įkelk `index.html` bei `config.js`. Apačioje spausk **Commit changes**.
3. Atsidaryk `config.js` (spustelk failą, tada pieštuką ✏️) ir tarp kabučių įklijuok 1 žingsnio `/exec` adresą:
   ```
   window.ZAIDIMO_API = 'https://script.google.com/macros/s/…/exec';
   ```
   Spausk **Commit changes**.
4. **Settings → Pages**. Prie „Branch“ pasirink **main** ir **/(root)**, spausk **Save**.
5. Po 1–2 minučių viršuje pasirodys adresas, pvz., `https://tavovardas.github.io/turtingiausias-studentas/`. Tai žaidimo adresas.

## 3. Trumpa nuoroda
TinyURL nuorodą nukreipk į GitHub adresą. Jei TinyURL nuorodos keisti negali, susikurk naują ir ją įrašyk į `Code.gs` eilutę `TRUMPA_NUORODA`, tada paskelbk naują versiją.

## 4. Žaidimas pamokoje
- **Žaidimo adresas:** `https://brazaitisjustinas-code.github.io/turtingas-studentas/turtingas-studentas/`. Pagrindinis adresas `…/turtingas-studentas/` (ir senos nuorodos su `?mokytojas` ar kodu) automatiškai nukreipia į šį aplanką.
- **Mokytojo skydas:** `https://brazaitisjustinas-code.github.io/turtingas-studentas/turtingas-studentas/?mokytojas`. Įvesk PIN.
- **Mokiniai** nuskenuoja QR kodą skyde (jis veda į GitHub puslapį su jau įrašytu kodu) arba atsidaro adresą ir įveda 4 skaitmenų kodą.
- Toliau viskas kaip anksčiau: **Pradėti mėnesį**, **Kita diena**, reitingas kas 5 dienas, loterija, balsavimai, **Paskelbti rezultatus**, **Naujas žaidimas**.
- Visi duomenys ir rezultatai kaupiami Google lentelės lape „Mokiniai“.

## Kai keisi failus
- Pakeitei `index.html`: GitHub'e atsidaryk `turtingas-studentas/index.html` → **…** → **Upload files** (arba ištrink ir įkelk iš naujo) → **Commit changes**. Puslapis atsinaujins per 1–2 minutes.
- Pakeitei `Code.gs`: įklijuok Apps Script'e ir paskelbk naują versiją (**Tvarkyti diegimus → ✏️ → nauja versija**).
- `config.js` keisti nereikia, kol `/exec` adresas tas pats.

## Jei kas nors neveikia
- **„Nepavyko susisiekti su serveriu“**: patikrink, ar `config.js` adresas baigiasi `/exec`, ar diegime pasirinkta „Kas turi prieigą: Bet kas“ ir ar paskelbei naują versiją po `Code.gs` pakeitimo.
- **Skyde rodo „Peržiūros režime PIN – 1234“**: `config.js` adresas tuščias arba failas neįkeltas. Tada žaidimas veikia tik vienoje naršyklėje.
- **Peržiūra be serverio:** palik `config.js` tuščią ir atsidaryk `index.html` naršyklėje (mokytojui `#mokytojas`, PIN 1234). Tinka tik apžiūrėti.
- **Mokytojo skyde rodomas raudonas užrašas „Nepavyksta gauti naujų mokinių duomenų“**: serveris neatsako. Dažniausia priežastis – išnaudota Google dienos riba (Apps Script → **Vykdymai** matysi klaidą „Service invoked too many times“). Įsitikink, kad paskelbta naujausia `Code.gs` versija: ji serverį apkrauna kelis šimtus kartų mažiau. Riba atsinaujina per parą.
