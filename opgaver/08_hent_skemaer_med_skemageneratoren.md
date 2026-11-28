# Opgave 8: Hent skemaer for mange objekter med skemageneratoren

Denne fil er til Copilot. Den bruges alene (`grundregler.md` er ikke nødvendig,
fordi der ikke laves en importfil).

## Formål

Skemalæggeren vil se eller hente skemaet for mange hold, undervisere eller
lokaler på én gang, fx alle undervisningslokaler på en adresse for et helt
semester, som grundlag for skemalægning eller til opgave 7. I stedet for at søge
objekterne frem ét ad gangen i TE Viewer laver du færdige links (URL'er) til TE's
skemagenerator ud fra objekternes ext-id'er. Skemalæggeren klikker på linkene i
sin browser, hvor hun eller han i forvejen er logget ind i TE.

Du laver kun links. Du henter ikke selv noget fra TE, og du skal ikke bede om
skemalæggerens login.

## Det skal skemalæggeren uploade eller skrive

1. Denne fil.
2. **En opslagsliste med ext-id'er.** Den kan hentes på
   `https://lokalestatistik.via.dk/datamanager` (Excel eller CSV). Den skal have
   kolonner for navn, ext-id og type, gerne også lokation og uddannelse.
3. **Hvilke objekter:** en liste med navne (hold, initialer, lokaler) eller en
   beskrivelse, fx "alle lokaler på Hedeager 2 undtagen grupperum".
4. **Perioden:** fra-dato og til-dato.

## URL'ens opbygning

```
https://cloud.timeedit.net/ucvia/web/4/s.html?sid=<side>&object=<ext-id>&type=<type>&object=<ext-id>&type=<type>&startdate=ååååmmdd&enddate=ååååmmdd
```

- `ucvia/web/4` er VIA's adresse for skemalæggere. Ret den ikke.
- `s.html` viser skemaet i browseren.
- `sid` er sidens ID og bestemmer, hvilke kolonner skemaet har. Spørg
  skemalæggeren, hvilken side hun eller han plejer at bruge (står som `sid=` i
  adressen, når et skema er åbent i TE). Ved man det ikke, så brug `sid=3`, og
  sig at det kan ændres.
- `object=<ext-id>&type=<type>` gentages for hvert objekt, **højst 15 par pr.
  URL**. Har skemalæggeren flere objekter, så del dem i grupper på højst 15 og
  lav én URL pr. gruppe.
- `type` er TE's engelske typenavn:

  | Type i opslagslisten | `type=` |
  |---|---|
  | Hold | `studentclass` |
  | Underviser | `teacher` |
  | Lokale | `room` |
  | Fag | `course` |
  | Aktivitet | `activity` |

  Alle objekter i samme URL behøver ikke have samme type, men det er lettest at
  læse, hvis de har.
- `startdate` og `enddate` skrives `ååååmmdd`, fx `20270208`.
- Tilføj `&l=da`, så skemaet og kolonnenavnene er på dansk.
- Ext-id'er kopieres tegn for tegn. Indeholder et ext-id mellemrum eller
  specialtegn (æ, ø, å, &), så URL-kod det (fx mellemrum som `%20`).

## Sådan gør du

1. Find objekterne i opslagslisten. Slå op på både navn og type. Findes et navn
   ikke, eller findes det flere gange med samme type, så spørg (brug lokation,
   uddannelse og startdato til at skelne). Gæt aldrig.
2. Er objekterne givet som en beskrivelse (fx "alle lokaler på Hedeager 2 uden
   grupperum"), så vis listen over de objekter, du har valgt, med antal, og bed
   skemalæggeren godkende den, før du laver links.
3. Del objekterne i grupper på højst 15, gerne efter type og i alfabetisk
   orden.
4. Vis en tabel med én række pr. gruppe: gruppens nummer, objekternes navne og
   URL'en som et klikbart link.
5. Skriv kort, hvad skemalæggeren skal gøre (se nedenfor).

## Sådan hentes skemaet som fil

- Klik på linket. Er du ikke logget ind, beder TE om login (VIA-konto, evt.
  to-faktor). Åbn linket igen bagefter, hvis du ikke kommer tilbage til skemaet.
- Brug skemasidens egen knap til at hente skemaet som fil (CSV/Excel), hvis
  siden har en. Gentag for hver gruppe.
- Skal udtrækkene samles til én fil, så upload dem til Copilot og bed om at få
  dem samlet: behold titellinjerne fra den første fil, én overskriftslinje (den,
  der starter med `Startdato`), og alle bookinger fra alle filer. En booking,
  der står i flere filer (fx med hold fra to grupper), skal kun med én gang.
- Pas på: TE skriver et mellemrum efter hvert komma, også foran anførselstegn
  (`08.02.2027, 09:00, "BA26SA-2, BA26SB-2", MKM`). Mellemrummet skal ignoreres,
  ellers bliver cellen med flere hold delt, og kolonnerne forskubbes. Tjek at
  hver række har dato og tid i de fire første kolonner.

## Eksempel

Skemalæggeren skriver: "Lav links til skemaet for lokalerne 24.26 UV, 34.08 UV,
44.31 UV og 14.24 UV og underviser JOTH fra 8. februar til 2. juli 2027. Vi
bruger sid 3."

Opslagslisten har bl.a.:

| navn | ext-id | type |
|---|---|---|
| 24.26 UV | room_55 | Lokale |
| 34.08 UV | room_77 | Lokale |
| 44.31 UV | room_96 | Lokale |
| 14.24 UV | room_23 | Lokale |
| JOTH | teacher_2407 | Underviser |

Resultat (5 objekter, så én URL er nok):

```
https://cloud.timeedit.net/ucvia/web/4/s.html?sid=3&object=room_55&type=room&object=room_77&type=room&object=room_96&type=room&object=room_23&type=room&object=teacher_2407&type=teacher&startdate=20270208&enddate=20270702&l=da
```

Med 77 lokaler bliver det 6 URL'er (5 med 15 lokaler og 1 med 2).

## Bemærk

- Siden "Skemageneratoren" under Admin i TE kan kun ses af administratorer, men
  de færdige links virker for alle skemalæggere med adgang til TE. Henvis ikke
  til admin-siden.
- Et skema med mange objekter over et helt semester kan være langsomt at åbne.
  Tag en kortere periode eller færre objekter pr. URL, hvis det går for langsomt.
- Vil skemalæggeren gemme linkene, så foreslå at sætte dem som bogmærker eller i
  et dokument. De kan genbruges; kun datoerne skal rettes til et nyt semester.
