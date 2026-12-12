Iniziamo ad usare gli strumenti introdotti nella lezione scorsa per analizzare giochi specifici, che modellano la formazione di reti da parte di agenti egoisti.  
Si studia in particolare il **Global Connection Game** analizzando l'eventuale esistenza di equilibri di Nash, PoA, PoS e eventuale convergenza delle dinamiche better response.

---

I **Network Formation Games NFG** sono giochi che modellano il processo di formazione di una rete da parte di agenti egoisti. In questo senso esistono due modelli: **global** e **local** Connection Games, in questa lezione affrontiamo i global.

Entrambi i modelli cercano di rappresentare un trade-off tra due obiettivi dei giocatori: minimizzare il costo sostenuto per costruire la rete e garantire elevata qualità del servizio offerto da essa.  
Alcuni esempi sono le reti sociali, le reti peer-to-peer e l'interconnessione tra sottoreti informatiche.

In generale ad ogni profilo di strategie $S$ corrisponde una rete $N(S)$. Una rete si dice:
- **Stable network** se il profilo di strategie $S$ che la genera è un equilibrio di Nash
- **Socially optimal network** se il profilo di strategie $S$ che la genera minimizza il costo sociale

Il nostro obiettivo sarà studiare la perdita di efficienza dovuta al vincolo di stabilità, confrontando le reti stabili con quelle socialmente ottime.

# Global Connection Game
**Definizione del Modello**: Il gioco si svolge su un grafo diretto e pesato $G = (V, E)$, dove a ogni arco $e \in E$ è associato un costo non negativo $c_e \ge 0$, che rappresenta il costo necessario per acquistare quell'arco.

I players sono $k$, o l'$i$-esimo giocatore è caratterizzato da 2 nodi:
- $s_i$: nodo sorgente del giocatore $i$ (*source node*)
- $t_i$: nodo destinazione del giocatore $i$ (*sink node*)

L'obiettivo del giocatore $i$ è costruire una rete tale che $t_i$ sia raggiungibile da $s_i$ pagando il minor costo possibile.

Una **strategia** del giocatore $i$ in questo caso consiste quindi nella scelta di un cammino diretto $P_i$ da $s_i$ a $t_i$.  
Una volta che tutti i giocatori hanno scelto il proprio cammino, otteniamo:
$$S = (P_1, P_2, \ldots, P_k)$$
Allora la rete costruita dal profilo di strategie $S$ è il sottografo di $G$ che si ottiene dall'unione di tutti i cammini selezionati:
$$N(S) = \bigcup_{i=1}^{k} P_i$$

Definiamo ora il costo sostenuto da ciascun giocatore: sia $k_e(S)$ il **numero di giocatori il cui cammino contiene l'arco $e$**.  

Nel modello global il costo di ciascun arco viene ripartito equamente tra tutti i giocatori che lo utilizzano --> il payoff del giocatore $i$ (che in questo modello è **costo** da minimizzare) è
$$cost_i(S) = \sum_{e \in P_i} \frac{c_e}{k_e(S)}$$

Questo meccanismo è noto come **fair cost-sharing** o **Shapley cost-sharing**.

Come **funzione di costo sociale** si sceglie la somma dei costi individuali:
$$cost(S) = \sum_{i=1}^{k} cost_i(S)$$
Si osserva in particolare che
$$cost(S) = \sum_{e \in N(S)} c_e$$
in quanto ogni arco utilizzato viene pagato interamente dai giocatori che lo condividono (se un arco $e$ è usato da $k_e(S)$ giocatori --> complessivamente questi pagano $k_e(S) \cdot \frac{c_e}{k_e(S)} = c_e$) --> il costo sociale coincide con il costo effettivo di costruzione della rete.

Quindi **la rete sociale ottima è il sottografo di $G$ di costo minimo, che contenga almeno un cammino da $s_i$ a $t_i$ per ogni giocatore $i$.**

---

Una **rete ottima non è necessariamente stabile**. 

