# Opgave 2: Helligdage og blokeringer for hold og undervisere

Denne fil er til Copilot og bruges sammen med `grundregler.md`.

## Formål

Helligdage, klemdage og andre lukkedage skal blokeres for alle hold og alle
undervisere på en uddannelse, så der ikke bliver lagt undervisning på dem. Én
række i importfilen kan dække alle hold (eller alle undervisere) på én dag, så
få rækker bliver til hundredvis af reservationer i TE.

Der laves **to filer**: én med hold som hovedobjekt og én med undervisere som
hovedobjekt. Hold og undervisere kan ikke stå som hovedobjekt i samme fil.

## Det skal skemalæggeren uploade

1. `grundregler.md` og denne fil.
2. Opslagslisten med hold, undervisere og aktiviteter (og fag) med ext-id.
3. To skabeloner: én med hold som hovedobjekt og én med undervisere som
   hovedobjekt (se `skabeloner.md`). Begge skal have ugedag og starttid.
4. Evt. en liste over de dage, der skal blokeres, hvis den afviger fra tabellen
   nedenfor.

## Det skal du spørge om, hvis det ikke fremgår

- Hvilken periode (fx uge 5-30 i 2027)?
- Hvilke hold og undervisere? Typisk alle på uddannelsen (filtrér opslagslisten
  på uddannelse). Vis antallet og navnene, og bed om at få dem bekræftet.
  Hold, der ikke er i gang i perioden (se startdato), og kunstige undervisere
  (fx navne der starter med `XT`) skal sandsynligvis ikke med. Spørg.
- Hvor lang er dagen, der skal blokeres (fx 8:00-16:00)?
- Hvilke objekter skal kolonne 2 og en evt. ekstra aktivitetskolonne have? Det
  afhænger af skabelonen:
  - Er kolonne 2 en aktivitet (`activity`), bruges aktiviteten med helligdagens
    navn (fx `Skærtorsdag`) direkte.
  - Er kolonne 2 et fag (`course`), skal der bruges et fag, fx `Blokering` (type
    Fag), og helligdagens aktivitet kan stå i den ekstra aktivitetskolonne.
  Find kandidaterne i opslagslisten (husk at slå op på både navn og type), og få
  valget bekræftet.
- Skal klemdage (fx fredagen efter Kristi himmelfart), Grundlovsdag, dagene før
  påske, juleferie eller andre lukkedage med? Hvilket objekt skal de have (ofte
  `Blokering`)? Skal nogle kun gælde hold og ikke undervisere?

## Helligdage

Kun dage, der falder på en hverdag (mandag-fredag), skal med. Store bededag er
afskaffet fra 2024. Grundlovsdag er ikke en officiel helligdag, så spørg.

| Dag | 2027 | Ugedag | Uge | 2028 | Ugedag | Uge |
|---|---|---|---|---|---|---|
| Nytårsdag | 1.1.2027 | fredag | 2653 | 1.1.2028 | lørdag | (weekend) |
| Skærtorsdag | 25.3.2027 | torsdag | 2712 | 13.4.2028 | torsdag | 2815 |
| Langfredag | 26.3.2027 | fredag | 2712 | 14.4.2028 | fredag | 2815 |
| 2. påskedag | 29.3.2027 | mandag | 2713 | 17.4.2028 | mandag | 2816 |
| Kristi himmelfartsdag | 6.5.2027 | torsdag | 2718 | 25.5.2028 | torsdag | 2821 |
| Fredag efter Kr. himmelfart (klemdag) | 7.5.2027 | fredag | 2718 | 26.5.2028 | fredag | 2821 |
| 2. pinsedag | 17.5.2027 | mandag | 2720 | 5.6.2028 | mandag | 2823 |
| Grundlovsdag (spørg) | 5.6.2027 | lørdag | (weekend) | 5.6.2028 | mandag | 2823 |
| Juleaftensdag (spørg) | 24.12.2027 | fredag | 2751 | 24.12.2028 | søndag | (weekend) |
| Juledag | 25.12.2027 | lørdag | (weekend) | 25.12.2028 | mandag | 2852 |
| 2. juledag | 26.12.2027 | søndag | (weekend) | 26.12.2028 | tirsdag | 2852 |
| Nytårsaftensdag (spørg) | 31.12.2027 | fredag | 2752 | 31.12.2028 | søndag | (weekend) |

Bemærk: 1.1.2027 ligger i uge 53 i 2026 (`2653`). I 2028 falder 2. pinsedag og
Grundlovsdag på samme dag. Så er det én række, ikke to.

