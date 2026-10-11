# Luci di cortesia per auto con spegnimento ritardato e dissolvenza

> 📖 **Articolo completo con schema, foto e spiegazioni passo passo:**  
> **[Luci di cortesia per auto con spegnimento ritardato e dissolvenza – www.emgi.it](https://www.emgi.it/2026/10/05/luci-cortesia-auto-spegnimento-ritardato/)**
>
> Altri progetti di elettronica, Arduino, ESP32, Home Assistant e stampa 3D su **[www.emgi.it](https://www.emgi.it)**

![Luci di cortesia per auto con spegnimento ritardato e dissolvenza](immagini/cover-luci-cortesia-auto.png)

Sali in macchina, chiudi la portiera e la plafoniera si spegne di colpo: proprio quando devi infilare la chiave, allacciare la cintura o cercare qualcosa nel cruscotto. Con **due transistor, due resistenze, un diodo e un condensatore** si ottiene lo spegnimento ritardato: dopo la chiusura della portiera la luce resta accesa e si **affievolisce gradualmente**, spegnendosi del tutto dopo circa **10 secondi**. Il circuito si collega con due soli fili e a riposo non consuma nulla.

TR1 (PNP) e TR2 (NPN di potenza) sono collegati in **Darlington complementare**: il collettore di TR1 pilota la base di TR2, e TR2 è messo **in parallelo all’interruttore della portiera**. Quando TR2 conduce, per la lampada è come se la portiera fosse ancora aperta.

## Componenti e costo

| Rif. | Componente | Prezzo indicativo |
|---|---|---|
| R1 | Resistenza 10 kΩ 1/4 W | 0,05 € |
| R2 | Resistenza 1 kΩ 1/4 W | 0,05 € |
| C1 | Elettrolitico 100 µF 25 V | 0,20 € |
| DS1 | Diodo 1N4007 | 0,10 € |
| TR1 | BC557B (PNP) – va bene anche BC327 | 0,15 € |
| TR2 | TIP41C (NPN, TO-220) – oppure TIP33C se vuoi più margine | 0,50 € (TIP33C 1,50–3 €) |
| — | Morsettiera 2 poli passo 5 mm | 0,30 € |
| — | Basetta millefori ~ 5 × 7 cm (ne basta un pezzo) | 0,50–1 € |
| — | Vite M3 + dado, guaina termorestringente | 0,10 € |
|  | **Totale** | **circa 2–5 €** |

Per una plafoniera normale (5–10 W, cioè 0,4–0,8 A) il **TIP41C** è più che sufficiente e non serve aletta. Se la stessa linea alimenta più luci (abitacolo, specchietti, bagagliaio) e la corrente supera 1,5–2 A, usa un **TIP33C** e fissalo a una piccola aletta.

## Collegamenti elettrici

![Schema elettrico](schema/schema_luci_cortesia.png)

TR1 (PNP) e TR2 (NPN di potenza) sono collegati in **Darlington complementare**: il collettore di TR1 pilota la base di TR2, e TR2 è messo **in parallelo all'interruttore della portiera**. Quando TR2 conduce, per la lampada è come se la portiera fosse ancora aperta.

### Montaggio sulla millefori (circa 3 × 4 cm), dal componente più basso al più alto

1. **R1 e R2**.
2. **DS1** con la fascetta del catodo rivolta verso il punto **A** (il filo che va alla lampada).
3. **C1** rispettando la polarità: **+** verso R1/R2, **−** a massa.
4. **TR1 (BC557B)** — lato piatto davanti, piedini in basso, da sinistra: **C – B – E**.
5. **Morsettiera** a due poli per i fili A e B.
6. **TR2 (TIP41C)** — scritta davanti, piedini in basso, da sinistra: **B – C – E**. Piega i piedini a “L” a 5 mm dal corpo e fissalo con vite M3 e dado.

Controlla sempre il datasheet dei transistor che hai in mano: alcuni equivalenti hanno piedinatura diversa.

### Collegamento in auto

| Morsetto | Va collegato a |
|---|---|
| **B** | massa della carrozzeria (punto ben pulito) |
| **A** | filo tra interruttore della portiera e lampada della plafoniera (quello che va a massa a portiera aperta) |

- ⚠️ **Invertendo A e B i transistor si danneggiano.** Prima di collegare misura con il tester: a portiera **chiusa** il filo per A deve avere circa **+12 V** verso massa, a portiera **aperta** **0 V**.
- Prova al banco: alimentatore 12 V, lampadina 5 W e un pulsante al posto dell'interruttore della portiera. Rilasciando il pulsante la lampadina deve restare accesa e spegnersi lentamente.
- Isola le saldature con guaina termorestringente e tieni la basetta lontana da parti metalliche.

## Contenuto del repository

| Percorso | Descrizione |
|---|---|
| `schema/schema_luci_cortesia.svg` | Schema elettrico |
| `schema/schema_luci_cortesia.png` | Schema elettrico |
| `simulazione/luci_cortesia_auto.circuitjs.txt` | Circuito per il simulatore CircuitJS |
| `immagini/` | Foto e immagini dell'articolo |

## Come si usa

1. Lo schema è in [`schema/`](schema) (SVG e PNG).
2. Il file [`simulazione/luci_cortesia_auto.circuitjs.txt`](simulazione) si importa in [CircuitJS](https://www.falstad.com/circuit/circuitjs.html) da *File → Import From Text* per simulare il circuito.
3. Componenti, montaggio su millefori e collegamento in auto sono spiegati passo passo nell'articolo.

Schema dei collegamenti, dettagli e risoluzione dei problemi: **[articolo su www.emgi.it](https://www.emgi.it/2026/10/05/luci-cortesia-auto-spegnimento-ritardato/)**.

## Immagini

<p>
<img src="immagini/schema_luci_cortesia.png" width="32%">
</p>

## Licenza

- Schemi, simulazione e immagini: [CC BY-SA 4.0](LICENSE)

---

**Autore:** Massimiliano Sandrin – **[eMGi.it](https://www.emgi.it)** · Domande e commenti sotto l'[articolo sul sito](https://www.emgi.it/2026/10/05/luci-cortesia-auto-spegnimento-ritardato/).
