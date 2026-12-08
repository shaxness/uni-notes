### Firewall e sicurezza delle architetture di rete
Riprendendo quanto visto nelle lezioni precedenti, un **firewall** è un dispositivo hardware o software che filtra le comunicazioni sulla rete sulla base di determinate regole. Opera in serie rispetto alla comunicazione, i.e. i pacchetti devono attraversarlo prima di raggiungere la destinazione.

Un firewall di tipo **stateless** lavora sul singolo pacchetto, senza mantenere informazioni sullo stato della connessione TCP. Nel modello più semplice decide se inoltrarlo o scartarlo in base all'IP e alla porta di destinazione.

Due possibili approcci nella definizione delle regole:
- consentire tutto il traffico a meno che non sia esplicitamente vietato (*default allow*)
- bloccare tutto il traffico a meno che non sia esplicitamente consentito (*default deny*)

Il secondo approccio è quello preferibile dal punto di vista della sicurezza --> si espongono solo i servizi effettivamente necessari.

Un firewall può filtrare anche in base all'IP sorgente, ma questa informazione non è sufficiente per identificare un utente. Infatti, come abbiamo visto parlando di NAT, più dispositivi possono condividere uno stesso IP pubblico (es. tutti gli studenti collegati alla rete di un'università). Bloccare quell'IP in risposta al comportamento anomalo di un singolo dispositivo potrebbe quindi compromettere la **disponibilità** del servizio anche per gli utenti legittimi. Inoltre, in certi contesti l'IP sorgente può essere falsificato (*IP spoofing*).

#### SYN flooding e firewall stateful
Ricordiamo il three-way handshake di TCP: il client invia un segmento `SYN`, il server risponde con `SYN+ACK` e il client completa la connessione inviando `ACK`.

Tra il secondo e il terzo passaggio il server mantiene informazioni relative alla connessione non ancora stabilita. Se l'ACK finale non arriva, tali informazioni restano allocate per un certo periodo, fino alla scadenza di un timeout.

Il **SYN flooding** è un attacco DoS che sfrutta proprio questa caratteristica della macchina a stati di TCP --> un numero elevato di richieste di connessione lasciate incomplete può saturare le risorse che il server dedica alle connessioni in attesa, impedendo ad altri client di stabilire una connessione.

<img src="imgs/4_1.png" alt="SYN flooding" width="400"/>

Un firewall più evoluto può riconoscere un numero anomalo di tentativi di connessione e applicare opportuni limiti al traffico. Resta però il problema degli IP pubblici condivisi appena discusso.

Un **firewall stateful** mantiene informazioni sullo stato delle connessioni, ad es. può distinguere il traffico appartenente a una connessione già stabilita da quello relativo a una nuova connessione. Non è necessariamente lui a terminare la connessione TCP: può osservare lo scambio dei segmenti tra client e server.

Questa maggiore capacità di analisi comporta però un costo in termini di memoria e di elaborazione --> il firewall deve mantenere lo stato di molte comunicazioni contemporaneamente senza rallentare eccessivamente il servizio.

### Architettura di un sistema di servizi web
Supponiamo che un'azienda eroghi diversi servizi attraverso Internet. Possiamo distinguere tre livelli:
- **Web server**: gestisce l'interazione HTTP con il client e rende accessibili le risorse (ad es. pagine statiche o URL associate a funzionalità applicative)
- **Application server**: implementa la logica applicativa, eventualmente componendo più microservizi
- **Data server**: gestisce i dati, ad es. mediante DBMS relazionali o non relazionali.

Non c'è necessariamente una corrispondenza 1 a 1 tra gli elementi dei diversi livelli. Web server e application server possono anche essere integrati nello stesso sistema, ma è possibile separarli architetturalmente.

<img src="imgs/4_2.png" alt="Architettura a livelli e DMZ" width="600"/>

