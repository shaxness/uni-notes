Si conclude la trattazione dei meccanismi VCG, applicandoli concretamente al problema del cammino minimo SP, per poi introdurre una nuova classe di problemi dove questi meccanismi non sono sufficienti.

## Problema dello Shortest Path egoistico
Consideriamo un grafo $G = (V, E)$ dove ogni arco è controllato da un agente egoista. Il sistema vuole calcolare il cammino minimo tra un nodo sorgente $s$ e uno destinazione $t$, ma non conosce i reali pesi degli archi in quanto tipi privati degli agenti.

Definiamo gli ingredienti del problema:
- **Soluzioni ammissibili $F$**: tutti i possibili cammini da $s$ a $t$ nel grafo $G$.
- **Tipo privato $\tau_e \gt 0$**: rappresenta il costo reale sostenuto dall'agente per utilizzare il proprio arco $e$
- **Tipo riportato $r_e$**: costo dichiarato dall'agente al meccanismo
- **Funzione di valutazione**:
  $$v_e(\tau_e, P) = \begin{cases}
  \tau_e & \text{se } e \in P \\
  0 & \text{altrimenti}
  \end{cases}$$
- **Social Choice Function**: individuare il cammino minimo nel grafo rispetto ai tipi privati

Se un agente viene selezionato e riceve un pagamento $p_e$, la sua utilità allora sarà pari a 
$$u_e = p_e - \tau_e$$
Si vuole progettare un meccanismo truthful che permetta di calcolare il cammino minimo rispetto ai costi reali.

<img src="imgs/5_1.png" width="400">

---

Questo è un problema **utilitaristico**: si osserva infatti che la lunghrzza di un qualsiasi cammino $P$ è pari a:
$$\sum_{e \in P} \tau_e = \sum_{e \in P} v_e(\tau_e, r_e)$$
dato che nella sommatoria di dx gli archi appartenenti al cammino $P$ contribuiscono con il loro costo reale $\tau_e$, mentre gli altri archi contribuiscono con $0$.

Quindi minimizzare la lunghezza del cammino minimo con i costi reali equivale a minimizzare la somma delle valutazioni degli agenti:
$$f(\tau) = \argmin_{P \in F} \sum_{e \in E} v_e(\tau_e, P)$$
ed il problema si dice dunque **utilitaristico** --> possiamo applicare i meccanismi VCG.

### Meccanismo VCG per lo Shortest Path
Ricordiamo che un meccanismo è fatto da due componenti:
$$M_{SP} = \left<g(r), p(r)\right>$$
**Algoritmo di allocazione**: per definizione del meccanismo VCG:
$$g(r) = \argmin_{P \in F} \sum_{e \in E} v_e(r_e, P)$$
cioè l'algoritmo deve semplicemente calcolare il cammino minimo rispetto ai tipi riportati dagli agenti.

Indichiamo con:
- $P_G(s,t)$ il cammino minimo nel grafo $G$
- $d_G(s, t)$ la sua lunghezza

Possiamo quindi usare l'algoritmo di Dijkstra per calcolare il cammino minimo in tempo polinomiale.

**Schema di pagamento**: usando i pagamenti di Clarke, sappiamo che:
$$p_e(r) = \sum_{j \ne e} v_j(r_j, g(r_{-e})) - \sum_{j \ne e} v_j(r_j, g(r))$$
dove
- il **primo termine** è null'altro che la lunghezza del cammino minimo calcolato in assenza dell'arco $e$ nel grafo $G - e = (V, E \setminus \{e\})$:
  $$\sum_{j \ne e} v_j(r_j, g(r_{-e})) = d_{G - e}(s, t)$$
- il **secondo termine** invece ci dice che se l'arco $e$ appartiene al cammino minimo, abbiamo:
  $$\sum_{j \ne e} v_j(r_j, g(r)) = d_G(s, t) - r_e$$
  dato che stiamo sommando i pesi di tutti gli archi del cammino minimo, ad eccezione dell'arco di cui vogliamo calcolare il pagamento.  
  Se invece l'arco $e$ non appartiene al cammino minimo, allora il secondo termine è semplicemente la lunghezza del cammino minimo.

Otteniamo così lo schema di pagamento:
$$\boxed{p_e(r) = \begin{cases}
d_{G - e}(s, t) - (d_G(s, t) - r_e) & \text{se } e \in P_G(s, t) \\
0 & \text{altrimenti}
\end{cases}}$$
Il motivo per cui gli archi non selezionati ricevono pagamento nullo è quanto detto sul secondo termine: se l'arco non appartiene al cammino minimo, allora la lunghezza del cammino minimo non cambia se lo rimuoviamo, quindi otteniamo solo 
$$d_{G - e}(s, t) - d_G(s, t) = d_{G}(s, t) - d_{G}(s, t) = 0$$ 
(rimuovendo un arco $e$ che non appartiene al cammino minimo, la lunghezza del cammino minimo non cambia).

