# Nosturisimulaattori

Selaimessa toimiva 3D-nosturipeli: Liebherrin ajoneuvonosturit oikeilla teollisuusalueilla.

**Pelaa:** https://mattiporkola.github.io/nosturipeli/

Peli on `index.html` ja kaksi erillistä karttatiedostoa (`data/raahe.json`, `data/porvoo.json`). Vain three.js ladataan
CDN:stä, joten käynnistys vaatii nettiyhteyden. Toimii tietokoneella ja puhelimessa (kosketusohjaimet).

## Valikko

1. **Kaupunki ja alue**
   - **Raahe – Lapaluodon satama- ja teollisuusalue**: Lapaluodon satama, Raahen terästehdas, Pikiruukin- ja Thompsoninlaiturit,
     Lapaluoto, Pitkäkari ja saaristo.
   - **Porvoo – Kulloo–Ölsten ja Kilpilahden jalostamoalue**: Kilpilahden (Sköldvik) jalostamo, säiliöalue (n. 190 säiliötä),
     öljysatama, petrokemian tehtaat ja muovitehtaat, voimalaitos sekä Kulloo–Ölsten. Alueen oma keikka: lämmönvaihdinnipun veto jalostamolla.
   Alueen vaihto lataa sivun uudelleen ja hakee valitun alueen karttatiedoston.
2. **Nosturi**: LTM 1060-3.1, LTM 1095-5.1 ”Syömähammas” ja uutena **LTM 1750-9.1**.
3. Vuorokaudenaika, sää (myös tuuli: korkeat kuormat heiluvat), muu liikenne, grafiikka ja huoltoviat (letkurikko, AdBlue/ureasuutin,
   huoltoauto, kaivinkone ja maanvaihto) kuten Tupos tutuksi vol 2:ssa.
4. Ulkoasu ja ääni.

## Ohjaus (kuten oikeissa Liebherrin ohjaimissa)

- Ajo: nuolet tai WASD, välilyönti jarru, Shift kaikkipyöräohjaus.
- **T** tukijalat (ja vastapainot). **Vasen ohjain = WASD**: A/D kääntö, W teleskooppi ulos, S sisään.
- **Oikea ohjain = nuolet**: ↓ vinssi ylös (nosto), ↑ vinssi alas (lasku), ← puomi ylös, → puomi alas.
- G koukku kiinni/irti, K/L kuorman kääntö, H nopeuta, N merkinantaja, J ⏭ suoraan keikalle, O kieltäydy keikasta,
  C kamera, M kartta, +/− zoom. Kosketusnäytöllä kaksi virtuaalista ohjainta.
- LICCON-näyttö: säde (nimellinen ja todellinen), taipuma, kuorma, sallittu kuorma, käyttöaste. Ylikuorma 100 %:ssa,
  nosturi kaatuu yli 115 %:ssa.

## LTM 1750-9.1 ja kokoaminen apunosturilla

LTM 1750 (max 750 t, 52 m teleskooppipuomi, 9 akselia, vastapaino max 204 t) ajetaan työmaalle kuljetuskunnossa ilman
tukijalkapalkkeja, pohjalaattaa, powerpackia ja vastapainoja. **Kokoamiskeikka alkaa kokoamisella** (1750:llä on kolme keikkatyyppiä: kokoaminen + raskas nosto, kolonnin tandemnosto ja muuntajan vaihto):

1. 1750 rullaa merkitylle pystytyspaikalle. Sen vieressä odottaa valmiiksi tuettu **apunosturi** (LTM 1095-5.1 ”Syömähammas”
   tai LTM 1160-5.1 – ei koskaan LTM 1060), ja pelaaja siirtyy apunosturin ohjaamoon. Apunosturi seisoo valitulle nosturille sopivalla paikalla: powerpackin (23,6 t) nosto on noin 85-90 % kuormitus (1095: ~12,7 m säde, 1160: ~20,5 m).
2. Rekat tuovat osat yksi kerrallaan asennusjärjestyksessä, ja ne nostetaan merkittyihin kohtiin:
   Osapainot ovat Liebherrin LTM 1750-9.1 -esitteen (s. 10) mukaiset:
   - neljä **tukijalkapalkkia** (Klappholme, tähtimäinen VarioBase-tuenta), kukin nostetaan erikseen alavaunun kylkeen ja käännetään (K/L) n. 45° ulospäin (kapeneva kotelopalkki, teleskooppiosa, kärjessä pystysylinteri ja pyöreä tukilevy):
     etummaiset 2 × 4,9 t ja takimmaiset 2 × 4,6 t;
   - vastapainon **pohjalaatta** (Aufnahmeplatte, 11 t) ylävaunun perään;
   - **powerpack** (vastapainorunko vinsseineen ja moottoreineen, 23,6 t) pohjalaatalle – raskain nosto;
   - **koukkupylpyrä** 269 t (5,35 t, maahan 1750:n eteen köysitystä varten);
   - **vastapainolevyt** 8 × 10 t pinotaan powerpackin runkoon (kaksi pinoa).
3. Jokaisen osan jälkeen kaksi asentajaa kävelee osalle ja tapittaa, kytkee tai lukitsee sen (H nopeuttaa). Väärää osaa ei voi
   nostaa – merkinantaja kertoo seuraavan vaiheen.
   **Ohitusnappi (B tai painike ”⏭ Ohita osa (B)”):** yksi painallus = seuraava osa lentää itsestään rekalta paikalleen (lyhyt animaatio,
   asentajat kuittaavat sen valmiiksi) – voi painaa useasti, yksi osa per painallus. Rekka saapuu tarvittaessa heti. Kun kaikki osat ovat
   paikallaan, keikka jatkuu normaalisti apunosturin lähtöön ja varsinaiseen nostoon. Ohitetuista osista ei saa osapisteitä (+30), ja
   kokoamisbonus ja keikan loppupisteet pienenevät (jokainen ohitettu osa −(50 % / osien määrä), enintään −50 %); HUD näyttää ohitetut osat.
4. Kun kaikki on paikallaan, apunosturi pakkaa ja ajaa pois, ja pelaaja on taas 1750:n ohjaamossa: T laskee tukijalat: palkit kääntyvät
   alavaunun kyljistä vinoon ulos tähdeksi (max 12 × 12 m) ja pystysylinterit painavat pyöreät tukilevyt maahan
   (vastapainot ovat jo ylävaunussa).
5. Erikoiskuljetus tuo keikan pääkuorman (esim. Kilpilahdessa reaktori 95 t, lämmönvaihdin tai kolonnin alaosa;
   Raahessa 110 kV muuntaja, valssituoli tai kaasunpuhdistimen osa), joka nostetaan 1750:llä perustukselle.

Pelin kuormitustaulukko 1750:lle: noin 215 t / 12 m täydellä vastapainolla, skaalattuna asennetun vastapainon mukaan
(pohjalaatta + powerpack + levyt, yhteensä noin 115 t). Taulukko on yksinkertaistettu pelimalli, ei valmistajan virallinen taulukko.

## Kolonnin tandemnosto (LTM 1750 + apunosturi)

LTM 1750:n toinen keikkatyyppi (arvotaan kokoamiskeikan ja muuntajan vaihdon kanssa, kukin 1/3, molemmilla alueilla; Porvoossa jalostamon/teollisuusalueen työmaille, Raahessa
terästehtaan ja sataman teollisuusalueille). Tässä keikassa 1750 on **valmiiksi koottu** (kaikki tukijalkapalkit, powerpack ja täysi 204 t vastapaino
ovat paikallaan), joten ei kokoamisosuutta. Vain LTM 1750 on pelaajan nosturi; apunosturi (LTM 1160-5.1 tai 1095-5.1 ”Syömähammas”, valitaan
kuormitustaulukosta sen mukaan, kumpi kantaa alapään osuuden) on **automaatti**, joka seuraa pelaajan nostoa.

