# Skabeloner: hvad skal de indeholde?

Denne fil er både til skemalæggere og til Copilot. Hver skemalægger laver sine
egne importskabeloner i TE DataManager. Copilot læser skabelonen og finder selv
kolonnerne (se "Sådan læses en skabelon" i `grundregler.md`). Skabelonen skal
bare have de kolonner, opgaven har brug for.

> Trin-for-trin-vejledning til at oprette og eksportere en skabelon i
> DataManager mangler endnu. Spørg Thomas.

## To grundtyper

Kolonne 1 (hovedobjekt) og kolonne 2 (aktivitetstype) bestemmer, hvad skabelonen
kan bruges til. Lav som minimum disse to:

| Skabelon | Kolonne 1 | Kolonne 2 | Bruges til |
|---|---|---|---|
| **Hold** | Hold (`studentclass`) | Fag (`course`) | undervisning, faste skemaer, blokering af hold |
| **Underviser** | Underviser (`teacher`) | Aktivitet (`activity`) | reservationer, møder, blokering af undervisere |

Hold og undervisere kan ikke stå som hovedobjekt i samme fil. Derfor to skabeloner.

## Kolonner, der bør være med

Ud over kolonne 1 og 2:

- **Uge** og **varighed** (altid krævet af TE).
- **Ugedag** og **starttid**. De bruges, når bestillingen skal ligge på et fast
  tidspunkt (reservationer, møder, helligdage, faste skemaer). De kan bare stå
  tomme, når skemalæggeren selv vil placere bestillingen.
- **Ekstra objektkolonner** for de typer, der kan være flere af: Hold,
  Underviser, Fag, Aktivitet, Lokale (og evt. Gruppe og Holdgruppe). Uden en
  ekstra Hold-kolonne kan én bestilling ikke have to hold.
- **Kommentar**, **Intern kommentar** og et **infofelt** (fx `my_info`) til
  ønsker som campus eller lokaletype.

## Hvilken skabelon til hvilken opgave

| Opgave | Skabelon | Ugedag og starttid |
|---|---|---|
| 1 Undervisernes reservationer | Underviser | ja |
| 2 Helligdage og blokeringer | Hold **og** Underviser (to filer) | ja |
| 3 Fast skema fra et dokument | Hold | ja |
| 4 Bestillinger uden tidspunkt | Hold | nej (kolonnerne må gerne findes) |
| 5 Møderækker | Underviser | ja |
| 6 Tjek en importfil | den skabelon, filen er lavet med | - |
| 7 Sammenlign med TE | ingen (bruger et udtræk fra TE Viewer) | - |

## Eksempel

Bioanalytikeruddannelsens to skabeloner står i `grundregler.md` under
"Eksempler på skabeloner". De kan bruges som forlæg.
