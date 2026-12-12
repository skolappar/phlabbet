# pH-labbet

pH-labbet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://phlabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/phlabbet

> Droppa citron, cola, tvål och avloppsrens i rödkålssaft och se färgen slå om. Sur, neutral eller basisk? Neutralisera syran till pH 7 och avsluta med ett quiz. Kemi åk 7–9.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Droppa citron, cola, tvål och avloppsrens i rödkålssaft och se färgen slå om. Sur, neutral eller basisk? Neutralisera syran till pH 7 och avsluta med ett quiz. Kemi åk 7–9.

![pH-labbet](kort.png)

**Spela:** https://phlabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/phlabbet](https://www.skolappar.org/app/phlabbet) · öppen källkod (MIT)

## Om appen

Fyra stationer om syror och baser för högstadiets kemi.

1. Rödkålstestet – rödkålssaft är en indikator. Droppa i nio vardagsämnen och se färgen ändras; varje ämne hamnar på pH-skalan.
2. Sur eller basisk? – gissa först, sedan avslöjas pH-värdet och varför.
3. Neutralisera – droppa natriumhydroxid i saltsyra tills det blir pH 7. Få droppar ger fler stjärnor. HCl + NaOH → NaCl + H₂O.
4. Quiz – åtta blandade frågor med förklaring: pH-skalan, indikatorer, neutralisation, frätande ämnen och varför läsk är dåligt för tänderna.

Lgr22, kemi 7–9: separations- och analysmetoder, till exempel pH-mätning. Byggd för idén ”Syra och bas – pH-labbet” i idélistan.

## Läroplanen

pH-labbet följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Separations- och analysmetoder, till exempel filtrering, fällning, pH-mätning och identifikation av ämnen. (KE.7-9.1.2)

## Om Skolappar

pH-labbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. pH-labbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Filer

```
app.js
core.js
icon.svg
index.html
kort.png
manifest.webmanifest
style.css
```

## Köra

Inga byggsteg – servera mappen som den är, t.ex. `python3 -m http.server`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
