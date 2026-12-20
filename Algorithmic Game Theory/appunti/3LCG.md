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

> **Lemma**: se $\alpha \le 2$ allora la rete socialmente ottima è il grafo completo, mentre se $\alpha \ge 2$ allora la rete socialmente ottima è la stella.
>
> **Dimostrazione**:
>
> Consideriamo una rete arbitraria $G = (V, E)$ con $|E| = m$ archi.  
> Vogliamo fornire un lower bound sul costo sociale --> il building cost è almeno $\alpha m$, mentre per quanto riguarda lo usage cost:
> - esistono $2m$ coppie di nodi adiacenti (distanza 1)
> - le rimanenti $n(n-1) - 2m$ coppie di nodi hanno distanza **almeno** 2
>
> Otteniamo così il seguente lower bound sul costo sociale:
> $$\begin{aligned}SC(G) &\ge \alpha m + 2m + 2(n(n-1) - 2m) \\ &= (\alpha - 2)m + 2n(n-1) = LB(m) \end{aligned}$$
> Ma questo LB coincide esattamente con il costo sociale della stella (quando $m = n-1$) e con quello della clique (quando $m = \frac{n(n-1)}{2}$).  
> Ciò perché in entrambi i grafi **tutte le coppie di nodi non adiacenti hanno distanza 2** (nel grafo completo non ci sono coppie di nodi non adiacenti) --> non entra in gioco la maggiorazione del costo sociale sulle distanze più grandi.
>
> A questo punto vogliamo trovare il valore di $m$ che minimizza il lower bound $LB(m)$, e si distinguono due casi rispetto ad $\alpha$:
> - se $\alpha \ge 2$ allora il coefficiente di $m$ (sarebbe $(\alpha -2)m$) è non negativo --> il numero di archi che minimizza il LB è il più piccolo possibile, cioè $m = n-1$ --> ma $LB(n-1)$ coincide con il costo sociale della stella, quindi la stella è ottima
> - se $\alpha \le 2$ allora il coefficiente di $m$ è non positivo --> il numero di archi che minimizza il LB è il più grande possibile, cioè $m = \frac{n(n-1)}{2}$ (grafo completo) --> ma $LB\left(\frac{n(n-1)}{2}\right)$ coincide con il costo sociale della clique, quindi la clique è ottima
>
> $$OPT \ge \min_{m} LB(m) = LB(n-1) \text{ se } \alpha \ge 2$$
> $$OPT \ge \min_{m} LB(m) = LB\left(\frac{n(n-1)}{2}\right) \text{ se } \alpha \le 2$$
> $\blacksquare$

Le formule del costo sociale di clique e stella saranno utili successivamente:
- **Clique**:
  $$SC(K_n) = \alpha \frac{n(n-1)}{2} + n(n-1)$$
- **Stella**:
  $$SC(T) = (\alpha - 2)(n-1) + 2n(n-1)$$

### Stabilità della clique e della stella
Abbiamo caratterizzato la soluzione ottima in funzione di $\alpha$, ma ora vogliamo capire quanto queste due reti rappresentano anche NE.

> **Lemma**: se $\alpha < 1$ allora il grafo completo è stabile, mentre se $\alpha \ge 1$ allora qualsiasi stella è stabile.
>
> **Dimostrazione**:
>
> **Caso 1: $\alpha \le 1$ (grafo completo)**
>
> Consideriamo il grafo completo assegnando arbitrariamente il possesso degli archi ai giocatori, a patto che ogni arco sia acquistato da un solo giocatore.  
> Allora un giocatore non può migliorare acquistando altri archi, perché sono già tutti presenti.
>
> Supponiamo allora che un giocatore $u$ decida di rimuovere $k$ archi da lui acquistati --> il suo building cost diminuisce di $\alpha k \le k$, ma la sua distanza dai $k$ nodi corrispondenti aumenta di almeno 1 per ciascun nodo (passa da 1 ad almeno 2) --> lo usage cost aumenta $\gt k$ --> nessun giocatore ha interesse a rimuovere archi, quindi il grafo completo è stabile per $\alpha \le 1$.
>
> **Caso 2: $\alpha \ge 1$ (stella)**
>
> Consideriamo il profilo di strategie dove il centro $c$ della stella paga per tutti e acquista tutti gli archi --> il centro non ha interesse a rimuovere archi, in quanto così facendo disconnetterebbe alcuni nodi ottenendo usage cost infinito.
>
> Consideriamo invece una foglia $v$ --> l'unica deviazione potenzialmente conveniente consiste nell'acquistare archi verso altre foglie --> se $v$ acquista $k$ archi:
> - il building cost aumenta di $\alpha k \ge k$
> - lo usage cost diminuisce di $k$, in quanto avvicinerebbe $k$ nodi alla distanza 1 invece che 2
>
> Ma quindi la deviazione non è conveniente, quindi la stella è stabile per $\alpha \ge 1$.
>
> $\blacksquare$

