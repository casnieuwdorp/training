# Training

Een mobiele, offline trainings- en voedingstracker als één los HTML-bestand. Geen build, geen framework, geen backend. Je opent `index.html` en alles draait lokaal in de browser, met je data opgeslagen op het apparaat zelf.

Blok 3 (vanaf 28 december 2026): cut naar ~90 kg. 3x full body (rond een uur, extra sets voor chest, abs en schouders) afgewisseld met 3 runs, zondag rust. Loopschema: 8 weken op tijd (rustig di, intervallen do, lange run za).

## Inhoud van de repo

| Bestand | App | Omschrijving |
|---|---|---|
| `index.html` | **Training** | Hoofd-app. Amber thema, 3x full body + 3 runs, progressie-coach, cut-macro's (2.900 kcal, loopdag 3.100). |
| `fit-app.html` | **Fit** | Losse tweede app. Roze thema, Pilates/Upper/Core/Hyrox/Billen en Benen. Eigen opslag en lagere macro's. |
| `75/` | **75 Hard** | 75 dagen challenge vanaf 1 januari 2027: 8 dagpunten (7 in het weekend), weekgemiddelde en backupcode. Eigen opslag (`cas75_v1`). |

De twee apps staan los van elkaar: ze gebruiken een eigen opslagsleutel, dus hun data loopt niet door elkaar.

## Snel starten

Geen installatie nodig.

1. Open `index.html` in een mobiele browser (Safari of Chrome).
2. Optioneel: "Zet op beginscherm" voor een fullscreen, app-achtige ervaring. De app is als PWA geconfigureerd (standalone, eigen titel en statusbalkkleur).
3. Begin met loggen. Alles wordt automatisch lokaal bewaard.

## Functies

### Training
- Chest, abs en schouders zijn focus: 19 chest-sets en 13 ab-sets per week, chest altijd als eerste oefening.
- Dagtabs, opent op vandaag. Weeknummer van het blok en een tijdschatting per krachtsessie (doel 45 tot 60 min) bovenin.
- **Progressie-coach per oefening:** double progression (alle sets op de bovenkant van de range → gewicht omhoog), opbouwfase voor squat en RDL (+5 kg/week tot 100 en 115 kg), fases voor dips en pull-ups (eigen gewicht → met gewicht als alle sets op 8 zitten). Het voorgestelde gewicht staat als placeholder in het veld; afvinken zonder invoer neemt het voorstel over.
- Chest-oefeningen: 6 weken geen e1RM-progressie → seintje om een variatie te kiezen.
- "Laatste keer" zoekt over alle dagen heen, dus historie blijft bewaard als een oefening van dag wisselt.
- 2 tot 4 sets per oefening, rond het uur. Supersets alleen op dezelfde plek (drukke gym). Warming-up per krachtdag, chest-sets deze week.
- Deloadbanner elke 6 weken.
- Runs: minuten, km, gemiddelde hartslag, automatisch tempo, de sessie van die week uit het 8-wekenschema (`RUN_PLAN`) en een waarschuwing als een rustige run boven HR 158 zat (max HR ~200). Plus het vinkje voor de zone 2-check.

### Dashboard
- Gewicht: 7-daags gemiddelde met cut-advies (0,3 tot 0,8 kg eraf per week, anders 150 kcal erbij of eraf). Doel ~90 kg. Eén meting per dag.
- Doelen eind maart: bench 80 x 8, incline Smith 80 x 8, low-incline DB 32 x 10, squat 110 x 6, pull-ups 3 x 10 met eigen gewicht.
- Chest-volume per week (laatste 6 weken), zone 2-tempo-grafiek met de 7:00-lijn, laatste runs.
- **Backup:** exporteer als JSON (deelmenu op iPhone) en importeer weer. Herinnering na 7 dagen zonder backup.
- **Automatische backup:** koppel op het dashboard een privé GitHub-repo met een fine-grained token (alleen Contents: read/write op die ene repo). Elke wijziging wordt na 15 sec opgeslagen in `data/latest.json`, en elke week krijgt een eigen bestand `data/weeks/week-JJJJ-MM-DD.json`. Het token staat alleen lokaal op het apparaat (sleutel `gym_sync`) en gaat nooit mee in exports. Openbare repo's worden geweigerd.

### Voeding
- Doel per dag: 2.900 kcal (P205 K335 V70), loopdag 3.100 kcal (P205 K380 V70).
- Dagcijfer, waarbij eiwit en calorieën het zwaarst wegen.
- Consistentie: gemiddelde afwijking van je calorie-doel over de laatste 7 gelogde dagen.

### Progressie
- Grafiek per oefening op e1RM (gewicht en reps samen), of reps voor eigen-gewicht-oefeningen.
- Laatste sessie per workout: gedane vs geplande sets.

## Trainingsschema

| Dag | Sessie |
|---|---|
| Ma | Full body A: incline Smith press, cable fly, pull-ups zwaar, squat, ab wheel, lateral raise, calf raise |
| Di | Rustige run |
| Wo | Full body B: bench, dips, pull-ups makkelijk, RDL, back extension, hanging leg raise, knee raise met draai, lateral raise |
| Do | Intervallen, 4 x 4 min |
| Vr | Full body C: low-incline DB press, low-to-high fly, barbell row om en om met staande shoulder press, Bulgarian split squat, cable crunch, woodchop, schouders en armen |
| Za | Lange run, van 45 naar 75 min |
| Zo | Rust |

## Techniek

- Eén `index.html`, vanilla JavaScript, geen externe libraries (alleen het lettertype DM Sans via Google Fonts).
- Persistentie via `localStorage`. De Training-app gebruikt sleutel `gym_v3` (ongewijzigd, bestaande logs blijven staan), de Fit-app gebruikt `fit_v1`.
- Datums in lokale tijd (niet UTC).
- Grafieken zijn handgemaakte inline-SVG, dus zonder chart-library.
- Mobiel-eerst, donker thema, maximale breedte 480 px, amber accent (`#C8873A`).
- Screen Wake Lock API om het scherm aan te houden tijdens een sessie.

## Data en privacy

Alle data staat uitsluitend lokaal in de browser van het apparaat. Er gaat niets naar een server. Dat betekent ook: wis je je browsergegevens of gebruik je een ander apparaat, dan begint de log opnieuw. Daarom zit er een export/import-functie in op het dashboard. Maak elke week een backup.

## Aanpassen

- Het schema staat bovenin het script in `SCHEMA`. Per oefening: `id`, `block`, `name`, `sets`, `min`/`max` (reprange), `rest`, `start` (startgewicht), `inc` (stap), optioneel `rampTo`, `mode` (`bw` of `core`), `chest`, `ss` (superset), `fromWeek`, `alias` (oude id's voor historie).
- Macro's: `MACROS_LIFT` en `MACROS_RUN`. Doelgewicht: `GOAL_BW`. Blokstart: `PROGRAM_START`. Loopschema: `RUN_PLAN` (per week [intervallen, rustig, lang] met titel, uitleg en km). 12-wekendoelen: `GOALS`.
