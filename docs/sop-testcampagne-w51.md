# SOP testcampagne W51

Vastgelegd op 15 december 2026. Status: campagne, ad sets en advertenties staan aan; de ad sets starten op 16 december 2026 om 00:00 Nederlandse tijd. Dag 1 van de test is 16 december.

## 1. Opzet

- Account: hoofdaccount (1429115185245447), aparte campagne naast de lopende campagnes.
- Campagne: `MM | W51 CREATIVE TEST | CBO €300`, id 120253020487220541. Doel aankopen, €300 per dag op campagneniveau, 7 tot 10 dagen.
- Ad set Engels: Verenigde Staten + Verenigd Koninkrijk, 11 advertenties, id 120253022189610541.
- Ad set DACH: Duitsland + Oostenrijk, 4 advertenties, minimaal €90 per dag (30%), id 120253022189910541. Het minimum is via de koppeling ingesteld met de waarde 90; Meta weigerde 9000 als hoger dan het campagnebudget, wat erop wijst dat de waarde in hele euro's wordt gelezen. Het bedrag is niet terug te lezen via de koppeling: in Ads Manager controleren dat er €90 staat.
- Vervangen ad sets: 120253020488590541 en 120253020489320541 (naam begint met `ZZ OUD`). Meta laat de starttijd van een bestaande ad set niet aanpassen, daarom zijn de ad sets opnieuw aangemaakt met een geplande start. De oude ad sets en hun 15 advertenties blijven gepauzeerd en mogen niet aan.
- Doelgroep: mannen en vrouwen vanaf 25 jaar, hard ingesteld. Advantage+ doelgroep staat uit, zodat Meta niet naar jongeren onder 25 kan uitwijken. De leeftijdsgrens geldt voor beide geslachten, dus vrouwen van 18 tot en met 24 vallen ook af (€329 uitgaven in twee maanden).
- Plaatsingen: Facebook feed, Stories en Reels; Instagram feed, Stories en Reels. Gelijk aan de andere campagnes in het account. Geen Audience Network, Messenger, rechterkolom of zoekresultaten.
- Formaat: één afbeelding per advertentie. 4:5 in de feeds, 9:16 in Stories en Reels.
- Automatische bewerkingen van Meta staan uit: muziek, animatie, tekst over het beeld, beeld uitbreiden, achtergrond genereren, helderheid en contrast, tekstvarianten, vertaling, automatische omzetting naar carrousel of collectie, catalogusproducten, sitelinks, opmerkingen onder de advertentie, en vertoning naast andere adverteerders.
- Pixel 887729633860515, gebeurtenis aankoop. UTM: `utm_campaign=w51_creative_test`, `utm_content=<advertentienaam>`.

Onderbouwing doelgroep (hoofdaccount, 13 oktober t/m 14 december):

| Groep | Uitgegeven | Aankopen | ROAS | Per aankoop |
|---|---|---|---|---|
| Mannen 18-24 | €6.113 | 55 | 1,52 | €111 |
| Mannen 25-34 | €19.046 | 161 | 2,09 | €118 |
| Mannen 35-44 | €17.490 | 140 | 1,99 | €125 |
| Mannen 45-54 | €12.599 | 105 | 2,03 | €120 |
| Mannen 55-64 | €11.045 | 79 | 1,74 | €140 |
| Mannen 65+ | €5.619 | 47 | 1,81 | €120 |
| Vrouwen, alle leeftijden | €12.051 | 83 | 1,96 | €145 |

Mannen van 18 tot en met 24 zijn duidelijk de zwakste groep. Vrouwen zitten over het hele account op een vergelijkbare ROAS als mannen, met 18% hogere kosten per aankoop; dit zijn cijfers over alle advertenties samen. Besluit 15 december: vrouwen gaan mee in de test. Bij de conclusie de uitslag ook per geslacht en leeftijd bekijken.

## 2. Bestemmingen

| Code | Bestemming | URL |
|---|---|---|
| PDP | Productpagina Milano Cashmere Lounge Set, beige | `/products/milano-cashmere-lounge-set-beige` |
| COL | Collectiepagina Cashmere Sets (13 actieve sets) | `/collections/autumn-in-cashmere` |

