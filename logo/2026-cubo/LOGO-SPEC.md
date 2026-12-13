# Logo Mana Group, cubo 3×3 dal cubo del sito: scheda tecnica

Data: 13 dicembre 2026. Stato: **scelto da Lorenzo il 13/12** («M sulle facce, fuga 4,5%»). Sostituisce B3, il cubo 2×2. Non è ancora nel sito.
Il simbolo è il cubo 3D del sito visto nella posa finale, senza luci. È disegnato da Claude con le misure di `lib/cubo-lacca.ts` e `lib/logo-cubo.ts`. La firma «Mana / GROUP» e i favicon a pixel sono di Codex (gpt-6.3-astra).
Originali, con una nota per file: vault `mana-brain`, `raw/design/2026-12-13-logo-rubik-b5-*` (kit) e `2026-12-13-logo-rubik-b4-fedele-*` (render e scena).

Regola che non si cambia: **il logo è quello che il cubo del sito sa mostrare.** 27 cubetti uguali, una piastra per faccia, nessuna colonna più larga delle altre. Se la scheda e un file non coincidono, vale il file.

---

## 1. Il simbolo

Un cubo di Rubik 3×3×3 visto lungo la diagonale (assonometria isometrica):
- sopra, nove tessere nere;
- sulle due facce davanti, la M arancione: le spalle sono la fila in alto delle due facce e si incontrano a V sullo spigolo; le aste sono la colonna esterna di ogni faccia, alta quanto tutta la faccia;
- sotto la V, 2 × 2 tessere nere per faccia (otto in tutto).

Le fughe tra le piastre hanno il colore del fondo.

| Voce | Valore |
|---|---|
| Griglia | 3 × 3 × 3 cubetti uguali, passo 1 |
| Piastra | 0,955 del passo, angoli di raggio 0,079 (il raggio di `geoPiastra` in proporzione) |
| Fuga | 4,5% del passo, uguale ovunque: è la fuga che il sito usa già quando compare il logo |
| La M | piastre arancioni vicine unite in una forma sola, anche sullo spigolo davanti; i bordi verso le tessere nere e verso il fuori restano rientrati di metà fuga |
| Asta della M | 0,955 del passo, cioè il 31,8% della larghezza di una faccia (B3: 41,5%, ma non si può fare sul cubo 3×3) |
| Proiezione | ortografica lungo (1, 1, 1): x schermo = (x − z)/√2, y schermo = (2y − x − z)/√6 |
| Matrice | 512 × 512, il cubo alto il 75% del lato e centrato |

## 2. Colori

| Nome | HEX | Dove |
|---|---|---|
| Arancione | `#FF5A1F` | la M, sempre; è l'arancione del sito |
| Nero | `#000000` | tessere su fondo chiaro, testo |
| Bianco | `#FFFFFF` | fondo, tessere su fondo nero |
| Avorio | `#F8F5EF` | fondo del sito |

La M resta arancione anche sul nero; sul nero le tessere diventano bianche.

## 3. Logo orizzontale (simbolo + «Mana» / «GROUP»)

| Voce | Valore |
|---|---|
| Carattere | Figtree, testo convertito in tracciati |
| «Mana» | Figtree Bold 700, corpo 280 px nel file, crenatura a coppie M–a −44, a–n −30, n–a −12 (millesimi di em) |
| «GROUP» | Figtree SemiBold 600, corpo 84 px (30% di «Mana»), spaziatura +220 |
| Simbolo | alto 385,5 px nel file da 1211 × 550 |
| Area di rispetto | almeno l'altezza di una tessera su tutti i lati |

Nel sito si usa il file SVG, non il font: la crenatura è disegnata a mano.

## 4. Misure minime e favicon

- **Simbolo:** almeno 48 px. Sotto, le fughe al 4,5% scendono sotto il pixel e le tessere nere si fondono.
- **Favicon 32 e 16 px:** sono disegnati a pixel, con fughe più larghe (`favicon/favicon.svg`, `favicon-16.svg`). Hanno la stessa disposizione del simbolo, semplificata; nella rivelazione non compaiono.
- **Logo orizzontale:** almeno 160 px di larghezza.

