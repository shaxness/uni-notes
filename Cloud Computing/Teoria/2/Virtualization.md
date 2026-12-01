La **virtualizzazione** è una tecnica che introduce un livello di astrazione (*virtualization layer*) attraverso cui vengono nascosti i dettagli implementativi delle risorse hardware/software del sistema.

L'obiettivo principale è **fornire una vista logica delle risorse computazionali diversa dalla loro effettiva implementazione fisica** 

<img src="imgs/1_1.png" alt="Virtualization Layer" width="400"/>

La virtualizzazione può riguardare diversi tipi di risorse, noi ci focalizzeremo sulla prima:
- **System Virtualization** == virtualizzazione delle risorse hardware e software (es. VM, container, unikernels..)
- Storage Virtualization == astrazione delle risorse di memorizzazione (es. SAN, virtual disks..)
- Network Virtualization == astrazione delle risorse di rete (es. VLAN, VPN..)
- Data Center Virtualization == astrazione dell'intera infrastruttura del data center --> Software-Defined Data Center (SDDC)

---

In un'architettura di virtualizzazione distinguiamo tre componenti fondamentali:
1. **Guest** == l'ambiente virtualizzato: interagisce con il virtualization layer anziché direttamente con le risorse fisiche dell'host
2. **Host** == è il sistema fisico che mette a disposizione le risorse hardware e software da virtualizzare
3. **Virtualization Layer** == livello intermedio responsabile della creazione e gestione degli ambienti virtualizzati

Il Virtualization Layer gestisce le risorse fornite dall'host, allocandole ai differenti ambienti virtualizzati (guests), garantendo isolamento logico tra di essi e mediando l'interazione tra i guests e l'host.  
Il grado di isolamento ottenuto dipende dalla specifica tecnologia utilizziata

<img src="imgs/1_2.png" alt="Virtualization Layer" width="400"/>

**Tassonomia delle tecniche di virtualizzazione**

In generale si possono classificare le tecniche di virtualizzazione tra virtualizzazione dell'ambiente di esecuzione (**Execution Environment Virtualization**) e virtualizzazione dell'infrastruttura (**Infrastructure Virtualization**).

<img src="imgs/1_3.png" alt="Virtualization Layer" width="400"/>

La virtualizzazione dell'ambiente di esecuzione è quella più antica, diffusa e studiata. Al suo interno si distinguono:
- **System-Level virtualization** == virtualizzazione a livello di sistema computazinale (quindi si comprende la virtualizzazione delle risorse hardware tipo CPU, memoria, dispositivi I/O etc..): comprende **full virtualization**, **paravirtualization**, **hybrid virtualization** e *nested virtualization*.
- **OS-level virtualization** == virtualizzazione a livello di sistema operativo mediante **container**
- **Lightweight virtualization** == soluzioni che vogliono ridurre la quantità di risorse necessarie per realizzare un ambiente virtualizzato, come MicroVMs, Unikernels, WebAssembly...

Per quel che riguarda la *nested virtualization*, questa indica il fatto che si può virtualizzare all'interno di un ambiente già virtualizzato, ad es. creare container in una VM, oppure creare una VM all'interno di un'altra VM...

<img src="imgs/1_4.png" alt="Virtualization Layer" width="400"/>

---

Una Macchina Virtuale **VM** è un ambiente di computazione completo e isolato, dotato delle proprie capacità di processamento, memoria e canali di comunicazione con l'esterno.  

