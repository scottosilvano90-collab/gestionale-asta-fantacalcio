# ⚽ Gestionale Asta Fantacalcio

![Gestionale Asta Fantacalcio](social-preview.png)

![GitHub Pages](https://img.shields.io/badge/demo-live-2F7D52?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-C77F1F?style=flat-square)
![No build step](https://img.shields.io/badge/dipendenze-zero-2E6CA6?style=flat-square)

Uno strumento gratuito e autosufficiente per gestire l'asta del fantacalcio in tempo reale — budget, obiettivi per ruolo, copertura della rosa e schieramento, tutto in un'unica pagina HTML che gira nel browser, senza installazioni.

**[👉 Apri la demo live](https://scottosilvano90-collab.github.io/gestionale-asta-fantacalcio/)**

## Cosa fa

- **Classic o Mantra** — scegli la modalità della tua lega, cambia ruoli, liste e moduli di conseguenza.
- **Crediti, squadre e rosa configurabili** — imposta budget, numero di squadre in lega e quanti Portieri/Difensori/Centrocampisti/Attaccanti vuoi, la griglia si adatta da sola.
- **Griglia obiettivi** — per ogni slot della rosa scrivi il giocatore che punti, il prezzo atteso, il tuo tetto massimo di rilancio; durante l'asta segui la **Fascia** (OK / Rilancia / Stop) mentre il prezzo sale.
- **Ripianifica strategia** — un bottone ricalcola i tetti di rilancio sui giocatori ancora da prendere in base al budget realmente rimasto, non a quello di partenza.
- **Copertura ruoli live** — quanti giocatori per ruolo ti mancano rispetto ai moduli che intendi schierare.
- **Schieramento** — tutti gli 11 moduli ufficiali del sistema Mantra (3-4-3, 3-4-1-2, 3-4-2-1, 3-5-2, 3-5-1-1, 4-3-3, 4-3-1-2, 4-4-2, 4-1-4-1, 4-4-1-1, 4-2-3-1): scegline due da confrontare, vedi subito chi hai già preso in ogni casella.
- **Listone integrato** — 496 calciatori di Serie A con prezzo atteso, ruolo Mantra e titolarità; cercali, segna chi è già stato chiamato da qualcuno all'asta.
- **Tracker rivali** — tieni d'occhio crediti spesi e slot presi dalle altre squadre in lega.
- **Note personali** — un riquadro libero per scrivere le regole della tua lega, scenari particolari, rigoristi, tutto quello che ti serve avere sottomano.

Tutti i dati restano **nel browser di chi lo usa** (localStorage): niente server, niente account, niente dati condivisi tra utenti.

## Come si usa

1. Apri la [demo live](https://scottosilvano90-collab.github.io/gestionale-asta-fantacalcio/) oppure scarica `index.html` e aprilo nel browser.
2. Compila il pannello **Impostazioni lega** in cima: modalità, crediti, squadre, composizione rosa.
3. Riempi la griglia con i tuoi obiettivi mentre prepari l'asta.
4. Durante l'asta: aggiorna prezzo pagato quando prendi un giocatore, usa **Ripianifica strategia** ogni tanto, tieni aggiornato il pannello Rivali.

## Pubblicare la tua copia (fork o repo tuo)

Questo è un singolo file HTML senza dipendenze esterne: basta caricarlo su GitHub e attivare **GitHub Pages** per avere un link pubblico da condividere.

```bash
git init
git add .
git commit -m "Prima versione gestionale asta fantacalcio"
git branch -M main
git remote add origin https://github.com/<tuo-utente>/<nome-repo>.git
git push -u origin main
```

Poi, dalle impostazioni del repository su GitHub: **Settings → Pages → Source: main branch, cartella `/ (root)`** — il link comparirà in cima alla stessa pagina (ci mette qualche minuto ad attivarsi la prima volta).

## Contribuire

Se ti manca un modulo, un ruolo, o hai un'idea per migliorarlo, apri pure una [Issue](https://github.com/scottosilvano90-collab/gestionale-asta-fantacalcio/issues) o una Pull Request.

## Licenza

[MIT](LICENSE) — fai quello che vuoi con questo file: usalo, modificalo, condividilo con la tua lega.
