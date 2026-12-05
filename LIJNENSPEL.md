# Lijnenspel Eric — installaties en geluid

Vijf interactieve canvas-installaties voor smartphone, plus een galerij. Statische
HTML/JS, geen buildstap, elk deel is één bestand `index.html`.

| Deel | Map | Onderwerp | Geluid |
|---|---|---|---|
| 1 | `lijnenspel-Eric-deel-1/` | Stippenraster met oranje lijnen en aantrekkingspunten | meebewegende soundscape |
| 2 | `lijnenspel-Eric-deel-2/` | Wolken, energie, bliksem, schokgolven, rustig uitdovende wolken | weergeluiden + rustig vibrato |
| 3 | `lijnenspel-Eric-deel-3/` | Gegolfde horizontale lijnen met interferentie | soundscape |
| 4 | `lijnenspel-Eric-deel-4/` | Verkleurende stippen, patronen, dunne rode lijnen | soundscape, reageert op aanraken/vegen |
| 5 | `lijnenspel-Eric-deel-5/` | Stippen die uitvergroten en vervagen, kosmisch | kosmische soundscape |
| – | `galerij/` | “Interactieve kunst installaties”: donkere kunstgalerij met opening (stippenveld dat naar een lichtpunt wordt gezogen, volgt vinger/muis) en vijf werken aan de wand met beschrijvende teksten | – |

## URL-parameters

- `?seed=N` — vaste startwaarde voor het toeval (mulberry32), reproduceerbaar.
- `?test=1` — maakt de audio-analyser beschikbaar als `window.__an` (voor metingen).
- `?fragiel=1` — deel 2 en 4: wolken spatten snel uit elkaar (testmodus).

## Geluid: werking

- Geluid start pas na een tik op **Start met geluid** (browsers eisen een gebaar);
  **Start zonder geluid** laat het stil. Een knop rechtsboven zet het geluid aan/uit.
- Alles is Web Audio, gesynthetiseerd; geen audiobestanden.
- Pauzeert (`suspend`) als het tabblad verborgen is.

### Ontwerpregels (geleerd uit klachten over kraken en tikken in deel 5)

| Oorzaak | Maatregel |
|---|---|
| Telefoonluidsprekers geven niets onder ~100 Hz weer; die energie veroorzaakt vervorming/kraak | hoogdoorlaatfilter vóór de compressor (90 Hz; in deel 2 120 Hz), drone ≥ 110 Hz; gemeten aandeel < 100 Hz ≈ 1–2 % |
| Ruislus met sprong aan het lusuiteinde | naadloze lus: einde kruisvloeit naar begin, `loopEnd` ingekort |
| Zware convolver-galm | lichte galm met terugkoppelend delay en laagdoorlaat |
| Parameter-automatie elke frame | updates begrensd (~10 Hz algemeen, stemmen ~5–30 Hz) |
| Te korte aanzetten van tonen | aanzet ≥ 20–30 ms; bij ruis in deel 2 knal-aanzet 45 ms |
| Te veel gelijktijdige stemmen | maximaal ~24 tegelijk |
| Piekjes/clipping | compressor + vaste uitgangsversterking; hoofdvolume 0,5–0,6; piek gemeten < 0,45, geen clipping |
| Hoofdthread-belasting | 30 fps-begrenzing, `latencyHint: 'playback'`, getekende objecten in groepen |

Deze maatregelen zijn doorgevoerd in deel 5 en daarna in deel 1, 3 en 4.

### Deel 1
Soundscape die meebeweegt met de gebeurtenissen op het scherm: stemmen volgen de
punten, toonhoogte en stereopositie volgen de positie, ruis en drone volgen de
spanning en veegsnelheid.
Op verzoek zijn de losse **tonen** verwijderd: klokjes bij het verschijnen en
verdwijnen van aantrekkingspunten, tonen bij aanraken en vegen, de glinsterende
sterretjes en de stijgende spanningstoon. Daarna bleken de **stemmen** die de punten volgden nog als hoge, stijgende en dalende
tonen hoorbaar; die zijn vervangen door gefilterde ruis (bandpass, lage Q) waarvan de
kleur en stereopositie de positie volgen. Er blijft alleen een vaste dronebrom
(110/165/220 Hz, alleen de filterhelderheid varieert) plus ruis over; geen enkele
stemtoon verandert nog van toonhoogte. Piek 0,31, geen clipping, 0 % onder 100 Hz
(headless Chromium).

Windvolume (deel 1): `energy` = 0,4 × spanning + 0,3 × aantal oranje lijnen (÷ 300,
max 1) + 0,2 × kracht van de aantrekkingspunten + veegsnelheid, max 1. Volume =
0,003 + energy × (0,012 + 0,05 × vlaag) + 0,06 × vegen; de filterfrequentie stijgt
mee en wisselt met de vlagen (zelfde vlagenformule als deel 2). Veel patroon op het
scherm = hoorbaar meer wind, een rustig scherm = bijna stil. Piek 0,31, geen
clipping.

### Deel 2 — geschiedenis van de soundscape
Verzoek: *rustig vibrato, behalve als alles uit elkaar spat.*

1. **Eerste versie:** per wolk een zuivere sinusstem op een pentatonische toonladder
   (hoogte volgt de wolk, helderder bij meer lading), gedeeld vibrato van 4,6 Hz
   (± 10 cent), drone, ruisbed en klokjes bij gebeurtenissen.
   Bij uit elkaar spatten verdwijnt het rustige vibrato (`burstHeat` en het aandeel
   wolken in de uiteenspat-toestand) en neemt een snelle, wilde trilling (~9,7 Hz,
   tot ~95 cent) het over.
