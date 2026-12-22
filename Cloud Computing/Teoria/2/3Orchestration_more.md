Le piattaforme di **container orchestration** sono piattaforme software progettate per gestire applicazioni multi-container, i.e. applicazioni con più container che cooperano e comunicano tra loro.  
L'obiettivo è *automatizzare la gestione dei container, specie in sistemi distribuiti di grandi dimensioni*. 

Le principali funzionalità sono configuration, provisioning delle risorse, deployment, monitoring e adattamento dinamico del deployment in fase di esecuzione.  
Le piattaforme più avanzate possono offrire anche autoscaling, load balancing, networking, fault tolerance, self-healing mechanisms...

Distinguiamo tre principali piattaforme di orchestrazione:
- **Kubernetes** che è lo standard de facto per l'orchestrazione dei container su più host, con funzionalità avanzate
- **Docker Swarm** per l'orchestrazione multi-host però integrata nell'ecosistema Docker
- **Docker Compose** per la gestione di applicazioni multi-container, però su singolo host

Le piattaforme di orchestrazione sono disponibili anche sotto forma di servizi cloud completamente gestiti (*fully managed services*).

## Docker Compose
Permette di definire ed eseguire applicazioni Docker costituite da più container. Risulta particolarmente adatto per applicazioni di piccole o medie dimensioni **dato che tutti i container vengono eseguiti sullo stesso host**.

Le caratteristiche fondamentali di Docker Compose sono:
- **Configuration-as-code**: la configurazione dell'applicazione è descritta tramite file testuale in formato YAML
- **Single-host ma multiple containers**: permette di orchestrare più container gestiti da un solo Docker Engine
- **Automatic network setup**: crea automaticamente una rete e vi collega i container che compongono l'applicazione, consentendo loro di comunicare

La principale limitazione di Compose rispetto a Kubernetes è quindi che non è possibile orchestrare container distribuiti su più host --> il numero di container che possono essere istanziati è limitato dalle risorse disponibili sul singolo host.

<img src="imgs/3_1.png" alt="Docker Compose" width="400"/>

### How to use
Per definire un'applicazione multi-container si deve creare un file YAML, denominato convenzionalmente `compose.yaml` o `compose.yml`.    
All'interno dello yaml sono definiti:
- i servizi containerizzati che compongono l'applicazione
- la configurazione di ciascun servizio
- le modalità di interazione tra container
- le eventuali dipendenze tra servizi

Comandi principali: 
- `docker compose up -d` crea e avvia la composizione in bg
- `docker compose stop` ferma i container senza rimuoverli
- `docker compose down` ferma e rimuove i container e la rete creata dalla composizione (lasciando i volumi, che infatti sono persistenti)
- `docker compose ps` mostra i container della composizione e il loro stato

Il file YAML (**compose file**) è definito secondo la *Compose Specification*, un formato aperto implementato da Docker Compose V2.  
I principali elementi del file sono:
- `services` che definisce i servizi dell'applicazione, ed è **l'unico campo obbligatorio**
- `networks` definisce eventuali reti personalizzate per i container
- `volumes` volumi utilizzati
- `configs`
- `secrets` per le informazioni riservate
- `name` specifica il nome della composizione

Un **service** è una r*appresentazione astratta di un componente dell'applicazione*, che può essere scalato, aggiornato o sostituito in modo indipendente dagli altri servizi.  
Un servizio definisce come eseguire uno o più container, detti **repliche**, a partire dalla stessa configurazione --> attenzione a distinguere servizio da container: un servizio può essere realizzato con più container.

<img src="imgs/3_2.png" alt="Docker Compose" width="400"/>

Si possono specificare diversi attributi per ciascun servizio:
- `image` immagine Docker da cui creare il container
- `build` specifica come costruire l'immagine, ad es. partendo da un Dockerfile
- `container_name` assegna un nome fisso al container
- `depends_on` definisce le dipendenze e l'ordine di avvio e arresto dei servizi
- `ports / expose` definisce rispettivamente le porte da esporre all'esterno e quelle da rendere visibili solo ai container della stessa rete
- `environment` variabili d'ambiente da passare al container
- `volumes` volumi da montare nel container
- `network` specifica le reti cui collegare il servizio
- `deploy` definisce le repliche e la configurazione delle risorse
- `restart` definisce la politica di riavvio del container 