Nell'esempio successivo si vede infatti chiaramente come la rete ottima sia quella per cui i nodi condividano gli archi interni, per un costo totale di 13.  
Tuttavia al primo player conviene chiaramente passare direttamente sopra --> cambiando strategia allora anche il secondo si ritrova a pagare troppo non condividendo più archi con 1 --> scende giù: da 13 siamo passati a un costo complessivo di 16 all'equilibrio di Nash (NE perché nessun giocatore a quel punto può migliorare unilateralmente la propria situazione).

<img src="imgs/2_1.png" width="400"/>

<img src="imgs/2_2.png" width="400"/>

Esistono inoltre reti dove potenzialmente si possono avere più NE, con costi diversi, come si vede nell'esempio sotto:

<img src="imgs/2_3.png" width="400"/>

<img src="imgs/2_4.png" width="400"/>

<img src="imgs/2_5.png" width="400"/>

---

A partire da un profilo di strategie, permettiamo a un giocatore insoddisfatto di modificare la propria strategia --> si distinguono due possibili dinamiche:
- **Better response dynamics** se il giocatore sceglie una qualsiasi strategia che *migliori* il proprio payoff
- **Best response dynamics** se il giocatore sceglie la strategia che *ottimizza* il proprio payoff, fissate le strategie degli altri giocatori.

Per il Global Connection Game, ci poniamo quattro domande principali:
1. Esiste sempre una rete stabile (NE)?
2. Possiamo boundare il PoA?
3. Possiamo boundare il PoS?
4. Le dinamice di better response convergono sempre a un NE?

La convergenza in particolare non è scontata: i giocatori potrebbero continuare a cambiare strategia generando un ciclo infinito di configurazioni.

## PoA e PoS
Riprendiamo le definizioni introdotte nella lezione precedente, ma adattate al contesto dei Network Formation Games.

Fissiamo un'istanza del gioco sul grafo $G$ e indichiamo con $S^*_G$ il profilo di strategie socialmente ottimo per $G$, allora:
$$PoA(G) = \max_{S: S \in NE(G)} \frac{cost(S)}{cost(S^*_G)}$$
$$PoS(G) = \min_{S: S \in NE(G)} \frac{cost(S)}{cost(S^*_G)}$$
dove il PoA considera il peggior NE, mentre il PoS il migliore.

<img src="imgs/2_6.png" width="300"/>

Vogliamo però definire delle garanzie indipendentemente dal particolare grafo dove si gioca --> consideriamo i valori in senso *worst-case* rispetto alle possibili istanze:
$$PoA = \max_{G} PoA(G)$$
$$PoS = \max_{G} PoS(G)$$
Quindi il PoA è il peggior rapporto tra costo di un NE e costo della rete socialmente ottima tra tutte le possibili istanze del gioco.  
Con il PoS invece stiamo dicendo quanto è distante dall'ottimo il NE migliore considerando tutte le possibili istanze del gioco, e prendendo il peggior caso tra queste.

es. $PoA \le 10$ --> per ogni istanza, tutti gli equilibri costano al più 10 volte l'ottimo.  
$PoS \le 10$ --> per ogni istanza, esiste almeno un equilibrio che costa al più 10 volte l'ottimo.

---

Riprendiamo ora un po' di notazione:
$$S_{-i} = (P_1, \ldots, P_{i-1}, P_{i+1}, \ldots, P_k)$$
indica il profilo di strategie di tutti i giocatori tranne $i$.

Possiamo quindi rappresentare il profilo di strategie come $S = (S_{-i}, P_i)$. Inoltre definiamo:
- **Length of a path** == lunghezza di un cammino $\pi$ nel grafo $G$:
  $$l(\pi) = \sum_{e \in \pi} c_e$$
- **Distance**: lunghezza di un cammino minimo da $u$ a $v$ in $G$:
  $$d_G(u, v) = \min_{\pi: u \to v} l(\pi)$$

Attenzione a non confondere la lunghezza di un cammino con il costo sostenuto da un giocatore per percorrerlo: il secondo può infatti anche esseere inferiore grazie al cost-sharing.

### Price of Anarchy
Vogliamo determinare il PoA del Global Connection Game con $k$ giocatori. Prima mostriamo un lower bound, e poi dimostriamo un upper bound.

