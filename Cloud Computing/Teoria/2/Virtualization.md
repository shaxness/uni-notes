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

## Issues to address for System-Level Virtualization
Per capire i problemi derivativi dalla virtualizzazione delle istruzioni, partiamo da un'architettura non virtualizzata.  

Le architetture dei processori prevedono diversi livelli di protezione, detti **protection rings**, che stabiliscono quali operazioni possono essere svolte dal software in base al suo livello di privilegio.  

Nell'x86 si hanno 4 lvl di protezione, dal Ring 0 al 3:
- **Ring 0** == **Supervisor Mode**, livello più privilegiato che permette di accedere senza restrizioni alle risorse del sistema. Qui viene eseguito il kernel del SO.
- **Ring 3** == **User Mode**, dove vengono eseguite le applicazioni utente (least privileged).

<img src="imgs/1_18.png" alt="Virtualization Layer" width="400"/>

Ricordiamo esempi di operazioni privilegiate: disabilitare gli interrupt, modificare i registri di controllo della CPU, accesso diretto alle porte dei dispositivi I/O, configurazione dei timer di sistema...

---

Con l'introduzione della virtualizzazione, è l'**hypervisor** a dover mantenere il controllo delle risorse hardware fisiche.  

Con la virtualizzazione tradizionale senza supporto hardware specifico per la virtualizzazione --> **l'hypervisor deve essere eseguito nel Ring 0, pertanto il SO Guest deve essere spostato in un livello meno privilegiato**.  
Questo introduce due problemi fondamentali:
1. **Ring Deprivileging Problem**: il SO guest viene in un ring diverso da quello per cui è stato progettato; il kernel che stava nel Ring 0 ora non può più eseguire direttamente le istruzioni privilegiate --> **il Guest OS perde parte dei suoi privilegi**
2. **Ring Compression Problem**: si verifica se il SO Guest e le applicazioni vengono eseguiti nello stesso Ring (es. Ring 3) --> **viene a meno la separazione normalmente garantita tra kernel e applicazioni** --> il guest OS deve ricorrere a ulteriori meccanismi per garantire la protezione delle proprie risorse rispetto alle applicazioni

### Trap-and-Emulate
Ci concentriamo ora sul **ring deprivileging**: dobbiamo trovare un modo perché il SO Guest possa richiedere l'esecuzione di istruzioni privilegiate.

Un modo per risolvere il problema è usare il meccanismo **trap-and-emulate**: si trasferisce il controllo all'hypervisor ogni volta che il SO Guest tenta di eseguire un'istruzione privilegiata, e l'hypervisor si occupa di emularne il comportamento sul sistema fisico:
1. il Guest OS tenta di eseguire un'istruzione privilegiata, es. `lidt` (load interrupt descriptor table)
2. si genera un'eccezione (**trap**) che trasferisce il controllo al VMM/hypervisor. Quest'ultimo allora effettua un **safety check** per verificare che l'operazione richiesta possa essere effettuata in sicurezza
3. Se l'operazione è consentita --> l'hypervisor **emula** il comportamento dell'istruzione richiesta sul sistema fisico --> il risultato è restituito al Guest OS che riprende l'esecuzione.

<img src="imgs/1_19.png" alt="Virtualization Layer" width="400"/>

Invece le **istruzioni non privilegiate** non generano trap e vengono eseguite direttamente sul sistema fisico, senza intervento dell'hypervisor, di modo da limitare l'overhead della virtualizzazione.

Il trap-and-emulate ha una **forte limitazione**: in alcune architetture certe istruzioni non generano trap quando vengono eseguite in un livello meno privilegiato ma dovrebbero essere controllate dall'hypervisor... queste istruzioni sono dette **sensitive non-privileged instructions**

### Popek and Goldberg Theorem
Questa problematica è formalmente descritta dal **teorema di Popek e Goldberg** (1974), per capirlo si introducono anzitutto i **Popek and Goldberg Virtualization Requirements** (i.e. condizioni affinché una VMM possa realizzare una virtualizzazione corretta ed efficiente):
1. **Equivalence** == un programma eseguito sotto controllo di un Virtual Machine Monitor deve presentare un comportamento **equivalente** a quello che avrebbe se fosse eseguito direttamente su macchina fisica equivalente (comportamento equivalente a livello funzionale, possono chiaramente esserci differenze a livello di prestazioni)
2. **Resource Control** == il VMM deve mantenere controllo completo delle risorse virtualizzate --> una VM non deve poter accedere/modificate risorse fisiche che non le sono state assegnate
3. **Efficiency** == una frazione statisticamente significativa delle istruzioni macchina deve poter essere eseguita direttamente dalla CPU, senza intervento del VMM

Inoltre ricordiamo la differenza tra istruzioni appartenenti all'Instruction Set Architecture (ISA):
- **Privileged Instructions** == istruzioni eseguibili correttamente solo in **supervisor mode** e che generano trap se eseguite in **user mode**
- **Sensitive Instructions** == istruzioni che modificano o rilevano lo stato della CPU o del sistema, due categorie in base al loro effetto o dipendenza dallo stato del sistema:
   1. **Control-Sensitive Instructions** se modificano la configurazione o lo stato del sistema (es. configurazione degli interrupt o della tabella delle pagine)
   2. **Behavior-Sensitive Instructions** se il loro comportamento dipende dallo stato/configurazione del sistema, e che possono quindi rilevare info sullo stato della CPU
- **Innocuous Instructions** == istruzioni che non sono né sensitive né privileged --> possono essere eseguite senza mettere a rischio il controllo delle risorse da parte del VMM (es. operazione aritmetica tra registri generali)
 
La differenza fondamentale tra istruzioni sensibili e privilegiate è che le sensibili **non generano necessariamente trap quando eseguite in un ring meno privilegiato**.  
Alcune istruzioni sensibili possono essere privilegiate. 

A questo punto entra quindi in gioco il **Teorema di Popek e Goldberg**:  
**un'architettura è virtualizzabile se tutte le istruzioni sensitive sono anche privilegiate** $S \subseteq P$.

<img src="imgs/1_20.png" alt="Virtualization Layer" width="400"/>

Se infatti tutte le istruzioni sono sensibili sono anche privilegiate allora generano necessariamente trap quando eseguite in un ring meno privilegiato --> l'hypervisor può quindi intercettare tutte le istruzioni che potrebbero alterare/rilevare lo stato del sistema, mantenendo pieno controllo delle risorse.

