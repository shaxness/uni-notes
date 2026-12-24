# Capitolo 17 — Tor e navigazione anonima

*Privacy e anonimato su Internet · Parte III — Reti e anonimato*

**Tor** (*The Onion Router*) è una rete che inoltra le comunicazioni attraverso più nodi, detti *relay*. L’obiettivo è rendere difficile collegare l’indirizzo IP di chi avvia una connessione alla destinazione che vuole raggiungere.

Nel capitolo 16 abbiamo visto che il gestore di una VPN con uscita su Internet può osservare sia l’IP del client sia le destinazioni IP in uscita. Tor distribuisce queste informazioni tra nodi diversi. Nel circuito ordinario, il primo nodo conosce l’indirizzo del client e l’ultimo conosce la destinazione.

Questa separazione riguarda il **percorso di rete**. Se il visitatore accede al proprio account, il sito può riconoscerlo anche senza conoscere il suo IP di origine.

## 17.1 Onion routing, circuiti e cifratura a strati

Un **circuito** è un percorso logico che il client Tor costruisce attraverso una sequenza di relay. Per raggiungere un sito web ordinario il circuito tipico comprende tre nodi. Il client estende il percorso un nodo alla volta e stabilisce chiavi distinte con ciascuno di essi.

Riprendiamo l’indirizzo fittizio dei capitoli precedenti.

```text
https://catalogo.example.org/cerca?q=astronomia#risultati
```

Per raggiungere il catalogo, il client chiede all’ultimo relay di aprire una connessione verso il server. Il browser negozia quindi la connessione HTTPS con il catalogo attraverso il circuito.

```mermaid
flowchart TD
    C["Tor Browser e client Tor"] -->|"Tre strati Tor"| G["Ingresso · Guard"]
    G -->|"Due strati Tor"| M["Nodo intermedio"]
    M -->|"Uno strato Tor"| E["Uscita · Exit"]
    E -->|"HTTPS verso il catalogo"| S["Server del catalogo"]
```

Il diagramma segue i dati inviati dal browser verso il sito. Le etichette contano i soli strati di cifratura del circuito Tor. **La protezione HTTPS è già presente all’interno di questi strati** quando il browser trasmette la richiesta web.

Il client suddivide il flusso di dati in unità chiamate *celle*. Per inviare una cella di dati all’uscita, applica prima lo strato destinato al nodo di uscita, poi quello del nodo intermedio e infine quello del nodo di ingresso. Ogni relay rimuove il proprio strato e inoltra il risultato. Al ritorno, ciascun relay aggiunge uno strato e il client li rimuove tutti.

### Circuito e flusso

Un **flusso** (*stream*) rappresenta una singola comunicazione applicativa trasportata da Tor, per esempio una connessione TCP verso il catalogo. Più flussi possono condividere lo stesso circuito. A sua volta, una pagina web può richiedere più connessioni per scaricare immagini, fogli di stile e altre risorse.

Di conseguenza, aprire una nuova scheda, iniziare una nuova connessione e costruire un nuovo circuito sono tre operazioni distinte.

## 17.2 Nodi di ingresso, intermedi e di uscita

Il client sceglie i relay in base alle informazioni sulla rete e alle regole di selezione di Tor. Il **consenso** è un documento firmato dalle autorità di directory che descrive, tra le altre cose, i relay pubblici disponibili e i ruoli per cui sono idonei.

| Nodo | Funzione | Collegamenti direttamente osservabili |
| --- | --- | --- |
| **Guard** o ingresso | Riceve dal client il traffico destinato al circuito | Client e nodo intermedio |
| **Middle** o intermedio | Separa il primo relay dall’ultimo | Nodo di ingresso e nodo di uscita |
| **Exit** o uscita | Apre la connessione verso il servizio Internet | Nodo intermedio e server di destinazione |

### Perché il nodo di ingresso cambia meno spesso?

Il nodo di ingresso occupa una posizione particolare perché vede l’IP da cui proviene la connessione. Se il client scegliesse un ingresso completamente nuovo a ogni circuito, nel tempo esporrebbe il proprio IP a molti gestori diversi.

