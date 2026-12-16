---
name: Cinema distribuito
tagline: Prenotare posti senza venderne due volte lo stesso
description: Sistema distribuito in tre processi, database, server REST e client web, con due protocolli documentati. Il cuore è la concorrenza, due prenotazioni simultanee non possono prendere lo stesso posto.
highlight: 3 processi · 2 protocolli · nessun doppio posto
stack:
  linguaggi: [Java, JavaScript]
  backend: [Jersey]
  devops: [Maven]
types: [backend, frontend, fullstack, api, concorrenza]
priority: 3
status: finished
start_date: 2023-05
end_date: 2023-06
---

Tre processi che si parlano e un vincolo solo, due persone non possono prenotare lo stesso posto.

## Contesto

Progetto del corso di Sistemi Distribuiti 2022-2023: un sistema per prenotare i posti di un cinema, diviso in tre componenti che si parlano tra loro, database, server web e client, con protocolli definiti da noi.

Il problema interessante non è mostrare la piantina della sala: è che due persone possono cliccare lo stesso posto nello stesso secondo. Se il controllo "è libero?" e la scrittura "prenotalo" non sono un'operazione sola, il posto viene venduto due volte. Tutto il progetto ruota intorno a quel vincolo, e per questo il database è il pezzo che conta: gli altri due si possono riavviare senza perdere niente, lui no.

## Il mio ruolo

Gruppo di tre persone: io ho fatto il **database**, gli altri due il server web e il client. Nel mio pezzo: il modello dati di sale, film, proiezioni e prenotazioni, il caricamento dai CSV, il server di rete con il suo protocollo e il controllo della concorrenza sulle prenotazioni.

Oltre alla mia parte ho coordinato il gruppo: divisione del lavoro, decisioni sui confini tra i tre componenti e verifica di come i pezzi si parlavano. Quando qualcuno si bloccava, soprattutto dove i protocolli si incontravano, sono intervenuto direttamente a implementare o a sbloccare.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/progettoSD/main/docs/screenshots/home.jpg" alt="Elenco delle proiezioni" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/progettoSD/main/docs/screenshots/prenotazione.jpg" alt="Prenotazione dei posti" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Elenco delle proiezioni**: film, sala, posti totali, posti già prenotati e orario.
- **Prenotazione**: si scelgono i posti liberi e la prenotazione riceve un identificativo, usato poi per cancellarla. Se un posto è già occupato la richiesta viene rifiutata.
- **Cancellazione**: si può liberare un'intera prenotazione o solo alcuni dei posti che contiene.
- **Protocollo del database**: comandi `VIEW`, `ADD` e `DELETE` con identificativi di proiezione, prenotazione e posto.
- **Interfaccia web**: una pagina per sfogliare le proiezioni e una per scegliere il posto sulla piantina della sala.

## Architettura

Tre processi separati. Il database ascolta su TCP alla porta 3030 e risponde con un protocollo testuale ispirato a Redis: `+` per il successo, `-` per l'errore, `:` per gli interi, `$` per le stringhe, `[` e `]` per gli elenchi. Il server web è un'applicazione Java con Jersey e Grizzly che espone le API REST e, verso il database, fa da client. Il client web chiama le API del server.

I dati del database vivono in memoria: sale, film e proiezioni vengono caricati dai CSV all'avvio, e le prenotazioni restano nelle strutture in memoria.

## Il caso che il progetto deve reggere

Due utenti sullo stesso posto, nello stesso secondo. La prima richiesta controlla che il posto sia libero e lo prenota; la seconda arriva mentre la prima sta ancora scrivendo. Se le due operazioni non stanno nella stessa sezione critica, entrambe vedono il posto libero e lo vendono.

Per questo il controllo e la scrittura stanno dentro lo stesso lock di scrittura, e per questo il lock è per proiezione e non globale: due sale diverse non devono aspettarsi, ma la stessa sala non può accettare due prenotazioni insieme.

## Scelte tecniche

- **Controllo e prenotazione sotto lo stesso lock**: la verifica dei posti liberi e la scrittura della prenotazione avvengono nella stessa sezione critica. È la scelta che rende impossibile il doppio posto, ed è il motivo per cui il lock non è un dettaglio.
- **Il database è l'unica fonte di verità**: server e client non tengono copie dei posti, chiedono sempre. Così non esiste il problema di riconciliare due viste diverse della stessa sala.
- **Un lock per proiezione, non uno globale**: due sale diverse possono accettare prenotazioni nello stesso momento. La concorrenza è limitata a dove serve davvero.
- **Letture in parallelo, scritture esclusive**: chi consulta le proiezioni non blocca gli altri lettori, ma una prenotazione in corso ha accesso esclusivo alla sala.
- **Lock scritto a mano, non preso dalla libreria**: Java offre `ReentrantReadWriteLock`, ma avevo bisogno di decidere io la politica di equità: il mio conta le richieste di scrittura e le letture consecutive, così una raffica di consultazioni non lascia una prenotazione in attesa per sempre.
- **Protocollo testuale ispirato a RESP** (il formato di risposta di Redis, dove un carattere dice il tipo del dato): si legge e si prova a mano con un client TCP, senza tooling. Il parser gestisce tipi, stringhe ed elenchi.
- **Dati in memoria da CSV**: il corso riguardava protocolli e architettura, non la persistenza, quindi il database carica i file e tiene lo stato in RAM invece di aggiungere un DBMS.

## Stato e limiti

Progetto concluso e valutato. Nel repository ci sono anche i due protocolli documentati, `REST.md` e `TCP.md`: scriverli è stata parte del lavoro, perché un protocollo che non è scritto non è un contratto.

I limiti: le prenotazioni non vengono salvate su disco, quindi si perdono al riavvio del database; non c'è un avvio unico, ogni componente si lancia da solo; e non ci sono test automatici, perché la verifica era manuale sulle API e sul protocollo.
