# Logo Mana Group, «Il cubo è la M» (B3): scheda tecnica

Data: 13 dicembre 2026. Stato: **scelto da Lorenzo il 13/12**, non ancora nel sito.
Disegnato da Codex (gpt-6.3-astra); controllo, esportazioni e scheda di Claude.
Originali, con una nota per file (brief, comandi, controlli): vault `mana-brain`, `raw/design/2026-12-13-logo-rubik-b3-*`.

Questa scheda serve a mettere il logo nel sito senza sbagliare. Ogni misura viene dai file SVG di questa cartella: se la scheda e un file non coincidono, vale il file.

---

## 1. Il simbolo

Un cubo di Rubik 2×2 visto in assonometria isometrica:
- in alto quattro tessere nere;
- sulle due facce davanti una sola M arancione, piegata sullo spigolo;
- sotto la M, le due tessere nere dell'angolo basso.

Le fughe tra i pezzi sono il colore del fondo (bianco, o avorio sul sito).

| Voce | Valore |
|---|---|
| Proiezione | isometrica, assi a 30°, 90° e 150° |
| Matrice | 512 × 512 px |
| Fuga (u) | 12√3 ≈ 20,785 px, uguale in ogni direzione, misurata perpendicolare ai bordi |
| Lato di una tessera superiore | 78 px |
| Apertura della V della M | 120° |
| Asta verticale della M | 3,375 u (allargata di 1/8 di u verso l'esterno, per dare peso in piccolo) |
| Spalle della M | a 30° |
| Centro ottico | la griglia scende di 4,5 px nella matrice 512 per bilanciare il nero in alto |
| Margine nel file | almeno 1/8 del lato su ogni lato (regge il ritaglio circolare) |

## 2. Colori

| Nome | HEX | RGB | Dove |
|---|---|---|---|
| Arancione | `#FF5A1F` | 255 90 31 | la M, sempre; è l'arancione del sito |
| Nero | `#000000` | 0 0 0 | tessere su fondo chiaro, testo |
| Bianco | `#FFFFFF` | 255 255 255 | fondo, tessere su fondo nero |
| Avorio | `#F8F5EF` | 248 245 239 | fondo del sito |

La M resta arancione anche sul fondo nero; sul nero le tessere diventano bianche. Il logo non usa altri colori.

## 3. Logo orizzontale (simbolo + «Mana» / «GROUP»)

| Voce | Valore |
|---|---|
| Carattere | Figtree (il carattere del sito), testo convertito in tracciati |
| «Mana» | Figtree Bold 700, corpo 280 px nel file, crenatura a coppie: M–a −44, a–n −30, n–a −12 (millesimi di em) |
| «GROUP» | Figtree SemiBold 600, corpo 84 px (30% di «Mana»), spaziatura +220 |
| Allineamento | il bordo della G coincide con quello della M; fra la linea di base di «Mana» e la cima delle maiuscole di «GROUP» restano 2 u |
| Area di rispetto | almeno 4 u libere su tutti e quattro i lati e fra simbolo e nome |

Nel sito il logo va messo come SVG (`svg/mana-logo-trasparente.svg` o `mana-logo-chiaro.svg`). Non va riscritto in HTML con il font: la crenatura è disegnata a mano.

## 3b. Firma «cubo + ana» (prova, da scegliere)

Idea di Lorenzo del 13/12: il cubo diventa la M di «Mana», e il nome si legge cubo + «ana». Ci sono tre disposizioni, tutte in `firma-cubo-m/` (SVG chiaro, scuro e trasparente, più i PNG). Le misure sono in millesimi di em di Figtree, con un'escursione di 12 sotto la linea di base.

| Disposizione | Costruzione | A 400 px | A 120 px |
|---|---|---|---|
| **1, solo nome** | cubo alto come la M maiuscola (700), spazio cubo–a 46; «ana» Figtree 700, crenatura a–n −30, n–a −12 | si legge «Mana» | un po' ambigua |
| **2, firma completa** (consigliata da Codex) | come la 1; «GROUP» al 28%, spaziatura +320, centrato sotto tutto il nome | si legge «Mana» subito | la migliore delle tre |
| **3, iniziale grande** | cubo alto 875 (25% più della M), spazio 40; «GROUP» al 30%, spaziatura +400, sotto «ana» | forte, ma più ambigua | si legge «simbolo + ana» |

Il mio parere: la 2 è la più riuscita. Chi non conosce Mana la legge comunque meglio nella firma classica, dove il nome è scritto per intero. Può servire tenerle tutte e due: la classica dove il nome deve essere chiaro (documenti, prima volta), «cubo + ana» dove il marchio è già conosciuto (sito, social). Non è ancora una scelta.

### 3c. Il cubo come M maiuscola (prova del 13/12, da scegliere)

Richiesta di Lorenzo: il cubo deve fare la M maiuscola, cioè stare a «ana» come la M di Figtree sta a «ana» nella parola «Mana». La base è la firma 2, con «GROUP» centrato sotto. Le misure vengono dal file del carattere: Figtree 700 ha l'altezza delle maiuscole a 700 e l'altezza della x a 500, quindi il rapporto è 1,40.

| Versione | Cubo sopra la linea di base | Punta sotto la linea | File |
|---|---|---|---|
| Esatta | 700 (come la M) | 12 | `firma-cubo-m/maiuscola/mana-firma-maiuscola-esatta-*` |
| Ottica +5% | 735 | 12,6 | `…-ottica-*` |
| Ottica +15% | 805 | 13,8 | `…-ottica-forte-*` |

- **Spazio cubo–a:** 62, uguale a M–a in «Mana»: spalla destra della M 76, più spalla della a 30, meno la crenatura 44.
- **«ana»:** Figtree 700, con crenatura a–n −30 e n–a −12.
- **«GROUP»:** Figtree 600 al 28%, spaziatura +320, centrato sotto tutta la parola.
- **Punta in basso:** il cubo ha una punta in basso, che scende un poco sotto la linea di base come la punta di una V o la pancia di una «o». Se fosse appoggiata esattamente sulla linea, il cubo sembrerebbe sollevato.

Cosa si vede: nella versione esatta il cubo è alto quanto la M, eppure sembra più piccolo. Il motivo è che l'occhio legge come lettera la M arancione, non il cubo intero. La M arancione occupa circa il 58% dell'altezza del cubo (413 su 712), quindi è più bassa di «ana» (500). Con +5% la differenza si vede appena; con +15% il cubo comincia a pesare quanto «ana». Per una M arancione davvero «maiuscola» bisognerebbe ridisegnare il simbolo con le facce più alte, cioè cambiare il logo e non solo la firma.

### 3d. La M arancione grande come una maiuscola (prova del 13/12, la più vicina alla richiesta)

Richiesta di Lorenzo: «Deve essere tipo risultare con una M grande e la N, ANA piccola». Qui è **la M arancione**, non il cubo intero, a stare a «ana» come la M maiuscola di Figtree sta a «ana».

| Voce | Valore (millesimi di em, Figtree 700) |
|---|---|
| M arancione | dalla linea di base a 700; il piede a punta scende di 8 sotto la linea |
| «ana» | alta 500 (altezza della x), Figtree 700, crenatura a–n −30, n–a −12 |
| Rapporto M / «ana» | 1,40, come in «Mana» scritto in Figtree |
| Cubo intero | circa 1214 di altezza: 342 sopra la maiuscola, 172 sotto la linea di base. È 1,7 volte il cubo della sezione 3c |
| Spazio fra M arancione e «a» | 62, come fra M e a in «Mana» |
| «GROUP» | Figtree 600 al 28%, spaziatura +320. Due posizioni: sotto «ana» (`group-ana`) o centrato sotto tutta la parola, sotto il cubo (`group-tutto`) |

File: `firma-cubo-m/m-grande/mana-firma-mgrande-group-{ana,tutto}-{chiaro,scuro,trasparente}.svg/.png`.

Così si legge «Mana» con la M grande, anche a 120 px. Il cubo sporge sopra e sotto la riga come una lettera iniziale.

## 4. Misure minime

- **Simbolo:** 24 px di lato con il disegno normale. Sotto i 24 px si usano i favicon disegnati a pixel: `favicon/favicon-16.*` per 16 px e `favicon/favicon.svg` / `favicon-32.png` per 32 px.
- **Logo orizzontale:** 120 px di larghezza (sotto, «GROUP» non si legge più).

## 5. Cosa non fare

- Non cambiare l'arancione e non scurirlo.
- Non aggiungere ombre, sfumature, riflessi o contorni al logo piatto.
- Non ruotare il cubo e non cambiare la prospettiva.
- Non staccare la M in un altro colore.
- Non usare i favicon a pixel sopra i 32 px, né il simbolo normale sotto i 24 px.
- Non mettere il logo su foto o fondi con poco contrasto. Si usa su bianco, su avorio o su nero.
- Non ricomporre «Mana / GROUP» con il font: si usa il file.

## 6. File e uso

| File | Uso |
|---|---|
| `svg/mana-simbolo-chiaro.svg` | simbolo su bianco (con fondo) |
| `svg/mana-simbolo-trasparente.svg` | simbolo senza fondo, per fondi chiari (le fughe prendono il colore del fondo) |
| `svg/mana-simbolo-scuro.svg` | simbolo su nero |
| `svg/mana-simbolo-mono-nero.svg` / `-mono-bianco.svg` | a un colore: timbri, incisioni, documenti in bianco e nero |
| `svg/mana-logo-chiaro.svg` / `-scuro.svg` / `-trasparente.svg` | logo orizzontale |
| `svg/mana-icona-app.svg` | icona su quadrato bianco con angoli r 112 su 512 |
| `svg/mana-profilo.svg`, `png/mana-profilo-1024.png`, `-400.png` | foto profilo (LinkedIn, Instagram): progettata per il ritaglio circolare |
| `favicon/favicon.svg` | favicon vettoriale (griglia 32 px) |
| `favicon/favicon.ico` | 16, 32 e 48 px insieme, per i browser vecchi |
| `favicon/favicon-16.png`, `-32.png`, `-48.png` | favicon PNG (16 e 32 disegnati a pixel, 48 dal simbolo) |
| `favicon/apple-touch-icon.png` | 180 px, iPhone (iOS arrotonda da solo) |
| `favicon/icon-192.png`, `icon-512.png` | manifest web (`purpose: any`) |
| `favicon/icon-maskable-512.png` | manifest web (`purpose: maskable`), simbolo all'86% |
| `png/mana-anteprima-social-1200x630.png` | anteprima quando si condivide un link (og:image), logo su avorio |
| `png/*-1024.png`, `png/*-2452.png` | PNG grandi per documenti e presentazioni |
| `firma-cubo-m/mana-firma-m-{1,2,3}-{chiaro,scuro,trasparente}.svg/.png` | firma «cubo + ana», in prova (sezione 3b) |
| `firma-cubo-m/maiuscola/mana-firma-maiuscola-{esatta,ottica,ottica-forte}-{chiaro,scuro,trasparente}.svg/.png` | il cubo come M maiuscola, in prova (sezione 3c) |
| `firma-cubo-m/m-grande/mana-firma-mgrande-group-{ana,tutto}-{chiaro,scuro,trasparente}.svg/.png` | la M arancione grande come una maiuscola, in prova (sezione 3d) |

Nel `<head>` del sito:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<meta property="og:image" content="https://managroup.ai/mana-anteprima-social-1200x630.png">
```

## 7. Il cubo del sito che diventa il logo

Idea di Lorenzo del 13/12: alla fine dell'animazione della home, il cubo 3D non porta più il logo stampato sulla faccia davanti, **diventa lui il logo**.
Riferimento: la prova 3D `raw/design/2026-12-13-logo-rubik-b3-prova-3d-v1.html`, anche come artefatto. È fuori dal sito, e decidere se e come metterla nel sito spetta a Simona.

Sequenza della prova (9,6 s):
1. **0–6 s:** il cubo nero laccato 3×3×3 gira e fa qualche mossa, poi le disfa (si risolve).
2. **6,0–7,5 s:** i 27 cubetti si ricompongono in un 2×2×2 di 8 cubetti. Deve sembrare un oggetto che si riorganizza, non uno stacco.
3. **7,45–9,46 s:** il cubo ruota fino alla posa esatta del simbolo, e la camera passa da prospettiva a **ortografica**:
   - imbardata 45° (`Math.PI / 4`);
   - beccheggio `asin(1/√3)` ≈ 35,264°;
   - si guarda lungo la diagonale del cubo, così la sagoma coincide con il disegno 2D;
   - il cubo scende di 4,5/512 del lato, la stessa correzione ottica del simbolo.
4. **7,5–9,4 s:**
   - la **M è stampata sulle facce come una forma unica**, non adesiva per adesivo, così la V resta;
   - i corpi dei cubetti passano dal nero laccato al **bianco**, perché sono le fughe bianche del logo;
   - le luci e i riflessi si spengono, così alla fine i colori sono esattamente quelli del logo (#FF5A1F, #000000, #FFFFFF).

Valori della prova: lacca `#111113`, ruvidità 0,178, metallicità 0,07; raggio degli spigoli 0,071 del cubetto.

Da correggere prima di portarla nel sito:
- **Fondo finale:** la prova passa dall'avorio al bianco puro. Nel sito deve restare **avorio #F8F5EF**, e le fughe del cubo devono essere avorio, non bianche.
- **Arancione sotto le luci:** a metà sequenza diventa color ruggine. Nel sito l'arancione deve restare #FF5A1F anche quando è illuminato, per esempio con un'emissione o con un materiale che non lo scurisce.

Alternativa scartata: tenere il 3×3×3 e stampare la M su facce 3×3 (nove tessere sopra). È simile al logo ma non uguale. Si vede nella tavola B3, sezione «Il cubo sul sito».

## 8. Punti ancora deboli

- **Favicon 16 px:** è affollato, le quattro tessere diventano crocette. Si legge ma non è pulito.
- **Arancione ruggine e fondo bianco nella prova 3D:** vedi sopra.
- **Immagini fisse del cubo 2×2:** nella tavola ogni adesivo è un quadrato intero, quindi la M perde la V. La regola giusta è quella della prova 3D: M stampata come forma unica.
