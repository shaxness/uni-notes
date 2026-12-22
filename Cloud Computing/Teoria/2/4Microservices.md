Si illustrano i **microservizi**, le loro origini e il legame con la virtualizzazione basata su container, per poi arrivare a parlare del serverless computing e di architetture derivate.

I **microservizi** sono uno stile architetturale per la progettazione di applicazioni distribuite. L'idea è decomporre un'applicazione in un insieme di servizi di piccole dimensioni, autonomi e **loosely coupled** che cooperino tra loro.  
L'obiettivo dello stile è semplificare lo sviluppo, la gestione e l'evoluzione dell'applicazione grazie a questa suddivisione in unità più piccole e indipendenti (*self-contained units*).

<img src="imgs/4_1.png" alt="Microservices" width="400"/>

Le principali caratteristiche dei microservizi sono:
- **Modularità** grazie alla suddivisione in servizi loosely coupled;
- **Rapid deployment and scalability** in quanto ogni microservizio può essere rapidamente distribuito e scalato in modo indipendente dagli altri;
- **Data management**: ciascun servizio gestisce generalmente un proprio database, usando ad es. DB relazionali o NoSQL

Per la comunicaizone tra microservizi si possono usare diversi meccanismi studiati nella prima parte del corso, come RPC, Message Queues, sistemi Pub/Sub...

Spesso inoltre si preferiscono microservizi **stateless**, demandando la gestione dello stato a un layer di persistenza esterno alle singole istanze (come appunto un database o un sistema di caching distribuito).

I microservizi non sono un paradigma nuovo, ma costituiscono un'evoluzione delle Service Oriented Architectures (SOA) e dei Web Services.

## SOA e Web Services 

La **Service Oriented Architecture (SOA)** è un paradigma architetturale per la progettazione di software distribuiti fatti di servizi debolmente accoppiati.

Si vuole fornire un meccanismo tramite cui sia possibile *offrire i servizi*, *scoprirli* (tramite *service discovery*), *interagirci* e potenzialmente *combinarne l'utilizzo* per creare applicazioni più complesse.

I servizi possono anche esser gestiti da organizzazioni diverse, e ciascuno di essi dispone di un'interfaccia ben definita e può fornire garanzie legate a requisiti non funzionali (es. prestazioni e disponibilità) specificate tramite uno **SLA (Service Level Agreement)**.

Le principali proprietà delle SOA sono:
- **Logical view of services**: i servizi sono viste come entità astratte senza necessità di conoscerne l'implementazione concreta;
- **Message- and description-oriented**: l'interazione avviene tramite msg e ciascun servizio è caratterizzato da un'interfaccia 
- **Service granularity and network orientation**: le funzionalità vengono organizzate in servizi accessibili tramite rete
- **Platform neutral**: l'uso dei servizi è indipendente dalla piattaforma di implementazione, grazie all'uso di protocolli standardizzati (es. HTTP, SOAP, REST, ecc.)

In **SOA** agiscono tre entità fondamentali:
- **Service requestor (o consumer)** che richiede l'esecuzione del servizio
- **Service provider** che implementa il servizio e ne espone l'interfaccia
- **Service registry** che mantiene le descrizioni dei servizi disponibili e permette di scoprirli

<img src="imgs/4_2.png" alt="SOA" width="400"/>

Il processo di interazione si articola poi in tre fasi: **Publish** dove il service provider pubblica nel registry la descrizione del servizio, **Find** dove il service requestor interroga il registry per individuare un servizio corrispondente alle proprie esigenze ed ottenerne l'endpoint, **Bind** per cui il requestor contatta il provider per usare il servizio.

---

I **Web Services** rappresentano una delle implementazioni più comuni di SOA.  

Per definizione di W3C, un Web Service è *un sistema software progettato per supportare l'interazione interoperabile tra macchine attraverso una rete*.

Le principali caratteristiche sono che *l'interfaccia del servizio è descritta in formato interpretabile automaticamente* (es. WSDL) e *i client interagiscono con il servizio tramite msg ad alto livello, tipicamente via HTTP*.