(N.B. il "NOT VIRTUALIZABLE" in figura non indica che se esiste istruzione sensibile non privilegiata allora l'architettura non è virtualizzabile in senso assoluto, ma che non lo è nel senso tradizionale via trap-and-emulate --> esistono comunque tecniche alternative per virtualizzare architetture di questo tipo!)

Purtroppo esistono molte architetture che presentano istruzioni sensibili non privilegiate, ad es. x86 con `pushf` (push flags sullo stack in RAM) e altre; in MIPS i registri `$k0` e `$k1` sono accessibili anche in user mode, in ARM alcune istruzioni in user-mode hanno comportamento indefinito...

## Solutions for virtualizing sensitive instructions
Allora il VMM deve poter virtualizzare anche le istruzioni sensibili non privilegiate, che sono problematiche poiché come detto accedono direttamente alla CPU senza controllo dell'hypervisor.

Esistono tre possibili soluzioni:
1. **Hardware-assisted virtualization** (*hardware level*) --> l'hypervisor sfrutta funzionalità hardware della CPU progettate appositamente per la virtualizzazione, al fine di intercettare sia le istruzioni privilegiate che quelle sensibili non privilegiate.  
2. **Fast Binary Translation** (*software level*) --> l'hypervisor intercetta e riscrive le istruzioni problematiche *on-the-fly*
3. **Paravirtualization** --> il Guest OS viene modificato per evitare o neutralizzare le istruzioni sensibili non privilegiate

Tutte le tre soluzioni hanno l'obiettivo di fare in modo che l'hypervisor intervenga se necessario per gestire un'istruzione sensibile.  
Ciò che cambia è **chi si accorge che l'hypervisor deve intervenire, e come viene rischiesto il suo intervento**.

<img src="imgs/1_21.png" alt="Virtualization Layer" width="400"/>

Mentre le prime due soluzioni appartengono alla **full virtualization**, la terza rappresenta l'approccio alternativo di **paravirtualizzazione**.

### Hardware-assisted CPU virtualization
Qui l'idea fondamentale è **che si introduce un nuovo livello di privilegio per l'hypervisor**, superiore a quello del kernel del SO.

Si introducono due nuove modalità operative della CPU:
1. **Root Mode** --> modalità dove viene eseguito l'hypervisor
2. **Non-Root Mode** --> modalità dove vengono eseguiti i SO e le relative applicazioni

Entrambe le modalità supportano i 4 protection rings dell'architettura x86 --> sia l'hypervisor che il guest OS sono eseguiti nel Ring 0, ma in modalità operative diverse!

<img src="imgs/1_22.png" alt="Virtualization Layer" width="400"/>

Il Guest OS viene quindi eseguito nel suo Ring originario, senza però avere lo stesso controllo sull'hardware fisico dell'hypervisor.

Questa soluzione quindi **elimina entrambi i problemi di ring deprivileging e compression introdotti dalla virtualizzazione tradizionale**.

---

Immaginiamo che il guest OS sia in esecuzione in non-root mode e tenti di eseguire un'istruzione privilegiata/sensibile che richiede intervento del VMM --> **la CPU interrompe automaticamente l'esecuzione del guest e trasferisce il controllo all'hypervisor**, passando da non-root a root mode, secondo un'operazione detta **VM exit**.

**L'hypervisor gestisce quindi l'operazione richiesta**, mantenendo il controllo dell'esecuzione tramite apposite strutture dati in memoria (*VM control data structures*) e una volta terminata la gestione, restituisce il controllo alla VM tramite un'operazione detta **VM entry**.

<img src="imgs/1_23.png" alt="Virtualization Layer" width="400"/>

Quindi è direttamente la CPU a rilevare necessità d'intervento dell'hypervisor.

Il supporto hardware alla virtualizzazione è stato introdotto nei processori a partire dal 2005 circa, es. Intel VT-x e AMD-V.  
Nelle architetture che non dispongono di tali estensioni, bisogna ricorrere alle altre due soluzioni.

### Fast Binary Translation
Questa è una soluzione livello software, e la più antica tra le tre considerate: è stata introdotta prima che fosse disponibile il supporto hardware alla virtualizzazione.

L'hypervisor analizza (*scans*) il codice binario prima dell'esecuzione, identificando blocchi di codice con istruzioni problematiche (privilegiate o sensibili non privilegiate) --> li sostituisce con **blocchi di codice funzionalmente equivalenti**, con istruzioni che però notificano l'hypervisor in caso di necessità d'intervento.

In questo modo quando il nuovo blocco viene eseguito, l'hypervisor può intervenire per gestire l'operazione.

Chiaramente l'analisi e traduzione runtime del codice binario introducono forte **overhead computazionale** --> per ridurlo si sfrutta il principio di **località temporale** (se un codice è stato eseguito, è probabile che venga eseguito di nuovo in un intervallo di tempo breve) --> si memorizzano in una **translation cache** i blocchi già tradotti, per riutilizzarli in caso di necessità.

<img src="imgs/1_24.png" alt="Virtualization Layer" width="400"/>

L'architettura di virtualizzazione resta quella tradizionale, con l'hypervisor in Ring 0 e il guest OS in Ring inferiore. 

Gli svantaggi principali sono **complessità maggiore del VMM** (che deve implementare i meccanismi di analisi, traduzione dinamica e caching --> maggiore superficie di attacco) e **overhead significativo** che implica **prestazioni peggiori w.r.t. hardware-assisted virtualization**.

Storicamente, prima dell'introduzione del supporto hardware, le soluzioni di virtualizzazione basate su binary translation potevano comportare un aumento significativo dei tempi di esecuzione, anche dell'ordine del 20–30%

### Paravirtualization
A differenza dell'hardware assisted e della fast binary, la paravirtualizzazione rappresenta una forma di **non-transparent virtualization** --> il guest OS deve essere consapevole di essere eseguito in un ambiente virtualizzato. 

In particolare sappiamo che il guest OS deve esser modificato per interagire con la **Virtual Hardware API** esposta dall'hypervisor.  
L'idea consiste nel sostituire le istruzioni non virtualizzabili (tra cui le sensibili non privilegiate) con chiamate dirette all'hypervisor, dette **hypercalls**.

Un'**hypercall** è una trap software tramite cui il guest OS trasferisce il controllo all'hypervisor per richiedere l'esecuzione di una certa operazione --> il concetto è del tutto analogo a quello di system call (dove l'applicazione richiede al kernel del SO l'esecuzione di un'operazione privilegiata):
$$\text{Hypercall}:\text{Hypervisor} = \text{System Call}:\text{Kernel}$$

