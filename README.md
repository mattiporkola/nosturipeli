# Nosturisimulaattori

Selaimessa toimiva 3D-nosturipeli: Liebherrin ajoneuvonosturit oikeilla teollisuusalueilla.

**Pelaa:** https://mattiporkola.github.io/nosturipeli/

Peli on `index.html` ja kaksi erillistÃ¤ karttatiedostoa (`data/raahe.json`, `data/porvoo.json`). Vain three.js ladataan
CDN:stÃ¤, joten kÃ¤ynnistys vaatii nettiyhteyden. Toimii tietokoneella ja puhelimessa (kosketusohjaimet).

## Valikko

1. **Kaupunki ja alue**
   - **Raahe â€“ Lapaluodon satama- ja teollisuusalue**: Lapaluodon satama, Raahen terÃ¤stehdas, Pikiruukin- ja Thompsoninlaiturit,
     Lapaluoto, PitkÃ¤kari ja saaristo.
   - **Porvoo â€“ Kullooâ€“Ã–lsten ja Kilpilahden jalostamoalue**: Kilpilahden (SkÃ¶ldvik) jalostamo, sÃ¤iliÃ¶alue (n. 190 sÃ¤iliÃ¶tÃ¤),
     Ã¶ljysatama, petrokemian tehtaat ja muovitehtaat, voimalaitos sekÃ¤ Kullooâ€“Ã–lsten. Alueen oma keikka: lÃ¤mmÃ¶nvaihdinnipun veto jalostamolla.
   Alueen vaihto lataa sivun uudelleen ja hakee valitun alueen karttatiedoston.
2. **Nosturi**: LTM 1060-3.1, LTM 1095-5.1 â€SyÃ¶mÃ¤hammasâ€ ja uutena **LTM 1750-9.1**.
3. Vuorokaudenaika, sÃ¤Ã¤ (myÃ¶s tuuli: korkeat kuormat heiluvat), muu liikenne, grafiikka ja huoltoviat (letkurikko, AdBlue/ureasuutin,
   huoltoauto, kaivinkone ja maanvaihto) kuten Tupos tutuksi vol 2:ssa.
4. Ulkoasu ja Ã¤Ã¤ni.

## Ohjaus (kuten oikeissa Liebherrin ohjaimissa)

- Ajo: nuolet tai WASD, vÃ¤lilyÃ¶nti jarru, Shift kaikkipyÃ¶rÃ¤ohjaus.
- **T** tukijalat (ja vastapainot). **Vasen ohjain = WASD**: A/D kÃ¤Ã¤ntÃ¶, W teleskooppi ulos, S sisÃ¤Ã¤n.
- **Oikea ohjain = nuolet**: â†“ vinssi ylÃ¶s (nosto), â†‘ vinssi alas (lasku), â† puomi ylÃ¶s, â†’ puomi alas.
- G koukku kiinni/irti, K/L kuorman kÃ¤Ã¤ntÃ¶, H nopeuta, N merkinantaja, J â­ suoraan keikalle, O kieltÃ¤ydy keikasta,
  C kamera, M kartta, +/âˆ’ zoom. KosketusnÃ¤ytÃ¶llÃ¤ kaksi virtuaalista ohjainta.
- LICCON-nÃ¤yttÃ¶: sÃ¤de (nimellinen ja todellinen), taipuma, kuorma, sallittu kuorma, kÃ¤yttÃ¶aste. Ylikuorma 100 %:ssa,
  nosturi kaatuu yli 115 %:ssa.

## LTM 1750-9.1 ja kokoaminen apunosturilla

LTM 1750 (max 750 t, 52 m teleskooppipuomi, 9 akselia, vastapaino max 204 t) ajetaan tyÃ¶maalle kuljetuskunnossa ilman
tukijalkapalkkeja, pohjalaattaa, powerpackia ja vastapainoja. **Kokoamiskeikka alkaa kokoamisella** (1750:llÃ¤ on kolme keikkatyyppiÃ¤: kokoaminen + raskas nosto, kolonnin tandemnosto ja muuntajan vaihto):

1. 1750 rullaa merkitylle pystytyspaikalle. Sen vieressÃ¤ odottaa valmiiksi tuettu **apunosturi** (LTM 1095-5.1 â€SyÃ¶mÃ¤hammasâ€
   tai LTM 1160-5.1 â€“ ei koskaan LTM 1060), ja pelaaja siirtyy apunosturin ohjaamoon. Apunosturi seisoo valitulle nosturille sopivalla paikalla: powerpackin (23,6 t) nosto on noin 85-90 % kuormitus (1095: ~12,7 m sÃ¤de, 1160: ~20,5 m).
2. Rekat tuovat osat yksi kerrallaan asennusjÃ¤rjestyksessÃ¤, ja ne nostetaan merkittyihin kohtiin:
   Osapainot ovat Liebherrin LTM 1750-9.1 -esitteen (s. 10) mukaiset:
   - neljÃ¤ **tukijalkapalkkia** (Klappholme, tÃ¤htimÃ¤inen VarioBase-tuenta), kukin nostetaan erikseen alavaunun kylkeen ja kÃ¤Ã¤nnetÃ¤Ã¤n (K/L) n. 45Â° ulospÃ¤in (kapeneva kotelopalkki, teleskooppiosa, kÃ¤rjessÃ¤ pystysylinteri ja pyÃ¶reÃ¤ tukilevy):
     etummaiset 2 Ã— 4,9 t ja takimmaiset 2 Ã— 4,6 t;
   - vastapainon **pohjalaatta** (Aufnahmeplatte, 11 t) ylÃ¤vaunun perÃ¤Ã¤n;
   - **powerpack** (vastapainorunko vinsseineen ja moottoreineen, 23,6 t) pohjalaatalle â€“ raskain nosto;
   - **koukkupylpyrÃ¤** 269 t (5,35 t, maahan 1750:n eteen kÃ¶ysitystÃ¤ varten);
   - **vastapainolevyt** 8 Ã— 10 t pinotaan powerpackin runkoon (kaksi pinoa).
3. Jokaisen osan jÃ¤lkeen kaksi asentajaa kÃ¤velee osalle ja tapittaa, kytkee tai lukitsee sen (H nopeuttaa). VÃ¤Ã¤rÃ¤Ã¤ osaa ei voi
   nostaa â€“ merkinantaja kertoo seuraavan vaiheen.
   **Ohitusnappi (B tai painike â€â­ Ohita osa (B)â€):** yksi painallus = seuraava osa lentÃ¤Ã¤ itsestÃ¤Ã¤n rekalta paikalleen (lyhyt animaatio,
   asentajat kuittaavat sen valmiiksi) â€“ voi painaa useasti, yksi osa per painallus. Rekka saapuu tarvittaessa heti. Kun kaikki osat ovat
   paikallaan, keikka jatkuu normaalisti apunosturin lÃ¤htÃ¶Ã¶n ja varsinaiseen nostoon. Ohitetuista osista ei saa osapisteitÃ¤ (+30), ja
   kokoamisbonus ja keikan loppupisteet pienenevÃ¤t (jokainen ohitettu osa âˆ’(50 % / osien mÃ¤Ã¤rÃ¤), enintÃ¤Ã¤n âˆ’50 %); HUD nÃ¤yttÃ¤Ã¤ ohitetut osat.
4. Kun kaikki on paikallaan, apunosturi pakkaa ja ajaa pois, ja pelaaja on taas 1750:n ohjaamossa: T laskee tukijalat: palkit kÃ¤Ã¤ntyvÃ¤t
   alavaunun kyljistÃ¤ vinoon ulos tÃ¤hdeksi (max 12 Ã— 12 m) ja pystysylinterit painavat pyÃ¶reÃ¤t tukilevyt maahan
   (vastapainot ovat jo ylÃ¤vaunussa).
5. Erikoiskuljetus tuo keikan pÃ¤Ã¤kuorman (esim. Kilpilahdessa reaktori 95 t, lÃ¤mmÃ¶nvaihdin tai kolonnin alaosa;
   Raahessa 110 kV muuntaja, valssituoli tai kaasunpuhdistimen osa), joka nostetaan 1750:llÃ¤ perustukselle.

Pelin kuormitustaulukko 1750:lle: noin 215 t / 12 m tÃ¤ydellÃ¤ vastapainolla, skaalattuna asennetun vastapainon mukaan
(pohjalaatta + powerpack + levyt, yhteensÃ¤ noin 115 t). Taulukko on yksinkertaistettu pelimalli, ei valmistajan virallinen taulukko.

## Kolonnin tandemnosto (LTM 1750 + apunosturi)

LTM 1750:n toinen keikkatyyppi (arvotaan kokoamiskeikan ja muuntajan vaihdon kanssa, kukin 1/3, molemmilla alueilla; Porvoossa jalostamon/teollisuusalueen tyÃ¶maille, Raahessa
terÃ¤stehtaan ja sataman teollisuusalueille). TÃ¤ssÃ¤ keikassa 1750 on **valmiiksi koottu** (kaikki tukijalkapalkit, powerpack ja tÃ¤ysi 204 t vastapaino
ovat paikallaan), joten ei kokoamisosuutta. Vain LTM 1750 on pelaajan nosturi; apunosturi (LTM 1160-5.1 tai 1095-5.1 â€SyÃ¶mÃ¤hammasâ€, valitaan
kuormitustaulukosta sen mukaan, kumpi kantaa alapÃ¤Ã¤n osuuden) on **automaatti**, joka seuraa pelaajan nostoa.

1. PitkÃ¤ pystykolonni (36â€“46 m, halkaisija 2,7â€“3,6 m, **45â€“70 t**, kuormitustaulukosta mitoitettu 74â€“88 % kuormitukselle; ks. osio â€Taakka â†” puomiâ€ alla) makaa kahdella kuljetustelineellÃ¤ (kyltit,
   VAARA-kyltti, asentajat). Ankkuripulttijalusta (betonipylvÃ¤s + 12 pulttia) on 1750:n tyÃ¶sÃ¤teellÃ¤ (~15â€“16 m) ja merkitty keltaisella renkaalla.
2. Pelaaja tukee 1750:n (T), nostaa puomin pystyyn (kÃ¤rki yli ~48â€“62 m kolonnin koosta riippuen, tarvittava puomin kÃ¤rkikorkeus nÃ¤kyy HUD:ssa) ja nostaa **puomin kÃ¤rjestÃ¤** ja kiinnittÃ¤Ã¤ koukun (G)
   kolonnin **nostoakseleihin** (aivan ylÃ¤pÃ¤Ã¤n lÃ¤hellÃ¤, 3 m pÃ¤Ã¤ssÃ¤ pÃ¤Ã¤stÃ¤; pitkÃ¤t nostoliinat ylittÃ¤vÃ¤t kolonnin pÃ¤Ã¤n). AlapÃ¤Ã¤ssÃ¤ on **apunosturin tukisilmukat** (kÃ¶ysi + valjaat).