L'ecosistema dei Web Services comprende molti standard e protocolli:
- *WSDL* per la descrizione dell'interfaccia del servizio
- *SOAP* per la comunicazione tramite scambio di messaggi
- *UDDI* per la realizzazione del service registry
- *BPEL* per la definizione di processi di business tramite composizione di servizi

Altro standard è **BPMN** per la modellazione dei processi di business --> nel corso del tempo la presenza di tutti questi standard ha reso l'ecosistema dei Web Services complesso.

Un concetto importante nel mondo dei Web Services è quello di **Enterprise Service Bus (ESB)**: si tratta di un middleware che permette l'integrazione e interazione di servizi eterogenei.

SI occupa principalmente di **routing** dei messaggi tra i servizi, **mediazione** tra servizi con interfacce diverse e **trasformazione** dei messaggi tra formati diversi.

<img src="imgs/4_3.png" alt="ESB" width="400"/>

L'ESB è quindi un middleware di comunicazione avanzato, che però introduce anche complessità e overhead nell'architettura.

### SOA vs Microservices

**SOA vs Microservices**: i microservizi riprendono l'idea delle SOA di costruire applicazioni tramite sercizi indipendenti e cooperativi, ma adottano un approccio più leggero...  

Quattro differenze sostanziali:
- **Heavyweight vs lightweight**: in SOA middleware complessi come ESB e tanti protocolli standard come SOAP, WSDL...  
  Nei microservizi invece comunicazione leggera via REST/HTTP, gRPC o middleware più semplici come RabbitMQ, Kafka...
- **Architectural view**: in SOA integrazione di applicazioni aziendali esistenti, mentre per i microservizi si costruisce un'applicazione tramite servizi indipendenti e autonomi
- **Data ownership**: nei microservizi ogni servizio gestisce i propri dati, mentre in SOA spesso si usano database condivisi
- **Deployment**: nei SOA spesso si ha necessità di fare deployment congiunto e coordinato, nei microservizi invece deployment indipendente e rapido di ciascun servizio

In particolare i microservizi *non richiedono la complessa stratificazione di protocolli e middleware tipica dei tradizionali Web Services*: ad es. un microservizio può esporre un'API RESTful oppure usare gRPC (che sappiamo basarsi su HTTP/2).

## Microservices and Containers
I microservizi sono strettamente legati alla virtualizzazione basata su container: infatti la modalità di deployment più comune è quella che prevede **un'istanza di miscroservizio per container**.

In particolare ogni microservizio è impacchettato con le proprie dipendenze in un'immagine, ogni istanza del microservizio è eseguita in un container separato e più container ottenuti dalla stessa immagine rappresentano più repliche dello stesso microservizio.

<img src="imgs/4_4.png" alt="Microservices and Containers" width="400"/>

I vantaggi nell'uso dei container per il deployment dei microservizi sono:
- **Scale out/in**: scaling orizzontale grazie alla possibilità di modificare facilmente il numero di repliche di ciascun microservizio
- **Scale up/down** grazie alla possibilità di modificare le risorse assegnate a ciascun container
- **Isolation between instances**
- **Possibilità di imporre limiti sull'uso di risorse per ciascun microservizio**
- **Fast build and startup** grazie alla leggerezza dei container rispetto alle VM

Lo **svantaggio** principale è la necessità di usare **strumenti per l'orchestrazione dei container** (es. Kubernetes per applicazioni distribuite su molteplici host)...

## Microservices Pros and Drawbacks

Analizziamo ora quali sono i principali **vantaggi** delle architetture a microservizi in generale.

**Increased software agility**: ogni microservizio rappresenda un'unità indipendente in termini di sviluppo, deployment, versioning, scaling.  
Inoltre grazie all'**encapsulation via APIs** i dettagli implementativi sono nascosti agli altri componenti dell'applicazione.

**Improved scalability and fault isolation**: si può scalare indipendentemente i singoli servizi aumentando le risorse dove necessario.  
Inoltre eventuali guasti possono essere maggiormente circoscritti al servizio interessato, evitando se possibile che compromettano l'intera applicazione.

**Increased reusability across business domains**: un microservizio può essere riutilizzato in contesti diversi, anche in applicazioni differenti.

