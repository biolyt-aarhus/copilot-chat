# Opgave 5: Møderækker for undervisere

Denne fil er til Copilot og bruges sammen med `grundregler.md`.

## Formål

Teammøder, fagmøder, opgavegrupper og lignende ligger ofte i en mødekalender
(Word, Excel, Outlook-liste eller mail). Du laver en importfil, så møderne
reserveres for alle deltagere i TE. Én række pr. møde dækker alle deltagerne.

## Det skal skemalæggeren uploade

1. `grundregler.md` og denne fil.
2. Mødekalenderen.
3. Opslagslisten med undervisere og aktiviteter med ext-id.
4. Skemalæggerens skabelon med underviser som hovedobjekt og aktivitet som
   aktivitetstype, med ugedag og starttid (se `skabeloner.md`).

## Det skal du spørge om, hvis det ikke fremgår

- Hvilket aktivitetsobjekt skal i kolonne 2? Fx `Møde` eller en aktivitet med
  gruppens navn (bioanalytikeruddannelsen har fx `BA_reform_opgavegruppe`). Find
  kandidaterne i opslagslisten.
- Hvem deltager? Står der et gruppenavn ("fagteamet", "S2-team"), så bed om
  listen med initialer.
- Mangler sluttiden, så spørg om mødets længde.
- Er lokalet allerede booket (fx i Outlook)? Så skal det ikke med som lokale,
  men kan nævnes i infofeltet.

## Sådan bygges filen

- Én række pr. møde (dato og tidsrum).
- Den første deltager i kolonne 1, de øvrige i den ekstra underviserkolonne
  (`object` / `teacher`), adskilt af `|`. Brug samme rækkefølge i alle rækker.
- Ugedag, starttid og varighed fra mødekalenderen.
- Fast tekst til den, der placerer bestillingen, i infofeltet (`infoField`,
  ofte `my_info`), fx "Mødelokale 34.37 er allerede booket i Outlook".
- Aflyste møder eller møder uden dato udelades og nævnes i tolkningen.

## Eksempel

Mødekalender for BA-reformens opgavegruppe, forår 2027, kl. 12:30-14:30:
mandag 11.1., torsdag 28.1., mandag 22.2. og tirsdag 16.3. Deltagere: MMJ, BBLA,
JOTH, ASL, ISCL, SUMA, LKRA, AE. Lokalet er booket i Outlook.

Opslag: aktiviteten `BA_reform_opgavegruppe` = `_te_52666`; MMJ `teacher_3036`,
BBLA `teacher_1588`, JOTH `teacher_2407`, ASL `teacher_1556`, ISCL
`teacher_2255`, SUMA `teacher_3499`, LKRA `teacher_2729`, AE `teacher_1379`.

Importfil (skabelon U, uden header-rækker her):

```
teacher_3036,_te_52666,2702,2:00,Mon,12:30,teacher_1588|teacher_2407|teacher_1556|teacher_2255|teacher_3499|teacher_2729|teacher_1379,,,,,,,,,,,,Mødelokale 34.37 er allerede booket i Outlook.
teacher_3036,_te_52666,2704,2:00,Thu,12:30,teacher_1588|teacher_2407|teacher_1556|teacher_2255|teacher_3499|teacher_2729|teacher_1379,,,,,,,,,,,,Mødelokale 34.37 er allerede booket i Outlook.
teacher_3036,_te_52666,2708,2:00,Mon,12:30,teacher_1588|teacher_2407|teacher_1556|teacher_2255|teacher_3499|teacher_2729|teacher_1379,,,,,,,,,,,,Mødelokale 34.37 er allerede booket i Outlook.
teacher_3036,_te_52666,2711,2:00,Tue,12:30,teacher_1588|teacher_2407|teacher_1556|teacher_2255|teacher_3499|teacher_2729|teacher_1379,,,,,,,,,,,,Mødelokale 34.37 er allerede booket i Outlook.
```

## Ekstra kontrol for denne opgave

- Hvert møde i kalenderen er med eller nævnt som udeladt.
- Alle deltagere står i hver række, og ingen står to gange.
- Ugedagen passer med datoen.