<img src="imgs/1_25.png" alt="Virtualization Layer" width="400"/>

Quindi in questo approccio è il **guest OS a richiedere esplicitamente l'intervento dell'hypervisor.**
 
La motivazione storica dietro la paravirtualizzazione è efficienza: prima del supporto hardware la full virtualization via binary translation introducevano overhead significativo --> con la paravirtualizzazione si accetta di modificare l'OS guest in cambio di una soluzione più semplice ed efficiente.  

Un caso fondamentale è rappresentato da **Xen**, hypervisor nato nell'ambito di ricerca a Cambridge.

**Vantaggi**:
- **Semplicità w.r.t. full virtualization su hardware senza supporto specifico** (non servono meccanismi di traduzione e analisi dinamica per intercettare le istruzioni sensibili non privilegiate) --> **lower runtime overhead w.r.t. fast binary translation**
- **Non richiede supporto hardware specifico**

**Svantaggi**:
- **Richiede accesso al codice sorgente del guest OS** per poterlo modificare e renderlo paravirtualizzato (*PV-enabled*).  
Ciò è problematico specialmente per i SO proprietari
- **Maintenance overhead**: ogni versione del SO paravirtualizzato deve essere mantenuta separatamente --> ad ogni nuova release, può esser necessario adattarla alla Virtual API esposta dal VMM

Inoltre un OS paravirtualizzato, se volessi portarlo fuori dall'ambiente virtualizzato, non può essere eseguito bare-metal dato che non è più in grado di interagire con l'hardware fisico senza l'intervento dell'hypervisor.

<img src="imgs/1_27.png" alt="Virtualization Layer" width="400"/>

<img src="imgs/1_26.png" alt="Virtualization Layer" width="400"/>

## VMM: architettura e scheduling
Dopo aver analizzato le tecniche usate per virtualizzare l'esecuzione delle istruzioni, consideriamo l'architettura interna di una VMM. Si identificano tre moduli fondamentali (*main modules*):
1. **Dispatcher**: è l'entry point del VMM, r*esponsabile quindi di ricevere le richieste dalle VM e indirizzarle al modulo o routine appropriato per la gestione* (è quindi il dispatcher a occuparsi di instradare la gestione di un'istruzione privilegiata)
2. **Scheduler**: viene invocato dal dispatcher quando una VM richiede le risorse del sistema --> è *responsabile di decidere come allocare le risorse hardware tra le molteplici VM* (es. scheduling delle vCPUs sulle CPU fisiche)
3. **Interpreter**: *responsabile di eseguire la routine appropriata per ciascuna istruzione privilegiata che deve esser gestita dal VMM*, con il compito quindi di emulare il comportamento dell'istruzione sul sistema fisico

Focalizzandosi sul **VMM CPU scheduler**: in un ambiente virtualizzato ogni guest OS vede una o più **vCPUs**.  
Le CPU fisiche dell'host (**pCPUs**) devono essere condivise tra le diverse VM, realizzando un **multiplexing delle risorse computazionali**.

Mentre in un ambiente non virtualizzato è il SO a dover decidere quali processi eseguire sulle CPU fisiche disponibili, in uno virtualizzato **c'è un ulteriore livello di scheduling**:
- il **guest OS scheduler** decide quali processi eseguire sulle vCPUs disponibili
- il **VMM scheduler** decide quali vCPUs eseguire sulle pCPUs dell'host

$$\text{Processes} \xrightarrow{\text{guest OS scheduler}} \text{vCPUs} \xrightarrow{\text{VMM scheduler}} \text{pCPUs}$$

<img src="imgs/1_28.png" alt="Virtualization Layer" width="400"/>

Vediamo una possibile soluzione sul **come schedulare vCPUs sulle pCPUs** analizzando il caso di studio dell'hypervisor Xen.

### Case Study: Xen Hypervisor
**Xen** è un hypervisor open source di tipo 1 (*System VMM* --> bare-metal) caratterizzato da architettura a **microkernel**.

Nato a Cambridge a fine anni '90 ed è stato usato molto in ambito Cloud Computing (AWS e Alibaba) e sistemi embedded.  
Xen supporta diverse modalità di virtualizzazione:
- **PV** paravirtualization
- **HVM** hardware-assisted virtualization 
- **PV-HVM** ossia soluzioni ibride che combinano le due tecniche.

Xen nasce in particolare per supportare la paravirtualizzazione, dato che allora non era disponibile il supporto hardware alla virtualizzazione --> in generale il SO interagisce con l'hypervasor tramite **hypercall API** e si gestiscono diverse operazioni, tra cui istruzioni privilegiate, page table updates, I/O device access, operazioni di interrupt e timer...  
Questo approccio sappiamo bene richiedere SO e driver che supportino la paravirtualizzazione (es. Linux).

#### Xen Architecture
Xen è caratterizzato da un'architettura **thin/microkernel hypervisor**: si mantengono nell'hypervisor solo le funzionalità essenziali della virtualizzazione, **demandando le altre funzionalità ad un dominio privilegiato (Dom0)**.

In Xen le VM sono chiamate **domains**. Si distinguono quindi due tipi di domini:
- **DomU** == *unprivileged guest domains*: sono le VM tradizionali
- **Dom0** == *privileged control domain*: VM speciale, responsabile della gestione e supporto agli altri domini

<img src="imgs/1_29.png" alt="Virtualization Layer" width="400"/>

Lo Xen hypervisor è eseguito direttamente sull'hardware e contiene le funzionalità fondamentali per la virtualizzazione, in particolare gestisce **vCPU scheduling, memory management, interrupt handling e i timer**.  

A differenza di un hypervisor monolitico quindi, essendo a microkernel, i device driver vengono eseguiti esternamente all'hypervisor, **riducendo così la sua complessità e la superficie di attacco**.

---

I **DomU** sono le VM tradizionali eseguite sopra Xen --> non hanno i privilegi necessari per accedere direttamente all'hardware fisico o alle funzionalità I/O --> per utilizzare queste risorse devono avvalersi dei meccanismi di virtualizzazione forniti dal Dom0.

