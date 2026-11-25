# Opgave 7: Sammenlign TE med en plan og find det, der mangler

Denne fil er til Copilot og bruges sammen med `grundregler.md`.

## Formål

Når bestillinger er lagt ind i TE, skal man tjekke, at alt er kommet med, og at
intet er dobbeltbooket. Du sammenligner et udtræk fra TE Viewer med en plan
(fx undervisernes reservationer, en mødekalender, et fast skema eller en
importfil) og laver en liste over forskelle. Bagefter kan du, hvis skemalæggeren
ønsker det, lave en importfil med det, der mangler (efter den relevante
opgavefil).

## Det skal skemalæggeren uploade

1. `grundregler.md` og denne fil.
2. Udtrækket fra TE Viewer (CSV) for de relevante hold, undervisere eller lokaler
   og den relevante periode.
3. Planen, der skal sammenlignes med.
4. Hvis planen er en importfil: opslagslisten, så ext-id'er kan oversættes til
   navne.

## Udtrækket fra TE Viewer

- De første linjer er en titel og en liste over de valgte objekter og perioden.
  Overskriftslinjen er den, der starter med `Startdato`. Typisk:
  `Startdato,Starttid,Slutdato,Sluttid,Andre objekter,Hold,Hold,Underviser,Fag,Lokale,Aktivitet,Kommentar,Intern kommentar,INFO-kommentar`
  (kolonnerne afhænger af, hvad der er valgt i TE Viewer).
- Datoer er `DD.MM.ÅÅÅÅ`, tider `HH:MM`.
- Flere objekter i én celle står i anførselstegn, adskilt af komma, fx
  `"BA24SA-5,BA24SB-5"`.
- Nogle udtræk har et mellemrum før anførselstegnet (`, "BA24SA-5,..."`). Så
  skal mellemrummet ignoreres, ellers bliver kolonnerne forskubbet.
- Én række pr. booking. En lang booking kan være delt op pr. lektion, og en
  booking over flere dage står som én række med forskellig start- og slutdato.

## Det skal du spørge om, hvis det ikke fremgår

- Hvad skal sammenlignes: hvem (undervisere, hold) og hvilken periode?
- Hvornår er to bookinger "den samme"? Normalt: samme person/hold, samme dato,
  samme start- og sluttid. Står der et fælles id i et kommentarfelt (fx et
  reservationsnummer), så brug det.
- Skal bookinger, der ligger i træk (fx 8:00-8:45 og 9:00-9:45 med samme
  objekter), slås sammen før sammenligningen?

## Sådan sammenlignes

1. Lav begge sider om til samme form: én linje pr. booking med objekt
   (initialer eller holdnavn), dato, start og slut. En importfil oversættes med
   opslagslisten, og `Weeks` + `Weekday` laves om til en dato.
2. Lav tre lister:
   - **Mangler i TE:** står i planen, men ikke i TE.
   - **Kun i TE:** står i TE, men ikke i planen (kan være rigtigt nok, fx
     undervisning; vis kun dem, der ligner planens type, fx med samme aktivitet).
   - **Forskellige:** samme objekt og dato, men anden tid.
3. Lav desuden en liste over **dobbeltbookinger** i TE-udtrækket: samme
   underviser, hold eller lokale på to bookinger, der overlapper i tid.
4. Vis listerne som tabeller sorteret efter objekt og dato, med antal i hver.

## Eksempel

Plan: JOTH tirsdag 2.3.2027 8:00-12:00 og KRTC onsdag 10.3.2027 8:00-16:00.
Udtræk fra TE (uddrag):

```
Startdato,Starttid,Slutdato,Sluttid,Andre objekter,Hold,Hold,Underviser,Fag,Lokale,Aktivitet,Kommentar,Intern kommentar,INFO-kommentar
02.03.2027,08:00,02.03.2027,12:00,,,,JOTH,,,Reservation,Forskningsdag,,
10.03.2027,10:00,10.03.2027,16:00,,,,KRTC,,,Reservation,Klinikbesøg,,
```

Resultat: Mangler i TE: ingen. Forskellige: KRTC 10.3.2027, planen siger
8:00-16:00, TE har 10:00-16:00.

## Bemærk

- Udtrækket kan være stort. Sig det, hvis du ikke kan læse hele filen, og foreslå
  at tage en kortere periode eller færre objekter ad gangen.
- Navne i udtrækket er TE's navne, ikke ext-id'er.