Di questi uno degli attributi da ricordare maggiormente è `depends_on`: supponiamo di avere un'applicazione costituita da un servizio web che usa un database:
```yaml
services:
  web:
    build: .
    depends_on:
      - database

  database:
    image: redis:alpine
```
tramite `depends_on` specifichiamo così che il servizio `web` dipende dal servizio `database`, **che dovrà quindi essere avviato prima di `web`**.

### Esempio di Docker Compose con Python e Redis
Analizziamo un'applicazione fatta da due servizi:
- **Web** scritta in python con Flask come framework
- **Redis** come database in-memory di tipo key-value, usato per memorizzare lo stato dell'applicazione

L'applicazione realizza un semplice contatore, che viene incrementato ogni volta che si visita la pagina web.

Per il servizio web si definisce il Dockerfile:
```dockerfile
FROM python:3.12-alpine
WORKDIR /app

ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0

RUN apk add --no-cache gcc musl-dev linux-headers
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

EXPOSE 5000
CMD ["flask", "run", "--debug"]
```
qui la cosa da notare è che `requirements.txt`, che contiene tutte le dipendenze Python (Flask e Redis) necessarie, viene copiato **prima** del codice sorgente affinché Docker possa sfruttare il **layer caching** e non reinstallare le dipendenze ogni volta che cambia il codice.

Una volta definita l'applicazione Python e relativo Dockerfile, si definisce la composizione:
```yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"

  redis:
    image: "redis:alpine"
```
Per il servizio `web` usiamo `build: .` per costruire l'immagine mediante il Dockerfile presente nella directory corrente. La porta 5000 del container web è pubblicata sulla porta 8000 dell'host.  
Per il servizio `redis` usiamo direttamente un'immagine ufficiale presente nel registry. Non è necessario pubblicare la porta 6379 di Redis sull'host in quanto Redis deve essere raggiungibile solo dall'applicazione web tramite la rete interna della composizione.

Docker Compose permette inoltre ai container di comunicare usando i **nomi dei servizi come hostname** --> l'applicazione Python può quindi contattare redis tramite `redis:6379` senza bisogno di conoscere l'indirizzo IP del container Redis.

Si avvia la composizione con `docker compose up -d`, e Docker Compose si occupa automaticamente di scaricare le img necessarie, costruire le immagini definite tramite `build`, creare la rete, creare e avviare i container.

---

Una seconda versione dell'applicazione permette di avere più replioche del servizio web: l'obiettivo è effettuare **scaling orizzontale** del frontend dell'applicazione.  
Il servizio web è **stateless** dato che lo stato dell'applicazione è interamente gestito dal backend Redis --> possiamo istanziare più repliche, tutte in grado di accedere allo stesso stato.

<img src="imgs/3_3.png" alt="Docker Compose" width="400"/>

Il nuovo compose file:
```yaml
services:
  web:
    build: .
    ports:
      - "8000-8003:5000"
    restart: always
    deploy:
      replicas: 3
    environment:
      - FLASK_APP=app.py
    depends_on:
      - redis

  redis:
    image: "redis:latest"
    container_name: redis
    restart: always
    volumes:
      - redis-data:/data

volumes:
  redis-data:
```
Rispetto alla versione precedente vengono introdotte alcune funzionalità come una **restart policy** per cui in questo caso, con `always`, i container sono riavviati automaticamente (anche dopo il riavvio del daemon).  
Altre politiche di avvio possibili sono `on-failure[:max-retries]` che riavvia il container solo in caso di errore, eventualmente limitando il numero di tentativi, e `unless-stopped` che riavvia il container a meno che non sia stato fermato manualmente.

**Replicas** specifica che il servizio web deve inizialmente esser realizzato con 3 repliche. Per consentire l'accesso a tutte le repliche si definisce un intervallo di porte `8000-8003:5000` per cui ogni replica pubblica la propria porta interna 5000 su una porta dell'host diversa tra 8000 e 8003.

Si introduce poi un volume `redis-data` per rendere persistente lo stato di Redis, che altrimenti verrebbe perso alla rimozione del container.