Il **Dom0** è il dominio avente privilegi che le DomU non possiedono. Le sue responsabilità principali sono *contenere i device driver nativi*, *effettuare il multiplexing delle operazioni I/O per i DomU*, *gestire l'accesso diretto all'hardware* e in generale **eseguire i servizi di gestione delle VM**.  
In Xen tradizionale il Dom0 è obbligatorio e avviato durante il boot del sistema.

Nel Dom0 sono presenti tre servizi fondamentali:
- **XenStore XS** == storage condiviso di tipo **key-value**, usato per memorizzare i parametri di configurazione dell'ambiente virtualizzato
- **Toolstack TS** == responsabile del ciclo di vita delle VM (*VM lifecycle management*) --> attraverso di esso operazioni come creazione, terminazione, sospensione, migrazione... delle VM
- **Device emulation DE** == responsabile dell'emulazione dei dispositivi hardware usati dalle VM

#### Xen and Paravirtualization
Nelle moderne implementazioni di Xen, la paravirtualizzazione non è più la modalità preferita per virtualizzare la CPU --> quando l'hardware supporta la virtualizzazione si preferisce usare l'**Hardware-assisted Virtualization (HVM)**.

Tuttavia la paravirtualizzazione continua a rivestire un ruolo importante *per la virtualizzazione delle operazioni I/O*: Xen usa dispositivi esclusivamente virtuali (**virtual-only devices**) e driver paravirtualizzati (**PV drivers**) al fine di **evitare i costi associati all'emulazione tradizionale dei dispositivi hardware** (dove con dispositivi hardware si intende principalmente quelli di I/O tipo schede di rete, schede grafiche, controller USB, dischi..).

Ciò permette di ottenere operazioni I/O più efficienti --> tipicamente ciò che si fa in questo senso è usare HVM per la virtualizzazione della CPU e PV per la virtualizzazione delle operazioni I/O.

---

Riassumendo l'importanza di Xen:
- Primo hypervisor a contribuire alla diffusione della paravirtualizzazione
- Ha influenzato lo sviluppoo di hypervisor moderni in ambito cloud, come per AWS e Google
- Esempio di architettura minimale a microkernel
- Usato ancora in ambienti security-sensitive e nei sistemi embedded (in quest'ultimo caso il motivo è che ogni microservizio magari può essere eseguito in una VM separata nell'host embedded, e usare Xen favorisce strong isolation, reduced attack surface e footprint molto ridotta)

#### Xen Credit Scheduler
Vediamo ora come Xen affronta il problema di scheduling delle vCPUs sulle pCPUs dell'host, si analizza in particolare il meccanismo di scheduling **Credit Scheduler**.

Le tre proprietà fondamentali che si vogliono ottenere in generale attraverso uno scheduler sono:
1. **Fairness** == ciascun dominio deve ricevere una quota equa del tempo della CPU fisica. In caso di pesi diversi, la quota è proporzionale al peso assegnato al dominio.
2. **Work-conserving** == nessuna CPU fisica dovrebbe rimanere inattiva (*idle*) se esistono CPU virtuali pronte per essere eseguite
3. **Low latency** == il meccanismo di scheduling non deve introdurre un overhead eccessivo nel decidere quale vCPU debba essere eseguita

Secondo la politica di Credit Scheduler, due parametri fondamentali:
- **Weight** == peso associato al dominio --> determina la quota relativa (*relative share*) di tempo di CPU. Il valore di default è $weight = 256$
- **Cap** == parametro *opzionale* che permette di stabilire un upper bound alla quantità di CPU utilizzabile da un dominio:
   - **Cap = 0** --> no limite massimo; il dominio può usare ulteriore tempo di CPU rispetto alla quota determinata dal proprio weight, *se tale tempo non è richiesto dagli altri domini* --> lo scheduler può quindi comportarsi come **work conserving**
   - **Cap > 0** --> c'è un limite massimo sulla quantità utilizzabile dal dominio che non può essere superata, anche quando non ci sono altri domini che richiedono tempo di CPU 

es. Cap = 50% significa che il dominio può usare al massimo il 50% della CPU fisica, 200 se può usare capacità equivalente a due pCPUs etc.. 

es. due domini, uno con weight = 256 e l'altro con weight = 512, dovrebbero quindi ricevere rispettivamente 1/3 e 2/3 del tempo di CPU disponibile.

es. due domini con stessa weight 256, ma il primo con cap = 10% --> il cap limita il Dom1 a usare al max 10% della CPU --> il Dom2 se non ha cap può usare fino al 90% della CPU.  
Se invece il primo ha cap oltre il 50%, comunque può usare al max il 50% della CPU, dato che il secondo dominio ha lo stesso weight e quindi la quota relativa è 50%.

---

Il funzionamento del credit scheduler è il seguente.  
Anzitutto ciascuna vCPU riceve dei crediti proporzionali al proprio weight. Durante l'esecuzione sulla CPU fisica, la vCPU consuma progressivamente i crediti che aveva assegnati.

In funzione del numero di crediti residui, una vCPU può appartenere a due categorie: **UNDER** se la quantità di crediti residui è $\ge 0$ oppure **OVER**:
$$\text{Priority} = \begin{cases}\text{UNDER} & \text{if } \text{credits} \ge 0\\\text{OVER} & \text{if } \text{credits} < 0\end{cases}$$

A questo punto ciascuna CPU fisica mantiene una propria coda di CPU virtuali pronte ad essere eseguite, dette **runqueue**.  
Ognuna di esse è organizzata in base alla priorità --> **prima le UNDER vCPUs, poi le OVER vCPUs**.

All'interno di ciascuna categoria si adotta una politica di scheduling **round-robin** --> non c'è un ordine intrinseco all'interno della categoria.  

Le vCPUs OVER potranno essere eseguite solo quando non sono più presenti vCPUs UNDER nella runqueue della CPU fisica, in questo modo si rispetta il principio **work-conserving**.

<img src="imgs/1_30.png" alt="Virtualization Layer" width="400"/>

Lo scheduler usa un **time slice** per l'esecuzione di ciascuna vCPU pari a *30 ms*, e per ogni slice la vCPU consuma dei crediti.  
Alla fine dello slice lo scheduling viene ripetuto selezionando la prossima vCPU eleggibile.

---

Quando una vCPU diventa runnable, viene inserita nella runqueue dell pCPU a cui è associata (*home pCPU*). 

L'associazione tra vCPU e pCPU non è necessariamente fissa --> una vCPU può essere spostata in un'altra CPU fisica per migliorare ad es. il **load balancing** tra le CPU fisiche.