La **DMZ (Demilitarized Zone)** è una zona di rete separata dalla rete interna nella quale si possono collocare i servizi esposti verso Internet. L'idea è evitare che un dispositivo direttamente raggiungibile dall'esterno abbia accesso indiscriminato alle risorse interne.

Anche all'interno della rete aziendale è utile introdurre una **segmentazione**: i diversi livelli sono collocati in sottoreti distinte, con regole che disciplinano le comunicazioni tra di esse --> si limita la possibilità di *lateral movement*, i.e. che un attaccante, una volta compromessa una macchina, riesca a spostarsi verso altre macchine.

Si possono utilizzare più interfacce di uno stesso firewall oppure firewall distinti tra i vari livelli. Nel primo caso si ha una gestione centralizzata ma si mantiene un unico punto critico; nel secondo si possono differenziare le politiche di sicurezza dei vari segmenti.

---

### Evoluzione del protocollo HTTP: da HTTP/1.0 a HTTP/1.1
Il problema da cui partiamo è quello dell'**hosting di più siti web su una stessa infrastruttura**.

Supponiamo di avere un'azienda che vuole ospitare tre siti web distinti, ad es. `cyber26.example`, `cyber27.example` e `cyber28.example`.

Quando il client vuole accedere a uno di questi siti, attraverso il DNS ottiene l'IP associato al nome di dominio e stabilisce una connessione TCP verso tale IP (tipicamente sulla porta 80 nel caso di HTTP).

#### HTTP/1.0 e hosting basato sull'IP
Nel modello HTTP/1.0 originario considerato a lezione, la richiesta non contiene obbligatoriamente il nome dell'host di destinazione. Supponendo che i tre siti siano associati allo stesso IP e che il client chieda la risorsa `/index.html`, come può il server distinguere quale dei tre siti è stato richiesto?

Il nome utilizzato nella risoluzione DNS non è infatti contenuto nell'header IP né nell'header TCP! Se la richiesta HTTP non lo comunica, l'infrastruttura non dispone di questa informazione.

Una possibile soluzione consiste nell'associare a ogni sito un IP pubblico distinto. Il firewall/router può così discriminare le comunicazioni in base all'IP di destinazione e inoltrarle verso il server interno corrispondente.

<img src="imgs/4_3.png" alt="Hosting basato su indirizzi IP" width="500"/>

Due problemi di questa soluzione:
- gli indirizzi IPv4 pubblici costituiscono una risorsa limitata ($2^{32}$ indirizzi teorici, non tutti utilizzabili pubblicamente)
- assegnare un IP pubblico a ogni sito introduce un costo aggiuntivo per il fornitore di hosting, oltre al costo del nome di dominio.

#### HTTP/1.1 e campo Host
Una delle innovazioni fondamentali introdotte da **HTTP/1.1** è l'obbligatorietà del campo `Host` nell'header della richiesta HTTP. Ad esempio:

```http
GET /index.html HTTP/1.1
Host: cyber27.example

```

Il campo `Host` permette di comunicare a livello applicativo quale sito si vuole raggiungere, anche quando diversi nomi DNS sono associati allo stesso IP pubblico.

Possiamo quindi mettere davanti ai web server un dispositivo che legge la richiesta HTTP, estrae il campo `Host` e seleziona il server interno corrispondente.

<img src="imgs/4_4.png" alt="Virtual hosting tramite Host e reverse proxy" width="500"/>

Abbiamo così **un IP pubblico e più siti web** --> si risparmiano indirizzi pubblici e si riducono i costi dell'hosting. Si parla di *name-based virtual hosting*. I siti possono essere serviti anche da uno stesso web server configurato per gestire diversi host virtuali.

Nota la differenza rispetto a quanto faceva il firewall nel primo esempio: qui la selezione del destinatario si basa su un elemento del protocollo applicativo, non più soltanto sull'IP e sulla porta di destinazione.

