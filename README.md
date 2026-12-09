# Caffetteria Mazzetti

Gestionale per la Caffetteria Mazzetti di Asti (Corso Vittorio Alfieri 357, Pinacoteca): menu con QR code per tavolo, calendario degli eventi, orari di Google Maps, recensioni, tavoli e prenotazioni.

Artefatto: https://claude.ai/artifact/RKwiXpR3KNZJ8WQ6QCmR5m · file: `gestionale/index.html`

## Funzioni
- **Menu** (prima voce): menu con i piatti veri del sito, modificabile (nome, prezzo, disponibile oggi, aggiungi e togli); «Scarica PDF» in A4; «Manda al QR code» con l'animazione a tutto schermo della mano che inquadra il QR del tavolo e apre il menu; cartoncino QR per tavolo da scaricare.
- **Calendario**: in alto i prossimi eventi a tre colonne, dal più vicino (oggi, domani, dopodomani…), con «+ Nuovo evento»; sotto il calendario del mese con trascinamento su un altro giorno e giorni con orario speciale.
- **Evento**: titolo, data, ora, tipo, prezzo, prenotazione, foto e colore; post 4:5 e storia 9:16 generati su canvas e scaricabili; «Condividi» con l'animazione pubblica-ovunque (testo → grafica → Google Maps, Instagram, Facebook, sito) e anteprime simulate sui tre social.
- **Tavoli**: 12 tavoli in tre zone, giorni in fila (oggi, domani, dopodomani…) e mini calendario, turni pranzo e sera, coperti, prenotazione su un tavolo libero, richieste dal sito con risposta già calcolata (aperto? tavoli liberi?) e Conferma che assegna il tavolo più adatto, campo «Inviato da» per chi manda clienti, anteprima del modulo del sito.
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
