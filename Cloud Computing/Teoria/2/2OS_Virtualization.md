Dopo aver concluso la **System-Level Virtualization**, passiamo alla virtualizzazione a livello di sistema operativo --> ci concentriamo sui **container**.

La **OS-level Virtualization** (aka **container-based virtualization**) è una tecnica di virtualizzazione dove il supporto alla virtualizzazione è fornito direttamente dal SO host.  
L'obiettivo è creare *molti* ambienti di esecuzione isolati (*sandboxed user-space instances*) detti container, dove **tutti condividono lo stesso kernel del SO host** (mentre nelle VM ognuna aveva un kernel indipendente).

Ciascun container ha una propria vista isolata delle risorse del sistema: può disporre di processi, del proprio file system, dei propri users, delle proprie interfacce di rete e IP, tabelle di routing e regole di firewall... tuttavia nonostante la separazione logica comunque tutti si affidano allo stesso kernel.  
Ciò comporta che mentre con le VM potevamo eseguire contemporaneamente SO con kernel diversi, nel caso dei container al limite *possiamo usare diverse distro Linux*, ma **il kernel resta quello host**.

<img src="ims/2_1.png" alt="OS-level Virtualization" width="400"/>

I container sono creati a partire da **images**, dove un'immagine è un pacchetto di tipo **read-only** che contiene *l'applicazione*, le *sue dipendenze* e le *istruzioni necessarie per eseguirla*.  
Approfondiremo la distinzione tra immagini e container parlando di Docker.

---

## SO Virtualization Mechanisms

Per realizzare la virtualizzazione a livello SO, il kernel deve fornire meccanismi che permettano di isolare i processi appartenenti a container differenti (sia rispetto a risorse software che hardware).  
In questo senso i due problemi fondamentali sono *resource visibility* (quali risorse del sistema possono essere viste dai processi in esecuzione in ogni container) e *resource usage* (quante risorse possono essere usate).

I tre meccanismi del kernel Linux per affrontare questi problemi sono:
- `chroot` == modifica la directory root percepita da un processo
- `namespaces` == isolano la vista delle risorse del sistema
- `cgroups` == limitano l'uso delle risorse del sistema

`chroot` può fare in modo che un processo percepisca una directory come `/environments/container1/` come la propria root directory `/`.

<img src="ims/2_2.png" alt="chroot" width="400"/>

La limitazione di questo comando è che però **non costituisce un vero e proprio isolamento** ma modifica solo la vista del file system: processi, utenti o risorse di rete rimangono visibili e accessibili --> per questo motivo `chroot` è considerato più come un **precursore storico** della virtualizzazione a livello di SO, a differenza dei namespaces e dei cgroups che invece sono alla base dell'implementazione dei container moderni.

### Namespaces
I **namespaces** sono un meccanismo offerto dal kernel Linux che permette di **isolare ciò che un gruppo di processi può vedere nell'ambiente del SO**, con l'obiettivo di dare a ciascun container l'illusione di disporre di un proprio ambiente di esecuzione indipendente nonostante la condivisione del kernel.

I due concetti fondamentali qui sono:
- **Resource Partitioning**: separare le risorse come processi, porte di rete, file, system IDs tra container diversi
- **Isolation guarantee**: ciascun gruppo di processi deve vedere solo l'insieme di risorse a lui assegnate, secondol e regole del namespace a cui appartiene.

Nel kernel Linux esistono **8 tipi di namespace**, ciascuno specializzato nell'isolare una certa categoria di risorse (`lsns -o TYPE` per visualizzare i namespace attivi nel sistema):
- `mnt` (**mount namespace**) isola i punti di mount (i.e. cartella del file system in cui è agganciata una partizione, disco esterno etc...) visibili ai processi appartenenti a un container.  
Permette quindi di partizionare logicamente la vista del file system affinché ogni container possa avere il proprio file system indipendente dagli altri

    <img src="imgs/2_3.png" alt="mount namespace" width="400"/>

    la partizione logica fa sì che processi appartenenti a mount spaces diversi non possano accedere a file su altri mount point --> ben più forte di `chroot`
- `pid` namespace: affinché ogni container disponga del proprio spazio di identificativi PID
- `net` namespace: a ciascun container il proprio network stack --> isola IP, interfacce di rete, tabelle di routing, regole firewall, porte e socket...
- `user` namespace: isola gli identificativi degli utenti (UID) e dei gruppi (GID) tra container diversi.  
Qui il vantaggio principale è la possibilità di effettuare mapping tra gli identificativi degli utenti in un container e quelli dell'host, ad es. *possiamo fare in modo che un utente root nel container non sia però root sulla macchina host* --> fondamentale per la **sicurezza**
- `uts` namespace: isola l'hostname e il domain name del sistema --> assegna hostname diversi ai container, fornendo loro l'illusione di essere eseguiti su server diversi anche se condividono la stessa macchina fisica
- `ipc` namespace: isola determinate risorse usate per la comunicazione tra processi (IPC InterProcess Communication) es. semafori, POSIX message queues...  
In questo modo si evita che processi appartenenti a container diversi condividano involontariamente le stesse risorse IPC
- `time` namespace: consente di configurare offset temporali diversi per ciascun container.  
Riguarda in particolare:
    - *Monotonic clock* == orologio usato per misurare intervalli temporali
    - *Boot clock* == orologio che indica il tempo trascorso dall'avvio del sistema
Un esempio di utilizzo è nei meccanismi checkpoint/restore affinché i processi prevedano correttamente la continuità temporale del container indipendentemente dagli altri
- `cgroup` namespace: isola la vista della gerarchia dei control groups (control group lo vediamo tra poco: è meccanismo del kernel Linux per raggruppare processi e controllare la quantità di risorse che possono usare. Sono organizzati gerarchicamente ad albero).  
In questo modo il container può percepire il proprio cgroup come root della gerarchia, senza dover conoscere l'intera struttura del cgroup dell'host.  

Attenzione a non confondere il `cgroup` **namespace** (che isolano la vista della gerarchia) dai **cgroups** che gestiscono e limitano l'uso delle risorse del sistema.

### Cgroups
I **cgroups** (control groups) sono un meccanismo offerto dal kernel Linux per **limitare, monitorare e isolare l'uso delle risorse hardware da parte di un gruppo di processi**.

Mentre quindi *i namespace si occupano principalmente della visibilità delle risorse* (what a container sees), i *cgroups si occupano invece della loro allocazione e utilizzo* (how much of each resource a container can use).  
Si parla di risorse in termini di CPU, memoria, rete e I/O (es. i cgroup possono limitare il tempo di CPU a disposizione dei processi di un container).

L'interfaccia di controllo dei cgroups è di default esposta in `/sys/fs/cgroup/`.  
Noi non useremo mai esplicitamente questa interfaccia, ma sfrutteremo indirettamente i cgroup tramite i comandi messi a disposizione da Docker (es. **scale up** o **scale down** di un container).

<img src="imgs/2_4.png" alt="cgroups" width="400"/>

## SO Virtualization vs System-Level Virtualization

Possiamo ora confrontare le due tecniche di virtualizzazione viste finora: **System-Level Virtualization** e **OS-level Virtualization**.

I vantaggi sostanzialmente dipendono dalla differenza **Heavyweight vs Lightweight virtualization**: la soluzione con container è molto più leggera rispetto alle VM, perché non richiede di emulare un intero hardware e di eseguire un kernel separato per ciascun ambiente virtuale --> si hanno solo le applicazioni e le relative dipendenze in user space.

<img src="imgs/2_5.png" alt="VM vs Container" width="400"/>

In questo senso i **vantaggi**:
- **Near-native Performance**: il motivo principlae è che **non è necessario un hypervisor che rappresenta ulteriore livello di indirezione per le system calls pericolose** (con i container infatti le system call sono gestite direttamente dal kernel host).
- **Fast startup & shutdown**: infatti per avviare una VM è necessario anche avviare il SO guest, mentre nel container il kernel è già in esecuzione nella macchina host.  
Allora il tempo di avvio del container dipende solo dall'avvio delle applicazioni e dalla *disponibilità locale dell'immagine* (se non c'è serve tempo per scaricarla...)
- **High density**: poiché ogni container richiede quantità di risorse inferiore rispetto a una VM, a parità di hardware ne possiamo eseguire di più
- **Small footprint**: sia in termini di spazio su disco che in termini di RAM.  
Per il **disco** infatti le immagini dei container non devono contenere un intero kernel, ma solo le applicazioni e le loro dipendenze in user space.  
Per la **ram** allo stesso modo non c'è un kernel guest da eseguire per ogni istanza!
- **Memory efficiency**: container creati a partire dalla stessa immagine possono condividere pagine di memoria di tipo **read-only** --> non si deve mantenere in memoria fisica una copia indipendente di codice usato da ciascun container (ciò però vedremo comporta problemi di isolamento e sicurezza..)
- **Portability e interoperability**: i container facilitano la portabilità della applicazioni tra ambienti di esecuzione diversi.  
Infatti l'immagine contiene sia applicazione che relative dipendenze --> non è necessario installare manualmente tutte le librerie richieste su ogni macchina di destinazione.  
Tuttavia **la portabilità non è assoluta**: si deve tener conto della compatibilità del kernel del SO, dell'architettura della CPU (es. un'immagine contenente eseguibili compilati per ARM non può esser necessariamente eseguita direttamente su host x86..) e dell'ambiente di esecuzione del container (es. Docker, Podman, LXC...).

