# Muutosloki

## Julkaisematon

- Korjaus: painesäädetyn pumpun *Akselin ottoteho* ja *Akselin vääntö* laskettiin täydellä kierrostilavuudella, joten lepotilassa (tuotto 0 L/min) näkyi esimerkiksi 2,47 kW ja 16,2 Nm. Nyt arvot lasketaan hetkellisellä kierrostilavuudella: T = f·Vg·Δp / (20π·ηhm). Vakiotilavuuspumpun arvot eivät muutu. Simuloituihin paineisiin ja virtauksiin korjaus ei vaikuta. Uusi testi V27 ja testirajapinnan funktio `pumpShaft`.
- Korjaus: kaksi saksankielisen käyttöliittymän tekstiä oli osittain englanniksi (kuristusventtiilin mitoitusapu, letkun virtausnopeuden varoitus).
- Kopioi kuva: kuvan otsikko ja PNG-tiedoston nimi valitulla kielellä (aiemmin piirikaavion ja oskilloskoopin otsikko jäi suomeksi englannin- ja saksankielisessä kuvassa). Uusi testi KV10 tarkistaa, että jokaisen kaavion kuvassa on vain valitun kielen tekstejä.
- Saksankielinen käyttöliittymä (FI | EN | DE -valitsin, `?lang=de`, selaimen kieli de). Termit tarkistettu saksalaisista standardeista ja alan termistöstä. Kielitestit tarkistavat, ettei saksankielisessä näkymässä ole kääntämättömiä rivejä.
- Käyttöohje englanniksi (`docs/user-manual.md`) ja saksaksi (`docs/bedienungsanleitung.md`) omilla kuvakaappauksilla (`docs/kuvat/en/`, `docs/kuvat/de/`). `tools/rakenna_ohje.py` rakentaa kaikki kolme HTML-sivua, ja simulaattorin Käyttöohje-linkki avaa valitun kielen ohjeen.
- Kopioi kuva -painike jokaiseen kaavioon: kaavio leikepöydälle PNG-kuvana vaalealla taustalla ja kaksinkertaisella tarkkuudella, otsikon, selitteen ja lähdemerkinnän kanssa. Jos selain estää kopioinnin, kuva avautuu ikkunaan tallennettavaksi. Yhteinen SimKuva-moduuli kaikissa simulaattoreissa. Testit KV01–KV04.
- Palautekanava: yläpalkin *Palaute*-painike avaa lomakkeen (fysiikka / virhe / kehitysehdotus), joka avaa valmiiksi täytetyn GitHub-issuen repon lomakepohjalla. Mukaan liitetään automaattisesti piiri (Tallenna / lataa -muoto), versio, malli, kieli, selain ja varoitukset. Jos piiri ei mahdu linkkiin, se kopioidaan leikepöydälle. Varareitit ilman GitHub-tiliä: Kopioi raportti ja Lähetä sähköpostilla. Lomakkeen ollessa auki simulaattorin pikanäppäimet eivät toimi. Uudet testit P01–P07 (`tests/test_palaute.py`).

## 1.6.0 – 2026-10-28

- Letkujen mitoitus: sisähalkaisija, pituus ja linjan tyyppi (automaattinen tunnistus tai valinta). Ominaisuuspaneelissa virtausnopeus, suositusnopeus, Reynoldsin luku, kitkakerroin, painehäviö ja öljytilavuus.
- Kehittyneessä mallissa letkun painehäviö (laminaari Hagen–Poiseuille, turbulentti Blasius, öljy ISO VG 46) ja öljytilavuus ovat mukana laskennassa. Yksinkertaisessa mallissa letkut ovat häviöttömiä, ja laskennallinen häviö näytetään vertailuksi.
- Mitoitusapu ehdottaa vakiosisähalkaisijaa suositellun virtausnopeuden perusteella (SAL Hydro), ja varoitus kertoo, jos letkun virtausnopeus ylittää suosituksen.
- Esimerkkipiirien letkut on mitoitettu suositusten mukaan. Kehittyneen mallin lukuarvot muuttuvat letkuhäviöiden verran (esim. esimerkin 1 ulosajopaine 11,9 → 12,0 bar ja päätypaine 102,8 → 103,1 bar); käyttöohjeen kuvat päivitetty.
- Testi V01 mittaa nyt paineenrajoitusventtiilin oman liitännän paineen. Uudet testit V23–V26, M08, U06 ja K05 (`tests/test_letku.py`).

## 1.5.0 – 2026-10-19