### Reverse Proxy
Il dispositivo appena descritto può essere implementato come **Reverse Proxy (RP)**. Riprendendo la lezione precedente, il RP è un intermediario attivo tra client esterni e server interni.

Mentre un firewall a livello IP/TCP può filtrare una comunicazione senza terminare la connessione, il RP opera come endpoint TCP verso il client e come client verso il server interno --> abbiamo due connessioni distinte.

Nel modello semplificato di HTTP in chiaro il procedimento è:
1. il RP si mette in ascolto (`listen`) e accetta la connessione del client (`accept`)
2. riceve la richiesta HTTP (`receive`)
3. legge l'header `Host` e individua il server interno di riferimento
4. stabilisce una connessione verso tale server (`connect`), oppure utilizza una connessione già disponibile
5. inoltra la richiesta e riceve la risposta del server, che restituisce al client.

<img src="imgs/4_5.png" alt="Due connessioni TCP del reverse proxy" width="500"/>

Dal punto di vista del client, il RP appare come il web server stesso: il client non deve necessariamente conoscere l'architettura interna.

Un **forward proxy** svolge invece tipicamente il ruolo di intermediario per le comunicazioni in uscita dei client di una rete. Ad es. un'azienda può configurare i browser affinché passino attraverso un proxy che autentica gli utenti e consente l'accesso solo a determinati domini.

<img src="imgs/4_6.png" alt="Forward proxy e reverse proxy" width="550"/>

Un'altra tecnologia citata a lezione è la **CDN (Content Delivery Network)**: una rete di nodi che distribuisce contenuti (es. librerie JavaScript) avvicinandoli agli utenti e offrendo capacità di trasmissione elevata. Alcuni servizi CDN svolgono anche funzioni di reverse proxy, caching e filtraggio delle richieste.

#### Gestione delle connessioni nelle diverse versioni di HTTP
Nel modello tipico di HTTP/1.0 il client apre una connessione TCP, invia una richiesta, riceve la risposta e chiude la connessione. Se deve richiedere altre risorse, deve aprire nuove connessioni.

HTTP/1.1 consente di mantenere la connessione aperta per più scambi richiesta/risposta (**connessioni persistenti**, di default in HTTP/1.1; il concetto è associato a `keep-alive`). Si riduce così il costo di apertura di nuove connessioni TCP.

Con **HTTP/2** si introduce il *multiplexing*: più richieste e risposte possono essere contemporaneamente in corso sulla stessa connessione TCP. Le comunicazioni sono organizzate in stream identificati, così il client può ricondurre le risposte alle richieste corrispondenti anche se non sono completate nello stesso ordine.

Con **HTTP/3** si utilizza QUIC, che opera sopra UDP e implementa i meccanismi necessari per il trasporto affidabile degli stream senza utilizzare TCP.

<img src="imgs/4_7.png" alt="Evoluzione delle connessioni HTTP" width="600"/>

Un'osservazione architetturale fatta dal prof è che non è necessario utilizzare lo stesso protocollo in tutta l'infrastruttura: si possono gestire HTTP/2 o HTTP/3 sul lato esterno e mantenere HTTP/1.1 nei collegamenti interni tra proxy e servizi. Ciò può semplificare l'analisi del traffico applicativo e l'integrazione con i sistemi esistenti.

---

### HTTPS e proprietà di sicurezza della crittografia
**HTTPS** consiste nel trasporto di HTTP attraverso un canale protetto mediante TLS (in passato SSL).

Prima di analizzare HTTPS il prof richiama una distinzione importante: **la cifratura da sola non garantisce l'integrità né l'autenticità dei dati**.

Consideriamo ad es. un cifrario a blocchi come AES, con blocchi di 128 bit. Per ogni chiave fissata $k$, la funzione di cifratura del singolo blocco è una biiezione:

$$E_k:\{0,1\}^{128}\longrightarrow\{0,1\}^{128}$$

