# Klaro AI

Un'interfaccia di chat AI moderna, veloce e deployabile su GitHub Pages.

## Stack

- **Frontend** — HTML/CSS/JS vanilla, zero framework, zero build step
- **LLM** — [Groq](https://groq.com)
- **Image generation** — [Pollinations](https://pollinations.ai) (endpoint pubblico, chiamato direttamente dal browser)
- **Foto a fine risposta** — [Unsplash](https://unsplash.com/developers) con [Wikipedia](https://www.wikipedia.org) come ripiego (vedi sotto)
- **Klaro Max** — [Puter.js](https://puter.com) (client-side, nessuna chiave tua: l'utente paga col proprio account Puter)

## Chiavi API

Le chiavi (Groq, OpenRouter, Unsplash) **non sono nel sito né nel repository**: stanno come secret di un worker Cloudflare, il repo `api-gateway`. Il sito chiama il gateway (`/groq`, `/openrouter`, `/unsplash`) e il gateway aggiunge la chiave lato server, con controllo dell'origine e limite di richieste per IP.

Per cambiare o ruotare una chiave: `cd api-gateway && npx wrangler secret put GROQ_API_KEY` (o `OPENROUTER_API_KEY`, `UNSPLASH_ACCESS_KEY`). Non serve rifare il deploy del sito.

Per attivare Pages: **Settings → Pages → Source → GitHub Actions** (una volta sola). Ogni push su `main` fa il deploy automatico.

Il tachimetro in basso a destra limita già i danni lato client (blocca l'invio oltre 15 richieste/minuto su Free e Turbo); il limite vero per IP è nel gateway.

## Foto a fine risposta

Dopo una risposta lunga e "visiva" (luoghi, animali, cibo, natura…), Klaro mostra una foto coerente con l'argomento. Una piccola richiesta a Groq decide se serve la foto e con quale parola chiave; poi si cerca su Unsplash (o prima su Wikipedia se l'argomento è un luogo/animale/oggetto preciso). Non compare per codice, saluti, argomenti sensibili o persone.

La Access Key di Unsplash (da [unsplash.com/developers](https://unsplash.com/developers)) è un secret del gateway (`UNSPLASH_ACCESS_KEY`). Se Unsplash non risponde, si usa solo Wikipedia.

Note: la modalità demo di Unsplash ha **50 richieste all'ora per tutta l'app** (non per utente); superato il limite si passa in automatico a Wikipedia. La scelta della foto conta come una richiesta Groq in più nel tachimetro. Per spegnere le foto dal browser: `localStorage.setItem('klaro-photos', 'off')`.

## Sviluppo locale

Servi la cartella su `localhost:8000`, `8080` o `5500` (il gateway accetta queste origini) e apri la pagina:

```bash
python3 -m http.server 8000
```