- Usean komponentin valinta: Shift+veto tyhjästä kohdasta valitsee laatikolla, Shift+klikkaus lisää tai poistaa valinnasta, Ctrl+A valitsee kaiken ja Esc poistaa valinnan.
- Valitut siirtyvät ryhmänä vetämällä; niiden väliset letkut siirtyvät reitteineen.
- Kopioi ja liitä (Ctrl+C / Ctrl+V) komponenteille mitoituksineen ja niiden välisille letkuille. Delete poistaa kaikki valitut.
- Käyttöliittymätestit U04–U05.

## 1.4.0 – 2026-10-19

- Letkun reittiä voi muokata vetämällä letkun osaa. Päät pysyvät kytkettyinä, reitti pysyy suorakulmaisena ja seuraa komponentteja, kun niitä siirretään. Muokattu reitti tallentuu piirin mukana.
- Kaksoisklikkaus letkuun tai ominaisuuspaneelin Automaattinen reitti -painike palauttaa automaattisen reitin.
- Uudet käyttöliittymätestit U01–U03 (`tests/test_kaytto.py`).

## 1.3.0 – 2026-10-19

- Simulointimallin valinta yläpalkissa: **Yksinkertainen** (ihanteelliset komponentit, tulos vastaa käsinlaskua) ja **Kehittynyt** (kitka, vuodot, hyötysuhteet ja venttiilien painehäviöt). Valinta vaihtuu lennosta kuten kieli, muistetaan selaimessa ja voidaan antaa linkissä (`?malli=yksinkertainen`, `?mode=simple`).
- Yksinkertaisessa mallissa ominaisuuspaneeli näyttää vain perusmitoituksen. Kehittyneen mallin häviöparametrit säilyvät tallessa mallia vaihdettaessa.
- Käyttöohjeeseen osio malleista, esimerkkien arvot yksinkertaisella mallilla, harjoitustehtäviin mallimerkinnät ja kaksi mallien vertailutehtävää.
- Uudet testit M01–M07 (`tests/test_malli.py`) ja kielitesti K04.

## 1.2.0 – 2026-10-19

- Uudet komponentit: 3/2-suuntaventtiili ja virranjakoventtiili (säädettävä jakosuhde). Paletissa on nyt 15 komponenttia.
- Sylinterin asentoon lisätty vaihtoehto Pysty, ulosajo alas (männänvarsi alaspäin, riippuva kuorma).
- Uudet esimerkkipiirit 5–7: pikaliikekytkentä 3/2-venttiilillä, moottori sylinterin rinnalla sekä virranjakoventtiilit ja vastaventtiilit.
- Vastaventtiilin avautumiskäyrää terävöitetty, jotta suljettu venttiili ei vuoda virranjakajan kaltaisissa silmukoissa.
- Uudet validointitestit V17–V22 ja laadulliset tarkistukset L09–L11. Käyttöohjeeseen lisätty uudet komponentit, esimerkit ja harjoitustehtävät.

## 1.1.1 – 2026-10-07

- Oppilaitoksen lyhenne muotoon SEAMK.
- Tekijämerkintään lisätty työnjako ja maininta tekoälyavusteisesta toteutuksesta.

## 1.1.0 – 2026-10-05

- Englanninkielinen käyttöliittymä. Kieli vaihdetaan lennosta yläpalkin FI | EN -valitsimella, valinta muistetaan selaimessa, ja suoran linkin saa parametrilla `?lang=en`. Lukuarvot näytetään valitun kielen desimaalierottimella.
- Varoituksilla on kielestä riippumattomat koodit (testirajapinta `warningCodes`), ja testi V16 käyttää niitä.
- Uudet kielitestit K01–K03 (`tests/test_kieli.py`).

## 1.0.1 – 2026-10-04

- Käyttöohje julkaistaan verkkosivuna simulaattorin rinnalla (docs/kayttoohje.html), ja simulaattorin yläpalkissa ja Ohje-ikkunassa on linkki siihen.

## 1.0.0 – 2026-10-04

Ensimmäinen julkinen versio.

- 13 komponenttia, letkukytkennät, paine-, virtaus-, voima- ja nopeusanturit sekä käyrät.
- Mitoitusparametrit, lasketut arvot ja mitoitusapu.
- Neljä esimerkkipiiriä.
- Käyttöohje (docs/kayttoohje.md).
- Testirajapinta `window.HydSim` ja 17 automaattista validointitestiä (V00–V16).
- Ajastettu validointi, lukukausittainen opettajan validointikierros ja GitHub Pages -julkaisu.