### Cammini di rimpiazzo
Per calcolare il pagamento di ogni arco selezionato quindi dobbiamo individuare il cammino minimo che si otterrebbe rimuovendo quell'arco dal grafo.  
Questo cammino prende il nome di **cammino minimo di rimpiazzo** (*replacement path*).

es. Consideriamo un cammino minimo lungo 11, con un arco $e$ avente peso dichiarato 2. Rimuovendo quell'arco si ottiene un replacement path di lunghezza 12.

<img src="imgs/5_2.png" width="400">

Applicando poi la formula per il pagamento:
$$p_e = 12 - (11 - 2) = 3$$
e se l'agente aveva dichiarato la verità, la sua utilità sarebbe:
$$u_e = p_e - \tau_e = 3 - 2 = 1$$

---

Si introduce un'interpretazione importante del pagamento, che riprenderemo nella seconda parte della lezione.

Il valore del pagamento 3 nell'esempio rappresenta **la soglia massima che l'agente può dichiarare prima di uscire dalla soluzione ottima**.

Infatti il peso degli altri archi nel cammino minimo originale (quello che passa in mezzo al rombo nella figura sopra) era pari a $11 - 2 = 9$, il cammino alternativo invece pari a $12$. Pertanto se l'agente dichiara:
- $r_e \lt 3$ allora il cammino che passa per $e$ è ancora migliore
- $r_e = 3$ allora entrambi i cammini hanno la stessa lunghezza dichiarata
- $r_e \gt 3$ allora il cammino alternativo diventa migliore e l'arco $e$ non viene più selezionato.
 
La cosa importante di questa soglia è che dipende dalle dichiarazioni degli altri agenti, ma non da quella dell'agente $e$! La soglia è sempre la stessa indipendentemente da quanto lui dichiara, dato che al variare delle sue dichiarazioni cambia anche la parte $d_G(s, t) - r_e$ della formula del pagamento.

<img src="imgs/5_3.png" width="400">

Ciò sarà importante perché è lo stesso principio dell'asta di Vickrey: il vincitore non viene pagato in base alla propria offerta, ma sulla base delle alternative disponibili.

### Applicazione e complessità computazionale del meccanismo
Per applicare il meccanismo si assume che i nodi $s$ e $t$ siano **2-edge connessi**, ossia esistono almeno due cammini tra $s$ e $t$ che non condividono alcun arco (disgiunti sugli archi) --> rimuovendo un qualsiasi arco del grafo, esiste sempre almeno un cammino alternativo tra $s$ e $t$.

Questa ipotesi è **necessaria**: ipotizziamo infatti che esista un arco $e$ che, se rimosso, disconnette $s$ da $t$

<img src="imgs/5_4.png" width="400">

Allora l'arco $e$ è un **bridge** che separa sorgente e destinazione. Se lo rimuoviamo si ottiene:
$$d_{G - e}(s, t) = \infty$$
e quindi la formula di pagamento ad $e$ restituirebbe $p_e = + \infty$.

L'interpretazione economica è che l'agente ha un **monopolio**: il sistema deve usare necessariamente il suo arco indipendentemente dal costo per raggiungere $t$ da $s$.

---

Passiamo alla **complessità temporale** del meccanismo. Siano
$$n = |V|, \quad m = |E|$$
Il meccanismo deve:
1. Calcolare il cammino minimo originale (ovviamente rispetto ai tipi dichiarati)
2. Calcolare i pagamenti di tutti gli archi selezionati

La **soluzione banale** è usare Dijkstra per calcolare lo SP originale, con complessità:
$$O(m + n \log n)$$
Successivamente, per ogni arco $e$ del cammino minimo:
- rimuoviamo $e$ dal grafo
- eseguiamo Dijkstra nuovamente per calcolare il cammino minimo di rimpiazzo
- usiamo i valori ottenuti per calcolare il pagamento

Dato che il cammino può contenere al massimo $n - 1$ archi, la complessità totale del meccanismo è:
$$O(n(m + n \log n))$$
i.e.
$$\boxed{O(nm + n^2 \log n)}$$

In realtà esistono strategie molto più efficienti, come suggerisce il seguente teorema.

> **Teorema**: il meccanismo $M_{SP}$ per il problema dello Shortest Path egoistico può essere implementato in tempo
> $$O(m + n \log n)$$

Si può cioè calcolare ogni pagamento con stessa complessità asintotica necessaria a calcolare il cammino minimo originale.

Non analizzeremo questo algoritmo, ma interessante notare come questo sia stato sviluppato nell'89 originariamente per problemi di *fault tolerance*.

### Esercizio
Progettare un meccanismo truthful per il problema del calcolo del cammino minimo tra due nodi, nello scenario in cui ogni agente può controllare più archi del grafo.

I pesi degli archi controllati dall'agente sono informazioni private. La valutazione dell'agente rispetto a un cammino \(P\) è pari alla somma dei pesi reali dei propri archi appartenenti a \(P\).