**Improved data security**: la separazione dei servizi e rispettivi dati permette di limitare l'accesso alle informazioni

**Fast deployment pipeline** grazie al fatto che ogni servizio può essere sviluppato, testato e distribuito in modo indipendente dagli altri.

**Team autonomy**: team diversi possono occuparsi dello sviluppo e gestione di microservizi diversi.

---

Nella progettazione di un'architettura a microservizi bisogna evitare **un'eccessiva frammentazione dell'applicazione**.

I principali **svantaggi** sono:
- **Network overhead**: la comunicaizione tra microservizi diversi avviene attraverso la rete --> si introduce latenza e traffico aggiuntivi rispetto a chiamate locali
- **Operational complexity**: aumenta il numero di servizi da distribuire, monitorare e gestire
- **System complexity**: aumenta la complessità nella gestione di consistenza dei dati, dei guasti e dipendenze tra servizi
- **Testing, monitoring and debugging** diventano operaizioni più difficili dato che coinvolgono più servizi indipendenti e distribuiti

Esempi di architetture a microservizi sono Netflix o Uber, che ad oggi sono costituite da migliaia di microservizi...

Il trade-off fondamentale è quindi tra **indipendenza e scalabilità dei singoli componenti** rispetto però a una **maggiore complessità complessiva del sistema distribuito**.

## Microservices and Scalability
Per garantire la **scalabilità** di un'applicazione a microservizi si può:
- eseguire più repliche dello stesso microservizio
- distribuire le richieste tra diverse istanze, tramite un load balancer

In generale la facilità con cui è possibile scalare un microservizio dipende da come è gestito il suo stato: si preferisce in questo senso usare **servizi stateless** dato che cono più facilmente replicabili e scalabili rispetto agli stateful.

Uno **stateless service** è un servizio che non memorizza internamente lo stato del client o della sessione. **Lo stato viene del tutto mantenuto su un sistema esterno** (es. database, sistema di caching, file system distribuito, volume condiviso, servizio storage cloud etc..) --> dire che un servizio è stateless non significa che non usi uno stato, ma che non lo mantiene internamente tra una richiesta e l'altra.

<img src="imgs/4_5.png" alt="Stateless vs Stateful" width="400"/>

I principali vantaggi nell'uso di servizi stateless sono:
- **Maggiore facilità nel fare scale out** in quanto è sufficiente creare nuove istanze senza replicare lo stato interno
- **Maggiore tolleranza ai service failure** in quanto se un'istanza subisce un crash può subito essere sostituita da un'altra senza dover ricostruire lo stato interno

Se più repliche accedono contemporaneamente allo stesso stato esterno --> è necessario **gestire la concorrenza**.  
In questo senso due situazioni possibili:
- il sistema di storage gestisce direttamente gli accessi concorrenti
- il sistema di storage non offre questa funzionalità --> bisogna introdurre meccanismi di sincronizzazione come i lock.

---

Uno **stateful service** è un servizio che memorizza internamente il proprio stato. Quando vengono create più repliche dello stesso servizio --> bisogna gestire e sincronizzare lo stato delle varie istanze...

La gestione dello stato introduce quindi maggiore complessità, latenza e difficoltà nella scalabilità e tolleranza ai guasti.

<img src="imgs/4_6.png" alt="Stateful vs Stateless" width="400"/>

Esistono diverse strategie per gestire lo stato quando si scalano i servizi stateful:
- **Centralized store**: lo stato è memorizzato anche in un database esterno o in una cache condivisa --> tutte le istanze modificano lo stato tramite questo sistema esterno
- **State replication**: lo stato è replicato tra le diverse istanze del servizio --> servono opportuni meccanismi di sincronizzazione per mantenere consistenti le copie dello stato
- **State partitioning (aka sharding)**: lo stato è suddiviso in più partizioni grazie a una **partition key**, e ciascuna istanza gestisce una o più partizioni. Le richieste devono essere indirizzate all'istanza che gestisce la partizione corrispondente.
- **Sticky sessions**: il LB indirizza tutte le richieste provenienti dallo stesso client alla stessa istanza del microservizio. Approccio meno usato nell'ambito dei microservizi dato che il fallimento di una replica può compromettere la sessione del client.
- **Event Sourcing and CQRS**: pattern che approfondiremo poi; Event Sourcing rappresenta la memorizzazione dei cambiamenti di stato sotto forma di eventi, CQRS invece la separazione delle operazioni di lettura e scrittura