2. **Feedback: “te gepolijst voor het weer dat je ziet”.** Alle muzikale tonen
   (klokjes, pings, akkoorden) vervangen door ruwe weergeluiden:
   - bliksem: korte scherpe knal + donder uit 3–5 ongelijke rollen, later bij grotere
     afstand tussen bron en doel;
   - schokgolf: luchtstoot met lage dreun; treffer: doffe bonk;
   - uit elkaar spatten: knal, zware donder, lange zwiep;
   - wolkstem: lage, ruwe zaagtandbrom met per wolk een afwijkende stemming
     (vibrato blijft werken), niet meer op een toonladder.
3. **Feedback: wind te hard en gelijkmatig; kraken bij ontploffing.** Wind is nu een
   lage basis met lange windstiltes en felle vlagen (som van drie trage sinussen,
   daarna macht 2,2); ontploffing en bliksem ruim een derde tot de helft zachter,
   zachtere knal (laagdoorlaat 1,8 kHz i.p.v. 3,2 kHz), compressor strakker
   (drempel −24 dB, verhouding 6:1), hoofdvolume 0,5.
4. **Feedback: kraken in het allerlaatste deel van de explosie.** Staarten lopen
   langer en zachter uit: exponentieel tot 0,002, dan lineair naar 0; bronnen
   spelen na de uitloop nog even door voordat ze stoppen; donderfilter eindigt op
   260 Hz; galmterugkoppeling 0,4. **Status:** oorzaak niet vastgesteld; de ingreep
   is een aanname (abrupt afkappen). Mogelijke andere oorzaak: drukte op de
   hoofdthread bij het opnieuw opbouwen van een wolk — niet gemeten.
5. **Feedback: onnatuurlijke stilte na de explosie.** De zachtere uitloop (stap 4)
   liet het geluid aan het eind te abrupt wegvallen. Nu volgt na de klap een
   “nawerking”: twee verre, zachtere donderrollen na ca. 3–5 s en 7–10 s, en een
   windbed dat ca. 10 s langzaam wegtrekt (`afterHeat`, tijdconstante ~10 s; wind-
   basis iets hoger, 0,003). Piek 0,29 bij `?fragiel=1`, 0,9 % onder 100 Hz.
   Hoe natuurlijk het klinkt moet op een telefoon beoordeeld worden.
6. **Feedback: vlak voor het einde van de explosie een stuk zonder geluid.** Oorzaak:
   de donderrollen hadden een exponentiële uitloop die het grootste deel van de tijd
   onhoorbaar zacht was. Nu lineaire uitloop (45 % op halve lengte, 10 % op 90 %, dan
   naar 0), rollen overlappen meer en er komen drie verre rollen (na ca. 2–3, 4,5–6
   en 7,5–9,5 s). Gemeten over 40 s met `?fragiel=1` (RMS per 250 ms): geen enkel
   moment stil; het laagste niveau tijdens uiteenspatten is ca. 2× de rust-achtergrond.
7. **Windvolume volgt de zichtbare energie (deel 2).** `energy` = 0,55 × gemiddelde
   lading + 0,3 × aantal bliksems (max 3) + 0,2 × aantal schokgolven (max 2) +
   1,2 × flits + uiteenspat-heftigheid, begrensd op 1. Windvolume = 0,002 +
   energy × (0,008 + 0,035 × vlaag) + nawerking; de filterfrequentie stijgt mee.
   Bij rust is de wind bijna weg, bij bliksem, schokgolven en uiteenspatten wordt hij
   duidelijk luider.
8. **Wolken doven rustig uit in plaats van uit elkaar te spatten.** Genoeg treffers
   (`hits ≥ limit`) starten nog steeds het einde van een wolk, maar nu zonder flits,
   schokgolf en wegvliegende stippen: de wolk vervaagt in 5 s (voorheen 3 s) en er
   verschijnt later elders een nieuwe. Geluid: een zachte lage luchtzucht (5 s) met
   een heel zachte verre rol, geen knal. Omdat er niets meer uit elkaar spat is
   `chaos` altijd 0: het vibrato blijft altijd rustig en de wilde trilling is
   uitgeschakeld. Punten 2–6 hierboven (explosie-geluid en nawerking) zijn daarmee
   niet meer van toepassing op deel 2; ze blijven staan als geschiedenis.

### Metingen (headless Chromium, Playwright)
Deel 2, `?seed=5` en `?fragiel=1`: geen scriptfouten, geen clipping,
piek 0,15 resp. 0,30, 1,6 % van de energie onder 100 Hz. Hoe het *klinkt* is niet
automatisch te meten; dat is alleen op een echte telefoon te beoordelen. De gemeten
hoofdthread-belasting (~99 %) in headless Chromium komt door software-rendering en
zegt weinig over een telefoon.

## Publiceren

- Website: branch `main` van `appsbeheerder/barcodehammer-app` (GitHub Pages).
- De bron staat ook in de private repo `appsbeheerder/barcodehammer`, map `docs/`;
  publiceer met `publiceer-website.ps1`. Wijzigingen alleen hier raken kwijt.
- Live controleren kan vanuit deze sessie niet (proxy blokkeert de site).
