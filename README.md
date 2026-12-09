# 2 voor 12 – stamkaarten

Flashcards om te stampen voor 2 voor 12. De kaarten komen uit `stamlijsten.xlsx`;
de webpagina (`index.html`) leest die spreadsheet in.

## Wat zit erin

| Bestand | Wat |
|---|---|
| `index.html` | De flashcard-pagina |
| `stamlijsten.xlsx` | Alle lijsten (één tabblad per lijst) + Uitleg + Opzoektips |
| `img/` | Hier kun je eigen plaatjes neerzetten |

## Lijsten aanpassen

Open `stamlijsten.xlsx` in Excel. Per tabblad: `Prio`, `Vraag` (kort), `Voorleesvraag` (uitgebreid,
zoals de presentator hem voorleest), `Antwoord` (altijd één woord of naam), `Extra`, `Afbeelding`, `Wiki`, `Al gevraagd`. Rijen toevoegen of een nieuw tabblad met dezelfde
kolommen maken mag: de pagina pakt het automatisch op.

**Plaatjes**, in deze volgorde:
1. Kolom `Afbeelding` – een webadres van een plaatje, of `img/bestandsnaam.jpg` voor een eigen plaatje in de map `img/`.
2. Kolom `Wiki` – titel van een Wikipedia-artikel; de pagina haalt dan zelf het plaatje op
   (eerst Nederlandse, dan Engelse Wikipedia). Met een `?` ervoor wordt er gezocht. Met een `!` ervoor
   wordt alleen een sfeerbeeld over dat onderwerp gezocht (gebruikt bij Literatuur en Sport, zodat titel of auteur niet in beeld komen).
3. Bij films slaat de pagina de poster over en zoekt hij foto's van opnames, acteurs of locaties
   (echte filmstills zijn meestal auteursrechtelijk beschermd en staan niet op Wikipedia).
4. Anders zoekt de pagina een plaatje op Wikimedia Commons. Klopt het niet, klik dan op
   **Ander plaatje**, of vul de kolom `Afbeelding` in.

## Online zetten met GitHub Pages (gratis, ~5 minuten)

