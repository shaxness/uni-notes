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