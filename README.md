# StreamHub · Guida rapida

StreamHub riunisce film, serie TV e video locali in un catalogo per Windows. Puoi creare liste personali, riprendere la visione da dove ti eri fermato e trasmettere il video a una TV compatibile.

[Scarica l’ultima versione per Windows](https://github.com/Diaci04/StreamHub-releases/releases/latest) · [Tutte le versioni](https://github.com/Diaci04/StreamHub-releases/releases)

## Installazione e primo avvio

1. Apri **Assets** nell’ultima versione. Scarica il file che termina in `_x64-setup.exe` e avvialo. I file `.sig` e `.json` servono all’aggiornamento automatico.
2. Apri StreamHub e scegli il profilo. Se il catalogo richiede una chiave personale, inserisci quella di [TMDB](https://www.themoviedb.org/settings/api) nelle impostazioni.
3. In **Impostazioni → Provider** scegli le fonti e, se usi file locali, indica le cartelle dei video. Il catalogo fornisce schede e locandine. La disponibilità del video dipende dalle fonti attive.
4. Cerca un film o una serie, apri la scheda e scegli **Riproduci**. Per le serie scegli stagione ed episodio.

### Come attivare il catalogo TMDB

Accedi a [TMDB → Impostazioni → API](https://www.themoviedb.org/settings/api) e richiedi l’accesso se necessario. In **Impostazioni → Catalogo** di StreamHub incolla la **Chiave API (v3)** oppure il **Token di accesso in lettura (v4)** e salva. TMDB fornisce titoli, trame e locandine. Se vedi le schede ma il video non parte, controlla le fonti.

## Novità della 0.10.0

- **Scheda del film.** Usa **Non mi piace**, **Mi piace** o **Preferito** per orientare i consigli. Il cuore aggiunge anche il film ai Preferiti. Premi di nuovo per annullare il giudizio. Se il film appartiene a una saga, nella scheda trovi gli altri capitoli disponibili su TMDB.
- **Home.** L’affinità è una stima basata sui gusti del profilo. La croce sulla locandina nasconde un consiglio senza assegnare un voto. Per rivederlo usa **Ripristina ultimo**.
- **Impostazioni → Generali.** Qui puoi mostrare di nuovo i titoli già visti nelle sezioni esplorative. Puoi anche attivare **Luce sulla locandina del film**. Apri la scheda di un film e lascia il mouse per un attimo sulla locandina grande.
- **La mia lista → Statistiche.** Scegli un anno per vedere quanto hai guardato, i titoli e i generi a cui hai dedicato più tempo e la distribuzione delle visioni per mese.

## Fonti e addon

Dal profilo adulto apri **Addon → Scopri**. Cerca un servizio, seleziona il nome per leggere i dettagli e premi **Installa ora**. Se il servizio richiede una configurazione, completala nella finestra dedicata. Se il link non torna automaticamente, usa **Apri nel browser** e incolla il collegamento al manifest in StreamHub. Controlla il dominio prima di installare un servizio. I collegamenti personalizzati possono contenere credenziali, tienili privati.

La freccia accanto alla fonte nel player apre l’elenco. Filtra per addon e lingua. Se un link scade, riprova o scegli un altro server. Le lingue e la qualità nell’elenco sono indicazioni del fornitore. Nel menu **Audio** trovi le tracce rilevate per il video aperto. Per vedere un film in italiano quando manca la traccia IT, scegli un’altra fonte. In **Sottotitoli** puoi anche caricare un file SRT o WebVTT.

## Durante la visione

| Comando | Azione |
| --- | --- |
| Spazio o K | Riproduci o metti in pausa |
| ← e → | Torna indietro o avanza |
| ↑ e ↓ | Regola il volume |
| M | Attiva o disattiva l’audio |
| F | Attiva o chiudi lo schermo intero |
| I | Apri o chiudi le statistiche del player |

Per riprendere un titolo del catalogo, usa **Continua a guardare** nello stesso profilo. La sezione mostra le visioni oltre il primo minuto e sotto il 90%. Per le altre apri **La mia lista → Cronologia**.

## Trasmettere alla TV

1. Collega PC e TV alla stessa rete locale. Su Fire TV apri un ricevitore DLNA compatibile.
2. Avvia il film sul PC, seleziona audio e sottotitoli, poi premi **Trasmetti** in alto a destra e scegli il dispositivo.
3. Lascia StreamHub aperto e il PC acceso. Per tornare sul computer interrompi la trasmissione dal player.

**La TV non compare?** Verifica che il ricevitore sia attivo, che la rete non isoli i dispositivi e che il firewall consenta StreamHub sulla rete privata. Riapri il menu o premi **Cerca di nuovo**.

**Il video si blocca o l’audio è in ritardo?** Prova la stessa scena sul PC e poi sulla TV con un solo ricevitore attivo. In **Impostazioni** prova la conversione automatica per DLNA. Se la TV legge il file originale, puoi provare **Mai**. In questo caso i sottotitoli esterni possono mancare. La conversione può ridurre la risoluzione e richiede più lavoro al PC.

## Aggiornamenti e dati

Controlla **Impostazioni → Aggiornamenti**. Prima di cambiare computer esporta la libreria da **Impostazioni → Profili e dati** e conserva il backup in un luogo sicuro.

Per segnalare un problema annota versione di StreamHub, modello del ricevitore, tipo di fonte e minuto in cui accade. Oscura chiavi, indirizzi di rete e link personali nelle schermate.