1. Pitkä pystykolonni (36–46 m, halkaisija 2,7–3,6 m, **45–70 t**, kuormitustaulukosta mitoitettu 74–88 % kuormitukselle; ks. osio ”Taakka ↔ puomi” alla) makaa kahdella kuljetustelineellä (kyltit,
   VAARA-kyltti, asentajat). Ankkuripulttijalusta (betonipylväs + 12 pulttia) on 1750:n työsäteellä (~15–16 m) ja merkitty keltaisella renkaalla.
2. Pelaaja tukee 1750:n (T), nostaa puomin pystyyn (kärki yli ~48–62 m kolonnin koosta riippuen, tarvittava puomin kärkikorkeus näkyy HUD:ssa) ja nostaa **puomin kärjestä** ja kiinnittää koukun (G)
   kolonnin **nostoakseleihin** (aivan yläpään lähellä, 3 m päässä päästä; pitkät nostoliinat ylittävät kolonnin pään). Alapäässä on **apunosturin tukisilmukat** (köysi + valjaat).
3. Kun vinssi nostaa (nuoli ↓), kolonni kääntyy pystyyn: nostoakselin nousu h antaa kallistuksen sin(ψ) = h / (a − R). Kuorma jakautuu
   tasapainon mukaan **noin 60 % 1750:lle ja 40 % apunosturille** (nostoakselin ja painopisteen momenttivarret). Apunosturi seuraa alapäätä
   (puomi kääntyy, nousee ja teleskoopit automaattisesti) ja LICCON näyttää 1750:n kuormitusosuuden (noin 45 % alussa), HUD myös apunosturin osuuden ja käyttöasteen.
4. Viimeisen ~15° aikana apunosturi **laskee alapään** ja 1750 ottaa 100 % kuormasta (kuormitus noin 55–85 % valitulla säteellä). Kun kolonni roikkuu pystyssä,
   asentajat **irrottavat apuköyden** (7 s, H nopeuttaa) ja apunosturin koukku nousee puomin kärkeen.
5. Pelaaja vie roikkuvan kolonnin jalustalle (K/L kääntää: 12 pultin kuvio, ±15° riittää), laskee hitaasti ja irrottaa koukun (G). Sijoitustoleranssi
   0,45 m / 8° / 0,3 m. Asentajat kiristävät ankkuripultit ja mutterit (14 s) – keikka valmis. Merkinantaja ohjaa radiolla.

Fysiikka: kolonni on tavallinen nosturikoodin heiluva kuorma (ripustuspiste = nostoakseli); kallistus ja massaosuus lasketaan joka ruudulla nostoakselin korkeudesta
(src/69-kolonni.js), apunosturi käyttää omaa 1095/1160-mallia (makeModel) ilman LR-kokoamiskoneiston tilaa, puomin asento ratkaistaan käänteiskinematiikalla.
Jos apunosturin kuormitus ylittää 100 % (kolonnin alapää vedetty liian kauas), peli varoittaa. Savutesti: test/kolonni_smoke.js (+ test/smoke.js).

## Muuntajan vaihto (kaikki nosturit, Raahe + Porvoo)

Sähköasemalla / teollisuusalueen voimalaitoksen tai terästehtaan (Raahe) ja jalostamon / voimalaitosalueen (Porvoo) tiellä seisoo muuntaja-asema:
betonipohjainen **öljyallas** (reunakivet, sora, perustuspalkit kiskoineen), sen päällä **vanha muuntaja kylmänä ja irrotettuna** (säleikkö-/radiaattoriseinät
päädyissä, läpivientieristimet eli HV-/LV-bushingit, ekspanderi, nostokorvakkeet, tyyppikilvet), HV-pään **kiskopylväät ja palomuuri**, **purkualusta**
(laatta + tukipuut) ja **uusi muuntaja lavetilla** (kuljetusalusta pyörineen ja tukijaloin). Kyltit: ”MUUNTAJA T-xx · VAARA · SÄHKÖASEMA”, ”VAARA – KORKEAJÄNNITE”,
”PURKUALUSTA”, ”LAVETTI · UUSI MUUNTAJA”. Merkinantaja ja 3 asentajaa. Keikka arvotaan muiden joukosta kaikille nostureille; **LTM 1750:lle** arvotaan
1/3 todennäköisyydellä kokoamis-, kolonni- tai muuntajakeikka (1750 on muuntajakeikassa valmiiksi koottu, vastapaino 204 t, kuten kolonnikeikassa).

1. Pelaaja tukee nosturin (T). Kun nosturi on tuettu, **asentajat irrottavat vanhan muuntajan** (8 s, H nopeuttaa): kiskoliitännät (jumpperit), maadoitusjohdot
   ja ankkurikiinnikkeet katoavat yksi kerrallaan.
2. Pelaaja nostaa **vanhan muuntajan neljästä nostokorvakkeesta** (4 köyttä) syrjään **purkualustalle** merkittyyn kohtaan (toleranssi 1,0 m / 10° / 0,35 m).
3. Pelaaja nostaa **uuden muuntajan lavetilta perustukselle**: sijoitustoleranssi **0,3 m / 5°** (HV-pää eli pitkät bushingit palomuurille päin, K/L kääntää) ja
   **pehmeä lasku**: laskunopeus enintään **0,3 m/s** (HUD näyttää nopeuden; liian kova lasku hylätään – nosta ja laske uudelleen).
4. **Asentajat kiinnittävät ja kytkevät** (12 s): ankkurit, maadoitus ja kiskoliitännät ilmestyvät, merkkilamppu vaihtuu punaisesta vihreäksi – keikka valmis.

Muuntajan massa mitoitetaan valitun nosturin kuormitustaulukosta työsäteelle ~14–16 m (kuormitus ~55–78 %, puomi ≈ 1,18 · säde + 4 m):
LTM 1060 ≈ 8–10 t (pieni jakelumuuntaja), Syömähammas (1095) ≈ 14–18 t, LTM 1160 ≈ 25–35 t, LTM 1750 ≈ 60–90 t (suuri voimamuuntaja).
Muuntajan mitat (tankki, säleiköt, bushingit) skaalautuvat massan mukaan; vanha muuntaja on 10 % kevyempi. Työmaa haetaan tieverkon pisteistä teollisuus-/voimalaitosvyöhykkeeltä
(sama menetelmä kuin lämmönvaihdinkeikassa; LTM 1750:llä avoimilta 1750-työmailta); koko jalanjälki (öljyallas + purkualusta + lavetti + pylväät + palomuuri)
tarkistetaan vapaaksi rakennuksista, säiliöistä, teistä, vedestä ja nosturin omasta alasta. Tiedostot: `src/69-muuntaja.js` (+ koukut 65-jobs.js, 66-jobs2.js,
67-radio.js, 69-reaktori.js, 90-frame.js). Savutesti: `test/muuntaja_smoke.js` (+ `test/smoke.js`, kind 'muuntaja').