Duitse advertenties krijgen dezelfde paden met `/de` ervoor.

Onderbouwing uit Shopify, laatste 60 dagen, sessies die op de pagina binnenkwamen:

| Pagina | Sessies | In winkelwagen | Afgerekend |
|---|---|---|---|
| Productpagina Lounge Set beige | 3.671 | 297 (8,1%) | 18 (0,49%) |
| Collectie Cashmere Sets (`autumn-in-cashmere`) | 2.013 | 161 (8,0%) | 7 (0,35%) |
| Collectie Cashmere (`cashmere`, 87 producten) | 1.014 | 52 (5,1%) | 6 (0,59%) |
| Collectie `cashmere-sets` (tweede pagina met dezelfde titel) | 306 | 11 (3,6%) | 0 |
| Collectie The Bestsellers | 858 | 40 (4,7%) | 0 |
| Productpagina Lounge Set zwart | 1.437 | 116 (8,1%) | 4 (0,28%) |

De Lounge Set beige is ook het best verkopende product: €30.633 omzet en 189 bestellingen in 60 dagen. De aantallen afgerekende sessies per pagina zijn klein, dus het verschil tussen de collectiepagina's is een richting en geen bewijs. De keuze voor `autumn-in-cashmere` rust op het aantal sessies en het percentage winkelwagen.

## 3. Advertenties, tekst en bestemming

Teksthoeken:

- **R** Reismoment: de situatie waarin je het set draagt.
- **P** Productfeiten: wat het set is.
- **K** Kort: één korte regel.
- **Z** Zekerheid: verzending, retour en maatkeuze voorop.
- **V** Vraag: opent met een vraag.

### Ad set Engels (VS + VK)

| Ad | Product | Hoek | Primaire tekst | Kop | Naar |
|---|---|---|---|---|---|
| D01 | Lounge Set beige | R | One set for the flight, the hotel and the morning after. The Milano Cashmere Lounge Set in beige. | One set for the whole trip | PDP |
| A18 | Lounge Set, vier kleuren | Z | Top and bottom sized separately, with 30-day returns if the fit is not right. The Milano Cashmere Lounge Set in beige, gray, navy or black. Free worldwide shipping. | One set. Four colours. | PDP |
| D07 | Lounge Set, vier kleuren | V | Beige, gray, navy or black: which one is yours? The Milano Cashmere Lounge Set, with top and bottom sized separately. | Which colour is yours? | PDP |
| A17 | Lounge Set zwart | P | Stand collar, full-length zip, drawstring waist and a ribbed ankle cuff. The Milano Cashmere Lounge Set in black, with top and bottom sized separately. | The black one | COL |
| A19 | Lounge Set navy | R | Packing list: one Milano Cashmere Lounge Set, two white tees, sunglasses. That covers most of the trip. | Pack one set. Wear it all trip. | COL |
| A01 | Two-Tone Set dark mocha | P | A contrast-stripe knitted jacket and a matching drawstring bottom, in a soft cashmere blend. The Milano Knitted Two-Tone Cashmere Set in dark mocha. | The Two-Tone Set in dark mocha | COL |
| D02 | Two-Tone Set dark mocha | R | Airport at six, hotel by noon, dinner at eight. The Milano Knitted Two-Tone Cashmere Set handles all three. | The set you travel in | COL |
| A05 | Two-Tone Set zwart | V | Black set, cream stripe. What else does a travel wardrobe need? The Milano Knitted Two-Tone Cashmere Set, in a soft cashmere blend. | The Two-Tone Set, in black | COL |
| A06 | Two-Tone Set zwart | K | Travel day, sorted. | Milano Knitted Two-Tone Cashmere Set | COL |
| A12 | Morbido Relaxed Set grijs | Z | Free worldwide shipping and 30-day returns on the Milano Cashmere Morbido Relaxed Set. Zip hoodie, wide straight leg, soft cashmere blend. | Relaxed, by design | COL |
| A13 | Morbido Relaxed Set grijs | K | Zip hoodie. Wide straight leg. Done. | Milano Cashmere Morbido Relaxed Set | COL |

