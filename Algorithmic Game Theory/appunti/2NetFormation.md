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

### Price of Stability
Studiamo ora quanto il miglior NE possa discostarsi dall'ottimo sociale. Consideriamo la seguente istanza di gioco con grafo a diamante:

<img src="imgs/2_8.png" width="400"/>

Qui la soluzione ottima consiste nel far passare tutti per il nodo intermedio, per cui viene acquistato un unico arco di costo non nullo $cost(S^*) = 1 + \varepsilon$, con ciascun giocatore che paga $\frac{1 + \varepsilon}{k}$.

**Ricerca del NE**: consideriamo il giocatore $k$ --> il suo costo nell'ottimo sociale è $\frac{1 + \varepsilon}{k}$, però usando il suo arco diretto pagherebbe di meno: $\frac{1}{k}$. 

Allora il giocatore cambia --> a quel punto restano $k-1$ giocatori a condividere l'arco di costo $1 + \varepsilon$ --> il costo individuale di ciascuno diventa $\frac{1 + \varepsilon}{k-1}$, che è maggiore di $\frac{1}{k}$ --> il giocatore $k-1$ paga $\frac{1 + \varepsilon}{k-1}$, ma se scegliesse il suo arco diretto pagherebbe $\frac{1}{k-1}$ --> anche lui cambia strategia e così a cascata.

Si ottiene quindi un NE che è anche unico, dato che il giocatore $k$ ha sempre interesse a usare il suo arco diretto, indipendentemente da quello che fanno gli altri.  
Il costo sociale di questo NE è:
$$cost(S) = H_k = \sum_{j=1}^{k} \frac{1}{j}$$
numero armonico di ordine $k$, che sappiamo essere tale che $H_k \le \ln(k) + 1$.

Poiché l'equilibrio è unico:
$$PoS(G) = \frac{cost(S)}{cost(S^*)} = \frac{H_k}{1 + \varepsilon}$$
e potendo scegliere $\varepsilon$ arbitrariamente piccolo:
$$\lim_{\varepsilon \to 0} \frac{H_k}{1 + \varepsilon} = H_k$$
Abbiamo ottenuto quindi un lower bound per il PoS in generale per il problema del Global Connection Game (PoS = peggiore tra PoS (e quindi i migliori) tra tutte le istanze):
$$PoS \ge H_k$$

---

Per dimostrare l'upper bound del PoS sfruttiamo una tecnica più generale molto importante in GT: **Potential Function Method**.

Si vogliono dimostrare due risultati in particolare.

**Teorema 1**: ogni istanza del Global Connection Game ammette almeno un NE in strategie pure e la better response dynamics converge sempre.

**Teorema 2**: il PoS del Global Connection Game con $k$ giocatori è al più $H_k$: $PoS \le H_k$.

## Potential Function Method
Sia dato un qualsiasi gioco finito.  
Allora una **exact potential function** è una funzione $\Phi$ che associa ad ogni profilo di strategie un numero reale.

Consideriamo un qualsiasi profilo di strategie 
$$S = (S_1, S_2, \ldots, S_k)$$
e supponiamo che un generico giocatore $i$ modifichi unilateralmente la propria strategia da $S_i$ a $S'_i$, ottenendo il nuovo profilo di strategie
$$S' = (S_{-i}, S'_i)$$
Allora $\Phi$ è una **exact potential function** se, per ogni profilo $S$, per ogni giocatore $i$ e per ogni sua strategia alternativa vale che:
$$\boxed{ \Phi(S) - \Phi(S') = cost_i(S) - cost_i(S') }$$
ossia **la variazione della funzione potenziale coincide esattamente con la variazione del costo individuale del giocatore che ha cambiato strategia**  
(e questo deve valere per ogni profilo, per ogni giocatore e per ogni possibile deviazione).

<img src="imgs/2_9.png" width="400"/>

Ogni gioco che ammetta una exact potential function prende il nome di **Potential Game**.

Attenzione al fatto che la funzione potenziale non coincide necessariamente con il costo sociale.