Tor seleziona quindi un insieme ristretto di guard e tende a riutilizzarle. Questo riduce la probabilità di incontrare nel tempo un ingresso ostile. Se l’ingresso scelto fosse già sotto il controllo di un osservatore ostile, il riuso gli consentirebbe però di osservare più connessioni dello stesso client.

**Ritrovare la stessa guard in circuiti diversi è un comportamento previsto.** Il cambiamento del circuito non implica che tutti i nodi debbano cambiare.

## 17.3 Visibilità dei diversi nodi e ruolo di HTTPS

Consideriamo una connessione diretta alla rete Tor, senza bridge o VPN. Il catalogo è un sito ordinario, Tor Browser affida a Tor la risoluzione del nome e il certificato HTTPS è valido. Osserviamo ciò che ciascun soggetto può conoscere dalla propria posizione, senza combinare i dati di più punti della rete.

| Osservatore | Informazioni visibili | Che cosa non legge direttamente |
| --- | --- | --- |
| Provider Internet dell’utente | IP del primo relay, tempi e volumi. Può riconoscere l’uso di Tor | Nome del catalogo e ricerca effettuata |
| Guard | IP del client, relay successivo, tempi e volumi | Server finale e testo della richiesta |
| Nodo intermedio | Relay precedente e successivo | IP del client e indirizzo del catalogo |
| Nodo di uscita | Nome richiesto, IP del catalogo e porta | IP di origine del client e contenuto HTTPS |
| Catalogo o CDN che termina TLS | IP di uscita, percorso, termine di ricerca, cookie e dati dell’account | IP di origine dal solo collegamento ricevuto |

Per il catalogo, la richiesta contiene `/cerca?q=astronomia`. Il frammento `#risultati` resta nel browser durante la richiesta iniziale, come visto nel capitolo 15.

### Che cosa cambia se il sito usa HTTP?

Con **HTTP in chiaro**, il relay di uscita e gli osservatori sul tratto tra uscita e sito possono leggere o modificare la richiesta e la risposta. Nel nostro esempio, anche il termine `astronomia` diventa visibile.

Con **HTTPS**, il browser protegge il contenuto fino al server che termina TLS. L’uscita conosce comunque la destinazione perché deve raggiungerla. Quando il client le comunica il nome da risolvere, l’uscita lo apprende tramite Tor anche se il browser usa ECH per proteggere il nome nel messaggio iniziale di TLS.

Questa distinzione spiega perché un avviso sul certificato del sito rimane importante durante la navigazione con Tor.

## 17.4 Tor Browser, isolamento dei siti e protezioni contro il fingerprinting