Le risorse usate dalla VM sono rappresentazioni virtualizzate delle risorse fisiche e software fornite dall'host, e in generale le risorse percepite dalla VM possono essere diverse da quelle effettivamente disponibili sull'host (es. una VM può vedere una scheda di rete virtuale diversa da quella fisica, oppure eseguire un SO diverso da quello dell'host).  
Uno stesso host può ospitare più VM.

Due concetti importanti per confrontare diverse tecnologie di virtualizzazione sono:
- **Footprint** == quantità di risorse occupate dall'ambiente virtualizzato, in termini di memoria e spazio su disco
- **Density** == il numero di ambienti virtualizzati che possono essere ospitati contemporaneamente sulla stessa macchina fisica.

Le VM tradizionali hanno footprint relativamente elevato, in quanto ciascuna VM include un intero sistema operativo. I container invece condividono il kernel del SO e risultano quindi più leggeri.

---

Per un po' di storia: la virtualizzazione nasce negli anni '60 con la computazione centralizzata dei mainframe: essendo sistemi estremamente costosi era necessario condividere le loro risorse fisiche in modo efficiente e trasparente.  
Poi anni '80: con la diffusione dei PC e dei sistemi operativi multitasking, la condivisione delle risorse viene gestita direttamente dal SO --> la virtualizzazione perde di importanza.  
Alla fine degli anni '90 la virtualizzazione torna in auge per via dell'eterogeneità dell'hardware e la necessità di eseguire applicazioni su piattaforme diverse, fino ad arrivare ai giorni nostri dove la virtualizzazione è tecnologia fondamentale per il cloud computing e la gestione dei data center.

Tra i principali motivi alla base del ritorno della virtualizzazione: il fatto che l'hardware evolva più velocemente del software --> serve comunque continuare a eseguire software legacy su hardware moderno; limitata portabilità delle applicazioni, sottoutilizzo delle risorse hardware (con la virtualizzazione, isolamento logico!) --> condivisione delle risorse e riduzione significativa dei costi.

---

### Benefici della virtualizzazione
I primi vantaggi sono sicuramente **Portability**, **Compatibility**, **Interoperability** e **Migration**: la virtualizzazione migliora la portabilità, compatibilità ed interoperabilità delle applicazioni introducendo indipendenza rispetto all'implementazione dell'hardware sottostante.

L'obiettivo in questo senso è avvicinarsi al principio **create once, run everywhere**.  

es. supponiamo di avere un programma progettato per girare su un sistema A, con specifica interfaccia hardware A, ma di volerlo eseguire su un altro sistema con interfaccia hardware diversa --> si può introdurre un livello di virtualizzazione che riproduca (*mimics*) il comportamento dell'interfacccia A sul sistema B --> **l'applicazione non deve essere modificata per adattarsi all'altro sistema**.

<img src="imgs/1_5.png" alt="Virtualization Layer" width="400"/>

Quindi la virtualizzazione consente di:
- eseguire applicazioni e SO legacy su hardware moderno
- supportare ambienti di esecuzione eterogenei
- semplificare la migrazione delle applicazioni tra sistemi diversi

---

Altro vantaggio è **server consolidation** e **efficiency**: come anticipato la virtualizzazione consente di ospitare molti ambienti di esecuzione su una stessa macchina fisica, realizzando così un **multiplexing delle risorse hardware**.  
Con server consolidation si intende infatti la riduzione dei server fisici necessari per ospitare un insieme di servizi, trasferendoli in ambienti virtualizzati (es. app tradizionale basata su 3-layer architecture --> tipicamente tre tier distinti, con la virtualizzazione possiamo virtualizzarli nello stesso host fisico tramite tre VM distinte).

Con la server consolidation segue aumento dell'efficienza e quindi riduzione dei costi infrastrutturali, del consumo energetico e in generale migliore uso delle risorse hardware disponibili che altrimenti sarebbero sottoutilizzate.  

In questo senso il carico degli host può anche essere gestito dinamicamente tramite migrazione --> si migliora così il **Load Balancing** del carico tra più host fisici.  
Si offre il vantaggio di **high availability** grazie alle tecniche di **migrazione live**, per cui **si minimizza il downtime** dei servizi in caso di trasferimento di una VM da un host fisico ad un altro.

---

La virtualizzazione semplifica anche la gestione (**Management**) dei sistemi, dal momento che *ogni ambiente virtualizzato è trattato come singola entità logica* --> in particolare si facilita la manutenzione e gli aggiornamenti degli ambienti di esecuzione; rapid provisioning (le istanze virtuali possono essere create, clonate ed eliminate rapidamente); snapshots e rollback per eventuale recovery; *monitoraggio* delle risorse usate dalle singole istanze virtuali (particolarmente importante nel cloud per autoscaling e SLA)...

Altri vantaggi sono **Reliability** e **Security** grazie all'isolamento tra i diversi ambienti di esecuzione --> un attacco/guasto di una VM non dovrebbe idealmente propagarsi alle altre VM nello stesso host.  
Vantaggioso anche per i disaster recovery perché come detto prima possibilità di fare snapshot e clonare facilmente le VM.

Tuttavia l'isolamento non è assoluto: esistono attacchi di tipo **VM escape** che permettono di andare oltre i confini dell'ambiente virtualizzato --> l'elemento critico della sicurezza diventa così il **Virtualization Layer**.  
Per questo motivo una strategia progettuale consiste nel mantenere il virtualization layer quanto più minimale possibile: un aumento delle funzionalità e delle interfacce implica un aumento della *superficie di attacco*...

<img src="imgs/1_6.png" alt="Virtualization Layer" width="400"/>

Resilienza == capacità di un sistema di continuare a funzionare, eventualmente con lvl di servizio degradato, anche in presenza di fenomeni avversi non noti.

La virtualizzazione offre anche **Performance Isolation**, isolamento dal punto di vista delle prestazioni grazie ad una gestione controllata delle risorse condivise 

es. nel sistema concreto lo scheduler del SO si occupa dell'allocazione dei processi sulle CPU fisiche disponibili. In un sistema virtualizzato viene introdotto un ulteriore livello di scheduling: ogni VM dispone di una o più vCPUs, per cui lo scheduler del guest OS alloca i processi sulle vCPUs, mentre lo scheduler dell'hypervisor alloca le vCPUs sulle CPU fisiche --> gestione controllata delle risorse per ogni VM!

Si riduce così il **noisy neighbor effect**: un processo in una VM non può monopolizzare le risorse fisiche a discapito delle altre VM, perché lo scheduler dell'hypervisor gestisce l'allocazione delle vCPUs sulle CPU fisiche in modo controllato.

---

<img src="imgs/1_7.png" alt="Virtualization Layer" width="400"/>

## Interfacce di un sistema computazionale
Per capire come e dove implementare la virtualizzazione, si devono prima individuare le diverse interfacce presenti nell'architettura di un sistema computazionale.

L'idea fondamentale è che la virtualizzazione è infatti strettamente legata alle interfacce di un sistema, dato che **mira a riprodurne il comportamento** (*mimics their behavior*).

In generale, un'applicazione può interagire con il sistema sottostante secondo tre modalità:
1. **Usare funzioni messe a disposizione dalle librerie del linguaggio di programmazione e di sistema**
2. **Effettuare chiamate di sistema** (*system calls*)
3. **Eseguire direttamente istruzioni macchina**

<img src="imgs/1_8.png" alt="Virtualization Layer" width="400"/>

L'**ISA Instruction Set Architecture** rappresenta l'interfaccia tra hardware e software, definendo le istruzioni macchina supportate da una determinata architettura. Si distinguono due componenti:
- **System ISA** (3) == istruzioni usate per la gestione delle risorse del sistema --> le *privileged instructions* possono essere eseguite solo da componenti che dispongono di opportuni privilegi, come il kernel del SO
- **User-level ISA** (4) == istruzioni *unprivileged* orientate principalemnte all'esecuzione della computazione ed utilizzabili direttamente dai programmi dell'utente

Le **System Calls** (2) consentono alle applicazioni utente di accedere in modo controllato ai servizi offerti dal sistema operativo --> se un'applicazione necessita di effettuare un'operazione che richiede intervento kernel, lo può fare via system call.

L'**Application Binary Interface (ABI)** (2+4) consente di rendere compatibili i programmi binari con il sistema operativo: riguarda sia le System Calls che lo User ISA 

L'**Application Programming Interface (API)** (1) è invece l'interfaccia più ad alto livello tramite cui le applicazioni possono usare le funzionalità messe a disposizione dalle librerie per accedere ai servizi del sistema operativo .

<img src="imgs/1_9.png" alt="Virtualization Layer" width="400"/>

La virtualizzazione può essere effettuata a livelli diversi:
- ISA level (4)
- **Hardware level** (3) ( classiche *System VMs*)
- **Operating System level** (2) (Containers)
- Livello libreria (1)
- User application level (4+1) (*Process VMs* come Java VM)

Noi ci concentreremo sulla virtualizzazione livello Hardware e SO.

### ISA-level virtualization
L'obiettivo della virtualizzazione livello ISA è *emulare una certa Instruction Set Architecture su una macchina host con ISA differente*.

Ad es. potremmo voler eseguire codice binario compilato per un'architettura MIPS su un host caratterizzato da un'architettura x86.

I metodi principali sono *Code interpretation* (ciascuna istruzione dell'architettura di origine viene interpretata, riproducendo il comportamento tramite istruzioni supportate dall'architettura host) e *Dynamic Binary Translation* (il codice binario è tradotto dinamicamente per blocchi di istruzioni, invece che interpretare ogni singola istruzione, per ottenere maggiore efficienza).

### Hardware-level virtualization (System VMs)
Qui *si vogliono virtualizzare le risorse dell'host* come CPU, memoria, dispositivi I/O tramite un componente detto **Virtual Machine Monitor (VMM)** o **Hypervisor**.

L'hypervisor si occupa di gestire le risorse hardware sottostanti e condividerle tra le diverse VM.  
In particolare deve intercettare e gestire le istruzioni privilegiate dai vari ambienti virtualizzati, garantendo sempre isolamento tra le VM.

Ogni macchina virtuale costituisce ambiente di esecuzione completo, fatto di proprio SO e applicazioni eseguite al suo interno --> in questo caso si hanno molteplici istanze con combinazione $<\text{applications}, \text{OS}>$.

Esempi di tecnologie che realizzano questo tipo di virtualizzazione sono VMware, KVM, Xen, VirtualBox e Parallels.

Rientrano nella virtualizzazione hardware anche le **MicroVMs**, i.e. VM caratterizzate da una footprint ridotta rispetto a quelle tradizionali. Un esempio è Firecracker di Amazon, usato per supportare ambienti di esecuzione isolati nell'ambito del serverless computing AWS Lambda.

### OS-level (Containers)
L'obiettivo della virtualizzazione livello SO è quello di creare molteplici ambienti di esecuzione isolati, detti **container**, che *condividono lo stesso kernel del SO*.

Quindi in questo caso, a differenza delle VM, ogni istanza non possiede un kernel indipendente

<img src="imgs/1_10.png" alt="Virtualization Layer" width="400"/>

Affidandosi al kernel condiviso per la gestione delle system calls, si riduce significativamente la *footprint* degli ambienti virtualizzati, aumentando così la *densità* rispetto alle VM tradizionali.

es. Docker, LXC, Podman.

### Library-level virtualization
Qui l'obiettivo è *consentire l'esecuzione di applicazioni su SO che non le supportano nativamente* --> non si emula l'intero SO, ma vengono tradotte le chiamate API effettuate dall'applicazione nelle corrispondenti chiamate supportate dal SO host.

es. Wine, che permette di eseguire applicazioni Windows su Linux o Cygwin, che fa l'opposto.

### User Application-level (Process VMs)
Qui l'obiettivo è fornire una piattaforma virtuale per l'esecuzione di un singolo processo, anziché virtualizzare tutto il sistema.

Si introduce il *runtime system* che espone un'ABI/API virtuale all'applicazione e permette l'esecuzione di codice intermedio portabile.

Un esempio è la JVM attraverso cui viene eseguito il Java bytecode

<img src="imgs/1_11.png" alt="Virtualization Layer" width="400"/>

Qui le istanze sono combinazione di $<\text{applications}, \text{runtime system}>$.

---

## System-Level Virtualization
Ci concentriamo ora sulla virtualizzazione a livello di sistema (sarebbe quella Hardware-level via System VMs), realizzata tramite il **Virtual Machine Monitor (VMM)** aka **Hypervisor**.

In questo contesto possiamo definire in modo più preciso i concetti di *host* e *guest*:
- **Host** == piattaforma su cui vengono eseguite le VM, costituita da
   - macchina fisica
   - eventuale host OS
   - hypervisor
- **Guest** == tutto ciò che è contenuto nella VM, quindi il guest OS e le applicazioni eseguite al suo interno

Le tecniche di virtualizzazione a livello di sistema possono essere classificate secondo due dimensioni: **Where** (dove è collocato l'hypervisor nello stack architetturale) e **How** (come viene virtualizzata l'esecuzione delle istruzioni)

<img src="imgs/1_12.png" alt="Virtualization Layer" width="400"/>

### Where: Type 1 vs Type 2 Hypervisors
Il livello dello stack architetturale su cui viene eseguito l'hypervisor distingue due soluzioni:
- **System VMM (Type 1 Hypervisor)** == l'hypervisor è eseguito direttamente sull'hardware dell'host
- **Hosted VMM (Type 2 Hypervisor)** == l'hypervisor è eseguito sopra un host OS, che a sua volta gira sull'hardware dell'host

<img src="imgs/1_13.png" alt="Virtualization Layer" width="400"/>

#### Type 1 Hypervisor
Il Type 1 Hypervisor è anche chiamato *bare-metal hypervisor* perché **gira direttamente sull'hardware dell'host** --> non è presente un OS sottostante, quindi l'hypervisor si occupa direttamente della gestione delle risorse hardware.  

Svolge quindi alcune funzioni analoghe a quelle di un SO, ma viene progettato cercando di mantenere minima la complessità sia per sicurezza che per efficienza.

Due possibili soluzioni architetturali per il Type 1: 
- **Monolithic** == l'hypervisor integra sia le funzionalità fondamentali di virtualizzazione sia i device driver necessari per interagire con le periferiche hardware
- **Microkernel** == in questa architettura l'hypervisor contiene solo le funzionalità essenziali --> la gestione dei driver è demandata a un componente esterno, ad es. un altro SO.  
Questa soluzione permette di mantenere più ridotte le dimensioni dell'hypervisor, riducendo la superficie di attacco ma maggiore overhead.

Es. di Type 1 Hypervisor sono Xen, VMware ESXi, Microsoft Hyper-V, KVM, Nutanix AHV.

<img src="imgs/1_14.png" alt="Virtualization Layer" width="400"/>

#### Type 2 Hypervisor
Qui **l'hypervisor è eseguito sopra un SO host** --> può sfruttare le sue funzionalità, tra cui i suoi device driver per interagire con le periferiche hardware; le system calls; i servizi di gestione delle risorse e i meccanismi di scheduling.

**Vantaggi**: *i compiti dell'hypervisor sono semplificati*, dato che delega molte delle funzionalità al SO host; inoltre *non è necessario che il guest esegua SO modificati per adattarsi all'hypervisor*.

Lo **svantaggio** principale è la presenza di un ulteriore livello software tra VM e hardware fisico --> *overhead significativo rispetto al Type 1.*

es. VirtualBox, Parallels Desktop...

### How: Full Virtualization vs Paravirtualization

Prima di analizzare l'**How** della virtualizzazione, i.e. come virtualizzare l'esecuzione delle istruzioni, ribadiamo il concetto di **istruzione privilegiata** --> sono istruzioni eseguibili solo da componenti software con opportuni privilegi.

In ambiente non virtualizzato, queste istruzioni sono riservate al kernel del SO.  
**In un ambiente virtualizzato con hypervisor invece il controllo delle operazioni privilegiate sulle risorse fisiche è demandato a quest'ultimo**.

Le istruzioni privilegiate consentono di accedere a risorse critiche del sistema come CPU, gestione memoria e page table e Memory Management Unit (MMU), dispositivi I/O come dischi, rete e periferiche, gestione degli interrupt.

Chiaramente lo scopo delle istruzioni privilegiate è proteggere il sistema, evitando che un programma utente possa manipolare direttamente l'hardware rischiando di comprometterne la stabilità.

L'hypervisor deve mediare l'esecuzione delle operazioni privilegiate tra le diverse VM nell'host, senza conflitti e garantendo l'isolamento tra le VM.

Ma **come virtualizzare l'esecuzione delle istruzioni privilegiate**? Due soluzioni principali: **Full Virtualization** e **Paravirtualization**.

La differenza riguarda, in particolare, *il tipo di interfaccia hardware esposta dall'hypervisor verso i guest OS* e *le modalità con cui questi ultimi richiedono l'esecuzione delle istruzioni privilegiate*.

#### Full Virtualization
Nella **full virtualization** l'hypervisor espone a ciascuna VM un'interfaccia hardware **identica** a quella effettivamente disponibile sull'host.

Qui quindi l'hypervisor intercetta le istruzioni privilegiate (es. I/O, TLB update (translation lookaside buffer, è la cache della tabella delle pagine)) ed emula il loro comportamento sul sistema fisico, mantenendone il controllo --> **la VM non si deve necessariamente accorgere di essere virtualizzata**.

<img src="imgs/1_15.png" alt="Virtualization Layer" width="400"/>

**Vantaggi**:
- **Unmodified guest OS**: non è necessario modificare il sistema operativo guest
- **Transparency**: il SO guest non deve essere consapevole della virtualizzazione
- **Strong isolation**: l'hypervisor mantiene il controllo delle risorse hardware, garantendo forte isolamento tra le VM

Il principale **svantaggio** è la **maggiore complessità dell'hypervisor**, che deve essere in grado di intercettare e gestire tutte le istruzioni privilegiate provenienti dai guest --> *overhead significativo*.

Per rendere più efficiente la full virtualization, nel corso del tempo è stato introdotto un supporto specifico da parte dell'hardware, si distingue quindi:
- **Software-assisted full virtualization** se la virtualizzazione è realizzata via meccanismi software
- **Hardware-assisted full virtualization** se invece si sfruttano funzionalità hardware progettate appositamente per supportarla e renderla più efficiente

es. KVM, VMware ESXi, Microsoft Hyper-V

#### Paravirtualization
Nella **paravirtualization** l'hypervisor *espone a ciascuna VM un'interfaccia hardware virtuale simile, ma **non identica**, a quella della macchina fisica sottostante* --> l'hardware non viene completamente emulato.

L'hypervisor espone un layer software minimale (**Virtual Hardware API**) tramite cui i SO guest possono richiedere le operazioni necessarie a gestire le risorse virtualizzate. 

<img src="imgs/1_16.png" alt="Virtualization Layer" width="400"/>

Qui quindi il SO guest deve essere **consapevole di essere eseguito in un ambiente virtualizzato** affinché possa usare questa interfaccia, e **deve essere modificato** perché possa interagirci.

In questo modo però **il guest OS coopera con l'hypervisor**, anziché comportarsi come se fosse eseguito direttamente sull'hardware fisico.

es. Xen, che però supporta anche modalità di virtualizzazione completa.

<img src="imgs/1_17.png" alt="Virtualization Layer" width="400"/>