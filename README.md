# Emilios hemsida

Statisk sajt — inga byggsteg, inga beroenden. Tre filer är hela sajten:
`index.html` (startsidan), `integritetspolicy.html`, `anvandarvillkor.html`.

Den ligger redan live på **https://teoohlsson.github.io/emilio-legal/**.

## När du köpt en domän (t.ex. emilio.app eller getemilio.se)

Välj EN av vägarna:

### Väg A — koppla domänen till GitHub Pages (gratis, rekommenderas)
1. Hos din domänleverantör: skapa en **CNAME-post** som pekar
   `www.dindomän.se` → `teoohlsson.github.io`
   (och för rot-domänen: fyra **A-poster** → `185.199.108.153`,
   `185.199.109.153`, `185.199.110.153`, `185.199.111.153`).
2. I detta repo på GitHub: **Settings → Pages → Custom domain** →
   skriv din domän → spara → bocka i **Enforce HTTPS** (dyker upp efter
   någon minut när certifikatet är utfärdat).
3. Klart. Sajten svarar på din domän inom minuter–timmar (DNS).

### Väg B — ladda upp till valfritt webbhotell
Ladda upp innehållet i den här mappen (zip:en du fått) till webbhotellets
rot (`public_html`/`www`). Inget mer behövs.

## Efteråt: uppdatera länkarna i appen
Säg till Claude (eller ändra själv) i `Emilio/Core/Legal.swift` så att
`privacyURL`/`termsURL` pekar på nya domänen, och byt URL:erna i
App Store Connect-fälten (se `docs/APP_REVIEW_NOTES.md` i app-repot).
De gamla github.io-adresserna fortsätter fungera under tiden — inget går
sönder om detta görs senare.

## Redigera innehåll
Allt är vanlig HTML med stilen i `<head>`. Ändra, committa, pusha —
GitHub Pages publicerar automatiskt inom ~1 minut.