In generale lo scaling dei servizi stateful comporta maggior complessità operativa e minore elasticità rispetto allo scaling dei servizi stateless.

## Microservice Patterns
Per progettare applicazioni a microservizi si possono usare diversi **Design Patterns**, i.e. soluzioni architetturali riutilizzabili per problemi ricorrenti.

Le categorie di pattern che affronteremo sono Decomposition, Service Discovery, Communication, Reliability, API, Data management e distributed transactions, Observability.

### Decomposition Patterns
Un'**applicazione monolitica** è un'applicazione sviluppata e distribuita come un'unica unità. L'obiettivo dei decomposition patterns è suddividere un'applicazione monolitica in più microservizi indipendenti.

Esistono diversi approcci che si possono usare a seconda delle caratteristiche dell'applicazione.

Nella progettazione della decomposizione bisogna considerare i seguenti principi:
- **Stable architecture**: i confini tra i microservizi dovrebbero essere relativamente stabili, senza dover modificare frequentemente la decomposizione
- **High cohesion** ossia ogni microservizio dovrebbe implementare un insieme ristretto di funzionalità che siano correlate tra loro
- **Common Closure Principle** (!): le funzionalità che tendono a cambiare insieme dovrebbero appartenere allo stesso microservizio (idealmente, una modifica dovrebbe sempre interessare un solo servizio)
- **Loose coupling**: ogni microservizio espone un'API che ne incapsula l'implementazione. Le modifiche all'implementazione non dovrebbero avere conseguenze sui client che lo usano, a patto che l'interfaccia resti compatibile.
- **Testability**: ogni microservizio dovrebbe poter essere testato indipendentemente dagli altri
- **Team size and ownership**: un microservizio dovrebbe esser sufficientemente piccolo da poter essere gestito da un *two-pizza team* (6-10 persone)

#### Decomposition by Business Capability
Il primo approccio consiste nel decomporre l'applicazione sulla base delle **business capabilities**: una business capability è una funzionalità svolta dall'organizzazione per generare valore.

Il pattern in questione adotta quindi una prospettiva organizzativa, concentrandosi su **ciò che l'azienda deve fare**.

Es. Consideriamo un'applicaizione di e-commerce per l'acquisto di prodotti online. Si possono individuare diverse business capabilities: *Gestione degli ordini*, *Inventario* per il magazzino, *Catalogo dei prodotti* e *Gestione delle consegne --> ad ogni business capability viene associato un microservizio.

I vantaggi sono che **è utile per ottenere una decomposizione iniziale dell'applicazione e organizzare i team di sviluppo**, e che tende a realizzare **stable architectures** dato che le business capabilities cambiano raramente.

#### Decomposition by DDD Subdomain
Questo approccio è basato sul **Domain-Driven Design DDD**.  
Qui il business rappresenta il **domain** che viene diviso in più **subdomains**, dove ciascun sottodominio è *rappresentato con un proprio modello* e viene definito un **bounded context**.

Un **bounded context** rappresenta il confine nel quale un certo modello e il relativo vocabolario possiedono un significato preciso. Lo stesso concetto può quindi avere significati diversi in sottodomini diversi.

Riprendiamo l'esempio di e-commerce --> il concetto di *ordine* assme significati diversi a seconda del sottodominio considerato: nel sottodominio *Gestione degli ordini* un ordine rappresenta una richiesta di acquisto (info rilevanti sono quantità, prezzo, stato..), nell'*Inventario* una prenotazione delle scorte (codice prodotto, quantità...), nella *Delivery* un pacco da consegnare (indirizzo, peso, corriere...).  

