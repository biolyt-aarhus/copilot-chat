# Opgave 6: Tjek en importfil før import

Denne fil er til Copilot og bruges sammen med `grundregler.md`.

## Formål

En importfil består af ext-id'er og koder, som er svære at læse. Før den
importeres i DataManager, oversætter du den til almindeligt sprog og finder fejl.
Filen kan være lavet af Copilot, af skemalæggeren selv eller af en kollega.
Import i TE kan ikke fortrydes med ét klik, så det betaler sig at tjekke først.

## Det skal skemalæggeren uploade

1. `grundregler.md` og denne fil.
2. Importfilen (CSV).
3. Opslagslisten med ext-id'er for de objekttyper, der er i filen.
4. Evt. skabelonen, hvis importfilens header-rækker kan være ændret.
5. Evt. det inputmateriale, filen er lavet ud fra, så du kan sammenligne.

## Det skal du gøre

**Du må ikke ændre filen i denne opgave**, kun læse og rapportere. Tilbyd at lave
en rettet version bagefter.

1. Læs header-rækkerne (se "Sådan læses en skabelon" i `grundregler.md`), og skriv,
   hvad kolonne 1 og 2 er, og hvor mange kolonner der er.
2. Oversæt hver datarække til en læsbar linje. Vis det som en tabel med:
   række nr., uge (fx "uge 12, 2027"), ugedag og tid ("torsdag 8:00-16:00"),
   varighed, hold, fag, undervisere, aktiviteter, lokaler og tekstfelter.
   Skriv navne fra opslagslisten i stedet for ext-id'er. Et ext-id, der ikke
   findes, skrives som `UKENDT (teacher_9999)`.
3. Find fejl efter listen nedenfor, og skriv dem som en nummereret liste med
   rækkenummer og en kort forklaring på almindeligt dansk.
4. Er inputmaterialet uploadet: sammenlign, og skriv hvad der står i inputtet, men
   mangler i filen, og omvendt.
5. Afslut med en samlet vurdering: "Klar til test-import", "Klar efter små
   rettelser" eller "Skal laves om".

## Fejl, du skal lede efter

Fejl (filen kan ikke importeres eller giver forkerte bookinger):

- Header-rækkerne afviger fra skabelonen, eller række 4 er ikke tom.
- En række har et andet antal kolonner end skabelonen.
- Kolonne 1 eller 2 er tom eller har mere end ét ext-id.
- Et ext-id findes ikke i opslagslisten, eller har en anden type end kolonnen
  (fx et fag i en underviserkolonne).
- Flere ext-id'er sat sammen uden `|`, eller adskilt af komma eller mellemrum.
- `Weeks` er ikke 4 cifre, eller ugen findes ikke (fx uge 54).
- `Duration` eller `Time` har forkert format (fx `8.00`, `0800`, `8:00:00`).
- `Weekday` er ikke `Mon`-`Sun` (fx `Man`, `mandag`, `Monday`).
- Fritekst med komma uden anførselstegn (forskubber kolonnerne).
- Tegn, der tyder på, at filen har været gemt i Excel: semikolon i stedet for
  komma, tider som decimaltal (fx `0,333333`), uger som `2.709`.

Advarsler (filen kan importeres, men tjek det):

- Samme række står flere gange.
- Et hold eller en underviser er booket to steder på samme tid.
- Bookinger i weekender, på helligdage eller uden for normal arbejdstid.
- Meget lange varigheder (over 8 timer), som ikke er reservationer over flere
  dage.
- Et hold, hvis startdato i opslagslisten ligger efter bookingens uge, eller som
  findes flere gange med samme navn.

## Eksempel på rapport (uddrag)

> Filen har 19 kolonner. Kolonne 1 er undervisere, kolonne 2 er aktivitet.
> 5 datarækker.
>
> | Række | Uge | Tid | Varighed | Undervisere | Aktivitet | Kommentar |
> |---|---|---|---|---|---|---|
> | 5 | uge 9, 2027 | tirsdag 8:00-12:00 | 4:00 | JOTH | Reservation | Forskningsdag |
> | 6 | uge 10, 2027 | onsdag 8:00-16:00 | 8:00 | KRTC | Reservation | Klinikbesøg |
>
> Fejl:
> 1. Række 7: `Weekday` er `Ons`. Skal være `Wed`.
> 2. Række 9: underviseren `teacher_9999` findes ikke i opslagslisten.
>
> Vurdering: Klar efter små rettelser.