3. Kun vinssi nostaa (nuoli â†“), kolonni kÃ¤Ã¤ntyy pystyyn: nostoakselin nousu h antaa kallistuksen sin(Ïˆ) = h / (a âˆ’ R). Kuorma jakautuu
   tasapainon mukaan **noin 60 % 1750:lle ja 40 % apunosturille** (nostoakselin ja painopisteen momenttivarret). Apunosturi seuraa alapÃ¤Ã¤tÃ¤
   (puomi kÃ¤Ã¤ntyy, nousee ja teleskoopit automaattisesti) ja LICCON nÃ¤yttÃ¤Ã¤ 1750:n kuormitusosuuden (noin 45 % alussa), HUD myÃ¶s apunosturin osuuden ja kÃ¤yttÃ¶asteen.
4. Viimeisen ~15Â° aikana apunosturi **laskee alapÃ¤Ã¤n** ja 1750 ottaa 100 % kuormasta (kuormitus noin 55â€“85 % valitulla sÃ¤teellÃ¤). Kun kolonni roikkuu pystyssÃ¤,
   asentajat **irrottavat apukÃ¶yden** (7 s, H nopeuttaa) ja apunosturin koukku nousee puomin kÃ¤rkeen.
5. Pelaaja vie roikkuvan kolonnin jalustalle (K/L kÃ¤Ã¤ntÃ¤Ã¤: 12 pultin kuvio, Â±15Â° riittÃ¤Ã¤), laskee hitaasti ja irrottaa koukun (G). Sijoitustoleranssi
   0,45 m / 8Â° / 0,3 m. Asentajat kiristÃ¤vÃ¤t ankkuripultit ja mutterit (14 s) â€“ keikka valmis. Merkinantaja ohjaa radiolla.

Fysiikka: kolonni on tavallinen nosturikoodin heiluva kuorma (ripustuspiste = nostoakseli); kallistus ja massaosuus lasketaan joka ruudulla nostoakselin korkeudesta
(src/69-kolonni.js), apunosturi kÃ¤yttÃ¤Ã¤ omaa 1095/1160-mallia (makeModel) ilman LR-kokoamiskoneiston tilaa, puomin asento ratkaistaan kÃ¤Ã¤nteiskinematiikalla.
Jos apunosturin kuormitus ylittÃ¤Ã¤ 100 % (kolonnin alapÃ¤Ã¤ vedetty liian kauas), peli varoittaa. Savutesti: test/kolonni_smoke.js (+ test/smoke.js).

## Muuntajan vaihto (kaikki nosturit, Raahe + Porvoo)

SÃ¤hkÃ¶asemalla / teollisuusalueen voimalaitoksen tai terÃ¤stehtaan (Raahe) ja jalostamon / voimalaitosalueen (Porvoo) tiellÃ¤ seisoo muuntaja-asema:
betonipohjainen **Ã¶ljyallas** (reunakivet, sora, perustuspalkit kiskoineen), sen pÃ¤Ã¤llÃ¤ **vanha muuntaja kylmÃ¤nÃ¤ ja irrotettuna** (sÃ¤leikkÃ¶-/radiaattoriseinÃ¤t
pÃ¤Ã¤dyissÃ¤, lÃ¤pivientieristimet eli HV-/LV-bushingit, ekspanderi, nostokorvakkeet, tyyppikilvet), HV-pÃ¤Ã¤n **kiskopylvÃ¤Ã¤t ja palomuuri**, **purkualusta**
(laatta + tukipuut) ja **uusi muuntaja lavetilla** (kuljetusalusta pyÃ¶rineen ja tukijaloin). Kyltit: â€MUUNTAJA T-xx Â· VAARA Â· SÃ„HKÃ–ASEMAâ€, â€VAARA â€“ KORKEAJÃ„NNITEâ€,
â€PURKUALUSTAâ€, â€LAVETTI Â· UUSI MUUNTAJAâ€. Merkinantaja ja 3 asentajaa. Keikka arvotaan muiden joukosta kaikille nostureille; **LTM 1750:lle** arvotaan
1/3 todennÃ¤kÃ¶isyydellÃ¤ kokoamis-, kolonni- tai muuntajakeikka (1750 on muuntajakeikassa valmiiksi koottu, vastapaino 204 t, kuten kolonnikeikassa).

1. Pelaaja tukee nosturin (T). Kun nosturi on tuettu, **asentajat irrottavat vanhan muuntajan** (8 s, H nopeuttaa): kiskoliitÃ¤nnÃ¤t (jumpperit), maadoitusjohdot
   ja ankkurikiinnikkeet katoavat yksi kerrallaan.
2. Pelaaja nostaa **vanhan muuntajan neljÃ¤stÃ¤ nostokorvakkeesta** (4 kÃ¶yttÃ¤) syrjÃ¤Ã¤n **purkualustalle** merkittyyn kohtaan (toleranssi 1,0 m / 10Â° / 0,35 m).
3. Pelaaja nostaa **uuden muuntajan lavetilta perustukselle**: sijoitustoleranssi **0,3 m / 5Â°** (HV-pÃ¤Ã¤ eli pitkÃ¤t bushingit palomuurille pÃ¤in, K/L kÃ¤Ã¤ntÃ¤Ã¤) ja
   **pehmeÃ¤ lasku**: laskunopeus enintÃ¤Ã¤n **0,3 m/s** (HUD nÃ¤yttÃ¤Ã¤ nopeuden; liian kova lasku hylÃ¤tÃ¤Ã¤n â€“ nosta ja laske uudelleen).
4. **Asentajat kiinnittÃ¤vÃ¤t ja kytkevÃ¤t** (12 s): ankkurit, maadoitus ja kiskoliitÃ¤nnÃ¤t ilmestyvÃ¤t, merkkilamppu vaihtuu punaisesta vihreÃ¤ksi â€“ keikka valmis.

Muuntajan massa mitoitetaan valitun nosturin kuormitustaulukosta tyÃ¶sÃ¤teelle ~14â€“16 m (kuormitus ~55â€“78 %, puomi â‰ˆ 1,18 Â· sÃ¤de + 4 m):
LTM 1060 â‰ˆ 8â€“10 t (pieni jakelumuuntaja), SyÃ¶mÃ¤hammas (1095) â‰ˆ 14â€“18 t, LTM 1160 â‰ˆ 25â€“35 t, LTM 1750 â‰ˆ 60â€“90 t (suuri voimamuuntaja).
Muuntajan mitat (tankki, sÃ¤leikÃ¶t, bushingit) skaalautuvat massan mukaan; vanha muuntaja on 10 % kevyempi. TyÃ¶maa haetaan tieverkon pisteistÃ¤ teollisuus-/voimalaitosvyÃ¶hykkeeltÃ¤
(sama menetelmÃ¤ kuin lÃ¤mmÃ¶nvaihdinkeikassa; LTM 1750:llÃ¤ avoimilta 1750-tyÃ¶mailta); koko jalanjÃ¤lki (Ã¶ljyallas + purkualusta + lavetti + pylvÃ¤Ã¤t + palomuuri)
tarkistetaan vapaaksi rakennuksista, sÃ¤iliÃ¶istÃ¤, teistÃ¤, vedestÃ¤ ja nosturin omasta alasta. Tiedostot: `src/69-muuntaja.js` (+ koukut 65-jobs.js, 66-jobs2.js,
67-radio.js, 69-reaktori.js, 90-frame.js). Savutesti: `test/muuntaja_smoke.js` (+ `test/smoke.js`, kind 'muuntaja').

## Nostosuunnittelu (LTM 1750-9.1, osa b)
Valikon nappi **ðŸ“ Nostosuunnittelu** (nÃ¤kyy kun LTM 1750 on valittu; osoite `?plan=1` avaa suoraan). Erillinen suunnittelunÃ¤kymÃ¤ ilman ajoa:
- **Data**: `data/ltm1750_charts.json` (kaikki 108 esitteen kuormitustaulukkoa, 32 233 kantavuussolua, s. 26-112) tiivistetÃ¤Ã¤n build.mjs:ssÃ¤ tiedostoon `data/ltm1750_plan.json` (~330 kt), joka ladataan vasta suunnittelunÃ¤kymÃ¤Ã¤ avattaessa.
- **Haku** (`src/69-nostosuunnittelu.js`, `plnCap`): jÃ¤rjestelmÃ¤ (T/TY/TNZF/TYNZF/TN/TYVEN/TYV2EN/TYV23EN), Y-kulma, ristikkopuomin pituus, teleskooppipuomin pituus, kÃ¤rkikulma (NZF 0/10/20/38Â°, N-puomin kulma 84/76/66Â°) + sÃ¤de -> kantavuus. Luetaan **seuraavan suuremman sÃ¤teen riviltÃ¤** (ei interpolointia, kuten esitteessÃ¤); tyhjÃ¤ solu = ei sallittu. T 16,3 m:n "vain taakse" -sarake jÃ¤tetÃ¤Ã¤n pois. Esitteen taulukot pÃ¤tevÃ¤t vain vastapainolle 204 t / 360Â° / EN 13000, joten vastapainoa ja tukijalkaleveyttÃ¤ ei voi vielÃ¤ valita (R2-kohta).
- **Geometria**: puomin sivukuva (nivel 1,45 m kÃ¤Ã¤ntÃ¶keskiÃ¶n takana, ~3,5 m korkealla; arvio) ratkaistaan tyÃ¶sÃ¤teelle: T/TY pelkkÃ¤ puomi, NZF taittokulma, N kiikkuva ristikkopuomi. KÃ¤rkikorkeus + vÃ¤li puomiin (puomin keskiviiva miinus puolipaksuus 0,8/0,7 m, taipumavara 0,8 % puomin pituudesta) lasketaan nostettavan osan laatikosta.
- **Tarkistukset** (vihreÃ¤/keltainen/punainen): kuormitus (taakka + nostovÃ¤lineet + pylpyrÃ¤ <= kantavuus; keltainen > 85 %), vÃ¤li puomiin (>= 1 m; punainen < 0,3 m), koukkukorkeus (osa + vaijerit + pylpyrÃ¤ + 1,5 m A2B), kÃ¶ysivoima (taakka / kÃ¶ydet x 9,81 <= 142 kN) ja pylpyrÃ¤n kantavuus. PylpyrÃ¤n paino riippuu kÃ¶ysikertoimesta (arvio esitteen painovaihtoehdoista).
- **Pisteet**: 200 p kun ei punaisia + 800 p x (pienin tÃ¤ysin vihreÃ¤ kokoonpano / oma koko)^2, -60 p / keltainen nosto, punaisella 0. Kokoonpanon koko = puomien pituudet + jÃ¤rjestelmÃ¤n lisÃ¤osat (Y, V-jatkeet) + pylpyrÃ¤ + kÃ¶ydet. Pienin riittÃ¤vÃ¤ / vihreÃ¤ kokoonpano etsitÃ¤Ã¤n kaikista taulukoista (~3 000-30 000 vaihtoehtoa, ~0,2 s). Parhaat pisteet tallentuvat selaimeen.
- **TehtÃ¤vÃ¤t**: tuulimylly 80 m (3 MW) ja 55 m (1,5 MW) (tornin 3 osaa, naselli, napa), kolonnin pystytys + putkisillan palkki, reaktorin asennus. **Kokeile nostoa** animoi noston sivukuvassa ja pysÃ¤htyy ensimmÃ¤iseen esteeseen (ylikuorma, kÃ¶ysi, tÃ¶rmÃ¤ys, korkeus).
- Rajaukset: puomin harukset/V-jatkeet, roottorin lavat, vastapaino/VarioBase, tuuli ja nostokorkeuskaaviot (vektorikÃ¤yrÃ¤t) eivÃ¤t ole mukana; kolonni/reaktori ovat yhden nosturin nostoina (ei tandem). Tarkistus: `node test/plan_check.mjs`.

