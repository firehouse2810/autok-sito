# autok-sito

Sito statico di AutOK (IT/EN), sulla struttura del sito di SalvadApp. Nessuna build: `index.html` + `assets/` (PDF di Privacy e Termini).

- Pubblicazione: GitHub Pages dal ramo principale, cartella radice (`.nojekyll` incluso).
- L'icona dell'app e' in `assets/icon.png` e `assets/favicon.png`.
- Il link di Google Play va aggiunto quando l'app e' pubblica (oggi c'e' solo "In arrivo su Google Play").
- I PDF in `assets/` si aggiornano copiando quelli generati da `tools/legal` nel progetto dell'app.

## 02/11/2026
- Tolte tutte le frasi su "un veicolo gratis, poi sblocchi" (badge, "Aggiungi la tua auto", sezione dedicata): ora "Gratuita, senza acquisti" (nella versione attuale).
- I quattro PDF in `assets/` sono rigenerati dai testi di Privacy e Termini senza acquisti, con data 2 novembre 2026 ed email `sviluppo.app.am@gmail.com` (la stessa del sito).
- Aggiunte due pagine web normali, `privacy.html` e `termini.html` (italiano e inglese, con il selettore IT/EN): Google Play non accetta un PDF come indirizzo delle norme sulla privacy. Indirizzo da dare a Play Console: `https://firehouse2810.github.io/autok-sito/privacy.html`. I PDF restano scaricabili dalla sezione Documenti.

## 18/12/2026 (app 3.1)
- Testi di index.html passati da "auto" a "veicoli" (titolo, descrizione, titolo hero, "Aggiungi il tuo veicolo", elenco dei tipi: auto, moto, scooter, ciclomotori, monopattini, furgoni, camion, camper; nota sulle ruote anteriore/posteriore dei due ruote). Resta "In arrivo su Google Play" (solo testo, nessun logo).
- privacy.html e termini.html (italiano): "auto" -> "veicoli" in due frasi; i quattro PDF in assets/ (e in res/raw dell'app) sono rigenerati con tools/legal/generate_legal.py.
- Data dei documenti legali aggiornata a 18 dicembre 2026 (md, PDF e pagine web).

## 25/12/2026 - Feste
- `index.html`: dall'8 dicembre al 6 gennaio (data del visitatore) fondo blu notte, neve, icona col cappello (`assets/icon_natale.png`) e «AVLAM App vi augura Buone Feste» (IT/EN). Si accende e si spegne da solo. Prova: aggiungere `?natale=1` o `?natale=0` all'indirizzo. Privacy e Termini invariati.

## 29/12/2026 (app 3.5.0)
- `termini.html` (IT/EN) e `assets/termini_it.pdf`, `assets/termini_en.pdf`: uguali ai Termini dentro l'app, data 29 dicembre 2026. Due punti in piu' nella sezione 6: i dati inseriti sono responsabilita' dell'utente; le date calcolate sono indicative. Privacy invariata (18 dicembre 2026).
- `index.html`: aggiunti batteria, autobus, rimorchi, carrelli, roulotte, porta-barca, assi e tachigrafo (IT/EN). Pubblicata il 29/12/2026. Resta "In arrivo su Google Play": l'app non ha ancora una pagina pubblica; quando ci sara', il link e' `https://play.google.com/store/apps/details?id=com.mazziotti.autok`.