Ciascun microservizio viene quindi costruito attorno a un proprio bounded context. Tra i **vantaggi** il fatto che è **particolarmente adatto a domini complessi, con numerose regole di business**.  
Gli svantaggi principali invece sono che **richiede conoscenza approfondita del dominio applicativo** e c'è il **rischio di portare a un'eccessiva frammentazione dell'applicazione**.

---

**Business Capability vs DDD subdomain**: la differenza fondamentale tra i due approcci sta nel criterio usato per effettuare la decomposizione. 

<img src="imgs/4_7.png" alt="Business Capability vs DDD subdomain" width="400"/>

Nella pratica i due approcci spesso si sovrappongono e possono portare alla stessa decomposizione dell'applicazione.  
Generalmente si può partire da una decomposizione per business capability per poi affinarla successivamente tramite decomposizione per sottodomini.

### Service Discovery Patterns
Una volta individuati i microservizi che compongono l'applicaizone, si deve permettere loro di localizzare e contattare le istanze degli altri servizi. 

In u nsistema distribuito, **le locazioni di rete** delle istanze (i.e. IP e porte) **possono cambiare dinamicamente** a causa di autoscaling, failures o upgrade dei microservizi --> non è opportuno definire staticamente gli indirizzi delle singole istanze.

Il **Service Discovery** fornisce due principali funzionalità:
- **Registrazione** delle istanze dei microservizi, quando vengono avviate queste si registrano in un service registry
- **Lookup / resolution** per cui i client possono individuare dinamicamente l istanze dei servizi che vogliono utilizzare

Il **Service Registry** è un registro condiviso che memorizza info legate ai servizi disponibili, istanze dei servizi e le locazioni di rete delle singole istanze --> i client contattano il registry per ottenere l'endpoint di un servizio.  

Esistono due principali modi d'uso del Service Registry: **Client-side discovery** e **Server-side discovery**.

#### Client-side Service Discovery
Qui è il client stesso a occuparsi della discovery e del load balancing tra le istanze del servizio.

Il client:
1. interroga il Service Registry per ottenere la lista di istanze disponibili del servizio richiesto
2. usa un algoritmo di LB per selezionare un'istanza e invia la richiesta a quella selezionata

I vantaggi sono **fewer hops without an intermediary** (la richiesta è inoltrata direttamente al servizio senza passare per un load balancer) e *possibilità di memorizzare localmente in cache le info ottenute dal Service Registry*.

Gli svantaggi sono che **ogni client deve implementare la logica di discovery e lb** e che il *bilanciamento del carico può risultare meno coordinato tra client diversi.

esempi sono Netflix Eureka e gRPC client-side load balancing.

<img src="imgs/4_8.png" alt="Client-side Service Discovery" width="400"/>

#### Server-side Service Discovery
Qui il client invia le richieste a un LB che si trova in una locazione conosciuta.  

Il LB si comporta esattamente come il client nel client-side discovery: interroga il Service Registry per ottenere la lista di istanze disponibili del servizio richiesto, seleziona un'istanza secondo un algoritmo e inoltra la richiesta a quella selezionata.

I vantaggi sono che **il client stays simple** dato che non deve implementare la logica di discovery e lb, e che *il bilanciamento può beneficiare di una visione più glovale delle richieste provenienti da client diversi*.

Gli svantaggi che **il LB rappresenta un'ulteriore componente da configurare e gestire**, e in generale può rappresentare un **collo di bottiglia**.

Esempi sono AWS Load Balancer e Kubernetes Service.

<img src="imgs/4_9.png" alt="Server-side Service Discovery" width="400"/>

### Communication Style Patterns
Per la comunicazione tra microservizi si possono usare due principali approcci, già studiati nella prima parte del corso:
- **Remote Procedure Invocation**: comunicazione basata sul modello **request/response** per cui un microservizio invoca un'operazione offerta da un altro microservizio. Meccanismi tipici sono HTTP/REST o RPC, e l'interazione è di tipo *one-to-one*.  
  Il principale svantaggio è che **la disponibilità del servizio chiamante può esser compromessa se il servizio invocato è lento o non disponibile**.