Riprenderemo l'aspetto della portabilità parlando delle immagini Docker.

Nonostante i tanti vantaggi, i container non hanno completamente soppiantato le VM in quanto la virtualizzazione a livello SO presenta anche **svantaggi** legati principalmente **alla condivisione del kernel e quindi minor isolamento degli ambienti di esecuzione**.

### Lower Flexibility
I container presentano in generale minore flessibilità rispetto alle VM:
- **Only native apps for OS kernel** (es. non possiamo eseguire nativamente un container Windows su host Linux)
- **No different OS kernels on same physical machine**, al più diverse distro dello stesso SO

Queste limitazioni potrebbero essere superate mettendo una VM con il kernel richiesto ed eseguendo i container al suo interno, ma ciò comporta un ulteriuore livello di virtualizzazione...

### Weaker Isolation
I container presentano isolamento minore rispetto alle VM, dato che possono essere condivise risorse del kernel (come la page cache e la kernel memory).

Inoltre si ha **higher performance interference**: un container può interferire maggiormente con le prestazioni degli altri container sulla stessa macchina --> torna il problema del **noisy-neighbor effect** già visto nelle VM.

Altro problema è ancora è **maggiore esposizione ad attacchi di tipo side-channel**: in un attacco di questo tipo si cerca di ottenere informazioni in modo indiretto, osservando il comportamento di una risorsa condivisa (es. guardando i tempi di accesso alla memoria).

### Higher Security Risks
Poiché tutti i container condividono lo stesso kernel del SO host --> una vulnerabilità del kernel può compromettere l'intero ambiente virtualizzato.

Un attaccandte potrebbe inoltre sfruttare una vulnerabilità del container runtime o del kernel per oltrepassare i confini dell'ambiente isolato --> **attacco container escape**.

<img src="imgs/2_6.png" alt="container escape" width="400"/>

### Reduced hardware/device isolation
L'ultimo svantaggio è minore isolamento a livello dei dispositivi hardware.  

I container accedono a dispositivi come GPU e NIC (Network Interface Controller) tramite device driver del kernel host **condiviso** --> separazione delle risorse meno marcata rispetto a quella ottenibile tramite virtualizzazione livello hardware.

<img src="imgs/2_7.png" alt="device isolation" width="400"/>

---

Esistono diversi prodotti per realizzare la virtualizzazione livello SO.  
Il principale è **Docker**: un **container engine** per la creazione, esecuzione e gestione di container. Tra le caratteristiche principali di Docker:
- fornisce **application containers**, progettati quindi per l'esecuzione di una sola applicazione con le sue dipendenze
- supporta gli standard **OCI (Open Container Initiative)** per l'interoperabilità tra diversi container engine (ciò permette ad esempio di usare immagini Docker anche dentro Kubernetes)
- gestisce i container su un singolo nodo

Un altro prodotto è **LXC Linux Containers**: si tratta di un insieme di strumenti in user space costruiti sfruttando i meccanismi preesistenti di isolamento del kernel Linux.  
A differenza di Docker, LXC fornisce dei **system containers** che permettono di eseguire un ambiente OS completo con più applicazioni, processi e servizi, condividendo però sempre il kernel dell'host --> concettualmente più simile a una VM pur non avendo un proprio kernel.

<img src="imgs/2_8.png" alt="Docker vs LXC" width="400"/>

Altri prodotti sono *Podman* (supporta OCI, dispone di una CLI compatibile con docker e supporta operazioni daemonless e rootless), FreeBSD Jail (fornisce isolamento dei processi e del file system), OpenVZ (soluzioni per Linux orientate ai system containers), Docker Desktop (versione di Docker per desktop con GUI che permette di usare container anche su piattaforme Windows e MacOS).

