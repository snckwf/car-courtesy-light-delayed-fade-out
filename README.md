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