Il dominio e il codominio possiedono entrambi $2^{128}$ elementi. A ogni blocco cifrato corrisponde quindi un blocco in chiaro attraverso $D_k=E_k^{-1}$.

<img src="imgs/4_8.png" alt="Cifratura a blocchi come permutazione" width="400"/>

Se un attaccante modifica un bit di un blocco cifrato, il nuovo blocco possiede comunque un'immagine mediante la funzione di decifratura. Il semplice fatto che sia decifrabile non permette al destinatario di stabilire se il dato è stato alterato.

A lezione viene proposto un esempio intuitivo di ridondanza: riservare gli ultimi 10 bit di un blocco a una costante, ad es. tutti 1, e usare solo i primi 118 bit per i dati. Dopo la decifratura si controlla la costante. Questo illustra il costo in termini di informazione aggiuntiva necessaria per verificare i dati, ma **non costituisce di per sé un meccanismo sicuro di autenticazione crittografica**. Anche il padding ordinario non equivale a un MAC.

TLS combina la cifratura con meccanismi di integrità e autenticazione (ad es. AEAD nelle versioni moderne). HTTPS non garantisce tuttavia che il servizio remoto sia affidabile in senso assoluto, che il contenuto sia innocuo o che tutte le componenti dell'architettura siano sicure. Non offre automaticamente il non ripudio dei messaggi applicativi.

### Crittografia asimmetrica e distribuzione delle chiavi pubbliche
Supponiamo che Alice voglia inviare a Bob un messaggio riservato. Utilizzando uno schema di cifratura a chiave pubblica:

$$c=\operatorname{Enc}(pk_B,m),\qquad m=\operatorname{Dec}(sk_B,c)$$

Alice usa la chiave pubblica di Bob, mentre Bob utilizza la propria chiave privata per decifrare. Chiunque conosca $pk_B$ può però cifrare un messaggio per Bob --> questo non dimostra l'identità di Alice.

Il problema fondamentale è: **come fa Alice a sapere che la chiave pubblica che sta utilizzando appartiene veramente a Bob?**

Se i due interlocutori si conoscono, possono scambiarsi le chiavi pubbliche attraverso un canale fidato. Su Internet però il client normalmente non conosce a priori la chiave pubblica di tutti i server con cui deve comunicare.

Se un attaccante riuscisse a sostituire la chiave pubblica di Bob con la propria, Alice potrebbe instaurare una comunicazione cifrata con l'attaccante credendo di comunicare con Bob.

#### Certification Authority e certificati digitali
Una **Certification Authority (CA)** è un'entità che emette certificati digitali, associando una chiave pubblica a un'identità (nel caso dei siti web, a uno o più nomi DNS).

Il richiedente genera la coppia di chiavi e dimostra di possedere la chiave privata associata a quella pubblica, normalmente mediante una richiesta di certificato firmata. La CA verifica quanto richiesto dalla propria politica di emissione, inclusa l'autorizzazione rispetto al dominio, e firma digitalmente il certificato.

La CA non deve partecipare a tutte le comunicazioni tra client e server: il client può verificare la firma del certificato utilizzando la chiave pubblica dell'autorità emittente.

Sorge nuovamente il problema: come conosce il client la chiave pubblica della CA? --> entra in gioco la **catena di fiducia (chain of trust)**.

<img src="imgs/4_9.png" alt="Catena dei certificati e root store" width="450"/>

Il certificato del server può essere firmato da una CA intermedia, il cui certificato è a sua volta firmato da un'altra CA, fino ad arrivare a una **Root CA** considerata fidata. Il browser o il sistema operativo dispone infatti di un archivio di autorità fidate, il *trust store* (o root store).

Il client verifica la catena delle firme, la validità dei certificati e la corrispondenza tra il nome DNS richiesto e i nomi autorizzati dal certificato del server (in particolare il campo **SAN – Subject Alternative Name**). Se la verifica fallisce, il client deve rifiutare la connessione o segnalare l'errore.