Immaginando infatti una situazione dove una pCPU ha terminato tutto il lavoro nella sua runqueue e un'altra pCPU che ha ancora diverse vCPUs da eseguire --> per evidatre che la prima resti idle, Xen usa il seguente meccanismo di **load balancing**:
1. prima di entrare in idle, una CPU fisica controlla se nelle runqueue delle altre pCPUs ci sono vCPUs **UNDER** pronte per essere eseguite 
2. se presenti ed eleggibili per la migrazione, una di queste può essere spostata ed eseguita sulla CPU che altrimenti sarebbe rimasta inattiva --> ancora **work-conserving**, ma stavolta quando si hanno molteplici CPU fisiche

---

## Memory Virtualization
Dopo aver analizzato la virtualizzazione della CPU, passiamo alla **virtualizzazione della memoria**.

Anche in un ambiente non virtualizzato esiste già una forma di virtualizzazione della memoria, realizzata dal SO tramite il meccanismo di memoria virtuale.  
Come sappiamo ciascun processo ha un proprio spazio di indirizzamento virtuale, e usa quegli indirizzi per accedere alla memoria.  
Questi indirizzi devono essere tradotti in quelli fisici della RAM della macchina tramite la **Page Table** (*single-level memory mapping*, si ha un solo livello di traduzione tra indirizzi virtuali e fisici).
$$VA \xrightarrow{\text{Page Table}} PA$$

Per rendere efficiente questo meccanismo si usano due componenti fondamentali:
- **MMU Memory Management Unit**, il componente hardware responsabile della traduzione degli indirizzi virtuali in fisici e i relativi controlli di accesso
- **TLB Translation Lookaside Buffer**, una cache usata per memorizzare le traduzioni più recenti

---

In un ambiente virtualizzato ogni VM condivide la stessa memoria fisica dell'host --> il VMM deve partizionare la memoria fisica, allocando porzioni di memoria alle diverse VM e garantendone un isolamento --> serve un doppio livello di traduzione degli indirizzi: **two-level memory mapping**:
$$GVA \rightarrow GPA \rightarrow HPA$$

<img src="imgs/1_31.png" alt="Virtualization Layer" width="400"/>

Mentre il primo lvl di traduzione è definito dalle tabelle delle pagine del SO guest, il secondo deve essere definito dall'hypervisor.

Il motivo per cui è necessario introdurre la distinzione tra **GPA** e **HPA** è che ciascun SO guest si aspetta di disporre di uno spazio di memoria fisica che sia **contiguo** e **zero-based** (indirizzamento che parte da 0) --> l'hypervisor deve preservare questa illusione anche quando più VM condividono la stessa memoria fisica dell'host.

### Shadow Page Tables
Il doppio processo di traduzione degli indirizzi introduce overhead rispetto a un ambiente non virtualizzato.

Con le **Shadow Page Tables (SPTs)** l'obiettivo è evitare di effettuare due traduzioni per ogni accesso in memoria.

In particolare l'hypervisor mantiene delle tabelle delle pagine aggiuntive (le **SPTs**) che contengono direttamente il mapping $GVA \rightarrow HPA$, evitando il passaggio intermedio attraverso il GPA durante la traduzione effettuata dalla MMU.

Quindi il SO guest continua a costruire e gestire le proprie tabelle delle pagine normalmente, come se fosse eseguito direttamente su hardware, ma in realtà la MMU utilizza le Shadow Page Tables costruite dall'hypervisor (per questo shadow: il meccanismo è **trasparente al guest OS**).

In pratica il SO mantiene una page table che associa le pagine virtuali a quelle fisiche del guest, e l'hypervisor conosce invece il mapping tra pagine fisiche del guest e quelle fisiche dell'host --> combinando le informazioni l'hypervisor può costruire la Shadow Page Table.

---

Un problema fondamentale di questa soluzione è che l'hypervisor deve mantenere **consistenza tra le SPTs e le guest page tables** (es. se il so guest modifica una page table --> se non viene riportata alla corrispondente spt, la MMU continuerebbe ad usare un mapping non più corretto).

Per risolvere il problema si usa un meccanismo di **memory tracing**:
1. L'hypervisor marca le guest page table come **read-only**  --> quando il guest OS *tenta di modificare* una propria page table, scatta una **trap**
2. Il controllo viene allora trasferito al VMM, che aggiorna sia la guest page table sia la corrispondente SPT, per poi ridare il controllo al guest OS

In questo modo il guest OS può continuare a usare le proprie page table **con visione totalmente trasparente** e **mantenendo la consistenza con le SPTs**.

---

**Svantaggi delle SPTs**:
1. **Overhead significativo, frequent traps and VM exits** --> ad ogni tentativo di scrittura su una guest page table scatta una trap e un trasferimento di controllo all'hypervisor (VM exit, che può essere vista come forma particolarmente costosa di context switch).
2. **Large Memory footprint for mantaining SPTs** --> le SPTs sono strutture di memoria aggiuntive --> aumenta la quantità di memoria necessaria per gestire l'ambiente virtualizzato
3. **Complex software logic** --> l'hypervisor deve implementare una logica software complessa per intercettare le operazione di paginazione, costruire le SPTs e mantenerle consistenti con le guest page tables

### Hardware support for memory virtualization
Analogamente a quanto visto per la virtualizzazione della CPU, anche per la virtualizzazione della memoria è stato introdotto un supporto specifico da parte dell'hardware.  
Si parla in questo senso di **Second Level Address Translation (SLAT)**.

L'idea consiste nel demandare direttamente all'hardware il secondo livello di traduzione degli indirizzi $GPA \rightarrow HPA$ --> la MMU può gestire entrambi i livelli di traduzione senza che l'hypervisor debba mantenere delle SPTs.

L'hypervisor continua a mantenere il controllo sull'allocazione della memoria fisica tra le VM, ma non deve più intercettare sistematicamente le modifiche delle guest page tables.

