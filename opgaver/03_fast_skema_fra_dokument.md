# Opgave 3: Et færdigt skema fra Word, Excel eller PDF til TE

Denne fil er til Copilot og bruges sammen med `grundregler.md`.

## Formål

Nogle hold får et færdigt skema, før den egentlige skemalægning begynder (fx et
forberedelseskursus, en studiestartsuge, en temauge eller et kursus fra en anden
afdeling). Skemaet kommer som et dokument. Reservationerne skal ligge i TE præcis
som i dokumentet. Du laver en importfil med hold, fag, undervisere, uge, ugedag,
starttid og varighed, så skemalæggeren kun skal klikke hver bestilling ind.

## Det skal skemalæggeren uploade

1. `grundregler.md` og denne fil.
2. Skemadokumentet.
3. Opslagslisten med holdene, fagene, underviserne (og evt. aktiviteter og
   lokaler) med ext-id.
4. Skemalæggerens skabelon med hold som hovedobjekt og med ugedag og starttid
   (se `skabeloner.md`).

## Læs dokumentets egne regler først

Hvert dokument har sine egne vaner. Før du tolker skemabrikkerne, så find og
skriv kort:

- hvordan uger og datoer står (fx "Uge 8 / 22/2"), og tjek dem mod kalenderen,
- hvilke hold der er, og hvordan de kaldes (fx "hold A" og "hold B"),
- hvad en skemabrik typisk indeholder (fag, tid, initialer, campus, lokale),
- signaturforklaring og formatering: betyder kursiv, farver, fed eller
  parenteser noget særligt? Fx var kursiv i et FIF-skema indhold, der ikke
  skulle skemalægges, og gul markering var en note,
- typer af dage, som dokumentet selv definerer (fx "samundervisning",
  "fordelingsdag"),
- om der står en standardtid, og hvad der gælder, når en brik ikke har en tid.

Prioritet, når noget er i modstrid:

1. Det, der står i den konkrete skemabrik.
2. Dokumentets egne regler og signaturforklaring.
3. Reglerne i denne fil.
4. Spørg skemalæggeren.

Klare tastefejl (fx 11.40 i stedet for 11.45, når resten af dokumentet bruger
11.45) må du rette, men skriv det i tolkningen.

## Det skal du spørge om, hvis det ikke fremgår

- Hvilket tidsrum bruges, når en brik ikke har en tid (fx 9:00-14:00)?
- Hvordan skal fagene i dokumentet oversættes til fag i TE? **Lav altid en
  liste** med fagbetegnelserne fra dokumentet og de mulige fag fra opslagslisten
  (navn og ext-id), og få den godkendt, før filen laves. Kolonne 2 skal være et
  fag i alle rækker.
- Brikker uden underviser og uden lokale: skal de med? (I FIF-skemaet blev de
  udeladt, men det afgør skemalæggeren.)
- Studiedage, fri, ferie og helligdage skal normalt ikke med. Spørg, hvis de
  skal.
- Gæsteundervisere uden initialer kommer ikke med som underviser. Nævn dem i
  tolkningen.

## Sådan tolkes skemabrikkerne

- Én række i filen pr. hold-gruppe, fag, dag og tidsrum.
- **Begge (alle) hold samme tid, samme fag og samme underviser:** én fælles række.
  Det første hold i kolonne 1, de øvrige i den ekstra holdkolonne.
- **Samme underviser har holdene på hver sin tid** (fx hold A 9:00-11:45 og hold B
  12:15-15:00): én række pr. hold.
- **Flere undervisere på samme brik:** alle i underviserkolonnen
  (`object` / `teacher`), adskilt af `|`.
- **Flere undervisere med hver deres tid** (fx en eksamen): én række pr.
  underviser med deres egen tid. Holdene må gerne stå på flere rækker samtidig.
- **Campus og lokaleønsker** ("Campus N", "auditorium", "stort lokale", "2 lokaler
  ved siden af hinanden") er ikke lokaleobjekter. Skriv dem i infofeltet
  (`infoField`, ofte `my_info`), fx "Campus Aarhus N, auditorium". Brug kun
  lokalekolonnen, hvis der står et bestemt lokale, som findes i opslagslisten.
- En brik med campus eller lokale må aldrig udelades uden at spørge.

Lav tolkningen (trin 2) som en tabel med kolonnerne: uge, dato, dag, hold, fag
(som i dokumentet), underviser, campus/ønsker, start, slut, bemærkning.
Bemærkningen forklarer antagelser og udeladelser. Ved et langt skema er det godt
at tilbyde tolkningen som en fil, så skemalæggeren kan rette i den.

## Eksempel (fra FIF-skemaet, forår 2027)

Dokumentet havde to hold (A = F3FIF-S26A `studentclass.0507272`, B = F3FIF-S26B
`studentclass.0507273`). Fag: Professionspraksis = `_te_4542`, ProfSam =
`_te_4544`, Studiekompetence = `_te_4543`, Professionskonference = `_te_38759`.
Tid uden angivelse = 9:00-14:00.

Tolkning (uddrag):

| Uge | Dato | Dag | Hold | Fag | Underviser | Campus/ønsker | Start | Slut | Bemærkning |
|---|---|---|---|---|---|---|---|---|---|
| 8 | 22.2.2027 | man | A+B | Professionspraksis | ISCL | Campus Aarhus N | 9:00 | 14:00 | samundervisning, ingen tid angivet |
| 8 | 23.2.2027 | tir | A+B | ProfSam | | Campus Aarhus N, auditorium | 9:00 | 11:00 | besøg udefra, ingen underviser |
| 8 | 24.2.2027 | ons | A+B | Professionspraksis | | | | | udeladt: uden underviser og lokale |
| 9 | 1.3.2027 | man | A | Studiekompetence | ISCL | Campus Aarhus N | 12:00 | 15:00 | fordelingsdag |
| 9 | 1.3.2027 | man | B | Studiekompetence | ISCL | Campus Aarhus N | 9:00 | 12:00 | fordelingsdag |

Importfil (skabelon H, uden header-rækker her):

```
studentclass.0507272,_te_4542,2708,5:00,Mon,9:00,studentclass.0507273,,,,,teacher_2255,,,,,,,Campus Aarhus N,
studentclass.0507272,_te_4544,2708,2:00,Tue,9:00,studentclass.0507273,,,,,,,,,,,,"Campus Aarhus N, auditorium",
studentclass.0507272,_te_4543,2709,3:00,Mon,12:00,,,,,,teacher_2255,,,,,,,Campus Aarhus N,
studentclass.0507273,_te_4543,2709,3:00,Mon,9:00,,,,,,teacher_2255,,,,,,,Campus Aarhus N,
```

## Ekstra kontrol for denne opgave

- Hver brik i dokumentet er enten med i filen eller nævnt som udeladt med en grund.
- Tider fra brikkerne har forrang for standardtiden.
- Tekst, som dokumentet markerer som "ikke skemalægges", er ikke kommet med.
- Fagoversættelsen er godkendt, og alle rækker har et fag i kolonne 2.
- Campusønsker står i infofeltet og ikke som lokaler.
