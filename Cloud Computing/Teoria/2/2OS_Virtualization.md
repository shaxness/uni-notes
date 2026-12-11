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

Il nome atteso del Dockerfile è `Dockerfile`, ma si può usare l'opzione `-f` per specificare un nome diverso:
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