#### Catena di fiducia e MITM
Il modello dipende dalla fiducia riposta nelle CA. Se nel trust store viene inserita un'autorità non affidabile, certificati da essa emessi potrebbero essere accettati dal client anche quando non rappresentano il vero server remoto.

Un intermediario in possesso di una CA fidata dal client potrebbe terminare una sessione TLS lato client e instaurarne una seconda verso il server remoto. I dati sono cifrati sui due collegamenti ma sono accessibili in chiaro all'intermediario.

<img src="imgs/4_10.png" alt="Intermediazione TLS e trust store" width="500"/>

Questo evidenzia l'importanza della protezione del trust store e della corretta verifica dei certificati. La presenza del lucchetto nel browser non è una garanzia assoluta di affidabilità del sito.

### TLS handshake e il problema dell'hosting HTTPS
Per stabilire una comunicazione HTTPS, prima dello scambio dei dati HTTP occorre instaurare un canale TLS.

Il modello semplificato presentato a lezione è il seguente:
- il client invia un messaggio iniziale (`ClientHello`)
- il server presenta il proprio certificato e il client ne verifica la validità
- attraverso l'handshake vengono concordate le chiavi di sessione e verificata l'autenticità del server
- lo scambio dei dati applicativi avviene usando crittografia simmetrica, più efficiente per il trasferimento di grandi quantità di dati.

Nei protocolli TLS moderni la negoziazione avviene normalmente tramite scambio di chiavi effimere e firme, non tramite cifratura RSA di una sfida.

#### Hosting HTTPS senza SNI
Torniamo al problema dei tre siti ospitati sullo stesso IP pubblico. Con HTTP/1.1 abbiamo risolto il problema grazie al campo `Host`. Ma con HTTPS la richiesta HTTP, incluso il campo `Host`, viene inviata all'interno del canale cifrato, **dopo** che il server ha dovuto scegliere il proprio certificato!

Nel modello storico senza indicazione del nome del server nell'handshake, il server riceve il messaggio iniziale del client ma non sa quale dei diversi domini ospitati sullo stesso IP sia stato richiesto. Quale certificato deve presentare?

<img src="imgs/4_11.png" alt="Problema di scelta del certificato senza SNI" width="500"/>

Se i siti richiedono certificati distinti, ritorna quindi il problema dell'associazione tra indirizzo IP e sito web. Una soluzione è usare IP diversi; un'altra possibilità, dove appropriato, è usare un certificato valido per più nomi DNS.

#### SNI (Server Name Indication)
L'estensione **SNI** di TLS permette al client di specificare il nome DNS del server che intende raggiungere già nel `ClientHello`, prima della scelta del certificato.

Il server o l'intermediario TLS può così individuare la configurazione e il certificato associati al nome richiesto.

<img src="imgs/4_12.png" alt="Hosting HTTPS con Server Name Indication" width="550"/>

Esempio: i tre nomi DNS `cyber26.example`, `cyber27.example` e `cyber28.example` sono associati allo stesso IP pubblico. Il client vuole raggiungere il secondo sito:
1. risolve il nome DNS e si connette all'IP pubblico
2. invia un `ClientHello` contenente SNI = `cyber27.example`
3. viene selezionato il certificato corrispondente
4. il client verifica il certificato e completa l'handshake
5. solo a questo punto invia la richiesta HTTP cifrata.

Abbiamo recuperato così il vantaggio del virtual hosting anche per HTTPS: **un IP pubblico, più siti, certificati distinti**.

Due ruoli da distinguere: un proxy che termina TLS può scegliere il certificato e leggere successivamente la richiesta HTTP; un intermediario che si limita a instradare TLS sulla base dello SNI può inoltrare il canale cifrato al backend senza decifrarne il contenuto.