**[Tor Browser](https://www.torproject.org/download/)** integra il client Tor con un browser configurato per limitare il collegamento tra attività web. Configurare un normale browser per usare un proxy Tor può cambiare il percorso delle connessioni, ma lascia inalterate molte caratteristiche con cui i siti riconoscono il browser.

### Isolamento dei siti

Supponiamo che un quotidiano e una libreria online incorporino lo stesso servizio pubblicitario. Tor Browser separa i circuiti in base al sito principale aperto nella barra degli indirizzi. Le richieste al servizio pubblicitario effettuate nei due contesti percorrono circuiti distinti.

Pagine dello stesso sito, anche in schede diverse, possono invece condividere un circuito. Questo permette di mantenere il funzionamento di una sessione, per esempio durante la consultazione di un catalogo e il passaggio al carrello.

### Uniformità del browser

Per ridurre il *fingerprinting*, Tor Browser limita la varietà di alcune caratteristiche osservabili dai siti. Tra queste rientrano i caratteri disponibili, le informazioni sul sistema e le dimensioni dell’area in cui viene disegnata la pagina.

Il **letterboxing** raggruppa le dimensioni visibili della pagina in valori comuni, talvolta aggiungendo margini alla finestra. In questo modo browser con finestre di dimensioni differenti possono presentare al sito la stessa area utile.

Per conservare queste proprietà è consigliabile mantenere Tor Browser aggiornato ed evitare estensioni aggiuntive. Un’estensione usata abitualmente su Firefox può introdurre comportamenti che distinguono la propria installazione dalle altre.

### Nuovo circuito e nuova identità

| Funzione di Tor Browser | Che cosa cambia | Che cosa rimane |
| --- | --- | --- |
| **Nuovo circuito Tor per questo sito** | Ricarica il sito attraverso un nuovo circuito | Cookie, sessione e dati del browser rimangono disponibili |
| **Nuova identità** | Chiude schede e finestre, cancella dati di sessione come cookie e cronologia e usa nuovi circuiti | File già scaricati e informazioni conservate dai servizi remoti |

Se il catalogo non risponde attraverso un’uscita, può essere utile richiedere un nuovo circuito per quel sito. Se invece vuoi separare due sessioni di navigazione, la funzione *Nuova identità* interviene anche sui dati locali. Accedere di nuovo allo stesso account permette comunque al catalogo di collegare le visite.

## 17.5 Servizi onion e connessioni ai siti web ordinari

Un **servizio onion** è un servizio raggiungibile attraverso la rete Tor mediante un indirizzo che termina in `.onion`. Anche il gestore del servizio costruisce circuiti Tor per ricevere le connessioni. Il client può quindi comunicare con il servizio senza conoscerne l’indirizzo IP.

### Come avviene la connessione

1. Il servizio stabilisce circuiti verso alcuni **punti di introduzione** e pubblica nella rete Tor un descrittore firmato che consente ai client di contattarlo.
2. Il client recupera il descrittore e costruisce un circuito verso un relay scelto come **punto di incontro** (*rendezvous point*).
3. Attraverso un punto di introduzione, il client comunica al servizio le informazioni necessarie per raggiungere il punto di incontro.
4. Il servizio costruisce un proprio circuito verso quel punto. Il relay di incontro collega i due circuiti e inoltra i dati cifrati.

Il punto di introduzione serve a recapitare l’invito iniziale. Il traffico della conversazione passa poi per il punto di incontro.

```mermaid
flowchart TD
    C["Client"] --> A["Guard del client"]
    A --> B["Intermedio del client"]
    B --> R["Punto di incontro"]
    S["Servizio onion"] --> D["Guard del servizio"]
    D --> E["Intermedio del servizio"]
    E --> F["Ultimo relay del servizio"]
    F --> R
```

Le frecce indicano come i due lati raggiungono il punto di incontro. Lo scambio è bidirezionale. Nella configurazione tipica il percorso comprende sei relay complessivi, contando il punto di incontro una sola volta.

| Proprietà | Sito HTTPS ordinario tramite Tor | Servizio onion |
| --- | --- | --- |
| Ultimo tratto | Dal relay di uscita al server su Internet | I circuiti si incontrano dentro Tor |
| Relay di uscita verso Internet | Presente | Assente |
| IP osservato dal servizio tramite la connessione | IP del relay di uscita | Il protocollo onion non comunica al servizio l’IP del client |
| Autenticazione del servizio | Certificato HTTPS valido per il dominio | Identità crittografica associata all’indirizzo onion |

Un indirizzo onion di versione 3 contiene 56 caratteri prima di `.onion` e incorpora la chiave pubblica del servizio, un codice di controllo e la versione. Il browser verifica che il servizio corrisponda all’indirizzo richiesto. Per stabilire che quell’indirizzo appartenga davvero all’organizzazione cercata, occorre ottenerlo da una fonte attendibile, come il suo sito HTTPS ufficiale.

## 17.6 Bridge, trasporti collegabili e censura di rete

Una rete può limitare l’uso di Tor bloccando le connessioni verso gli indirizzi dei relay pubblici oppure riconoscendo caratteristiche del protocollo. Le due tecniche riguardano aspetti diversi della comunicazione.

Un **bridge** è un relay di ingresso il cui indirizzo non compare nell’elenco pubblico ordinario dei relay. Un **trasporto collegabile** (*pluggable transport*) è un componente che modifica il modo in cui il traffico raggiunge la rete Tor per renderlo più difficile da classificare.

Il bridge riguarda soprattutto **dove si stabilisce il primo collegamento**. Il trasporto riguarda **come quel collegamento appare sulla rete**. I due meccanismi possono essere combinati.

La loro efficacia dipende dalla rete e dall’osservatore. Non garantiscono che l’uso di Tor sia irriconoscibile. Per un sito web ordinario, l’ultimo collegamento continua a provenire da un relay di uscita.

## 17.7 Limiti di Tor per account, file scaricati e applicazioni esterne

| Situazione | Informazione che può emergere | Precauzione |
| --- | --- | --- |
| Accesso a un account personale | Identità e storico del profilo | Valutare se il compito richiede davvero l’accesso |
| Caricamento di un documento | Autore, revisioni, coordinate e altri dati incorporati | Controllare la copia prima dell’invio, come nel capitolo 10 |
| Apertura di un file con un’app esterna | Richieste di rete effettuate direttamente dall’app | Evitare l’apertura automatica. Per i PDF usare il visualizzatore integrato quando possibile |
| Utilizzo contemporaneo di altri programmi | Connessioni estranee a Tor Browser | Verificare separatamente il percorso di ciascuna applicazione |

**Scaricare un documento tramite Tor e aprirlo sono due operazioni diverse.** Un documento può contenere un’immagine remota. Se il programma esterno la scarica tramite la connessione ordinaria, il server dell’immagine può ricevere l’IP pubblico della rete domestica. L’uso di Tor durante il download iniziale non si estende al programma esterno.

**Strumento di verifica — [Tor Check](https://check.torproject.org/).** Il servizio permette di controllare se la richiesta con cui apri la pagina proviene dalla rete Tor. Un esito positivo riguarda quella connessione. Non certifica il percorso degli altri programmi, l’assenza di dati identificativi o l’anonimato rispetto al sito visitato.

Infine, Tor è progettato per comunicazioni interattive a bassa latenza. Un osservatore in grado di confrontare il traffico vicino al client e vicino alla destinazione può formulare ipotesi sul loro collegamento confrontando tempi e volumi. Il capitolo 18 approfondirà questo limite.

## Ripasso — Quale protezione interviene?

| Obiettivo | Meccanismo | Limite principale |
| --- | --- | --- |
| Evitare che il sito ordinario riceva direttamente l’IP del client | Circuito Tor con relay di uscita | Il sito può riconoscere account e cookie |
| Proteggere il contenuto sul tratto di uscita | HTTPS | L’uscita conosce la destinazione |
| Separare le richieste di terze parti tra siti | Isolamento dei circuiti di Tor Browser | I dati comunicati ai siti possono collegare i profili |
| Ridurre la riconoscibilità del browser | Configurazione uniforme e letterboxing | Alcune caratteristiche restano osservabili |
| Raggiungere un servizio senza uscire dalla rete Tor | Servizio onion | Occorre verificare la provenienza dell’indirizzo |
| Ridurre la riconoscibilità del primo collegamento | Bridge e trasporti collegabili | L’efficacia dipende dal tipo di osservazione |

## Riferimenti essenziali

- Tor Project — [Introduzione tecnica a Tor](https://spec.torproject.org/intro/), [costruzione dei circuiti](https://spec.torproject.org/tor-spec/creating-circuits.html) e [nodi di ingresso](https://support.torproject.org/about-tor/how-tor-works/entry-guards/).
- Tor Browser — [Gestione delle identità](https://support.torproject.org/tor-browser/features/managing-identities/), [protezioni contro il fingerprinting](https://support.torproject.org/tor-browser/features/fingerprinting-protections/) e [precauzioni d’uso](https://support.torproject.org/tor-browser/security/using-tb-safely/).
- Tor Project — [Funzionamento dei servizi onion](https://community.torproject.org/onion-services/overview/) e [struttura degli indirizzi onion](https://spec.torproject.org/rend-spec/encoding-onion-addresses.html).
- [Tor Project · Censura di rete](https://support.torproject.org/tor-browser/circumvention/) e [portale di supporto in italiano](https://support.torproject.org/it/).
- [Privacy Guides · Panoramica di Tor](https://www.privacyguides.org/it/advanced/tor-overview/).