In particolare, riflettere sulle seguenti domande:
- Il problema rimane utilitaristico?
- È ancora possibile utilizzare un meccanismo VCG?
- In caso affermativo, come cambiano l'algoritmo e lo schema dei pagamenti?

## Shortest Path Tree Egoistico
Passiamo dai problemi utilitaristici a quelli **non utilitaristici**.

Consideriamo di nuovo un grafo dove ogni arco è controllato da un agente egoista. Stavolta, invece di calcolare il SP tra due nodi, vogliamo calcolare uno **Shortest Path Tree SPT**, ossia un albero dei cammini minimi radicato in una sorgente $s$.

Il problema nasce ad es. quando vogliamo fare broadcasting di un messaggio dalla sorgente verso tutti gli altri nodi del grafo, con i pesi degli archi che rappresentano i tempi di attraversamento dei link.

L'obiettivo del sistema è minimizzare il tempo di consegna del messaggio a ciascun nodo.

(NB. MST != SPT: il primo minimizza la somma totale dei pesi degli archi, il secondo minimizza la distanza di ogni nodo dalla sorgente.)

---

L'insieme $F$ delle soluzioni ammissibili è costituito da tutti gli alberi ricoprenti del grafo radicati in $s$.

Sia $d_T(s, v)$ la distanza dalla sorgente $s$ al nodo $v$ nell'albero $T$ --> la Social Choice Function è:
$$\boxed{f(t) = \argmin_{T \in F} \sum_{v \in V} d_T(s, v)}$$
ossia vogliamo individuare l'albero che minimizza la somma delle distanze dalla sorgente verso tutti i nodi: questo albro è proprio uno **Shortest Path Tree**.

Si osserva che la funzione obiettivo può essere riscritta come segue:
$$\sum_{v \in V} d_T(s, v) = \sum_{e \in E(T)} t_e ||e||$$
dove $||e||$ è la **molteplicità dell'arco $e$**, ossia il numero di cammini dalla sorgente verso altri nodi dell'albero che attraversano quell'arco.

es.

<img src="imgs/5_5.png" width="400">

<img src="imgs/5_6.png" width="400">

Quindi la funzione obiettivo può esser riscritta come
$$\boxed{f(t) = \argmin_{T \in F} \sum_{e \in E(T)} t_e ||e||}$$
NB. ovviamente la molteplicità considera solo i cammini che partono dalla sorgente $s$, non tutti i possibili cammini tra coppie di nodi.

### SPT egoistico non è (sempre) utilitaristico
Per capire se SPT è o meno utilitaristico dobbiamo prima individuare la funzione di valutazione degli agenti.

Il costo sostenuto da un agente dipende infatti da come viene usato l'albero una volta selezionato... si distinguono quindi due scenari.

**Caso 1: invio di una copia del messaggio per ogni destinatario**

Supponiamo che la sorgente invii una copia distinta del messaggio a ciascun nodo --> in questo caso, ogni arco è attraversato *tante volte quanti sono i cammini a cui appartiene* --> la valutazione dell'agente è pari a:
$$v_e(t_e, T) = \begin{cases}
t_e ||e|| & \text{se } e \in E(T) \\
0 & \text{altrimenti}
\end{cases}$$
In questo caso quindi la funzione obiettivo coincide con la minimizzazione della somma delle valutazioni --> in questo scenario il problema è **utilitaristico**.

**Caso 2: protocollo multicast**

Consideriamo invece un protocollo multicast, dove il messaggio è duplicato solo quando necessario direttamente nei nodi intermedi dell'albero.

<img src="imgs/5_7.png" width="400">

Ogni arco dell'albero viene così attraversato solo una volta, indipendentemente dalla sua molteplicità. In questo modo la funzione di valutazione dell'agente diventa:
$$v_e(t_e, T) = \begin{cases}
t_e & \text{se } e \in E(T) \\
0 & \text{altrimenti}
\end{cases}$$
mentre la funzione obiettivo del sistema rimane invariata:
$$f(t) = \argmin_{T \in F} \sum_{e \in E(T)} t_e ||e||$$
Qui quindi **nasce il problema**: la funzione obiettivo del sistema non coincide più con la minimizzazione della somma delle valutazioni degli agenti, in quanto se minimizzassimo quest'ultima otterremmo:
$$\argmin_{T \in F} \sum_{e \in E(T)} v_e(t_e, T) = \argmin_{T \in F} \sum_{e \in E(T)} t_e$$
che rappresenta null'altro che la formulazione del **Minumum Spanning Tree MST** e non lo Shortest Path Tree SPT!

<img src="imgs/5_8.png" width="400">

Pertanto nello scenario multicast il problema SPT egoistico **non è utilitaristico** --> non possiamo applicare direttamente il meccanismo VCG studiato in precedenza, in quanto il suo algoritmo di allocazione minimizzerebbe la somma delle valutazioni producendo un MST invece che l'SPT desiderato.