### Ad set DACH (Duitsland + Oostenrijk)

| Ad | Product | Hoek | Primaire tekst | Kop | Naar |
|---|---|---|---|---|---|
| A23 | Lounge Set zwart | R | Anziehen, losfahren. Das Milano Cashmere Lounge Set in Schwarz für die Fahrt, den Flug und den Abend danach. | Anziehen. Losfahren. | COL |
| A20 | Knitted Cashmere Set champagne | K | Bitte nicht stören. | Milano Knitted Cashmere Set | COL |
| D09 | Knitted Cashmere Set champagne | Z | 30 Tage Rückgabe, falls es nicht passt, und kostenloser Versand weltweit. Das Milano Knitted Cashmere Set in Champagne aus weichem Cashmere-Mix. | Nicht billig. Aus gutem Grund. | COL |
| D10 | Morbido Relaxed Set grijs | P | Kapuzenjacke mit Reißverschluss, weites gerades Bein, weicher Cashmere-Mix. Das Milano Cashmere Morbido Relaxed Set in Grau. | Das Morbido Relaxed Set | COL |

Knop: "Shop now" en "Jetzt einkaufen". De Duitse teksten moeten nog door een moedertaalspreker worden nagelezen.

## 4. Naamgeving

Elke advertentie krijgt de hoek en de bestemming in de naam, zodat de uitslag per hoek en per bestemming is op te tellen:

`W51T_<ad>_<concept>_<EN|DE>_C-<hoek>_LP-<PDP|COL>`

Voorbeeld: `W51T_A17_BLACK-MARBLE_EN_C-P_LP-COL`.

## 5. Beslisregels tijdens de test

- Na €80 uitgegeven zonder één keer in winkelwagen: uit.
- Na €250 uitgegeven zonder aankoop: uit.
- Winnaar: minimaal 3 aankopen met een ROAS van 2 of hoger. Winnaars gaan naar de schaalcampagne.
- Een uitgezette advertentie wordt vervangen door de volgende uit de voorraad, met een hoek die in de ad set nog het minst voorkomt.

## 6. Conclusie na 7 tot 10 dagen

De conclusie wordt op drie niveaus getrokken, altijd per ad set apart (Engels en DACH niet bij elkaar optellen).

1. **Per advertentie:** uitgaven, klikratio, in winkelwagen, aankopen, kosten per aankoop, ROAS. Uitslag volgens de beslisregels.
2. **Per teksthoek (R, P, K, Z, V):** tel uitgaven, aankopen en omzet van alle advertenties met dezelfde hoek op en vergelijk kosten per aankoop en ROAS. Kijk daarnaast naar klikratio en percentage winkelwagen, omdat die eerder genoeg aantallen hebben dan aankopen.
3. **Per bestemming (PDP of COL):** zelfde optelling. Vergelijk in Shopify ook het percentage winkelwagen en afgerekend van de twee pagina's over de testperiode.

Grenzen aan wat de eerste ronde bewijst:

- Elke advertentie heeft één tekst. Hoek en beeld lopen dus door elkaar. Een hoek die wint, is een aanwijzing.
- De bestemming PDP hangt vast aan de Lounge Set. Een verschil tussen PDP en COL kan ook aan het product liggen.
- Een hoek of bestemming telt pas mee in de conclusie vanaf ongeveer 10 aankopen of €750 uitgaven in die groep. Daaronder is de uitkomst "nog niet te zeggen".

Bevestiging in ronde 2:

- Neem de 2 beste advertenties en zet elk met de 2 beste hoeken en de slechtste hoek naast elkaar. Zelfde beeld, andere tekst. Pas dan staat vast welke hoek werkt.
- Zet de beste advertentie die naar COL gaat ook één keer naar de eigen productpagina, en de beste Lounge-advertentie één keer naar COL. Zo is de bestemming los van het product te beoordelen.
- Leg de uitkomst vast in `docs/creative-insights.md`.