## Nostosuunnittelu (LTM 1750-9.1, osa b)
Valikon nappi **📐 Nostosuunnittelu** (näkyy kun LTM 1750 on valittu; osoite `?plan=1` avaa suoraan). Erillinen suunnittelunäkymä ilman ajoa:
- **Data**: `data/ltm1750_charts.json` (kaikki 108 esitteen kuormitustaulukkoa, 32 233 kantavuussolua, s. 26-112) tiivistetään build.mjs:ssä tiedostoon `data/ltm1750_plan.json` (~330 kt), joka ladataan vasta suunnittelunäkymää avattaessa.
- **Haku** (`src/69-nostosuunnittelu.js`, `plnCap`): järjestelmä (T/TY/TNZF/TYNZF/TN/TYVEN/TYV2EN/TYV23EN), Y-kulma, ristikkopuomin pituus, teleskooppipuomin pituus, kärkikulma (NZF 0/10/20/38°, N-puomin kulma 84/76/66°) + säde -> kantavuus. Luetaan **seuraavan suuremman säteen riviltä** (ei interpolointia, kuten esitteessä); tyhjä solu = ei sallittu. T 16,3 m:n "vain taakse" -sarake jätetään pois. Esitteen taulukot pätevät vain vastapainolle 204 t / 360° / EN 13000, joten vastapainoa ja tukijalkaleveyttä ei voi vielä valita (R2-kohta).
- **Geometria**: puomin sivukuva (nivel 1,45 m kääntökeskiön takana, ~3,5 m korkealla; arvio) ratkaistaan työsäteelle: T/TY pelkkä puomi, NZF taittokulma, N kiikkuva ristikkopuomi. Kärkikorkeus + väli puomiin (puomin keskiviiva miinus puolipaksuus 0,8/0,7 m, taipumavara 0,8 % puomin pituudesta) lasketaan nostettavan osan laatikosta.
- **Tarkistukset** (vihreä/keltainen/punainen): kuormitus (taakka + nostovälineet + pylpyrä <= kantavuus; keltainen > 85 %), väli puomiin (>= 1 m; punainen < 0,3 m), koukkukorkeus (osa + vaijerit + pylpyrä + 1,5 m A2B), köysivoima (taakka / köydet x 9,81 <= 142 kN) ja pylpyrän kantavuus. Pylpyrän paino riippuu köysikertoimesta (arvio esitteen painovaihtoehdoista).
- **Pisteet**: 200 p kun ei punaisia + 800 p x (pienin täysin vihreä kokoonpano / oma koko)^2, -60 p / keltainen nosto, punaisella 0. Kokoonpanon koko = puomien pituudet + järjestelmän lisäosat (Y, V-jatkeet) + pylpyrä + köydet. Pienin riittävä / vihreä kokoonpano etsitään kaikista taulukoista (~3 000-30 000 vaihtoehtoa, ~0,2 s). Parhaat pisteet tallentuvat selaimeen.
- **Tehtävät**: tuulimylly 80 m (3 MW) ja 55 m (1,5 MW) (tornin 3 osaa, naselli, napa), kolonnin pystytys + putkisillan palkki, reaktorin asennus. **Kokeile nostoa** animoi noston sivukuvassa ja pysähtyy ensimmäiseen esteeseen (ylikuorma, köysi, törmäys, korkeus).
- Rajaukset: puomin harukset/V-jatkeet, roottorin lavat, vastapaino/VarioBase, tuuli ja nostokorkeuskaaviot (vektorikäyrät) eivät ole mukana; kolonni/reaktori ovat yhden nosturin nostoina (ei tandem). Tarkistus: `node test/plan_check.mjs`.

## Muut keikat

Kontti, huoltokatos, siilo, ontelolaatat, kattoristikot, kiuas ja palju (sokkonosto), rekka ojasta, joulukuusi, työveneen
vesillelasku rannalla (tukilevyt), **laivan lastaus Lapaluodon satamassa** (vain Raahe: projektikolli nostetaan laiturilta rahtilaivan
ruumankannelle merkittyyn kohtaan; kolli mitoitetaan valitun nosturin kuormitustaulukosta ~18 m säteelle, kuormitus noin 55–80 %,
kannella lastausmiehet sitovat kollin ketjuilla), **lämmönvaihdinnipun veto Kilpilahdessa** (vain Porvoo: jalostamoalueen tiellä seisoo vaakasuuntainen putkilämmönvaihdin (shell & tube)
telineillään ja sen vieressä on putkisilta. Vetolaite vetää 12–15 m pitkän putkinipun (tube bundle) ulos vaipasta väliaikaisille teline-jaloille, minkä jälkeen pelaaja nostaa
nipun kahdesta nostoliinasta viereiselle telinealustalle merkittyyn kohtaan. Nippu mitoitetaan valitun nosturin kuormitustaulukosta (noin 3–14 t, kuormitus noin 55–80 %);
asentajat tukevat nipun kiiloilla, kiristysliinoilla ja suojakansilla. Ei LTM 1750:lle), megakeikka LR 1200 + reaktori (vain Syömähammas) ja tuulivoimala LR 1800:lla.
Työmaat haetaan oikeilta alueilta (OpenStreetMapin nimetyt teollisuusalueet, laiturit ja kadut).

## Grafiikka ja tietolähteet

- **Kartta-aineisto: © OpenStreetMap-tekijät**, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/)
  ([openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)). Data haettiin kerran Overpass API:lla
  (`data/fetch_osm.mjs`) ja muunnettiin peliin (`build.mjs`); peli ei kutsu Overpassia ajon aikana.
- Rakennukset: OSM-pohjamuodot puristettu korkeuden mukaan (`height`, `building:levels` tai tyypin mukainen arvio),
  värit `building:colour` / `roof:colour` tai tyypin mukaiset oletusvärit, harja- ja aumakatot (`roof:shape` tai pienet talot).
- Säiliöt (`man_made=storage_tank`), piiput, kolonnit ja soihdut, satamanosturit, laiturit ja aallonmurtajat, raiteet,
  tiet, vesialueet (meri rakennettu rantaviivasta `natural=coastline`, saaret mukaan lukien), metsät ja muu maankäyttö
  (25 m ruudukko).
