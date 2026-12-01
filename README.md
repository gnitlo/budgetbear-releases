# 🐻 BudgetBear – nedlasting

BudgetBear er en app for å holde oversikt over hva du bruker penger på, mot budsjettposter
du setter opp selv. Appen er bare for inviterte brukere: du trenger en **invitasjonskode** for
å lage konto.

Her ligger bare de ferdige Android-appene (APK). Hver versjon finnes under
[Releases](https://github.com/gnitlo/budgetbear-releases/releases).

## Installere (anbefalt: Obtainium)

[Obtainium](https://obtainium.imranr.dev/) installerer appen og varsler deg når det kommer en ny versjon.

1. Installer Obtainium på telefonen.
2. Trykk **Add App**, lim inn `https://github.com/gnitlo/budgetbear-releases` og trykk **Add**.
3. Trykk **Install**. Android spør om Obtainium får installere apper. Svar ja.
4. Åpne BudgetBear, velg **Ny konto** og skriv inn invitasjonskoden du har fått.

Du kan også laste ned `BudgetBear-x.y.z.apk` fra siste release og åpne den på telefonen,
men da må du selv følge med på nye versjoner.

Krever Android 10 eller nyere.

## Er appen ekte?

Alle versjoner er signert med den samme nøkkelen. Android nekter å oppdatere appen hvis
signaturen ikke stemmer, så en falsk versjon kan aldri erstatte den du har.
SHA-256-fingeravtrykket til signeringssertifikatet er:

```
19:60:BD:05:11:31:F2:29:07:DC:8B:BF:0D:40:92:F3:28:B1:D2:D7:F4:5C:00:51:2C:DD:B6:11:A5:A4:53:8A
```

Hver release har også en `.sha256`-fil med sjekksummen til APK-filen.

## Dataene dine

Alt lagres på en privat server. Bare du kan se dine egne data. Du kan når som helst slette
alle dataene dine, eller hele kontoen, under **Innstillinger** i appen.
