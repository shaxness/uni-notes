In questa lezione si studia il secondo modello di Network Formation Game: il **Local Connection Game (LCG)** (introdotto nell'articolo *On a Network Creation Game* del 2003 da Fabrikant et al.)

Come nella lezione precedente vogliamo studiare la formazione di reti da parte di agenti egoistici, analizzando la qualità degli equilibri tramite PoA e PoS.  
Vedremo che questo modello presenta proprietà molto diverse dal GCG e richiede tecniche di dimostrazione diverse.

# Local Connection Game
Nei LCG i giocatori vogliono perseguire due obiettivi contrastanti:
- minimizzare il costo sostenuto per costruire la rete
- garantire che la rete offra loro elevata qualità di servizio, misurata in termini di distanza dagli altri giocatori.

I **players** sono gli $n$ nodi della rete che si vuole costruire.  
La **strategia** è la seguente: ogni giocatore $u$ può decidere di acquistare un sottinsieme arbitrario degli $n-1$ archi a lui incidenti.

A differenza del GCG quindi non si ha un grafo iniziale sul quale scegliere i cammini: qui ogni giocatore può scegliere arbitrariamente quali archi acquistare tra tutti i potenziali archi che lo collegherebbero a qualsiasi altro giocatore --> si parla di *local* proprio perché ogni giocatore può acquistare solo archi incidenti a sé stesso.

Ogni volta che tutti i giocatori hanno scelto le loro strategie, otteniamo un profilo $S = (S_1, S_2, ..., S_n)$ al quale corrisponde una rete $G(S) = (V, E)$ --> il grafo risultante è **non diretto e non pesato**.  

In particolare l'arco $(u, v)$ appartiene alla rete se almeno uno dei due giocatori $u$ o $v$ ha deciso di acquistarlo e può essere attraversato da tutti i giocatori.

Per il **payoff**, ogni arco ha costo $\alpha \ge 0$, fissato per una singola istanza del gioco.  
Si indicano poi con:
- $n_u$: numero di archi acquistati dal giocatore $u$
- $dist_{G(S)}(u, v)$: distanza tra $u$ e $v$ nella rete risultante $G(S)$

Possiamo quindi definire il payoff del giocatore $u$ come **costo** da minimizzare:
$$\boxed{cost_u(S) = \alpha n_u + \sum_{v \in V} dist_{G(S)}(u, v)}$$
quindi la funzione costo è fatta di un termine di building ($\alpha n_u$, dipende solo dalla strategia di $u$) e un termine di routing (che invece dipende dalle strategie di tutti i giocatori) --> sanity check sulla funzione di payoff, dipende da tutti, apposto.

Il parametro $\alpha$ in particolare permette di bilanciare l'importanza delle due componenti (più è grande, più il giocatore deve stare "attento" a quanti archi comprare)

## Rete stabile e social cost
Un grafo $G$ si dice **stabile** per un certo valore di $\alpha$ se esiste un profilo di strategie $S$ tale che $G(S) = G$ e $S$ è un equilibrio di Nash --> nessun giocatore ha quindi interesse a modificare unilateralmente l'insieme di archi che acquista.

Come funzione sociale, al solito, scegliamo la somma dei costi individuali dei giocatori:
$$SC(S) = \sum_{u \in V} cost_u(S)$$
una rete allora sarà **socialmente ottima** se minimizza questa funzione sociale.

---

Vediamo un esempio per aver più chiaro il modello:

<img src="imgs/3_1.png" width="400">

Qui il giocatore $u$ inizialmente aveva acquistato un solo arco, e la somma delle sue distanze dagli altri nodi era pari a 13 --> $cost_u(S) = \alpha + 13$.

Per avvicinare i nodi più lontani da lui $u$ potrebbe acquistare un nuovo arco verso il nodo a lui più lontano --> la distanza da tutti si riduce e diventa 9, ma avendo acquistato un arco in più il suo costo diventa $cost_u(S') = 2\alpha + 9$.

La deviazione risulta conveniente quindi in base al valore di $\alpha$, in particolare se $2\alpha + 9 < \alpha + 13 \Rightarrow \alpha < 4$...

(altro esempio sulle slide con $\alpha$ fissato: in generale l'idea è che un giocatore può cambiare strategia aggiungendo, rimuovendo o sostituendo uno o più archi.. tipicamente ci si vuole collegare a nodi centrali alla rete per diminuire le distanze dagli altri giocatori, ma questo ha un costo che dipende sempre da $\alpha$)

---

Si fanno alcune osservazioni sulle reti stabili del modello:

**Oss. 1**: nel costo sociale ogni distanza è conteggiata due volte.  
Infatti la distanza tra $u$ e $v$ compare sia nello usage cost di $u$ che in quello di $v$.

**Oss. 2**: in una rete stabile, per $\alpha \gt 0$, ogni arco viene acquistato da un solo giocatore.  
Se infatti entrambi gli estremi acquistassero lo stesso arco --> uno dei due potrebbe rimuoverlo, risparmiando $\alpha$ senza comunque modificare la rete e quindi aumentare lo usage cost.

**Oss. 3**: ogni rete stabile deve essere connessa.  
Assumendo infatti che $dist_G(u, v) = \infty$ se non esiste un cammino tra $u$ e $v$ --> un giocatore ha sempre interesse a comprare un arco verso un nodo in un componente connesso diverso dal suo per passare a un costo finito --> una rete disconnessa non può essere stabile.

Date queste osservazioni, possiamo riscrivere il costo sociale come:
$$\boxed{SC(S) = \alpha |E| + \sum_{u,v \in V} dist_{G(S)}(u, v)}$$
dove il primo addendo riflette il fatto che ogni arco viene acquistato da un solo giocatore e quindi il costo totale di building è $\alpha |E|$, mentre il secondo addendo riflette il fatto che ogni distanza viene conteggiata due volte (per ogni coppia di nodi ordinata $u, v$ --> sarà conteggiata nella somma anche per $v, u$).

## Socially optimal networks
Prima di studiare il PoA e PoS dobbiamo capire come è fatta una rete socialmente ottima al variare di $\alpha$.

Qui due grafi giocano un ruolo fondamentale: il **grafo completo** e la **stella**:

<img src="imgs/3_2.png" width="400">

Intuitivamente la clique minimizza le distanze tra nodi, mentre la stella il numero di archi garantendo comunque distanze molto piccole.

