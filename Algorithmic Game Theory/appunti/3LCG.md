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