## 5. Cosa non fare

- Non cambiare l'arancione e non scurirlo.
- Non allargare le aste della M né cambiare la griglia: il cubo del sito non potrebbe mostrarle.
- Non aggiungere ombre, sfumature, riflessi o contorni al logo piatto.
- Non ruotare il cubo e non cambiare la prospettiva.
- Non usare il simbolo sotto i 48 px: si usano i favicon.
- Non ricomporre «Mana / GROUP» con il font.

## 6. File e uso

| File | Uso |
|---|---|
| `svg/mana-simbolo-avorio.svg` | simbolo sul fondo del sito |
| `svg/mana-simbolo-chiaro.svg` / `-trasparente.svg` / `-scuro.svg` | su bianco, senza fondo, su nero |
| `svg/mana-simbolo-mono-nero.svg` / `-mono-bianco.svg` | a un colore (vedi punti deboli) |
| `svg/mana-logo-chiaro.svg` / `-scuro.svg` / `-trasparente.svg` | logo orizzontale |
| `svg/mana-icona-app.svg` | quadrato bianco con angoli r 112 su 512 |
| `svg/mana-profilo.svg`, `png/mana-profilo-1024.png`, `-400.png` | foto profilo, sicura per il ritaglio circolare |
| `favicon/favicon.svg`, `favicon.ico`, `favicon-16/32/48.png` | favicon (16 e 32 disegnati a pixel) |
| `favicon/apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | iPhone e manifest web |
| `png/mana-anteprima-social-1200x630.png` | og:image, logo su avorio |
| `png/mana-cubo-sito-posa-finale-900.png` | il render del cubo 3D nella posa finale, a luci spente: deve coincidere con il simbolo |
| `png/mana-cubo-sito-luci-accese-900.png` | lo stesso con le luci: mostra perché vanno spente |
| `3d/scena-posa-finale.html` | la scena three.js dei render (parametri nell'indirizzo: `schema=intere&fuga=0.045&fondo=avorio&luce=0&unita=1`; serve una copia di three in `./three`) |

Nel `<head>` del sito:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<meta property="og:image" content="https://managroup.ai/mana-anteprima-social-1200x630.png">
```

## 7. La rivelazione sul sito

Il cubo di lacca del sito è già un 3×3×3, quindi non deve ricomporsi: alla fine gira fino alla posa del simbolo.
- **Camera:** ortografica, lungo la diagonale del cubo (imbardata 45°, beccheggio `asin(1/√3)` ≈ 35,264°).
- **Piastre:** 0,955 del passo, come oggi (`TESSERA_AL_LOGO`); cubetti 0,985 (`CUBETTO_AL_LOGO`).
- **Colori delle piastre:** sopra tutte nere; davanti la M arancione e le otto tessere sotto la V nere, nella disposizione della sezione 1.
- **La M unita:** sui cubetti della M la piastra arancione arriva al bordo del cubetto dal lato dove c'è un'altra piastra arancione (anche sullo spigolo davanti). Resta solo la fessura vera tra i cubetti, sottile come un capello.
- **Corpi dei cubetti:** alla fine diventano del colore del fondo (avorio), perché sono le fughe del logo.
- **Luci:** alla fine si spengono, oppure i materiali passano a colori piatti. Con le luci accese la faccia di destra diventa color ruggine (vedi `png/mana-cubo-sito-luci-accese-900.png`).
- **Fondo:** avorio #F8F5EF.

Come e quando metterlo nel sito lo decide Simona.

## 8. Punti ancora deboli

- **Piccole misure:** con la fuga al 4,5% il simbolo regge solo da 48 px in su; sotto servono i favicon a pixel, che hanno fughe più larghe.
- **A un colore:** con la M nera come le tessere, il cubo diventa quasi una sagoma nera con linee sottili. Va usato solo dove il colore è proprio impossibile.
- **Fessure nel cubo 3D:** nel cubo vero la M ha le fessure tra i cubetti, che nel logo piatto non ci sono. Con cubetti a 0,985 sono un capello. Se si vede troppo, alla fine i cubetti possono toccarsi (1,0).
