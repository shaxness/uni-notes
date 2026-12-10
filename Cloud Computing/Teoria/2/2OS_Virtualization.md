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

# Docker