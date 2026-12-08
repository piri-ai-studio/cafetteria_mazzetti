# Messa online del gestionale

Il gestionale è un solo file (`gestionale/index.html`). Funziona in due modi:

- **Demo**: `gestionale/firebase-config.js` vale `null`. I dati restano nel browser, come nell'artefatto.
- **Versione vera**: `firebase-config.js` contiene la configurazione di un progetto Firebase. I dati stanno su Firestore e tutti i dispositivi li vedono in tempo reale.

## Com'è fatto

| Pezzo | Servizio | Costo |
|---|---|---|
| Sito: gestionale su `/`, menu clienti su `/menu` | Firebase Hosting | gratis (10 GB di spazio, 360 MB al giorno di traffico) |
| Accesso dello staff | Firebase Authentication (email e password) | gratis |
| Dati: menu, porzioni, eventi, orari, prenotazioni | Cloud Firestore | gratis fino a 50.000 letture e 20.000 scritture al giorno |

È il piano **Spark**, senza carta di credito. Per un locale è largamente sufficiente: 200 clienti al giorno che aprono il menu fanno circa 7.000 letture. Il piano non va in pausa se il locale è chiuso per ferie e non ci sono server da aggiornare.

Cosa vedono le persone:

- **Staff**: apre `https://<indirizzo>/`, entra una volta con email e password e resta collegato su quel telefono o tablet. Conviene aggiungere la pagina alla schermata Home.
- **Senza rete**: si continua a lavorare e le modifiche partono appena torna la connessione.
- **Più persone insieme**: se due camerieri scalano lo stesso piatto nello stesso momento, le porzioni tolte si sommano invece di sovrascriversi.
- **Clienti**: inquadrano il QR (`https://<indirizzo>/menu?tavolo=5`) e vedono il menu senza account e senza installare niente. Possono leggere e, quando il locale è aperto, mandare un ordine dal tavolo.
- **Cucina e bar**: un tablet con il gestionale aperto su `https://<indirizzo>/#ordini` riceve gli ordini in tempo reale, con la bevanda accanto a ogni piatto.

Le regole di sicurezza sono in `firestore.rules`:

- solo gli account registrati nella raccolta `staff` possono modificare;
- prenotazioni e recensioni non sono mai pubbliche;
- degli eventi, i clienti vedono solo quelli già condivisi;
- un cliente può solo **creare** un ordine nuovo e ben fatto (tavolo da 1 a 12, da 1 a 30 righe, note fino a 300 caratteri, nessun campo in più) e rileggere il proprio, di cui conosce l'id casuale. Non vede gli ordini degli altri e non può cambiarne lo stato.

Gli ordini sono una scrittura pubblica: chi ha l'indirizzo potrebbe mandarne di falsi. Lo staff li vede e li può rifiutare, e il tavolo deve esistere. Se diventasse un problema, il passo successivo è Firebase App Check (gratuito), che accetta solo richieste dalla pagina vera.

## Una volta sola, per il locale (circa 20 minuti)

1. **Progetto.** Su <https://console.firebase.google.com> crea il progetto con l'account Google di Piri AI Studio, per esempio `caffetteria-mazzetti`. Google Analytics non serve.
2. **App web.** In Impostazioni progetto, alla voce «Le tue app», aggiungi un'app web. Copia l'oggetto `firebaseConfig` in `gestionale/firebase-config.js` al posto di `null`.
3. **Firestore.** Crea il database in modalità produzione, regione `eur3 (europe-west)`.
4. **Authentication.** Attiva il metodo «Email/password». In Impostazioni, alla voce «Azioni utente», **togli** «Abilita creazione (registrazione)», così nessuno può crearsi un account da solo.
5. **Staff.** Per ogni persona:
   - in Authentication, alla voce «Aggiungi utente», scrivi email e password provvisoria e copia l'**UID**;
   - in Firestore, nella raccolta `staff`, crea un documento con ID = quell'UID e un campo `nome` (stringa), per esempio `Riccardo`.

   Al primo accesso la persona può usare «Password dimenticata?» per scegliersi la propria password.
6. **Pubblicazione.** Serve Node.js una volta sul computer. Poi, dalla cartella del progetto:

   ```bash
   npx firebase-tools login
   ```

   ```bash
   npx firebase-tools deploy --project caffetteria-mazzetti
   ```

   Il comando pubblica il sito e le regole di sicurezza insieme.
7. **Primo accesso.** Al primo accesso di qualcuno dello staff, il database vuoto si prepara da solo:
   - orari veri;
   - piatti e prezzi del menu del sito, senza porzioni (si decidono dalla sezione Menu);
   - birre e vini della carta del sito con gli abbinamenti di esempio, senza bottiglie contate;
   - la cena letteraria con Orso Tosco.

   Gli eventi, le prenotazioni, le recensioni e gli ordini di esempio **non** vengono copiati.
8. **Indirizzo (facoltativo).** In Hosting, alla voce «Aggiungi dominio personalizzato», collega per esempio `gestionale.caffetteriamazzetti.it`. Il certificato è gratuito.
9. **QR.** Dalla sezione Menu scarica i cartoncini, solo dopo il passo 8 se colleghi un dominio: il QR contiene l'indirizzo della pagina.

## Aggiornare il gestionale

Si modifica `gestionale/index.html` e si ripete il comando `deploy` del passo 6. I dati del locale non vengono toccati.

## Cosa resta simulato

La pubblicazione su Google Maps, Instagram e Facebook, le risposte alle recensioni e il modulo prenotazioni del sito sono ancora simulati. Per farli davvero servono Google Business Profile API e Meta Graph API, e per il modulo una scrittura pubblica controllata (ad esempio una Cloud Function, che richiede il piano a consumo Blaze).

## Provare in locale, senza account

Con Node.js e Java installati si usa l'emulatore di Firebase, che non tocca nessun progetto vero:

1. Copia `gestionale/` in una cartella di prova.
2. In `firebase-config.js` metti `projectId: "demo-mazzetti"` e aggiungi `window.MAZZETTI_EMULATORI = { firestore: 8181, auth: 9099 };`.
3. Aggiungi a `firebase.json` la sezione `"emulators"` con le porte (auth 9099, firestore 8181, hosting 5050).
4. Avvia l'emulatore:

   ```bash
   npx firebase-tools emulators:start --project demo-mazzetti
   ```

5. Crea un utente e il suo documento `staff/{uid}`, poi apri `http://127.0.0.1:5050/` (gestionale) e `http://127.0.0.1:5050/menu` (clienti).