#### Implicazioni dello SNI per la sicurezza
Nel modello tradizionale illustrato a lezione, lo SNI è presente in chiaro nel `ClientHello`. Un osservatore del traffico può quindi conoscere il nome del sito richiesto anche senza poter leggere il contenuto HTTP.

Questo comporta una perdita di riservatezza dei metadati della comunicazione. Inoltre un intermediario che disponga già delle condizioni necessarie per un MITM TLS (ad es. una CA fidata dal client) conosce il nome per il quale dovrebbe presentare un certificato.

**Lo SNI da solo non consente di decifrare HTTPS né di effettuare un MITM autenticato**: rimangono necessarie le condizioni relative alla fiducia e all'autenticazione discusse sopra.

Il parallelo con HTTP/1.1 è quindi il seguente:
- `Host` risolve il problema della selezione del sito a livello HTTP
- `SNI` risolve il problema della selezione della configurazione TLS prima che sia possibile leggere `Host`.

---

### IDS, IPS e Web Application Firewall
Il reverse proxy rappresenta un punto particolarmente interessante dal punto di vista della sicurezza, perché attraverso di esso transitano le richieste verso i servizi aziendali. Se termina TLS, può analizzare anche i dati HTTP in chiaro.

Distinguiamo due approcci al monitoraggio e alla difesa delle comunicazioni:

- **IDS (Intrusion Detection System)**: osserva il traffico in parallelo, ad es. ricevendone una copia da una porta di mirroring dello switch. Analizza le comunicazioni e genera alert quando riconosce eventi anomali. Nel modello passivo descritto a lezione non può bloccare direttamente il pacchetto originale, che segue il proprio percorso. Un vantaggio è che un guasto dell'IDS non interrompe necessariamente l'erogazione del servizio.
- **IPS (Intrusion Prevention System)**: lavora in serie rispetto al traffico e può intervenire attivamente, bloccando le comunicazioni riconosciute come non consentite. Introduce però costi di elaborazione e un possibile punto critico per la disponibilità.

<img src="imgs/4_13.png" alt="IDS in parallelo e IPS in serie" width="550"/>

Un **WAF (Web Application Firewall)** è un firewall specializzato nella protezione delle applicazioni web. Nel modello del corso viene implementato come reverse proxy: riceve le richieste, le analizza secondo regole applicative e decide se inoltrarle verso i servizi interni oppure bloccarle.

A differenza del firewall IP/TCP elementare, può ragionare sulla struttura delle richieste HTTP e sui dati applicativi. I Next Generation Firewall possono integrare capacità di analisi più evolute; WAF, IPS e NGFW non sono però necessariamente sinonimi.

### Inquadramento organizzativo della cybersecurity
All'inizio della lezione il prof richiama due componenti importanti anche per il progetto d'esame:
- **SOC (Security Operations Center)**: struttura organizzativa che si occupa del monitoraggio, dell'analisi e della gestione degli eventi di sicurezza
- **SIEM (Security Information and Event Management)**: sistema che raccoglie e correla eventi e log provenienti da diverse componenti, mettendoli a disposizione di chi si occupa della sicurezza.

Gli alert prodotti dai dispositivi di sicurezza devono quindi essere inquadrati in un'architettura più ampia di monitoraggio e gestione degli incidenti. Il prof indica inoltre ISO/IEC 27001 e NIST Cybersecurity Framework 2.0 come riferimenti da approfondire sulle slide dedicate.

Viene richiamato anche il tema della sicurezza industriale: macchine a controllo numerico e sistemi di produzione possono dipendere da software e sistemi operativi obsoleti, difficili da aggiornare senza rischiare di interrompere la produzione. In questi contesti una compromissione può avere conseguenze anche sulla sicurezza fisica delle persone. Analogamente, modifiche al firmware o alla fase di bootstrap (UEFI) possono compromettere la fiducia nei livelli successivi del sistema.


