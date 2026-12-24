Le piattaforme di **Container Orchestration** permettono di gestire il deployment di applicazioni fatte di più container su cluster di nodi di grandi dimensioni.

Consentono in particolare di **configurare le applicazioni containerizzate**, **fare provisioning delle risorse necessarie**, **effettuare deployment dei container**, **monitorare le applicazioni** e **controllare e adattare dinamicamente le applicazioni in esecuzioni**.

A differenza di Docker Compose, utilizzato per gestire applicazioni multi-container ma su singolo nodo, Kubernetes guarda a cluster di nodi. Si tratta della piattaforma di Container Orchestration maggiormente diffusa (una possibile alternativa è Docker Swarm, ma meno utilizzata).

---

L'introduzione dei container ha determinato un cambiamento nell'organizzazione dei data center: da *machine-oriented* (organizzazione incentrata sugli host fisici che ospitano le applicazioni) a *application-oriented*.  
L'obiettivo di Google era sfruttare la tecnologia dei container ma su larghissima scala, gestendo miliardi di container a settimana. 

In questo senso prima di Kubernetes, Google aveva sviluppato due sistemi proprietari di orchestrazione dei container: Borg e Omega.  
Kubernetes nasce da Google come open source nel 2014, e riprende molti dei concetti introdotti da questi sistemi. Originariamente quindi sviluppato da Google, oggi è progetto della Cloud Native Computing Foundation CNCF.

**Kubernetes** (abbreviato **K8s**) è piattaforma open-source per automatizzare deployment, scaling e gestione di applicazioni containerizzate su cluster di nodi host. 

Le principali caratteristiche di Kubernetes sono:
- **Portable**: può essere usato in ambienti public, private e hybrid cloud, nonché multi cloud oppure direttamente su macchine fisiche (*bare metal*);
- **Extensible**: presenta architettura modulare dove i componenti possono essere configurati, estesi o sostituiti con altri;
- **Self-healing e Self-optimizing**: integra meccanismi di *auto-placement*, *auto-restart* e *autoscaling* (ci si ricollega in questo senso ai **self-adaptive software systems** già studiati...) 

Kubernetes è quindi in grado di adattare autonomamente l'infrastruttura e deployment delle applicazioni al variare delle condizioni operative. Kubernetes può anche essere offerto come servizio cloud --> in tal caso la gestione della piattaforma Kubernetes è parte dell'infrastruttura sottostante delegata al provider.

---

### Pods

Il **Pod** è la più piccola unità computazionale di cui è possibile effettuare deployment in Kubernetes. Un Pod è fatto di uno o più container che siano **tightly coupled** e condividano il contesto di esecuzione.

<img src="imgs/5_1.png" alt="Pod" width="400"/>

I container appartenenti allo stesso Pod sono **co-located** (collocati sullo stesso nodo), **co-scheduled** (schedulati insieme) ed **eseguiti in un contesto condiviso** (--> condivisione della rete ed eventualmente di volumi di storage).  
In particolare *ogni Pod ha un proprio indirizzo IP* condiviso da tutti i container che ne fanno parte --> i container in uno stesso Pod possono comunicare tra loro tramite *localhost* ma porte differenti.

---

I Pod sono **effimeri**: quando un Pod gestito da un **Deployment** fallisce e deve essere sostituito, Kubernetes ne crea uno nuovo tipicamente con IP diverso.  
Ciò introduce il problema: come raggiungere un'applicazione se gli IP dei Pod che la compongono possono cambiare dinamicamente? Vedremo che la soluzione sta in una componente dell'architettura di Kubernetes chiamata **Service**.

Gli utenti possono organizzare i Pod tramite **Labels**. Un label è una coppia chiave-valore associata a un oggetto Kubernetes, usata per identificarne certe caratteristiche. Qui sotto alcuni esempi:
```text
role=frontend
stage=production
app=nginx
```
I **Selectors** permettono di selezionare un insieme di Pod in base a ceerte Labels: ad es. un Service può usare un Selector per identificare tutti i Pod aventi Label `app=nginx`.  
Si possono assegnare Label anche ai nodi del cluster, affinché si possano guidare le decisioni di placement dei Pod come vedremo.

### Kubernetes Architecture
L'architettura di Kubernetes è organizzata secondo un pattern **Master-Worker**.

Un **cluster Kubernetes** è fatto di:
- **Control Plane** (**Master**) responsabile della gestione e del controllo del cluster
- **Worker Nodes**: le macchine sulle quali vengono eseguite le applicazioni containerizzate. Ogni cluster possiede almeno un Worker Node.

<img src="imgs/5_2.png" alt="Kubernetes Architecture" width="400"/>

I Worker Node eseguono i container tramite un **Container Runtime**, che implementa la **CRI Container Runtime Interface**: si tratta di un'interfaccia standardizzata che permette a Kubernetes di interagire con diversi Container Runtime (ad es. `containerd`, usato anche da Docker).

A partire dalla 1.24 di Kubernetes, Docker Engine non è più supportato direttamente, tuttavia le immagini costruite tramite Docker possono continuare ad esser eseguite in Kubernetes tramite runtime compatibili come `containerd`.

#### Control Plane

Il **Control Plane** svolge come detto il ruolo di Master nel cluster, occupandosi di gestire lo stato del cluster, prendere decisioni globali (come lo *scheduling dei Pod*) e rilevare gli eventi che si verificano nel cluster, per poter reagire ad essi.

In ambienti reali può essere replicato per garantire **fault tolerance** e **alta disponibilità (high availability)**.

I principali componenti del Control Plane sono:
- **kube-apiserver**: espone le API di Kubernetes e rappresenta il frontend del Control Plane. I comandi impartiti dall'utente attraverso la CLI `kubectl` sono indirizzati proprio a questo componente kube-apiserver.
- **kube-scheduler** responsabile dello scheduling dei nuovi Pod: determina cioè su quale Worker Node allocare ogni Pod in base alla politica di placement
- **kube-controller-manager** che gestisce i principali controller di Kubernetes come il *Node Controller*, il *Deployment Controller* e il *Job Controller*.  
  I vari controller implementano dei **Control Loops** affinché si faccia convergere il *current state* del cluster verso il *desired state* definito dall'utente.
- **cloud-controller-manager**: una componente opzionale che integra le funzionalità specifiche del cloud provider utilizzato (ad es. può occuparsi del provisioning di LB forniti dalla piattaforma cloud)
- **etcd**: un datastore distribuito di tipo *key-value*, caratterizzato da **strong consistency** e **high availability**.  
  Questo datastore è sviluppato in Go e usa il protocollo di consenso **Raft** per gestire un log replicato.

Kubernetes usa **etcd** come **Backing Store**, i.e. sistema di memorizzazione di tutte le info relative allo stato del cluster (come configurazioni, applicazioni in esecuzione, Deplyment, placement dei Pod sui nodi etc...) --> non è il database usato dalle applicazioni, ma quello usato da Kubernetes stesso per gestire il cluster.

#### Worker Nodes
I **Worker Nodes** sono le macchine fisiche o virtuali che ospitano i Pod delle applicazioni. I loro componenti principali sono:
- **kubelet**: agente che controlla i Pod assegnati al nodo, assicurandosi che i relativi container siano in esecuzione con la configurazione richiesta
- **kube-proxy**: componente responsabile della gestione delle regole di rete del nodo, necessarie anche per consentire l'accesso ai Pod tramite i Service
- **Container Runtime** per l'effettiva esecuzione dei container 

### Kubernetes Terminology