## Muut keikat

Kontti, huoltokatos, siilo, ontelolaatat, kattoristikot, kiuas ja palju (sokkonosto), rekka ojasta, joulukuusi, tyÃ¶veneen
vesillelasku rannalla (tukilevyt), **laivan lastaus Lapaluodon satamassa** (vain Raahe: projektikolli nostetaan laiturilta rahtilaivan
ruumankannelle merkittyyn kohtaan; kolli mitoitetaan valitun nosturin kuormitustaulukosta ~18 m sÃ¤teelle, kuormitus noin 55â€“80 %,
kannella lastausmiehet sitovat kollin ketjuilla), **lÃ¤mmÃ¶nvaihdinnipun veto Kilpilahdessa** (vain Porvoo: jalostamoalueen tiellÃ¤ seisoo vaakasuuntainen putkilÃ¤mmÃ¶nvaihdin (shell & tube)
telineillÃ¤Ã¤n ja sen vieressÃ¤ on putkisilta. Vetolaite vetÃ¤Ã¤ 12â€“15 m pitkÃ¤n putkinipun (tube bundle) ulos vaipasta vÃ¤liaikaisille teline-jaloille, minkÃ¤ jÃ¤lkeen pelaaja nostaa
nipun kahdesta nostoliinasta viereiselle telinealustalle merkittyyn kohtaan. Nippu mitoitetaan valitun nosturin kuormitustaulukosta (noin 3â€“14 t, kuormitus noin 55â€“80 %);
asentajat tukevat nipun kiiloilla, kiristysliinoilla ja suojakansilla. Ei LTM 1750:lle), megakeikka LR 1200 + reaktori (vain SyÃ¶mÃ¤hammas) ja tuulivoimala LR 1800:lla.
TyÃ¶maat haetaan oikeilta alueilta (OpenStreetMapin nimetyt teollisuusalueet, laiturit ja kadut).

## Grafiikka ja tietolÃ¤hteet

- **Kartta-aineisto: Â© OpenStreetMap-tekijÃ¤t**, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/)
  ([openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)). Data haettiin kerran Overpass API:lla
  (`data/fetch_osm.mjs`) ja muunnettiin peliin (`build.mjs`); peli ei kutsu Overpassia ajon aikana.
- Rakennukset: OSM-pohjamuodot puristettu korkeuden mukaan (`height`, `building:levels` tai tyypin mukainen arvio),
  vÃ¤rit `building:colour` / `roof:colour` tai tyypin mukaiset oletusvÃ¤rit, harja- ja aumakatot (`roof:shape` tai pienet talot).
- SÃ¤iliÃ¶t (`man_made=storage_tank`), piiput, kolonnit ja soihdut, satamanosturit, laiturit ja aallonmurtajat, raiteet,
  tiet, vesialueet (meri rakennettu rantaviivasta `natural=coastline`, saaret mukaan lukien), metsÃ¤t ja muu maankÃ¤yttÃ¶
  (25 m ruudukko).