**Vantaggi SLAT**:
- **Non c'è più la necessità di mantenere le SPTs** --> no memoria aggiuntiva, e no complessità software per mantenerle consistenti
- **Riduzione delle trap e delle VM exits**
- **Miglioramento delle prestazioni** molto significativo, specie per le **applicazioni memory-intensive** (che fanno numerosi accessi in memoria, speedup dell'ordine del 50%)

esempi di supporto hardware alla SLAT sono Intel EPT (Extended Page Tables) e AMD RV (Rapid Virtualization Indexing).  
Queste funzionalità sono state introdotte successivamente alle prime estensioni hardware per la virtualizzazione della CPU (Intel VT-x e AMD-V).

Attenzione quindi che SLAT non eliminano il doppio livello logico di traduzione, ma evitano di doverlo gestire tramite costose operazioni software necessarie al mantenimento delle SPTs.

# VM Portability
Nel contesto dei sistemi virtualizzati su larga scala come le infrastrutture cloud, **due tecniche per il deployment e gestione delle VM** sono particolarmente importanti:
1. **Dynamic resizing for vertical scaling** == consente di aumentare o diminuire dinamicamente le risorse assegnate a una VM (*scale up/down*)
2. **Live Migration** == consente di spostare una VM tra diversi host fisici, eventualmente anche tra diversi data center, **minimizzando il downtime delle applicazioni in esecuziuone**.

## VM dynamic resizing
Il **VM dynamic resizing** (aka **warm resizing**) è un meccanismo che consente di **modificare dinamicamente le risorse assegnate a una VM durante la sua esecuzione**(*on-the-fly*).

es. VM out-of-memory --> il VMM può allocare più memoria fisica alla VM, senza doverla terminare e riavviare.

Il **vantaggio** chiaramente è che il dynamic resizing rappresenta una soluzione più rapida ed econodmicamente efficiente rispetto al *cold resizing* (spegnimento, riconfigurazione e riavvio della VM).  
Lo **svantaggio** è che non tutti gli hypervisor e i SO guest la supportano...

Per il dynamic resizing ci focalizziamo sulle risorse in termini di **numero di vCPUs** e **quantità di memoria**.

---

Linux usa un file system virtuale (**sysfs**) tramite cui vengono esposte in user space le info e interfacce di controllo relative ai dispositivi e alle risorse gestite dal kernel.  
Le info sulla CPU sono nella directory `/sys/devices/system/cpu/`.

In questa directory sono presenti ulteriori sottodir associate alle varie CPU, e per ciascuna CPU che supporta il meccanismo di attivazione/disattivazione dinamica è disponibile un file virtuale `online`.  
Quindi ad es. per attivare la CPU 5:
```bash
echo 1 > /sys/devices/system/cpu/cpu5/online
```
e per disattivarla gli mandiamo 0.

Un altro modo per modificare dinamicamente il numero di CPU è sfruttando una cli, che viene fornita da molti hypervisor moderni.  
Un esempio è `virsh` (**Virtual Shell**), utilizzabile con hypervisor come Xen o KVM.

---

Per modificare dinamicamente invece la quantità di memoria disponibile in una VM si usa una tecnica detta **Memory Ballooning**.

Si introduce nella VM un componente software, il **ballon driver**, attraverso cui l'hypervisor può recuperare/restituire memoria alla VM.

Quando la VM necessità maggiore quantità di memoria --> l'hypervisor richiede **baloon deflation** per cui il baloon driver rilascia parte della memoria che aveva precedentemente occupato, rendendola nuovamente disponibile per il SO guest (chiaramente però c'è un massimo configurato `maxMemory`).

Se l'hypervisor vuole invece recuperare memoria dalla VM --> **ballon inflation**; il baloon driver occupa quantità maggiore di memoria nel guest --> l'hypervisor può prendere le corrispondenti risorse, eventualmente per riassegnarle ad altre VM.

<img src="imgs/1_32.png" alt="Virtualization Layer" width="400"/>

Nel caso in cui il guest OS necessiti della memoria che però l'hypervisor ha recuperato via inflation --> il SO guest può dover ricorrere allo **swapping** su disco, con conseguente degrado delle prestazioni.

## VM Migration
Tecnica per **trasferire una VM da un host fisico a un altro** --> ampiamente usata nei cluster e data center virtualizzati, dato che permette di modificare dinamicamente la collocazione delle VM nell'infrastruttura.

**Vantaggi**:
1. Permette di **consolidare l'infrastruttura** concentrando le VM in un numero inferiore di host fisici, spegnendo quelli non più necessari --> riduzione dei costi energetici 
2. Aumenta **flessibilità nella gestione dei guasti** --> es. se si rileva malfunzionamento di un host fisico, si possono spostare preventivamente le VM su un altro host sano
3. **Load Balancing** tra gli host fisici del datacenter
4. **Improve Mainenance** --> permette di effettuare interventi di manutenzione sulle macchine fisiche senza necessariamente interrompere le applicazioni ospitate

**Svantaggi**:
1. **Richiede che il VMM supporti i meccanismi necessari alla migrazione**
2. **Migration overhead** --> la migrazione comporta consumo aggiuntivo di risorse computazionali e di rete. Inoltre durante alcune fasi di migrazione le prestazioni delle applicazioni possono degradare
3. **WAN migration limited** --> la migrazione in una Wide Area Network (es. tra data center geograficamente distanti) è più complessa e supportata da un numero limitato di hypervisor.  
Uno dei principali problemi riguarda la necessità di migrare le connessioni di rete tra infrastrutture diverse.

Ci concentriamo qui di seguito solo sulla migrazione di VM nello stesso data center/cluster.

---