Per il **lower bound** consideriamo la seguente istanza in cui tutti i $k$ giocatori hanno stessa sorgente e destinazione:

<img src="imgs/2_7.png" width="400"/>

**La soluzione socialmente ottima** è quella dove tutti scelgono l'arco inferiore --> ognuno paga $\frac{1}{k}$ del costo dell'arco --> il costo sociale totale è $cost(S^*) = 1$.  
Questa configurazione è anche NE in quanto, se un giocatore cambiasse strategia, dovrebbe pagare tutto l'arco superiore --> $PoS(G) = 1$, coincide proprio con l'ottimo sociale in questo caso.

**Il peggior equilibrio di Nash** invece è quanto segue: consideriamo il profilo $S$ dove tutti usano l'arco superiore --> costo individuale pari a $cost_i(S) = \frac{k}{k} = 1$ --> se un giocatore scegliesse di usare l'arco inferiore, pagherebbe comunque 1, quindi no miglioramento stretto del payoff... 

Anche questo profilo è quindi NE, ma con costo sociale $cost(S) = k$ --> otteniamo $PoA(G) = \frac{k}{1} = k$.

Abbiamo quindi mostrato un'istanza del gioco con PoA pari a $k$ --> possiamo concludere che 
$$PoA \ge k$$

---

Per l'**upper bound**, si dimostra il seguente teorema.

> **Teorema**
>
> Il PoA del Global Connection Game con $k$ giocatori è al più $k$.
> $$PoA \le k$$
>
> **Dimostrazione**
>
> Consideriamo una qualsiasi istanza del gioco sul grafo $G$. Siano:
> $$S = \text{un qualsiasi NE}$$
> $$S^* = \text{un profilo socialmente ottimo}$$
> Per ogni giocatore $i$, indichiamo con $\pi_i$ un cammino minimo in $G$ da $s_i$ a $t_i$.
>
> Vogliamo dimostrare la catena di disuguaglianze:
> $$ \boxed{ \begin{aligned} cost_i(S) &\leq cost_i(S_{-i},\pi_i)\\ &\leq d_G(s_i,t_i)\\ &\leq cost(S^*) \end{aligned} } $$
> **Prima disuguaglianza**:
> $$cost_i(S) \leq cost_i(S_{-i},\pi_i)$$
> vale perché $S$ è equilibrio di Nash --> il giocatore $i$ non può diminuire il proprio costo deviando unilateralmente verso un altro cammino, in particolare verso il cammino minimo $\pi_i$.
>
> **Seconda disuguaglianza**:
> $$cost_i(S_{-i},\pi_i) \leq d_G(s_i,t_i)$$
> vale perché il giocatore paga al più l'intero costo di ciascun arco del cammino minimo (se gli archi sono usati anche da altri giocatori, il costo sarà ancora meno)
>
> **Terza disuguaglianza**:
> $$d_G(s_i,t_i) \leq cost(S^*)$$
> La rete ottima $N(S^*)$ deve contenere necessariamente almeno un cammino da $s_i$ a $t_i$.  
> Sia $\pi$ un tale cammino --> poiché $N(S^*)$ è un sottografo di $G$:
> $$d_G(s_i,t_i) \leq l(\pi) \le cost(S^*)$$
> Abbiamo quindi dimostrato che:
> $$\forall i: cost_i(S) \leq cost(S^*)$$
> Sommando su tutti i $k$ giocatori:
> $$
> \begin{aligned}
> cost(S)
> &=\sum_{i=1}^{k}cost_i(S)\\
> &\leq\sum_{i=1}^{k}cost(S^*)\\
> &=k\cdot cost(S^*)
> \end{aligned}
> $$
> da cui $\frac{cost(S)}{cost(S^*)} \le k$.  
> Poiché abbiamo considerato un qualsiasi NE di una qualsiasi istanza --> $PoA \le k$.
>
> $\blacksquare$

Combinando i due bound $PoA \ge k$ e $PoA \le k$ otteniamo il risultato finale $PoA = k$ --> il $PoA$ del Global Connection Game cresce linearmente con il numero di giocatori.