Nel caso di Podman, le caratteristiche principali sono **daemonless** (ossia non richiede un demone centralizzato permanentemente in esecuzione per gestire i container) e **rootless** (permette di creare ed eseguire container senza richiedere privilegi di root sull'host --> maggiore sicurezza).

Un approccio alternativo nel caso di host diverso da Linux, come accennato, è *installare ad es. Docker in una VM Linux ed eseguire lì i container* (es. istanze Amazon EC2: usando Docker su un'istanza EC2 stiamo a tutti gli effetti eseguendo un container in una VM) --> chiaramente ciò comporta un ulteriore livello di virtualizzazione e quindi potenziale overhead prestazionali.

---

L'uso dei container semplifica le operazioni di *Building* dell'applicazione, *Packaging* (inclusione di tutte le dipendenze necessarie, "impacchettamento") e *Sharing* e *Deployment*.  
I principali contesti di utilizzo sono **CI/CD**, **microservices** e **serverless computing**.

**CI/CD** (Continuous Integration / Continuous Delivery) è un paradigma di sviluppo software che prevede l'integrazione continua del codice sorgente e la consegna continua delle applicazioni. Con i container la pipeline diventa qualcosa del tipo:
- CI: commit del codice sorgente --> costruzione di un'immagine del container con le dipendenze necessarie --> esecuzione di test automatici all'interno del container --> se tutto va bene, Push nell'image registry 
- CD: Pull dell'immagine dal registry --> istanziazione prima in staging per test finali, poi production environment

Per le applicazioni a **microservizi**: tipicamente ogni microservizio è eseguito in un container separato --> semplificazione per lo scaling orizzontale (scale in e out).

Per le applicazioni **serverless**, le funzioni definite dagli sviluppatori possono essere impacchettate ed eseguite dentro i container.  
In questo contesto esistono anche altre tecnologie di virtualizzazione leggera come microVMs e WebAssembly

# Docker
Docker realizza una forma di **lightweight container-based virtualization**, sfruttando i meccanismi del kernel Linux analizzati in precedenza (namespaces e cgroups).

Docker come anticipato usa **application containers** (ogni container ha l'applicazione e le relative dipendenze), con **isolation** (ogni container è eseguito come processo isolato in user space) e buona **portability** (i container possono essere eseguiti su host diversi, purché siano compatibili il kernel e l'architettura della CPU).

La portabilità quindi non è assoluta: come già detto ad es. un immagine con binari compilati x86 non può essere immediatamente usata su ARM senza meccanismi aggiuntivi o versione compatibile dell'immagine,

## Docker Core concepts, features and internals
Il funzionamento di Docker ruota attorno al paradigma **Build, Ship, Run**. A queste tre fasi corrispondono rispettivamente i concetti fondamentali di **image**, **registry** e **container**.

<img src="imgs/2_9.png" alt="Docker Build Ship Run" width="400"/>

Una **Docker image** è un template *read-only* contenente l'applicazione, le sue dipendenze e le relative configurazioni.  
Viene costruita tipicamente a partire da un file detto **Dockerfile** --> l'immagine non è un'applicazione in esecuzione, ma quanto di necessario per istanziarla.

Un **Docker registry** è un servizio che memorizza e distribuisce le immagini Docker. Può essere pubblico (es. Docker Hub) o privato (es. un registry interno all'azienda).  
Le operazioni principali del registry sono:
- **Push**: caricamento di un'immagine sul registry
- **Pull**: download di un'immagine dal registry

Un **Docker container** è un'istanza eseguibile di una Docker image.  
Il container è costituito da un insieme di *layer read-only* dell'immagine, ai quali viene aggiunto un layer modificabile detto **writable layer**. A partire dalla stessa immagine possiamo creare più container indipendenti.

Un **volume** rappresenta una risorsa di storage persistente associabile a uno o più container. Questo è necessario in quanto il writable layer del container è effimero e i dati in esso scritti vengono persi quando il container viene rimosso.

<img src="imgs/2_10.png" alt="Docker Image Container Volume" width="400"/>

---

Sei feature fondamentali di Docker:
- **Portable deployment** == possibilità come già detto di distribuire le applicazioni su diversi host purché compatibili con il kernel e l'architettura della CPU
- **Versioning** == le immagini possono essere identificate tramite tag, conservando la struttura dei layer che le compongono
- **Registries** == disponibilità di immagini preconfigurate tramite registry pubblici e privati
- **OCI standard** == Docker supporta lo standard Open Container Initiative per l'interoperabilità tra diversi container engine
- **Scalability to larger deployments** == possibilità di usare le immagini su infrastrutture su larga scala, tramite orchestratori come Kubernetes

Riguardo gli orchestratori infatti si distinguono diversi livelli di gestione, che poi approfondiremo:
- Docker per la gestione dei container su singolo nodo
- Docker Compose per le gestione di applicazioni multi-container su singolo nodo
- Docker Swarm per l'orchestrazione multi-container su più nodi
- Kubernetes per l'orchestrazione multi-container su un cluster di nodi

---

Docker è scritto in Go e sfrutta i meccanismi offerti nativamente dal kernel Linux: **namespaces** per l'isolamento della vista delle risorse, **cgroups** per gestirle e limitarne l'uso. 

Nel tempo si sono succedute diverse soluzioni per l'implementazione del container runtime: prima LXC, poi libcontainer (libreria scritta in Go) e infine **runc** (*strumento a riga di comando per creare e eseguire container, conforme allo standard OCI*).  
`runc` rappresenta quindi nell'architettura moderna di Docker, il runtime di basso livello che si occupa concretamente della creazione dei container, sfruttando i meccanismi del kernel.

### Docker Architecture
Docker è un'applicazione basata su un'architettura **client-server**, costituita da tre componenti fondamentali:
- **Docker Daemon** (`dockerd`) è il server che rimane in esecuzione in background, ascolta le richieste proventienti dall'API e gestisce gli oggetti Docker (immagini, container, networks, volumi).  
Questo è in esecuzione sulla stessa macchina host dove vengono eseguiti i container.
- **REST API** per comunicare con il daemon, al fine di creare, gestire e ottenere oggetti Docker
- **CLI client** da cui l'utente può interagire con il daemon, inviando comandi tramite la REST API.

<img src="imgs/2_11.png" alt="Docker Architecture" width="400"/>

Il client quindi non gestisce direttamente i container: invia richieste al daemon che poi se ne occupa.

I tre comandi essenziali per interagire con Docker sono:
- `docker build` per costruire un'immagine a partire da un Dockerfile
- `docker pull` per scaricare un'immagine da un registry
- `docker run` per creare ed eseguire un container a partire da un'immagine

## Docker Images
Come detto si tratta di un **read-only template** costruito a partire da un Dockerfile.  

Le immagini **favoriscono portabilità** in quanto contengono l'applicazione insieme alle relative dipendenze --> non è necessario installarle manualmente sulla macchina di destinazione, ma è sufficiente **disporre di un container runtime compatibiile**, oltre che di un **kernel** e **architettura della CPU compatibili**.

Le immagini sono identificate tramite nomi che rispettano il seguente formato (parentesi quadre == opzionale):
```
[registry/][username/]name[:tag]
```
dove:
- `registry` è il registru dove è disponibile quell'immagine (Docker Hub di default)
- `user` è l'utente che ha creato l'immagine
- `name` è il nome dell'immagine
- `tag` identifica una particolare versione o variante dell'immagine (es. `latest` di default)

Attenzione al fatto che `latest` non indica necessariamente la versione più recente del software, è semplicemente il tag usato di default.

es. `node:lts-alpine` indica l'immagine di nome `node` con tag `lts-alpine` (identifica una variante di Node.js basata su distro Alpine Linux) disponibile sul registry Docker Hub.

### Docker image: Dockerfile
Le immagini Docker sono costruite a partire da due elementi:
- **Dockerfile**: file di testo con le istruzioni necessarie per costruire l'immagine
- **Build context**: insieme dei file utilizzabili durante la costruzione dell'immagine (es. codice sorgente dell'applicazione, librerie e file di configurazione)

Spesso le immagini sono costruite partendo da immagini già esistenti, dette **parent images**, ereditandone i layer.  

Le istruzioni nel Dockerfile sono eseguite sequenzialmente dall'alto verso il basso, con sintassi:
```dockerfile
# Comment
INSTRUCTION argument
```
Tra le principali istruzioni del Dockerfile:
- `FROM <image>`: specifica l'immagine di partenza (parent image)
- `WORKDIR <path>`: imposta la directory di lavoro all'interno del container
- `COPY <src> <dest>`: copia file dal build context all'immagine
- `RUN <command>`: esegue un comando durante la costruzione dell'immagine (es. installazione di pacchetti)
- `ENV <name> <value>`: imposta una variabile d'ambiente
- `EXPOSE <port>`: dichiara una porta di rete utilizzata dal container
- `CMD ["command", "arg"]` definisce il comando di default da eseguire all'avvio del container

Se non si vuole usare una parent image, si può partire da un'immagine vuota tramite `FROM scratch`.

Importante distinguere le istruzioni di `RUN` e `CMD`: la prima viene eseguita **durante la build dell'immagine** (fase di build, es. installazione delle dipendenze), mentre la seconda viene eseguita **all'avvio del container** (fase di run, es. avvio dell'applicazione server web).

Quindi se si vuole installare una libreria necessaria all'applicazione si usa `RUN`, se invece vogliamo specificare quale applicazione avviare dopo aver creato e eseguito il container si usa `CMD`.

Attenzione chiaramente anche a distinguere il Volume dalla `WORKDIR`: la prima è una risorsa di storage persistente collegata al container, mentre la workdir la directory di lavoro all'interno del file system del container --> i dati scritti nella workdir non sono necessariamente persistenti: dipende se la directory sia o meno associata al volume.

---

**esempio di Dockerfile: Node.js app**

Si vuole costruire l'immagine di un'applicazione Node.js che implementa una semplice to-do list:
```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY . .

RUN yarn install --production

EXPOSE 3000

CMD ["node", "src/index.js"]
```
Per prima cosa si usa un'immagine Node.js basata sulla distro Alpine Linux.  
Se non è disponibile localmente, Docker la scarica dal registry Docker Hub.

Si imposta `/app` come directory di lavoro all'interno dell'immagine e del futuro container

Si copiano i file del build context nella working directory `/app`: il primo punto indica la sorgente (directory corrente del build context), il secondo punto indica la destinazione (la working directory dell'immagine).

`RUN yarn install --production` installa tutte le dipendenze necessarie all'esecuzione dell'applicazione durante la costruzione dell'immagine

`EXPOSE 3000` dichiara che l'applicazione ascolta sulla porta 3000 del container. Attenzione al fatto che `EXPOSE` non pubblica automaticamente la porta anche sull'host: il port mapping sarò configurato all'avvio del container.

`CMD ["node", "src/index.js"]` specifica il comando da eseguire all'avvio del container, ossia lanciare l'applicazione Node.js.

<img src="imgs/2_12.png" alt="Dockerfile Node.js" width="400"/>

Per evitare di copiare file indesiderati (come Dockerfile in questo caso) si può usare un file `.dockerignore`.  
Il file `node_modules/` è il file che in questo caso è stato creato dopo il `RUN yarn install --production`.

### Docker image: `build`
Una volta definito il Dockerfile e il relativo build context, possiamo finalmente costruire l'immagine tramite il comando:
```bash
docker build [OPTIONS] PATH | URL | -
```
Riprendendo l'esempio precedente:
```bash
docker build -t getting-started .
```
dove `-t` è opzione che permette di assegnare un tag all'immagine (in questo caso `getting-started`) e `.` specifica la directory corrente come build context.

Si può anche specificare eventualmente una versione: `docker build -t getting-started:1.0 .`  

Docker cerca automaticamente un file chiamato `Dockerfile` nella directory indicata come build context, ma si può usare l'opzione `-f` per specificare un nome diverso:
```bash
docker build -f Dockerfile.dev -t getting-started:dev .
```

Attenzione al fatto che **costruire un'immagine non significa avviare un container**

### Docker image: Layers and Storage
Una caratteristica fondamentale delle immagini Docker è che non sono costruite come unico blocco monolitico, ma in una sequenza di **layers**.

I layer sono impilati uno sopra l'altro e tutti **read-only** affinché possano essere condivisi.     
Docker usa un **Union File System** per combinarli in un'unica vista del file system del container --> le applicazioni eseguite nel container non devono conoscere l'organizzazione sottostante dei layer.

<img src="imgs/2_13.png" alt="Docker Image Layers" width="400"/>

Non tutte le istruzioni del Dockerfile introducono o generano nuovi layer del file system:
- `FROM`, `RUN`, `COPY` e `ADD` lo fanno
- `CMD`, `LABEL` invece modificano solo i metadati dell'immagine senza introdurre nuovi layer.

`FROM` in particolare permette di ereditare i layer della parent image.

Oltre ai layer read-only, in realtà ne esiste un altro: il **writable layer** (aka **container layer**) che viene aggiunto automaticamente da Docker ogni volta che viene creato un container a partire da un'immagine.

<img src="imgs/2_14.png" alt="Docker Image Layers" width="400"/>

Il writable layer contiene tutte le modifiche effettuate durante l'esecuzione del container, è specifico e indipendente per ogni container ed è **effimero** --> eliminato quando il container viene rimosso.

Tra i principali vantaggi dell'organizzazione a layer c'è il **layer sharing**: si possono condividere i layer tra immagini e container diversi. 

<img src="imgs/2_15.png" alt="Docker Image Layers" width="400"/>

In figura, supponendo di avere 4 container a partire dalla stessa immagiine, tutti condividono i layer dell'immagine, ma ciascuno ha il proprio writeable layer. La condivisione può avvenire anche tra container di immagini diverse, purché abbiano layer in comune!

Per ottimizzare l'uso delle risorse in storage, Docker usa una strategia **Copy-on-Write**.  
Supponiamo che un container voglia modificare un file presente in uno dei layer read-only dell'immagine --> non può modificare direttamente il file originale, dato che potrebbe essere condiviso con altri container.  
Allora la soluzione è semplicemente **copiarlo nel writable layer del container e modificarlo lì** --> la copia avviene solo quando serve modificare, si evitano quindi duplicazioni inutili.

---

**Vantaggi del Layering**
1. **Efficient layer sharing and reuse**: i layer comuni sono memorizzati solo una volta --> risparmio su disco, banda di rete, riduzione tempi di download delle immagini se i layer necessari sono già presenti localmente
2. **Separation of concerns**: la separazione in layer permette di gestire meglio le diverse componenti dell'immagine e le relative dipendenze
3. **Facilitates software specialization**: si possono costruire immagini specializzate a partire da immagini comuni, aggiungendo solo i componenti necessari. 

Sul terzo punto vedremo le **multi-stage builds** che permettono ad es. di distinguere ambiente di sviluppo e compilazione da quello necessario alla sola esecuzione dell'applicazione.

---

I container sono quindi tipicamente progettati per essere **stateless**, i.e. per non dover conservare uno stato persistente tra un'esecuzione e l'altra, necessario al funzionamento dell'applicazione --> ciò perché il proprio file system è effimero!

I motivi per cui è preferibile avere container stateless sono **più semplice scalabilità** (si possono creare rapidamente nuove repliche senza dover duplicare lo stato interno); **recupero più facile** (in caso di guasto basta creare una nuova istanza senza recuperare uno stato locale); **migrazione più facile** (non si deve trasferire lo stato locale tra host diversi).

Per queste ragioni i dati scritti nel writable layer sono tipicamente pochi.  
I dati che invece devono essere persistenti sono memorizzati nei **Docker volumes**, dove un volume può essere associato anche a più container contemporaneamente.

Chiaramente la persistenza del volume non implica fault tolerance: sono necessari meccanismi di backup/replicazione.

(NB il fatto che il writable layer sia effimero non significa che tutti i dati siano scritti in RAM, ma solo che, una volta chiuso il container, quel layer viene eliminato).

## Docker storage backends
Dobbiamo ora capire come il Docker daemon memorizza concretamente sul disco i layer delle immagini e i writable layer dei container.

Esistono due approcci principali:
- **Containerd image store**: soluzione di default di tipo **content-addressable blob store**, i.e. sistema di memorizzazione per cui i contenuti sono identificati tramite un hash del loro contenuto.  
Il vantaggio è che supporta immagini multi-platform e di funzionalità recenti (es. integrazione con WebAssembly).  
Lo svantaggio è una maggiore occupazione dello spazio su disco, poiché i contenuti sono memorizzati sia come blob che in forma originale.
- **Storage drivers**: approccio legacy dove si usavano dei driver dedicati alla memorizzazione dei layer.  
Tra questi **overlay2**, che opera a lvl di file ed è quella preferita su Linux, Btrfs, ZFS...

Entrambi gli approcci sfruttano meccanismi di **copy-on-write** per *ottimizzare l'uso dello spazio su disco e permettere la condivisione dei layer tra immagini e container diversi*.  

Nonostante questi vantaggi, *il copy-on-write comunque introduce un overhead delle operazioni di scrittura* --> le prestazioni di scrittura del writable layer possono essere inferiori rispetto a quelle ottenute accedendo direttamente al file system nativo --> **è generalmente preferibile utilizzare i volumi per applicazioni che effettuano numerose scritture**.

## Docker containers and registry
Riprendiamo le altre due componenti del paradigma Build, Ship, Run.

Il **Docker container** è la componente **Run** di Docker: un'istanza eseguibile di un'immagine.  
Tramite la CLI o l'API possiamo gestirne il ciclo di vita; avviandolo, fermandolo, spostandolo o rimuovendolo.

Il **Docker registry** è invece la componente **Ship** per la distribuzione delle immagini.  
Si tratta di un'applicazione server-side che può essere pubblica o privata.

### Docker run, stati e transizioni del container
Supponiamo di voler eseguire il comando:
```bash
docker run nginx
```
Se l'immagine `nginx` è già disponibile localmente --> Docker la usa per avviare il container.  
Altrimenti effettua il pull dell'immagine dal registry --> non è sempre necessario eseguire esplicitamente `docker pull` prima del `run`.

---

Un container può attraversare diversi stati nel suo ciclo di vita. Qui di seguito vediamo una rappresentazione semplificata:

<img src="imgs/2_16.png" alt="Docker Container States" width="400"/>

In particolare:
- `docker create` crea un container senza avviarlo
- `docker run` crea e avvia un container
- `docker start` avvia un container precedentemente creato o fermato
- `docker pause` sospende temporaneamente l'esecuzione di un container
- `docker unpause` riprende l'esecuzione di un container sospeso
- `docker stop` invia un segnale di terminazione al container, che può essere intercettato dall'applicazione in esecuzione per effettuare un shutdown ordinato.
- `docker kill` termina forzatamente il container
- `docker rm` rimuove un container fermo

Risulta quindi particolarmente importante la distinzione tra `docker stop` e `docker remove`: quando fermiamo un container tramite `stop` i suoi processi terminano, ma questo continua ad esistere assieme al suo writable layer --> possiamo riavviarlo in un secondo momento tramite `docker start`.

Quando invece si usa `docker rm` allora stiamo eliminando il container assieme al rispettivo writable layer.

Il lifecycle comprende in realtà anche altri stati intermedi come *restarting* (riavvio automatico del container), *removing* (fase di rimozione), *dead* (stato anomalo in cui il container si trova dopo particolari condizioni di errore, ad es. non è stato possibile rimuoverlo).

### Docker commands
Per ottenere info relative all'installazione e configurazione di docker si usa `docker info`. 

Tra le informazioni mostrate ci sono numero di immagini e container, stato dei container (running, paused, stopped), storage driver/backend usato, SO e architettura, quantità di memoria disponibile, info relative al docker registry.

Per visualizzare le immagini presenti localmente `docker images` oppure uguale `docker image ls`.  
Per visualizzare anche le immagini intermedie (i.e. generate durante il processo di build prima di ottenere quella finale) `docker images -a`.

Una **dangling image** è un'immagine priva di tag che non è più utilizzata da alcun container, ma che possono continuare a occupare spazio su disco.  
Per visualizzarle:
```bash
docker images --filter "dangling=true"
```
questo tipo di immagini si può accumulare ad es. quando ricostruiamo ripetutamente un'immagine a partire da un Dockerfile usando lo stesso tag.

In generale `--filter` per filtrare immagini anche in base al nome, tag, digest (sha256)...

Per rimuovere un'immagine `docker rmi imageid` oppure `docker image rm imageid`, dove `imageid` è l'identificativo univoco dell'immagine (hash) o il nome (tag).  
Per rimuovere completamente un'immagine usata da container esistenti bisogna prima rimuovere i container che la utilizzano, anche se sono in stato Exited.

Si possono eliminare le dangling images direttamente con
```bash
docker image prune
```
Per ottenere info dettagliate su un'immagine: `docker inspect imageid` dove il comando restituisce info strutturate come identificativo dell'immagine, layer che la compongono, configurazione, metadati tipo data di creazione...

---

Una volta costruita un'immagine, possiamo istanziare ed eseguire un container tramite `docker run`:
```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARGS]
```
dove `COMMAND` e `ARGS` permettono di specificare il comando da eseguire e i relativi argomenti.

es. riprendendo l'esempio della to-do list Node.js:
```bash
docker run -dp 3000:3000 getting-started
```
avvia un container in background, associando la porta 3000 dell'host alla 3000 del container. 

Tra le principali opzioni di `docker run`:
- `--name` assegna un nome al container 
- `-d` *detatched mode* esegue il container in background
- `-i` *interactive mode* mantiene aperto lo standard input del container
- `-t` alloca uno pseudo-terminal per il container (TTY)
- `--expose` dichiara una porta interna del container da esporre all'esterno (non pubblica automaticamente la porta sull'host)
- `-p` *publish*: associa una porta dell'host a una porta del container 
- `-v` collega un volume o una dir dell'host al container
- `-e` imposta variabili d'ambiente
- `--rm` rimuove automaticamente il container quando termina l'esecuzione
- `--restart` definisce una politica di riavvio automatico

Alcune di queste opzioni meritano un approfondimento:  

**Detached vs. Interactive mode**: con `-d`, eseguendo il container in bg, si mantiene libero il terminale dell'host --> è particolarmente utile per applicazioni server che devono rimanere continuamente in esecuzione.

Le opzioni `-i` e `-t` invece vengono frequentemente usate insieme (`-it`): es. `docker run -it ubuntu /bin/bash` avvia un container ubuntu e apre una shell interattiva al suo interno.  
Il punto di `-t` è che con lo pseudo-terminale possiamo gestire funzionalità tipiche del terminale (es. con solo `-i` non visualizzeremmo il prompt, non avremmo il solito comportamento con TAB etc...)

**Environment variables**: possiamo impostare le variabili d'ambiente in due momenti diversi:
- **Build time** tramite l'istruzione `ENV` nel Dockerfile facciamo sì che le variabili siano disponibili anche nei container derivati dall'immagine
- **Runtime** tramite l'opzione `-e` di `docker run`

**Automatic Removal**: normalmente, come detto, se il container termina passa allo stato `exited` continuando però ad esistere. Con `--rm` possiamo richiedere la sua rimozione automatica al termine dell'esecuzione.  
Particolarmente utile quindi per container usati per operazioni temporanee

**Restart policy**: meccanismo utile per la **fault tolerance**: l'opzione `--restart` consente di specificare una politica di riavvio automatico del container, in particolare:
- `always` fa sì che il container venga riavviato automaticamente se termina, indipendentemente dal codice di uscita
- `on-failure` riavvia il container solo se termina con un codice di errore (diverso da 0)

---

Riprendiamo i comandi legati al ciclo di vita del container:
- `docker ps` elenca i container attivi
- `docker ps -a` elenca anche i container terminati (Exited)
- `docker stop containerid` ferma un container attivo
- `docker start containerid` riavvia un container fermo
- `docker kill containerid` termina forzatamente un container attivo
- `docker rm containerid` rimuove un container fermo

`docker kill` può essere utile in particolare durante lo svolgimento dei progetti per simulare il fallimento di un componente dell'applicazione e verificare la capacità del sistema di reagire al guasto (*fault injection*).

Per arrestare tutti i container attivi `docker stop $(docker ps -q)`, per arrestare e rimuovere tutti i container `docker rm -f $(docker ps -aq)`.  
L'opzione `-q` restituisce solo gli identificativi dei container, senza ulteriori dettagli, mentre `$(...)` permette di usare l'output di un comando come input di un altro.  
Il secondo comando è da usare con cautela dato che elimina tutti i container dell'host e i rispettivi writable layer.

---

`docker exec` permette di eseguire un comando all'interno di un container già in esecuzione:
```bash
docker exec [OPTIONS] CONTAINER [COMMAND] [ARGS]
```
un uso molto frequente è l'avvio di una shell interattiva: `docker exec -it mycontainer /bin/bash`.

La differenza rispetto a `docker run` è che qui il container è già in esecuzione, mentre con `docker run` lo si crea e avvia ex-novo.

---

Per ottenere info dettagliate su un container `docker inspect containerid` (come per le immagini) --> visualizziamo info legate alla configurazione, rete, volumi e stato del container.

Per visualizzare i log del container `docker logs containerid`

Il comando `docker cp` serve a copiare file tra host e container.  
Dal container all'host: `docker cp containerid:path localpath` (sorgente == container, destinazione localpath == host).  
Dall'host al container: `docker cp localpath containerid:path` (sorgente == localpath dell'host, destinazione == path del container).

A differenza del `COPY` nel Dockerfile, questo comando agisce sul file system di un container già esistente (non durante la costruzione dell'immagine).

### Docker networking
I container devono poter comunicare sia con sistemi esterni (**external communication**) che con altri container (**internal communication**).

Come anticipato, con l'opzione `-p` (*publish*) di `docker run` possiamo associare una porta dell'host ad una interna del container, sintassi `-p hostPort:containerPort`.  
es. `docker run -d -p 8080:80 nginx` --> le richieste indirizzate alla porta 8080 dell'host vengono inoltrate alla porta 80 del container, sul quale è in ascolto il web server Nginx.

Più container possono usare la stessa porta interna, grazie all'isolamento fornito dai *network namespaces*. 

Pubblicare le porte di un container può rappresentare un **security issue** in quanto rende i servizi accessibili anche dall'esterno dell'host --> si può limitare l'accesso alla sola macchina host tramite binding all'indirizzo di loopback `127.0.0.1.` (`docker run -d -p 127.0.0.1:8080:80 nginx`)

Si ribadisce la differenza tra `EXPOSE` e `-p`: la prima dichiara una porta usata dal container, e si può definire nel Dockerfile oppure tramite `--expose` di `docker run` --> **non effettua port mapping**. La seconda è quella che effettivamente pubblica la porta del container sull'host, e avviene solo in `docker run`.

---

**Docker gestisce dinamicamente l'assegnazione degli IP ai container**, in particolare il Docker daemon si occupa di:
- gestire le subnet delle reti Docker
- assegnare gli IP ai container

Di default, *l'hostname del container corrisponde al suo container ID*, possiamo modificarlo con `docker run --hostname myhost ubuntu` (diverso da `--name`, che invece assegna un nome al container per poterlo identificare più facilmente).

---

Il networking di Docker è **pluggable**, ossia supporta diversi driver di rete, ognuno dei quali implementa un diverso comportamento di rete. Ci si concentra su due driver principali: **bridge** e **host**.

Il driver `bridge` è il **driver di rete di default** usato da Docker se non viene specificata rete diversa: si usa quando **si vuole consentire la comunicazione tra container in esecuzione sullo stesso host**.  
Implementa un **software bridge**, i.e. un dispositivo di rete virtuale che permette di collegare i container appartenenti alla stessa rete --> container su software bridge diversi sono normalmente isolati, container nello stesso bridge possono comunicare tra loro.  

Questi meccanismi sono implementati tramite il **network namespace** del kernel Linux, che consente di fornire ai container una propria vista delle risorse di rete.  
Vedremo come Docker Compose crei automaticamente un bridge network per consentire la comunicazione tra container di un'applicazione multi-container.

Il driver `host` rimuove l'isolamento di rete tra container e host --> il container usa direttamente il network stack dell'host, non gli viene quindi assegnato un IP privato e indipendente. 

<img src="imgs/2_17.png" alt="Docker Networking" width="400"/>

### Docker volumes
Abbiamo visto come il writable layer di un container sia **effimero** --> i **Docker Volumes** sono il meccanismo principalmente usato per memorizzare in modo persistente i dati generati/utilizzati dai container.

I dati sopravvivono quindi al ciclo di vita del container, il volume non aumenta la dimensione dell'immagine e più container possono usare lo stesso volume.  

Per gestire i volumi, Docker crea delle dir all'interno della propria directory storage sull'host, percorso Linux standard `/var/lib/docker/volumes/`.  
Quando si collega un named volume a un container *se il volume non esiste Docker lo crea*, altrimenti usa quello esistente.

Il *mount point* è il percorso nel container tramite cui questo può accedere al volume, esterno al writable layer del container.

<img src="imgs/2_18.png" alt="Docker Volumes" width="400"/>

Per collegare un volume a un container si usa l'opzione `-v` o `--volume` di `docker run`:
```bash
docker run -v source:destination:[options] imageid
```
es. `docker run -v myvol:/data myapp` dove `myvol` è il nome del volume e `/data` è il mount point nel container. 

Si può anche montare il volume in modalità *read-only* tramite l'opzione `:ro` (es. `docker run -v myvol:/data:ro myapp`).

Per gestire i volumi:
- `docker volume create myvol` crea un named volume
- `docker volume ls` elenca i volumi esistenti
- `docker volume inspect myvol` mostra info dettagliate sul volume 
- `docker volume rm myvol` rimuove un volume (solo se non è in uso da alcun container)

Si può dichiarare il mount point di un volume anche nel Dockerfile tramite l'istruzione `VOLUME ["/data"]` --> stiamo specificando il percorso interno al container destinato allo storage persistente --> il nome del volume/percorso specifico sull'host sarà stabilito all'avvio del container.

Si può usare `docker cp` anche per trasferire dati in un mounted volume `docker cp ./dataset.csv mycontainer:/data/dataset.csv` --> se `/data` è il mount point di un volume, il file `dataset.csv` sarà copiato nel volume invece che nel writable layer del container.

---

Vediamo un esempio pratico di aggiunta di un volume all'applicazione Node.js della to-do list. L'applicazione usa SQLite e memorizza i dati nel file `/etc/todos/todo.db` --> senza un volume, rimuovendo il container perderemmo tutti i dati della to-do list.

Riscriviamo quindi il Dockerfile come segue:
```Dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN yarn install --production
COPY . .
ENV SQLITE_DB_LOCATION=/etc/todos/todo.db
RUN mkdir -p /etc/todos
VOLUME ["/etc/todos"]
EXPOSE 3000
CMD ["node", "src/index.js"]
```
Ciò che è cambiato rispetto al Dockerfile precedente:
- `ENV SQLITE_DB_LOCATION=/etc/todos/todo.db` imposta la variabile d'ambiente che indica il percorso del database SQLite
- `RUN mkdir -p /etc/todos` crea la directory `/etc/todos` che rappresenta il mount point del volume
- `VOLUME ["/etc/todos"]` dichiara il mount point del volume all'interno del container

Si costruisce poi l'immagine con il comando:
```bash
docker build -t getting-started-vol -f Dockerfile.vol .
```
per poi avviare il container associandogli un named volume:
```bash
docker run -dp 3000:3000 -v todo-data:/etc/todos getting-started-vol
``` 
Un aspetto importante che lega i **volumi** ad **architetture a microservizi** è il seguente: se ogni replica di un microservizio conserva il proprio stato internamente, diventa complesso gestire la consistenza dei dati.  
Al contrario, se lo stato è memorizzato esternamente --> possiamo replicare i container facendo in modo che accedano allo stesso storage, semplificando lo **scaling** dei microservizi (chiaramente però tocca gestire concorrenza)

**Vantaggi dell'uso dei volumi**:
- *Fully managed by Docker*
- *Easy to backup or migrate*: i dati possono essere copiati e trasferiti separatamente dal container
- *Gestibili tramite comandi e API*
- *Supporto su Windows e Linux*
- *Uno stesso volume può essere usato da più container contemporaneamente*
- *Possibilità di memorizzare i contenuti cifrandoli*
- **Adatti a workload ad alta inensità di scrittura**, in quanto come detto i volumi sono più performanti del writable layer del container (es. database, logging...)

*esempi di uso dei volumi: un dataset per il training di un modello, che non conviene incorporare nell'immagine; i dati persistenti di un database, i file di log che vogliamo conservare anche post-rimozione del container...*

### Docker Hands-on
Vediamo qualche esempio pratico.  

es. 1  
`docker run hello-world` --> Docker verifica se l'immagine è disponibile localmente, in caso contrario la scarica dal Docker Hub, crea il container ed esegue il comando previsto dall'immagine.  
Il programma si limita a stampare un msg --> il container termina immediatamente, con `docker ps` non lo vediamo, con `docker ps -a` lo vediamo in stato `exited`.

Se poi si vuole rimuovere l'immagine `hello-world` basta usare `docker rmi hello-world`, *solo dopo che il container ad essa associato è stato rimosso* (`docker rm containerid`).


es. 2  
`docker run apline /bin/echo "hello world"` --> stavolta usiamo Alpine Linux (una distro particolarmente leggera) e specifichiamo il comando da eseguire all'interno del container.

**Hands-on networking**: qui un esempio che mostra la comunicazione tra container.

Si esegue un web server nginx creando un container dall'immagine `nginx`, cone nome web, in modalità detached e associando la porta 80 dell'host all'80 del container:
```bash
docker run -dp 80:80 --name web nginx
```
Aprendo nel browser `http://localhost:80` vedremo quindi la pagina di default del web server Nginx.

---

Creiamo a questo punto una **custom bridge network** tramite cui due container potranno comunicare tra loro:
```bash
docker network create -d bridge my_net
```
--> abbiamo creato la rete virtuale `my_net` usando il bridge network driver.  
Avviamo poi il container `web` collegandolo a questa rete:
```bash
docker run -dp 80:80 --name web --network=my_net nginx
```
Avviamo ora un secondo container, stavolta in modalità interattiva per eseguire comandi al suo interno
```bash
docker run -it --network=my_net --name web_test busybox
```
dove `busybox` è un'immagine Linux minimale che contiene strumenti di base. 

Dalla shell del container BusyBox a questo punto eseguiamo `wget -O http://web:80/`, che invia una richiesta HTTP al container `web` nginx e stampa sul terminale la risposta ricevuta.  
La cosa fondamentale è che **non abbiamo avuto bisogno di conoscere l'IP del container nginx, abbiamo invece usato direttamente il suo nome `web`** grazie all'uso di un bridge condiviso.

<img src="imgs/2_19.png" alt="Docker Networking Hands-on" width="400"/>

---

**Hands-on Dockerfile**: costruiamo un'immagine contenente un web server Apache con una semplice pagina HTML.
```Dockerfile
FROM ubuntu:22.04

# Install dependencies
RUN apt-get update -y && \
    apt-get install -y apache2 && \
    apt-get clean

# Add simple web page
RUN echo "Hello World!" > /var/www/html/index.html

EXPOSE 80

CMD ["apache2ctl", "-D", "FOREGROUND"]
```
Il Dockerfile fa quindi quanto segue:
1. usa Ubuntu come base image
2. aggiorna gli indici dei pacchetti e installa Apache
3. crea pagina HTML minimale
4. dichiara la porta 80 come porta di rete del container
5. avvia Apache all'esecuzione del container

A questo punto costruiamo l'immagine:
```bash
docker build -t apache .
```
e avviamo il container
```bash 
docker run -d --name hello-apache -p 8080:80 apache
```
possiamo così accedere alla porta tramite `localhost:8080` e visualizzare la pagina HTML.

Un dettaglio interessante nel Dockerfile è che in `CMD ["apache2ctl", "-D", "FOREGROUND"]` Apache viene avviato in foreground dentro il container, nonostante il container in sé venga avviato in detached mode rispetto al terminale dell'host --> quando il processo principale del container termina, il container stesso termina.    
Non è una contraddizione perché il punto di vista del container e dell'host sono diversi. 

Altra caratteristica è l'**ottimizzazione dell'immagine**:
```Dockerfile
RUN apt-get update -y && \
    apt-get install -y apache2 && \
    apt-get clean
```
Invece di usare tre istruzioni `RUN` separate, qui sono combinate in una sola tramite l'uso di `&&`. Se avessimo usato un `RUN` per istruzione, avremmo generato tre layer separati --> l'immagine finale sarebbe stata più grande e meno efficiente.

<img src="imgs/2_20.png" alt="Dockerfile Hands-on" width="400"/>

L'ottimizzazione è particolarmente utile quando si creano dei file temporanei durante la build dell'immagine, che non vogliamo siano presenti nell'immagine finale e quindi rimuoviamo dentro la stessa istruzione `RUN` che li ha creati (ricordiamo infatti che i layer delle immagini sono read-only --> se eliminiamo un file in un layer successivo, la sua copia originale sul layer precedente resta lì...)

In questo senso un'ulteriore ottimizzazione è la seguente:
```Dockerfile
RUN apt-get update -y && \
    apt-get install -y --no-install-recommends apache2 && \
    rm -rf /var/lib/apt/lists/*
```
dove in particolare:
- `--no-install-recommends` evita di installare pacchetti aggiuntivi non strettamente necessari
- `rm -rf /var/lib/apt/lists/*` rimuove gli indici dei pacchetti, che non sono infatti più necessari durante l'esecuzione dell'applicazione

In questo modo possiamo ridurre la dimensione finale dell'immagine.

---

**Hands-on Docker volumes**: dimostriamo la persistenza dei dati tramite un volume Docker.

Creiamo il volume con `docker volume create myvol`, avviamo poi il container
```bash
docker run -d --name devtest -p 8080:80 
  -v my-vol:/usr/share/nginx/html nginx:alpine
```
dove il volume `my-vol` è montato nella dir usata da nginx per memorizzare le pagine web.  
Modifichiamo a questo punto la pagina web, scrivendo il file direttamente nel volume:
```bash
docker exec devtest sh -c 
  'echo "Hello from my-vol" > /usr/share/nginx/html/index.html'
```
Rimuoviamo poi il container con `docker rm -f devtest` e creiamo un nuovo container collegato allo stesso volume:
```bash
docker run -d --name devtest2 -p 8080:80 
  -v my-vol:/usr/share/nginx/html nginx:alpine
```
Il nuovo container visualizzerà la pagina modificata, dimostrando che i dati sono persistenti nel volume anche dopo la rimozione del container --> **il ciclo di vita del volume è indipendente da quello dei container**.

## Docker image optimization
Un aspetto importante nella costruzione di immagini Docker è il cercare di ridurne le dimensioni, in quanto:
- **Reduced image size and disk usage**
- **Faster image transfer, deployment and startup**
- **Improved security**: meno software installato significa meno superficie di attacco
- maggiore efficienza durante le fasi del ciclo di vita del software (CI/CD)

---

Esistono diverse tecniche per ottimizzare le immagini Docker.

**Usare una immagine base minimale o distroless**: la prima tecnica consiste nell'usare immagini di partenza di dimensioni contenute.  
Esempi di immagini **minimal** sono `alpine`, `minideb`... in alternativa altrimenti si possono usare delle immaingi **distroless**.

Le immagini distroless contengono solo l'applicazione e le dipendenze necessarie per eseguirla, senza includere strumenti tipicamente presenti in una distro Linux completa (in particolare non hanno *shell*, *package managers* e altre utility generiche di sistema...).

I vantaggi delle distroless sono una dimensione ridotta, ergo minore superficie d'attacco e maggiore difficoltà per un'attaccante di manomettere l'ambiente.  
Lo svantaggio principale è una minore flessibilità (es. debugging, non possiamo accedere a una shell interna al container...)

<img src="imgs/2_21.png" alt="Docker Distroless" width="400"/>

---

**Minimizzare il numero di layer per immagine**: già visto nell'esempio hands-on con Apache.  
L'obiettivo qui è evitare layer non necessari tramite:
- combinazione di comandi correlati in una singola istruzione `RUN`, via `&&` 
- la rimozione di istruzioni `COPY`, `ADD` o `RUN` superflue

---

**Multistage builds**.  
Le **multistage builds** consentono di *separare l'ambiente necessario per la costruzione di un'applicazione da quello necessario alla sua esecuzione*.

Supponiamo di avere un'applicazione scritta in linguaggio compilato, come Go. Durante la compilazione abbiamo bisogno del codice sorgente, del compilatore e di eventuali dipendenze di sviluppo. Una volta ottenuto l'eseguibile però **non abbiamo necessariamente bisogno di conservare tutti questi strumenti nell'immagine finale**.

Quindi ciò che si fa è dividere il Dockerfile in più **build stages**:

<img src="imgs/2_22.png" alt="Docker Multistage Builds" width="400"/>

Per capire meglio vediamo proprio un esempio applicativo con il seguente Dockerfile:
```Dockerfile
# Build stage
FROM golang:1.21 AS builder

WORKDIR /app
COPY . .

RUN go mod init myapp
RUN go mod tidy
RUN go build -o myapp

# Final stage
FROM alpine:3.20

COPY --from=builder /app/myapp /usr/local/bin/myapp

CMD ["myapp"]
```
Allora nel **build stage** si usa un'immagine contenente l'ambiente di sviluppo Go che chiamiamo `builder` ( `FROM golang:1.21 AS builder` ). Si copia poi il codice sorgente e si eseguono i comandi di inizializzazione, risoluzione delle dipendenze (`go mod init`, `go mod tidy`) e compilazione (`go build -o myapp`).

Si inizia il **final stage** usando un'immagine base molto più leggera (`FROM alpine:3.20`). L'istruzione fondamentale qui è:
```Dockerfile
COPY --from=builder /app/myapp /usr/local/bin/myapp
```
infatti attraverso `--from=builder` stiamo specificando che il file da copiare **non viene dal build context dell'host**, ma dal file system del precedente build stage `builder`.  
Si definisce infine il comando da eseguire all'avvio del container (`CMD ["myapp"]`).

Si ottiene così un'immagine finale che non contiene il compilatore Go, il codice sorgente e gli strumenti di sviluppo, ma solo l'eseguibile e l'ambiente necessario a runtime.

---

**Expolit layer caching**: durante la costruzione di un'immagine, Docker può riusare i risultati delle istruzioni già eseguite tramite una **build cache** --> l'ordine delle istruzioni nel Dockerfile è quindi importante per ottimizzare la build.

Se cambia un'istruzione --> Docker normalmente deve rieseguire anche tutte le istruzioni successive che dipendono da essa.  
Per questi motivi l'idea di ottimizzazione è **collocare all'inizio (prima di `COPY`) le istruzioni che cambiano raramente** e invece alla fine quelle che cambiano più frequentemente (es. le dipendenze di un'applicazione cambiano meno spesso del codice sorgente).

<img src="imgs/2_23.png" alt="Docker Build Cache" width="400"/>

<img src="imgs/2_24.png" alt="Docker Build Cache" width="400"/>

---

**Usare il file `.dockerignore`**: si tratta di un file che consente di specificare quali file e dir escludere dal build context

Ciò permette di ridurre la quantità di dati trasferiti durante la build, evitare di inserire file inutili nell'immagine, evitare modifiche a file irrilevanti che invalidino inutilmente la cache.

File tipicamente esclusi: `node_modules`, `.git`, `*.log`, `__pycache__`...

---

**Keep application data in a volume**: si evita di memorizzare grandi quantità di dati direttamente nelle immagini del container.  
Ad es. invece di incorporare nell'immagine un grande dataset necessario ad addestrare un modello di ML, possiamo memorizzarlo in un volume --> in questo modo si riduce la dimensione dell'immagine e si può condividere i dati tra container diversi.

<img src="imgs/2_25.png" alt="Docker Volumes for Data" width="400"/>

## Docker: sizing containers
Abbiamo finora visto come Docker usa i meccanismi offerti nativamente da Linux per implementare l'isolamento dei container (i **namespaces**).  
Vediamo ora come Docker sfrutta l'altro meccanismo fondamentale studiato: i **cgroups**.

**Di default, i container non hanno alcun limite alle risorse** --> se non li specifichiamo, un container può usare tutta la CPU, memoria e altre risorse che il SO gli consente di usare --> ciò è problematico se si hanno più container in esecuzione sullo stesso host.

Docker permette di configurare dei limiti attraverso apposite opzioni del comando `docker run`, implementate usando i meccanismi dei cgroups del kernel Linux.

### Docker sizing memory
Limitare la quantità di RAM utilizzabile da un container è importante per evitare situzioni di **out-of-memory** (**OOM**), che può portare il kerner a terminare dei processi per liberare risorse.

Docker configura il proprio daemon in modo da renderlo meno probabile candidato alla terminazione rispetto ai processi dei container, tramite un suo OOM score.

Si possono imporre due tipi di vincoli sulla memoria:
- **hard limit** se si stabilisce un limite massimo assoluto sulla quantità di memoria che un container può usare.  
Viene specificato con `--memory` (es. `docker run --memory 512m myapp` limita il container a 512 MB di RAM).
- **soft limit** se si stabilisce invece un vincolo meno rigido, che può esser superato se ci sono risorse disponibili sufficienti. Si specifica tramite `--memory-reservation`.  
Il soft limit ha senso quando il sistema rileva una scarsa disponibilità di memoria o si trova in una situazione di memory contention.

es. 
```bash
docker run -it --memory-reservation=256m --memory=512m ubuntu /bin/bash
```
in questo caso si ha un soft limit di 256 MB e un hard limit di 512 MB.

### Docker sizing CPU
Quattro principali opzioni per limitare l'uso della CPU da parte di un container:
- `--cpus` consente di imporre un hard limit alla quantità di CPU utilizzabile dal container  
es. `docker run -it --cpus=2 alpine /bin/sh` ci dice che il container può usare complessivamente una quantità di tempo di CPU equivalente a 2 CPU complete (oppure `--cpus=.5` per metà CPU)
- `--cpu-quota` specifica la massima quantità di tempo di CPU utilizzabile durante un intervallo, specificato da `--cpu-period`.  
es. `docker run -it --cpu-period=100000 --cpu-quota=50000 alpine bin/sh` ci dice che il container può usare al massimo 50.000 microsecondi di CPU ogni 100.000 microsecondi (50% della CPU)
- `--cpuset-cpus` permette di specificare **su quali** CPU o core logici dell'host possono essere eseguiti i processi del container (es. `--cpuset-cpus="0,1"` limita il container ai core 0 e 1)
- `--cpu-shares` permette di specificare un **peso relativo di CPU** al container, che serve a determinare la priorità di accesso alla CPU rispetto ad altri container in esecuzione sullo stesso host.

### Resizing containers
Analogamente a quanto visto con le VM, anche i container possono essere ridimensionati dinamicamente --> il **container resizing** permette di modificare i limiti relativi a risorse hardware come CPU e memoria anche **mentre il container è in esecuzione**, senza quindi necessità di arrestarlo e ricrearlo --> si parla di **dynamic vertical scaling**.

Per effettuare tale operazione si usa il comando:
```bash
docker update [OPTIONS] CONTAINER [CONTAINER...]
```
es. `docker update --cpu-shares 512 containerID` modifica il peso relativo di CPU del container in esecuzione.  

Si possono anche modificare contemporaneamente più parametri:
```bash
docker update --cpu-shares 512 -m 300M --memory-swap 300M containerID
```
aggiorna il peso relativo di CPU, il limite di memoria e il limite combinato di memoria + swap del container.

Il resizing non è supportato su Windows.

---

**Altri esempi pratici**

Riprendiamo l'esempio dell'applicazione di Node.js, ricordiamo la distinzione fondamentale tra:
- **esporre una porta** == dichiarare tramite `EXPOSE` nel Dockerfile la porta usata dall'applicazione
- **pubblicare una porta**: rendere accessibile la porta del container mediante una porta dell'host, si usa l'opzione `-p` di `docker run`

Una volta avviato il container, si può accedere al suo interno tramite `docker exec -it containerID /bin/sh`.  
In questo caso si usa `sh` invece che `bash` perché l'immagine di base usa Alpine Linux, che essendo distro minimale non contiene bash.

La shell viene aperta nella working directory definita nel Dockerfile (in questo caso `/app`).  
Si può anche eseguire un singolo comando nel container senza aprire una shell interattiva:
```bash
docker exec containerID ls -la
```
Si ricorda inoltre che un container può esser identificato tramite ID oppure il suo nome, che se non è specificato in fase di creazione (`docker run`) viene generato automaticamente da Docker.

**Esempio pratico di Multistage build**: si mostra concretamente il vantaggio delle **multistage builds**, confrontando due immagini che permettono di eseguire la stessa applicazione scritta in Go.

**Single stage build**: si usa un'unica immagine nella quale
1. si copia il codice sorgente
2. si installano le dipendenze necessarie 
3. si compila il codice
4. si esegue l'applicazione

In questo modo l'immagine finale contiene anche il codice sorgente, il compilatore e gli strumenti necessari in fase di build ma non più utili durante l'esecuzione.

**Multistage build**: si usano due stage
- **Build stage** che contine quanto di necessario per compilare l'applicazione e ottenere l'eseguibile
- **Production stage** che parte da un'immagine minimale, tipo Alpine, e copia dal primo stage solo l'eseguibile necessario

Il risultato dal punto di vista dell'esecuzione dell'applicazione è lo stesso ma l'immagine finale ottenuta tramite multistage build è significativamente più leggera.  

<img src="imgs/2_26.png" alt="Docker Multistage Build Hands-on" width="400"/>

---

Altro esempio: persistenza dei dati con SQLite, un DB embedded che memorizza i dati in un file `/etc/todos/todo.db`.

Se il file è memorizzato nel writable layer del container --> rimuovendo il container si perdono i dati.

Per rendere persistente lo stato dell'applicazione si può quindi usare un volume, il Dockerfile modificato è il seguente:
```Dockerfile
FROM node:24-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN yarn install --production
COPY . .

ENV SQLITE_DB_LOCATION=/etc/todos/todo.db
RUN mkdir -p /etc/todos
VOLUME ["/etc/todos"]

EXPOSE 3000
CMD ["node", "src/index.js"]
```
per cui si specifica la posizione tramite una variabile d'ambiente, si crea la dir `/etc/todos` e si dichiara come mount point del volume.

## Docker live migration
Analogamente a quanto visto per le VM, anche i container possono esser migrati da un host sorgente a uno destinazione.  
L'obiettivo della **live migration** è trasferire un container in esecuzione preservandone però lo stato e minimizzando il downtime dell'applicazione.

Lo stato a runtime di un container è costituito da elementi come *albero dei processi*, *CPU state*, *memoria*, *file aperti e socket usate dai processi*, **contesto di isolamento per namespaces e cgroups**...  
Per questo non è sufficiente trasferire l'immagine Docker.

Come nel caso delle VM, la migrazione presenta tre operazioni fondamentali:
1. **Checkpoint** == salvataggio dello stato del container sull'host sorgente
2. **Transfer** == trasferimento dello stato verso l'host di destinazione
3. **Restore** == ripristino dello stato e ripresa dell'esecuzione del container sull'host di destinazione

L'approccio più semplice prevede di congelare (*freeze*) l'applicazione durante l'intero processo di trasferimento, ma ciò comporta un downtime significativo.

Per ridurlo si possono usare due degli approcci già visti per le VM:
- **Pre-copy** == si trasferisce gran parte dello stato prima di sospendere definitivamente l'esecuzione del container
- **Post-copy** == si riprende l'esecuzione sull'host prima che tutta la memoria sia stata trasferita

Oltre allo stato a runtime, bisogna rendere disponibili altri tre elementi importanti all'host di destinazione:
1. l'**immagine** da cui è stato istanziato il container, le soluzioni per renderla disponibile possono essere
    - fare nuovamente il pull dell'immagine dal registry
    - trasferire direttamente l'immagine
    - usare uno storage condiviso che la renda accessibile a entrambi gli host
2. i **volumi**: se questi si trovano su uno **shared storage** non è necessario trasferirli, se invece si trovano sullo storage locale dell'host sorgente devono essere copiati sull'host di destinazione
3. **network**: è necessario gestire la configurazione di rete del container migrato, cercando di preservare **lo stesso IP** e le **connessioni di rete già stabilite, quando possibile**.

---

A differenza delle live migration delle VM i container engine visti finora non supportano un meccanismo completo e automatico di live migration.  

Esiste tuttavia uno strumento Linux chiamato **CRIU (Checkpoint/Restore In Userspace)** che permette di congelare un process tree, salvarne lo stato e ripristinarlo successivamente anche su un altro host compatibile.  
Quindi CRIU nato come strumento di checkpoint/restore di processi Linux in generale --> può essere usato anche per implementare la live migration dei container.

CRIU è usato da runc, Podman e LXC, ed è anche supportato da Docker anche se ancora solo sperimentalmente.  

Con CRIU il **checkpoint** significa congelare il container dell'host sorgente, salvando lo stato in alcuni file, mentre i **transfer e restore** consistono nel trasferire questi file a destinazione per poi ripristinare il container.

CRIU supporta principalmente approccio pre-copy e, per ridurre il downtime, mette a disposizione:
- *pre-dump*: permette di trasferire anticipatamente le pagine di memoria mentre l'applicazione è ancora in esecuzione
- page server per facilitare il trasferimento delle pagine di memoria
- *final dump*: si congela il container definitivamente e viene salvato lo stato rimanente

## Multi-architecture images
Una caratteristica dei container è la **dipendenza dall'architettura host**: a differenza infatti delle VM dove l'hardware era virtualizzato, qui il container condivide il kerner dell'host e usa direttamente la sua CPU.

Un'immagine costruita per una certa piattaforma non è detto che quindi sia eseguibile su un'altra senza opportuni meccanismi di adattamento/emulazione (es. `linux/amd64` vs `linux/arm64`).

Una **multi-platform image** è identificata da un unico tag che punta a un indice di immagini, detto **image index** (aka *manifest list*) contenente un'immagine per ciascuna piattaforma supportata.

<img src="imgs/2_27.png" alt="Docker Multi-arch Images" width="400"/>

Al pull dell'immagine, Docker seleziona automaticamente e scarica solo la variante corrispondente all'architettura dell'host.

Per costruire immagini multipiattaforma si usa `docker buildx`, uno strumento di build più avanzato.

## Container security
L'uso dei container introduce diverse possibili superfici di attacco, anche per via del fatto che i container condividono il kernel del SO host. Gli attacchi possono avvenire:
- da un'app verso il container in cui è eseguita
- da un container verso l'host
- da un container verso un altro container (sullo stesso host o su host diversi)
- dall'host al container

<img src="imgs/2_28.png" alt="Docker Security" width="400"/>

Tra le origini degli attacchi: *codice applicativo vulnerabile o vulnerabilità nelle librerie/dipendenze usate dall'app*; *l'uso di immagini malevole o vulnerabili*; *vulnerabilità nel container runtime o nel kernel condiviso*, *misconfiguration* (quindi configurazione sbagliata dell'ambiente di esecuzione, come container con privilegi eccessivi, esposizione non sicura delle API del daemon Docker, assegnazione di risorse non necessarie..)

Tre principali tipi di attacco:
1. **Privilege escalation** per cui l'attaccante cerca di acquisire privilegi maggiori nel container (come quelli di root)
2. **Container escape** oer cui l'attaccante cerca di superare i meccanismi di isolamento del container per accedere all'host (sfrutta ad es. vulnerabilità del runtime, del kernel o configurazioni errate)
3. **Movimento laterale** per cui l'attaccante cerca di spostarsi verso altri container (es. tramite host compromesso o una rete condivisa)

---

**Alcuni strumenti utili per il progetto** (non studiarli per l'esame):

<img src="imgs/2_29.png" alt="Docker Security Tools" width="400"/>

Si evidenzia soprattutto cAdvisor per monitorare l'uso della CPU, memoria e altre risorse.