## Trattare problemi non utilitaristici
Abbiamo visto che il problema di SPT egoistico nello scenario multicast è non utilitaristico e quindi non possiamo applicare direttamente i meccanismi VCG.

Vediamo ora quindi una nuova classe di problemi dove la truthfulness di un meccanismo è strettamente legata a una proprietà del suo algoritmo: la **monotonia**.

### One-Parameter Problems
Un problema di MD si dice **one-parameter OP** se siddisfa due condizioni fondamentali:
1. L'informazione privata posseduta da ogni agente $i$ è rappresentata da un solo valore scalare $t_i \in \mathbb{R}$
2. La funzione di valutazione dell'agente è della forma:
   $$v_i(t_i, o) = t_i \cdot w_i(o)$$
   dove $w_i(o)$ rappresenta il **carico di lavoro** (*workload*) assegnato all'agente $i$ nell'outcome $o$ (questa funzione quindi dipende dall'agente considerato e dall'outcome selezionato dal meccanismo).

Intuitivamente cioò $t_i$ rapprsenta il costo per unità di lavoro, $w_i(o)$ la quantità di lavoro assegnata all'agente e $v_i(t_i, o)$ il costo complessivo sostenuto dall'agente.

---

Riprendendo il problema SPT nello scenario multicast, la funzione di valutazione dell'agente è:
$$v_e(t_e, T) = \begin{cases}
t_e & \text{se } e \in E(T) \\
0 & \text{altrimenti}
\end{cases}$$
possiamo riscriverla come:
$$v_e(t_e, T) = t_e \cdot w_e(T)$$
definendo il carico di lavoro come:
$$w_e(T) = \begin{cases}
1 & \text{se } e \in E(T) \\
0 & \text{altrimenti}
\end{cases}$$
Dato che entrambe le condizioni sono soddisfatte, il problema SPT egoistico nello scenario multicast è un **one-parameter problem**.

#### VCG vs OP Mechanisms
Le due famiglie di meccanismi impongono vincoli diversi:

<img src="imgs/5_9.png" width="400">

Quando un problema è sia OP che utilitaristico --> i corrispondenti meccanismi esatti VCG e OP coincidono.

#### Monotonia di un algoritmo
La proprietà fondamentale dei meccanismi OP è la monotonia dell'algoritmo di allocazione.

**Def**: un algoritmo $g$ per un problema one-parameter di minimizzazione è detto monotono se, per ogni agente $i$ ed ogni vettore delle dichiarazioni degli altri agenti $r_{-i}$, la funzione di carico 
$$w_i(g(r_{-i}, r_i))$$
è **non crescente** rispetto alla dichiarazione $r_i$ dell'agente $i$.