Durante l'esecuzione dell'applicazione si può variare dinamicamente il numero di repliche, senza arrestare la composizione.  
Per lo scale-out `docker compose -f compose_v2.yaml up --scale web=4 -d`, per lo scale-in invece passando da 4 a 2 repliche `docker compose -f compose_v2.yaml up --scale web=2 -d`.  
(il flag `-f` serve per specificare il file compose da usare, se diverso dal default `compose.yaml`)

Attenzione al fatto che in generale **Docker Compose supporta il manual scaling, ma non l'autoscaling...**

---

Nella seconda versione dell'app, la presenza di più repliche del servizio web è visibile all'esterno (dato che ogni replica è accessibile tramite una diversa porta dell'host).

Ciò comporta mancanza di **distribution transparency**: l'utente deve saprere che le repliche sono distribuite per sapere le porte da contattare... inoltre con uno scale-in alcune porte potrebbero non essere più disponibili.

La soluzione è **introdurre un load balancer**: si utilizza nell'esempio `nginx` configurato come proxy e load balancer di livello 7 (HTTP).

<img src="imgs/3_4.png" alt="Docker Compose" width="400"/>

Quindi in questa versione si aggiunge un servizio `nginx` alla composizione, usandone l'immagine ufficiale, si pubblica sull'host la porta del LB (in questo caso 8080), si usa un **bind mount** per rendere disponibile il file di configurazione di nginx nel container e viene definita una rete interna condivisa dai container. 

Il client comunicherà sempre con il LB che si occupa a sua volta di inoltrare le richieste alle repliche del servizio web --> distribution transparency, e si può fare scale-in e out senza modificare il punto di accesso esterno dell'applicazione.

### Esempio di Docker Compose per sistema distribuito
Vediamo un ulteriore esempio di uso di Docker Compose per il deployment di un sistema distribuito: **Apache Kafka**.

Nella versione più semplice si istanzia un unico nodo Kafka tramite il seguente Compose file:
```yaml
services:
  kafka:
    image: apache/kafka:4.1.2
    container_name: kafka
    ports:
      - "9092:9092"
```
Si usa quindi l'immagine ufficiale di Kafka e viene pubblicata la porta 9092 del container sulla corrispondente porta dell'host.

Il vantaggio nell'uso di un container è che non è necessario installare e configurare manualmente tutte le dipendenze di cui necessita Kafka, ma basta scaricare l'immagine e avviare il container.

---

Una versione più avanzata prevede di istanziare 3 container che costituiscono un cluster Kafka.

Nella configurazione mostrata i tre nodi condividono parte della configurazione (definita tramite variabili d'ambiente), ogni nodo possiede un proprio ID e nome, si usa KRaft per il consenso con quorum fatto di 3 nodi, il fattore di replicazione è 3 e il parametro `min.insync.replicas` a 2.

Il punto dell'esempio è la *semplicità con cui Docker Compose permette di configurare e avviare un intero sistema distribuito*, anche se tutti i container sono fisicamente eseguiti sullo stesso host.

### Docker Compose: Pros and Cons
**Vantaggi**:
- **Simplified Management**: l'intera app multi-container viene definita in un unico file di configurazione YAML e può essere avviata con un singolo comando
- **Easy collaboration**: tutti i membri di un team di sviluppo possono condividere la stessa configurazione dell'ambiente
- **Fast local development and testing**: velocizza e semplifica lo sviluppo e testing locale delle applicazioni
- **Reproducible environments**: permette di riprodurre lo stesso ambiente di esecuzione su macchine diverse
- consente di usare la stessa definizione dell'applicazione nei diversi ambienti (development, test, production), eventualmente personalizzando alcune configurazioni

**Svantaggi**:
- **Single-host**
- **Manual scaling**
- **non supporta nativamente aggiornamenti dinamici delle repliche e ha meccanismi limitati per il self-healing** (es. restart policy)
- **basic securuty features** rispetto a piattaforme di orchestrazione più avanzate

## Docker Swarm
**Docker Swarm** è una funzionalità integrata in Docker che permette id gestire un cluster di Docker Engine, denominato **swarm**.

A differenza di Docker Compose quindi Docker Swarm permette di orcherstrare container distribuiti su più host, dove ciascuno esegue un Docker Engine configurato in **swarm mode**.

### Architettura e caratteristiche

L'architettura di Docker Swarm è costituita da due principali tipi di nodi:
- **Manager nodes** gestiscono il cluster, coordinano l'orchestrazione dei servizi e assegnano i task ai worker
- **Worker nodes** eseguono i task assegnati dai manager

Inoltre si distingue il concetto di **task** (minima unità di lavoro, generalmente corrispondente a un container in esecuzione) da quella di **service** (definizione astratta di come deve essere eseguito un insieme di task nello swarm)

<img src="imgs/3_5.png" alt="Docker Swarm" width="400"/>

Due aspetti importanti dell'architettura che riprendono aspetti già studiati nell'ambito dei sistemi distribuiti sono:
- **Manager nodes: Raft**: sono presenti più manager per migliorare la tolleranza ai guasti --> usano **Raft** come algoritmo di consenso distribuito per mantenere la consistenza dello stato dello swarm
- **Worker nodes: Gossiping**: i worker usano un protocollo di gossiping per scambiare info sul proprio stato.

Le principali caratteristiche di Docker Swarm a conti fatti sono:
- **Integrato direttamente in Docker**
- **Decentralizzato** in quanto le decisioni legate alla gestione del cluster sono distribuite tra i manager
- **Declarative service model**: l'utente specifica lo stato desiderato dei servizi anziché definire tutte le operazioni necessarie per raggiungere quello stato
- **State reconciliation**: Swarm monitora lo stato del cluster e cerca di riportarlo a quello desiderato in caso di differenze o guasti
- **Scaling, ma non autoscaling**
- **Multi-host networking** tramite overlay networks per la comunicazione tra container eseguiti su host diversi
- **Load Balancing** supportato anche con integrazione di LB esterni
- **Security**: supporta TLS
- **Facile da usare e leggero** rispetto a Kubernetes

---

Ora altra roba per finire la virtualizzazione livello OS prima di passare ai microservizi.

## Container as a Service (CaaS)
Si tratta di un modello di servizio cloud che mette a disposizione piattaforme per la gestione e deployment di applicazioni containerizzate.

Si colloca nell'ambito dei servizi cloud *PaaS* e combina i vantaggi della containerizzazione con quelli del cloud computing.  
Le principali funzionalità sono:
- **Orchestrazione e gestione dei container** --> gestione del ciclo di vita dei container, scheduling, LB, tolleranza ai guasti...
- **Resource optimization** ad es. tramite autoscaling
- **Security and access control**
- **Integrazione con altri servizi cloud** ad es. per il monitoraggio

Esempi di piattaforme CaaS sono *Amazon Elastic Container Service* **ECS**, Google Cloud Run, Azure Container Instances.

## Virtualization and IaaS providers
Quali tecnologie di virtualizzazione vengono usate dai cloud provider?  

Chiaramente non esiste un'unica soluzione ottimale: sia la virtualizzazione basata su hypervisor che quella basata su container presentano caratteristiche utili in scenari diversi:

<img src="imgs/3_6.png" alt="Docker Swarm" width="400"/>

I container possono essere inoltre eseguiti o *direttamente sul SO dell'host fisico* (bare-metal) oppure *all'interno di una VM*.  
Quest'ultima soluzione introduce un **ulteriore livello di isolamento**, ma anche **overhead notevole in termini di memoria, storage e prestazioni**.

<img src="imgs/3_7.png" alt="Docker Swarm" width="400"/>

Si ha quindi un **trade-off tra performance e densità da una parte, isolamento e sicurezza dall'altra**.  

In generale quindi i container non stanno sostituendo le VM, ma le affiancano in scenari diversi.

# New Lightweight approaches to Virtualization
La diffusione di nuovi paradigmi computazionali come **Microservices**, **Serverless computing**, *cloud-edge continuum* e *agentic AI* ha portato allo sviluppo di tecnologie di virtualizzazione ancora più leggere rispetto ai container tradizionali.

Le principali esigenze sono:
- **Riduzione ulteriore dell'overhead** introdotto dalla virtualizzazione
- **Better security**
- **Portability** tra SO e architetture hardware diverse come ARM e x86

Consideriamo 4 nuove tecnologie di virtualizzazione:
1. **MicroVMs**
2. **Lightweight OS**
3. **Unikernels**
4. **WebAssembly**

Le prime tre condividono i due obiettivi principali di ridurre l'overhead del SO e ridurre la superficie d'attacco (tramite riduzione della quantità di codice presente nell'ambiente di esecuzione e quindi i potenziali vettori di attacco).

## MicroVMs
Una **MicroVM** è una VM leggera e specializzata, fatta di un *kernel guest minimale* e una *quantità ridotta di hardware virtualizzato e dispositivi virtuali*.

Per gestire queste microVMs si usando *degli hypervisor (VMM) leggeri*, con **l'obiettivo di combinare l'isolamento fornito dalle VM con i tempi di startup ridotti e l'elevata densità dei container**.

<img src="imgs/3_8.png" alt="Docker Swarm" width="400"/>

Alcuni prodotti che supportano questo approccio sono **Firecracker**, Kata Containers e Cloud Hypervisor.

### Firecracker
Si tratta di un VMM minimale sviluppato da Amazon per la gestione di MicroVM in ambienti multi-tenant, con particolare attenzione alla sicurezza ed efficienza.  

Firecracker è stato sviluppato principalmente **per supportare il servizio di serverless computing AWS Lambda**. 

Nel serverless computing infatti quando viene richiesta l'esecuzione di una funzione, potrebbe essere necessario istanziare il relativo ambiente di esecuzione per poterla utilizzare.  
Il tempo aggiuntivo per rendere disponibile l'ambiente di esecuzione è detto **cold start**, e l'utilizzo di MicroVMs punta proprio a ridurlo, garantendo però al contempo maggior isolamento rispetto ai container tradizionali.

Tra le caratteristiche di Firecracker:
- open source e scritto in Rust
- basato su KVM
- design minimale, ottenuto eliminando dispositivi virtuali e funzionalità non necessarie
- uso di Linux come SO guest
- possibilità di eseguire **migliaia** di MicroVMs sullo stesso host
- startup time $\lt$ 125 ms, memory footprint per MicroVM $\lt$ 5 MB

## Lightweight OS
Le motivazioni dietro lo sviluppo di SO leggeri riguardano principalmente due aspetti:
- **VM boot time**: il tempo di avvio di una VM tende a cresce con la dimensione dell'immagine --> riducendo la size del SO guest si riduce quindi anche il tempo di avvio
- **Attack surface**: la crescente complessità del kernel Linux nel corso degli anni ha determinato un aumento delle system call disponibili.  
Ciò rende più complessa la protezione degli ambienti containerizzati dato che i container condividono il kernel dell'host.

I **Lightweight OS** sono quindi SO minimali e specializzati progettati per l'esecuzione di applicazioni containerizzate.  
A differenza di una distribuzione general-purpose, **contengono principalmente i componenti necessari alla gestione dei container**, eliminando software e servizi non necessari.

Un esempio è **Fedora CoreOS**, una distro linux minimale, monolitica e progettata appositamente per l'esecuzione di container.

Le sue caratteristiche sono che è progettata per scalabilità e sicurezza, fast bootstrap, small memory footprint, possibilità di installazione direttamente sull'hardware fisico oppure su hypervisor, supporto per Docker e Podman.

Altri esempi sono Ubuntu Core e balenaOS, progettati in particolare per **dispositivi edge e IoT**.

## Unikernels
Un **unikernel** è un SO specializzato (*single-purpose OS*) per eseguire una singola applicazione con overhead minimo.

L'idea consiste nel selezionare solo i componenti dello stack software necessari all'esecuzione dell'applicazione.  
L'applicazione e i componenti del SO vengono compilati insieme per ottenere un'unica immagine eseguibile detta **library OS**.

Le caratteristiche fondamentali di un unikernel sono:
- **Single executable**: applicazione e SO costituiscono un unico eseguibile
- **Monolithic process**: l'intero processo è eseguito in kernel mode, senza distinzione tra spazio utente e kernel
- **Single address space**: applicazione e SO condividono lo stesso spazio di indirizzamento
- **Specialized machine image**: l'immagine ottenuta dalla compilazione è eseguita direttamente su un hypervisor.

A differenza di una VM tradizionale quindi non c'è un SO guest completo e indipendente dall'applicazione.

Inoltre, non essendoci separazione tra applicazione e kernel in termini di modalità d'esecuzione, non sono necessari i passaggi tra user e kernel mode per invocare le funzionalità del SO.  
L'obiettivo è **mantenere l'isolamento offerto dall'hypervisor senza overhead del SO guest tradizionale**.

<img src="imgs/3_9.png" alt="Docker Swarm" width="400"/>

L'elevata specializzazione degli unikernel permette di ottenere prestazioni elevate. Tra i principali **vantaggi**:
- **Lightweight** (minore uso di risorse, in particolare memoria e CPU)
- **Reduced attack surface** dato che l'immagine contiene solo i componenti software necessari all'applicazione
- **Fast execution** grazie all'assenza di user/kernel mode switching
- **Fast boot time** (ordine dei millisecondi)
- **Strong isolation**: l'esecuzione su hypervisor garantisce comunque elevato isolamento tra le diverse istanze

La specializzazione però comporta anche **svantaggi**:
- **Minor flessibilità di VMs e containers**, in quanto progettati per una singola applicazione
- **Single process (no fork)** i.e. non supportano il tradizionale modello multiprocesso
- **Non esiste standardizzazione condivisa** per la creazione di unikernel
- **Disponibilità limitata di tool per debugging, monitoring e gestione applicazioni**
- **Unikernel orchestration is not as easy as container orchestration**

---

Esistono molti framework per la realizzazione di unikernel come MirageOS, OSv, Nanos e Unikraft.

**Unikraft** rappresenta un kit di sviluppo open source progettato per semplificare la creazione di unikernel.

Le principali caratteristiche sono:
- *KraftKit*: strumento per costruire, impacchettare ed eseguire unikernel, in modo concettualmente simile a Docker
- *Modularity*: possibilità di selezionare solo i componenti necessari per l'applicazione, es. networking e storage
- *Multi-language support*
- *Application compatibility*: possibilità di eseguire anche applicazioni complesse come Redis, nginx, Memcached
- *Architecture compatibility*: supporta diverse architetture hardware e hypervisor come Xen e KVM

Vediamo una tabella per avere un'idea del confronto tra VM, container e unikernel:

<img src="imgs/3_10.png" alt="Docker Swarm" width="400"/>

I risultati principali del confronto sono che:
- container e unikernel riducono la footprint in memoria e storage consentendo maggiore densità di istanze
- i container hanno tempi di startup ridotti, ma unikernel ancora più veloci
- i container offrono generalmente isolamento inferiore rispetto ad approcci basati su hypervisor

Chiaramente **non esiste una soluzione di virtualizzazione nettamente superiore alle altre**, ciascuna tecnologia ha svantaggi e vantaggi e quindi si può adattare meglio o peggio in base allo scenario applicativo.

## WebAssembly (Wasm)
**WebAssembly (Wasm)** è un formato di codice binario sicuro e portabile, progettato per essere eseguito tramite una VM a stack.

Nasce in origine nel contesto dei browser web con l'obiettivo di permettere l'esecuzione di codice compilato con prestazioni vicine a quelle native, ma in ambiente protetto. Il suo utilizzo si è poi esteso anche ai server e ai dispositivi embedded.

Le caratteristiche principali di WebAssembly sono:
- **Safe**: il codice è eseguito in un sandbox che limita le operazioni effettuabili sull'host
- **Portable**: lo stesso codice binario può essere eseguito su qualsiasi piattaforma che abbia un runtime Wasm compatibile
- **Efficient**: il formato binario è compatto e veloce da caricare e può esser compilato in codice macchina nativo dal runtime

Per usare WebAssembly:
1. Si scrive il codice dell'applicazione in un linguaggio di programmazione supportato 
2. Si compila il codice ottenendo un file binario `.wasm`
3. Si esegue il modulo all'interno del runtime Wasm

<img src="imgs/3_11.png" alt="Docker Swarm" width="400"/>

A differenza delle immagini container tradizionali quindi non è necessario generare un file distinto per ogni architettura hardware, a patto che sulla piattaforma di destinazione sia disponibile un runtime compatibile.

### Sandbox e WASI
Il codice Wasm viene validato ed eseguito in una **sandbox** (ambiente di esecuzione isolato).  
Un modulo Wasm può infatti accedere solo:
- alla propria memoria
- alle funzionalità che l'host gli mette esplicitamente a disposizione

Il modulo non può quindi invocare direttamente le system call del SO host.  
Per interagire col sistema host può usare **WASI (WebAssembly System Interface)**, un insieme di API standard *capability-based* (i.e. accesso limitato alle risorse). Ciò permette di limitare le operazioni che il codice eseguito nella sandbox può effettuare sull'host.

### Stack-based VM
WebAssembly usa un modello computazionale basato su una **stack machine** (esattamente come la JVM di Java).

Il codice è costituito da una sequenza di istruzioni e viene usato uno stack degli operandi per memorizzare i valori necessari all'esecuzione delle istruzioni.  
Le istruzioni, generalmente:
- Prelevano (**pop**) gli operandi dallo stack
- eseguono l'operazione
- Inseriscono (**push**) il risultato sullo stack

Ad es. l'istruzione `i64.add` preleva due valori interi a 64 bit dallo stack, li somma e inserisce il risultato nello stack.

Il codice compilato può essere rappresentato in due formati:
- `.wat` (WebAssembly Text Format) == rappresentazione testuale leggibile dall'uomo, tramite cui è possibile osservare le istruzioni della stack machine
- `.wasm` (WebAssembly Binary Format) == rappresentazione binaria compatta, ottimizzata per del modulo WebAssembly

**Pros**:
- **Efficient**, velocità di esecuzione vicina a quella nativa
- **Secure** in quanto esecuzione memory-safe in una sandbox
- **Language-indipendent**
- **Platform-independent** grazie al runtime Wasm
- **Hardware-independent** grazie al runtime Wasm

**Cons**:
- **Ecosistema ancora in fase di maturazione**
- **Il livello di supporto varia a seconda del linguaggio di programmazione usato**
- **Esistono numerosi Wasm con caratteristiche diverse, che rendono più complessa la scelta di quello più adatto allo scenario applicativo**

Esempi di runtime Wasm sono **Wasmtime**, **WasmEdge** e **Wasmer**.

Il WebAssembly è di interesse crescente soprattutto in ambito di **Edge Computing** grazie alla sua leggerezza, sicurezza e portabilità tra dispositivi eterogenei.

## New trend: Sandboxing AI agents
Una recente esigenza in ambito di virtualizzazione leggera riguarda la creazione di ambienti sicuri (*sandbox*) per gli agenti AI.

Gli agenti AI possono eseguire codice generato da un LLM che deve essere considerato codice arbitrario e potenzialmente inaffidabile.  
L'esecuzione di tale codice in un container tradizionale presenta forti rischi: i container condividono il kernel del SO host --> un'eventuale vulnerabilità del kernel o del container runtime potrebbe consentire un **container escape** 

Si introduce quindi l'esigenza di avere **meccanismi di isolamento più forti dei container tradizionali** senza però introdurre tutto l'overhead di una VM completa.

Tre principali soluzioni:
- **MicroVMs**: si usa una MicroVM per ciascun agente AI, dotata di un proprio kernel guest ed eseguita su un hypervisor (es. Firecracker o Docker Sandboxes)
- **Warm sandboxes**: il codice è eseguito in una sandbox WebAssemply, senza accesso diretto al SO sottostante.  
  L'accesso alle risorse dell'host è mediato dalle API *capability-based* di WASI --> il codice può usare solo le funzionalità esplicitamente concesse dall'host
- **User-space kernels**: si introduce un kernel eseguito in user-space, che funge da intermediario tra applicazione containerizzata e kernel dell'host

Un esempio di quest'ultimo approccio è **gVisor**, che fornisce un kernel in user-space scritto in Go.

Mentre in un container tradizionale le system call consentite sono gestite direttamente dal kernel dell'host, gVisor introduce un ulteriore lvl di indirezione per cui intercetta le system call dei processi containerizzati e ne implementa il comportamento interagendo con il kernel dell'host tramite *un insieme più ristretto di chiamate* --> **si riduce l'esposizione del kernel dell'host alle applicazioni containerizzate**.

Chiaramente però l'introduzione di questo livello di indirezzione comporta *maggiore latenza delle system call*, *rallentamento delle operazioni di I/O* e *compatibilità limitata con Linux*

Nello scenario del sandboxing di agenti AI si individua quindi un **trade-off** tra **isolamento, startup time, overhead e compatibilità**.  
Si osserva in questo senso un ritorno predominante verso le MicroVMs basate su hypervisor, che danno maggiore isolamento rispetto ai container mantenendo comunque overhead contenuto.