Ricapitolando, possiamo riassumere i Lemmi appena dimostrati nel seguente modo:

<img src="imgs/3_3.png" width="400">

Inoltre i risultati appena visti dimostrano che **anche il LCG ammette sempre ($\forall \alpha$) almeno un NE in strategie pure**.

## PoS 
> **Teorema**: nel Local Connection Game:
> $$ \boxed{\begin{cases} PoS = 1 & \text{se } \alpha < 1 \\ PoS \le \frac{4}{3} & \text{se } 1 \le \alpha < 2 \\ PoS = 1 & \text{se } \alpha \ge 2 \end{cases}}$$
>
> **Dimostrazione**:
>
> Si utilizzano i due lemmi precedenti:
> - $\alpha \le 1$ --> il grafo completo è sia socialmente ottimo che stabile --> PoS = 1
> - $\alpha \ge 2$ --> la stella è sia socialmente ottima che stabile --> PoS = 1
>
> **Caso 3**: $1 \lt \alpha \lt 2$  
> In questo caso il grafo completo $K_n$ è socialmente ottimo, ma la stella $T$ è la soluzione stabile.
>
> Non sappiamo se la stella sia il miglior NE, ma sappiamo che è un equilibrio --> possiamo usare il suo costo sociale per ottenere un upper bound sul PoS:
> $$PoS = \frac{SC(T)}{SC(K_n)}$$
> Sostituendo con le formule ricavate in precedenza:
> $$PoS \le \frac{(\alpha - 2)(n-1) + 2n(n-1)}{\alpha \frac{n(n-1)}{2} + n(n-1)}$$
> Questo rapporto è massimizzato per $\alpha \to 1$, quindi sostituendo $\alpha = 1$ otteniamo:
> $$\begin{aligned}PoS &\le \frac{-(n-1) + 2n(n-1)}{\frac{n(n-1)}{2} + n(n-1)}\\
&\le \frac{2n - 1}{\frac{3}{2}n} \\
&\le \frac{4n - 2}{3n} \lt  \frac{4}{3} \end{aligned}$$
>$\blacksquare$

Abbiamo cioè dimostrato che, indipendentemente dal numero di giocatori e dal valore di $\alpha$, $PoS \le \frac{4}{3}$  
(a differenza del GCG dove il PoS cresceva **logaritmicamente** con il numero di giocatori, qui abbiamo un bound costante!).

## PoA
Per $\alpha \lt 1$, è evidente che il grafo completo è l'unica rete stabile: se due nodi fossero infatti adiacenti, allora uno dei due potrebbe acquistare l'arco che li collega, sostenendo un costo inferiore a 1 e diminuendo lo usage cost almeno di 1, pertanto:
$$ \alpha \lt 1 \Rightarrow PoA = 1$$
Per valori maggiori di $\alpha$ invece l'analisi è più complessa... prima di procedere ricordiamo due nozioni di teoria dei grafi:
- Il **diametro** di un grafo $G$ è la massima distanza tra due suoi nodi:
  $$diam(G) = \max_{u, v \in V} d_G(u, v)$$
  in particolare il diametro di una stella è 2, mentre quello di un grafo completo è 1.
- Un arco $e$ di un grafo connesso $G = (V, E)$ è detto **cut edge** (o **bridge**) se la rimozione di $e$ da $G$ produce un grafo disconnesso
  
  <img src="imgs/3_4.png" width="400">

Una proprietà importante è che **un grafo con $n$ nodi possiede al più $n-1$ cut edges**: i cut edges infatti non possono appartenere a cicli, quindi il sottografo formato dai soli cut edges è un albero (che ha $n-1$ archi).

