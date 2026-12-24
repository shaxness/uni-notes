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
Ci si chiede come permettere ai client di un'applicazione a microservizi di accedere ai singoli servizi che la compongono.

Si introduce un **API Gateway**, i.e. un singolo punto di accesso (*single entry point*) per tutti i client dell'applicazione.  
L'API Gateway riceve le richieste dei client e le instrada ai microservizi appropriati.

<img src="imgs/4_18.png" alt="API Gateway" width="400"/>

Le principali responsabilità dell'API Gateway sono:
- **Routing** delle richieste ai microservizi appropriati
- **API Composition**: invocazione di molteplici microservizi e aggregazione delle relative risposte
- **Protocol Translation**: traduzione tra protocolli diversi, ad es. da REST/HTTP a gRPC o viceversa
- **Cross-cutting concerns**: gestisce funzionalità comuni a diversi microservizi come autenticazione, autorizzazione, caching, Rate Limiting... 

Con questo pattern le funzionalità comuni possono essere gestite dall'API Gateway invece che essere implementate separatamente da ogni microservizio.

Il **Rate Limiting** rappresenta il limitare il tasso delle richieste che possono essere effettuate in un certo periodo di tempo.  
Un meccanismo possibile è il **Token Bucket**: per ogni client si genera un token a una certa frequenza, e per effettuare una richiesta bisogna disporre di un token. Se non ci sono token disponibili --> la richiesta può esser ritardata oppure rifiutata in base all'implementazione.  

es. generando un token al secondo si può imporre un tasso medio di una richiesta al secondo, consentendo eventualmente brevi picchi grazie ai token accumulati (un progetto di anni scorsi consisteva nell'implementazione distribuita di questo meccanismo in modo da evitare che l'API Gateway diventasse un collo di bottiglia).