- Maasto on tasainen (satama- ja teollisuusalueet ovat lähes tasaisia). Korkeusmallia ei käytetty.
- 3D-kirjasto: [three.js](https://threejs.org/) (MIT). Ajoneuvo- ja nosturimallit on tehty koodissa itse.

## Varikko

Peli alkaa aina varikolta: nosturi on pysäköitynä pihalla tien suuntaan, ja pihalla seisoo muita nosturikalustoa (koriste).

- **Raahe**: Ristikarinkatu 83, Varvinranta – lisätty varikkohalli, piha-asfaltti, pihatie ja "VARIKKO"-kyltit (OSM:ssä ei talonumeroita, joten piha on valittu kadun varrelta).
- **Porvoo**: E. Helaakoski Oy, Nybyntie 3, Kulloo – hallina OSM-rakennus, jonka seinässä on "E. HELAAKOSKI" -kyltti, sekä piha ja pihatie.

Varikon data tehdään `build.mjs`:ssä (`AREAS.<alue>.depot` → `MAP.depot`), piirto on tiedostossa `src/71-varikko.js`.

## Pistetaulu

Yhteinen pistetaulu on Firebase Realtime Databasen polussa `/nosturisim/v1` (erillään Tupos tutuksi vol 2:n `/v1`-polusta),
alueittain (Raahe, Porvoo). Jos yhteys ei toimi, tulokset tallentuvat selaimeen. Testitilassa (`?auto=1`) peli ei kirjoita
yhteiseen tauluun. Tietokannan säännöt: `data/firebase_rules.json` (ei julkaista).

## Kehitys

- `node data/fetch_osm.mjs` – hae OSM-data (vain kun data päivitetään)
- `node build.mjs` – rakenna `data/*.json` ja `index.html`
- `serve.ps1` – paikallinen testipalvelin (portti 8772), `publish.ps1` – julkaisu
- Savutestit (kerran keikkaa kohti, nopeat): `test/laiva_smoke.js` (laivan lastaus, Raahe), `test/lampo_smoke.js` (lämmönvaihdinnipun veto, Porvoo), `test/muuntaja_smoke.js` (muuntajan vaihto), `test/smoke.js` (alue × nosturi, kaikki keikat).
- Testit: `test/k17test.js` (LTM 1750 -keikka alusta loppuun oikealla fysiikalla), `test/svtest.js` (huoltoviat),
  `test/tvtest.js` (tuulivoimala). Debug: `TA.k17Phase(n)`, `TA.k17Auto(k)`, `TA.k17`.


## Ohjaamokamera (korjaus 17.12.)
- Ylävaunun ohjaamonäkymä (C → "Ylävaunun ohjaamo") seuraa nyt KOUKKUA: pystykulma valitaan niin, että koukku pysyy ikkunan alaosan keskellä (kulma −1,2…+1,15 rad), vaakasuunta seuraa koukkua pehmeästi (±40° puomin suunnasta). Aiemmin kamera tähtäsi 75 % matkalle puomin kärjestä koukkuun ja alaraja oli −0,12 rad, jolloin matalalla koukulla näkyi vain taivas.
- Vapaa katselu: hiiren/sormen veto ohjaamonäkymässä, V tai tuplaklikkaus palauttaa koukun seurannan.
- Testi: test\cabcam_check.js (koukun ruutukoordinaatti TA.CAB.hookNdc ikkunan alueella, katselu + V-palautus, kuvakaappaukset test\shots\cab*.png).

## Kolonnin nostobugi + taakka ↔ puomi -törmäystarkistus (korjaus 17.12.)
- **Bugi**: tandemnostossa kolonni nostettiin liian lyhyellä puomilla (43 m / 65°): kärki oli vain vähän kolonnin yläpään yläpuolella, kolonni nojasi puomiin ja kuormitus oli 101 %.
- **Korjaus (src/69-kolonni.js)**: nostoakselit ovat kolonnin yläpään lähellä (a = L − 3 m), nostoliinat (ld.slg = 7,5 m) ulottuvat pään yli ja koko nosto suunnitellaan puomin KÄRJESTÄ: klSolve() valitsee lyhimmän teleskooppipituuden (ja tarvittaessa kiinteän **taittopuomin** 8 / 12 m, kolJibSet; puomi näkyy ja kapasiteetti pienenee 2,2 %/m), jolla (1) kärkikorkeus ≥ kolonni + liinat + koukkupylpyrä + 3,2 m köyttä ja (2) vapaa tila puomin ja roikkuvan kolonnin välillä on ≥ 2,3 m (todellinen puomin geometria: nivel, osien taipuma, kapeneva kapseli). Massa lasketaan kuormitustaulukosta kyseiselle kokoonpanolle: kuormitus 74–88 %, ei yli 92 % vaikka kärki ajautuu taipuman vuoksi ulospäin. Kolonnin koko 36–46 m, säde noin 15–17 m (kasvatetaan tarvittaessa).
- **Törmäystarkistus (src/62-boomcol.js, uusi; kaikki nosturit / keikat)**: taakka (suuntautunut laatikko tai oma muoto, esim. kallistuva kolonnikapseli) ↔ puomi (kapeneva kapseli nivelestä kärkeen + taittopuomi). Vapaa tila näkyy LICCONissa (”Vapaa tila puomiin”: vihreä ≥ 1 m, keltainen < 1 m, punainen < 0,3 m). Alle 0,3 m: ”⚠ Taakka osuu puomiin – STOP!”, liike joka pienentäisi väliä perutaan (pyörintä, puomin nosto, teleskooppi, vinssi), −25 p kerran törmäystä kohti; heilahdus puomiin torjutaan kontaktina. Ei koske LR-ristikkonostureita eikä kaatuvia (pivot) kuormia. Nostosuunnittelun (69-nostosuunnittelu.js) oma väli puomiin ≥ 1 m -tarkistus säilyy.
- **Testit**: test/boomcol_check.js (BMT.plan = kaikki kolonnikoot 36–46 m × 3 sädettä ohjelmallisesti: vapaa tila ≥ 2,3 m, kärki riittävä, kuormitus 70–92 %; BMT.lift = oikealla mallilla nosto pystyyn, vapaa tila ≥ 1 m, STOP kun vinssataan / nostetaan puomia liian lähelle; BMT.synth = laatikkotaakan etäisyys), kuvakaappaukset test/shots/bm*_pysty.png / _stop.png.

## Nostosuunnittelu osa (c): suunnitelman suoritus 3D:ssä + taitto ajettavaksi (17.12.)
- **Nappi**: Nostosuunnittelunäkymässä **🏗 Suorita valittu nosto 3D:ssä** / **🏗 Suorita koko työ 3D:ssä** (src/69-zsuoritus.js). Punaisella suunnitelmalla ei voi suorittaa (LICCON lukitsee), keltaisella saa yrittää omalla vastuulla. Peli käynnistyy ja keikka "Suunnitelman suoritus (LTM 1750)" muodostuu (aja työmaalle tai J = ⏭).
- **Valmiiksi pystytetty 1750**: ei kokoamisvaihetta (vastapaino 204 t), tukijalat T:llä. Kokoonpano suunnitelmasta: teleskooppi lukittu suunnitelman pituuteen, adapteri/V-jatke (suora) + ristikkopuomi mallissa (kolJibBuild ketjutettuna), koukkupylpyrän paino (HOOKT) ja köysikerroin.
- **LICCON = esitteen taulukot**: kantavuus luetaan samasta datasta kuin suunnittelussa (data/ltm1750_plan.json, seuraavan suuremman säteen rivi), todellisella (taipuma mukaan) säteellä. Taulukon säderajojen (alin/ylin arvollinen rivi) ulkopuolelle meneviä liikkeitä ei sallita ("LICCON: säde … rajalla – lukittu"). LICCONiin rivit: kokoonpano, taitto, taulukon säde, pylpyrä.
- **Taitto ajettavaksi**: teleskooppauksen ohjain (vasen ohjain ↑↓ / W,S) ajaa taittoa, teleskooppi on lukittu. **NZF** (TNZF/TYNZF): kärkikulma 0…taulukon suurin (10/20/38°), kantavuus = pienempi kahdesta vierekkäisestä kulmasarakkeesta (säderaja = sarakkeiden leikkaus). **N** (TN/TYVEN/TYV2EN/TYV23EN): puomi lukittu taulukon kulmaan (84/76/66°), kiikkuvan ristikkopuomin kulma ajetaan (säde ↑ = taitto alas). T/TY: ei taittoa (teleskooppi lukittu).
- **Tehtävät**: tuulimylly 55/80 m (tornin osat pinotaan toistensa päälle, naselli tornin päälle, napa omalle telineelle), kolonni + putkisillan palkki, reaktori + katalyyttisäiliö. Osat varastolla säteellä r, asennuskohta r:n päässä osan alareunan korkeudella z0 (perustus / asennusteline / toinen osa). Nosto järjestyksessä, asentajat kiinnittävät (H nopeuttaa), loppubonus 40 % suunnitelman pisteistä.
- **Rajaukset**: Y-haruspuomin (TY...) haruksia ei piirretä; tuuli ei vaikuta taulukkoon; vastapaino/tukijalat vain esitteen asetus (R2).
- **Testit**: test/plr_smoke.js (PLT.run(tehtävä, 'opt'|'one'|'nzf'|'luff'|'tele')): taulukko-LICCON = suunnittelun taulukko, nostot kokonaan läpi, taittoajo + säderajat. Varmuuskopio game3\_backup_src_1216.

## Nostosuunnittelu osa (c) jatko: roottorin lapa (vaakaan, traversi) + NZF-kantavuuden interpolointi (17.12.)
- **Roottorin lapa** (id 'f') tuulimylly-tehtäviin (55 m: 20 m lapa 5,5 t; 80 m: 28 m lapa 9 t; lyhennetty mallilapa): pitkä ja kapea osa nostetaan **vaakaan traversilla** (vaakapalkki + kaksi nostoliinaa + kannatinhihnat; traversi 4/5 m, sl 3,8/4,2 m, nostovälineet 1,2/1,6 t). Suunnittelun sivukuvassa lapa on poikittain (kuva päästä: kapea jänne w x paksuus h, traversi keltaisena), nostotaulukossa lukee pituus ja traversi. Pienimmän riittävän kokoonpanon optimit eivät muuttuneet (80 m TYV2EN N 24,5 m, 55 m TN N 21 m; lapa on kevyt, kuormitus 16 %).
- **3D**: lapa makaa maassa **säteen suuntaisena** (sisäpää 1/3 pituudesta kohti nosturia, kärki ulos; painopiste = nostokohta säteellä r) ja asennetaan **poikittain** (tangentiaalisesti) napa-asennuspukin (masto + satula) päälle osan alareunan korkeudelle z0. Lapa käännetään ilmassa **K/L**-näppäimillä (0,35 rad/s, sallittu suuntavirhe 0,2 rad ~ 11°, symmetria 180°); HUD näyttää suuntavirheen, ja taakka-puomi-tarkistus (BM) pysäyttää liikkeen jos säteen suuntainen lapa nousee puomin viereen (käännä ennen kuin nostat korkealle). Malli: juurilaippa, kapeneva siipi (punainen kärki), alustapuut, traversi. Tiedostot: src/69-zsuoritus.js (plrMkBlade, plrMkStub, uusi sijoittelu layout()), src/69-nostosuunnittelu.js (tehtävädata, piirto).
- **Sijoittelu**: varasto- ja asennuspaikat laitetaan edelleen säteelle r (ensin kiinteät suosikkikulmat); jos kaikki eivät mahdu, käytetään **tiivistä pakkausta** (suurimmat ensin, kulmat järjestyksessä) - 55 m:n myllyn 6 nostoa ei mahtunut vanhalla tavalla. Ei-pyöreän osan varausympyrä on nyt max(hz+1, hx-0,6) (ennen hx+1); lapa = säteen suuntainen kaista (pisteet 2 m välein).
- **NZF-taiton kantavuus interpoloidaan** kulmasarakkeiden välillä lineaarisesti (LICCON-rivi "Kantavuus: interpoloitu kulmien välillä"); sarakkeen kohdalla sama arvo kuin suunnittelussa, säderaja = sarakkeiden leikkaus (konservatiivinen).
- **Testit**: node test/plan_check.mjs (KAIKKI OK); test/plr_smoke.js PLT.run(tehtävä, 'blade' | 'bladeshot' | 'opt' | ...): lapa 55/80 m läpi luonnollisesti (K/L-käännös, suuntavirhe < 8°), koko työ 6 nostoa tuuli55 + tuuli80, kolonni + reaktori ennallaan; test/plan_smoke.js hyväksyy nyt kaikki kokeilunostot (6/6). Varmuuskopio game3\_backup_src_1316. Kuvakaappaukset test\shots\c4_t55.png, c4_t80.png (torni pystyssä), c5_blade55.png, c5_blade80.png (lapa traversilla koukussa).
- **Jäljellä**: kolonnin/reaktorin tandem-nosto apunosturilla suorituksessa, vastapaino/tukijalat (R2), Y-harusten geometria + nostokorkeuskäyrät, tuuli (R4), pistetaulu + uudet tehtävät (savupiippu, siltapalkit, tornikattila), taittopuomin vapaan tilan hienosäätö, 3 lapaa + roottorin kokonaisnosto.

## Nostosuunnittelu osa (c) jatko 2: kolonnin/reaktorin TANDEMNOSTO suorituksessa (17.12.)
- **Mitä**: suorituksessa (`69-zsuoritus.js`) tehtävien `kolonni` (lift a) ja `reaktori` (lift a) ensimmäinen nosto on nyt **tandemnosto** (PLN_TASKS-lifteissä lippu `tandem:true`; suunnittelunäkymän arviointi on ennallaan: pystynosto yhdellä nosturilla ja sama kantavuus-/väli-/korkeustarkistus). Osa **makaa maassa telineillä** (kolonni 38 m / reaktori 30 m, nostoakselit L − 3 m, nostoliinat siten että koukku on osan yläreunan yläpuolella `sl` m kuten suunnittelussa), LTM 1750 nostaa nostoakseleista ja **automaattinen apunosturi** (LTM 1095/1160, valitaan kantavuustaulukosta: kuormitus ≤ 80 %, tarvittaessa pääkoukun osuutta SH kasvatetaan) pitää alapäätä. Kun vinssi vetää, nostoakseli nousee ja osa **kääntyy pystyyn** (sin ψ = h/(a−R)); kuorman jako pysyy SH:ssa kunnes ψ > 75°, jolloin apunosturi laskee ja 1750 ottaa 100 %. Pystyssä asentajat irrottavat apuköyden (7 s, H nopeuttaa, +60 / +80 p), sen jälkeen osa viedään merkittyyn kohtaan (+60) kuten muutkin nostot; tandem-osa ei ole tornin 'pinottava' eikä siihen tarvita K/L-käännöstä (pyöreä).
- **Uudelleenkäyttö**: 69-kolonni.js:n apurit `klPsi/klShare/klMakeColumn/klMakeCradles/klBuildHelper/kolHelper/klShape` (kolonnikeikan oma `JOB.kol` ei muutu). Tandem-osan tila on `it.K` (suorituksen nosto-olio): `sub` = 'tilt' → 'unhook' (JOB.phase 'unhook') → 'carry'. `plrSlotFor` antaa paikan vasta 'carry'-vaiheessa; `plrRelease` kertoo odotuksesta/nostoakseleista; BM-törmäystarkistus käyttää kallistuvaa kapselia (`l.bmShape`).
- **Sijoittelu**: tandem-osa makaa **tangentin suuntaisella kaistalla** (nostoakseli säteellä r, jalka +t-päässä, pää 3 m −t-päässä, molemmat tangenttisuunnat kokeillaan) + apunosturin alue kaistan ulkopuolella (tarkistetaan rakennuksista/vedestä/ajoneuvoalueesta/tukijaloista/toisista osista); jos kaista ei mahdu työmaalle, kokeillaan jopa 8 muuta työmaata (`setupSuoritus` → `setupSuoritus1`).
- **UI/ääni**: HUD-rivi (tandemnosto: kallistus ψ, 1750:n massa ja %, apunosturin massa ja %), merkinantajan radio (`plrRadio`, 67-radio.js), tehtäväkuvaus kertoo tandemnoston, `TA.plr.info().tdm` testeille.
- **Testit**: test/plr_smoke.js `PLT.run('kolonni'|'reaktori','opt')` ajaa tandem-vaiheet (vinssi ylös → ψ 15…75° checkpointit, apunosturin kärki seuraa koukkua (virhe < 1 m), irrotus, paikalleen) ja `'tdmshot0'|'tdmshot50'` ottaa kuvakaappaukset (test/shots/d2_kol_lying.png, d2_kol_tilt50.png, d2_rea_tilt50.png). Varmuuskopio game3\_backup_src_1415.
- **Jäljellä**: tuulimyllyn 3 lapaa + roottorin kokonaisnosto, vastapaino/tukijalat (R2), Y-harusten geometria + nostokorkeuskäyrät, tuuli (R4), pistetaulu + uudet tehtävät (savupiippu, siltapalkit, tornikattila), taittopuomin tarkempi vapaa tila (BM), lavan ohjausköysi/merkinantaja, kasauksesta video.

## Nostosuunnittelu osa (c) jatko 3: ROOTTORIN KOKONAISNOSTO (Y-roottori) – uusi tehtävä "Pieni tuulimylly 40 m" (17.12.)
- **Mitä**: uusi tehtävä `tuuli40` (PLN_TASKS, taso keskitaso): *Pienen tuulimyllyn kasaus, napakorkeus 40 m (0,6 MW) – roottori kokonaisena*. Tornin alaosa on jo paikallaan; nostot: tornin keskiosa (15 t), yläosa (10 t), naselli (28 t) ja **roottori kokonaisena** (napa + 3 lapaa koottuna maassa, 13,7 t; lapa 12 m). Roottori on **Y-asennossa**: yksi lapa pystyyn, kaksi alaviistoon (210° / 330°), joten osa on 18,6 m korkea (1,5 × lapa + 0,6 m) ja 20,8 m leveä (2 × lapa × cos 30°). Se nostetaan pystyasennossa **pystylavan kärjen ripustuskiinnikkeestä** (nostolenkit kiinnikkeen päällä, nostoväline 1,0 t, sl 4 m); taso on poikittain puomiin nähden (kuva päästä, tason normaali = säteen suunta).
- **Suunnittelunäkymä**: tehtävälista + kuvaus, nostotaulukon rivillä "Y-roottori, lapa 12 m, leveys 20,8 m", sivukuvassa osa on kapea pystylaatikko (w 3,2 m radiaalisesti) ja oikeassa yläkulmassa pieni **"roottori edestä (Y)" -kuva** (leveys/korkeus). Arviointi on sama kuin muillakin osilla (kantavuus, väli puomiin, koukkukorkeus, köysi); pienin riittävä (ja vihreä) kokoonpano on **TNZF 49,1 + 2,7 m + NZF 9,5 m, kärkikulma 10°, pylpyrä 42 t, 3 köyttä** (koko 54,8): T 52 m ei yllä roottorin kärkeen (koukkukorkeus punainen). **55 m:n ja 80 m:n myllyn roottoria ei voi nostaa kokonaisena millään taulukon kokoonpanolla** (testattu plan_check:ssä: kärkikorkeus + kantavuus + väli puomiin) – siksi kokonaisnosto on vain 40 m:n myllyssä; 55/80 m:n tehtävissä lapa nostetaan edelleen yksi lapa kerrallaan vaakaan (ks. jatko).
- **3D-suoritus** (`69-zsuoritus.js`): `plrMkRotor` (napa + spinner + 3 kapenevaa lapaa punaisella kärjellä, ripustuskiinnike + lenkit, klapit alalapojen kärkien alla), `plrMkRotorCradle` (maatelineen puupalkki), `plrMkStub`-haara 'rotor' (masto + poikkipalkki + vinotuet + keltaiset satulat; telineen yläreuna = osan alareuna z0, teline käännetty kohdeyaw:iin). Roottori seisoo varastolla pystyssä; **sijoittelu** = tangentin suuntainen kaista (`spot()`-kaistatila `tan:true`, uusi lippu `nh` = ei apunosturin aluetta) sekä varastossa että asennuskohdassa (±hx, tarkistetaan ajoneuvoalue, rakennukset, vesi, toiset osat). Suunta: `yawP` ja `yawT` = tangentti kyseisellä atsimuutilla (+90°); koska Y on peilisymmetrinen, symmetria = 180°. Pelaaja kääntää osan ilmassa **K/L** (sallittu suuntavirhe 11°, HUD: "Roottori: käännä K/L niin että lavat aukeavat sivuille (suuntavirhe x°) · leveys · korkeus"); taakka–puomi-tarkistus (BM) pitää laatikkomuotoa, joten leveä osa ei pääse puomin viereen ennen kääntöä. Seuraavan noston viesti kertoo roottorin kääntämisestä.
- **Tiedostot**: src/69-nostosuunnittelu.js (tehtävädata, taulukkorivi, kanvaksen Y-inset), src/69-zsuoritus.js (rotor-haarat), test/plan_check.mjs (tuuli40: mitat, T 52 m punainen, optimi TNZF vihreä, 55/80 m kokonaisnosto ei onnistu), test/plan_smoke.js (5 tehtävää), test/plr_smoke.js (uudet tilat: PLT.run('tuuli40','layout'|'blade'|'rotshot'|'rotend'|'opt'): sijoittelun tarkistus ilman nostoja, roottorin yksittäisnosto, kuvakaappaukset). Varmuuskopio game3\_backup_src_1515.
- **Kokeiltu ja hylätty (kolme lapaa 55/80 m:n myllyihin)**: 3 lapaa omina nostoinaan toimii suunnittelunäkymässä (arviointi ennallaan), mutta 3D-suorituksessa kaikki varastot ja asennuskohdat ovat samalla säteellä r kulma-alueella (−178…−5° ja 8…75°): 8 osaa + 3 pitkää lapaa kaistoineen ei mahdu (sijoittelu epäonnistuu kaikilla työmailla), eikä kolme 20–28 m:n lapaa mahdu myöskään vierekkäisille asennustelineille tangentin suunnassa (lavat menisivät päällekkäin). Ratkaisuvaihtoehdot: lapojen pinoaminen varastotelineeseen (3 tasoa, ylin ensin) ja asennus eri korkeuksille / yhteinen napa-teline, tai varaston/asennuskohdan säde saa poiketa r:stä (kantavuus pienemmällä säteellä ≥).
- **Jäljellä**: ks. JONO_TILA.md Tekemättä-kohta 1 (3 lapaa, vastapaino/tukijalat R2, Y-harukset, tuuli R4, pistetaulu, a' apunosturin valinta/tandem muille osille, hienosäätö).

## Nostosuunnittelu osa (c) jatko 4: TORNIN OSIEN TANDEMNOSTO 80 m:n myllyssä (17.12.)
- **Mitä**: tandemnosto (jatko 2: kolonni + reaktori) laajennettu tuulimyllyn **tornin alaosaan (52 t, 26 m) ja keskiosaan (40 t, 26 m)** tehtävässä `tuuli80` (PLN_TASKS-lifteissä `tandem:true`; suunnitteluarviointi ennallaan = pystynosto yhdellä nosturilla). Suorituksessa 3D:ssä tornin osa **makaa maassa telineillä**, LTM 1750 nostaa nostoakseleista (a = L − 3 m) ja automaattinen apunosturi (LTM 1095 / 1160, valitaan apunosturitaulukosta) pitää alapäätä, kunnes osa on pystyssä (ψ ≈ 86°); asentajat irrottavat apuköyden (+60/+80 p), sitten normaali vienti asennuskohtaan (alaosa → asennustelineelle, keskiosa → alaosan päälle). Testissä (Raahe): alaosa 1750 max 68 % / apunosturi LTM 1160 max 34 %, keskiosa 54 % / 27 %, väli puomiin ≥ 15 m, kärkiseuranta 0,35 m, molemmat osat paikalleen luonnollisesti.
- **Malli**: `plrMkTowerLying` (69-zsuoritus.js): valkoinen kapeneva putki (jalka R, pää 0,84 R), punainen vyö jalan päässä, laipparenkaat, luukku, kääntötapit + nostokorvakkeet x = a (kiinnikkeet kapenevan rungon pinnasta korvakkeisiin), apuköyden korvakkeet jalan päässä, kyltti "T-xx · m t". Kuljetustelineet kuten kolonnilla (`klMakeCradles`).
- **Säteen suuntainen tandem-kaista** (uusi `rad`-tila `spot()`:ssa; kolonni/reaktori käyttävät edelleen tangentin suuntaista kaistaa): tornin osa makaa SÄTEEN suuntaisena (nostoakseli säteellä r, pää 3 m sisäänpäin, jalka ulospäin r + a), jolloin se vie kehältä vain n. 5–7 m eikä 20–40 m kuten tangentin suuntainen kaista; apunosturi seisoo kaistan sivulla (kumpikin puoli kokeillaan, `sp.hs`), kaista + apunosturin alue tarkistetaan (ajoneuvoalue, rakennukset, vesi, tukijalat, toiset osat). Tangentin suuntainen kaista ei mahtunut millekään työmaalle (6 osaa + kohdepaikat samalla säteellä), radiaalinen mahtuu 80 m:n myllyn (r 20 m) kaikille testatuille työmaille.
- **Pinoaminen**: tandemosan paikalleen asettamisen jälkeen (`plrTdmFix`) kuorman laatikon korkeus vaihdetaan nostoakselin korkeudesta (a) koko pituuteen (L), jotta seuraava pinottava osa (keskiosa alaosan päälle, yläosa keskiosan päälle) lepää oikealla korkeudella; kuljetuksen aikana laatikko ulottuu vain nostoakseliin (pään 3 m ylitys on pelkkää mallia).
- **Varajärjestelmä**: jos mikään 8:sta kokeillusta työmaasta ei mahdu tandemkaistalle, `setupSuoritus` kokeilee uudelleen ilman tornin tandemia (pystynostot kuten ennen; `PLR.tdmFall`, viesti "tandemnoston pitkä kaista ei mahtunut…"). **55 m:n myllyssä (r 16 m) tandemia ei oteta käyttöön**: 16 m:n säteellä kehällä ei ole tilaa (kulma-alue −178…−5° / 8…75°, osat valmiiksi ahtaasti pakattu, minD 4,7 m) – tehtäväkuvaus kertoo tämän.
- **Tiedostot**: src/69-zsuoritus.js (plrMkTowerLying, plrTdmFix, plrTdmMl/Create/Upd rad/tower-haarat, spot() rad, setupSuoritus varajärjestelmä, plrArrive-viesti), src/69-nostosuunnittelu.js (tandem-liput + tehtäväkuvaukset), test/plr_smoke.js (layout-tulosteeseen tdm/tdmFall). Varmuuskopio game3\_backup_src_1615.
- **Ei vielä tehty**: tandem 55 m:n myllyn osille (vaatii tiiviimmän sijoittelun tai suuremman säteen), tandem tornin yläosalle / katalyyttisäiliölle, apunosturin valinta pelaajalle, kolme lapaa 55/80 m:n myllyihin (ks. JONO_TILA).


## Nostosuunnittelu: "Suorita nosto 3D:ssä" = automaattinen esimerkkisimulaatio (17.12. ~18:40)
Suunnittelunäkymän napit: **🏗 Suorita valittu nosto 3D:ssä** ja **🏗 Suorita koko työ 3D:ssä** käynnistävät nyt AUTOMAATTISEN simulaation: selain ajaa noston itse suunnitellulla kokoonpanolla (siirto työmaalle, tukijalat, koukku kuorman päälle, kiinnitys, hidas nosto irti, kääntö ja puomin säätö kohteeseen, lasku, irrotus, asentajat kiinnittävät; tandemnostossa kallistus + apuköyden irrotus). Pelaajan oma ajo on erillisissä napeissa **🕹 Aja itse: valittu nosto / koko työ** (ennen tehty tapa).
- Toteutus: src/69-zsimu.js (SIMA). Autopilotti kirjoittaa samoihin ohjainakseleihin kuin pelaaja (craneInput() palauttaa SIMA.inp), joten LICCON, taulukkorajat, BM-törmäystarkistus ja pehmeä käynnistys/pysäytys pätevät. Liikkeet: kiihtyvyysrajoitettu (m/s², pienempi pitkällä köydellä) -> taakka ei heilu; kääntö + säde samanaikaisesti, vinssi omalla nopeusprofiilillaan; pehmeä lasku (nopeus laskee korkeuden mukana). Ei-pyöreän osan suunta pidetään puomiin nähden samana (K/L), roottorin/lavan käännös heti irti maasta. Reitti kuljetukseen: napakoordinaattiruudukon leveyshaku (supportAt = telineet ja muut osat) kiertää esteet, koska kärjen korkeus rajoittaa kuljetuskorkeutta.
- Ohjaimet (ruudun yläreuna): ⏸ tauko/▶ jatka, ×1/×2/×4 nopeus, ⏭ ohita vaihe (koukku/kuorma suoraan kohdalle; asentajien vaiheet nopeutetaan), 🎥 elokuvakamera (seuraa kuormaa, vaihtaa kuvakulmaa vaiheen mukaan) / oma kamera, ⏹ Lopeta · aja itse (autopilotti irti, ohjaus pelaajalle), 📐 Suunnitteluun. Paneeli näyttää nosto n/N, vaiheen, kuormituksen, säteen, puomikulman, käännön (0–359°), kuorman ja välin puomiin.
- Keltaisella/rajalla olevalla suunnitelmalla simulaatio pysähtyy kohtaan jossa raja ylittyy (ylikuorma ≥ 100 %, taakka osuu puomiin, säde taulukon rajan ulkopuolella, vaihe ei etene) ja kertoo syyn; punaisella ei voi suorittaa.
- Pisteitä, mitaleita eikä pistetaulua ei lasketa esimerkkisuorituksesta (pisteet palautetaan lopussa).
- Testit: test/plr_smoke.js:n rinnalla autopilottia ajetaan TA.plr.from(all,true) + TA.sim(); TA.sima = tila (st, log, halt, fin).
- Rajaukset: varajärjestelmä – jos taakan ja puomin väli jää kuljetuksessa liian pieneksi tai osa ei asetu toleranssiin, taakka siirretään kerralla kohteen yläpuolelle / paikalleen (simaPlace). Apunosturin valinta/tandem-ohjaus ei ole pelaajan käsissä. Edelleen auki: yksityiskohtaisempi elokuvakamera (lähikuvat koukusta), nopeusasetus 'Ohita vaihe' vain koukku-/kuljetusvaiheisiin.

## Nostosuunnittelu: automaattisen simulaation jatko (17.12. ~21:15)
Kohta 0 jatko (apuagentti, varmuuskopio `_backup_src_2035`). Muutokset: `src/69-zsimu.js`, `60-crane.js`, `69-zsuoritus.js`, `69-nostosuunnittelu.js`.
- **(a) Tuuli80 koko työ (6 nostoa) ajettu loppuun** automaattisimulaatiolla (alaosa + keskiosa tandem, naselli ~99 %, napa, lapa; ~1700 s simulaatioaikaa). Pysähdyksen syy oli BM-ajastin: lasku kohteeseen kasvattaa väliä puomiin, joten etenevä lasku ei enää kerrytä "taakka osuu puomiin" -ajastinta. Lisäksi: ylikuorma (>= 100 %) pysäyttää vasta kun se kestää yli 2,5 s (taulukon ylimmällä rajalla 99 %:n heiluntapiikit eivät pysäytä); kuljetuksen **etenemisvahti** (jos matka kohteeseen ei lyhene 25 s:ssa, taakka siirretään kohteen päälle kuten BM-varajärjestelmässä); reitinsuunnittelu pysyy 1,8 m:n marginaalissa taulukon säderajoista (LICCON lukitsee liikkeen rajalla -> kolonni jäi muuten hitaaksi/jumiin).
- **(e) Keltaisen suunnitelman pysähdysselitys viittaa suoraan suunnittelun tarkistusriviin**: pysähdysviesti + paneeli näyttää "Suunnittelun tarkistusrivi: nosto X, sarake Kuorma/Väli puomiin/Kärki–tarve/Köysi – arvot (väri) – korjausohje" sekä 3D:n lukemat (kuormitus, väli). Nappi "📐 Suunnitteluun (näytä tarkistusrivi)" avaa suunnittelun, valitsee pysähtyneen noston ja korostaa kyseisen taulukkosolun punaisella reunalla; tandemin kallistus pysähtyy heti jos koukun korkeus ei riitä pystyyn nostoon (köysi loppu).
- **(c) 'Ohita vaihe' tandem-kallistuksessa**: 1. painallus = vinssi täysillä, seuraavat = osa nostetaan kerralla n. 80 % jäljellä olevasta nostosta (kallistus ja apunosturin seuranta jatkuvat luonnollisesti loppuun, asentajat irrottavat apuköyden nopeutettuna).
- **(d) LICCON-paneeliin oma "Kääntö"-rivi** (0–359°, 0° = puomi kuljetusasennossa, `licSlew()`); sama arvo simulaatiopaneelissa.
- **(f) Reitinsuunnittelu myös tyhjälle koukulle**: seuraavalle kuormalle ajettaessa tyhjä koukku kiertää tornit, telineet ja jo asennetut osat samalla napakoordinaattihaulla (korkeus = koukun matkakorkeus - 1 m); etenemisvahti: ei etene 20 s -> suora reitti -> koukku kuorman päälle kerralla.
- **(b) Elokuvakamera**: lähikuvat koukun laskeutumisesta, kiinnityksestä ja irrotuksesta; kameran törmäysvälttö (ei rakennuksen sisään / taakse: kokeillaan muita kuvakulmia, pienempi etäisyys, tarvittaessa korkeammalle); **⏺ Tallenna video** -nappi tallentaa kameran kuvan WebM-videoksi (MediaRecorder; tallennus loppuu napista, simulaation päättyessä tai lopetettaessa ja tiedosto latautuu `nosto-simulaatio.webm`).
- Testit: `test/_sima_full.expr.txt` (koko työ, per-nosto aikajana), `_sima_diag*.expr.txt`, `_cfg_k7/k8/k9.json` (kolonni/reaktori/tuuli toistoajot). Huom: kolonnin automaattiajo voi pysähtyä jos suunnitelman puomi ei yllä pystyyn nostoon (tip < tarve) – nyt selkeä selitys.

## Nostosuunnittelu: automaattisen simulaation jatko 2 (17.12. ~23:00)
Apuagentti, varmuuskopio `_backup_src_2215`. Muutokset: `src/69-nostosuunnittelu.js`, `69-zsimu.js`, `85-cabcam.js`, `test/plan_check.mjs`.
- **(a) Tandem-osien suunnittelutarkistus realistiseksi**: tandem-osalla (kolonni, reaktori, tornin alaosa/keskiosa) tarkistusrivin "Kärki / tarve" käyttää nyt suuruudeltaan isompaa kahdesta tarpeesta: pystynosto (z0 + osa + liinat + pylpyrä + 1,5 m) ja tandem-kallistus (telineen korkeus 0,9 m + osan pituus + liinat + pylpyrä + 1,5 m + puomin taipuma 0,8 % pituudesta). Jos kärki ei yllä, rivi on keltainen/punainen ja viesti kertoo "Tandem-kallistus". Ei-tandem-osat ennallaan; optimit/vihreät ratkaisut eivät muutu (plan_check: kaikki optimit samat kuin ennen). Simulaatio tarkistaa kärjen korkeuden jo ennen kallistuksen alkua (`simaTiltNeed`) ja pysähtyy selkeään selitykseen (viittaa tarkistusriviin) eikä jää jumiin kallistukseen.
- **Havainto (testiympäristö)**: kolonnin automaattiajon aiempi satunnainen pysähdys kallistuksessa (kärki ~31 m vs. suunnitelman 50 m) johtui testiajurista: `TA.sim()` ajettiin ennen kuin ensimmäinen piirtokuva oli vaihtanut nosturimallin 1750:ksi (väärä malli, 4 teleskooppiosaa 6:n sijaan). Testit odottavat nyt `model.userData.crk==='ltm1750'`; oikeassa pelissä piirtosilmukka vaihtaa mallin ensimmäisessä kuvassa.
- **(b) Kuljetuksen reitti**: säderajamarginaali 1,8 → 2,5 m (`SIMA_RM`) ja radiaalinen kuljetus (`simaRadial`): jos säde muuttuu ja välillä ei ole esteitä, ensin säde (säteen marginaalin sisällä), sitten kääntö kaarena 20° välein.
- **(c) Kamera**: näköyhteys kamerasta kohteeseen tarkistetaan koko janalta (12 näytettä, ei vain keskipisteestä), kokeillaan useampia kulmia, ja jos kaikki ovat tukossa valitaan vähiten tukittu ja kamera nostetaan rakennusten yläpuolelle.
- **(d) Ohjaamonäkymän LICCON**: pieneen lisänäyttöön (TELE-rivi) lisätty KÄÄNTÖ 0–359°.
- Ei tehty: videotallennus oikealla GPU:lla/ääniraidalla, kamerapolun tallennus.

## Nostosuunnittelu: automaattisen simulaation jatko 3 (17.12. ~23:50)
Apuagentti, varmuuskopio `_backup_src_2315` (vanha 16.12.-kansio nimettiin `_backup_src_2315_vanha_1612`). Muutokset: `src/60-crane.js`, `69-zsuoritus.js`, `69-zsimu.js`, `69-nostosuunnittelu.js`, `90-frame.js`, `test/plr_smoke.js`, `test/cabcam_check.js`, `test/cam_vis_check.js` (uusi).
- **(b) Pylpyrän korkeus yhtenäiseksi**: `BLOCK` (60-crane.js) on nyt `let`; suunnitelman suorituksessa (`plrOn`) se asetetaan suunnittelun pylpyrän korkeuteen `PLN_HBH[pylpyrän kapasiteetti]` (14 t 1,2 m … 269 t 4,2 m) ja palautetaan `plrEnd`:ssä. Koukun malli skaalataan pylpyrän mukaan (1,05 m:n perusmalli × BLOCK/1,05). Ennen 3D:ssä oli aina 1,05 m, joten suunnittelu oli pylpyrästä riippuen jopa ~1,4 m varovaisempi kuin suoritus; nyt suunnittelun ja 3D:n köysi-/kärkikorkeudet ovat samat (simulaation `simaTiltNeed`, reitin korkeudet ja törmäystarkistus käyttävät `BLOCK`:ia automaattisesti). `TA.BLOCK` näkyy testeille.
- **(a) Apunosturi suunnitteluun (tieto)**: tandem-nostoissa (kolonni, reaktori, tornin alaosa/keskiosa) suunnittelunäkymän huomautuskenttä näyttää `plnAuxInfo`:n: kumpi apunosturi (LTM 1095 "Syömähammas" / LTM 1160) riittää 60/40-jaolla (kuormitus ~% apunosturitaulukosta, jos ei riitä: paljonko 1750 joutuisi kantamaan), tandemin vaikeus (helppo / keskiraskas / vaativa) ja kallistuksen korkeusvara. Laskenta on sama kuin 3D:ssä (`plrTdmHelper`, uusi `list`-parametri). Ei vaikuta pisteisiin eikä väreihin (optimit ennallaan). Apunosturin valinta/sijainti pelaajan päätettäväksi on yhä tekemättä.
- **(c) Kameran näköyhteys korkeuden kanssa**: `simaBldH` lukee rakennuksen korkeuden (`MAP.battr[i][0]`) ja `simaCamBlock(x,z,fx,fz,cy,fy)` tarkistaa onko rakennuksen katto janan (kamera → kohde) yläpuolella: matala rakennus ei enää estä kuvaa, korkea estää. Jos kaikki kuvakulmat ovat tukossa, kamera nostetaan katon yläpuolelle ja sitten 6 m kerrallaan kunnes näköyhteys on vapaa. Testi: `test/cam_vis_check.js` (`CVT.run()`).
- **(e) Testit yhtenäisiksi**: `PLT.auto(tehtävä,{all,ms,cfg,sel})` (plr_smoke.js) odottaa mallin vaihtumista 1750:ksi (`crk`) ennen `TA.sim`-ajoa; `cabcam_check`:in kuvakaappaus ohitetaan jos ajuri ei ole `cdp2.mjs` (`shotBinding`).
- Ei tehty (jatko): radiaalinen kuljetus esteiden kierron reitille (napakoordinaattireitti ennallaan), videotallennus oikealla GPU:lla/ääniraidalla, kamerapolun tallennus uudelleentoistoa varten, apunosturin valinta/sijainti pelaajalle.