For andre år: påskedag beregnes, og de andre flytbare helligdage regnes ud fra
den (skærtorsdag −3 dage, langfredag −2, 2. påskedag +1, Kristi himmelfart +39,
2. pinsedag +50). Vis datoerne i tolkningen, så skemalæggeren kan tjekke dem.

## Sådan bygges filerne

- **Én række pr. dag** i hver fil.
- Hold-filen: det første hold i kolonne 1, alle de øvrige hold i den ekstra
  holdkolonne (`object` / `studentclass`), adskilt af `|`.
- Underviser-filen: den første underviser i kolonne 1, alle de øvrige i den
  ekstra underviserkolonne (`object` / `teacher`), adskilt af `|`.
- Ugedag, starttid og varighed efter den aftalte dag (fx `Thu`, `8:00`, `8:00`).
- `Kommentar`: dato og navn, fx `2027-03-25 Skærtorsdag`. Så kan bookingerne
  findes igen i TE.
- Brug samme rækkefølge af hold (og undervisere) i alle rækker.

## Eksempel (forkortet til 3 hold og 4 undervisere)

Skemalæggeren har valgt: 8:00-16:00, kolonne 2 i hold-skabelonen (skabelon H)
er faget `Blokering` (`_te_60458`) med helligdagens aktivitet i den ekstra
aktivitetskolonne, og i underviser-skabelonen (skabelon U) er kolonne 2
helligdagens aktivitet. Hold: BA27FA-1 (`studentclass.0481007-101`), BA26SA-2
(`studentclass.0481145-101`), BA26SB-2 (`studentclass.0481145-102`).
Undervisere: JOTH, KRTC, MKM, THBE (`teacher_2407`, `teacher_2587`,
`teacher_3018`, `teacher_3538`). Aktiviteter: Skærtorsdag `_te_10305`,
Langfredag `_te_10306`, 2. påskedag `_te_10307`.

Hold-fil:

```
Hold,Fag,Weeks,Duration,Weekday,Time,Hold,Fag,Aktivitet,Gruppe,Lokale,Underviser,Holdgruppe,Notering,Reservation text,Kommentar,Intern kommentar,INFO-kommentar,my_info,Tracks ID
primaryObject,activityType,weeks,duration,weekDay,startTime,object,object,object,object,object,object,object,field,field,field,field,field,infoField,tracksId
studentclass,course,,,,,studentclass,course,activity,group,room,teacher,classgroup,r.note,r.reservation_text_ref,comment,comment.internal,comment.info,,
,,,,,,,,,,,,,,,,,,,
studentclass.0481007-101,_te_60458,2712,8:00,Thu,8:00,studentclass.0481145-101|studentclass.0481145-102,,_te_10305,,,,,,,2027-03-25 Skærtorsdag,,,,
studentclass.0481007-101,_te_60458,2712,8:00,Fri,8:00,studentclass.0481145-101|studentclass.0481145-102,,_te_10306,,,,,,,2027-03-26 Langfredag,,,,
studentclass.0481007-101,_te_60458,2713,8:00,Mon,8:00,studentclass.0481145-101|studentclass.0481145-102,,_te_10307,,,,,,,2027-03-29 2. påskedag,,,,
```

Underviser-fil:

```
Underviser,Aktivitet,Weeks,Duration,Weekday,Time,Underviser,Aktivitet,Fag,Gruppe,Hold,Lokale,Holdgruppe,Notering,Reservation text,Kommentar,Intern kommentar,INFO-kommentar,my_info
primaryObject,activityType,weeks,duration,weekDay,startTime,object,object,object,object,object,object,object,field,field,field,field,field,infoField
teacher,activity,,,,,teacher,activity,course,group,studentclass,room,classgroup,r.note,r.reservation_text_ref,comment,comment.internal,comment.info,
,,,,,,,,,,,,,,,,,,
teacher_2407,_te_10305,2712,8:00,Thu,8:00,teacher_2587|teacher_3018|teacher_3538,,,,,,,,,2027-03-25 Skærtorsdag,,,
teacher_2407,_te_10306,2712,8:00,Fri,8:00,teacher_2587|teacher_3018|teacher_3538,,,,,,,,,2027-03-26 Langfredag,,,
teacher_2407,_te_10307,2713,8:00,Mon,8:00,teacher_2587|teacher_3018|teacher_3538,,,,,,,,,2027-03-29 2. påskedag,,,
```

## Ekstra kontrol for denne opgave

- Kun hverdage i den valgte periode er med.
- Ugedagen passer med datoen, og ugen er ISO-ugen med ISO-år.
- Alle valgte hold (og undervisere) står i hver række, og ingen står to gange.
- Antallet af hold og undervisere er skrevet i svaret, så det kan tjekkes.
