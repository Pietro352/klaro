# Klaro AI — Intelligenza artificiale

> Applicazione web di chat AI **single-file** (HTML + CSS + JS), in italiano, con generazione di immagini, spazi di lavoro dedicati, cronologia conversazioni e integrazioni esterne.

---

## Panoramica

**Klaro AI** è un'app di chat con intelligenza artificiale contenuta in un unico file HTML. Non richiede build, backend proprio o installazione: basta aprire il file nel browser. L'interfaccia è interamente in italiano, con supporto alla matematica (KaTeX), gestione degli allegati (immagini e file) e una cronologia conversazioni persistente in locale.

## Funzionalità principali

- 💬 **Chat AI** — conversazioni con più modelli selezionabili (menu a tendina in alto):
  - `light` — modello base
  - `turbo` — risposte più veloci
  - `plus` — qualità superiore
  - `maxchat` / `maxthink` — tier "Klaro Max" (con upsell)
- 🎨 **Generazione immagini** — creazione immagini da prompt, con opzione qualità (HQ) e azioni su ogni immagine (copia, condividi, scarica, zoom).
- 🖼️ **Allegati** — caricamento immagini e file (anteprima in stile "chip" prima dell'invio, trascina-e-rilascia sulla pagina, screenshot).
- 📓 **Spazio "Quaderno"** — sezione dedicata alla scansione/descrizione di immagini di compiti (homework) tramite visione AI, con modelli dedicati.
- 🧠 **Modalità di ragionamento** — toggle "deep think" e slider **Budget ↔ Intelligenza** (reasoning effort) nel menu modello.
- 🔍 **Ricerca web / contesto** — arricchimento delle risposte con fonti (Wikipedia in italiano e inglese, Unsplash per le foto).
- 🕘 **Cronologia conversazioni** — pannello laterale con ricerca per sezione (chat/quaderno), eliminazione singola, persistenza in `localStorage`.
- 🗂️ **Progetti** — assegnazione delle conversazioni a progetti personalizzati.
- 🔌 **Connettori** — integrazioni opzionali via OAuth/API: **GitHub** (repos), **Todoist** (tasks), **Gmail** (messaggi non letti).
- 📊 **Gestione quota** — banner e indicatore di utilizzo quando il limite richieste è esaurito, con log rate-limit locale.
- 🎨 **Temi multipli** — la UI supporta diversi stili (dark "night" con accento ambra, terminal green, Gemini-like light, dark minimal), switchabili via attributo `data-theme` e token CSS.

## Tecnologie

| Componente | Uso |
|---|---|
| **Puter.js** (`js.puter.com/v2/`) | Backend AI principale (chat e auth) |
| **KaTeX 0.16.11** | Rendering formule matematiche |
| **Google Fonts** | Instrument Sans, DM Sans, Manrope |
| **Pollinations** | Fallback generazione immagini |
| **Groq / OpenRouter** | Provider LLM alternativi (via funzioni `callGroq*`, `callOpenRouter*`) |
| **Gateway custom** | `pietro-gateway...workers.dev` per chiamate proxy |
| **Wikipedia API** | Ricerca web / foto (IT + EN) |
| **Unsplash** | Foto nelle risposte |
| **localStorage / IndexedDB** | Cronologia, impostazioni, media DB |

## Struttura del progetto

Il tutto vive in **un unico file**:

```
index.html
├── <head>          # font, KaTeX, Puter.js, icone inline (base64)
├── <style>         # ~tema CSS: token, layout, temi multipli sovrapposti
└── <body>
    ├── sfondo (orbs / grid / overlay noise)
    ├── navbar      # logo, selettore modello, trigger cronologia
    ├── toolbar     # tab sezione + toggle modalità
    ├── chat card   # header, area messaggi, input con allegati
    ├── pannello cronologia (slide-over)
    ├── modali      # upgrade Max, skills, connettori, progetti
    ├── attach menu, drop overlay, toast
    └── <script>    # logica applicativa (~funzioni JS)
```

## Avvio

1. Apri il file `index.html` in un browser moderno (Chrome, Edge, Firefox, Safari).
2. Nessun passaggio di build o `npm install` necessario.
3. Consigliato servirlo via HTTP per evitare restrizioni CORS di alcune API:

```bash
python3 -m http.server 8000
# poi visita http://localhost:8000
```

## Utilizzo

| Azione | Come |
|---|---|
| Nuova chat | Pulsante "+" nel pannello cronologia |
| Cambiare modello | Click sul nome modello in alto → menu |
| Reasoning effort | Menu modello → slider "Budget ↔ Intelligenza" |
| Allegare file | Pulsante **+** nell'input, o trascina il file nella pagina |
| Generare immagini | Seleziona il modello/sezione immagini e descrivi l'immagine |
| Scansione compiti | Passa allo spazio **Quaderno** dalla toolbar |
| Cronologia | Icona menu in alto a sinistra |
| Connettori | Dal menu allegati → apri il modale connettori e collega GitHub/Todoist/Gmail |

## Configurazione e storage locale

Le preferenze sono salvate in `localStorage` con prefisso `klaro-`:

| Chiave | Contenuto |
|---|---|
| `klaro-space` | Sezione attiva (`chat` / `quaderno`) |
| `klaro-selected-model` / `klaro-model-<space>` | Modello attivo per sezione |
| `klaro-last-chat-model` | Ultimo modello usato in chat |
| `klaro-effort` | Livello reasoning effort |
| `klaro-image-hq` | Qualità immagini HQ on/off |
| `klaro-max-active` | Stato abbonamento Max |
| `klaro-photos` | Riferimenti immagini salvate |

## Note

- L'app dipende da servizi di terze parti (Puter, Groq, OpenRouter, Pollinations, Wikipedia, Unsplash); richiede connessione internet.
- Le API key per i connettori vengono inserite dall'utente nel modale dedicato e restano nel browser.
- Alcune funzionalità "Max" sono dietro upsell/attivazione (`activateMax`).
- Il file contiene loghi e icone inline in base64: è autosufficiente ma di grandi dimensioni (~380 KB).

## Screenshot del flusso

```
┌─────────────────────────────────────────┐
│  ☰   Klaro AI · [modello ▾]            │
├─────────────────────────────────────────┤
│  [Chat] [Quaderno]  ⚡ 🧠 🔍           │
├─────────────────────────────────────────┤
│                                         │
│         ✦  Ciao, sono Klaro             │
│            Come posso aiutarti?         │
│                                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐       │
│  │ Sug │ │ Sug │ │ Sug │ │ Sug │       │
│  └─────┘ └─────┘ └─────┘ └─────┘       │
│                                         │
├─────────────────────────────────────────┤
│  [+]  Scrivi un messaggio...        ➤  │
└─────────────────────────────────────────┘
```

---

*README generato automaticamente dall'analisi del file sorgente.*
