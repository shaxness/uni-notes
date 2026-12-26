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
Con **Workload** si indica un'applicazione containerizzata in esecuzione su Kubernetes, tramite uno o più Pod.

Un **Deployment** è un oggetto Kubernetes che dichiara lo stato desiderato (*desired state*) di un'applicazione generalmente stateless.  
In particolare un Deployment specifica *le immagini dei container da utilizzare*, *la configurazione dei Pod* e *il numero di repliche desiderato*.

I Deployment consentono di fare **Scaling** (modificando il numero di repliche dei Pod), **Rollout** (i.e. effettuare aggiornamenti del codice applicativo in modo controllato) e **Rollback** (ritornare a una versione precedente di Deployment se necessario).  
Gli aggiornamenti possono anche essere fatti durante l'esecuzione dell'applicazione, tramite meccanismi come i Rolling Updates.

Il Deployment è tipicamente descritto tramite un file **YAML**, analogamente a quanto visto con Docker Compose. Ad es:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
```
è un Deployment che specifica di voler eseguire 3 repliche di un Pod contenente un container con immagine `nginx`.

Per applicare il Deployment si usa il comando:
```bash
kubectl apply -f deployment.yaml
```
secondo quindi un **approccio dichiarativo** (l'utente dichiara lo stato desiderato e Kubernetes si occupa di raggiungerlo e mantenerlo).

---

Come visto, ogni Pod possiede un proprio IP, ma l'insieme dei Pod che compongono un'applicazione può cambiare dinamicamente nel tempo (es. un Pod può essere creato dopo un'operazione di scaling, eliminato o sostituito in caso di crash).

Il **Service** è un'astrazione che definisce un insieme logico di Pod e una policy per accedervi. In particolare fornisce:
- IP stabile
- un nome DNS stabile
- un meccanismo di Load Balancing tra i Pod che compongono il Service

<img src="imgs/5_3.png" alt="Service" width="400"/>

In questo modo i client possono comunicare con il Service senza conoscere gli IP dei singoli Pod.

#### Hands on: Deployment
Vediamo un breve esempietto di Deployment di un server nginx. 
```bash
kubectl create deployment hello --image=nginx
```
crea un Deployment chiamato `hello`, usando un'immagine `nginx`. Non avendo specificato il numero di repliche, Kubernetes crea un solo Pod. Per visualizzare i Pod creati si può usare il comando `kubectl get pods`.

Per lo scaling:
```bash
kubectl scale deployment hello --replicas=3
```
stiamo specificano lo stato desiderato del Deployment, ci aspettiamo quindi che Kubernetes prima o poi porti il numero di repliche a 3 automaticamente.  
In questo esempio lo scaling è *manuale*, vedremo un esempio di autoscaling più avanti.

Esponiamo il Deployment tramite un Service:
```bash
kubectl expose deployment hello --type=NodePort --port=80
```
crea un Service di tipo `NodePort` che rende accessibile il servizio tramite anche tramite una porta dei nodi del cluster.  
Per visualizzare i Service `kubectl get services`.  

Si usa poi il Port Forwarding per accedere al servizio:
```bash
kubectl port-forward service/hello 8080:80
```
il comando crea un tunnel che permette di inoltrare le richieste dalla porta 8080 della propria macchina alla 80 del Pod selezionato tramite il Service --> il server nginx è quindi accessibile tramite `http://localhost:8080`.

Si mostra il meccanismo di *self-healing* eliminando manualmente uno dei pod:
```bash
kubectl delete pod <nome-pod>
```
Dato che il desired state definito dal Deployment prevede 3 replich --> Kubernetes rileva la presenza di un solo Pod e ne crea uno nuovo.

Per eliminare le risorse create:
```bash
kubectl delete deployment hello
kubectl delete service hello
```
### Pod Placement 
Il **Pod Placement** è il processo di assegnazione dei Pod ai nodi del cluster. Questa attività è svolta dal **kube-scheduler** (scheduler di default di Kubernetes): questo monitora la presenza di nuovi Pod ancora non assegnati ad alcun nodo (*unscheduled Pods*) e, secondo una specifica politica, individua il nodo più adatto per ciascun Pod.

In generale la politica adottata da Kubernetes per il placement è di tipo **euristico** e si articola in due fasi: **Filtering** e **Scoring**. 

Un Pod ad es. potrebbe richiedere una certa quantità di CPU e RAM, presenza o meno di SSD, specifiche caratteristiche hardware... (questi requisiti possono anche essere espressi tramite le Label associate ai nodi). Se nessun nodo soddisfa i requisiti --> il Pod resta in stato **Pending** in attesa che un nodo che le soddisfi diventi disponibile.

Lo scheduler assegna un punteggio ai nodi che hanno superato la fase di Filtering secondo diversi criteri (es. quantità di CPU disponibile o RAM, presenza sul nodo delle immagini dei container richieste dal Pod..) e il Pod viene assegnato al nodo con punteggio più alto. In caso di parità la scelta è *u.a.r.* tra i nodi con punteggio massimo.

Le politiche di Filtering e Scoring possono essere configurate tramite **Scheduler Plugins**, e si può inoltre integrare politiche di placement personalizzate tramite un **Custom Scheduler**.  

Altre politiche di placement sono affini a quelle già studiate parlando del problema del Bin Packing come **First Fit** per cui i nodi sono disposti in un certo ordine e il Pod è assegnato al primo nodo dotato di risorse sufficienti; o **Best fit** se si assegna al nodo che post-assegnazione lascia la minor quantità di risorse libere etc...