1. Log in op [github.com](https://github.com) (of maak een gratis account).
2. Klik rechtsboven op **+ → New repository**. Naam bijvoorbeeld `stampen`, kies **Public**, klik **Create repository**.
3. Klik op **uploading an existing file** en sleep `index.html`, `stamlijsten.xlsx`
   (en eventueel de map `img`) erin. Klik **Commit changes**.
4. Ga naar **Settings → Pages**. Kies bij *Branch* `main` en map `/ (root)`, klik **Save**.
5. Na een minuut staat de site op `https://<jouw-gebruikersnaam>.github.io/stampen/`.
   Deel die link met je teamgenoten; werkt ook op de telefoon.

Spreadsheet bijgewerkt? Upload `stamlijsten.xlsx` opnieuw (stap 3) en ververs de pagina.

Let op: met een gratis account is een Pages-site openbaar (de link is niet geheim).

## Lokaal openen

Dubbelklik je `index.html`, dan gebruikt de pagina een ingebouwde kopie van de lijsten. Heb je de spreadsheet aangepast, kies hem dan op de pagina bij "Aangepaste spreadsheet?". Online (GitHub Pages) leest de pagina altijd zelf de nieuwste `stamlijsten.xlsx`.

## Aflevering spelen

Een complete ronde zoals in de uitzending: 12 vragen (waarvan één paardensprong of taartpuzzel), waarvan de beginletters samen een nieuw 12-letterwoord vormen.
Onderwerpen en moeilijkheid volgen de verdeling uit de 87 teamrondes van S25–S26 (veel geschiedenis en natuur, actualiteit van de laatste vijf jaar, één puzzel, en vraag 12 is altijd een muziekvraag). Bij namen telt alleen de achternaam.

In de keuzelijst staan twee groepen: **Nieuwe vragen** (Aflevering 1-10, zelf geschreven) en **Samengesteld uit echte uitzendvragen** (Samengesteld 1-10). De samengestelde afleveringen bestaan uit 110 echte vragen uit S25-S26, opnieuw gecombineerd tot nieuwe 12-letterwoorden; elke vraag komt maar één keer voor, en geen antwoord overlapt met de nieuwe afleveringen. Na afloop zie je per vraag uit welke uitzending hij komt.

1. **Antwoordfase** – typ het antwoord (vink *twijfel* aan als je het niet zeker weet) of kies **Die zoeken we op**. Je ziet niet of een antwoord goed is. De klok telt alleen op.
2. **Opzoekstraat** – daarna komen de bewaarde vragen én de antwoorden met *twijfel* één voor één terug. Bij een twijfel staat jullie antwoord al ingevuld: zoek het op en pas het aan, of kies *Houd ons antwoord*. Pas hier zie je in welke boeken het antwoord staat. Vraag herlezen en het boek pakken is gratis: de klok loopt alleen tussen **Start** en **Stop** (er klinkt een bel bij Stop). Opzoeken kost €1 per 2 seconden. Een puzzel heeft in de antwoordfase 30 seconden; lukt het niet, dan gaat hij vanzelf naar de opzoekstraat. Daar loopt de klok meteen.
3. **12-letterwoord** – begint vanzelf, met 2 minuten. Tik een letter aan om hem te kopen (€10).

Elke gespeelde aflevering wordt bewaard (de laatste 60, in je browser). Onder *Aflevering spelen* staat het overzicht **Eerdere resultaten**: tik op een regel om het eindscherm terug te lezen. Daar zie je ook in welke volgorde je de letters van het 12-letterwoord kocht (genummerd bij de letters, plus een lijstje met per aankoop de vraag, de plek in het woord en het moment), en welke woorden je eerder fout probeerde.

Na afloop zie je (tik op een regel om de hele vraag open te klappen) de eindscore (€500 − opzoeken − letters + €10 per goed antwoord uit je hoofd + bonus), de tijden en per vraag het juiste antwoord. Rekent de computer een goed antwoord fout (andere spelling), tik dan op de regel.

## Puzzels oefenen

Op het beginscherm staan vier oefenspellen:

- **Paardensprong** – 30 seconden; 8 letters in een 3×3-raster; lees het woord met paardensprongen (begin en richting onbekend).
- **Taartpuzzel** – 30 seconden; 9 stukken, één ontbreekt; typ de ontbrekende letter of het hele woord.
- **12-letterwoord** – je hebt 2 minuten (de klok bovenin klopt steeds harder naarmate de tijd opraakt). Boven staan de 12 antwoorden van het team, per vraag: zeker, onzeker (oranje, 50% kans fout) of leeg
  (donkergrijs met streepje). Tik een antwoord aan: de letter komt op de juiste plek in het oplossingswoord; een fout of leeg antwoord wordt
  daar een **?**. Typ het woord (IJ telt als één letter). *Koop letter* onthult een vakje. Kies onderaan van hoeveel tot hoeveel
  lege en onzekere antwoorden (elk 0-6) er per ronde zijn; de pagina kiest daartussen een willekeurig aantal.
  Met *Zoals in de uitzendingen* volgt het aantal foute antwoorden de echte verdeling uit 87 teamrondes
  (0 fout 36%, 1: 30%, 2: 14%, 3: 11%, 4: 7%, 5: 2%); er komen evenveel onzekere-maar-goede antwoorden bij, leeg is zeldzaam. Na afloop zie je welke onzekere antwoorden klopten.

- **Uitzendingen naspelen** – de 87 echte 12-letterwoorden uit S25-S26, met precies de letters die het team had, op de plek van de vraag
  (ook foute letters; een streepje = geen antwoord). Tik een vakje aan om die letter te kopen: goed antwoord = de letter op zijn plek, fout = een streepje.
  Na afloop zie je welke antwoorden fout waren, hoeveel letters het team in de uitzending kocht, welke en in welke volgorde
  (naast jouw eigen volgorde), en of ze het woord raadden. De volgorde staat in `roundsData` als `v` (vraagnummers, vanaf 0).
  Kies bij *Ronde* een vaste ronde of *Willekeurig* (eerst de rondes die je nog niet gespeeld hebt).
  De gekochte letters en hun volgorde zijn uit de transcripties gehaald; bij een paar rommelige rondes kan er één naast zitten.

Bij de paardensprong en de taartpuzzel kies je met *Richting* of je willekeurig, alleen met de klok mee of alleen tegen de klok in oefent.

Met *Alleen woorden uit de uitzendingen* oefen je alleen met woorden die echt in 2 voor 12 voorkwamen
(45 paardensprongen, 37 taartpuzzels, 86 twaalfletterwoorden); anders komen er extra woorden bij
(in totaal 539 paardensprongen en 567 taartpuzzels).

## Bediening

- Kies bij *Vraag* tussen de voorgelezen (uitgebreide) of de korte vraag.
- De luidsprekerknop leest de vraag hardop voor (Nederlandse computerstem); of zet *Vraag automatisch voorlezen* aan.
- Klik op de vraag of op **Toon antwoord** (of druk **spatie**) om het antwoord te zien.
- **→** / *Wist ik* en **←** / *Nog niet*. Kaarten die je niet wist gaan achteraan de stapel en komen pas terug als je alle andere kaarten hebt gehad.
- Heb je alle kaarten van een ronde gezien, dan meldt de site dat; met **Opnieuw** (of Enter) worden de kaarten die je nog niet wist geschud en ga je verder. Ken je alles, dan schudt **Opnieuw** alle kaarten weer.
- Op elke kaart staat hoe vaak je hem al gezien hebt (*nieuw*, *2e keer*, …). Dat wordt in je browser bewaard.
- De voortgang wordt per apparaat en per browser bewaard. Met **wis** naast een lijst wis je alleen die lijst; onder de spellen staan de scores met per spel een **wis**-knop (ook in het spel zelf: *wis score*). *Alle voortgang wissen* wist alles. Wissen vraagt steeds om een tweede klik.
- *Bladeren met plaatjes* laat alle kaarten van je selectie in één overzicht zien.