- **Messaging**: comunicazione basata sullo scambio di msg/eventi. Meccanismi tipici sono Message Queues o sistemi Pub/Sub, e l'interazione può essere di tipo *one-to-one* o *one-to-many*.  
  I principali vantaggi sono **maggiore resilienza contro i guasti** e **decoupling più forte tra i servizi** (in particolare il temporale)

Non si approfondiscono ulteriormente questi meccanismi dato che sono già stati ampiamente trattati nella prima parte del corso.

### Service Interaction
Per definire come i diversi microservizi cooperano nella realizzazione di un'applicazione si possono usare due pattern principali: **Orchestration** e **Choreography**.

L'**orchestration** rappresenta un approccio centralizzato dove un componente detto **orchestrator** coordina le interazioni tra i diversi microservizi.  
L'orchestratore conosce il workflow complessivo dell'applicazione e si occupa di invocare e combinare i servizi che ne fanno parte, mentre i singoli microservizi possono non essere a conoscenza della composizione complessiva.

La **choreography** rappresenta invece un approccio decentralizzato, dove l'interazione tra microservizi è definita mediante *scambio di messaggi*, *regole* e *accordi tra servizi* --> ogni microservizio reagisce direttamente agli eventi o messaggi ricevuti, senza la presenza di un coordinatore centralizzato.

Es. immaginiamo la registrazione di un nuovo utente in un programma fedeltà --> quando viene registrato un nuovo cliente, bisogna *creare il relativo account*, *inviare mail di benvenuto* e un *welcome kit*. Allora:

<img src="imgs/4_10.png" alt="Orchestration vs Choreography" width="400"/>

---

I **pro** dell'**orchestration** sono che è l'approccio più semplice e maggiormente diffuso. Ci sono però diversi **cons**:
- **L'orchestratore rappresenta rischio di SPOF e performance bottleneck**
- **Forte dipendenza dall'orchestrator**
- **Il coordinamento centralizzato può introdurre ulteriore traffico di rete e latenza**

La **choreography** al contrario ha come **pro** un **Loose coupling** tra servizi e **maggiore flessibilità** in quanto a possibilità di modificare indipendentemente i singoli servizi.

Tra i **contro** invece:
- **I servizi dipendono dal formato condiviso degli eventi**
- **Manca visione globale esplicita del workflow complessivo**
- **Maggiore difficoltà nel monitoraggio e individuazione delle cause dei problemi (debugging)**
- **Maggiore complessità nel garantire la consegna affidabile dei messaggi**

### API Gateway Pattern
L'API Gateway rapprsenta un unico punto di accesso per i client di un'applicazione a microservizi tramite il quale le richieste sono indirizzate ai servizi appropriati.  

### Reliability Pattern: Circuit Breaker
In un'applicazione a microservizi, il fallimento di un servizio può propagarsi agli altri servizi che dipendono da esso, causando così un **cascading failure**.  

es. `Service A ──→ Service B ──→ Service C` se `C` crasha, `B` potrebbe continuare ad invocarlo, attendendo la scadenza del timeout e ripetendo le richieste. In questo periodo anche `A` potrebbe restare in attesa di una risposta da `B`.

Il **Circuit Breaker** rappresenta un pattern che permette di limitare la propagazione dei guasti tra microservizi. L'idea è introdurre un proxy tra il client e il servizio remoto, che si comporta come una sorta di "interruttore":
```text
Service A ──→ Circuit Breaker ──→ Service B
```
Quando il servizio remoto funziona bene --> le richieste vengono inoltrate normalmente; quando invece si rileva un numero eccessivo di fallimenti --> il Circuit Breaker interrompe temporaneamente l'inoltro delle richieste.

#### Circuit Breaker States
Il Circuit Breaker può trovarsi in tre stati diversi:

<img src="imgs/4_11.png" alt="Circuit Breaker States" width="400"/>

Se **Closed** allora il Circuit Breaker inoltra normalmente le richieste al servizio remoto (si presuppone che il servizio remoto funzioni correttamente).

Si passa a **Open** se i fallimenti superano una certa soglia --> qui le richieste falliscono immediatamente senza essere inoltrate al servizio remoto. Può esser eventualmente restituita una **fallback response** (i.e. una risposta predefinita o un messaggio di errore).

