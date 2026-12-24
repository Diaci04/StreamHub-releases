# StreamHub · Guida rapida

StreamHub riunisce film, serie TV e video locali in un catalogo per Windows. Puoi creare liste personali, riprendere la visione da dove ti eri fermato e trasmettere il video a una TV compatibile.

[Scarica l’ultima versione per Windows](https://github.com/Diaci04/StreamHub-releases/releases/latest) · [Tutte le versioni](https://github.com/Diaci04/StreamHub-releases/releases)

## Installazione e primo avvio

1. Apri **Assets** nell’ultima versione. Scarica il file che termina in `_x64-setup.exe` e avvialo. I file `.sig` e `.json` servono all’aggiornamento automatico.
2. Alla prima apertura scegli **Predefinita** per partire con il catalogo automatico e le fonti integrate. I profili adulti includono Toastflix, Torrentio e OpenSubtitles v3. Con **Avanzata** puoi scegliere personalmente tutti i servizi e parti con provider e automatismi disattivati.
3. Segui i pulsanti evidenziati per provare le varie sezioni. Puoi saltare la guida con **Salta guida** o Esc e riaprirla dal **?** accanto a Impostazioni. L’aggiornamento mantiene il profilo e non ripete la guida. Nei profili adulti vengono aggiunti gli addon predefiniti mancanti. Puoi disattivarli in **Addon**.
4. Per i file locali scegli le cartelle in **Impostazioni → Avanzate → Addon e fonti → Provider**. Cerca un film o una serie, apri la scheda e scegli **Riproduci**. Per le serie scegli stagione ed episodio.

## Novità della versione 1.3.0

- **Interfaccia rinnovata.** La scheda del film dà più spazio all’immagine e mette in evidenza Riproduci. In Home puoi riconoscere più facilmente i titoli da riprendere.
- **Modalità Cinema.** Dopo sei secondi di inattività nella scheda, la barra laterale si attenua e lo sfondo si avvicina. Muovi il mouse o premi un tasto per tornare alla vista normale. Puoi disattivarla in **Impostazioni → Generali**.
- **Profili e impostazioni.** Il profilo attivo è indicato con “In uso”. Le opzioni per catalogo, fonti, torrent e diagnostica si trovano in **Impostazioni → Avanzate**.
- **Player.** La posizione locale viene salvata ogni cinque secondi e in caso di interruzione. Se il video si ferma, puoi riprovare o scegliere un’altra fonte quando disponibile.

## Catalogo e ricerca

- **Catalogo automatico.** Con la configurazione predefinita puoi iniziare senza registrarti su TMDB. Le ricerche e le richieste di metadati passano per il servizio Cloudflare di StreamHub. Quando TMDB è indisponibile, Home e Cerca possono aprire Cinemeta per i profili adulti. Le schede alternative possono essere in inglese e non condividono la cronologia TMDB.
- **Ricerca.** Digita un titolo, un attore o un regista. Puoi anche iniziare un cognome, ad esempio «Michael Jacks» per cercare *Michael*. Nelle ricerche per attore contano la posizione nel cast, il numero di voti e la valutazione del film. Doppiaggi e immagini d’archivio hanno meno peso quando sono segnalati. Premi Invio per cercare subito. Aggiungi l’anno per distinguere i remake. Le ricerche ripetute riutilizzano i risultati recenti.
- **Consigli.** StreamHub combina i dati di catalogo con le tue preferenze sul dispositivo. Due profili possono avere consigli diversi anche con il catalogo condiviso.
- **[Catalogo mobile](https://streamhub-api.davide-iaci.workers.dev/).** Tendenze raccoglie i titoli della settimana su TMDB. La mia lista rimane nel browser del telefono. La disponibilità dei video sul telefono dipende dalle fonti compatibili con il browser.

### Chiave TMDB personale facoltativa

Puoi cambiare servizio in **Impostazioni → Avanzate → Catalogo**. Per collegarti direttamente a TMDB, accedi a [TMDB → Impostazioni → API](https://www.themoviedb.org/settings/api) e richiedi l’accesso se necessario. Incolla la **Chiave API (v3)** oppure il **Token di accesso in lettura (v4)** e salva. La chiave personale ha la precedenza. Se vedi le schede ma il video non parte, controlla le fonti.

## Profili e film simili

Apri il profilo in basso a sinistra e scegli **Gestisci profili**. Puoi usare un avatar predefinito o la tua iniziale colorata. Premi **Fatto** per chiudere. In fondo alla scheda di un film trovi **Film simili** quando il catalogo offre suggerimenti. Gli altri capitoli della saga compaiono separatamente.

## Preferenze e statistiche

- **Scheda del film.** Premi **+** per aggiungere il titolo alla tua lista. Quando disponibile, l’affinità stima quanto il titolo corrisponde ai tuoi gusti. Usa **Non mi piace**, **Mi piace** o **Preferito** per orientare i consigli. Il cuore aggiunge anche il film ai Preferiti. Premi di nuovo per annullare il giudizio. Se il film appartiene a una saga, nella scheda trovi gli altri capitoli disponibili su TMDB.
- **Scegli per me** propone un film della Home che non risulta completato nel profilo. Se hai poco tempo, scegli una durata massima. Puoi chiedere un altro titolo prima di avviare il film.
- **Continua la saga** cerca il seguito dei film completati di recente. **Nuovi episodi** propone il prossimo episodio già uscito delle serie in cronologia. Per gli episodi iniziati usa **Continua a guardare**.
- **Home.** I film completati possono tornare nella fila **Da rivedere** dopo sei mesi. Per quelli segnati a mano bastano 30 giorni, salvo visioni recenti su StreamHub. La croce sulla locandina nasconde un consiglio senza assegnare un voto. Per rivederlo usa **Ripristina ultimo**.
- **Profili.** Apri il profilo nella barra laterale e premi **Fatto** per chiudere mantenendo il profilo corrente.
- **Impostazioni → Generali.** Qui puoi mostrare di nuovo i titoli già visti nelle sezioni esplorative. **Luce sulla locandina del film** è attiva per impostazione predefinita e puoi disattivarla qui. Apri la scheda di un film e lascia il mouse per un attimo sulla locandina grande.
- **La mia lista → Statistiche.** Scegli un anno per vedere quanto hai guardato, i titoli e i generi a cui hai dedicato più tempo e la distribuzione delle visioni per mese.

## Fonti e addon

Dal profilo adulto apri **Addon → Scopri**. Cerca un servizio, seleziona il nome per leggere i dettagli e premi **Installa ora**. Se il servizio richiede una configurazione, completala nella finestra dedicata. Se il link non torna automaticamente, usa **Apri nel browser** e incolla il collegamento al manifest in StreamHub. Controlla il dominio prima di installare un servizio. I collegamenti personalizzati possono contenere credenziali, tienili privati.

A parità di lingua, StreamHub prova prima Toastflix anche su fibra. Se un altro addon risponde prima, StreamHub attende Toastflix fino a 6 secondi per un nuovo titolo e fino a 12 secondi quando c’è una posizione da riprendere. La ricerca continua mentre scegli tra **Riprendi** e **Ricomincia dall’inizio**. La riproduzione parte automaticamente appena il video è pronto. Il test di velocità parte solo su richiesta nelle statistiche del player.

Durante il caricamento puoi aprire **Scegli fonte** in alto a destra. Le fonti compaiono man mano che rispondono. Chiudi il menu senza scegliere per proseguire in automatico.

Se una fonte si blocca, StreamHub prova le alternative compatibili e cerca nuovi link quando ha esaurito l’elenco. Se un servizio è temporaneamente irraggiungibile, riprova a intervalli crescenti mentre il player resta aperto. Se la connessione si interrompe, StreamHub ripete la ricerca quando torna la rete. Se il film non parte dopo i tentativi automatici, premi **Riprova** oppure **Scegli fonte**. Se l’elenco è vuoto puoi scegliere su quale servizio ripetere la ricerca.

Per chiudere statistiche, audio, sottotitoli, timer o trasmissione, fai clic sul video fuori dal pannello. La riproduzione prosegue senza interruzioni.

La freccia accanto alla fonte nel player apre l’elenco. Filtra per addon e lingua. Se un link scade, riprova o scegli un altro server. Le lingue e la qualità nell’elenco sono indicazioni del fornitore. Nel menu **Audio** trovi le tracce rilevate per il video aperto. Per vedere un film in italiano quando manca la traccia IT, scegli un’altra fonte. I sottotitoli partono disattivati, salvo preferenze esplicite. In **Sottotitoli** puoi anche caricare un file SRT o WebVTT.

## Durante la visione

- **Timer di spegnimento**. Apri l’orologio nel player e scegli da 15 a 90 minuti. Alla scadenza StreamHub mette in pausa il video o interrompe la trasmissione alla TV. Il computer resta acceso. **A fine video** impedisce l’avvio automatico dell’episodio successivo. Uscendo dal player annulli il timer.
- **Diagnostica**. Premi **I** durante la visione per controllare la scelta della fonte addon, la stima di rete se disponibile, il buffer e la risoluzione. Durante la trasmissione puoi verificare se il video viene convertito.

| Comando | Azione |
| --- | --- |
| Spazio o K | Riproduci o metti in pausa |
| ← e → | Torna indietro o avanza |
| ↑ e ↓ | Regola il volume |
| M | Attiva o disattiva l’audio |
| F | Attiva o chiudi lo schermo intero |
| I | Apri o chiudi le statistiche per controllare la risoluzione disponibile |

Per riprendere un titolo del catalogo, usa **Continua a guardare** nello stesso profilo. La sezione mostra le visioni oltre il primo minuto e sotto il 90%. Per le altre apri **La mia lista → Cronologia**.

## Trasmettere alla TV

1. Collega PC e TV alla stessa rete locale. Su Fire TV apri un ricevitore DLNA compatibile.
2. Avvia il film sul PC, seleziona audio e sottotitoli, poi premi **Trasmetti** in alto a destra e scegli il dispositivo.
3. Lascia StreamHub aperto e il PC acceso. Per tornare sul computer interrompi la trasmissione dal player.

Se fai più salti mentre la TV sta caricando, StreamHub completa il salto in corso e poi invia l’ultima posizione che hai scelto. Se la connessione si interrompe, torna al PC per riprendere dall’ultimo punto comunicato dalla TV.

**La TV non compare?** Verifica che il ricevitore sia attivo, che la rete non isoli i dispositivi e che il firewall consenta StreamHub sulla rete privata. Riapri il menu o premi **Cerca di nuovo**.

**Il video si blocca o l’audio è in ritardo?** Prova la stessa scena sul PC e poi sulla TV con un solo ricevitore attivo. In **Impostazioni** prova la conversione automatica per DLNA. Se la TV legge il file originale, puoi provare **Mai**. In questo caso i sottotitoli esterni possono mancare. La conversione può ridurre la risoluzione e richiede più lavoro al PC.

## Aggiornamenti e dati

Controlla **Impostazioni → Aggiornamenti**. Prima di cambiare computer esporta la libreria da **Impostazioni → Profili e dati** e conserva il backup in un luogo sicuro.

Per segnalare un problema annota versione di StreamHub, modello del ricevitore, tipo di fonte e minuto in cui accade. Oscura chiavi, indirizzi di rete e link personali nelle schermate.