> **Teorema**: nel Local Connection Game il PoA è al più:
> $$\boxed{Poa = O(\sqrt\alpha)}$$
> per $\alpha \ge 1$.

Per dimostrare il risultato si usano due lemmi:  
> **Lemma 1**: il diametro di una qualsiasi rete stabile è al più $2\sqrt\alpha$.

> **Lemma 2**: il costo sociale di qualsiasi rete stabile con diametro $d$ è al più $O(d)$ volte il costo sociale ottimo

Combinando i due lemmi otteniamo direttamente il Teorema: infatti poiché il PoA è il rapporto tra il costo sociale di una rete stabile nel caso peggiore e quello ottimo, allora saremo sicuri che qualsiasi rete stabile ha al più costo sociale pari a $O(d) = O(\sqrt\alpha)$ volte il costo sociale ottimo, quindi il PoA è al più $O(\sqrt\alpha)$.

### Dimostrazione Lemma 1
> **Lemma 1**: il diametro di una qualsiasi rete stabile è al più $2\sqrt\alpha$.
>
> **Dimostrazione**:
>
> Consideriamo una rete stabile $G$ e due nodi arbitrari $u, v$.  
> Consideriamo un cammino minimo da $u$ a $v$ e sia $k$ tale che:
> $$2k \le d_G(u,v) \le 2k + 1$$
> Per semplicità, assumeremo che la distanza effettiva sia proprio $2k$ (il caso dispari è analogo).
>
> Analizziamo cosa accadrebbe se il giocatore $u$ acquistasse direttamente l'arco $(u, v)$:
>
> <img src="imgs/3_5.png" width="400">
>
> l'acquisto di un nuovo arco comporta un aumento del building cost pari ad $\alpha$.
>
> Tuttavia, le distanze tra $u$ e almeno $k$ nodi lungo il cammino diminuiscono!
>
> <img src="imgs/3_6.png" width="400">
>
> La diminuzione complessiva dello usage cost è quindi almeno di:
> $$\begin{aligned}
> (2k - 1) + (2k - 3) + ... + 1 \\ =  \sum_{i=1}^{k} (2i - 1) = k^2
> \end{aligned}$$
> (questa è la sommatoria notevole dei primi $k$ numeri dispari pari a $k^2$: per ricordarla basta fare un quadrato (1), aggiungere a dx, sx e sotto altri tre quadrati (3) e la somma è $2^2 = 4$ e così via...)
>
> Ma poiché la rete era stabile, l'acquisto dell'arco non poteva essere conveniente, deve cioè valere che:
> $$\alpha \ge k^2 \Rightarrow k \le \sqrt\alpha$$
> Ma ricordando che $d_G(u, v) \le 2k + 1$, otteniamo:
> $$d_G(u, v) \le 2k + 1 \le 2\sqrt\alpha + 1$$
> e poiché il ragionamento vale per ogni coppia di nodi, segue che:
> $$\boxed{diam(G) \le 2\sqrt\alpha + 1}$$
>
> $\blacksquare$
>
 (l'idea della dimostrazione è sostanzialmente che in una rete stabile non possono esserci due nodi troppo lontani, altrimenti sarebbe conveniente per qualche gicoatore acquistare un nuovo arco per ridurre significativamente il proprio usage cost)

### Dimostrazione Lemma 2
> **Lemma 2**: il costo sociale di qualsiasi rete stabile con diametro $d$ è al più $O(d)$ volte il costo sociale ottimo.

L'**idea della dimostrazione** è la seguente.  

Si fornisce anzitutto un semplice lower bound sull'ottimo: qualsiasi rete connessa deve avere almeno $n-1$ archi e qualsiasi coppia di nodi distinti deve essere almeno a distanza 1, quindi:
$$OPT \ge \alpha(n-1) + n(n-1)$$
in particolare cioè $OPT \ge \alpha(n-1)$ e $OPT = \Omega(n^2)$.

A questo punto suddividiamo gli archi in due categorie:
- $E_{cut}$ == insieme dei cut edges della rete stabile
- $E_{non-cut}$ == insieme dei rimanenti archi della rete stabile

Potremo allora scrivere (usando la forma dello usage cost dal punto di vista del numero di archi):
$$
SC(G)=
\underbrace{\sum_{u,v}d_G(u,v)}_{\text{usage cost}}
+
\underbrace{\alpha|E_{cut}|}_{\text{cut edges}}
+
\underbrace{\alpha|E_{non-cut}|}_{\text{non-cut edges}}
$$
dove i primi due termini sono facilmente limitabili:
$$\sum_{u,v}d_G(u,v) \le d n (n-1) \le d \cdot OPT$$
$$\alpha|E_{cut}| \le \alpha(n-1) \le OPT$$
La parte più difficile è fornire un upper bound sul numero di non-cut edges, per farlo usiamo due proposizioni.

> **Proposizione 1**: sia $G$ una rete con diametro $d$ e sia $e = (u, v)$ un arco non cut edge di $G$.  
> Allora nel grafo $G - e$, la distanza di un qualsiasi nodo $w$ da $u$ aumenta al più di $2d$
>
> Formalmente:
> $$d_{G-e}(u, w) \le d_{G}(u, w) + 2d$$
>
> **Dimostrazione**:
> Consideriamo un albero BFS di $G$ radicato in $u$ contenente l'arco $e = (u, v)$ --> l'albero contiene tutti i cammini minimi da $u$ a tutti gli altri nodi.
>
> L'albero è diviso così in due sottoalberi: uno radicato in $u$ e uno radicato in $v$.
>
> Poiché $e$ non è cut edge di $G$ --> deve esistere necessariamente un altro arco $(x,y)$ che attraversa il taglio indotto dalla rimozione di $e$ dall'albero (se $e$ non è cut edge --> fa parte di un ciclo..)
>
> <img src="imgs/3_7.png" width="400">
>
> Se $w$ appartiene al sottoalbero radicato in $u$, allora la distanza da $u$ non aumenta (il suo cammino nel BFS non viene interrotto)
>
> Consideriamo quindi un nodo $w$ che invece appartiene al sottoalbero radicato in $v$ --> possiamo costruire un cammino alternativo da $u$ a $w$ come segue:
> $$u \leadsto x \to y \leadsto v \leadsto w$$
> Ma la lunghezza di questo cammino è:
> $$
> \begin{aligned}
> d_{G-e}(u,w)
&\leq d_G(u,x)+1\\
&\quad+d_G(y,v)+d_G(v,w)
\end{aligned}
> $$
> Ma $d_G(u,x) \le d$ e $d_G(y,v) \le d$ (**dove $d$ è il vecchio diametro del grafo, prima della rimozione di $e$**).  
> Inoltre, poiché il cammino da $u$ a $w$ passa per $(u,v)$ nel BFS --> $d_G(v, w) = d_G(u, w) - 1$ --> sostituendo:
> $$
> \begin{aligned}
d_{G-e}(u,w)
&\leq d+1+d+d_G(u,w)-1\\
&=d_G(u,w)+2d
\end{aligned}
> $$
>
> $\blacksquare$

> **Proposizione 2**: Sia $G$ una rete stabile e sia $F$ l'insieme di non-cut edges acquistati da un generico giocatore $u$. Allora:
> $$|F| \le \frac{2d(n-1)}{\alpha}$$
>
> **Dimostrazione**:
> Indichiamo con $k = |F|$ il numero di non-cut edges acquistati da $u$.
>
> Consideriamo un BFS tree radicato in $u$ contenente tutti questi archi:
> $$(u, v_1), (u, v_2), ..., (u, v_k)$$
> ed indichiamo con $n_i$ il numero di nodi appartenenti al sottoalbero radicato in $v_i$.
>
> <img src="imgs/3_8.png" width="400">
>
> Supponiamo allora che $u$ decida di rimuovere un arco $(u, v_i)$ --> poiché si tratta di un non-cut edge, il grafo resta connesso.
>
> Ma quindi il giocatore risparmia $\alpha$ sul building cost e può potenzialmente aumentare la propria distanza solamente dagli $n_i$ nodi del sottoalbero corrispondente.
>
> Ma per la proposizione 1, sappiamo che ogni distanza aumenta al più di $2d$ --> lo usage cost aumenta complessivamente al più di $2d n_i$.
>
> Poiché però $G$ era stabile, la rimozione non poteva essere conveniente, quindi deve valere:
> $$alpha \le 2d n_i$$
> e questo è vero per ogni arco in $F$.  
> Sommando le disuguaglianze per tutti gli $k$ archi acquistati da $u$ otteniamo:
> $$\alpha k \le 2d \sum_{i=1}^{k} n_i \le 2d(n-1)$$
> dove l'ultima disuguaglianza vale perché i sottoalberi sono tutti disgiunti.  
> Otteniamo così il risultato:
> $$ |F| = k \le \frac{2d(n-1)}{\alpha}$$
>
> $\blacksquare$

(l'idea della dimostrazione della Proposizione 2 è che un giocatore non può acquistare troppi archi non-cut, in quanto altrimenti potrebbe risparmiare eliminandone alcuni senza aumentare troppo le proprie distanze dagli altri nodi)

### Conclusione sul Lemma 2 e PoA
Ricordiamo che 
$$OPT \ge \alpha(n-1) + n(n-1)$$
e che
$$SC(G) = \sum_{u,v}d_G(u,v) + \alpha|E_{cut}| + \alpha|E_{non-cut}|$$
**Bound sullo usage cost**;  poiché il diametro è $d$:
$$\sum_{u,v}d_G(u,v) \le d n (n-1) \le d \cdot OPT$$
**Bound sul building cost**; sappiamo che $|E_{cut}| \le n-1$ e che per la Proposizione 2 ciascuno degli $n$ giocatori acquista al più $\frac{2d(n-1)}{\alpha}$ non-cut edges, quindi:
$$|E_{non-cut}| \le n \frac{2d(n-1)}{\alpha}$$
e quindi sostituendo:
$$
\begin{aligned}
\alpha|E|
&\leq\alpha(n-1)+2dn(n-1)\\
&\leq2d\big(\alpha(n-1)+n(n-1)\big)\\
&\leq2d\cdot OPT
\end{aligned}
$$
Combinando i bound sullo usage cost e sul building cost otteniamo:
$$SC(G) \le d \cdot OPT + 2d \cdot OPT = 3d \cdot OPT$$
Per cui
$$\frac{SC(G)}{OPT} \le 3d = O(d)$$
dimostrando così il Lemma 2.

---

Dal Lemma 1 sappiamo che qualsiasi rete stabile ah diametro $d \le 2\sqrt\alpha + 1$, mentre dal Lemma 2 che $\frac{SC(G)}{OPT} \le O(d)$, quindi combinando i due risultati otteniamo:
$$
\begin{aligned}
\frac{SC(G)}{OPT}
&\leq3(2\sqrt{\alpha}+1)\\
&=6\sqrt{\alpha}+3\\
&=O(\sqrt{\alpha})
\end{aligned}
$$
per $\alpha \ge 1$.

Dato che il risultato vale per qualsiasi rete stabile, vale anche per il peggior NE, ergo
$$\boxed{PoA = O(\sqrt\alpha)}$$
Questo è un upper bound del PoA, non di un risultato tight come quello che avevamo ottenuto per il Global Connection Game.

<img src="imgs/3_9.png" width="400">

## Computational complexity
Concludiamo analizzando la complessità computazionale del calcolo di una best response.

Nel GCG avevamo visto che fissate le strategie degli altri giocatori, un giocatore poteva calcolare la propria best response in tempo polinomiale tramite risoluzione di un problema di shortest path.

Nel LCG ciò non è più vero, come si vede dal seguente teorema:
> **Teorema**: Fissate le strategie di tutti gli altri giocatori, calcolare la best response di un giocatore nel Local Connection Game è NP-hard

La dimostrazione avviene mediante una riduzione da un problema NP-hard noto, il **Minimum Dominating Set**.

Dato un grafo non diretto $G = (V, E)$, un sottinsieme di nodi $U \subseteq V$ è un **dominating set** se ogni nodo che non appartiene a $U$ è adiacente ad almeno un nodo in $U$. Formalmente:
$$\forall v \in V \setminus U, \quad \exists u \in U : (u, v) \in E$$

<img src="imgs/3_10.png" width="400">

Il **Minimum Dominating Set Problem** consiste nel trovare un dominating set di cardinalità minima, ed è come detto un problema NP-hard (mentre la sua variante decisionale, dove si deve decidere se esiste un dominating set di cardinalità al più $k$, è NP-completa).

> **Dimostrazione del Teorema**:
>
> Partiamo da un'istanza del DS problem, costituita da un grafo $G = (V, E)$ con $n$ nodi.  
> Allora costruiamo un'istanza del LCG come segue:
> - Il grafo $G$ è la rete già costruita dagli altri $n$ giocatori ($G(S_{-i})$)
> - aggiungiamo un nuovo giocatore $i$ (rappresentato dal nodo $x$) inizialmente isolato
> - fissiamo il parametro $1 \lt \alpha \lt 2$
>
> Allora il giocatore $i$ deve decidere quali archi acquistare per minimizzare il proprio costo:
>
> <img src="imgs/3_11.png" width="400">
>
> Vogliamo dimostrare l'equivalenza:
> $$
\boxed{
\begin{gathered}
\exists\text{ DS di cardinalità }\leq k\\
\Updownarrow\\
\exists\text{ strategia }S_i
\text{ tale che}\\
cost_i(S)\leq\alpha k+2n-k
\end{gathered}
}
> $$
> (il senso del costo è che $i$ si collega ai nodi del dominating set --> building cost = $\alpha k$, mentre lo usage cost è al più $2n-k$ perché $i$ si collega a tutti i nodi del dominating set e quindi ha distanza 1 da essi e distanza al più 2 da lui)
> 
> 
> **Prima implicazione** ($\Rightarrow$)
>
> Supponiamo esista un dominating set $U$ di cardinalità $k$ --> il giocatore $i$ può acquistare un arco verso ciascun nodo di $U$, otteniamo esattamente il costo complessivo desiderato:
> $$cost_i(S) = \alpha k + 2n - k$$
> perché $i$ ha distanza 1 da tutti i nodi di $U$ e distanza al più 2 da tutti gli altri nodi per definizione di dominating set.
>
> <img src="imgs/3_12.png" width="400">
>
> **Seconda implicazione** ($\Leftarrow$)
>
> Supponiamo esista una strategia $S_i$ tale che 
> $$cost_i(S) \leq \alpha k + 2n - k$$
> Modifichiamo la strategia come segue: finché esiste un nodo $v$ a distanza almeno 3 da $x$, acquistiamo l'arco $(x, v)$ --> l'operazione:
> - aumenta il building cost di $\alpha$
> - ma diminuisce lo usage cost almeno di 2, dato ce la distanza da $v$ passa da almeno 3 a 1
>
> Avendo fissato $\alpha \lt 2$, questa operazione diminuisce sempre il costo individuale.
>
> Al termine del procedimento tutti i nodi si trovano a distanza 1 o 2 da $x$ --> definiamo:
> $$U = \{v \in V : d(x, v) = 1\}$$
> Allora $U$ deve essere un DS del grafo originale, dato che ogni nodo non in $U$ è raggiungibile da $x$ in due passi passando attraverso un nodo di $U$.
>
> Il costo della strategia modificata è:
> $$\alpha |U| + 2n - |U| \le \alpha k + 2n - k \le (\alpha - 1)k$$
> e dato che $\alpha \gt 1$:
> $$|U| \le k$$
> abbiamo cioè trovato un dominating set di cardinalità al più $k$.
>
> $\blacksquare$

Abbiamo così dimostrato che risolvere il problema della best response permetterebbe di risolvere il Dominating Set Problem, e poiché la riduzione è polinomiale, il problema della best response è NP-hard.

A differenza del GCG quindi anche il calcolo della miglior strategia di un singolo giocatore è computazionalmente difficile.

---

**PoA: state of the art**

Qui piccola digressione sui risultati più recenti sul PoA del LCG.

Noi abbiamo dimostrato il risultato originale del 2003, per cui $PoA = O(\sqrt\alpha)$.  
Successivamente sono stati dimostrati upper bound imigliori, a seconda del valore del parametro $\alpha$:

<img src="imgs/3_13.png" width="400">

Per valori di $\alpha$ piccoli ($\alpha = O(n^{1-\delta})$) il PoA è $O(1)$.  
Anche per valori grandi ($\alpha \ge (1+\varepsilon)n$) il PoA è $O(1)$.

Per il valori intermedi invece il bound è ad oggi 2026 **subpolinomiale**, i.e. $2^{O(\sqrt{\log n})} = O(n^\varepsilon)$ per ogni $\varepsilon > 0$ (i.e. cresce più lentamente di qualsiasi polinomio, ma non garantisce ancora garanzia di bound costante).

La domanda aperta ad oggi è quindi **se il PoA del LCG sia costante per ogni valore di $\alpha$ oppure no**.