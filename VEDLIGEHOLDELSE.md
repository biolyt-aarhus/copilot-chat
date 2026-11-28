# Vedligeholdelse

Til den, der vedligeholder filerne (Thomas). Skemalæggerne behøver ikke læse den.

## Opbygning

- `grundregler.md`: fælles tekniske regler (arbejdsgang, opslag, skabeloner,
  kolonneformater, levering, kontrol). Skal uploades sammen med hver opgavefil.
- `opgaver/NN_navn.md`: én fil pr. opgave. Hver fil siger, hvad der skal
  uploades, hvad Copilot skal spørge om, hvordan materialet tolkes, og har et
  gennemregnet eksempel med rigtige ext-id'er.
- `skabeloner.md`: hvad skemalæggernes egne DataManager-skabeloner skal
  indeholde. Copilot finder kolonnerne ud fra skabelonens række 2 og 3, så
  rækkefølgen og visningsnavnene må gerne variere.

Principper:

- Copilot skal altid vise sin tolkning og få den godkendt, før filen laves.
- Ingen gæt: hellere en samlet liste med spørgsmål.
- Alt, der er specifikt for én uddannelse (lektionstider, lokaler, fagnavne,
  standardtider), står som eksempel eller som et spørgsmål, ikke som en regel.
- Eksemplerne er fra bioanalytikeruddannelsen (Aarhus N) og FIF. Navne og
  ext-id'er er fra `extid.xlsx` pr. november 2026.

## Kilder

Reglerne er hentet fra DRSViewer-repoet (`claude_documentation/CLAUDE.md`,
`timeedit_bestillinger_component.md`, `FIF.md`, `skemalaegning.md`,
`bestillinger/TimeEdit_generelle_instrukser.md`,
`bestillinger/FIF_specifikke_instrukser.md`, `reservations.R`, `TE_utils.R`) og
fra de importfiler, der er afprøvet i TE (helligdage 2027, FIF forår 2027,
mødekalender F2027, reservationer fra DRS).

## Ikke afprøvet endnu

- Hvordan Copilot Chat i browseren klarer store filer (opslagslister med tusinder
  af rækker, lange TE-udtræk) og lange importfiler.
- Om Copilot kan levere en CSV-fil til download, eller om skemalæggerne altid
  skal kopiere fra en kodeblok.
- Opgave 8 (skemageneratoren): URL-formatet er fra TE's egen hjælp på admin-siden
  Skemageneratoren (højst 15 objekter pr. URL, `ucvia/web/4` gælder alle
  skemalæggere). Ikke afprøvet: hvilken `sid` der er bedst, og om skemasiden har
  en knap til at hente CSV. DRSViewer har et script, der henter og fletter
  udtrækkene automatisk (`local_scripts/hent_te_udtraek.py`).
- Opgave 4, 6 og 7 er ikke afprøvet med rigtige data. Opgave 1, 2, 3 og 5
  bygger på formater, der er importeret i TE.

## Åbne spørgsmål

- Trin-for-trin-vejledning til at oprette og eksportere en skabelon i
  DataManager (skal i `skabeloner.md`).
- Trin-for-trin til at eksportere objekter med ext-id fra TE Admin (der er et
  skærmbillede i TimeEdit-oplægget).
- Hvilke aktivitetsobjekter bør alle bruge til reservationer og blokeringer
  (`Reservation`, `Blokering`, helligdagenes navne), så det bliver ens i VIA?
- Skal helligdage for hold have et fag i kolonne 2 (som skabelon H kræver), eller
  skal der laves en hold-skabelon med aktivitet i kolonne 2, som den tidligere
  `fixed_time_classes`-skabelon?
- Grundlovsdag, juleaften og nytårsaften: lukket i hele VIA?

## Mulig næste trin: en Copilot-agent

I stedet for at skemalæggerne uploader filerne hver gang, kan man i Copilot Chat
lave en agent ("Opret agent") med `grundregler.md` som instruktion og
opgavefilerne som viden, og dele den med skemalæggerne. Agentens instruktion har
en længdegrænse, så `grundregler.md` skal muligvis forkortes. Det er ikke
afprøvet.
