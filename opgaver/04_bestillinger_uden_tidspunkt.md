# Opgave 4: Bestillinger uden tidspunkt fra en planlægning

Denne fil er til Copilot og bruges sammen med `grundregler.md`.

## Formål

Uddannelsen har en planlægning, typisk et Excel-ark, med hvilke fag hvert hold
har, hvilken underviser, hvilke uger og hvor mange lektioner (eller timer) pr.
uge. Du laver en importfil med én bestilling pr. blok, **uden ugedag og
starttid**. Skemalæggeren placerer derefter bestillingerne i TE. Fordelen er,
at hold, fag, underviser og lokale ikke skal tastes ind på hver reservation.

## Det skal skemalæggeren uploade

1. `grundregler.md` og denne fil.
2. Planlægningen (Excel, Word eller PDF).
3. Opslagslisten med hold, fag, undervisere (og evt. lokaler og aktiviteter) med
   ext-id.
4. Skemalæggerens skabelon med hold som hovedobjekt og fag som aktivitetstype
   (se `skabeloner.md`). Ugedag og starttid må gerne findes, men lades tomme.

## Det skal du spørge om, hvis det ikke fremgår

- **Lektionens længde og varighed af en blok.** Eksempel fra
  bioanalytikeruddannelsen: en lektion er 45 minutter, og der er 15 minutters
  pause mellem lektionerne, så en blok på n lektioner varer `n × 60 − 15`
  minutter (1 lektion = 0:45, 2 = 1:45, 3 = 2:45, 4 = 3:45). Andre uddannelser
  regner måske i timer. Gæt det ikke.
- **Blokstørrelse.** Hvordan deles ugens lektioner op? Fx i dobbeltlektioner:
  5 lektioner bliver til 2 + 2 + 1. Kan være forskellig fra fag til fag (fx en
  kolonne i arket, eller "laboratorieøvelser i blokke af 4").
- Hvilke uger dækker planlægningen, og hvilket år? Står der "uge 5-9", er det
  alle fem uger.
- Hvilke rækker skal ikke bestilles (fx praktik, selvstudium, eksamen, rækker
  med 0 lektioner)?
- Fag, der er fælles for flere hold (forelæsninger): skal holdene stå på samme
  bestilling?
- Skal der lokaler på (fx holdets faste lokale eller et auditorium til
  forelæsninger)? Kun lokaler, der findes i opslagslisten.
- Skal der aktivitetsobjekter på (fx `Mødepligt` på laboratorieøvelser eller
  `Campusdag`)?
- Fagoversættelse: lav en liste med fagnavnene fra planlægningen og de mulige fag
  i opslagslisten, og få den godkendt.

## Sådan bygges filen

- Én række pr. **blok**: et fag med 5 lektioner i en uge og blokstørrelse 2
  giver 3 rækker (2, 2 og 1 lektion) i den uge.
- Én uge pr. række. Et fag i uge 5-9 med samme antal lektioner hver uge giver
  altså de samme rækker for hver af de 5 uger.
- Holdets fag: holdet i kolonne 1, faget i kolonne 2, underviser(e) i
  underviserkolonnen.
- Fælles fag for flere hold: det første hold i kolonne 1 og resten i den ekstra
  holdkolonne. Er der ingen underviser i planlægningen, så spørg.
- `weekDay` og `startTime` er tomme.
- Ønsker til placering ("ikke mandag", "før øvelsen", "helst formiddag") skrives i
  infofeltet (`infoField`, ofte `my_info`). De bliver ikke til en placering.

Tolkningen (trin 2) er her en tabel pr. uge eller pr. fag med: fag, hold,
underviser, uge, lektioner i alt, blokke (fx "2+2+1"), varigheder, lokale,
ønsker. Skriv det samlede antal rækker. Det kan blive mange (hundredvis), så
tilbyd at lave filen for én uge eller én periode ad gangen. Én uge ad gangen er
også lettere at rette, hvis noget går galt ved importen.

## Eksempel

Planlægning (forår 2027, uge 7):

| Fag | Hold | Underviser | Uge | Lektioner |
|---|---|---|---|---|
| S2BioMB | BA26FA-2 | BBLA | 7 | 5 |
| S2BioMA | BA26FB-2 | MMJ | 7 | 4 |

Skemalæggeren har svaret: blokke på 2 lektioner, varighed `n × 60 − 15`
minutter, holdets faste lokale på (BA26FA-2: 34.08 UV, BA26FB-2: 32.33 UV).

Opslag: BA26FA-2 `studentclass.0481151-101`, BA26FB-2
`studentclass.0481151-102`, S2BioMB `_te_667`, S2BioMA `_te_666`, BBLA
`teacher_1588`, MMJ `teacher_3036`, 34.08 UV `room_77`, 32.33 UV `room_69`.

Importfil (skabelon H, uden header-rækker her):

```
studentclass.0481151-101,_te_667,2707,1:45,,,,,,,room_77,teacher_1588,,,,,,,,
studentclass.0481151-101,_te_667,2707,1:45,,,,,,,room_77,teacher_1588,,,,,,,,
studentclass.0481151-101,_te_667,2707,0:45,,,,,,,room_77,teacher_1588,,,,,,,,
studentclass.0481151-102,_te_666,2707,1:45,,,,,,,room_69,teacher_3036,,,,,,,,
studentclass.0481151-102,_te_666,2707,1:45,,,,,,,room_69,teacher_3036,,,,,,,,
```

## Ekstra kontrol for denne opgave

- Summen af lektionerne i blokkene er lig med lektionerne i planlægningen for
  hvert fag, hold og uge. Vis en lille opgørelse.
- Ugedag og starttid er tomme.
- Antallet af rækker passer med tolkningen.