**Vantaggi**: **simpler clients** (interagiscono con un'unica entità), **si riduce il numero di interazioni tra client e applicazione**, **internal changes are hidden from clients**.

Gli **svantaggi** sono invece il fatto che ci sia un **extra hop** (l'API Gateway è un intermediario), possibile **bottleneck** e **SPOF** (il suo fallimento può compromettere l'accessibilità all'applicazione).

---

Per mitigare gli svantaggi dell'API Gateway è possibile **replicarlo** e introdurre un LB che distribuisca le richieste tra le diverse istanze --> si mantiene un unico punto di accesso a livello **logico**.  

Se il Gateway mantiene info relative alla sessione dell'utente, una soluzione è usare le **sticky sessions**, instradando le richieste dello stesso client alla stessa replica.

Esempi di tecnologie per implementare un API Gateway sono Kong, NGINX, Traefik, AWS API Gateway.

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

### Saga Pattern
Nelle architetture a microservizi che adottano il pattern **Database per Service** ogni microservizio gestisce privatamente i propri dati. Tuttavia, una singola operazione dell'applicazione può coinvolgere più microservizi e richiedere l'aggiornamento di DB diversi.

Es. Applicazione di e-commerce fatta di tre microservizi: *Order Service*, *Payment Service* e *Stock Service* --> l'acquisto di un prodotto richiede l'aggiornamento dei DB di tutti e tre i servizi.

Il problema è quindi **garantire la consistenza dei dati tra i diversi servizi**, evitando che alcune operazioni vengano completate mentre altre falliscono lasciando il sistema in stato inconsistente (es. non vogliamo che un utente venga addebitato che per un prodotto non presente in magazzino).

#### Two-Phase Commit (2PC)
Una soluzione tradizionale per gestire le transazioni distribuite è il protocollo **Two-Phase Commit (2PC)**: l'obiettivo è far sì che tutti i nodi coinvolti effettuino commit della transazione o ne effettuino il rollback.

Questo protocollo segue un approccio decentralizzato dove un coordinatore gestisce i partecipanti seguendo due fasi:
1. **Voting Phase**: il coordinatore chiede se i partecipanti sono in grado di effettuare il commit della tx, e racoglie le loro risposte
2. **Decision Phase**: se tutti i partecipanti votano a favore del commit --> il coordinatore comunica la decisione di commit altrimenti abort.

Il protocollo ha due problematiche principali:
- **Blocking protocol**: in certe situazioni di fallimento, alcuni partecipanti potrebbero rimanere bloccati in attesa di conoscere la decisione finale del coordinatore
- **Communication overhead**: serve un numeroso scambio di msg per ogni tx distribuita

Il Saga Pattern propone un approccio alternativo che evita il ricorso al Two-Phase Commit.

#### Saga Pattern
Una **Saga** è una sequenza di tx locali, ciascuna eseguita da un microservizio sul proprio DB privato.  

Ogni tx locale *aggiorna il DB del microservizio* e *pubblica un msg/evento che permette di innescare la tx successiva nella saga*.  
Se tutte le tx locali vengono compeltate con successo --> anche la Saga termina con successo.

Se invece una singola tx locale fallisce --> vengono eseguite delle **compensating transactions**, i.e. transazioni compensative che annullano gli effetti delle tx locali già completate nella Saga.  
Si ottiene così un meccanismo di **rollback a livello applicativo**.

<img src="imgs/4_14.png" alt="Saga Pattern" width="400"/>

Importante osservare che le tx compensative sono delle nuove transazioni --> non annullano direttamente un commit già effettuato dal DB, ma eseguono operazioni che ne compensano gli effetti.

La Saga quindi mira a ottenere il principio di *atomicity* (o tutto o niente) dal punto di vista dell'applicazione, ma non garantisce tutte le ACID a livello globale (in particolare, possono esserci stati intermedi visibili tra una tx e l'altra...)

---

Esistono due modalità di coordinamento di una Saga.

**Choreography**: l'approccio decentralizzato dove ogni microservizio pubblica eventi che innesscano l'esecuzione di tx locali negli altri microservizi --> non esiste unità centrale responsabile del coordinamento.

<img src="imgs/4_15.png" alt="Saga Choreography" width="400"/>

**Orchestration**: approccio centralizzato dove viene introdotto un **Saga Orchestrator** che è responsabile di coordinare l'esecuzione delle tx locali nei diversi microservizi.

L'orchestratore comunica a ciascun microservizio quale operazione eseguire, riceve l'esito e stabilisce come proseguire (eventualmente avviano le tx compensative in caso di fallimento).

<img src="imgs/4_16.png" alt="Saga Orchestration" width="400"/>

Si approfondisce per motivi di tempo solo l'Orchestration-based Saga.

#### Event Sourcing Pattern
Nell'implementazione della Saga basata sull'orchestrazioen si usa anche il pattern **Event Sourcing**.  

Sappiamo infatti che ogni microservizio che partecipa alla Saga deve aggiornare il proprio DB privato e pubblicare un evento che comunichi all'orchestratore l'operazione eseguita.  
Tutte queste attività devono essere gestite in modo da evitare inconsistenze in presenza di fallimenti.

Supponiamo ad esempio che il microservizio aggiorni correttamente il proprio DB, ma subisca un guasto prima di comunicare l'avvenuto aggiornamento all'orchestratore --> l'orchestratore potrebbe non essere a conoscenza dell'operazione effettuata...

La soluzione al problema è l'Event Sourcing: consiste nel rendere persistente una sequenza di **domain events** (i.e. eventi che rappresentano i cambiamenti di stato dei dati). Tutti questi eventi sono memorizzati in un **Event Store**, un DB **append-only**.

Quindi i nuovi eventi sono aggiunti in coda, quelli vecchi non possono esser modificati/cancellati e **lo stato del servizio può essere ricostruito tramite il replay degli eventi**.  
Questo approccio è del tutto simile al **Write-Ahead Logging** visto nella prima parte del corso.

#### Esempio di Orchestration-based Saga con pattern Event Sourcing
Qui si usa il pacco di slide *Microservice_SAGAexapmple*.  

L'architettura è composta da:
- *Order Service*
- *Payment Service*
- *Stock Service*
- *Saga Orchestrator*
- *Saga Orchestrator Log*: mantiene traccia delle operazioni coordinate dall'orchestratore
- *Event Store*: memorizza gli eventi relativi ai cambiamenti di stato dei singoli microservizi

<img src="imgs/4_17.png" alt="Saga Orchestration with Event Sourcing" width="400"/>

Vediamo l'esecuzione della Saga. Supponiamo che un utente, Alice, voglia acquistare due magliette.

**Fase 1 --- Order Service**
1. L'Order Service riceve la richiesta di acquisto, contatta quindi l'orchestratore
2. L'orchestratore avvia una nuova Saga, registrandone l'indirizzo nel proprio log
3. L'orchestratore comunica all'Order Service di registrare l'ordine
4. L'Order Service memorizza l'evento "creazione dell'ordine" nell'Event Store e aggiorna il proprio DB privato
5. L'Order Service comunica il successo dell'operazione all'orchestratore

**Fase 2 --- Payment Service**
1. L'orchestratore registra il completamento della prima operazione e avvia quella di pagamento
2. Il Payment Service riceve la richiesta di pagamento --> registra l'evento nell'Event Store, esegue il pagamento e aggiorna il proprio DB privato
3. Il Payment Service comunica il successo dell'operazione all'orchestratore

**Fase 3 --- Stock Service**  
L'orchestratore richide allo Stock Service di decrementare le scorte di magliette disponibili di 2 unità. Tuttavia il servizio rileva che non ci sono abbastanza scorte disponibili --> lo Stock Service comunica allora all'orchestratore il fallimento della tx locale.

Si passa allora alla **Compensazione delle tx**: l'orchestratore deve annullare gli effetti delle tx predentemente eseguite. Nello specifico:
- comunica all'Order Service di annullare l'ordine
- comunica al Payment Service di annullare il pagamento, riaccreditando l'importo ad Alice

I microservizi usano le info memorizzate nell'event store per identificare le operazioni da compensare --> il log dell'orchestratore assume una forma del tipo:
```text
Start Saga Order 1

Start Order 1
End Order 1

Start Payment 1
End Payment 1

Start Stock 1
Abort Stock 1

Compensate Order 1
Compensate Payment 1

End Saga Order 1
```
La Saga quindi termina avendo compensato gli effetti di tutte le tx locali precedentemente completate.

### CQRS Pattern
**CQRS** sta per **Command Query Responsibility Segregation**.  
Nelle architetture a microservizi può essere necessario 
- eseguire query che coinvolgono dati appartenenti a più microservizi
- gestire separatamente le operazioni di lettura e scrittura dei dati, di modo da consentirne una scalabilità indipendente.

La soluzione è il pattern CQRS, che separa:
- **Commands**: operazioni di scrittura che modificano lo stato dei dati
- **Queries** che invece sono operazioni di lettura che non modificano lo stato dei dati

La soluzione è introdurre un **View Database**, i.e. una replica di sola lettura progettata per ottimizzare le query.  
Il View DB viene aggiornato sottoscrivendo i **domain events** pubblicati dai microservizi proprietari dei dati.

<img src="imgs/4_18.png" alt="CQRS Pattern" width="400"/>

Il vantaggio principale è la possibilità di far scalare in modo indipendente le operazioni di lettura e quelle di scrittura, aumentando il throughput dell'applicazione.

### Microservices Observability 
L'**Observability** è la capacità di comprendere lo stato interno di un sistema a partire dalle informazioni di telemetria che questo produce.  
Le principali info utilizzate sono **Logs** (registrazione di eventi), **Metrics** (misurazioni quantitative tipo latenza, CPU, memoria, traffico di rete...) e **Traces** (info relative al percorso di esecuzione di una richiesta attraverso il sistema).

Si richiama in questo senso cAdvisor, già incontrato parlando della virtualizzazione, che consente di raccogliere info sull'uso delle risorse dei container.

**Monitoring vs Observability**: sono due concetti strettamente connessi ma non coincidenti:

<img src="imgs/4_19.png" alt="Monitoring vs Observability" width="400"/>

L'osservabilità richiede il monitoraggio, ma non si limita a questo.  
Nelle applicazioni a microservizi l'osservabilità è particolarmente complessa in quanto una singola richiesta può attraversare più sistemi distribuiti, rendendo difficile correlare le informazioni di telemetria raccolte dai diversi microservizi.

Gli obiettivi dell'osservabilità sono
- **Debug dell'applicazione**
- Analizzare la performance e la latenza, tra cui le **tail latency** (i.e. le latenze più elevate che possono compromettere l'esperienza dell'utente)
- **Analizzare le dipendenze tra microservizi**
- **Trovare la causa originaria delle anomalie**

Si sottolinea l'importanza di non limitare l'analisi delle prestazioni al valor medio dei tempi di risposta: in molti sistemi distribuiti infatti *una piccola percentuale delle richieste può presentare tempi di risposta molto più elevati rispetto alla maggioranza delle richieste*.  
Questo fenomeno è noto come **Tail latency** dato che riguarda i valori che si trovano nella coda della distribuzione delle latenze.

<img src="imgs/4_20.png" alt="Tail Latency" width="400"/>

Per queste ragioni si usano i **percentili**: **P95** indica il valore entro il quale viene servito il 95% delle richieste, **P99** indica il valore entro il quale viene servito il 99% delle richieste e così via.  
Nell'esempio P95 con latenza 71ms indica che il 95% delle richieste viene servito con latenza inferiore a 71ms, P99 a 120ms indica che il 99% delle richieste viene servito con latenza inferiore a 120ms.  
Il restante 1% potrebbe avere tempi di risposta **anche molto superiori** a 120ms.

Si evidenzia in questo senso come un **SLA** espresso in termini di percentili fornisca info più utili rispetto rispetto a una misura basata solo sul valore medio della latenza.  
Per ridurre il Tail Latency molte tecniche, ad es. l'invio della stessa richiesta a più repliche come visto in gRPC con hedging.

---

Un'applicazione a microservizi può esser rappresentata come un grafo diretto dove i nodi sono i microservizi e gli archi sono le relazioni di comunicazione tra questi.  
In alcuni casi la struttura ha una forma di **DAG** se le comunicazioni sono unidirezionali.

<img src="imgs/4_21.png" alt="Microservices DAG" width="400"/>

Supponiamo di rilevare un sovraccarico di E --> la causa potrebbe risiedere direttamente in E; dipendere da un altro microservizio che gli manda troppe richieste o derivare da uno scaling non opportunamente coordinato tra i vari servizi.

Attraverso la **Root Cause Analysis** si cerca di individuare la vera origine del problema, usando il grafo delle dipendenze assieme a log, metriche e tracce.

#### Observability Patterns: Log Aggregation
**Problema** (ricorda di mettere **Problema** all'inizio di tutti i pattern): ogni istanza di un microservizio produce i propri log --> in un'applicazione distribuita, questi log sono quindi distribuiti tra tanti microservizi, container e nodi fisici --> diventa difficile avere una visione completa del comportamento dell'applicazione.

La soluzione è usare un **Centralized Logging Service** che raccoglie e aggrega i log provenienti dalle varie istanze dei microservizi.

<img src="imgs/4_22.png" alt="Log Aggregation" width="400"/>

In questo modo il team DevOps può cercare info nei log aggregati, analizzare il comportamento dell'applicazione e configurare alert in presenza di specifici messaggi di log.

Tra gli svantaggi il fatto che se il servizio è fisicamente centralizzato può rappresentare un **collo di bottiglia** e un **SPOF**, inoltre **substantial infrastructure** (la gestione di grandi quantità di log richiede infrastruttura significativa).

Esempi AWS CloudWatch, Elastic Stack, Grafana Loki, Splunk.

#### Observability Patterns: Distributed Tracing
**Problema**: l'aggregazione dei log non è sufficiente per ricostruire facilmente l'intero percorso di una richiesta che attraversa tanti servizi --> **difficile fare troubleshooting**

L'obiettivo del **Distributed Tracing** è ricostruire la traccia *end-to-end* dell'esecuzione di una richiesta, dalla ricezione fino alla restituzione della risposta al client.

Per risolvere il problema i microservizi vengono opportunamente **strumentati** (**instrumented**) introducendo un codice che permette di:
1. Assegnare un **Trace ID** univoco per ogni richiesta dell'utente
2. Propagare il **Trace Context** (quindi trace ID e ID dello span (i.e. operazione) che ha generato la richiesta)
3. Includere il Trace ID nei messaggi di log e registrare le informazioni delle singole operazioni (i.e. gli span) in un database distribuito

Il principale svantaggio è la grande quantità di dati generati dalle tracce, che richiede un backend dedicato alla loro memorizzazione e interrogazione.

#### Dapper
**Dapper** è un sistema di Distributed Tracing sviluppato da Google, che ha ispirato molti strumenti successivi. Si basa sui concetti fondamentali di **Span** e **Trace**. 

Uno **Span** è *una singola unità di lavoro*, ad es. una richiesta HTTP, l'invocazione di un microservizio o una chiamata a un DB. Contiene info come nome dell'operazione, istante di inizio e durata dell'operazione.

Una **Trace** è un insieme di span collegati da relazioni padre-figlio che descrivono come una richiesta si propaga attraverso i vari componenti dell'applicazione. 

Ogni Span possiede uno **Span ID**, un **Parent ID** (identificativo dello span padre, se esiste) e un **Trace ID** che identifica la traccia complessiva a cui appartiene lo span.

---

Poiché memorizzare tutte le tracce prodotte da un sistema distribuito di grandi dimensioni sarebbe molto oneroso, Dapper usa un meccanismo di **sampling** delle tracce.  
In particolare si usa un **adaptive sampling rate**, per cui si modifica dinamicamente il tasso di campionamento in base al volume del traffico e comportamento del sistema (es. aumentare il tasso di campionamento in caso di errori o latenze elevate, ridurlo in condizioni operative normali).

Gli obiettivi nell'uso di campionamento dinamico sono ridurre l'uso dello Storage, del traffico di rete e in generale dell'overhead introdotto dalla strumentazione del codice.

La raccolta e memorizzazione delle tracce avviene trammite un'infrastruttura distribuita per cui:
1. ogni servizio registra le info relative agli span nei propri file di log locali
2. i **Dapper Daemons** prelevano queste info con meccanismi di pull, per poi inviarle a un'infrastruttura di raccolta
3. Le tracce vengono infine memorizzate in **Bigtable**, un database distribuito di Google (a ogni riga corrisponde un Trace ID)

---

Tra i principali strumenti open-source per il Distributed Tracing troviamo **Jaeger**, **Zipkin** e **OpenTelemetry** (framework standardizzato a livello industriale).  
OpenTelemetry in particolare fornisce supporto per molti linguaggi di programmazione, integrazione con altri framework e librerie e possibilità di esportare le tracce verso backend diversi come Jaeger e Zipkin.

Per garantire interoperabilità tra tecnologie diverse, il W3C ha introdotto lo standard **W3C Trace Context**, che definisce un formato standardizzato per la propagazione delle info di tracing.

### Esempio di applicazione a microservizi: Online Boutique
Online Boutique è un'applicazione di riferimento proposta da Google, che implementa un negozio online dove gli utenti possono acquistare prodotti, aggiungerli al carrello e fare acquisti.

L'applicazione è fatta di 10 microservizi, e un generatore di carico (*Load Generator*), e i microservizi sono sviluppati usando diversi linguaggi di programmazione ma comunicando con gRPC e Protocol Buffers --> **polyglot microservices**.

Altro approccio possibile sempre per microservizi poliglotti è usare REST + JSON, che ha il vantaggio di essere più semplice e human readable. 

Analizzando l'architettura di Online Boutique si evidenzia la presenza di due pattern principali:
- **API Gateway** al frontend, che rappresenta il punto di accesso all'applicazione
- **Orchestration**, tramite il Checkout Service, che coordina le operazioni necessarie al completamento di un acquisto

Tra le tecnologie usate si ha *Kubernetes* per la container orchestration, gRPC per la comunicazione, Istio / Cloud Service Mesh per la gestione traffico, sicurezza e osservabilità, Google Cloud Observability per il monitoring, logging e tracing, *Locust* per il load testing (i.e. generazione di richieste per valutare il comportamento dell'applicazione sotto carico) e *Skaffold*, che facilita lo sviluppo e il deployment.

<img src="imgs/4_23.png" alt="Online Boutique Architecture" width="400"/>

# Microservice evolution
Si illustrano ora quattro generazioni di architetture a microservizi. Queste generazioni **coesistono**: non si tratta di tecnologie che necessariamente sostituiscono le precedenti.

## First Gen: Containers and Orchestration
La prima generaziione si basa sull'uso di **Container-based Virtualization** (es. Docker), **Service Discovery** (es. etcd e ZooKeeper), **Monitoraggio e analisi delle risorse** (es. Prometheus, Graphite, InfluxDB) e **Container Orchestration** (es. Kubernetes, Docker Swarm)

La limitazione principale di questa generazione è che **l'application-level Fault Tolerance deve essere implementata direttamente nel codice dei microservizi** --> lo sviluppatore non deve occuparsi solo della logica di business, ma anche implementare i meccanismi necessari a gestire i fallimenti.

## Second Gen: Service Discovery and Fault Tolerance
Qui si introducono strumenti di Service Discovery e librerie di comunicazione **fault-tolerant** --> l'obiettivo è rendere la comunicazione tra microservizi più affidabile, ma comunque efficiente.

Si introducono librerie che implementano direttamente i diversi **resiliency patterns** come *Circuit Breaker*, Fallback, Retry e Timeout.  
Esempi sono Finagle, Resilience4j e Consul per il discovery.

La principale limitazione è che **lo sviluppatore deve comunque interagire esplicitamente con le librerie di fault tolerance nel codice applicativo**, ma almeno non deve implementare autonomamente questi meccanismi.

## Third Gen: Service Mesh e Sidecar Proxies
La terza generazione ha l'obiettivo di **disaccoppiare dal codice applicativo le funzionalità legate alla comunicazione tra microservizi**: a questo scopo si introducono i **Sidecar Proxies** e i **Service Mesh**.

Un **Sidecar Proxy** è un componente ausiliario associato a un microservizio che si occupa specificatamente di gestirne gli aspetti di comunicazione.

<img src="imgs/4_24.png" alt="Sidecar Proxy" width="400"/>

I vantaggi sono la **separazione logica di comunicazione dal codice applicativo**, il miglioramento della **riusabilità del software** e la disponibilità di **un'interfaccia di comunicazione omogenea**.

### Service Mesh
Una **Service Mesh** è un livello infrastrutturale per le applicazioni a microservizi che facilita e gestisce la comunicazione tra questi --> le funzionalità offerte dalla Service Mesh **non devono essere necessariamente incorporate nel codice dei microservizi**.

Tra le principali funzionalità offerte da una Service Mesh troviamo:
- **Traffic Management** (Service Discovery, LB, Routing..)
- **Sicurezza** (autenticazione, encryption, autorizzazione tra servizi)
- **Resilienza** (Circuit Breaker, Retry, Timeout, Fallback)
- **Observability** (monitoraggio, Logging, Tracing delle interazioni tra microservizi)

Esempi di Service Mesh sono *Istio*, *Linkerd* e *Consul*.

---

In generale l'architettura di una Service Mesh è fatta di due livelli. 

**Data Plane**: è decentralizzato e, nell'approccio tradizionale, costituito dall'insieme di Sidecar Proxies associati ai microservizi.  
Ogni proxy gestisce il traffico in ingresso (*inbound traffic*) e quello in uscita (*outbound traffic*) del microservizio a cui è associato.

**Control Plane**: si occupa della gestione centralizzata della configurazione dei diversi proxy --> stabilisce le politiche di comunicazione che devono essere applicate dal Data Plane.

<img src="imgs/4_25.png" alt="Service Mesh Architecture" width="400"/>

Quindi il Control Plane definisce le politiche, mentre il Data Plane le applica durante le effettive comunicazioni tra microservizi.

La **differenza rispetto all'API Gateway** è che mentre quest'ultimo gestisce principalmente la comunicazione tra i client esterni e l'applicazione, la Service Mesh si occupa principalmente della comunicazione interna tra microservizi.

#### Sidecarless Service Mesh e Proxyless

Nell'implementazione tradizionale è associato **un Sidecar Proxy per ogni microservizio** --> se un microservizio è replicato tre volte, ci saranno tre Sidecar Proxy associati a ciascuna replica che gestisce i relativi traffici in ingresso e in uscita.

I principali svantaggi che ciò comporta sono **resource overhead** (ogni proxy comporta consumo aggiuntivo di CPU e memoria) e **latenza** per via della presenza di intermediari.

es. 5 microservizi, ciascuno con una sola replica, richiedono complessivamente 10 container per i microservizi e i relativi Sidecar Proxy!

Un approccio più recente in questo senso, usato ad es. da *Istio Ambient*, è detto **Sidecarless**: si introduce un proxy condiviso a livello di nodo fisico anziché per ciascuna istanza del microservizio.

In particolare, si usa un proxy di livello 4 (livello di trasporto), eventualmente affiancato da uno di livello 7 dove necessario.  
Il **vantaggio** è semplificazione del depoyment e riduzione delle risorse necessarie, lo **svantaggio** è che il proxy, essendo condiviso, può diventare *collo di bottiglia* per i microservizi eseguiti sullo stesso nodo.

<img src="imgs/4_26.png" alt="Sidecarless Service Mesh" width="400"/>

Un altro approccio è il **Proxyless**, dove la logica del proxy è incorporata direttamente nella libreria usata dalla applicazione (es. gRPC).  

In questo modo il Control Plane mantiene controllo sulla configurazione, interagendo però con la libreria applicativa piuttosto che il proxy in sé.

<img src="imgs/4_27.png" alt="Proxyless Service Mesh" width="400"/>

## Fourth Gen: Serverless Computing
La quarta generazione di architetture a microservizi è rappresentata dal **Serverless Computing**: si tratta di un paradigma del Cloud Computing orientato a sviluppare, fare deployment e eseguire applicazioni **senza occuparsi di gestire i server né le risorse infrastrutturali** affinché lo sviluppatore si concentri sulla **business logic**.

Gli aspetti chiave del serverless computing che lo differenziano da un classico IaaS o PaaS è che in particolare vengono delegati:
- *Provisioning delle risorse*
- *Elastic Scalability*
- *Fault Tolerance a livello infrastrutturale*
- *Gestione degli ambienti di esecuzione*

Si potrebbe dire che il serverless computing è un gradino di astrazione più in alto rispetto al PaaS.  
Chiaramente quindi serverless non significa senza server, le applicazioni vengono sempre eseguite su server, è solo che la loro gestione è **trasparente allo sviluppatore**.

Un altro modo per capire il serverless computing è con l'analogia del trasloco:
- Self-hosting --> ci occupiamo autonomamente di tutte le attività del trasloco
- IaaS/PaaS --> deleghiamo alcune delle attività a un'impresa esterna, mantenendo comunque alcune responsabilità
- Serverless --> *si delegano praticamente tutti gli aspetti operativi*

Un altro aspetto fondamentale del paradigma Serverless è il modello di tariffazione pay-per-use, ma **a grana fine**: l'utente paga in proporzione alle risorse effettivamente consumate dall'applicazione.  

Mentre nei modelli IaaS ad es. c'è più un pay-per-time dove si paga per ogni ora di utilizzo, qui la grana è molto più fine (es. si paga per GB/s)

### FaaS e BaaS
Nel Serverless Computing si distinguono due modelli di servizio principali, spesso usati insieme.

Il **FaaS Function as a Service** è il modello più rappresentativo di questo paradigma: l'unità computazionale è rappresentata da una **funzione**, la cui esecuzione viene attivata in risposta a un evento (*trigger*), come una richiesta HTTP.

Le funzioni sono unità modulari di codice, generalmente più piccole dei microservizi e possono esser composte tra loro per realizzare applicazioni più complesse. *Lo sviluppatore fornisce il codice della funzione, mentre la piattaforma gestisce il relativo ambiente di esecuzione.*

Il **BaaS Backend as a Service** consiste invece nel fornire agli sviluppatori servizi di backend accessibili tramite API e gestite con logica serverless.  

Esempi di servizi BaaS sono autenticazione, data storage e database, notifiche push, messaging tra microservizi...  

Esempi concreti di BaaS sono *AWS DynamoDB* (in modalità *on-demand*), *Google Cloud Firestore e *Google Cloud Pub/Sub*, *AWS Amplify* per il deployment...

---

Concentriamoci su **FaaS**. Per capirne il funzionamento, consideriamo come viene gestita l'invocazione di una funzione.

Se arriva una richiesta di invocazione e l'ambiente di esecuzioen non è già stato inizializzato, allora la piattaforma deve tra le altre cose
1. allocare le risorse necessarie
2. inizializzare l'ambiente di esecuzione (tipicamente un container o un microVM)
3. caricare il runtime e codice della funzione
4. eseguirla

Il ritardo dovuto all'inizializzazione dell'ambiente di esecuzione è noto come **cold start** (se ad es. container allora serve l'immagine, che può essere pullata da un registry remoto o creata da un Dockerfile... aumenta la latenza di risposta!)

Quando una funzione termina la propria esecuzione la piattaforma tipicamente non dealloca subito il relativo ambiente per il **principio di località temporale** --> l'ambiente è mantenuto per un certo tempo, detto **Grace Period** --> se una nuova richiesta arriva in quel tempo si verifica un **Warm Start**.

<img src="imgs/4_28.png" alt="Cold Start vs Warm Start" width="400"/>

Esiste quindi un trade-off nel determinare la durata del grace period: intervallo troppo breve aumenta la probabilità di cold start, intervallo troppo lungo aumenta potenziale spreco di risorse e quindi costi.

Quando arrivano più richieste concorrenti, la piattaforma può istanziare più ambienti di esecuzione per la stessa funzione --> si realizza uno **scaling orizzontale automatico** tramite replicazione delle istanze della funzione (vedremo come questo può potenzialmente rappresentare un problema di sicurezza con il Denial of Wallet).

### Serverless Features
Principali caratteristiche del serverless computing:
- **Risorse computazionali effimere** dato che esistono solo nella durata dell'invocazione della funzione ed eventuale grace period --> lo svantaggio è il Cold Start
- **Automated Elasticity** per cui le risorse possono scalare da zero istanze (se non ci sono richieste) al numero necessario per gestire il carico per poi eventualmente di nuovo tornare a zero --> si parla infatti di **Scale to Zero**.  
  Lo sviluppatore non si occupa minimamente di implementare i meccanismi di autoscaling
- **True Pay-per-Use** grazie a un modello di tariffazione a grana fine.  
  In AWS Lambda in particolare il costo dipende principalmente da numero e durata di invocazioni, quantità di memoria allocata alla funzione --> combinando la quantità di memoria con la durata si ottiene una misura in **GB/secondo** (es. una funzione per la quale si allocano 2 GB e che è eseguita per 3 sec consuma 6 GB/s).  
  In questo senso inoltre si osserva esplicitamente come nelle tariffe ARM risulti più conveniente rispetto a x86 grazie alla sua maggiore efficienza energetica.
- **Event-driven execution**: tra gli eventi che possono triggerare una funzione in particolare richiesta HTTP, arrivo di un msg in coda, caricamento di un file in un servizio di storage, aggiornamento di un DB...
- **NoOps (No Operations)**: il paradigma serverless semplifica il deployment, delegando alla piattaforma gli aspetti operativi come scaling, provisioning e manutenzione affinché lo sviluppatore si concentri sulla business logic.
- **Può essere usato in molti contesti applicativi** come enterprise automation, real-time data analytics, ML inference... 

Su quest'ultimo punto, la scelta del serverless dipende in particolare **dalle caratteristiche del carico applicativo e relativa convenienza economica**.

Per carici sporadici e variabili può convenire grazie al pay-per-use a grana fine, mentre per carichi elevati e costanti potrebbe piuttosto convenire un IaaS o PaaS, dove si paga per il tempo di utilizzo delle risorse, ma a costi inferiori rispetto al serverless.

<img src="imgs/4_29.png" alt="Serverless vs IaaS/PaaS" width="400"/>

### Serverless: Cloud Services
I principali Cloud Provider offrono il Serverless Computing come servizio completamente gestito (*fully managed service*).  
Esempi sono **AWS Lambda**, Microsoft Azure Functions, Google Cloud Run Functions.

L'utente dispone di un numero limit1ato di parametri di configurazione (detti *knobs*) con cui controllare le prestazioni (ad es. in AWS Lambda, può specificare la quantità di memooria allocata alla funzione, mentre la CPU no perché è proporzionale alla memoria).

L'autoscaling è gestito automaticamente, anche se è possibile configurare alcuni limiti legati alla concorrenza.

I Cloud Provider offrono anche servizi di supporto alle applicazioni serverless come *Event Notifications*, *Storage*, *Message Queues* e *Databases*.

---

Il paradigma serverless può anche essere usato nell'ambito Edge Computing, eseguendo le funzioni **in prossimità delle sorgenti dei dati o degli utenti**.

Ciò è particolarmente interessante ad es. per il processamento dei dati provenienti da sensori IoT (es. AWS Lambda@Edge, Akamai EdgeWorkers, Cloudflare Workers...)

---

Esempi di applicazioni serverless

Il primo è un'applicazione Web su AWS che implementa una To-do List. Ogni funzionalità applicativa (tipo aggiungere, modificare, visualizzare o cancellare un elemento dalla lista) è implementata con una funzione lambda.

I servizi AWS usati sono ovviamente *AWS Lambda* per l'esecuzione della business logic, un *API Gateway* come punto accesso alle funzioni, *DynamoDB* per memorizzare i dati, *Cognito* per autenticare gli utenti, *Amplify* per l'hosting del contenuto statico e *Route 53* per il DNS.

<img src="imgs/4_30.png" alt="Serverless To-do List" width="400"/>

Un altro esempio visto brevemente è con Google Cloud Run Functions dove lo sviluppatore definisce il codice della funzione, mentre Google si occupa del deployment e gestioen operativa.

### Serverless: Open-source Platforms
Il serverless computing non è necessariamente legato ai Cloud Provider pubblici: esistono piattaforme open-source che possono essere eseguite su hardware general-purpose (*commodity hardware*) permettendo di realizzare infrastrutture serverless private.

Esempi di queste piattaforme sono **OpenFaaS**, Fission, Knative, Nuclio.  
La maggior parte di queste piattaforme usa **Kubernetes** come sistema sottostante per orchestrare e gestire i container che eseguono le funzioni serverless, che si occupa oltre della gestione dei singoli container anche di container scheduling e service discovery, gestione elasticità, self-healing...

#### OpenFaaS
Si tratta di un framework serverless distribuito costruito sopra Docker e Kubernetes.

L'architettura di OpenFaaS è *layered* con tre componenti principali:
- **OpenFaaS Gateway** che espone una REST API con cui gestire le funzioni, invocandole o scalandole e raccogliendo altre info di monitoraggio
- **NATS** che è un sistema di messagistica per l'esecuzione asincrona delle funzioni
- **Prometheus** che è un sistema di monitoraggio per raccogliere le metriche necessarie a fare autoscaling dal Gateway

<img src="imgs/4_31.png" alt="OpenFaaS Architecture" width="400"/>

L'esecuzione di una funzione può avvenire in due modalità:
- **Sincrona**: il gateway riceve la richiesta, la inoltra alla funzione usando l'infrastruttura gestita da Kubernetes, la funzione è eseguita e il gateway restituisce la risposta al client
- **Asincrona** per cui il gateway riceve la richiesta e *la inserisce in una coda di NATS* perché venga eseguita successivamente.

#### Serverledge: Serverless across the Edge-Cloud Continuum
Piccola marchetta a Tor Vergata: **Serverledge** è una piattaforma FaaS decentralizzata sviluppata da Russo Russo et al.

**Problema**: le piattaforme serverless open-source tradizionali si basano su alcuni concetti fortemente centralizzati, come il Gateway, che rappresentano potenziale SPOF e collo di bottiglia.  
Questo approccio è quindi poco adatto all'**Edge-Cloud Continuum** dove le risorse sono distribuite e geograficamente lontane tra loro.

Serverledge propone un'architettura decentralizzata dove ogni nodo può ricevere e gestire le richieste di invocazione.  
Quando un nodo non ha risorse sufficienti --> può fare **offloading** e delegare l'esecuzione a un altro nodo.

L'offloading può avvenire a un nodo pari sulla stessa edge zone, a un nodo in un'altra edge zone o a un nodo nel cloud.

<img src="imgs/4_32.png" alt="Serverledge Architecture" width="400"/>

### Stateful Functions
Le funzioni serverless sono tipicamente **stateless**, dato che ciò semplifica la loro gestione in termini di **scalabilità orizzontale** e **fast recovery**.

Alcune applicazioni però, tipo ML o Stream Processing, richiedono il mantenimento di uno stato tra le varie invocazioni.  
Si distinguono due soluzioni possibili:
- **Externalize State**: già visto in precedenza, lo stato è memorizzato in un sistema di storage esterno come Redis o DynamoDB.  
  Le singole funzioni rimangono quindi stateless. Lo **svantaggio** è che il sistema di storage deve garantire accessi efficienti e scalabili allo stato condiviso, altrimenti rischia di diventare collo di bottiglia e compromettere i vantaggi dell'autoscaling.

  <img src="imgs/4_33.png" alt="Externalize State" width="400"/>
- **Embed State into the Serverless Runtime**: lo stato è gestito direttamente dalla piattaforma serverless, che lo colloca in prossimità di computazione.  
  In questo modo la piattaforma si occupa in modo trasparente di persistenza dello stato, replicazione, recovery in caso di fallimenti.

  <img src="imgs/4_34.png" alt="Embed State into the Serverless Runtime" width="400"/>

  Questa soluzine rende la piattaforma serverless più complessa, ma rende la gestione dello stato trasparente allo sviluppatore.  
  Esempi sono Azure Durable Functions e Cloudflare Durable Objects.

### Function Composition
Come detto, il principio di progettazione delle applicazioni serverless consiste nello sviluppare funzioni piccole, *single-purpose* e preferibilmente stateless.

Ciò semplifica la comprensione, testing, debugging e manutenzione; e aiuta anche di molto lo scaling e l'aggiornamento delle singole funzioni indipendentemente.

Per realizzare funzioni più complesse, queste vengono combinate con un **Workflow** che definisce le relazioni e dipendenze tra le varie funzioni.  
Anche in questo caso, come per i classici microservizi:
- **Orchestration** se un coordinatore centrale gestisce l'esecuzione delle funzioni
- **Choreography** se le funzioni si coordinano tramite eventi

Un Workflow può comprendere diverse moodalità di composizione delle funzioni, come *sequenziale*, *parallela* (*Fork/Join*), *Branch condizionale*...

#### AWS Step Functions
AWS Step Functions è un servizio stateless di AWS che permette di coordinare funzioni Lambda e altri servizi cloud con la definizione di un Workflow modellato come una **macchina a stati finiti**.

Es. processamento di immagini caricate su Amazon S3:
1. il caricamento genera un evento
2. l'evento triggera l'esecuzione del workflow, secondo cui devono essere eseguite in parallelo due funzioni
   - riconoscimento degli oggetti nell'immagine tramite Amazon Rekognition
   - estrazione dei metadati dell'immagine come formato e dimensioni
3. I risultati sono memorizzati in DynamoDB

Quindi con questo servizio lo sviluppatore definisce sia il codice delle singole funzioni Lambda che la logica del Workflow che le compone.

<img src="imgs/4_35.png" alt="AWS Step Functions" width="400"/>

### Serverless Challenges and Limitations
**Performance**: il **cold Start** di cui abbiamo già parlato, ma anche la **performance variability** dato che l'autoscaling può introdurre variabilità nelle prestazioni, specie in presenza di improvvisi picchi di carico.

**Supporto per linguaggi di programmazione** che varia in base al cloud provider, e il fatto che la scelta del linguaggio influenza le prestazioni della funzione, il tempo di cold start, il costo dell'esecuzione etc..

**Sicurezza**: anzitutto la presenza di numerose funzioni potenzialmente accessibili dall'esterno aumenta la superficie di attacco.

Un attacco in particolare è il **Denial of Wallet**: un elevato numero di richieste malevole può generare costi significativi per il proprietario dell'applicazione.

Su quest'ultimo punto: un tradizionale attacco DoS determina l'esaurimento delle risorse del server, ma nel Serverless a causa dell'**elasticità automatica** il ssitema può continuare ad allocare le risorse per gestire le richieste entro i limiti operativi.  
Poiché ogni invocazione genera un costo --> può verificarsi un esaurimento delle risorse finanziare del fornitore dell'applicazione...

**Resources**: nonostante l'elasticità sia gestita in automatico, le risorse disponibili per ogni funzione sono limitate.  

Ad es. per AWS Lambda la memoria allocabile va dai 128 MB ai 10 GB, e il tempo massimo di esecuzione è di 15 minuti. 

Questi limiti possono rendere il Serverless **poco adatto ad applicazioni memory intensive** o caratterizzate da **long-running tasks**.

Inoltre molte piattaforme offrono supporto limitato o assente per le GPU.

**Transazioni**: non esiste supporto nativo per le transazioni che coinvolgono funzioni diverse --> **la gestione della consistenza è resposabilità dello sviluppatore**, che può usare soluzioni come il **Saga Pattern** visto nei microservizi.

**Non sempre conveniente**: come visto il Serverless è **cost-effective** per traffico sporadico/imprevedibile e applicazioni con basso utilizzo di risorse, mentre **non cost-effective** se il traffico è elevato e costante, applicazioni long-running e con elevati requisiti di memoria o CPU.

**Vendor lock-in**, in quanto i servizi serverlesso sono spesso legate alle specifiche tecnologie del cloud provider a cui si fa riferimento (es. API proprietarie, meccanismi di triggering..) --> migrare a un altro provider può essere complesso e costoso.