Due approcci per effettuare la migrazione di una VM:
- **Cold Migration** == consiste nello shutdown della VM sull'host sorgente, trasferire l'immagine della VM sull'host di destinazione e riavviare la VM --> **downtime significativo** e **l'immagine della VM può essere grande ma banda di rete limitata**
- **Live Migration** == si cerca di ottenere **minimal downtime** per le applicazioni (NB. non implica zero downtime, l'obiettivo è ridurlo quanto più possibile!)

La live migration è usata massicciamente nelle infrastrutture cloud su larga scala (es. Google oltre 1kk migrazioni al mese).

## VM Live Migration
Prima di effettuare la migrazione vera e propria, è necessaria una fase preliminare: **setup phase**.

Attraverso un opportuno algoritmo di selezione si deve identificare: 
- **Source host**
- **Destination host**
- **VMs to migrate**

La scelta dipende dagli obiettivi che si vogliono raggiungere tramite migrazione, es. Load Balancing, efficienza energetica, server consolidation (es. le euristiche di bin packing viste con MAPE)

**What to migrate**:

Per trasferire una VM mantenendo la continuità delle applicazioni, si devono *migrare tre elementi fondamentali*: **Storage** (immagine del disco della VM), **Network connections** e **Memory** (sia RAM, che CPU state e registri).

<img src="imgs/1_33.png" alt="Virtualization Layer" width="400"/>

Non è quindi sufficiente trasferire solo l'immagine della VM perché bisogna preservare anche lo stato corrente della computazione e delle comunicazioni.

**How to migrate**:

L'obiettivo è mantenere una **migrazione trasparente alle applicazioni in esecuzione nella VM**.  

Tuttavia, ottenere una trasparenza completa è difficile e può comunque verificarsi un periodo di indisponibilità --> il problema fondamentale come già detto è **minimizzare il downtime**.

Analizziamo separatamente la migrazione delle tre componenti

### Storage Live Migration
Aspetto più semplice della live migration.  
Qui l'elemento da rendere disponibile sull'host di destinazione è la **VM disk image**, che contiene il SO guest, le applicazioni e i dati memorizzati su disco virtuale. Si considerano due possibili scenari.

**With shared storage** --> se si dispone di un sistema di storage condiviso, si può memorizzare l'immagine della VM su una risorsa accessibile sia dall'host sorgente che da quello di destinazione.

Possibili soluzioni di questo tipo sono **SAN (Storage Area Network)** ossia rete dedicata all'accesso alle risorse di storage, **NAS (Network Attached Storage)** ossia dispositivo di memorizzazione accessibile tramite rete, oppure **file system distribuiti** come HDFS, GlusterFS, Ceph...

<img src="imgs/1_34.png" alt="Virtualization Layer" width="400"/>

**Without shared storage** --> in questo caso il VMM deve copiare l'immagine del disco virtuale nello storage dell'host di destinazione.  
Il trasferimento dell'immagine deve essere avviato prima della migrazione finale della memoria e delle connessioni di rete. Se il disco viene modificato durante la copia, occorrono chiaramente meccanismi aggiuntivi per mantenere consistente il contenuto.

<img src="imgs/1_35.png" alt="Virtualization Layer" width="400"/>

### Network Live Migration
Una VM dispone tipicamente di un **virtual IP address** e un **virtual MAC address**. Questi indirizzi possono essere diversi da IP e MAC dell'host fisico su cui la VM è eseguita.

Il VMM mantiene le informazioni di mapping tra gli indirizzi virtuali e le corrispondenti VM, con l'obiettivo di consentire alle applicazioni esterne di continuare a comunicare con la VM **anche dopo che questa è stata migrata su un altro host fisico**.

#### Source and destination hosts on a single switched LAN
Consideriamo il caso più semplice dove host sorgente e di destinazione si torvano nella stessa LAN switchata. 

In questo scenario la VM può mantenere sia il suo IP virtuale che il MAC virtuale, ma si deve informare la rete che la VM è stata spostata --> **unsolicited ARP reply**.  
Ricordiamo che il protocollo **ARP** (Address Resolution Protocol) permette di determinare il MAC associato a un certo IPv4 all'interno di una LAN. Per evitare di ripetere continuamente l'operazione gli host della LAN mantengono delle ARP cache.

Durante la migrazione viene usata una **unsolicited ARP reply**, ovvero una risposta ARP inviata (tipicamente dall'host di destinazione) senza che ci sia stata una specifica richiesta, con lo scopo di informare la rete della nuova locazione della VM.  
Allora lo switch potrà aggiornare la propria tabella di forwarding associando il MAC address della VM alla porta tramite cui ora è raggiungibile, e gli altri host della LAN aggiorneranno le proprie ARP cache.

Durante il trasferimento possono perdersi alcuni pacchetti già in transito nella rete (**in-flight packets**), ma se la migrazione è veloce, il numero di pacchetti dovrebbe essere limitato e si fa affidamento ai meccanismi di ritrasmissione TCP per recuperare i dati persi.

#### Source and destination hosts on different networks
In questo caso il problema diventa più complesso, tre possibili soluzioni:
1. **Network layer forwarding** --> si usano meccanismi di inoltro dei pacchetti a livello di rete per indirizzare il traffico verso la nuova locazione della VM (es. forwarding, NAT o tunneling)
2. **Update DNS records** --> se la VM è raggiungibile tramite un hostname, possiamo aggiornare i record DNS affinché il nome sia associato al nuovo IP.  
Il problema è che le info DNS possono restare nelle cache dei resolver per un certo **TTL** --> l'aggiornamento potrebbe non essere immediatamente visibile a tutti i client... per risolvere il problema può essere necessario mantenere temporaneamente un meccanismo di redirecting del traffico nella sorgente.
3. **Usare un Load Balancer davanti alle VM** --> i client contattano il LB, che si occupa di inoltrare le richieste verso la VM --> dopo la migrazione è il LB a dover conoscere la nuova collocazione della VM

### Memory Live Migration
Quando si parla della migrazione della memoria non si intende solo il trasferimento della RAM, ma anche di tutto lo stato della computazione, comprendente quindi:
- **Memory Pages** 
- **Stato della CPU** (incluso il contenuto dei registri)
- **Device driver state** (stato dei dispositivi virtuali e relativi driver)


#### Pre-copy approach
La prima tecnica considerata è il **pre-copy approach**, che è quella più comunemente usata per la live migration delle VM.

Tre fasi:

**Pre-copy phase** --> l'hypervisor copia iterativamente le pagine di memoria della VM sorgente verso quella di destinazione.  
L'aspetto cruciale è che **la VM sorgente continua ad essere in esecuzione durante il trasferimento** --> le applicazioni possono continuare a leggere e modificare le pagine di memoria (creando **dirty pages**) --> è per questo motivo che l'approccio è iterativo (prima iterazione, tutte le pagine trasferite, alle successive solo quelle modificate durante la precedente iterazione).

**Stop-and-copy phase**: durante questa fase
1. La VM sorgente viene sospesa
2. vengono trasferite le ultime dirty pages
3. viene trasferito lo stato della CPU
4. viene trasferito lo stato dei device driver

Sospendendo la VM, le applicazioni non possono più modificare le pagine di memoria --> si può completare il trasferimento, ma **in questa fase inizia il downtime**.

La durata del downtime può variare dai millisecondi ai secondi, a seconda di fattori come *dimensione della memoria*, *banda di rete disponibile*, *application memory workload*...

**Commitment and reactivation phases**: una volta completato il trasferimento della VM, questa può essere riattivata sull'host di destinazione. Le applicazioni riprendono da dove erano rimaste sospese, e le comunicazioni di rete vengono reindirizzate verso la nuova locazione della VM.

A questo punto la VM sorgente può essere eliminata, liberando le risorse sull'host di origine. Se l'obiettivo della migrazione era il consolidamento dell'infrastruttura e l'host sorgente non ospita più altre VM, lo si può anche spegnere.

<img src="imgs/1_36.png" alt="Virtualization Layer" width="400"/>

Si distinguono quindi le metriche fondamentali di **Migration Time** (tempo complessivamente necessario per completare la migrazione) e **Downtime** (intervallo nel quale le applicazioni della VM non sono disponibili).

La tecnica di pre-copy è ampiamente supportata dagli hypervisor e piattaforme di virtualizzazione, come KVM, VMware, Xen, Google Compute Engine...

---

Il principale **problema del pre-copy** è se **la VM ospita applicazioni caratterizzate da un uso intensivo della memoria** --> applicazioni **write-intensive**.  

Questo è chiaro: durante ogni iterazione della pre-copy, le applicazioni continuano a modificare le pagine già trasferite...

Per capire il problema si distinguono le quantità **Memory dirtying rate** (velocità con cui le applicazioni modificano le pagine di memoria) e **Memory transfer rate** (velocità con cui l'hypervisor riesce a trasferire le pagine all'host di destinazione).  
Se le pagine sono modificate più velocemente di quanto l'hypervisor riesca a trasferirle, il pre-copy rischia di **non convergere** ad una situazione dove restano poche pagine da copiare.

Ciò aumenta sia l'overhead di migrazione che potenzialmente il downtime della fase finale.

Quindi pre-copy **risulta efficace** epr applicazioni caratterizzate da operazioni di lettura (**read-intensive** workloads).

#### Post-copy approach
Mentre nel pre-copy trasferiamo la memoria prima di riattivare la VM, qui la VM viene riattivata sull'host di destinazione **prima di aver completato il trasferimento della memoria**.

Si procede come segue:
1. **CPU state and device state immediately transferred** --> la VM sorgente viene sospesa e si trasferiscono subito lo stato della CPU e lo stato dei dispositivi
2. **Il controllo dell'esecuzione della VM viene trasferito all'host di destinazione** --> le applicazioni sono riattivate sulla nuova macchina fisica
3. **Memory transfer: fetched on-demand as needed by the running VM** --> le pagine di memoria non ancora disponibili vengono recuperate quando richieste dalle applicazioni in esecuzione sulla VM di destinazione

Supponiamo che un'applicazine in esecuzione sulla VM di destinazione tenti di accedere a una pagina di memoria non ancora trasferita --> l'accesso genera un **page fault**, che viene intercettato dall'hypervisor e gestito **recuperando la pagina dall'host sorgente**.

Questo meccanismo è di tipo **pull** perché è l'host di destinazione a richiedere le pagine di memoria necessarie.

<img src="imgs/1_37.png" alt="Virtualization Layer" width="400"/>

Con il pre-copy al contrario l'approccio era di tipo **push**: l'host sorgente inviava le pagine di memoria all'host di destinazione prima che le applicazioni fossero riattivate.

---

**Vantaggio post-copy**: **Downtime e Migration time ridotti** --> il downtime si riduce perché prima di riattivare la VM sull'host di destinazione non si deve trasferire tutta la memoria, ma è sufficiente trasferire lo stato essenziale della computazione (CPU state e device state).  
Inoltre si evita il problema delle dirty pages che caratterizzavano il pre-copy

**Svantaggi post-copy**:
- **Degrado delle prestazioni a causa dei page fault che devono essere gestiti attraverso la rete**
- **Failure during migration** --> durante il post-copy una parte dello stato della VM si trova sull'host di destinazione, mentre una parte della memoria sul sorgente --> l'host sorgente non può esser spento prima che tutte le pagine siano trasferite.  
Se l'host sorgente subisce un guasto in questa fase, le pagine ancora non trasferite potrebbero andare perse, compromettendo tutta la VM.

#### Hybrid approach
Cerca di combinare post-copy e pre-copy cercando di sfruttarne i vantaggi e limitarne gli svantaggi. Ricordiamo che
- nel pre-copy, le applicazioni write-intensive possono causare un numero elevato di ritrasmissioni delle pagine, rendendo inefficiente la fase iterativa.
- nel post-copy, invece, le applicazioni possono subire un degrado significativo delle prestazioni a causa dei page fault che devono essere risolti attraverso la rete.

Lo si può considerare come **una forma di post-copy, preceduta però da una fase di pre-copy limitata**.  
Si trasferisce cioè un insieme opportunamente selezionato di pagine di memoria prima di riattivare la VM sull'host di destinazione.

Per identificare **quali pagine trasferire** si può sfruttare il **principio di località degli accessi in memoria** (**locality**): le pagine accedute frequentemente/recentemente ahnno maggiore probabilità di essere utilizzate anche post-migrazione.

Si cerca quindi di identificare il **working set** dell'applicazione (i.e. le pagine di memoria usate attivamente in un certo periodo temporale da questa) --> trasferendo preventivamente queste pagine, si riduce il numero di page fault dopo la riattivazione della VM.

Quindi le fasi della hybrid migration sono:
1. **Bounded pre-copy** --> viene trasferito un sottinsieme delle pagine di memoria, selezionando quelle più utilizzate
2. **VM pause and state transfer** --> si sospende la VM sorgente e si trasferiscono stato CPU e stato dei device
3. **Resume della VM**
4. **Post-copy**: le pagine non ancora disponibili vengono recuperate on-demand 

Il **vantaggio** dell'approccio ibrido è quindi che **riduce il numero di page fault da gestire tramite la rete** e allo stesso tempo *cerca di evitare un numero eccessivo di trasferimenti iterativi dalla memoria* dato che la fase di pre-copy è limitata.

---

Riassumendo:

<img src="imgs/1_38.png" alt="Virtualization Layer" width="400"/>

<img src="imgs/1_39.png" alt="Virtualization Layer" width="400"/>

Attenzione al fatto che nella figura non bisogna considerare la lunghezza degli intervalli (come detto nel post-copy il downtime è generalmente ridotto...), il punto è mostrare **quando avviene il trasferimento della memoria rispetto alla sospensione e riattivazione della VM**.

---

Nonostante l'esistenza degli approcci alternativi, **pre-copy still dominates in terms of support and usage**.