# Andmete hoidmine ja ligipääs
MAUI jaoks on võimalik kasutada kolme erinevat meetodit andmete hoidmiseks: Preferences süsteemi, kohaliku ketta peal või serveri andmebaasis. Meie kasutasime neist esimest kahte võimalust.

## Preferences
Kasutatakse, siis kui on vaja hoida väike kogus andmeid, sobib ideaalselt kasutaja sätete jaoks. Meie lisasime enda projekti nupu, mis muudab rakenduse värve. Igakord kui kasutaja vajutab seda muudetakse koodis "themeValue" väärtust, millega rakendus saab aru kasutaja soovitud värviskeemist programmi avades. Backend kood asub failis "SecondPage.xaml.cs".

## Kohalik ketas
Andmeid võib hoida ka kuskil telefonis. See sobib näiteks audio töötluse programmi puhul, kus kasutaja saaks salvestada oma töödeldud programmi ja avada seda millal kasutaja ise soovib. Meie kasutasime projektis selle meetodi näitamiseks .txt faili salvestamist ja lugemist. Backend koodi on näha failis "SecondPage.xaml.cs".

### NB!
Tehke kindlaks, et "AndroidManifest.xml" failis on antud luba andmete lugemiseks ja salvestamiseks.