# Leuven Open Roads

Een open-wereld **3D** browser-rijgame in een stad gebaseerd op **Leuven** (Grote Markt, Naamsestraat, Diestsestraat, Leuvense Vaart, Heverlee, Kessel-Lo, Wilsele, ...). Het hele spel staat in `index.html` (HTML5 + WebGL met Three.js, geladen via CDN — internetverbinding is nodig om de 3D-motor te laden; geen build-stap nodig).

## Voertuigen

| Auto | Topsnelheid |
|---|---|
| Koenigsegg Jesko Absolut | 531 km/u |
| Lamborghini Aventador SVJ | 350 km/u |
| Volvo V90 | 210 km/u |

Altijd van auto wisselen met `1`, `2`, `3`, toets `C` (volgende auto) of de knoppen rechtsboven — ook op mobiel.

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
