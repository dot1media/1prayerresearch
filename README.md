# 1prayerresearch.org

Static site for the 1Prayer Research Collective, publisher of *The Journal of Theopoetecology*.

## Hosting

- **Domain registrar and DNS:** Squarespace
- **Site hosting:** Vercel, deployed from this repository
- **Journal platform:** Open Journal Systems on Railway, at `journal.1prayerresearch.org`

The journal is a separate deployment. Nothing in this repository serves it.

## Structure

```
index.html        the whole site, one page
assets/
  logo.png          full lockup, transparent, for light backgrounds
  logo-reversed.png full lockup, for dark backgrounds
  seal.png          seal only, square
  favicon.png       64px
```

No build step. Vercel serves `index.html` from the repository root as is.

## Brand

| Token | Value | Use |
| --- | --- | --- |
| Crimson | `#751123` | Rules, links, accents. Taken from the seal |
| Ink | `#141414` | Body text, dark panels |
| Paper | `#FBF9F5` | Page background |
| Paper alt | `#F3EFE7` | Alternating band |
| Rule | `#DED7C9` | Hairlines and borders |

Display face is Bodoni Moda, matching the Didone numerals in the logo wordmark. Text face is Source Serif 4. Both from Google Fonts.

## Before deploying

- [ ] Confirm `journal.1prayerresearch.org` resolves, so the journal link is not dead
