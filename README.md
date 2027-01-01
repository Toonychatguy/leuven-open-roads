# Leuven Open Roads

Een open-wereld **3D** browser-rijgame in een stad gebaseerd op **Leuven** (Grote Markt, Naamsestraat, Diestsestraat, Leuvense Vaart, Heverlee, Kessel-Lo, Wilsele, ...). Het spel staat in `index.html` (HTML5 + WebGL). Three.js is lokaal meegeleverd in `vendor/`; er is geen build-stap of externe CDN nodig.

## Voertuigen

| Auto | Topsnelheid |
|---|---|
| Koenigsegg Jesko Absolut | 531 km/u |
| Lamborghini Aventador SVJ | 350 km/u |
| Volvo V90 | 210 km/u |

Altijd van auto wisselen met `1`, `2`, `3`, toets `C` (volgende auto) of de knoppen rechtsboven — ook op mobiel.

## Customisatie

Klik op **Customisatie** om per auto de lak, het snelheidsprofiel, de velgen en de wielen aan te passen. De instellingen blijven bewaard bij het wisselen van auto en kunnen met **Herstel fabrieksinstellingen** worden teruggezet.

## Besturing

- `W` / `↑` — gas
- `S` / `↓` — rem / achteruit
- `A` `D` / `←` `→` — sturen
- `1` `2` `3` — voertuig kiezen · `C` — volgende auto · `R` — reset
- Op touch-schermen: on-screen knoppen rechtsonder.

## Gratis spelen via GitHub Pages

1. Ga naar de repository op GitHub → **Settings** → **Pages**.
2. Bij **Build and deployment** → **Source**: kies **Deploy from a branch**.
3. Selecteer branch **main** en folder **/(root)** → **Save**.
4. Na een minuut is het spel bereikbaar via `https://<gebruiker>.github.io/<repository>/`.
