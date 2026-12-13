# Mana: kit di marca

Logo, icone, colori e grafiche di Mana ([managroup.ai](https://managroup.ai)), in un posto solo. Da qui li prendono il sito, le proposte e lo spazio di lavoro su Notion.

## Cosa c'è

| Cartella | Contenuto |
| --- | --- |
| `logo/` | Logo completo e marchio in bianco (SVG), icona quadrata (PNG 512) |
| `logo/2026-cubo/` | Nuovo logo: il cubo 3×3 del sito con la M (dicembre 2026): simbolo, logo orizzontale, favicon, icone app, foto profilo, anteprima social, posa finale del cubo 3D, scheda tecnica `LOGO-SPEC.md` |
| `icone/svg/` e `icone/png/` | 20 icone, riquadro scuro con segno verde acqua. SVG e PNG 512 con sfondo trasparente |
| `grafica/` | Striscia "I tre passi": Risolvo, Automatizzo, Agente |
| `copertine/svg/` e `copertine/jpg/` | 9 copertine per le pagine Notion, una per pagina principale. SVG e JPG 2400 x 960 |
| `anteprima/` | Immagini di anteprima usate in questa pagina |

## Nuovo logo: il cubo è la M

![Il nuovo simbolo](logo/2026-cubo/png/mana-simbolo-chiaro-1024.png)

Il simbolo è il cubo 3×3×3 del sito nella posa finale, visto senza luci: 27 cubetti uguali, nove tessere nere sopra e una sola M arancione `#FF5A1F` sulle due facce davanti, con otto tessere nere sotto la V. Così il cubo 3D del sito, alla fine della rivelazione, è esattamente il logo. Scelto da Lorenzo il 13 dicembre 2026 («M sulle facce, fuga 4,5%»), non ancora nel sito. Le misure, i colori, la firma in Figtree, le misure minime, cosa non fare e la rivelazione sul sito sono in [`logo/2026-cubo/LOGO-SPEC.md`](logo/2026-cubo/LOGO-SPEC.md).

Sostituisce il cubo 2×2 («B3») unito il 13/12, che non si può mostrare con il cubo 3×3 del sito: non va più usato. I suoi file restano nella storia del repository.

- `svg/`: simbolo (chiaro, scuro, trasparente, a un colore nero e bianco), logo orizzontale, icona app, foto profilo
- `png/`: le stesse versioni in PNG grandi, l'anteprima social 1200 × 630 e il render del cubo 3D nella posa finale
- `3d/`: la scena three.js usata per i render
- `favicon/`: `favicon.svg`, `favicon.ico`, PNG 16 e 32 disegnati a pixel e 48 dal simbolo, `apple-touch-icon.png`, icone 192/512 e maskable per il manifest

I colori, il carattere (Space Grotesk) e le regole qui sotto valgono per il kit precedente: il nuovo logo usa Figtree, il carattere del sito.

## Icone

![Le 20 icone in tema chiaro e scuro](anteprima/icone.png)

Nomi dei file: `mana-fondamenta`, `mana-come-si-lavora`, `mana-attivita`, `mana-progetti`, `mana-pipeline`, `mana-clienti`, `mana-proposte`, `mana-riunioni`, `mana-soldi`, `mana-fatture`, `mana-finanze`, `mana-documenti`, `mana-catalogo`, `mana-appunti`, `mana-agenti`, `mana-oggi`, `mana-archivio`, `mana-squadra`, `mana-provvigioni`, `mana-componenti`.

Regole del disegno, per aggiungerne altre uguali:

- tela 128 x 128, riquadro `#06090b` con angoli a raggio 30 e bordo `#14b8a6` al 32%;
- segno `#5eead4`, tratto 7,5 con estremi e giunzioni arrotondati, dentro un'area di circa 60 x 60 al centro;
- un solo colore, niente testo.

## Striscia dei tre passi

![Risolvo, Automatizzo, Agente](anteprima/tre-passi.png)

## Copertine

![Le nove copertine](anteprima/copertine.png)

Nomi dei file: `mana-copertina-fondamenta`, `mana-copertina-come-si-lavora`, `mana-copertina-pipeline`, `mana-copertina-progetti`, `mana-copertina-soldi`, `mana-copertina-documenti`, `mana-copertina-riunioni`, `mana-copertina-archivio`, `mana-copertina-oggi`.

Regole del disegno:

- tela 2400 x 960, fondo `#04070a` con due aloni, verde acqua in basso a sinistra e ciano in alto a destra;
- il segno dell'icona della pagina ripreso in grande sulla destra, tratto sottile, al 36%;
- Notion su computer mostra solo la fascia centrale, meno del 30% dell'altezza: il segno è alto circa il 21% e ci sta tutto;
- niente testo.

## Colori

| Uso | Colore |
| --- | --- |
| Fondo | `#000000` |
| Superfici | `#070b0c`, `#0d1214`, `#141a1c` |
| Bordi | `#1b2226`, `#283137` |
| Testo | `#ffffff`, `#a6b0b4`, `#8a9499`, `#6b767b`, `#4b565a` |
| Verde acqua: lavoro automatico | `#14b8a6`, `#5eead4` |
| Ciano: risultato | `#22d3ee`, `#67e8f9` |
| Oro: conferma di una persona, pulsanti principali | `#eab308`, `#facc15` |

Carattere: Space Grotesk.

## Regole d'uso

- Nero, bianco e un solo colore d'accento per volta.
- Il logo non si deforma, non si ricolora e non si mette su fondi chiari senza la versione adatta.
- I file in `icone/png/` e in `copertine/jpg/` sono usati come icone e copertine delle pagine Notion di Mana: non rinominarli e non spostarli, altrimenti spariscono.

## Diritti

Logo, marchio e grafiche sono di Mana Group. Tutti i diritti riservati.
