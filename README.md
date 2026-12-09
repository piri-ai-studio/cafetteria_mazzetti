# Caffetteria Mazzetti

Gestionale per la Caffetteria Mazzetti di Asti (Corso Vittorio Alfieri 357, Pinacoteca): calendario degli eventi, tavoli e prenotazioni, QR code del menu per tavolo, orari di Google Maps, recensioni.

Artefatto: https://claude.ai/artifact/RKwiXpR3KNZJ8WQ6QCmR5m · file: `gestionale/index.html`

## Funzioni
- **Calendario**: eventi del mese, nuovo evento dal «+» su un giorno, trascinamento su un altro giorno con Annulla, stato bozza / pubblicato / da ripubblicare, giorni con orario speciale.
- **Evento**: titolo, data, ora, tipo, prezzo, prenotazione, foto e colore; post 4:5 e storia 9:16 generati su canvas e scaricabili; «Condividi» con l'animazione pubblica-ovunque (testo → grafica → Google Maps, Instagram, Facebook, sito) e anteprime simulate sui tre social.
- **Tavoli**: 12 tavoli in tre zone, giorni in fila (oggi, domani, dopodomani…) e mini calendario, turni pranzo e sera, coperti, prenotazione su un tavolo libero, richieste dal sito con risposta già calcolata (aperto? tavoli liberi?) e Conferma che assegna il tavolo più adatto, campo «Inviato da» per chi manda clienti, anteprima del modulo del sito.
- **QR code**: QR del menu per ogni tavolo (`caffetteriamazzetti.it/menu?tavolo=N`) su un cartoncino da tavolo; «Scannerizza il QR code» fa partire l'animazione della mano col telefono che inquadra e apre il menu; accanto il menu con i piatti veri del sito, modificabile (nome, prezzo, disponibile oggi, aggiungi e togli) e aggiornato subito sul telefono; cartoncino 4:5 da scaricare.
- **Orari**: settimana e giorni speciali (anche dopo mezzanotte), «aperto ora», anteprima della scheda Google Maps, avviso se il sito non è allineato, «Condividi gli orari» su Maps, sito, Instagram e Facebook, post e storia degli orari in quattro colori, Reset con Annulla.
- **Recensioni**: Google e Tripadvisor, filtri, risposta suggerita in italiano e inglese firmata da Riccardo, Valeria e lo staff.

## Tecnica
Un solo file HTML senza framework. Stato in `localStorage` (`caffetteriamazzetti-gestionale-demo-v1`). Grafiche disegnate su canvas con Amatic SC e Josefin Sans (Google Fonts). Download con la capacità `downloads` degli artefatti. Riusa dalla libreria `piri-ai-studio/componenti`: pubblica-ovunque, conferma-ordine-qr (`qr.js`, MIT), orari-locali, calendario-mese, recensioni-google, avvisi-social; base dal gestionale Diavolo Rosso / Cantina di Casorzo.

## Da sapere
- La pagina `/menu` sul sito non esiste ancora: il QR punta dove andrà; nella demo il menu si vede nel telefono dell'animazione.
- Cifre in Josefin Sans dentro i testi in Amatic SC (troppo sottili); niente `viewport-fit=cover`, così non c'è la banda bianca in alto.
- Orari veri dalla scheda Google (dom–gio 8:30–24, ven–sab 9–2, chiuso l'8 dicembre); il sito dice 8:30–2 tutti i giorni.
- Eventi, tavoli, prenotazioni e recensioni sono di esempio, tranne la cena letteraria con Orso Tosco dell'11 novembre 2026.
- Logo ricostruito come scritta con i puntini salvia e rosa; Amatic SC al posto del font Frente del sito.
- Pubblicazioni, risposte e modulo del sito sono simulati: nel vero servono Google Business Profile API, Meta Graph API e un piccolo backend per il modulo (vedi `backend/` nella libreria componenti).

Made by Piri AI Studio
