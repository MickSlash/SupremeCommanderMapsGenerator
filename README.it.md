# Supreme Commander: Forged Alliance — Generatore di mappe

Una piccola web app che genera mappe casuali per *Supreme Commander: Forged Alliance* e le raccoglie in una galleria
condivisa. Una pagina Next.js invia le impostazioni a un servizio Flask. Il servizio esegue il generatore open source
[Neroxis Map Generator](https://github.com/FAForever/Neroxis-Map-Generator), comprime ogni mappa per il gioco e la
salva in PocketBase. Ogni pagina aperta vede comparire la nuova mappa senza ricaricare.

[English](README.md)

![Generazione di una mappa che compare nella galleria](docs/media/demo.gif)

## Cosa fa

- **Scegli le impostazioni.** Numero di giocatori (2–16), quante mappe generare (fino a 10 per richiesta, valore
  predefinito), dimensione e stile del terreno. La pagina propone 5, 10 o 20 km; l'API accetta qualsiasi dimensione da 128 a 2048.
- **Genera e impacchetta.** Il servizio esegue il generatore e crea per ogni mappa un `.zip` da copiare nella
  cartella delle mappe del gioco, insieme all'immagine di anteprima.
- **Condividi i risultati.** La galleria mostra tutte le mappe generate, con anteprima e link per scaricarle, e si
  aggiorna in tempo reale grazie alle sottoscrizioni realtime di PocketBase.

| Impostazioni | Risultato |
|---|---|
| ![Impostazioni di generazione](docs/media/form.jpg) | ![Una mappa appena generata](docs/media/generated.jpg) |

## Come funziona

```mermaid
flowchart LR
  B["Browser<br/>pagina Next.js"] -- "impostazioni (form POST)" --> F["Servizio Flask<br/>Python"]
  F -- "java -jar, lista di argomenti" --> N["Neroxis Map Generator<br/>Java"]
  F -- "zip + anteprima" --> P[("PocketBase<br/>record e file")]
  P -- "realtime: nuova mappa" --> B
  B -- "galleria al caricamento" --> P
```

- **Servizio Flask** (`server/supremeCommanderMap.py`).
  - Controlla i numeri ricevuti; uno stile del terreno sconosciuto diventa `LAND_BRIDGE`.
  - Esegue il generatore con una lista di argomenti e senza shell, in una cartella temporanea per ogni richiesta.
  - Legge le cartelle di output dal log del generatore, comprime ogni mappa e carica zip e anteprima su
    PocketBase. Alla fine cancella la cartella temporanea.
- **Pagina Next.js** (`src/pages/index.js`). Costruisce la galleria lato server leggendo da PocketBase, poi si
  iscrive ai nuovi record: le mappe generate da chiunque compaiono in cima.
- **PocketBase** conserva i record delle mappe e i loro file.

## Tecnologie

| Parte | Tecnologie |
|---|---|
| Frontend | Next.js 13 (pages router), React 18, Tailwind CSS, axios, SweetAlert2, SDK JavaScript di PocketBase |
| Backend | Python 3, Flask 3, Flask-CORS, SDK Python di PocketBase |
| Archivio | PocketBase 0.12 |
| Generatore | Neroxis Map Generator 1.8.8 (Java) |

## Avvio in locale

**Requisiti**: Node.js 18+, Python 3.10+, Java 17 o successivo e [PocketBase](https://pocketbase.io) **0.12.x**: l'SDK
JavaScript usato qui è per quella versione. I passaggi sono stati provati il 30/11/2026 con PocketBase 0.12.3 e
Java 25.

1. **PocketBase.**
   1. Avvialo: `./pocketbase serve --http=127.0.0.1:8090`.
   2. Crea un account admin su `http://127.0.0.1:8090/_/`.
   3. Crea una collezione `supremecommandermaps` con questi campi:
      - `map_name` (testo), `map_id` (testo), `giocatori` (testo);
      - `map_zip` (file, uno solo) e `map_img` (file, uno solo). Alza la dimensione massima dei file, ad esempio
        a 50 MB: una mappa da 10 km compressa pesa già 1–2 MB, e quelle da 20 km sono più grandi.
   4. Imposta le regole List, View e Create come pubbliche (vuote): il servizio Flask scrive senza login.
2. **Configurazione.** Esegui `cp .env.example .env`. I valori predefiniti puntano a `127.0.0.1`.
3. **Backend.**
   ```bash
   pip install -r server/requirements.txt
   python server/supremeCommanderMap.py     # http://127.0.0.1:5000
   ```
4. **Frontend.**
   ```bash
   npm ci
   npm run dev                               # http://localhost:3000
   ```

## Test

```bash
npm run test:backend
```

8 test unitari (`unittest`), tutti superati il 30/11/2026. Coprono:
- la validazione dei parametri;
- la lettura dell'output del generatore;
- la ricerca dell'anteprima e la creazione dello zip;
- la chiamata al generatore: il test controlla che non avvenga con `shell=True`;
- il caricamento su PocketBase, con un client costruito sull'interfaccia del vero SDK: chiamare un metodo che
  l'SDK non ha fa fallire il test.

GitHub Actions li esegue a ogni push, insieme a `npm run build`.

Gli screenshot e la GIF vengono da una prova reale in locale del 30/11/2026, con mappe generate dalla pagina e
dall'API.

## Stato e limiti

- **Solo per uso locale o in una rete privata.**
  - Non ci sono account né limiti di frequenza, CORS accetta qualsiasi origine e il server di sviluppo di Flask
    ascolta su tutte le interfacce di rete.
  - La generazione usa molta CPU: così com'è, il servizio non va esposto su Internet.
- **Dipendenze vecchie.** Next.js 13.1 e l'SDK di PocketBase 0.12 sono datati. Il 30/11/2026 `npm audit` segnalava
  23 avvisi nelle dipendenze di esecuzione (2 critici, 12 alti), soprattutto in Next.js, axios e nei pacchetti che
  si portano dietro. Aggiornarle è il prossimo passo.
- **Immagini.** `next.config.js` permette all'ottimizzatore di immagini di caricarle da qualsiasi host.
- **Errori.** Le risposte di errore includono il testo d'errore del generatore.
- **Risorse.** La chiamata al generatore non ha un timeout, e gli zip restano in `server/maps/` dopo il caricamento.
- **Lingua.** L'interfaccia è in italiano.

## Come è stato sviluppato

L'idea e una prima versione sono mie, del 2023; nel settembre 2026 l'ho riscritto a mano. Nel novembre 2026 ho
lavorato con un agente di programmazione IA (Claude) a due correzioni, al test del caricamento, alla CI e a questa
documentazione. Le due correzioni riguardano il caricamento delle mappe, che falliva dopo aver salvato i file, e le
anteprime della galleria, che erano alte 0 px.

## Licenza

- **Il mio codice**: [MIT](LICENSE).
- **Il generatore.** `server/NeroxisGen_1.8.8.jar` è il Neroxis Map Generator di Peter Ziegler e dei suoi
  collaboratori, con licenza MIT. I dettagli sono in [NOTICE.md](NOTICE.md).
- **Il gioco.** *Supreme Commander: Forged Alliance* è un marchio dei rispettivi proprietari. Questo è un progetto
  amatoriale, non affiliato con loro, e non contiene file del gioco.