(dove ricordiamo che $g$ è l'algoritmo di allocazione del meccanismo, ossia l'algoritmo che, ricevute le dichiarazioni degli agenti, determina l'outcome).

Sarebbe a dire che, fissate le dichiarazioni degli altri agenti, **se un agente aumenta il proprio costo dichiarato, il carico di lavoro assegnatogli può solo diminuire o rimanere invariato**.

es. 

<img src="imgs/5_10.png" width="400">

Per alleggerire la notazione, da questo momento in poi scriveremo direttamente:
$$w_i(r) = w_i(g(r))$$
Questa funzione rappresenta quindi il carico di lavoro assegnato dall'algoritmo quando riceve il vettore delle dichiarazioni $r$.

---

Vediamo ora un primo teorema che dimostra come **la monotonia dell'algoritmo sia una condizione necessaria per la truthfulness del meccanismo**.

> **Teorema (Myerson, 1981)**: Una condizione necessaria affinché un meccanismo $M = \left<g, p\right>$ per un problema OP sia truthful è che l'algoritmo di allocazione $g$ **sia monotono**.
>
> **Dimostrazione**: si procede per assurdo, supponendo che $g$ non sia monotono.
>
> Esistono allora un agente $i$, un vettore fissato $r_{-i}$ e due dichiarazioni $x \lt y$ tali per cui:
> $$w_i(r_{-i}, x) \lt w_i(r_{-i}, y)$$
> ossia aumentando la dichiarazione dell'agente $i$ il carico di lavoro assegnatogli aumenta.
>
> Per semplicità, omettiamo $r_{-i}$ dalla notazione, che resta fissato. Abbiamo quindi:
> $$x \lt y, \quad w_i(x) \lt w_i(y)$$
> Consideriamo la seguente rappresentazione grafica, che mostra come aumentando la dichiarazione da $x$ a $y$ aumenta anche il carico di lavoro
>
> <img src="imgs/5_11.png" width="400">
>
> Dove:
> $$A = x(w_i(y) - w_i(x))$$
> $$k = (y - x) (w_i(y) - w_i(x))$$
> Si considerano quattro possibili situazioni:
>
> <img src="imgs/5_12.png" width="400">
>
> **Caso 1: il tipo reale è $x$.**  
> Se l'agente mente dichiarando $y$, allora il suo costo aumenta di
> $$xw_i(y) - xw_i(x) = A$$
> Affinché non gli convenga mentire, l'incremento del pagamento non deve superare l'incremento del costo, ossia:
> $$p_i(y) - p_i(x) \le A$$
> **Caso 2: il tipo reale è $y$.**  
> Se l'agente mente dichiarando $x$, ottiene un risparmio pari a:
> $$yw_i(x) - yw_i(y) = A + k$$
> e affinché non gli convenga mentire, la perdita di pagamento deve essere almeno pari al risparmio ottenuto:
> $$p_i(y) - p_i(x) \ge A + k$$
> Mettendo insieme le due condizioni, otteniamo:
> $$\boxed{A + k \le p_i(y) - p_i(x) \le A}$$
> ma poiché $k \gt 0$ per la natura non monotona dell'algoritmo, questo è assurdo.
> 
> Ciò significa che non esiste uno schema di pagamento che incentivi a dichiarare la verità in entrambi i casi --> l'algoritmo non può essere parte di un meccanismo truthful, deve essere necessariamente monotono.
>
> $\blacksquare$


### Definizione dei One-Parameter Mechanisms
Abbiamo dimostrato che la monotonia dell'algoritmo di allocazione è condizione necessaria.  
Vogliamo ora dimostrare che, se disponiamo di un algoritmo monotono, possiamo costruire uno schema di pagamento che renda il meccanismo truthful.

Un meccanismo OP è costituito da;
$$M = \left<g(r), p(r)\right>$$
dove;
- $g(r)$ è un algoritmo monotono
- lo schema di pagamento è definito come:
  $$\boxed{p_i(r) = h_i(r_{-i}) + r_i w_i(r) - \int_0^{r_i} w_i(r_{-i}, z) dz}$$
  dove la funzione $h_i(r_{-i})$ è funzione arbiatraria che non dipende dalla dichiarazione dell'agente $i$, esattamente come accadeva nei meccanismi VCG.

Interpretiamo la formula: 
- il termine $r_i w_i(r)$ rappresenta il costo dichiarato dall'agente per il carico di lavoro assegnatogli. 
- l'integrale rappresenta invece l'area sottostante la funzione di carico di lavoro, da zero, fino al valore dichiarato $r_i$.  
- La variabile $z$ rappresenta una generica dichiarazione ipotetica dell'agente $i$, mantenendo fissate le dichiarazioni degli altri

La cosa interessante di questi meccanismi OP è che quindi *una volta trovato un algoritmo monotono* abbiamo **già a disposizione uno schema di pagamento che garantisce la truthfulness**.

### Teorema 2: i meccanismi OP sono truthful
> **Teorema (Myerson, 1981)**: un meccanismo OP per un problema one-parameter è truthful.
>
> **Dimostrazione**:
>
> Vogliamo mostrare che l'utilità di un agente può solo che diminuire o rimanere invariata se dichiara il falso.
>
> Fissiamo un agente $i$, il suo tipo privato $t_i$ e le dichiarazioni degli altri agenti $r_{-i}$.
>
> Dato che $h_i(r_{-i})$ non dipende dalla dichiarazione dell'agente $i$, ai fini della dimostrazione lo poniamo a 0. Inoltre, per semplicità, scriveremo $w_i(z)$ invece che $w_i(r_{-i}, z)$, dato che le dichiarazioni degli altri agenti sono fissate.
>
> **Supponiamo che l'agente dichiari la verità**, ossia $r_i = t_i$.
>
> Allora il pagamento ricevuto è:
> $$p_i(t_i) = t_i w_i(t_i) - \int_0^{t_i} w_i(z) dz$$
> e il costo effettivamente sostenuto $v_i = t_i w_i(t_i)$.  
> Ricordando che l'utilità è data da pagamento meno valutazione, otteniamo:
> $$
\begin{aligned}
u_i(t_i,t_i)
&=p_i(t_i)-v_i\\
&=t_iw_i(t_i)-\int_0^{t_i}w_i(z)\,dz\\
&\quad-t_iw_i(t_i)
>\end{aligned}
> $$
> ossia:
> $$\boxed{u_i(t_i,t_i)=-\int_0^{t_i} w_i(z) dz}$$
>
> <img src="imgs/5_13.png" width="400">
>
> L'agente ha un'utilità non positiva in quanto abbiamo arbitrariamente posto $h_i(r_{-i}) = 0$, vedremo poi come risolvere il problema.
>
> **Supponiamo che l'agente sovradichiari**, ossia dichiari un valore $x \gt t_i$.
>
> Il costo sostenuto (valutazione) diventa quindi $C = t_i w_i(x)$ e il pagamento è:
> $$P = x w_i(x) - \int_0^{x} w_i(z) dz$$
> per cui l'utilità è:
> $$\begin{aligned}
u_i(t_i, x) = (x - t_i) w_i(x) - \int_{0}^{x} w_i(z) dz \\ = (x - t_i) w_i(x) - \int_{0}^{t_i} w_i(z) dz - \int_{t_i}^{x} w_i(z) dz
\end{aligned}$$
> dove il secondo termine è esattamente l'utile ottenuto dichiarando la verità.
>
> Facendo la differenza tra utilità ottenuta dichiarando la verità e sovradichiarando otteniamo la perdita di utilità che l'agente subisce dichiarando un valore maggiore del reale, indichiamo questo valore con $G$:
> $$\begin{aligned}
G &= u_i(t_i, t_i) - u_i(t_i, x) \\
&= \int_{t_i}^{x}w_i(z)\,dz-(x-t_i)w_i(x) \\
\end{aligned}$$
>
> <img src="imgs/5_14.png" width="400">
>
> Ma poiché l'algoritmo è monotono, la funzione carico di lavoro è non crescente --> $G \ge 0$.  
> Otteniamo così che:
> $$u_i(t_i, x) = u_i(t_i, t_i) - G$$
> e quindi sovradichiarare non è conveniente.
>
> **Supponiamo che l'agente sottodichiari**, ossia che stavolta $x \lt t_i$.
>
> Anche in questo caso il costo effettivo è $C = t_i w_i(x)$ mentre il pagamento è:
> $$P = x w_i(x) - \int_0^{x} w_i(z) dz$$
> Stavolta l'integrale si scompone come:
> $$\int_0^{x} w_i(z) dz = \int_0^{t_i} w_i(z) dz - \int_x^{t_i} w_i(z) dz$$
> e quindi l'utilità è:
> $$\begin{aligned}
u_i(t_i, x) &= (x - t_i) w_i(x) - \int_{0}^{x} w_i(z) dz \\
&= (x - t_i) w_i(x) - \int_{0}^{t_i} w_i(z) dz + \int_{x}^{t_i} w_i(z) dz
\end{aligned}$$
> Facendo la differenza tra utilità ottenuta dichiarando la verità e sottodichiarando otteniamo la perdita di utilità che l'agente subisce dichiarando un valore minore del reale, indichiamo questo valore con $G$:
> $$\begin{aligned}
G &= u_i(t_i, t_i) - u_i(t_i, x) \\
&= (t_i - x) w_i(x) - \int_{x}^{t_i} w_i(z) dz
> \end{aligned}$$
>
> <img src="imgs/5_15.png" width="400">
>
> Anche in questo caso, per monotonia del carico di lavoro, abbiamo che $G \ge 0$, pertanto:
> $$u_i(t_i, x) = u_i(t_i, t_i) - G$$
> e quindi nemmeno sottodichiarare è conveniente.
>
> In entrambi i casi dire il falso può solo peggiorare l'utilità dell'agente o lasciarla invariata:
> $$u_i(t_i, t_i) \ge u_i(t_i, x)$$
> pertanto dichiarare la verità è strategia dominante.
>
> $\blacksquare$

(NB. per questa dimostrazione probabilmente troppo in dettaglio, rivedila dalla registrazione della lezione per eventualmente riscriverla in modo più sintetico come l'ha spiegata il prof)

---

Abbiamo ottenuto dai due teoremi una caratterizzazione fondamentale:
$$
\boxed{
\begin{gathered}
\exists\ p\text{ tale che }M=\langle g,p\rangle\\
\text{sia truthful}\\
\Updownarrow\\
g\text{ è monotono}
\end{gathered}
}
$$

Per i problemi one-parameter ci si può cioè concentrare solo sulla progettazione dell'algoritmo di allocazione: se questo è monotono, allora sapremo già come costruire uno schema di pagamento che renda il meccanismo truthful.

---

Nella dimostrazione precedente abbiamo posto $h_i(r_{-i}) = 0$ ottenendo utilità non positive... tuttavia vogliamo che gli agenti abbiano interesse a partecipare al meccanismo.

**Def**: un meccanismo garantisce la **Voluntary Participation** se ogni agente che dichiara la verità ottiene sempre un'utilità non negativa:
$$u_i(t_i, (r_{-i}, t_i)) \ge 0$$
Riprendendo lo schema di pagamento generale:
$$p_i(r) = h_i(r_{-i}) + r_i w_i(r) - \int_0^{r_i} w_i(r_{-i}, z) dz$$
se l'agente dichiara la verità, la sua utilità è:
$$u_i = h_i(r_{-i}) - \int_0^{t_i} w_i(r_{-i}, z) dz$$
Vogliamo quindi scegliere $h_i$ in modo che sia sempre $\ge$ dell'integrale.

Il problema però è che il sistema non conosce $t_i$ --> deve garantire questa proprietà per ogni possibile tipo privato. Per questo si sceglie:
$$\boxed{h_i(r_{-i}) = \int_0^{\infty} w_i(r_{-i}, z) dz}$$
Sostituendo nella formula di pagamento:
$$
\begin{aligned}
p_i(r)&=r_iw_i(r)
+\int_0^{+\infty}w_i(r_{-i},z)\,dz\\
&\quad-\int_0^{r_i}w_i(r_{-i},z)\,dz
\end{aligned}
$$
otteniamo così lo schema di pagamento definitivo:
$$\boxed{p_i(r) = r_i w_i(r) + \int_{r_i}^{+\infty} w_i(r_{-i}, z) dz}$$
L'utilità dell'agente che dichiara il vero diventa così:
$$\boxed{u_i = \int_{t_i}^{+\infty} w_i(r_{-i}, z) dz \ge 0}$$
Il meccanismo garantisce in questo modo sia la truthfulness che la VP.

Si osserva che l'integrale potrebbe anche risultare infinito, ad es. in situazioni di monopolio analogamente a quanto visto nei meccanismi VCG.

## Applicazione dei meccanismi OP allo Shortest Path Tree egoistico
Consideriamo nuovamente il problema dello SPT nello scenario multicast, assumendo che il grafo sia biconnesso sugli archi (no ponti) per evitare situazioni di monopolio.

Abbiamo già mostrato che il problema è one-parameter in quanto $v_e(t_e, T) = t_e \cdot w_e(T)$ con 
$$w_e(T) = \begin{cases}
1 & \text{se } e \in E(T) \\
0 & \text{altrimenti}
\end{cases}$$
Definiamo il meccansimo $M_{SPT} = \left<g(r), p(r)\right>$ come segue.

**Algoritmo di allocazione**: usiamo Dijkstra per trovare uno SPT $S_G(s)$ nel grafo pesato rispetto ai tipi riportati $G = (V, E, r)$.

**Schema di pagamento**: usiamo quello dei meccanismi OP con partecipazione volontaria:
$$p_e(r) = r_e w_e(r) + \int_{r_e}^{+\infty} w_e(r_{-e}, z) dz$$
Per garantire che questo meccanismo sia truthful, dobbiamo anzitutto verificare che sia monotono.

### L'algoritmo è monotono

**Dijkstra è monotono**: fissiamo un arco $e$ e le dichiarazioni degli altri agenti $r_{-e}$.

Il carico di lavoro può assumere solo due valori: 0 se l'arco non appartiene allo SPT, 1 se invece appartiene allo SPT.  

Supponiamo che l'arco $e$ non sia stato selezionato dallo SPT --> se aumentiamo ulteriormente il peso dichiarato e ricalcoliamo l'SPT, a maggior ragioen l'arco non sarà selezionato.  
Allo stesso modo, se un arco è stato selezionato e diminuiamo il suo peso dichiarato, questo continuerà ad essere selezionato.

Quindi la funzione carico di lavoro ha una forma del tipo:

<img src="imgs/5_16.png" width="400">

esiste in particolare un valore soglia $\theta_e$, detto **soglia di uscita**, tale per cui:
$$w_e(r_{-e}, r_e) = \begin{cases} 1 & \text{se } r_e \lt \theta_e \\ 0 & \text{se } r_e \gt \theta_e \end{cases}$$
L'algoritmo è quindi monotono e, per il teorema precedente, il meccanismo è truthful.

### Calcolo dei pagamenti
Vediamo come si semplifica la formula del pagamento OP nel caso dello SPT. Ricordiamo:
$$p_e(r) = r_e w_e(r) + \int_{r_e}^{+\infty} w_e(r_{-e}, z) dz$$
Si distinguono due casi.

**Se l'arco non viene selezionato** allora $w_e(r) = 0$ e inoltre, dato che l'algoritmo è monotono, per ogni dichiarazione superiore a $r_e$ l'arco continuerà a non esser selezionato. Quindi:
$$\int_{r_e}^{+\infty} w_e(r_{-e}, z) dz = 0$$
e quindi otteniamo che: 
$$\boxed{p_e(r) = 0}$$
**Se l'arco viene selezionato** in questo caso $w_e(r) = 1$.

L'integrale corrisponde così a un rettangolo avente altezza pari ad 1, e base pari a $\theta_e - r_e$:

<img src="imgs/5_17.png" width="400">

Sostituendo nella formula otteniamo:
$$p_e = r_e \cdot 1 + \theta_e - r_e = \theta_e$$
ossia 
$$\boxed{p_e(r) = \theta_e}$$
In conclusione, lo schema di pagamento diventa semplicemente:
$$\boxed{p_e(r) = \begin{cases}
\theta_e & \text{se } e \text{ è selezionato} \\
0 & \text{altrimenti}
\end{cases}}$$
Ritroviamo lo stesso principio osservato nel problema dello Shortest Path: **l'agente selezionato paga esattamente la propria soglia di uscita indipendentemente da quanto ha dichiarato**.

## Binary Demand Problems BD
Si generalizza l'ultima osservazione introducendo una sottoclasse dei problemi one-parameter.

Un problema è detto **Binary Demand BD** se:
1. l'informazione privata di ogni agente è un singolo parametro $t_i \in \mathbb{R}$ (come nei problemi OP)
2. la funzione di valutazione dell'agente è della forma:
   $$v_i(t_i, o) = t_i w_i(o)$$
   con $w_i(o) \in \{0, 1\}$

Quando $w_i(o) = 1$ diciamo che l'agente è selezionato nell'outcome $o$.

---

Per i problemi BD di minimizzazione, possiamo fornire una definizione più semplice di monotonia: **se un agente non viene selezionato per una certa dichiarazione, allora non verrà selezionato nemmeno per dichiarazioni maggiori**.

Esiste cioè una soglia di uscita 
$$\theta_i(r_{-i}) \in \mathbb{R} \cup \{+\infty\}$$
che dipende solo dalle dichiarazioni degli altri agenti.

Il pagamento di un agente selezionato è proprio il valore della sua soglia di uscita $p_i(r) = \theta_i(r_{-i})$, mentre quello di un agente non selezionato è 0.

<img src="imgs/5_18.png" width="400">

### Calcolo della soglia di uscita in SPT multicast

SPT multicast è chiaramente un esempio di problema BD.

Rimane quindi da capire come calcolare concretamente il valore della soglia di uscita $\theta_e$ in SPT multicast.

Consideriamo un arco $e = (u, v) \in S_G(s)$, dove $u$ è il nodo più vicino alla sorgente e $v$ quello più lontano. L'arco $e$ sesta nell'SPT finché viene usato per raggiungere il nodo $v$.

La lunghezza del cammino dalla sorgente a $v$ che usa $e$ è pari a:
$$d_G(s, u) + r_e$$
La lunghezza del miglior cammino alternativo che invece non usa $e$ è $d_{G - e}(s, v)$.

L'arco può rimanere selezionato fintanto che:
$$d_G(s, u) + r_e \le d_{G - e}(s, v)$$
isolando $r_e$:
$$r_e \le d_{G - e}(s, v) - d_G(s, u)$$
otteniamo così la soglia di uscita:
$$\boxed{\theta_e = d_{G - e}(s, v) - d_G(s, u)}$$

es. Abbiamo nell'esempio $d_G(s, u) = 1$ e un cammino alternativo per raggiungere $v$, senza usare $e$, di lunghezza 4.

Allora $\theta_e = 4 - 1 = 3$.

<img src="imgs/5_19.png" width="400">

### Complessità temporale del meccanismo
Il meccanismo deve calcolare
1. Lo SPT rispetto ai tipi dichiarati
2. La soglia di uscita, e quindi il pagamento, di ciascun arco selezionato.

La **soluzione banale** è calcolare inizialmente lo SPT via Dijkstra, e poi per ogni arco $e = (u, v)$ dello SPT trovato, rimuoverlo e applicare nuovamente Dijkstra per ottenere $d_{G - e}(s, v)$. A questo punto potremo calcolare:
$$p_e = \theta_e = d_{G - e}(s, v) - d_G(s, u)$$
Poiché uno SPT contiene $n-1$ archi, la complessità complessiva sarà $O(n(m + n \log n))$, ossia:
$$\boxed{O(nm + n^2 \log n)}$$
Esiste però un teorema, similmente al caso dello Shortest Path egoistico, che afferma che il meccanismo $M_{SPT}$ può essere implementato in tempo $O(m + n \log n)$ --> è possibile calcolare tutti i pagamenti mantenendo la stessa complessità asintotica dell'algoritmo di Dijkstra.

### Esercizi
**Esercizio 1 – Seconda migliore macchina (slide 46)**

Considerare lo scenario della Single Item Auction, nella versione di minimizzazione, in cui un singolo job deve essere assegnato a una delle macchine disponibili.

Ogni macchina è un agente egoista che conosce privatamente il proprio costo di esecuzione del job.

Se l'obiettivo è assegnare il job alla macchina con il costo più basso, sappiamo che il meccanismo VCG corrispondente all'asta di Vickrey è truthful.

Supponiamo invece che il sistema voglia assegnare il job alla seconda macchina migliore, ossia quella avente il secondo costo più basso.

È possibile progettare un meccanismo truthful per questo problema?

In particolare, il professore suggerisce di interrogarsi sulla natura utilitaristica o one-parameter del problema e sulla possibilità di applicare i relativi meccanismi.

**Esercizio 2 – SPT con agenti che controllano più archi (slide 47)**

Considerare lo scenario in cui ogni agente può controllare più di un arco del grafo e si vuole progettare un meccanismo truthful per calcolare uno Shortest Path Tree.

I pesi degli archi controllati dall'agente sono informazioni private e la sua valutazione rispetto a una soluzione è pari alla somma dei pesi reali dei propri archi selezionati.

È possibile utilizzare i meccanismi VCG? È possibile utilizzare i meccanismi OP?

---

Recappino da OP in poi

<img src="imgs/5_20.png" width="400">

<img src="imgs/5_21.png" width="400">