Le principali limitazioni della politica di placement di default e delle altre euristiche considerate sono:
- eventualità di **ambienti distribuiti geograficamente**: sono poco adatti in tal caso dato che le latenze di rete non sono trascurabili
- non tengono conto del **consumo energetico e le emissioni associate alle sorgenti energetiche**
- offrono un supporto limitato alla **sicurezza**
- non considerano la presenza di **molteplici varianti dello stesso microservizio**

### Kubernetes Autoscaling

Kubernetes permette di fare autoscaling a diversi livelli dell'architettura: **Cluster auto-scaling**, **Horizontal Pod Autoscaling** e **Vertical Pod Autoscaling**.

Ogni autoscaler opera secondo la logica di un **MAPE loop**, già visto parlando dei sistemi software autoadattativi.

#### Cluster Autoscaler
Il **Cluster Autoscaler** modifica dinamicamente il numero di nodi del cluster in base al carico di lavoro: **scale-out** per cui si aggiungono nodi quando alcuni Pod in stato **Pending**; **scale-in** se nodi sottoutilizzati per un certo periodo di tempo (a patto che i relativi Pod possano esser ricollocati su altri nodi).

Una limitazione importante è che **le decisioni del Cluster Autoscaler si basano sulle richieste delle risorse dei Pod, e non sul loro effettivo utilizzo delle risorse al runtime** (es. se un Pod chiede 2 CPU ma in realtà ne usa mediamente 0.5, comunque l'autosceler considererà principalmente le 2 richieste...)

Per effettuare lo scaling del cluster inoltre bisogna ovviamente avere un'infrastruttura sottostante che supporti il provisioning dinamico di nodi (ad es. un cloud provider).  
Una possibile alternativa al Cluster Autoscaler è **Karpenter**, che permette anche di scegliere il tipo di nodi da creare in base alle caratteristiche dei Pod da schedulare (es. tipo di CPU, RAM, GPU, SSD etc...).

#### Vertical Pod Autoscaler VPA e Horizontal Pod Autoscaler HPA
Il **VPA** modifica le quantità di risorse assegnate ai Pod dinamicamente, in particolare CPU e RAM. Le decisioni di scaling sono prese in base allo **storico** dell'uso delle risorse da parte dei Pod.

Si usa in particolare un **Decaying Histogram**, un istogramma nel quale le osservazioni più recenti hanno peso maggiore rispetto alle più vecchie. 

Nelle versioni più recenti un importante miglioramento è stato l'**in-place Resource Updates**, i.e. la possiblità di modificare le risorse senza dover necessariamente ricreare il Pod. Se l'aggiornamento in-place non è possibile (es. a causa dell'insufficienza di risorse sul nodo) --> il VPA può ricorrere all'**eviction** del Pod e quindi alla sua ricreazione con relativa nuova configurazione.

---

L'**HPA** modifica dinamicamente il numero di repliche dei pd di un Deployment o di un StatefulSet (oggetto Kubernetes usato per gestire applicazioni stateful).

L'HPA acquisisce periodicamente le metriche legate ai Pod (tipicamente tramite un Metrics Server), analizza i valori osservati e aggiorna eventualmente il numero desiderato di repliche, creando nuovi Pod senza interferire con quelli già in esecuzione in caso di scale-out o eliminando Pod in caso di scale-in.

L'HPA è eseguito all'interno del **kube-controller-manager**.

La politica adottata è di tipo euristico ed è un tipo di politica **threshold-based** già vista nella prima parte del corso; il numero desiderato di repliche si determina con la formula:
$$N_{\text{desired}} = \lceil  N_{\text{current}} \cdot \frac{M_{\text{current}}}{M_{\text{target}}}\rceil$$
es. supponiamo di avere 1 replica attiva, 90% di CPU usata e un target del 70% --> otteniamo:
$$N_{\text{desired}} = \lceil 1 \cdot \frac{90}{70}\rceil =  \lceil 1.2857 \rceil =  2$$
per cui viene creata una nuova replica.

Come già visto studiando le politiche reattive di scaling, un problema possibile di questi approcci è la possibile **instabilità del sistema** se le operazioni di scaling sono troppo frequenti --> per limitare le oscillazioni dle numero di repliche, Kubernetes introduce una **stabilization time window**.

### Kubernetes Distributions and useful tools
Esistono diverse modalità per usare Kubernetes:
- **Vanilla**: versione originaledi Kubernetes (*upstream Kubernetes*). Si può installare ad es. via `kubeadm`
- **Distribuzioni pure**: distribuzioni precompilate di Kubernetes che ne semplificano l'installazione (es. Charmed Kubernetes)
- **Plus Distributions**: integrano Kubernetes con altre tecnologie come i Container Runtime, SO e componenti aggiuntivi del Control Plane (es. Red Hat OpenShift, Rancher)
- **Kubernetes as a Service** se offerto come servizio gestito da un cloud provider (es. Amazon EKS, Google GKE, Azure AKS)
- **Limited-purpose Distributiions** per distro orientate a specifici scenari d'uso (es. per local development e testing Docker Desktop, kind, Minikube; per ambienti con risorse limitate, Edge e IoT ci sono MicroK8s, K3s...).  
  Per il progetto, al fine di sperimentare Kubernetes su una singola macchina, si consiglia in particolare **kind** e **Minikube**.

Oltre a `kubectl` esistono altri due principali strumenti utili:
- **Metrics Server** per raccogliere metriche legate alle risorse usate dai container. In particolare:
  1. raccoglie le metriche dai kubelet presenti nei Woker Nodes
  2. le rende disponibili via Metrics API del kube-apiserver
  3. permette ai componenti di autoscaling, come HPA e VPA, di usarle
- **Helm**: si tratta di un Package Manager in Kubernetes, usato per automatizzare e semplificare la gestione del ciclo di vita delle applicazioni.  
  In particolare consente di organizzare le configurazioni dei Deployment in pacchetti riutilizzabili detti **helm charts**.

  