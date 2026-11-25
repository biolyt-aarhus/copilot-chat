# Opgave 1: Undervisernes reservationer til TE

Denne fil er til Copilot og bruges sammen med `grundregler.md`.

## Formål

Undervisere melder ind, hvornår de ikke kan undervise (forskningsdage, kurser,
klinikbesøg, faste mødedage, deltid). Skemalæggeren samler det i et Word-dokument,
et Excel-ark, mails eller fritekst. Du laver en importfil, så reservationerne
ligger i TE som bestillinger med fast ugedag og tidspunkt. Skemalæggeren lægger
dem derefter ind med ét klik pr. bestilling i stedet for at taste objekter ind.

## Det skal skemalæggeren uploade

1. `grundregler.md` og denne fil.
2. Inputmaterialet med reservationerne.
3. Opslagslisten over undervisere og aktiviteter med ext-id (gerne kun
   uddannelsens egne undervisere og aktiviteterne).
4. Skemalæggerens egen skabelon med underviser som hovedobjekt (`teacher` i
   kolonne 1 og `activity` i kolonne 2, se `skabeloner.md`).

## Det skal du spørge om, hvis det ikke fremgår

- Hvilken periode (fra-til dato eller uger) skal med? Reservationer uden for
  perioden udelades og nævnes i tolkningen.
- Hvilket aktivitetsobjekt skal stå i kolonne 2? Hos bioanalytikeruddannelsen er
  det `Reservation` (`activity_39`). Brug det kun, hvis det findes i opslagslisten.
- Hvad betyder "hele dagen" (fx 8:00-16:00)?
- Bruger materialet lektionsnumre ("lektion 1-4"), så bed om tidspunkterne for
  hver lektion. Gæt dem ikke.
- Må reservationens tekst (fx "Kursus") stå i `Kommentar`, så den kan ses i TE?
  Personlige grunde (sygdom, barsel, private aftaler) skrives aldrig i filen.

## Sådan tolkes materialet

- Én reservation = én underviser, én dato (eller et sammenhængende antal dage) og
  ét tidsrum.
- Gentagelser ("alle onsdage i uge 10-12", "hver mandag formiddag i foråret")
  bliver til én række pr. uge. Skriv i tolkningen, hvilke uger det blev til.
- Falder en gentaget reservation på en helligdag (fx 2. påskedag), så tag den
  alligevel med, men nævn det i tolkningen. Skemalæggeren afgør det.
- Flere hele dage i træk i samme uge (fx mandag-onsdag) bliver til **én** række
  med starten på den første dag og en varighed over flere dage (se `Duration` i
  `grundregler.md`). Går perioden hen over en weekend, deles den op pr. uge.
- Har samme underviser to reservationer samme dag (fx 8-10 og 14-16), er det to
  rækker.
- Har flere undervisere præcis samme reservation, kan de stå på samme række:
  én i kolonne 1 og resten i den ekstra underviserkolonne (`object` / `teacher`),
  adskilt af `|`.
  Gør det kun, hvis skemalæggeren ønsker det. Ellers én række pr. underviser.
- Underviser angivet med fuldt navn: spørg efter initialerne.
- Uklare datoer ("i starten af marts", "når der er eksamen"): spørg.

## Udfyldning af skabelonen

Skabelonen skal have `teacher` som hovedobjekt og `activity` som aktivitetstype
samt kolonner med `weekDay` og `startTime`. Udfyld efter rolle (række 2 og 3):

| Kolonne (række 2 / række 3) | Indhold |
|---|---|
| `primaryObject` / `teacher` | underviserens ext-id |
| `activityType` / `activity` | ext-id for reservationsaktiviteten (fx `activity_39`) |
| `weeks` | `ÅÅUU` |
| `duration` | `H:MM` |
| `weekDay` | `Mon`-`Fri` |
| `startTime` | starttid `H:MM` |
| `object` / `teacher` | evt. flere undervisere, adskilt af `\|` |
| `field` / `comment` | reservationens tekst, hvis det er aftalt (se ovenfor) |
| `field` / `comment.internal` | evt. hvor reservationen kommer fra, fx "Mail fra JOTH 3.11." |

Alle andre kolonner er tomme.

## Eksempel

Input (Excel-ark fra skemalæggeren, forår 2027):

| Initialer | Dato | Tid | Tekst |
|---|---|---|---|
| JOTH | 2.3.2027 | 8-12 | Forskningsdag |
| KRTC | onsdage uge 10-12 | hele dagen | Klinikbesøg |
| MKM | 15.3.2027-17.3.2027 | | Kursus |

Opslagslisten giver: JOTH = `teacher_2407`, KRTC = `teacher_2587`,
MKM = `teacher_3018`, aktiviteten Reservation = `activity_39`.
Skabelonen er skabelon U fra `grundregler.md`. Skemalæggeren har svaret, at hele dagen er 8:00-16:00, og at teksten må stå i
`Kommentar`.

Tolkning (trin 2):

| Underviser | Dato | Ugedag | Uge | Start | Slut | Varighed | Tekst |
|---|---|---|---|---|---|---|---|
| JOTH | 2.3.2027 | tirsdag | 2709 | 8:00 | 12:00 | 4:00 | Forskningsdag |
| KRTC | 10.3.2027 | onsdag | 2710 | 8:00 | 16:00 | 8:00 | Klinikbesøg |
| KRTC | 17.3.2027 | onsdag | 2711 | 8:00 | 16:00 | 8:00 | Klinikbesøg |
| KRTC | 24.3.2027 | onsdag | 2712 | 8:00 | 16:00 | 8:00 | Klinikbesøg |
| MKM | 15.-17.3.2027 | mandag-onsdag | 2711 | 8:00 | 16:00 (onsdag) | 56:00 | Kursus |

Importfil (trin 3):

```
Underviser,Aktivitet,Weeks,Duration,Weekday,Time,Underviser,Aktivitet,Fag,Gruppe,Hold,Lokale,Holdgruppe,Notering,Reservation text,Kommentar,Intern kommentar,INFO-kommentar,my_info
primaryObject,activityType,weeks,duration,weekDay,startTime,object,object,object,object,object,object,object,field,field,field,field,field,infoField
teacher,activity,,,,,teacher,activity,course,group,studentclass,room,classgroup,r.note,r.reservation_text_ref,comment,comment.internal,comment.info,
,,,,,,,,,,,,,,,,,,
teacher_2407,activity_39,2709,4:00,Tue,8:00,,,,,,,,,,Forskningsdag,,,
teacher_2587,activity_39,2710,8:00,Wed,8:00,,,,,,,,,,Klinikbesøg,,,
teacher_2587,activity_39,2711,8:00,Wed,8:00,,,,,,,,,,Klinikbesøg,,,
teacher_2587,activity_39,2712,8:00,Wed,8:00,,,,,,,,,,Klinikbesøg,,,
teacher_3018,activity_39,2711,56:00,Mon,8:00,,,,,,,,,,Kursus,,,
```

## Ekstra kontrol for denne opgave

- Hver reservation i inputtet er enten med i filen eller nævnt som udeladt.
- Ugedagen passer med datoen (tjek kalenderen, fx er 2.3.2027 en tirsdag).
- Ingen personlige oplysninger i tekstfelterne.
