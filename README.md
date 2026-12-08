# Caffetteria Mazzetti

Gestionale per la Caffetteria Mazzetti di Asti (Corso Vittorio Alfieri 357, Pinacoteca): calendario degli eventi, tavoli e prenotazioni, orari di Google Maps, recensioni.

Artefatto: https://claude.ai/artifact/RKwiXpR3KNZJ8WQ6QCmR5m · file: `gestionale/index.html`

## Funzioni
- **Calendario**: eventi del mese, nuovo evento dal «+» su un giorno, trascinamento su un altro giorno con Annulla, stato bozza / pubblicato / da ripubblicare, giorni con orario speciale.
- **Evento**: titolo, data, ora, tipo, prezzo, prenotazione, foto e colore; post 4:5 e storia 9:16 generati su canvas e scaricabili; «Condividi» con l'animazione pubblica-ovunque (testo → grafica → Google Maps, Instagram, Facebook, sito) e anteprime simulate sui tre social.
- **Menu**: piatti del giorno nelle sezioni del menu del sito (tutte le ore, antipasti, primi, secondi, dolci), spunta «nel menu di oggi», prezzo, eventuali vegetariano / vegano / senza glutine; porzioni con − e +, «esaurito» con Annulla, porzioni di inizio giornata e «Nuova giornata»; anteprima del telefono del cliente, QR per tutti i tavoli o per un tavolo e cartoncino da stampare (4:5).
  - **Da bere**: birre, bollicine, vini bianchi e rossi con le bottiglie rimaste (− e +, «esaurito», «Ultime N bottiglie»), cantina e prezzo della bottiglia.
  - **Abbinamenti**: nella scheda di ogni piatto si spuntano le birre e i vini da proporre con quel piatto.
- **Ordini** (`#ordini`, dal pulsante «Ordini dai tavoli» della sezione Menu, senza una voce in più nella barra): nuovi, in preparazione, chiusi oggi. Ogni piatto ha accanto la bevanda che deve uscire con lui (Cucina / Bar). «Prendi in carico» scala da solo porzioni e bottiglie (con Annulla), poi «Servito»; «Rifiuta» lo dice al cliente. Suono e avviso quando arriva un ordine.
- **Menu clienti** (`index.html?menu`, `&tavolo=5` dal QR del tavolo): piatti di oggi con «Disponibile», «Ultime N porzioni» (3 o meno) ed «Esaurito per oggi», aperto ora, prossime serate pubblicate; si aggiorna da solo appena il gestionale salva. Sotto ogni piatto le bevande abbinate con la loro disponibilità. Quando il locale è aperto: «Aggiungi» → scelta tra le bevande abbinate, un'altra birra o bottiglia, o niente → «Rivedi e invia» con note per la cucina; poi lo stato dell'ordine (inviato, in preparazione, servito, non accettato).
- **Tavoli**: 12 tavoli in tre zone, giorni in fila (oggi, domani, dopodomani…) e mini calendario, turni pranzo e sera, coperti, prenotazione su un tavolo libero, richieste dal sito con risposta già calcolata (aperto? tavoli liberi?) e Conferma che assegna il tavolo più adatto, campo «Inviato da» per chi manda clienti, anteprima del modulo del sito.
- **Orari**: settimana e giorni speciali (anche dopo mezzanotte), «aperto ora», anteprima della scheda Google Maps, avviso se il sito non è allineato, «Condividi gli orari» su Maps, sito, Instagram e Facebook, post e storia degli orari in quattro colori, Reset con Annulla.
- **Recensioni**: Google e Tripadvisor, filtri, risposta suggerita in italiano e inglese firmata da Riccardo, Valeria e lo staff.

## Tecnica
Un solo file HTML senza framework. Due modi: **demo**, con lo stato in `localStorage` (`caffetteriamazzetti-gestionale-demo-v1`), quando `gestionale/firebase-config.js` vale `null`; **versione vera** su Firebase (Hosting, accesso dello staff, Firestore in tempo reale e senza rete, piano gratuito Spark), quando il file contiene la configurazione del progetto. Regole di sicurezza in `firestore.rules`, passi per la messa online in [MESSA_ONLINE.md](MESSA_ONLINE.md). Grafiche disegnate su canvas con Amatic SC e Josefin Sans (Google Fonts). Download con la capacità `downloads` degli artefatti. Riusa dalla libreria `piri-ai-studio/componenti`: pubblica-ovunque, orari-locali, calendario-mese, recensioni-google, avvisi-social; base dal gestionale Diavolo Rosso / Cantina di Casorzo.

## Da sapere
- Orari veri dalla scheda Google (dom–gio 8:30–24, ven–sab 9–2, chiuso l'8 dicembre); il sito dice 8:30–2 tutti i giorni.
- Piatti e prezzi del menu sono quelli veri del sito (caffetteriamazzetti.it/menu, pagine del 5 settembre 2026), con la traduzione inglese come descrizione; le porzioni sono di esempio e nessun piatto ha etichette vegetariano / senza glutine, perché il menu non le indica.
- I vini sono una selezione di 24 etichette dalla carta del sito (pagine del 2023–2024, prezzo della bottiglia): la carta completa ne ha circa 90, il gestore aggiunge le altre con «+ Bevanda». Le pagine delle birre sul sito descrivono solo gli stili (Pils, Lager, IPA, Weiss, Saison, Tripel, Stout…) senza marche né prezzi: nella demo le birre sono gli stili, senza prezzo, da completare. Gli abbinamenti e le bottiglie rimaste sono di esempio.
- Eventi, tavoli, prenotazioni e recensioni sono di esempio, tranne la cena letteraria con Orso Tosco dell'11 novembre 2026.
- Logo ricostruito come scritta con i puntini salvia e rosa; Amatic SC al posto del font Frente del sito.
- Il menu clienti nella demo legge lo stesso `localStorage` del gestionale, quindi si aggiorna solo nello stesso browser. Per i telefoni dei clienti servono una pagina pubblica e un piccolo backend che tenga menu e porzioni; il QR va poi rigenerato con quell'indirizzo. QR disegnato con qrcode-generator 1.4.4 (cdnjs).
- Pubblicazioni, risposte e modulo del sito sono simulati: nel vero servono Google Business Profile API, Meta Graph API e un piccolo backend per il modulo (vedi `backend/` nella libreria componenti).

Made by Piri AI Studio
