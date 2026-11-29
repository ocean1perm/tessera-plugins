# Spoetnik-spraakassistent

Praat vanaf het scherm met Assist van Home Assistant. Het scherm luistert zelf naar het Russische wekwoord
**«Спутник»** en stuurt pas daarna wat je zegt naar Home Assistant; het antwoord komt uit de speaker van het scherm.

Spraak naar tekst, het gesprek en tekst naar spraak zijn wat je Home Assistant voor Assist gebruikt: zijn eigen
gespreksagent met Whisper en Piper, Home Assistant Cloud, of een AI zoals OpenAI of Claude. Het scherm is een
spraaksatelliet in Home Assistant, in het gebied dat je het geeft.

Dit is de spraakassistent met een eigen wekwoord en een eigen tegel van 2 × 4: hij staat naast de gewone
Spraakassistent als `voice_assist_sputnik`, met de tegels `plugin:voice_assist_sputnik.assist` en
`plugin:voice_assist_sputnik.sputnik`.

## Wat je nodig hebt

- Een scherm met een microfoon en een speaker: een bord dat ze meebrengt (de reTerminal D1001, de Guition P4-schermen)
  of een plugin die dat doet.
- Een Assist-pipeline in Home Assistant (Instellingen, Spraakassistenten) met spraak naar tekst en tekst naar spraak.

## Instellen

1. Open in Tessera **Plugins**, kies **Spoetnik** en vink je schermen aan. Elk scherm bouwt één keer met de plugin. De
   build haalt het wekwoordmodel (`sputnik.tflite`) uit deze repository, dus ESPHome heeft dan internet nodig; het
   scherm zelf haalt niets op.
2. Open in Home Assistant het apparaat van het scherm (Instellingen, Apparaten) en kies onder **Assist-pipeline** de
   pipeline, als het niet de voorkeurspipeline is.
3. Zet een tegel op een pagina:
   - **Assistent**, elke maat van 1 × 1 tot 2 × 4: hij zegt wat de assistent doet, en een tik stelt een vraag zonder
     het wekwoord, of stopt er een.
   - **Spoetnik** van 2 × 4, zijn enige maat: terwijl de assistent wacht toont hij de afbeelding `client_connected.jpg`
     met de woorden **«Скажите «Спутник»»** boven aan de tegel; terwijl hij luistert, nadenkt of antwoordt toont hij wat
     de tegel Assistent toont. Een tik stelt een vraag, of stopt er een.
4. Optioneel: zet **Assistent** in de bovenbalk van een pagina (Bovenbalk, Toevoegen, Van plugins). Hij verschijnt
   terwijl de assistent luistert, nadenkt of antwoordt.

## Op het scherm

Houd de bovenbalk vast en open **Instellingen**, **Plugins**, **Spoetnik**:

- **Wekwoord**: of het scherm naar zijn wekzin luistert. Uit vraagt een tik op een tegel nog steeds.
- **Wekzin**: **Спутник** (de standaard), Okay Nabu, Hey Jarvis of Hey Mycroft. Het scherm herkent de zin zelf, met een
  microWakeWord-model in `components/voice_assist_sputnik/microwakeword/`: `sputnik.json` en `sputnik.tflite`. De
  woorden, de geluiden en de afbeelding staan in die map; een eigen vork kan ze vervangen.
- **Wekgeluid**: een kort geluid als het scherm begint te luisteren, na de wekzin of een tik.
- **Denkgeluid**: een zacht geluid, steeds opnieuw, zolang Home Assistant het antwoord bedenkt.
- **Popup tonen**: een popup over het scherm terwijl het luistert, nadenkt en antwoordt (aan, tenzij je hem uitzet).
  Zie hieronder.
- **Nu vragen**: stelt meteen een vraag.

De instellingen zijn ook entiteiten van het scherm in Home Assistant ("Wekwoord", "Wekzin", "Wekgeluid",
"Denkgeluid", "Popup tonen"), en de editor toont ze in de details van de plugin op het tabblad Plugins van het scherm.
De eigen **Microfoon**-schakelaar van het scherm, op een bord dat er een heeft, zet hem ook voor de assistent uit.

## De popup

Zodra het scherm zijn wekzin hoort, of je op een tegel tikt, komt er een popup over het scherm, ook als het scherm
donker of in slaap was. Ringen golven uit de microfoon terwijl het luistert, een boog draait terwijl Home Assistant
nadenkt, en daaronder komt wat het hoorde en dan het antwoord, woord voor woord zoals de speaker het zegt; een lang
antwoord toont zijn laatste regels. De popup blijft 30 seconden na het antwoord staan, zodat je het opnieuw kunt lezen.
Zijn sluitknop, een tik erop of een tik ernaast sluit hem eerder; terwijl een vraag loopt, stopt een tik op de popup
hem. Hij vraagt Tessera met plugin-API 0.18.

De woorden van het antwoord komen in één keer van Home Assistant, aan het einde van zijn antwoord: Home Assistant
stuurt een antwoord niet in stukjes naar een ESPHome-scherm terwijl het wordt geschreven. De popup toont ze in het
tempo van spreken, gelijk met de speaker.

## De tegel van 2 × 4

De tegel **Spoetnik** is 2 × 4 cellen en heeft geen andere maat. Hij vult zijn kaart met `client_connected.jpg`
terwijl de assistent wacht, en schrijft de wekzin boven aan de kaart ("Скажите «Спутник»", of wat de instelling Wekzin
zegt, "Tik om te vragen" als het wekwoord uit staat, "Home Assistant is weg" als het scherm niet verbonden is). De
afbeelding vult de kaart onder die woorden en wordt erop bijgesneden, zoals een foto een lijst vult.

Een bord zonder afbeeldingen (de CYD, de Waveshare 3,5-inch, de Hosyond 4-inch) toont dezelfde woorden boven de gewone
indeling van de assistent. De tegel vraagt een raster van vier rijen (de Guition P4-schermen); op een kleiner raster
heeft de editor er geen plaats voor.

## De afbeelding en privacy

De wekzin wordt op het scherm zelf herkend; er verlaat niets het scherm tot hij gehoord is of je op een tegel tikt.
Daarna gaat de vraag naar je Home Assistant en verder naar de spraak- en gespreksdiensten die zijn pipeline gebruikt.

De afbeelding van de tegel van 2 × 4 wordt door de Tessera-app opgehaald, niet door het scherm: uit deze repository
(`raw.githubusercontent.com`), hoogstens één keer per afbeeldingenopslag van een scherm. Daarom is de plugin **cloud**
en vraagt hij de host `raw.githubusercontent.com`; het is een vaste afbeelding van deze plugin, en er gaat niets over
jou mee. Een scherm dat het adres niet bereikt houdt de woorden boven aan de tegel en de gewone indeling van de
assistent eronder.
