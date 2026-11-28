# Copilot Chat som hjælp til skemalægning i TimeEdit

Her ligger instruktioner, som får Copilot Chat til at hjælpe med typiske
skemalægningsopgaver i VIA. Copilot læser dit materiale (Word, Excel, PDF, mails)
og laver en importfil, som du kan læse ind i TimeEdit DataManager. Du skal ikke
kunne programmere.

## Opgaver

| Nr. | Opgave | Fil |
|---|---|---|
| 1 | Undervisernes reservationer (forskningsdage, kurser, faste fridage) | [01_underviserreservationer.md](opgaver/01_underviserreservationer.md) |
| 2 | Helligdage og klemdage som blokering for alle hold og undervisere | [02_helligdage_og_blokeringer.md](opgaver/02_helligdage_og_blokeringer.md) |
| 3 | Et færdigt skema fra et dokument, fx et forberedelseskursus | [03_fast_skema_fra_dokument.md](opgaver/03_fast_skema_fra_dokument.md) |
| 4 | Bestillinger uden tidspunkt fra en planlægning i Excel | [04_bestillinger_uden_tidspunkt.md](opgaver/04_bestillinger_uden_tidspunkt.md) |
| 5 | Møderækker for en gruppe undervisere | [05_moederaekker.md](opgaver/05_moederaekker.md) |
| 6 | Tjek en importfil, før du importerer den | [06_tjek_importfil.md](opgaver/06_tjek_importfil.md) |
| 7 | Sammenlign TE med en plan og find det, der mangler | [07_sammenlign_med_te.md](opgaver/07_sammenlign_med_te.md) |
| 8 | Links til skemaer for mange hold, undervisere eller lokaler på én gang (skemageneratoren) | [08_hent_skemaer_med_skemageneratoren.md](opgaver/08_hent_skemaer_med_skemageneratoren.md) |

[grundregler.md](grundregler.md) er de fælles regler for importfiler og skal
altid med (undtagen til opgave 8, hvor der ikke laves en importfil). [skabeloner.md](skabeloner.md) fortæller, hvilke importskabeloner du
skal have i DataManager.

## Det skal du have klar

1. **Instruktionerne:** `grundregler.md` og filen for din opgave. Hent dem her
   fra siden (åbn filen, og klik på download-knappen, "Download raw file").
2. **Din importskabelon** fra DataManager (en CSV-fil). Se
   [skabeloner.md](skabeloner.md).
3. **En opslagsliste** over TE-objekter med ext-id. Eksportér dem fra TE Admin
   (én objekttype ad gangen), og saml dem i ét Excel-ark med kolonnerne navn,
   ext-id og type (gerne også uddannelse, lokation og startdato). Tag kun din egen
   uddannelses hold, undervisere, fag og lokaler med samt de aktiviteter, du
   bruger. En lille liste giver færre fejl end en med alle VIA's objekter.
4. **Dit materiale**, fx Word-dokumentet med skemaet eller Excel-arket med
   reservationerne.

## Sådan gør du i Copilot Chat

1. Åbn Copilot Chat i Edge eller Chrome, og log ind med din VIA-konto.
   Tjek, at du er i arbejdstilstand ("Work"), så dine filer bliver i VIA.
2. Start en ny chat for hver opgave.
3. Upload filerne (klik på **+** eller papirclipsen ved tekstfeltet):
   `grundregler.md`, opgavefilen, skabelonen, opslagslisten og dit materiale.
4. Skriv fx:

   > Læs grundregler.md og 01_underviserreservationer.md, og følg dem. Lav en
   > importfil til TimeEdit ud fra reservationer_F2027.xlsx. Perioden er uge 5 til
   > uge 26 i 2027. Start med din tolkning, og stil dine spørgsmål samlet.

5. Svar på Copilots spørgsmål, og gennemgå tolkningen. **Det er det vigtigste
   trin.** Ret det, der er forkert, før Copilot laver filen.
6. Bed om filen. Kan Copilot ikke give dig en fil til download, så kopiér
   indholdet af kodeblokken ind i Notesblok, og gem som `.csv` med kodning UTF-8.
   **Åbn og gem ikke filen i Excel**, før du har importeret den. Excel ødelægger
   formatet.
7. Bed evt. Copilot om at tjekke filen med opgave 6 i en ny chat.
8. **Importér først 2-3 linjer som test** i DataManager. Ser de rigtige ud i TE,
   så importér resten.

## Gode råd

- Copilot gætter, hvis noget er uklart. Bed den spørge i stedet: "Gæt ikke. Spørg
  mig, hvis du er i tvivl."
- Bed Copilot om at tælle: "Hvor mange reservationer har du fundet, og hvor mange
  rækker er der i filen?"
- Lange filer bliver nogle gange afkortet. Tjek, at sidste række er med. Lav
  hellere filen for én måned ad gangen.
- Skriv dine egne regler ned (fx "hele dagen er 8:15-15:30 hos os"), og upload
  dem næste gang sammen med instruktionerne.
- Del ikke personlige oplysninger (sygdom, private forhold) med Copilot, og skriv
  dem aldrig i TE.

## Hjælp og rettelser

Kontakt TE-supporten (Thomas, THBE), hvis noget ikke virker, eller hvis du har en opgave, der
burde have sin egen instruktion. Vedligeholdelse af filerne er beskrevet i
[VEDLIGEHOLDELSE.md](VEDLIGEHOLDELSE.md).