> **Teorema**: ogni potential game finito ammette almeno un NE in strategie pure. In particolare, un profilo che minimizzi $\Phi$ è un NE.
>
> **Dimostrazione**
>
> Sia $S$ un profilo di strategie che minimizza la funzione potenziale $\Phi$.
>
> Consideriamo un generico giocatore $i$ che modifica la propria strategia, ottenendo il profilo $S'$.
>
> Ma poiché $S$ minimizza $\Phi$ --> $\Phi(S) \le \Phi(S')$, ma ciò quindi $\Phi(S) - \Phi(S') \le 0$.  
> Per definizione di funzione potenziale:
> $$\Phi(S) - \Phi(S') = cost_i(S) - cost_i(S') \le 0$$
> ossia $cost_i(S) \le cost_i(S')$ --> nessun giocatore può diminuire il proprio costo tramite deviazione unilaterale --> $S$ è un NE.
>
> $\blacksquare$

Si osserva con la dimostrazione che in realtà **non è necessario considerare esclusivamente il minimo globale di $\Phi$**.  

Definendo come *vicini di un profilo $S$* tutti i profili ottenibili da $S$ tramite una deviazione unilaterale di un giocatore, allora un profilo $S$ è un **minimo locale** di $\Phi$ se $\Phi(S) \le \Phi(S')$ per ogni profilo vicino $S'$.  
La dimostrazione, chiaramente, vale anche in questo caso, pertanto possiamo affermare:
$$\boxed{S \text{ è un NE} \iff S \text{ è un minimo locale di } \Phi}$$

> **Teorema**: in ogni potential game finito, la better response dynamics converge sempre a un NE.
>
> **Dimostrazione**
>
> Partiamo da un profilo di strategie arbitrario $S$.  
> Supponiamo che il giocatore $i$ non sia soddisfatto della propria strategia --> decide di cambiarla, ottenendo il profilo $S'$.
>
> Poiché si tratta di una better response, $cost_i(S) > cost_i(S')$ --> per definizione di funzione potenziale:
> $$\Phi(S) - \Phi(S') = cost_i(S) - cost_i(S') > 0$$
> ossia $\Phi(S) > \Phi(S')$.  
>
> Ciò significa che ad ogni passo iterativo della better response dynamics, la funzione potenziale diminuisce strettamente.  
> Poiché il gioco è finito, esiste un numero finito di profili di strategie --> prima o poi raggiungeremo quello che minimizza almeno localmente $\Phi$ --> abbiamo quindi raggiunto un NE.
>
> $\blacksquare$

### Relazione tra funzione potenziale e PoS
> **Teorema**: sia dato un potential game con funzione potenziale $\Phi$. Supponiamo che per ogni profilo di strategie $S$, valga:
> $$\frac{cost(S)}{A} \le \Phi(S) \le B \cdot cost(S)$$
> per alcuni costanti $A, B > 0$.  
> Allora:
> $$\boxed{PoS \le AB}$$
>
> Intuitivamente cioè, se la funzione potenziale non si discosta troppo dal costo sociale --> esiste almeno un equilibrio che non si discosta troppo dall'ottimo sociale.
>
> **Dimostrazione**
>
> Siano:
> $$S' = \argmin_S \Phi(S) \quad \text{e} \quad S^* = \argmin_S cost(S)$$
> Sappiamo che $S'$ è un NE perché minimizza la funzione potenziale.  
> Allora, per Hp e per la scelta di $S'$:
> $$\frac{cost(S')}{A} \le \Phi(S') \le \Phi(S^*) \le B \cdot cost(S^*)$$
> da cui:
> $$cost(S') \le AB \cdot cost(S^*)$$
> e quindi:
> $$\frac{cost(S')}{cost(S^*)} \le AB$$
> Abbiamo quindi trovato un NE il cui costo è al più $AB$ volte quello dell'ottimo sociale --> $PoS \le AB$ (non è necessariamente il NE migliore, ma questo è sufficiente per boundare il PoS).
>
> $\blacksquare$

---

Tornando al Global Connection Game, un'osservazione importante è che una **best response** può essere calcolata in **tempo polinomiale**.  

Supponiamo che nella dinamica iterativa tocchi al giocatore $i$, con le strategie degli altri fissate.  
Allora $i$ può ripesare gli archi del grafo come segue:
$$c'_e = \frac{c_e}{k_e(S_{-i}) + 1}$$
dove $k_e(S_{-i})$ è il numero di giocatori che stanno già usando l'arco $e$.

Quindi il peso $c_e'$ rappresenta quanto pagherebbe $i$ se decidesse di usare quell'arco --> calcolare la best response equivale così a trovare un cammino minimo da $s_i$ a $t_i$ nel grafo così ripesato.

---

## Potential Function del Global Connection Game

Vogliamo dimostrare che il GCG è un Potential Game per poi sfruttare i risultati appena dimostrati per boundare il PoS.

Consideriamo la seguente funzione:
$$\boxed{\Phi(S) = \sum_{e \in E} \Phi_e(S)}$$
dove:
$$\boxed{\Phi_e(S) = c_e \cdot H_{k_e(S)}}$$
Dove ricordiamo che $k_e(S)$ è il numero di giocatori che stanno usando l'arco $e$ nel profilo $S$.  
Ricordando la definizione di numero armonico $H_k = \sum_{j=1}^{k} \frac{1}{j}$ e ponendo $H_0 = 0$, possiamo riscrivere la funzione potenziale come:
$$\Phi(S) = \sum_{e \in E} c_e \cdot \sum_{j=1}^{k_e(S)} \frac{1}{j}$$
In questo modo gli archi non usati da alcun giocatore danno contributo nullo alla funzione potenziale ($k_e(S) = H_0 = 0$ in quel caso).

es. un arco con costo $c_e$ usato da tre giocatori contribuisce alla funzione potenziale con:
$$\phi_e(S) = c_e \left(1 + \frac{1}{2} + \frac{1}{3}\right)$$

---

Per dimostrare i risultati desiderati ci servono due lemmi: 
- il primo mette in relazione la funzione potenziale con il costo sociale --> lo possiamo usare per fornire un upper bound al PoS sfruttando il teorema precedente, ammesso che $Phi$ sia una exact potential function per il GCG;
- il secondo ci garantisce che $\Phi$ è effettivamente una exact potential function per GCG 



> **Lemma 1**: Per ogni profilo di strategie $S$ nel GCG, vale che:
> $$\boxed{cost(S) \le \Phi(S) \le H_k \cdot cost(S)}$$
>
> **Dimostrazione**
>
> Per ogni arco appartenente alla rete costruita $N(S)$, sappiamo che
> $$1 \le k_e(S) \le k \quad \text{e quindi} \quad 1 \le H_{k_e(S)} \le H_k$$
> Si ricorda inoltre che $cost(S) = \sum_{e \in N(S)} c_e$.  
> Poiché gli archi non usati hanno contributo nullo alla funzione potenziale:
> $$\Phi(S) = \sum_{e \in E} c_e H_{k_e(S)} = \sum_{e \in N(S)} c_e H_{k_e(S)}$$
> Ma allora sicuramente $\Phi(S) \ge \sum_{e \in N(S)} c_e = cost(S)$ e, usando l'upper bound sul numero armonico:
> $$\Phi(S) \le \sum_{e \in N(S)} c_e H_k = H_k \cdot cost(S)$$
> Combinando le due disuguaglianze otteniamo il risultato desiderato:
> $$cost(S) \le \Phi(S) \le H_k \cdot cost(S)$$
>
> $\blacksquare$

> **Lemma 2**
> 
> Sia $S = (P_1, \ldots, P_k)$ un profilo di strategie e sia $P_i'$ un cammino alternativo per il giocatore $i$.  
> Definendo $S' = (S_{-i}, P_i')$, allora vale che:
> $$\boxed{\Phi(S) - \Phi(S') = cost_i(S) - cost_i(S')}$$
>
> **Dimostrazione**
>
> Consideriamo un qualsiasi profilo di strategie $S$.  
> Supponiamo che il giocatore $i$ cambi cammino, passando da $P_i$ a $P_i'$, ottenendo il nuovo profilo $S' = (S_{-i}, P_i')$.  
> Vogliamo dimostrare che:
> $$\Phi(S) - \Phi(S') = cost_i(S) - cost_i(S')$$
> L'idea della dimostrazione è analizzare separatamente il contributo di ogni arco alla variazione del costo individuale e della funzione potenziale.
>
> Distinguiamo tre casi:
> 
> <img src="imgs/2_10.png" width="400"/>
>
> **Caso 1: archi appartenenti a entrambi i cammini**: supponiamo 
> $$e \in P_i \cap P_i'$$
> il giocatore cioè utilizzava l'arco anche prima del cambiamento di strategia. Allora $k_e(S') = k_e(S)$, non cambia il costo pagato dal giocatore $i$ per quell'arco, né il contributo alla funzione potenziale. Le variazioni sono entrambe nulle.
>
> **Caso 2: archi aggiunti**:
> $$e \in P_i' \setminus P_i$$
> il giocatore $i$ usa l'arco solo nel nuovo cammino, quindi $k_e(S') = k_e(S) + 1$.
>
> **Variazione del costo individuale**: prima il giocatore non pagava nulla per quell'arco, ma adesso paga $\frac{c_e}{k_e(S) + 1}$, quindi il costo aumenta di
> $$\Delta cost_i = \frac{c_e}{k_e(S) + 1}$$
>
> **Variazione della funzione potenziale**: prima della deviazione:
> $$\Phi_e(S) = c_e \cdot \left(1 + \frac{1}{2} + \ldots + \frac{1}{k_e(S)}\right)$$
> ora:
> $$\Phi_e(S') = c_e \cdot \left(1 + \frac{1}{2} + \ldots + \frac{1}{k_e(S)} + \frac{1}{k_e(S) + 1}\right)$$
> per una variazione totale pari a:
> $$\Delta \Phi_e = \Phi_e(S') - \Phi_e(S) = \frac{c_e}{k_e(S) + 1}$$
> torna così che $\Delta \Phi_e = \Delta cost_i$.
>
> **Caso 3: archi abbandonati**:
> $$e \in P_i \setminus P_i'$$
> **Variazione del costo individuale**: prima il giocatore pagava $\frac{c_e}{k_e(S)}$, ora non paga più nulla per quell'arco:
> $$\Delta cost_i = -\frac{c_e}{k_e(S)}$$
> **Variazione della funzione potenziale**: prima della deviazione:
> $$\Phi_e(S) = c_e \cdot \left(1 + \frac{1}{2} + \ldots + \frac{1}{k_e(S)}\right)$$
> ora:
> $$\Phi_e(S') = c_e \cdot \left(1 + \frac{1}{2} + \ldots + \frac{1}{k_e(S) - 1}+ 0 \right)$$
> per una variazione totale pari a:
> $$\Delta \Phi_e = \Phi_e(S') - \Phi_e(S) = -\frac{c_e}{k_e(S)}$$
> anche in questo caso $\Delta \Phi_e = \Delta cost_i$.
>
> Ma quindi per ogni arco interessato alla deviazione, la variazione di costo individuale coincide con la variazione del suo contributo alla funzione potenziale --> sommando su tutti gli archi otteniamo:
> $$\Phi(S') - \Phi(S) = cost_i(S') - cost_i(S) \iff \Phi(S) - \Phi(S') = cost_i(S) - cost_i(S')$$
> abbiamo così dimostrato che $\Phi$ è un'exact potential function per il Global Connection Game.

Dal Lemma 2 segue quindi che GCG è un Potential Game --> possiamo applicare i teoremi dimostrati precedentemente per concludere che:
- ogni istanza ammette almeno un equilibrio di Nash in strategie pure;
- la better response dynamics converge sempre a un NE;

Inoltre dal Lemma 1 sappiamo che:
$$cost(S) \le \Phi(S) \le H_k \cdot cost(S)$$
Possiamo così applicare il teoream sulla relazione tra funzione potenziale e PoS, ponendo in particolare $A = 1$ e $B = H_k$, ottenendo l'upper bound:
$$PoS \le AB = H_k$$

---

Combinando il lower bound e l'upper bound $PoS \ge H_k$ e $PoS \le H_k$ otteniamo il risultato finale:
$$\boxed{PoS = H_k}$$
e poiché $H_k \le \ln(k) + 1$ capiamo quindi che il PoS cresce logaritmicamente rispetto al numero di giocatori, a differenza del PoA che cresce linearmente.

## Determinare se un GCG ammette un NE con costo al più $C$
Abbiamo dimostrato che:
- un NE esiste sempre
- la better response dynamics converge sempre
- una singola best response può essere calcolata in tempo polinomiale
- esiste sempre almeno un equilibrio con costo al più $H_k$ volte quello dell'ottimo sociale

Tutto ciò non implica però che sia facile individuare un NE con un certo costo sociale.

> **Teorema**: Data un'istanza del GCG e un valore $C$, determinare se esiste un NE di costo sociale al più $C$ è un problema NP-completo.

La dimostrazione procede tramite riduzione dal **3-Dimensional Matching Problem (3DM)**, noto problema NP-completo.  
Il problema ha il seguente **input**:
- tre insiemi disgiunti $X, Y, Z$, ciascuno di cardinalità $n$
- un insieme di triple $T \subseteq X \times Y \times Z$

Si vuole rispondere alla domanda: esiste un sottinsieme $M \subseteq T$ costituito esattamete da $n$ triple, tale che ogni elemento di $X \cup Y \cup Z$ appaia in una e una sola tripletta di $M$?

Sarebbe a dire, vogliamo selezionare $n$ triple disgiunte che, complessivamente, coprano tutti i $3n$ elementi.

<img src="imgs/2_11.png" width="400"/>

**Dimostrazione (informale)**

Vogliamo dimostrare che $3DM \le_P GCG$, i.e. possiamo trasformare in tempo poly un'istanza del 3DM in un'istanza del GCG.

Data un'istanza del 3DM, costruiamo un grafo diretto organizzato su tre livelli:
- **Primo lvl**: $3n$ nodi, uno per ogni elemento di $X \cup Y \cup Z$;
- **Secondo lvl**: un nodo per ogni tripla in $T$
- **Terzo lvl**: un unico nodo di destinazione $t$, comune a tutti i player

Si collega poi ogni nodo rappresentante una tripla al nodo destinazione $t$ tramite un arco di costo 3.

<img src="imgs/2_12.png" width="400"/>

Abbiamo così $3n$ giocatori, ciascuno dei quali vuole raggiungere la destinazione comune $t$ partendo dal proprio nodo sorgente.

Fissiamo come soglia $C = 3n$, vogliamo dimostrare che:
$$\exists \text{3D-Matching} \iff \exists \text{NE con costo sociale } \le C$$

**Prima implicazione $\Rightarrow$**

Supponiamo esista un 3D-Matching. Costruiamo allora un profilo di strategie $S$ in cui ogni giocatore sceglie il cammino che passa attraverso la tripla del matching a cui appartiene --> pooché abbiamo selezionato esatamente $n$ triple e ognuna usa un arco di costo 3 --> $cost(S) = 3n$

**Perché $S$ è un NE**: ogni arco di costo 3 è condiviso esattamente da 3 giocatori --> ognuno paga $cost_i(S) = \frac{3}{3} = 1$.  

Se un giocatore quindi decidesse di cambiare strategia, potrebbe scegliere solo una tripla non utilizzata dato che le triple del matching sono disgiunte --> dovrebbe sostenere l'intero costo dell'arco (3) --> nessun giocatore ha interesse a deviare unilateralmente --> $S$ è un NE di costo $3n$.

**Seconda implicazione $\Leftarrow$**

Supponiamo esista un NE $S$ tale che $cost(S) \le 3n$.  
Poiché ogni arco che collega una tripla alla destinazione costa 3, possono essere selezionate al più $n$ triple.

Tuttavia
- si deve garantire che ognuno dei $3n$ giocatori raggiunga la destinazione $t$ (altrimenti il costo sarebbe infinito)
- ciascuna tripla può servire al max 3 giocatori

Quindi devono esser state selezionate almeno $n$ triple --> le triple selezionate sono esattamente $n$ e devono coprire tutti i $3n$ elementi senza sovrapposizioni --> abbiamo trovato un 3D-Matching.

Si può dimostrare infine che il problema appartiene a NP: dato un profilo di strategia, si può verificarne il costo sociale e controllare in poly che nessun giocatore possa migliorare il proprio costo, calcolando le rispettive best response --> **il problema è NP-completo**.

La cosa importante qui è che *garantire l'esistenza di un buon equilibrio non implica che sia computazionalmente semplice individuarlo*.

---

### Esercizio

<img src="imgs/2_13.png" width="400"/>

<img src="imgs/2_14.png" width="400"/>

<img src="imgs/2_15.png" width="400"/>

<img src="imgs/2_16.png" width="400"/>