Dopo un certo intervallo di tempo, il Circuit Breaker passa allo stato **Half-Open** dove si consente il passaggio di un numero limitato di richieste di prova, per verificare se il servizio ha ripreso a funzionare:
- se le richieste hanno successo --> si torna allo stato Closed
- se le richieste falliscono --> si torna allo stato Open e il timeout viene riavviato.

<img src="imgs/4_12.png" alt="Circuit Breaker State Transitions" width="400"/>

---

Concentriamoci sulla differenza rispetto ai tradizionali meccanismi di timeout e ritrasmissione delle RPC.

Senza Circuit Breaker, ogni nuova invocazione di un servizio non disponibile può comportare un'attesa dovuta al timeout e a eventuali ritrasmissioni. Con Circuit Breaker in stato Open invece il fallimento viene comunicato immediatamente al servizio chiamante.

Questo comportamento è noto come **fail fast** e offre i vantaggi di:
- Ridurre la latenza causata da invocazioni destinate a fallire
- Evitare richieste inutili verso un servizio non disponibile
- Limitare la propagazione dei guasti ad altri microservizi

---

**Coping with Failed Remote Calls**

Riprendendo quanto studiato con le RPC, quando una richiesta non riceve risposta non è possibile sapere con certezza se *la richiesta sia stata persa* oppure *sia stata eseguita, ma la risposta sia andata persa*.

Per gestire queste situazioni abbiamo visto come si utilizzino:
- **timeout**
- **retry** con un numero limitato di tentativi
- **exponential backoff** per cui si aumenta progressivamente l'intervallo tra tentativi
- **jitter** che introduce un componente casuale negli intervalli, evitando che molti client effettuino simultaneamente nuovi tentativi.

Con semantica *at-least-once* una stessa richiesta può esser ricevuta ed eseguita più volte --> è necessario che il consumer sia in grado di gestire eventuali duplicati, a questo scopo il prossimo pattern.

### Messaging Pattern: Idempotent Receiver
Si vuole che il consumer sia in grado di gestire la ricezione di messaggi duplicati (dato che una stessa richiesta, se eseguita più volte, può portare a effetti indesiderati).

Il pattern **idempotent consumer** consiste nel rendere il consumer idempotente tramite memorizzazione degli identificativi dei messaggi già elaborati.  
Quando il consumer riceve un msg, verifica se il suo identificativo è già presente tra quelli memorizzati:
- se sì --> il msg è un duplicato e viene ignorato
- se no --> il msg viene elaborato e il suo identificativo memorizzato

Si tratta quindi esattamente del pattern visto in Kafka e RPC.

### Data Patterns: Database per Service
Ci si chiede che architettura usare per la gestione dei database in un'applicazione a microservizi. L'uso di un DB condiviso che sia direttamente accessibile da tutti può infatti introdurre forte accoppiamento tra i microservizi.

Il pattern **Database per Service** prevede che ciascun microservizio mantenga privati i propri dati persistenti, rendendoli accessibili agli altri servizi solo tramite la propria API.  
Le transazioni locali di ciascun servizio coinvolgono solo i dati di cui quel servizio è responsabile.

<img src="imgs/4_13.png" alt="Database per Service" width="400"/>

I **vantaggi** sono che **favorisce il disaccoppiamento tra microservizi**, e che **ogni microservizio può scegliere il DB più adatto alle proprie esigenze** (es. relazionale, NoSQL, key-value store...).

Gli **svantaggi** sono che **le tx coinvolgono dati appartenenti a microservizi diversi --> servono opportuni meccanismi di coordinamento** e che **la presenza di più DB aumenta la complessità di deployment e gestione dell'applicazione**.

---

Il pattern Database per Service chiaramente non richiede per forza un DB server fisicamente dedicato a ogni microservizio. Può essere implementato a diversi livelli di granularità:
- **Private tables per service** dove i servizi usano lo stesso DB, ma ognuno ha proprie tabelle private
- **Schema per service** dove ogni servizio dispone di un proprio schema all'interno dello stesso sistema di DB
- **Database server per service** dove ogni servizio ha un proprio DB server