- Maasto on tasainen (satama- ja teollisuusalueet ovat lÃ¤hes tasaisia). Korkeusmallia ei kÃ¤ytetty.
- 3D-kirjasto: [three.js](https://threejs.org/) (MIT). Ajoneuvo- ja nosturimallit on tehty koodissa itse.

## Varikko

Peli alkaa aina varikolta: nosturi on pysÃ¤kÃ¶itynÃ¤ pihalla tien suuntaan, ja pihalla seisoo muita nosturikalustoa (koriste).

- **Raahe**: Ristikarinkatu 83, Varvinranta â€“ lisÃ¤tty varikkohalli, piha-asfaltti, pihatie ja "VARIKKO"-kyltit (OSM:ssÃ¤ ei talonumeroita, joten piha on valittu kadun varrelta).
- **Porvoo**: E. Helaakoski Oy, Nybyntie 3, Kulloo â€“ hallina OSM-rakennus, jonka seinÃ¤ssÃ¤ on "E. HELAAKOSKI" -kyltti, sekÃ¤ piha ja pihatie.

Varikon data tehdÃ¤Ã¤n `build.mjs`:ssÃ¤ (`AREAS.<alue>.depot` â†’ `MAP.depot`), piirto on tiedostossa `src/71-varikko.js`.

## Pistetaulu

Yhteinen pistetaulu on Firebase Realtime Databasen polussa `/nosturisim/v1` (erillÃ¤Ã¤n Tupos tutuksi vol 2:n `/v1`-polusta),
alueittain (Raahe, Porvoo). Jos yhteys ei toimi, tulokset tallentuvat selaimeen. Testitilassa (`?auto=1`) peli ei kirjoita
yhteiseen tauluun. Tietokannan sÃ¤Ã¤nnÃ¶t: `data/firebase_rules.json` (ei julkaista).

## Kehitys

- `node data/fetch_osm.mjs` â€“ hae OSM-data (vain kun data pÃ¤ivitetÃ¤Ã¤n)
- `node build.mjs` â€“ rakenna `data/*.json` ja `index.html`
- `serve.ps1` â€“ paikallinen testipalvelin (portti 8772), `publish.ps1` â€“ julkaisu
- Savutestit (kerran keikkaa kohti, nopeat): `test/laiva_smoke.js` (laivan lastaus, Raahe), `test/lampo_smoke.js` (lÃ¤mmÃ¶nvaihdinnipun veto, Porvoo), `test/muuntaja_smoke.js` (muuntajan vaihto), `test/smoke.js` (alue Ã— nosturi, kaikki keikat).
- Testit: `test/k17test.js` (LTM 1750 -keikka alusta loppuun oikealla fysiikalla), `test/svtest.js` (huoltoviat),
  `test/tvtest.js` (tuulivoimala). Debug: `TA.k17Phase(n)`, `TA.k17Auto(k)`, `TA.k17`.


## Ohjaamokamera (korjaus 17.12.)
- YlÃ¤vaunun ohjaamonÃ¤kymÃ¤ (C â†’ "YlÃ¤vaunun ohjaamo") seuraa nyt KOUKKUA: pystykulma valitaan niin, ettÃ¤ koukku pysyy ikkunan alaosan keskellÃ¤ (kulma âˆ’1,2â€¦+1,15 rad), vaakasuunta seuraa koukkua pehmeÃ¤sti (Â±40Â° puomin suunnasta). Aiemmin kamera tÃ¤htÃ¤si 75 % matkalle puomin kÃ¤rjestÃ¤ koukkuun ja alaraja oli âˆ’0,12 rad, jolloin matalalla koukulla nÃ¤kyi vain taivas.
- Vapaa katselu: hiiren/sormen veto ohjaamonÃ¤kymÃ¤ssÃ¤, V tai tuplaklikkaus palauttaa koukun seurannan.
- Testi: test\cabcam_check.js (koukun ruutukoordinaatti TA.CAB.hookNdc ikkunan alueella, katselu + V-palautus, kuvakaappaukset test\shots\cab*.png).

## Kolonnin nostobugi + taakka â†” puomi -tÃ¶rmÃ¤ystarkistus (korjaus 17.12.)
- **Bugi**: tandemnostossa kolonni nostettiin liian lyhyellÃ¤ puomilla (43 m / 65Â°): kÃ¤rki oli vain vÃ¤hÃ¤n kolonnin ylÃ¤pÃ¤Ã¤n ylÃ¤puolella, kolonni nojasi puomiin ja kuormitus oli 101 %.
- **Korjaus (src/69-kolonni.js)**: nostoakselit ovat kolonnin ylÃ¤pÃ¤Ã¤n lÃ¤hellÃ¤ (a = L âˆ’ 3 m), nostoliinat (ld.slg = 7,5 m) ulottuvat pÃ¤Ã¤n yli ja koko nosto suunnitellaan puomin KÃ„RJESTÃ„: klSolve() valitsee lyhimmÃ¤n teleskooppipituuden (ja tarvittaessa kiinteÃ¤n **taittopuomin** 8 / 12 m, kolJibSet; puomi nÃ¤kyy ja kapasiteetti pienenee 2,2 %/m), jolla (1) kÃ¤rkikorkeus â‰¥ kolonni + liinat + koukkupylpyrÃ¤ + 3,2 m kÃ¶yttÃ¤ ja (2) vapaa tila puomin ja roikkuvan kolonnin vÃ¤lillÃ¤ on â‰¥ 2,3 m (todellinen puomin geometria: nivel, osien taipuma, kapeneva kapseli). Massa lasketaan kuormitustaulukosta kyseiselle kokoonpanolle: kuormitus 74â€“88 %, ei yli 92 % vaikka kÃ¤rki ajautuu taipuman vuoksi ulospÃ¤in. Kolonnin koko 36â€“46 m, sÃ¤de noin 15â€“17 m (kasvatetaan tarvittaessa).
- **TÃ¶rmÃ¤ystarkistus (src/62-boomcol.js, uusi; kaikki nosturit / keikat)**: taakka (suuntautunut laatikko tai oma muoto, esim. kallistuva kolonnikapseli) â†” puomi (kapeneva kapseli nivelestÃ¤ kÃ¤rkeen + taittopuomi). Vapaa tila nÃ¤kyy LICCONissa (â€Vapaa tila puomiinâ€: vihreÃ¤ â‰¥ 1 m, keltainen < 1 m, punainen < 0,3 m). Alle 0,3 m: â€âš  Taakka osuu puomiin â€“ STOP!â€, liike joka pienentÃ¤isi vÃ¤liÃ¤ perutaan (pyÃ¶rintÃ¤, puomin nosto, teleskooppi, vinssi), âˆ’25 p kerran tÃ¶rmÃ¤ystÃ¤ kohti; heilahdus puomiin torjutaan kontaktina. Ei koske LR-ristikkonostureita eikÃ¤ kaatuvia (pivot) kuormia. Nostosuunnittelun (69-nostosuunnittelu.js) oma vÃ¤li puomiin â‰¥ 1 m -tarkistus sÃ¤ilyy.
- **Testit**: test/boomcol_check.js (BMT.plan = kaikki kolonnikoot 36â€“46 m Ã— 3 sÃ¤dettÃ¤ ohjelmallisesti: vapaa tila â‰¥ 2,3 m, kÃ¤rki riittÃ¤vÃ¤, kuormitus 70â€“92 %; BMT.lift = oikealla mallilla nosto pystyyn, vapaa tila â‰¥ 1 m, STOP kun vinssataan / nostetaan puomia liian lÃ¤helle; BMT.synth = laatikkotaakan etÃ¤isyys), kuvakaappaukset test/shots/bm*_pysty.png / _stop.png.

## Nostosuunnittelu osa (c): suunnitelman suoritus 3D:ssÃ¤ + taitto ajettavaksi (17.12.)
- **Nappi**: NostosuunnittelunÃ¤kymÃ¤ssÃ¤ **ðŸ— Suorita valittu nosto 3D:ssÃ¤** / **ðŸ— Suorita koko tyÃ¶ 3D:ssÃ¤** (src/69-zsuoritus.js). Punaisella suunnitelmalla ei voi suorittaa (LICCON lukitsee), keltaisella saa yrittÃ¤Ã¤ omalla vastuulla. Peli kÃ¤ynnistyy ja keikka "Suunnitelman suoritus (LTM 1750)" muodostuu (aja tyÃ¶maalle tai J = â­).
- **Valmiiksi pystytetty 1750**: ei kokoamisvaihetta (vastapaino 204 t), tukijalat T:llÃ¤. Kokoonpano suunnitelmasta: teleskooppi lukittu suunnitelman pituuteen, adapteri/V-jatke (suora) + ristikkopuomi mallissa (kolJibBuild ketjutettuna), koukkupylpyrÃ¤n paino (HOOKT) ja kÃ¶ysikerroin.
- **LICCON = esitteen taulukot**: kantavuus luetaan samasta datasta kuin suunnittelussa (data/ltm1750_plan.json, seuraavan suuremman sÃ¤teen rivi), todellisella (taipuma mukaan) sÃ¤teellÃ¤. Taulukon sÃ¤derajojen (alin/ylin arvollinen rivi) ulkopuolelle meneviÃ¤ liikkeitÃ¤ ei sallita ("LICCON: sÃ¤de â€¦ rajalla â€“ lukittu"). LICCONiin rivit: kokoonpano, taitto, taulukon sÃ¤de, pylpyrÃ¤.
- **Taitto ajettavaksi**: teleskooppauksen ohjain (vasen ohjain â†‘â†“ / W,S) ajaa taittoa, teleskooppi on lukittu. **NZF** (TNZF/TYNZF): kÃ¤rkikulma 0â€¦taulukon suurin (10/20/38Â°), kantavuus = pienempi kahdesta vierekkÃ¤isestÃ¤ kulmasarakkeesta (sÃ¤deraja = sarakkeiden leikkaus). **N** (TN/TYVEN/TYV2EN/TYV23EN): puomi lukittu taulukon kulmaan (84/76/66Â°), kiikkuvan ristikkopuomin kulma ajetaan (sÃ¤de â†‘ = taitto alas). T/TY: ei taittoa (teleskooppi lukittu).
- **TehtÃ¤vÃ¤t**: tuulimylly 55/80 m (tornin osat pinotaan toistensa pÃ¤Ã¤lle, naselli tornin pÃ¤Ã¤lle, napa omalle telineelle), kolonni + putkisillan palkki, reaktori + katalyyttisÃ¤iliÃ¶. Osat varastolla sÃ¤teellÃ¤ r, asennuskohta r:n pÃ¤Ã¤ssÃ¤ osan alareunan korkeudella z0 (perustus / asennusteline / toinen osa). Nosto jÃ¤rjestyksessÃ¤, asentajat kiinnittÃ¤vÃ¤t (H nopeuttaa), loppubonus 40 % suunnitelman pisteistÃ¤.
- **Rajaukset**: Y-haruspuomin (TY...) haruksia ei piirretÃ¤; tuuli ei vaikuta taulukkoon; vastapaino/tukijalat vain esitteen asetus (R2).
- **Testit**: test/plr_smoke.js (PLT.run(tehtÃ¤vÃ¤, 'opt'|'one'|'nzf'|'luff'|'tele')): taulukko-LICCON = suunnittelun taulukko, nostot kokonaan lÃ¤pi, taittoajo + sÃ¤derajat. Varmuuskopio game3\_backup_src_1216.

## Nostosuunnittelu osa (c) jatko: roottorin lapa (vaakaan, traversi) + NZF-kantavuuden interpolointi (17.12.)
- **Roottorin lapa** (id 'f') tuulimylly-tehtÃ¤viin (55 m: 20 m lapa 5,5 t; 80 m: 28 m lapa 9 t; lyhennetty mallilapa): pitkÃ¤ ja kapea osa nostetaan **vaakaan traversilla** (vaakapalkki + kaksi nostoliinaa + kannatinhihnat; traversi 4/5 m, sl 3,8/4,2 m, nostovÃ¤lineet 1,2/1,6 t). Suunnittelun sivukuvassa lapa on poikittain (kuva pÃ¤Ã¤stÃ¤: kapea jÃ¤nne w x paksuus h, traversi keltaisena), nostotaulukossa lukee pituus ja traversi. PienimmÃ¤n riittÃ¤vÃ¤n kokoonpanon optimit eivÃ¤t muuttuneet (80 m TYV2EN N 24,5 m, 55 m TN N 21 m; lapa on kevyt, kuormitus 16 %).
- **3D**: lapa makaa maassa **sÃ¤teen suuntaisena** (sisÃ¤pÃ¤Ã¤ 1/3 pituudesta kohti nosturia, kÃ¤rki ulos; painopiste = nostokohta sÃ¤teellÃ¤ r) ja asennetaan **poikittain** (tangentiaalisesti) napa-asennuspukin (masto + satula) pÃ¤Ã¤lle osan alareunan korkeudelle z0. Lapa kÃ¤Ã¤nnetÃ¤Ã¤n ilmassa **K/L**-nÃ¤ppÃ¤imillÃ¤ (0,35 rad/s, sallittu suuntavirhe 0,2 rad ~ 11Â°, symmetria 180Â°); HUD nÃ¤yttÃ¤Ã¤ suuntavirheen, ja taakka-puomi-tarkistus (BM) pysÃ¤yttÃ¤Ã¤ liikkeen jos sÃ¤teen suuntainen lapa nousee puomin viereen (kÃ¤Ã¤nnÃ¤ ennen kuin nostat korkealle). Malli: juurilaippa, kapeneva siipi (punainen kÃ¤rki), alustapuut, traversi. Tiedostot: src/69-zsuoritus.js (plrMkBlade, plrMkStub, uusi sijoittelu layout()), src/69-nostosuunnittelu.js (tehtÃ¤vÃ¤data, piirto).
- **Sijoittelu**: varasto- ja asennuspaikat laitetaan edelleen sÃ¤teelle r (ensin kiinteÃ¤t suosikkikulmat); jos kaikki eivÃ¤t mahdu, kÃ¤ytetÃ¤Ã¤n **tiivistÃ¤ pakkausta** (suurimmat ensin, kulmat jÃ¤rjestyksessÃ¤) - 55 m:n myllyn 6 nostoa ei mahtunut vanhalla tavalla. Ei-pyÃ¶reÃ¤n osan varausympyrÃ¤ on nyt max(hz+1, hx-0,6) (ennen hx+1); lapa = sÃ¤teen suuntainen kaista (pisteet 2 m vÃ¤lein).
- **NZF-taiton kantavuus interpoloidaan** kulmasarakkeiden vÃ¤lillÃ¤ lineaarisesti (LICCON-rivi "Kantavuus: interpoloitu kulmien vÃ¤lillÃ¤"); sarakkeen kohdalla sama arvo kuin suunnittelussa, sÃ¤deraja = sarakkeiden leikkaus (konservatiivinen).
- **Testit**: node test/plan_check.mjs (KAIKKI OK); test/plr_smoke.js PLT.run(tehtÃ¤vÃ¤, 'blade' | 'bladeshot' | 'opt' | ...): lapa 55/80 m lÃ¤pi luonnollisesti (K/L-kÃ¤Ã¤nnÃ¶s, suuntavirhe < 8Â°), koko tyÃ¶ 6 nostoa tuuli55 + tuuli80, kolonni + reaktori ennallaan; test/plan_smoke.js hyvÃ¤ksyy nyt kaikki kokeilunostot (6/6). Varmuuskopio game3\_backup_src_1316. Kuvakaappaukset test\shots\c4_t55.png, c4_t80.png (torni pystyssÃ¤), c5_blade55.png, c5_blade80.png (lapa traversilla koukussa).
- **JÃ¤ljellÃ¤**: kolonnin/reaktorin tandem-nosto apunosturilla suorituksessa, vastapaino/tukijalat (R2), Y-harusten geometria + nostokorkeuskÃ¤yrÃ¤t, tuuli (R4), pistetaulu + uudet tehtÃ¤vÃ¤t (savupiippu, siltapalkit, tornikattila), taittopuomin vapaan tilan hienosÃ¤Ã¤tÃ¶, 3 lapaa + roottorin kokonaisnosto.

## Nostosuunnittelu osa (c) jatko 2: kolonnin/reaktorin TANDEMNOSTO suorituksessa (17.12.)
- **MitÃ¤**: suorituksessa (`69-zsuoritus.js`) tehtÃ¤vien `kolonni` (lift a) ja `reaktori` (lift a) ensimmÃ¤inen nosto on nyt **tandemnosto** (PLN_TASKS-lifteissÃ¤ lippu `tandem:true`; suunnittelunÃ¤kymÃ¤n arviointi on ennallaan: pystynosto yhdellÃ¤ nosturilla ja sama kantavuus-/vÃ¤li-/korkeustarkistus). Osa **makaa maassa telineillÃ¤** (kolonni 38 m / reaktori 30 m, nostoakselit L âˆ’ 3 m, nostoliinat siten ettÃ¤ koukku on osan ylÃ¤reunan ylÃ¤puolella `sl` m kuten suunnittelussa), LTM 1750 nostaa nostoakseleista ja **automaattinen apunosturi** (LTM 1095/1160, valitaan kantavuustaulukosta: kuormitus â‰¤ 80 %, tarvittaessa pÃ¤Ã¤koukun osuutta SH kasvatetaan) pitÃ¤Ã¤ alapÃ¤Ã¤tÃ¤. Kun vinssi vetÃ¤Ã¤, nostoakseli nousee ja osa **kÃ¤Ã¤ntyy pystyyn** (sin Ïˆ = h/(aâˆ’R)); kuorman jako pysyy SH:ssa kunnes Ïˆ > 75Â°, jolloin apunosturi laskee ja 1750 ottaa 100 %. PystyssÃ¤ asentajat irrottavat apukÃ¶yden (7 s, H nopeuttaa, +60 / +80 p), sen jÃ¤lkeen osa viedÃ¤Ã¤n merkittyyn kohtaan (+60) kuten muutkin nostot; tandem-osa ei ole tornin 'pinottava' eikÃ¤ siihen tarvita K/L-kÃ¤Ã¤nnÃ¶stÃ¤ (pyÃ¶reÃ¤).
- **UudelleenkÃ¤yttÃ¶**: 69-kolonni.js:n apurit `klPsi/klShare/klMakeColumn/klMakeCradles/klBuildHelper/kolHelper/klShape` (kolonnikeikan oma `JOB.kol` ei muutu). Tandem-osan tila on `it.K` (suorituksen nosto-olio): `sub` = 'tilt' â†’ 'unhook' (JOB.phase 'unhook') â†’ 'carry'. `plrSlotFor` antaa paikan vasta 'carry'-vaiheessa; `plrRelease` kertoo odotuksesta/nostoakseleista; BM-tÃ¶rmÃ¤ystarkistus kÃ¤yttÃ¤Ã¤ kallistuvaa kapselia (`l.bmShape`).
- **Sijoittelu**: tandem-osa makaa **tangentin suuntaisella kaistalla** (nostoakseli sÃ¤teellÃ¤ r, jalka +t-pÃ¤Ã¤ssÃ¤, pÃ¤Ã¤ 3 m âˆ’t-pÃ¤Ã¤ssÃ¤, molemmat tangenttisuunnat kokeillaan) + apunosturin alue kaistan ulkopuolella (tarkistetaan rakennuksista/vedestÃ¤/ajoneuvoalueesta/tukijaloista/toisista osista); jos kaista ei mahdu tyÃ¶maalle, kokeillaan jopa 8 muuta tyÃ¶maata (`setupSuoritus` â†’ `setupSuoritus1`).
- **UI/Ã¤Ã¤ni**: HUD-rivi (tandemnosto: kallistus Ïˆ, 1750:n massa ja %, apunosturin massa ja %), merkinantajan radio (`plrRadio`, 67-radio.js), tehtÃ¤vÃ¤kuvaus kertoo tandemnoston, `TA.plr.info().tdm` testeille.
- **Testit**: test/plr_smoke.js `PLT.run('kolonni'|'reaktori','opt')` ajaa tandem-vaiheet (vinssi ylÃ¶s â†’ Ïˆ 15â€¦75Â° checkpointit, apunosturin kÃ¤rki seuraa koukkua (virhe < 1 m), irrotus, paikalleen) ja `'tdmshot0'|'tdmshot50'` ottaa kuvakaappaukset (test/shots/d2_kol_lying.png, d2_kol_tilt50.png, d2_rea_tilt50.png). Varmuuskopio game3\_backup_src_1415.
- **JÃ¤ljellÃ¤**: tuulimyllyn 3 lapaa + roottorin kokonaisnosto, vastapaino/tukijalat (R2), Y-harusten geometria + nostokorkeuskÃ¤yrÃ¤t, tuuli (R4), pistetaulu + uudet tehtÃ¤vÃ¤t (savupiippu, siltapalkit, tornikattila), taittopuomin tarkempi vapaa tila (BM), lavan ohjauskÃ¶ysi/merkinantaja, kasauksesta video.

## Nostosuunnittelu osa (c) jatko 3: ROOTTORIN KOKONAISNOSTO (Y-roottori) â€“ uusi tehtÃ¤vÃ¤ "Pieni tuulimylly 40 m" (17.12.)
- **MitÃ¤**: uusi tehtÃ¤vÃ¤ `tuuli40` (PLN_TASKS, taso keskitaso): *Pienen tuulimyllyn kasaus, napakorkeus 40 m (0,6 MW) â€“ roottori kokonaisena*. Tornin alaosa on jo paikallaan; nostot: tornin keskiosa (15 t), ylÃ¤osa (10 t), naselli (28 t) ja **roottori kokonaisena** (napa + 3 lapaa koottuna maassa, 13,7 t; lapa 12 m). Roottori on **Y-asennossa**: yksi lapa pystyyn, kaksi alaviistoon (210Â° / 330Â°), joten osa on 18,6 m korkea (1,5 Ã— lapa + 0,6 m) ja 20,8 m leveÃ¤ (2 Ã— lapa Ã— cos 30Â°). Se nostetaan pystyasennossa **pystylavan kÃ¤rjen ripustuskiinnikkeestÃ¤** (nostolenkit kiinnikkeen pÃ¤Ã¤llÃ¤, nostovÃ¤line 1,0 t, sl 4 m); taso on poikittain puomiin nÃ¤hden (kuva pÃ¤Ã¤stÃ¤, tason normaali = sÃ¤teen suunta).
- **SuunnittelunÃ¤kymÃ¤**: tehtÃ¤vÃ¤lista + kuvaus, nostotaulukon rivillÃ¤ "Y-roottori, lapa 12 m, leveys 20,8 m", sivukuvassa osa on kapea pystylaatikko (w 3,2 m radiaalisesti) ja oikeassa ylÃ¤kulmassa pieni **"roottori edestÃ¤ (Y)" -kuva** (leveys/korkeus). Arviointi on sama kuin muillakin osilla (kantavuus, vÃ¤li puomiin, koukkukorkeus, kÃ¶ysi); pienin riittÃ¤vÃ¤ (ja vihreÃ¤) kokoonpano on **TNZF 49,1 + 2,7 m + NZF 9,5 m, kÃ¤rkikulma 10Â°, pylpyrÃ¤ 42 t, 3 kÃ¶yttÃ¤** (koko 54,8): T 52 m ei yllÃ¤ roottorin kÃ¤rkeen (koukkukorkeus punainen). **55 m:n ja 80 m:n myllyn roottoria ei voi nostaa kokonaisena millÃ¤Ã¤n taulukon kokoonpanolla** (testattu plan_check:ssÃ¤: kÃ¤rkikorkeus + kantavuus + vÃ¤li puomiin) â€“ siksi kokonaisnosto on vain 40 m:n myllyssÃ¤; 55/80 m:n tehtÃ¤vissÃ¤ lapa nostetaan edelleen yksi lapa kerrallaan vaakaan (ks. jatko).
- **3D-suoritus** (`69-zsuoritus.js`): `plrMkRotor` (napa + spinner + 3 kapenevaa lapaa punaisella kÃ¤rjellÃ¤, ripustuskiinnike + lenkit, klapit alalapojen kÃ¤rkien alla), `plrMkRotorCradle` (maatelineen puupalkki), `plrMkStub`-haara 'rotor' (masto + poikkipalkki + vinotuet + keltaiset satulat; telineen ylÃ¤reuna = osan alareuna z0, teline kÃ¤Ã¤nnetty kohdeyaw:iin). Roottori seisoo varastolla pystyssÃ¤; **sijoittelu** = tangentin suuntainen kaista (`spot()`-kaistatila `tan:true`, uusi lippu `nh` = ei apunosturin aluetta) sekÃ¤ varastossa ettÃ¤ asennuskohdassa (Â±hx, tarkistetaan ajoneuvoalue, rakennukset, vesi, toiset osat). Suunta: `yawP` ja `yawT` = tangentti kyseisellÃ¤ atsimuutilla (+90Â°); koska Y on peilisymmetrinen, symmetria = 180Â°. Pelaaja kÃ¤Ã¤ntÃ¤Ã¤ osan ilmassa **K/L** (sallittu suuntavirhe 11Â°, HUD: "Roottori: kÃ¤Ã¤nnÃ¤ K/L niin ettÃ¤ lavat aukeavat sivuille (suuntavirhe xÂ°) Â· leveys Â· korkeus"); taakkaâ€“puomi-tarkistus (BM) pitÃ¤Ã¤ laatikkomuotoa, joten leveÃ¤ osa ei pÃ¤Ã¤se puomin viereen ennen kÃ¤Ã¤ntÃ¶Ã¤. Seuraavan noston viesti kertoo roottorin kÃ¤Ã¤ntÃ¤misestÃ¤.
- **Tiedostot**: src/69-nostosuunnittelu.js (tehtÃ¤vÃ¤data, taulukkorivi, kanvaksen Y-inset), src/69-zsuoritus.js (rotor-haarat), test/plan_check.mjs (tuuli40: mitat, T 52 m punainen, optimi TNZF vihreÃ¤, 55/80 m kokonaisnosto ei onnistu), test/plan_smoke.js (5 tehtÃ¤vÃ¤Ã¤), test/plr_smoke.js (uudet tilat: PLT.run('tuuli40','layout'|'blade'|'rotshot'|'rotend'|'opt'): sijoittelun tarkistus ilman nostoja, roottorin yksittÃ¤isnosto, kuvakaappaukset). Varmuuskopio game3\_backup_src_1515.
- **Kokeiltu ja hylÃ¤tty (kolme lapaa 55/80 m:n myllyihin)**: 3 lapaa omina nostoinaan toimii suunnittelunÃ¤kymÃ¤ssÃ¤ (arviointi ennallaan), mutta 3D-suorituksessa kaikki varastot ja asennuskohdat ovat samalla sÃ¤teellÃ¤ r kulma-alueella (âˆ’178â€¦âˆ’5Â° ja 8â€¦75Â°): 8 osaa + 3 pitkÃ¤Ã¤ lapaa kaistoineen ei mahdu (sijoittelu epÃ¤onnistuu kaikilla tyÃ¶mailla), eikÃ¤ kolme 20â€“28 m:n lapaa mahdu myÃ¶skÃ¤Ã¤n vierekkÃ¤isille asennustelineille tangentin suunnassa (lavat menisivÃ¤t pÃ¤Ã¤llekkÃ¤in). Ratkaisuvaihtoehdot: lapojen pinoaminen varastotelineeseen (3 tasoa, ylin ensin) ja asennus eri korkeuksille / yhteinen napa-teline, tai varaston/asennuskohdan sÃ¤de saa poiketa r:stÃ¤ (kantavuus pienemmÃ¤llÃ¤ sÃ¤teellÃ¤ â‰¥).
- **JÃ¤ljellÃ¤**: ks. JONO_TILA.md TekemÃ¤ttÃ¤-kohta 1 (3 lapaa, vastapaino/tukijalat R2, Y-harukset, tuuli R4, pistetaulu, a' apunosturin valinta/tandem muille osille, hienosÃ¤Ã¤tÃ¶).

## Nostosuunnittelu osa (c) jatko 4: TORNIN OSIEN TANDEMNOSTO 80 m:n myllyssÃ¤ (17.12.)
- **MitÃ¤**: tandemnosto (jatko 2: kolonni + reaktori) laajennettu tuulimyllyn **tornin alaosaan (52 t, 26 m) ja keskiosaan (40 t, 26 m)** tehtÃ¤vÃ¤ssÃ¤ `tuuli80` (PLN_TASKS-lifteissÃ¤ `tandem:true`; suunnitteluarviointi ennallaan = pystynosto yhdellÃ¤ nosturilla). Suorituksessa 3D:ssÃ¤ tornin osa **makaa maassa telineillÃ¤**, LTM 1750 nostaa nostoakseleista (a = L âˆ’ 3 m) ja automaattinen apunosturi (LTM 1095 / 1160, valitaan apunosturitaulukosta) pitÃ¤Ã¤ alapÃ¤Ã¤tÃ¤, kunnes osa on pystyssÃ¤ (Ïˆ â‰ˆ 86Â°); asentajat irrottavat apukÃ¶yden (+60/+80 p), sitten normaali vienti asennuskohtaan (alaosa â†’ asennustelineelle, keskiosa â†’ alaosan pÃ¤Ã¤lle). TestissÃ¤ (Raahe): alaosa 1750 max 68 % / apunosturi LTM 1160 max 34 %, keskiosa 54 % / 27 %, vÃ¤li puomiin â‰¥ 15 m, kÃ¤rkiseuranta 0,35 m, molemmat osat paikalleen luonnollisesti.
- **Malli**: `plrMkTowerLying` (69-zsuoritus.js): valkoinen kapeneva putki (jalka R, pÃ¤Ã¤ 0,84 R), punainen vyÃ¶ jalan pÃ¤Ã¤ssÃ¤, laipparenkaat, luukku, kÃ¤Ã¤ntÃ¶tapit + nostokorvakkeet x = a (kiinnikkeet kapenevan rungon pinnasta korvakkeisiin), apukÃ¶yden korvakkeet jalan pÃ¤Ã¤ssÃ¤, kyltti "T-xx Â· m t". Kuljetustelineet kuten kolonnilla (`klMakeCradles`).
- **SÃ¤teen suuntainen tandem-kaista** (uusi `rad`-tila `spot()`:ssa; kolonni/reaktori kÃ¤yttÃ¤vÃ¤t edelleen tangentin suuntaista kaistaa): tornin osa makaa SÃ„TEEN suuntaisena (nostoakseli sÃ¤teellÃ¤ r, pÃ¤Ã¤ 3 m sisÃ¤Ã¤npÃ¤in, jalka ulospÃ¤in r + a), jolloin se vie kehÃ¤ltÃ¤ vain n. 5â€“7 m eikÃ¤ 20â€“40 m kuten tangentin suuntainen kaista; apunosturi seisoo kaistan sivulla (kumpikin puoli kokeillaan, `sp.hs`), kaista + apunosturin alue tarkistetaan (ajoneuvoalue, rakennukset, vesi, tukijalat, toiset osat). Tangentin suuntainen kaista ei mahtunut millekÃ¤Ã¤n tyÃ¶maalle (6 osaa + kohdepaikat samalla sÃ¤teellÃ¤), radiaalinen mahtuu 80 m:n myllyn (r 20 m) kaikille testatuille tyÃ¶maille.
- **Pinoaminen**: tandemosan paikalleen asettamisen jÃ¤lkeen (`plrTdmFix`) kuorman laatikon korkeus vaihdetaan nostoakselin korkeudesta (a) koko pituuteen (L), jotta seuraava pinottava osa (keskiosa alaosan pÃ¤Ã¤lle, ylÃ¤osa keskiosan pÃ¤Ã¤lle) lepÃ¤Ã¤ oikealla korkeudella; kuljetuksen aikana laatikko ulottuu vain nostoakseliin (pÃ¤Ã¤n 3 m ylitys on pelkkÃ¤Ã¤ mallia).
- **VarajÃ¤rjestelmÃ¤**: jos mikÃ¤Ã¤n 8:sta kokeillusta tyÃ¶maasta ei mahdu tandemkaistalle, `setupSuoritus` kokeilee uudelleen ilman tornin tandemia (pystynostot kuten ennen; `PLR.tdmFall`, viesti "tandemnoston pitkÃ¤ kaista ei mahtunutâ€¦"). **55 m:n myllyssÃ¤ (r 16 m) tandemia ei oteta kÃ¤yttÃ¶Ã¶n**: 16 m:n sÃ¤teellÃ¤ kehÃ¤llÃ¤ ei ole tilaa (kulma-alue âˆ’178â€¦âˆ’5Â° / 8â€¦75Â°, osat valmiiksi ahtaasti pakattu, minD 4,7 m) â€“ tehtÃ¤vÃ¤kuvaus kertoo tÃ¤mÃ¤n.
- **Tiedostot**: src/69-zsuoritus.js (plrMkTowerLying, plrTdmFix, plrTdmMl/Create/Upd rad/tower-haarat, spot() rad, setupSuoritus varajÃ¤rjestelmÃ¤, plrArrive-viesti), src/69-nostosuunnittelu.js (tandem-liput + tehtÃ¤vÃ¤kuvaukset), test/plr_smoke.js (layout-tulosteeseen tdm/tdmFall). Varmuuskopio game3\_backup_src_1615.
- **Ei vielÃ¤ tehty**: tandem 55 m:n myllyn osille (vaatii tiiviimmÃ¤n sijoittelun tai suuremman sÃ¤teen), tandem tornin ylÃ¤osalle / katalyyttisÃ¤iliÃ¶lle, apunosturin valinta pelaajalle, kolme lapaa 55/80 m:n myllyihin (ks. JONO_TILA).


## Nostosuunnittelu: "Suorita nosto 3D:ssÃ¤" = automaattinen esimerkkisimulaatio (17.12. ~18:40)
SuunnittelunÃ¤kymÃ¤n napit: **ðŸ— Suorita valittu nosto 3D:ssÃ¤** ja **ðŸ— Suorita koko tyÃ¶ 3D:ssÃ¤** kÃ¤ynnistÃ¤vÃ¤t nyt AUTOMAATTISEN simulaation: selain ajaa noston itse suunnitellulla kokoonpanolla (siirto tyÃ¶maalle, tukijalat, koukku kuorman pÃ¤Ã¤lle, kiinnitys, hidas nosto irti, kÃ¤Ã¤ntÃ¶ ja puomin sÃ¤Ã¤tÃ¶ kohteeseen, lasku, irrotus, asentajat kiinnittÃ¤vÃ¤t; tandemnostossa kallistus + apukÃ¶yden irrotus). Pelaajan oma ajo on erillisissÃ¤ napeissa **ðŸ•¹ Aja itse: valittu nosto / koko tyÃ¶** (ennen tehty tapa).
- Toteutus: src/69-zsimu.js (SIMA). Autopilotti kirjoittaa samoihin ohjainakseleihin kuin pelaaja (craneInput() palauttaa SIMA.inp), joten LICCON, taulukkorajat, BM-tÃ¶rmÃ¤ystarkistus ja pehmeÃ¤ kÃ¤ynnistys/pysÃ¤ytys pÃ¤tevÃ¤t. Liikkeet: kiihtyvyysrajoitettu (m/sÂ², pienempi pitkÃ¤llÃ¤ kÃ¶ydellÃ¤) -> taakka ei heilu; kÃ¤Ã¤ntÃ¶ + sÃ¤de samanaikaisesti, vinssi omalla nopeusprofiilillaan; pehmeÃ¤ lasku (nopeus laskee korkeuden mukana). Ei-pyÃ¶reÃ¤n osan suunta pidetÃ¤Ã¤n puomiin nÃ¤hden samana (K/L), roottorin/lavan kÃ¤Ã¤nnÃ¶s heti irti maasta. Reitti kuljetukseen: napakoordinaattiruudukon leveyshaku (supportAt = telineet ja muut osat) kiertÃ¤Ã¤ esteet, koska kÃ¤rjen korkeus rajoittaa kuljetuskorkeutta.
- Ohjaimet (ruudun ylÃ¤reuna): â¸ tauko/â–¶ jatka, Ã—1/Ã—2/Ã—4 nopeus, â­ ohita vaihe (koukku/kuorma suoraan kohdalle; asentajien vaiheet nopeutetaan), ðŸŽ¥ elokuvakamera (seuraa kuormaa, vaihtaa kuvakulmaa vaiheen mukaan) / oma kamera, â¹ Lopeta Â· aja itse (autopilotti irti, ohjaus pelaajalle), ðŸ“ Suunnitteluun. Paneeli nÃ¤yttÃ¤Ã¤ nosto n/N, vaiheen, kuormituksen, sÃ¤teen, puomikulman, kÃ¤Ã¤nnÃ¶n (0â€“359Â°), kuorman ja vÃ¤lin puomiin.
- Keltaisella/rajalla olevalla suunnitelmalla simulaatio pysÃ¤htyy kohtaan jossa raja ylittyy (ylikuorma â‰¥ 100 %, taakka osuu puomiin, sÃ¤de taulukon rajan ulkopuolella, vaihe ei etene) ja kertoo syyn; punaisella ei voi suorittaa.
- PisteitÃ¤, mitaleita eikÃ¤ pistetaulua ei lasketa esimerkkisuorituksesta (pisteet palautetaan lopussa).
- Testit: test/plr_smoke.js:n rinnalla autopilottia ajetaan TA.plr.from(all,true) + TA.sim(); TA.sima = tila (st, log, halt, fin).
- Rajaukset: varajÃ¤rjestelmÃ¤ â€“ jos taakan ja puomin vÃ¤li jÃ¤Ã¤ kuljetuksessa liian pieneksi tai osa ei asetu toleranssiin, taakka siirretÃ¤Ã¤n kerralla kohteen ylÃ¤puolelle / paikalleen (simaPlace). Apunosturin valinta/tandem-ohjaus ei ole pelaajan kÃ¤sissÃ¤. Edelleen auki: yksityiskohtaisempi elokuvakamera (lÃ¤hikuvat koukusta), nopeusasetus 'Ohita vaihe' vain koukku-/kuljetusvaiheisiin.

## Nostosuunnittelu: automaattisen simulaation jatko (17.12. ~21:15)
Kohta 0 jatko (apuagentti, varmuuskopio `_backup_src_2035`). Muutokset: `src/69-zsimu.js`, `60-crane.js`, `69-zsuoritus.js`, `69-nostosuunnittelu.js`.
- **(a) Tuuli80 koko tyÃ¶ (6 nostoa) ajettu loppuun** automaattisimulaatiolla (alaosa + keskiosa tandem, naselli ~99 %, napa, lapa; ~1700 s simulaatioaikaa). PysÃ¤hdyksen syy oli BM-ajastin: lasku kohteeseen kasvattaa vÃ¤liÃ¤ puomiin, joten etenevÃ¤ lasku ei enÃ¤Ã¤ kerrytÃ¤ "taakka osuu puomiin" -ajastinta. LisÃ¤ksi: ylikuorma (>= 100 %) pysÃ¤yttÃ¤Ã¤ vasta kun se kestÃ¤Ã¤ yli 2,5 s (taulukon ylimmÃ¤llÃ¤ rajalla 99 %:n heiluntapiikit eivÃ¤t pysÃ¤ytÃ¤); kuljetuksen **etenemisvahti** (jos matka kohteeseen ei lyhene 25 s:ssa, taakka siirretÃ¤Ã¤n kohteen pÃ¤Ã¤lle kuten BM-varajÃ¤rjestelmÃ¤ssÃ¤); reitinsuunnittelu pysyy 1,8 m:n marginaalissa taulukon sÃ¤derajoista (LICCON lukitsee liikkeen rajalla -> kolonni jÃ¤i muuten hitaaksi/jumiin).
- **(e) Keltaisen suunnitelman pysÃ¤hdysselitys viittaa suoraan suunnittelun tarkistusriviin**: pysÃ¤hdysviesti + paneeli nÃ¤yttÃ¤Ã¤ "Suunnittelun tarkistusrivi: nosto X, sarake Kuorma/VÃ¤li puomiin/KÃ¤rkiâ€“tarve/KÃ¶ysi â€“ arvot (vÃ¤ri) â€“ korjausohje" sekÃ¤ 3D:n lukemat (kuormitus, vÃ¤li). Nappi "ðŸ“ Suunnitteluun (nÃ¤ytÃ¤ tarkistusrivi)" avaa suunnittelun, valitsee pysÃ¤htyneen noston ja korostaa kyseisen taulukkosolun punaisella reunalla; tandemin kallistus pysÃ¤htyy heti jos koukun korkeus ei riitÃ¤ pystyyn nostoon (kÃ¶ysi loppu).
- **(c) 'Ohita vaihe' tandem-kallistuksessa**: 1. painallus = vinssi tÃ¤ysillÃ¤, seuraavat = osa nostetaan kerralla n. 80 % jÃ¤ljellÃ¤ olevasta nostosta (kallistus ja apunosturin seuranta jatkuvat luonnollisesti loppuun, asentajat irrottavat apukÃ¶yden nopeutettuna).
- **(d) LICCON-paneeliin oma "KÃ¤Ã¤ntÃ¶"-rivi** (0â€“359Â°, 0Â° = puomi kuljetusasennossa, `licSlew()`); sama arvo simulaatiopaneelissa.
- **(f) Reitinsuunnittelu myÃ¶s tyhjÃ¤lle koukulle**: seuraavalle kuormalle ajettaessa tyhjÃ¤ koukku kiertÃ¤Ã¤ tornit, telineet ja jo asennetut osat samalla napakoordinaattihaulla (korkeus = koukun matkakorkeus - 1 m); etenemisvahti: ei etene 20 s -> suora reitti -> koukku kuorman pÃ¤Ã¤lle kerralla.
- **(b) Elokuvakamera**: lÃ¤hikuvat koukun laskeutumisesta, kiinnityksestÃ¤ ja irrotuksesta; kameran tÃ¶rmÃ¤ysvÃ¤lttÃ¶ (ei rakennuksen sisÃ¤Ã¤n / taakse: kokeillaan muita kuvakulmia, pienempi etÃ¤isyys, tarvittaessa korkeammalle); **âº Tallenna video** -nappi tallentaa kameran kuvan WebM-videoksi (MediaRecorder; tallennus loppuu napista, simulaation pÃ¤Ã¤ttyessÃ¤ tai lopetettaessa ja tiedosto latautuu `nosto-simulaatio.webm`).
- Testit: `test/_sima_full.expr.txt` (koko tyÃ¶, per-nosto aikajana), `_sima_diag*.expr.txt`, `_cfg_k7/k8/k9.json` (kolonni/reaktori/tuuli toistoajot). Huom: kolonnin automaattiajo voi pysÃ¤htyÃ¤ jos suunnitelman puomi ei yllÃ¤ pystyyn nostoon (tip < tarve) â€“ nyt selkeÃ¤ selitys.

## Nostosuunnittelu: automaattisen simulaation jatko 2 (17.12. ~23:00)
Apuagentti, varmuuskopio `_backup_src_2215`. Muutokset: `src/69-nostosuunnittelu.js`, `69-zsimu.js`, `85-cabcam.js`, `test/plan_check.mjs`.
- **(a) Tandem-osien suunnittelutarkistus realistiseksi**: tandem-osalla (kolonni, reaktori, tornin alaosa/keskiosa) tarkistusrivin "KÃ¤rki / tarve" kÃ¤yttÃ¤Ã¤ nyt suuruudeltaan isompaa kahdesta tarpeesta: pystynosto (z0 + osa + liinat + pylpyrÃ¤ + 1,5 m) ja tandem-kallistus (telineen korkeus 0,9 m + osan pituus + liinat + pylpyrÃ¤ + 1,5 m + puomin taipuma 0,8 % pituudesta). Jos kÃ¤rki ei yllÃ¤, rivi on keltainen/punainen ja viesti kertoo "Tandem-kallistus". Ei-tandem-osat ennallaan; optimit/vihreÃ¤t ratkaisut eivÃ¤t muutu (plan_check: kaikki optimit samat kuin ennen). Simulaatio tarkistaa kÃ¤rjen korkeuden jo ennen kallistuksen alkua (`simaTiltNeed`) ja pysÃ¤htyy selkeÃ¤Ã¤n selitykseen (viittaa tarkistusriviin) eikÃ¤ jÃ¤Ã¤ jumiin kallistukseen.
- **Havainto (testiympÃ¤ristÃ¶)**: kolonnin automaattiajon aiempi satunnainen pysÃ¤hdys kallistuksessa (kÃ¤rki ~31 m vs. suunnitelman 50 m) johtui testiajurista: `TA.sim()` ajettiin ennen kuin ensimmÃ¤inen piirtokuva oli vaihtanut nosturimallin 1750:ksi (vÃ¤Ã¤rÃ¤ malli, 4 teleskooppiosaa 6:n sijaan). Testit odottavat nyt `model.userData.crk==='ltm1750'`; oikeassa pelissÃ¤ piirtosilmukka vaihtaa mallin ensimmÃ¤isessÃ¤ kuvassa.
- **(b) Kuljetuksen reitti**: sÃ¤derajamarginaali 1,8 â†’ 2,5 m (`SIMA_RM`) ja radiaalinen kuljetus (`simaRadial`): jos sÃ¤de muuttuu ja vÃ¤lillÃ¤ ei ole esteitÃ¤, ensin sÃ¤de (sÃ¤teen marginaalin sisÃ¤llÃ¤), sitten kÃ¤Ã¤ntÃ¶ kaarena 20Â° vÃ¤lein.
- **(c) Kamera**: nÃ¤kÃ¶yhteys kamerasta kohteeseen tarkistetaan koko janalta (12 nÃ¤ytettÃ¤, ei vain keskipisteestÃ¤), kokeillaan useampia kulmia, ja jos kaikki ovat tukossa valitaan vÃ¤hiten tukittu ja kamera nostetaan rakennusten ylÃ¤puolelle.
- **(d) OhjaamonÃ¤kymÃ¤n LICCON**: pieneen lisÃ¤nÃ¤yttÃ¶Ã¶n (TELE-rivi) lisÃ¤tty KÃ„Ã„NTÃ– 0â€“359Â°.
- Ei tehty: videotallennus oikealla GPU:lla/Ã¤Ã¤niraidalla, kamerapolun tallennus.

## Nostosuunnittelu: automaattisen simulaation jatko 3 (17.12. ~23:50)
Apuagentti, varmuuskopio `_backup_src_2315` (vanha 16.12.-kansio nimettiin `_backup_src_2315_vanha_1612`). Muutokset: `src/60-crane.js`, `69-zsuoritus.js`, `69-zsimu.js`, `69-nostosuunnittelu.js`, `90-frame.js`, `test/plr_smoke.js`, `test/cabcam_check.js`, `test/cam_vis_check.js` (uusi).
- **(b) PylpyrÃ¤n korkeus yhtenÃ¤iseksi**: `BLOCK` (60-crane.js) on nyt `let`; suunnitelman suorituksessa (`plrOn`) se asetetaan suunnittelun pylpyrÃ¤n korkeuteen `PLN_HBH[pylpyrÃ¤n kapasiteetti]` (14 t 1,2 m â€¦ 269 t 4,2 m) ja palautetaan `plrEnd`:ssÃ¤. Koukun malli skaalataan pylpyrÃ¤n mukaan (1,05 m:n perusmalli Ã— BLOCK/1,05). Ennen 3D:ssÃ¤ oli aina 1,05 m, joten suunnittelu oli pylpyrÃ¤stÃ¤ riippuen jopa ~1,4 m varovaisempi kuin suoritus; nyt suunnittelun ja 3D:n kÃ¶ysi-/kÃ¤rkikorkeudet ovat samat (simulaation `simaTiltNeed`, reitin korkeudet ja tÃ¶rmÃ¤ystarkistus kÃ¤yttÃ¤vÃ¤t `BLOCK`:ia automaattisesti). `TA.BLOCK` nÃ¤kyy testeille.
- **(a) Apunosturi suunnitteluun (tieto)**: tandem-nostoissa (kolonni, reaktori, tornin alaosa/keskiosa) suunnittelunÃ¤kymÃ¤n huomautuskenttÃ¤ nÃ¤yttÃ¤Ã¤ `plnAuxInfo`:n: kumpi apunosturi (LTM 1095 "SyÃ¶mÃ¤hammas" / LTM 1160) riittÃ¤Ã¤ 60/40-jaolla (kuormitus ~% apunosturitaulukosta, jos ei riitÃ¤: paljonko 1750 joutuisi kantamaan), tandemin vaikeus (helppo / keskiraskas / vaativa) ja kallistuksen korkeusvara. Laskenta on sama kuin 3D:ssÃ¤ (`plrTdmHelper`, uusi `list`-parametri). Ei vaikuta pisteisiin eikÃ¤ vÃ¤reihin (optimit ennallaan). Apunosturin valinta/sijainti pelaajan pÃ¤Ã¤tettÃ¤vÃ¤ksi on yhÃ¤ tekemÃ¤ttÃ¤.
- **(c) Kameran nÃ¤kÃ¶yhteys korkeuden kanssa**: `simaBldH` lukee rakennuksen korkeuden (`MAP.battr[i][0]`) ja `simaCamBlock(x,z,fx,fz,cy,fy)` tarkistaa onko rakennuksen katto janan (kamera â†’ kohde) ylÃ¤puolella: matala rakennus ei enÃ¤Ã¤ estÃ¤ kuvaa, korkea estÃ¤Ã¤. Jos kaikki kuvakulmat ovat tukossa, kamera nostetaan katon ylÃ¤puolelle ja sitten 6 m kerrallaan kunnes nÃ¤kÃ¶yhteys on vapaa. Testi: `test/cam_vis_check.js` (`CVT.run()`).
- **(e) Testit yhtenÃ¤isiksi**: `PLT.auto(tehtÃ¤vÃ¤,{all,ms,cfg,sel})` (plr_smoke.js) odottaa mallin vaihtumista 1750:ksi (`crk`) ennen `TA.sim`-ajoa; `cabcam_check`:in kuvakaappaus ohitetaan jos ajuri ei ole `cdp2.mjs` (`shotBinding`).
- Ei tehty (jatko): radiaalinen kuljetus esteiden kierron reitille (napakoordinaattireitti ennallaan), videotallennus oikealla GPU:lla/Ã¤Ã¤niraidalla, kamerapolun tallennus uudelleentoistoa varten, apunosturin valinta/sijainti pelaajalle.

## Nostosuunnittelu: automaattisen simulaation jatko 4 (18.12. ~00:40)
Apuagentti, varmuuskopio `_backup_src_0015` (vanha 16.12.-kansio nimettiin `_backup_src_0015_vanha_1812`). Muutokset: `src/60-crane.js`, `69-zsuoritus.js`, `69-nostosuunnittelu.js`, `90-frame.js`, `test/_cfg_z*.json` (uudet testit).
- **(f) tuuli80 koko tyÃ¶ (6/6) ajettu kerran kokonaan automaattisimulaatiolla** ennen muutoksia (Raahe, `test/_sima_full2.expr.txt`, jatko 3:n BLOCK-pituudella): fin = true, ei pysÃ¤hdystÃ¤, 6/6 nostoa, ~1770 s simulaatioaikaa (189 s seinÃ¤kelloa), nostojen alku simulaatioajassa 0 / 226 / 538 / 790 / 1078 / 1398 s, suurin kuormitus 99,4 % (nasellin nosto). Korjattavaa pysÃ¤hdystÃ¤ ei lÃ¶ytynyt. Ajo tehdÃ¤Ã¤n taustaprosessina (node test/cdp.mjs ... 260) ja luetaan tulostiedostosta alle 120 s:n komennoilla.
- **(g) Koukun malli isolle pylpyrÃ¤lle**: `hkSet(korkeus, kÃ¤ydet)` (60-crane.js). Korkeus = BLOCK, mutta leveys kasvaa vain hitaasti (0,42 m x (1 + 0,5 x (korkeus/1,05 - 1))), sivulevyt, rullat rinnakkain yhdellÃ¤ akselilla (rullia = ceil(kÃ¤ydet/2), max 6), poikittaispalkki, kaula ja koukku omassa mittakaavassaan (ei enÃ¤Ã¤ koko mallin tasaista venytystÃ¤). KÃ¤ydet (max 12) piirretÃ¤Ã¤n omina kÃ¶ysinÃ¤Ã¤n puomin kÃ¤rjestÃ¤ rullille (`hkFallsUpd`; yhden kÃ¤yden kÃ¶ysi on ennallaan). Suunnitelman suoritus asettaa mallin (plrOn: `hkSet(BLOCK, kÃ¤ydet)`) ja palauttaa perusmallin plrEnd:ssÃ¤. Testit: `TA.hookInfo()`, `TA.hkSet(h,n)`; kuvakaappaukset `test/shots/z5_a.png` (95 t, 6 kÃ¤yttÃ¤) ja `z5_b.png` (12 kÃ¤yttÃ¤).
- **(a') Apunosturin valinta pelaajalle**: suunnittelunÃ¤kymÃ¤n uusi valinta "Apunosturi (tandem-nostot)" (nÃ¤kyy vain tehtÃ¤vissÃ¤ joissa on tandem-nosto): Automaattinen / LTM 1095 "SyÃ¶mÃ¤hammas" / LTM 1160 (`cfg.aux`). Valinta siirtyy 3D:hen (`PLR.auxPref` -> `plrTdmHelper(...,pref)`): valittu apunosturi ajetaan, ja jos se ei riitÃ¤ 60/40-jaolla (taulukon 80 % raja), pÃ¤Ã¤koukun osuus kasvaa (esim. kolonni + LTM 1095: 1750 kantaa ~79 %). HuomautuskenttÃ¤ nÃ¤yttÃ¤Ã¤ valinnan, molempien apunosturien kuormituksen ja tandemin vaikeuden.
- **Tandemin vaikeus pisteisiin (kevyesti)**: `plnScoreFull` = `plnScore` + `plnAuxAdj`: tandem-nosto keskiraskas +10 p, vaativa +20 p (jos nosto ei ole punainen), pelaajan valitsema apunosturi joka ei riitÃ¤ vaikka toinen riittÃ¤isi -30 p / nosto. `plnScore` ja optimit ovat ennallaan (`plan_check`: kaikki OK); lisÃ¤ys nÃ¤kyy "Arvioi kokoonpano" -tekstissÃ¤ ja menee myÃ¶s "Aja itse" -bonukseen (0,4 x suunnitelman pisteet).
- Ei tehty (jatko): apunosturin SIJAINNIN valinta (sijoittelu valitsee edelleen), (c') kamerapolun tallennus uudelleentoistoa varten ja videotallennus oikealla GPU:lla/Ã¤Ã¤nellÃ¤, (d) radiaalinen kuljetus esteiden kierrossa.

## Nostosuunnittelu: automaattisen simulaation jatko 5 (18.12. ~02:00)
Apuagentti, varmuuskopio `_backup_src_0115` (vanha 17.12.-kansio nimettiin `_backup_src_0115_vanha_1812`). Muutokset: `src/60-crane.js`, `69-kolonni.js`, `69-zsimu.js`, `69-zsuoritus.js`, `69-nostosuunnittelu.js`, `test/_expr_a*.txt` (uudet testit).
- **(a″) Apunosturin SIJAINTI pelaajan päätettäväksi**: suunnittelunäkymän tandem-osioon (kolonni, reaktori, tornin alaosa/keskiosa) uusi rivi "Apunosturin paikka": kylki (oletuskylki / vastakkainen), etäisyys osan kyljestä (lähellä 3,4 m / normaali 4,9 m / kaukana 8 m) ja paikka pituussuunnassa (jalan puolella / keskellä / nostoakselin puolella); cfg.apSd / apDs / apAl. Geometria `plrAuxGeom(a,R,pos)`: apunosturi seisoo nostoakselista p:n päässä jalan suuntaan ja d:n päässä sivussa; etäisyys jalan nostokorviin kallistuksen alussa on hypot(a−p, d) ja pystyssä hypot(p, d), joten apunosturin työsäde rH on näistä suurempi (oletus p = a/2, d = R + 4,9 -> sama kuin ennen; keskellä on säde pienin, esim. kolonni 18,7 m / lähellä 18,2 m / kaukana 20,0 m / jalan tai akselin puolella 24,7 m). Sama laskenta suunnittelussa (`plnAuxCalc(R,aux,cfg)`: kantavuus, vaikeus, huomautuskenttä näyttää paikan ja työsäteen) ja 3D:ssä (`plrTdmCreate`: apunosturi asetetaan valittuun paikkaan, `K.auxPos`). 3D tarkistaa paikan vapauden (`plrAuxFree`: ei rakennusta, vettä, estettä tai rinnettä apunosturin 8 × 8 m alalla); jos paikka ei ole vapaa, apunosturi asetetaan oletuspaikkaan ja ilmoitus kertoo syyn.
- **Tandem-pisteiden hienosäätö**: vaikeus (helppo / keskiraskas / vaativa) lasketaan nyt valitulla paikalla; jos valittu paikka tekee tandemista vaikeamman kuin oletuspaikka, vaikeusbonusta (+10 / +20 p) ei makseta huonommasta paikasta (ei voi hakea pisteitä huonolla paikalla) ja lisäksi −10 p / vaikeustaso (`plnAuxAdj`). Sama tai parempi paikka: bonus valitun paikan vaikeuden mukaan. Oletusvalinnoilla pisteet ja optimit ovat ennallaan (plan_check KAIKKI OK).
- **(c′) Kamerapolun tallennus uudelleentoistoa varten**: elokuvakameran paikka ja kohde tallennetaan 0,25 s välein (simulaatioaika, pyöristys 1 cm) muistiin; simulaation päättyessä, pysähtyessä tai lopetettaessa polku talletetaan selaimen localStorageen (`nosturi_kamerapolku_v1`, max 6000 pistettä). Paneelin uudet napit: **🎞 Kamerapolku: uusi (tallentuu) / toistetaan tallennettu** (uusi ajo seuraa tallennettua polkua simulaatioajan mukaan; polun päätyttyä elokuvakamera jatkaa, toiston aikana ei ylikirjoiteta polkua), **💾 Tallenna kamerapolku** (nosturi-kamerapolku.json) ja **📂 Lataa kamerapolku** (JSON takaisin). Testit: `TA.simaFn.cam/cpSave/cpLoad/cpAt`, `TA.sima.camRec / camSaved`.
- **(d) Radiaalinen kuljetus myös esteiden kierrossa**: `simaPath` hakee reitin napakoordinaattiruudukossa kuten ennenkin, mutta yksinkertaistus tehdään nyt NAPAKOORDINAATTI-avaruudessa: jana (säde, kulma) -avaruudessa on nosturin luonnollinen liike (kääntö + säteen muutos), säde pysyy päätepisteiden välillä (ei oikaise sisäkautta LICCON-säderajalle) ja kaarelle lisätään välipisteitä 0,3 rad välein; suora Cartesian-jana vain jos napareitti ei ole vapaa. Suora reitti kun este ei ole tiellä on edelleen `simaRadial` (ensin säde, sitten kääntö). Myös tyhjän koukun reitti seuraavalle kuormalle on nyt radiaalinen (`simaRadial(…,cY)`). Tilasto `SIMA.pstat` (calls/polar/straight/direct, minR/maxR).
- **(g′) Koukun mallin hienosäätö**: (1) **kuormaliinojen kiinnitys koukun alla**: liinat lähtevät koukun kitaan ripustetusta pääsilmukasta (rengas, koko kuorman painon mukaan) ja päättyvät kuorman nostokorviin kiinnitettyihin punaisiin sakkeleihin (`craneObj.mlink`, `craneObj.shk`); (2) **käysien reeving**: koukkulohko käännetään puomin atsimuuttiin (rullien akselit kohtisuoraan puomin tasoon), käydet kulkevat lohkon rullilta (vasen/oikea tangentti) puomin kärjen kärkirullille puomin tason suuntaisina; kärjessä uusi kärkirullapää (`hkTipMake`: n kärkirullaa, sivulevyt, kuolleenpään kiila); (3) **apunosturin koukku**: sama koukkulohko (`hkMakeBlock(1,35 m, 4 käyttä)`: 2 rullaa, kaula, koukku), 4 käyttä kärkirullille, pääsilmukka + kaksi sakkelia nostokorvissa (kolonnin/tornin apuköysi). `hkMakeBlock` on yhteinen malli pääkoukulle ja apunosturille. Kuvakaappaukset `test/shots/a4_hook.png`, `a5_tip.png`, `a6_aux.png`.
- Ei tehty (jatko): apunosturin paikan valinta suoraan karttanäkymässä (nyt valikot), kamerapolun ja simulaation täysi toisto (vain kamera toistuu; kuorma/koukku ajetaan uudelleen simulaatiolla), kamerapolun editointi, lohkon kuolleenpään köysi ja kärkirullien pariutus (käydet nyt rullapari kerrallaan), liinojen painon mukaan valittu sakkelin koko tarkemmin.
