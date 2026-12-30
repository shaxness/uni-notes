In questa lezione si affronta un problema di Algorithmic Mechanism Design dove il calcolo della soluzione socialmente ottima è computazionalmente difficile.

Vedremo come, sfruttando la teoria dei **One-Parameter Problems**, sia possibile costruire un meccanismo truthful anche usando un algoritmo di approssimazione.

### Combinatorial Auctions con Single-Minded Buyers
Consideriamo un'asta combinatoria caratterizzata da:
- $m$ oggetti indivisibili
- $n$ agenti (buyers)
- ogni agente $i$ è interessato a un determinato insieme di oggetti $S_i$
- ogni agente $i$ ha una valutazione privata $t_i \ge 0$ per l'insieme $S_i$

Gli agenti sono detti **single-minded** in quanto interessati esclusivamente ad ottenere l'intero insieme $S_i$: riceverne solo una parte non ha alcun valore per loro.  
In particolare $S_i$ è l'informazione pubblica, $t_i$ quella privata e $r_i$ è il tipo dichiarato dall'agente $i$ al meccanismo.

Essendo inoltre gli oggetti indivisibili, due agenti che desiderano uno stesso oggetto non possono essere entrambi soddisfatti.

L'**obiettivo** del meccanismo è determinare un insieme di vincitori $W$ tale che:
$$S_i \cap S_j = \emptyset \quad \forall i,j \in W, i \neq j$$
e che massimizzi il social welfare, i.e.:
$$\boxed{\max_{W \in F} \sum_{i \in W} t_i}$$
dove $F$ è l'insieme delle soluzioni ammissibili (tutti i possibili insiemi di vincitori che non condividono oggetti).

Quindi l'obiettivo non è massimizzare il guadagno del venditore, ma il valore complessivo generato dall'allocazione degli oggetti.

es. 

<img src="imgs/6_1.png" width="400">

---

Le Combinatorial Auctions sono un **problema utilitario**: possiamo infatti definire la valutazione dell'agente $i$ come:
$$v_i(t_i, W) = \begin{cases} t_i & \text{se } i \in W \\ 0 & \text{altrimenti} \end{cases}$$
e l'obiettivo del meccanismo coincide esattamente con il massimizzare la somma delle valutazioni degli agenti:
$$\max_{W \in F} \sum_{i \in W} v_i(t_i, W)$$
Si può quindi applicare il meccanismo VCG, definendo:
$$g(r) = \argmax_{W \in F} \sum_{i = 1}^n v_i(r_i, W)$$
e usando i pagamenti di Clarke:
$$p_i(r) = \sum_{j \neq i} v_j(r_j, g(r_{-i})) - \sum_{j \neq i} v_j(r_j, g(r))$$
dove però, in questo caso, il pagamento è effettuato dall'agente al sistema dato che si tratta di un'asta.

Il meccanismo VCG applicato a questo problema tuttavia **nasconde un problema computazionale**: il meccanismo richiede che l'algoritmo $g$ calcoli la soluzione socialmente ottima... tuttavia **il problema delle Combinatorial Auctions è NP-hard** e non solo! **È anche difficile da approssimare**.

### Inapprossimabilità delle Combinatorial Auctions
> **Teorema**: Per ogni costante $\varepsilon > 0$, il problema delle Combinatorial Auctions è NP-hard da approssimare entro un fattore di
> $$m^{\frac{1}{2} - \varepsilon}$$
> dove $m$ è il numero di oggetti.

Per dimostrare il Teorema usiamo una riduzione dal problema di **Maximum Independent Set**.  
Dato un grafo non orientato
$$G = (V, E)$$
un Independent Set è un insieme di nodi $I \subseteq V$ tale che nessuna coppia di nodi in $I$ sia connessa da un arco in $E$.

L'obiettivo del problema di Maximum Independent Set è trovare un independent set di cardinalità massima.

Il risultato di inapprossimabilità per il problema di Maximum Independent Set è il seguente:
> **Teorema**: Per ogni costante $\delta > 0$, il problema di Maximum Independent Set è NP-hard da approssimare entro un fattore di
> $$n^{1 - \delta}$$
> dove $n$ è il numero di nodi del grafo.
Questo risultato è molto negativo e dimostra quando MIS sia un problema difficile da approssimare, in quanto selezionare semplicemente un singolo nodo qualsiasi del grafo fornisce già un indipendent set di carinalità 1 e che quindi rappresenta una banale $n$-approssimazione.

#### Riduzione da MIS a Combinatorial Auctions
Partendo da un'istanza di Maximum Independent Set, costruiamo un'istanza delle Combinatorial Auctions come segue:
- ad ogni nodo del grafo associamo un agente
- a ogni arco associamo un oggetto
- ogni agente $i$ richiede l'insieme $S_i$ degli archi incidenti al nodo $i$
- ogni agente $i$ ha valutazione $t_i = 1$

<img src="imgs/6_2.png" width="400">

Si osserva che due nodi sono adiacenti se e solo se i corrispondenti agenti richiedono almeno un oggetto in comune, pertanto è facile vedere come
$$\text{I è un IS} \iff \text{I è anche un insieme di vincitori ammissibile}$$
Inoltre, dato che tutte le valutazioni sono pari a 1:
$$OPT_{MIS} = OPT_{CA}$$

#### Dimostrazione dell'inapprossimabilità
Supponiamo per assurdo di avere un algoritmo polinomiale per le Combinatorial Auctions con fattore di approssimazione
$$m^{\frac{1}{2} - \varepsilon}$$
dove $m$ è il numero di oggetti (e numero di archi del grafo nella riduzione).

Poiché in un grafo di $n$ nodi abbiamo $m = |E| \le n^2$ otterremmo, tramite riduzione, un algoritmo di approssimazione per il MIS con fattore:
$$m^{\frac{1}{2} - \varepsilon} \le (n^2)^{\frac{1}{2} - \varepsilon} = n^{1 - 2\varepsilon}$$
Ponendo $\delta = 2\varepsilon$ otteniamo un algoritmo di approssimazione per il MIS polinomiale con fattore di approssimazione
$$n^{1 - \delta}$$
contraddicendo il Teorema di inapprossimabilità per il MIS, a meno che $P = NP$.

### Combinatorial Auctions come One-Parameter Problems
Fortunatamente le Combinatorial Auctions non sono solo un problema utilitario, ma anche un **Binary Demand Problem**, quindi un caso particolare dei One-Parameter Problems.  
Infatti:
$$v_i(t_i, W) = t_i w_i(W)$$
dove 
$$w_i(W) = \begin{cases} 1 & \text{se } i \in W \\ 0 & \text{altrimenti} \end{cases}$$
dove $W$ è l'insieme dei vincitori.
 
Possiamo quindi usare la caratterizzazione dei meccanismi truthful vista nella elzione precedente, e ciò ci offre un importante vantaggio: **non siamo più vincolati ad usare un algoritmo che calcoli la soluzione ottima, ma possiamo anche usare un algoritmo di approssimazione (purché questo sia monotono)!**

---

In questo caso però stiamo parlando di un problema di massimizzazione --> **monotonia nei problemi di massimizzazione**, in questo caso cioè la funzione carico di lavoro deve essere **monotona non decrescente** rispetto alle dichiarazioni degli agenti.

Più formalmente, fissate le dichiarazioni degli altri agenti:
$$r_i' \gt r_i \implies w_i(r_i') \ge w_i(r_i)$$
ossia:
- se un agente vince dichiarando $r_i$ --> deve continuare a vincere se aumenta la propria offerta
- se un agente perde dichiarando $r_i$ --> deve continuare a perdere se diminuisce la propria offerta

---

Essendo un Binary Demand Problem inoltre, abbiamo una soglia $\theta_i$ che separa le dichiarazioni vincenti da quelle perdenti:

<img src="imgs/6_3.png" width="400">

e come sappiamo il pagamento effettuato dall'agente al sistema sarà proprio pari alla sua soglia in caso di vittoria:
$$p_i(r) = \begin{cases} \theta_i & \text{se } i \in W \\ 0 & \text{altrimenti} \end{cases}$$
La soglia è quindi null'altro che **la minima offerta necessaria per vincere**.

A questo punto vogliamo costruire un algoritmo $g$ che sia:
- monotono
- computazionalmente efficiente (**tempo poly**)
- dotato di un buon fattore di approssimazione

#### Un algoritmo greedy di approssimazione per CA
L'idea dell'algoritmo è ordinare gli agenti non semplicemente in base alla loro dichiarazione $r_i$, ma rispetto al rapporto:
$$\boxed{\frac{r_i}{\sqrt{|S_i|}}}$$
In questo modo si favoriscono gli agenti che:
- dichiarano un valore elevato
- richiedono un numero ridotto di oggetti

L'algoritmo procede come segue:
1. si ordinano gli agenti in ordine non decrescente rispetto a:
   $$\frac{r_1}{\sqrt{|S_1|}} \ge \frac{r_2}{\sqrt{|S_2|}} \ge ... \ge \frac{r_n}{\sqrt{|S_n|}}$$
2. si inizializzano:
   $$W = \emptyset, \quad X = \emptyset$$
   dove $W$ è l'insieme dei vincitori e $X$ l'insieme degli oggetti già allocati
3. si scorrono gli agenti in ordine e, per ogni agente $i$, se
   $$S_i \cap X = \emptyset$$
   allora si aggiunge $i$ a $W$ e si aggiornano gli oggetti allocati:
   $$W \gets W \cup \{i\}, \quad X \gets X \cup S_i$$
4. Restituiamo $W$

Questo algoritmo è chiaramente **polinomiale**.  
Dobbiamo dimostrare le altre due proprietà: 
- l'algoritmo è **monotono**
- l'algoritmo garantisce fattore di approssimazione pari a $\sqrt{m}$, dove $m$ è il numero di oggetti.

#### Dimostrazione della monotonia
> **Lemma**: L'algoritmo greedy è monotono.
>
> **Dimostrazione**: supponiamo che l'agente $i$ venga selezionato dichiarando $r_i$. Se aumenta la propria dichiarazione 
> $$r_i' > r_i$$
> allora aumenta anche il suo rapporto
> $$\frac{r_i'}{\sqrt{|S_i|}} > \frac{r_i}{\sqrt{|S_i|}}$$
> quindi l'agente $i$ si sposta a una posizione precedente nell'ordinamento.
>
> Poiché nella posizione originale chi oggetti che richiedeva erano ancora disponibili, lo saranno necessariamente anche nella nuova posizione (perché ha ancora più priorità) --> l'agente $i$ continuerà ad essere selezionato.
>
> Pertanto vale che
> $$w_i(r_i) = 1 \implies w_i(r_i') = 1$$
> ossia l'algoritmo è monotono.
>
> $\blacksquare$

NB. è sufficiente dimostrare l'implicazione "se pago e vinco a maggior ragione se pago di più vincerò ancora" e non serve dimostrare "se pago e perdo a maggior ragione se pago di meno perderò ancora" perché queste due condizioni sono logicamente equivalenti.

<img src="imgs/6_4.png" width="400">

#### Calcolo dei pagamenti
Avendo dimostrato la monotonia, possiamo costruire un meccanismo truthful usando i pagamenti di soglia.

Rimane ora quindi da capire come calcolare in modo efficiente la soglia $\theta_i$ per ogni vincitore.  

Consideriamo un agente vincitore $i \in W$ e procediamo come segue:
- rimuoviamo l'agente $i$
- eseguiamo nuovamente l'algoritmo greedy sugli agenti rimanenti
- individuiamo il primo agente $j$ selezionato dall'algoritmo tale per cui
  $$S_j \cap S_i \neq \emptyset$$

ossia l'agente $j$ costituisce il primo ostacolo nella selezione di $i$, infatti:
- se $i$ si trova prima di $j$ nell'ordinamento --> viene selezionato
- se invece si trova dopo $j$, allora non viene selezionato dato che alcuni degli oggetti che richiede sono stati già assegnati

<img src="imgs/6_5.png" width="400">

La soglia quindi corrisponde proprio al valore per cui i due agenti si equivalgono nell'ordinamento (se appena superiore, allora $i$ viene scelto prima di $j$, se appena inferiore no):
$$\frac{\theta_i}{\sqrt{|S_i|}} = \frac{r_j}{\sqrt{|S_j|}}$$
Ricaviamo così la soglia:
$$\boxed{p_i = \theta_i = r_j \frac{\sqrt{|S_i|}}{\sqrt{|S_j|}}}$$
Se non esiste alcun agente $j$ che entra in conflitto con $i$ --> la soglia è 0.

Anche in questo caso si osserva esplicitamente che il pagamento dipende solo dalle dichiarazioni degli altri agenti e non da quella del vincitore stesso. 

Inoltre il calcolo dei pagamenti è chiaramente polinomiale dato che è sufficiente rieseguire l'algoritmo greedy per ogni vincitore.

#### Dimostrazione del fattore di approssimazione
> **Teorema**: L'algoritmo greedy garantisce un fattore di approssimazione pari a $\sqrt{m}$, dove $m$ è il numero di oggetti.

(ricordiamo che il fattore di approssimazione limite per CA è $m^{\frac{1}{2} - \varepsilon}$, quindi il nostro algoritmo greedy è ottimo fino a un fattore costante).

Per la dimostrazione, indichiamo con:
- $W$ l'insieme dei vincitori selezionati dall'algoritmo greedy
- $OPT$ l'insieme dei vincitori della soluzione ottima

Entrambe le soluzioni sono calcolate rispetto ai tipi dichiarati. Per ogni agente $i \in W$ definiamo:
$$OPT_i = \{j \in OPT : j \ge i \land S_j \cap S_i \neq \emptyset\}$$
ossia $OPT_i$ contiene gli agenti della soluzione ottima che:
- si trovano nella stessa posizione di $i$ o successiva nell'ordinamento (attenzione al fatto che con ordinamento si fa sempre riferimento alla lista del greedy!)
- richiedono almeno un oggetto in comune con $i$

(NB. verrebbe spontaneo pensare che se ho $i$ e poi $j$ ed entrano in conflitto allora non possono entrambi far parte di una soluzione ammissibile, tantomeno della soluzione ottima. Il punto infatti è che nella definizione di $OPT_i$ è che $i$ non appartiene necessariamente alla soluzione ottima $OPT$: se ci sono agenti al di là di $i$ che fanno parte di $OPT_i$ allora $i$ non può essere parte di $OPT$ e in più quegli agenti non devono essere in conflitto tra loro.  
Quindi in definitiva o $i$ appartiene a $OPT$ e $OPT_i = \{i\}$ oppure $i$ non appartiene a $OPT$ (ma potrebbe essere vincitore secondo il greedy) e allora $OPT_i$ contiene tutti gli agenti della soluzione ottima che entrano in conflitto con $i$).

L'idea è quella di associare ad ogni vincitore greedy gli agenti della soluzione ottima con cui il vincitore entra in conflitto.  
Ogni agente $j \in OPT$:
- è stato selezionato anche dall'algoritmo greedy --> appartiene a $OPT_j$
- oppure è stato scartato **dal greedy** perché un precedente agente $i \in W$ richiedeva almeno uno dei suoi oggetti --> appartiene a $OPT_i$

Possiamo quindi scrivere:
$$OPT = \bigcup_{i \in W} OPT_i$$
dove gli insiemi $OPT_i$ non sono necessariamente disgiunti.

Il passaggio fondamentale a questo punto è dimostrare che, per ogni agente $i \in W$:
$$\boxed{\sum_{j \in OPT_i} r_j \le \sqrt{m} r_i}$$
ossia che il valore complessivo degli agenti ottimi associati a $i$ non supera $\sqrt{m}$ volte il valore dell'agente $i$ selezionato dal greedy.  
Dimostrando questa proprietà, sarà immediato dimostrare il fattore d'approssimazione complessivo.

Per definizione di $OPT_i$, ogni agente $j \in OPT_i$ si trova nell'ordinamento nella stessa posizione di $i$ o successivamente, quindi:
$$\frac{r_i}{\sqrt{|S_i|}} \ge \frac{r_j}{\sqrt{|S_j|}}$$
da cui otteniamo:
$$r_j \le r_i \frac{\sqrt{|S_j|}}{\sqrt{|S_i|}}$$
Sommando per ogni agente appartenente a $OPT_i$:
$$\sum_{j \in OPT_i} r_j \le \frac{r_i}{\sqrt{|S_i|}} \sum_{j \in OPT_i} \sqrt{|S_j|}$$

---

A questo punto applichiamo la disuguaglianza di Cauchy-Schwarz:
$$
\boxed{
\left|\sum_{j=1}^{k}a_jb_j\right|
\leq
\sqrt{\sum_{j=1}^{k}a_j^2}
\sqrt{\sum_{j=1}^{k}b_j^2}
}
$$
Nel nostro caso poniamo $a_j = 1$ e $b_j = \sqrt{|S_j|}$, quindi otteniamo:
$$
\sum_{j\in OPT_i}1\cdot\sqrt{|S_j|}
\leq
\sqrt{\sum_{j\in OPT_i}1^2}
\sqrt{\sum_{j\in OPT_i}\left(\sqrt{|S_j|}\right)^2}
$$
e poiché 
$$\sum_{j\in OPT_i}1^2 = |OPT_i| \quad \text{e} \quad \sum_{j\in OPT_i}\left(\sqrt{|S_j|}\right)^2 = \sum_{j\in OPT_i}|S_j|$$
arriviamo a:
$$\sum_{j \in OPT_i} \sqrt{|S_j|} \le \sqrt{|OPT_i|} \sqrt{\sum_{j \in OPT_i} |S_j|}$$
Pertanto, tornando al bound sulla somma degli $r_j$ nell'insieme $OPT_i$:
$$\sum_{j \in OPT_i} r_j \le \frac{r_i}{\sqrt{|S_i|}} \sqrt{|OPT_i|} \sqrt{\sum_{j \in OPT_i} |S_j|}$$
A questo punto facciamo due osservazioni.

**Prima osservazione**: 
$$|OPT_i| \le |S_i|$$
infatti, ciascun agente appartenente a $OPT_i$ richiede per definizione almeno un oggetto appartenente a $S_i$.  
Ma dato che gli agenti in questione fanno parte della soluzione ottima --> non possono entrare in conflitto tra loro --> ognuno di essi deve entrare in conflitto con $i$ richiedendo un oggetto diverso dagli altri, quindi si spiega la disuguaglianza.

<img src="imgs/6_6.png" width="400">

**Seconda osservazione**:
$$\sum_{j \in OPT_i} |S_j| \le m$$
infatti gli insiemi richiesti dagli agenti nella soluzione ottima sono disgiunti e il numero complessivo di oggetti disponibili è $m$.

Sostituendo queste due disuguaglianze:
$$\sum_{j \in OPT_i} r_j \le \frac{r_i}{\sqrt{|S_i|}} \sqrt{|S_i|} \sqrt{m}$$
e semplificando abbiamo ottenuto il risultato desiderato:
$$\boxed{\sum_{j \in OPT_i} r_j \le \sqrt{m} r_i}$$

---

**Conclusione della dimostrazione**

Poiché tutti gli agenti della soluzione ottima appartengono ad almeno uno degli insiemi $OPT_i$ (abbiamo infatti visto che $OPT = \bigcup_{i \in W} OPT_i$), possiamo scrivere:
$$\sum_{j \in OPT} r_j \le \sum_{i \in W} \sum_{j \in OPT_i} r_j$$
e sostituendo il bound appena dimostrato:
$$\sum_{j \in OPT} r_j \le \sum_{i \in W} \sqrt{m} r_i = \sqrt{m} \sum_{i \in W} r_i$$
Pertanto:
$$\boxed{\frac{\sum_{j \in OPT} r_j}{\sum_{i \in W} r_i} \le \sqrt{m}}$$
L'algoritmo greedy è quindi una $\sqrt{m}$-approssimazione per il problema delle Combinatorial Auctions.

$\blacksquare$

---

Riguardo l'ultimo passaggio della dimostrazione, si dimostra la disuguaglianza con le dichiarazioni dell'ottimo al numeratore perché il problema è di massimizzazione e quindi il valore della soluzione ottima è maggiore o uguale a quello della soluzione calcolata dal greedy.

In conclusione, abbiamo costruito un meccanismo per le CA che è:
- **truthful** grazie alla monotonia dell'algoritmo e ai pagamenti di soglia
- **computazionalmente efficiente** grazie alla complessità polinomiale dell'algoritmo greedy e del calcolo dei pagamenti
- **approssimato** in quanto garantisce fattore di approssimazione pari a $\sqrt{m}$

Inoltre, ricordando il teorema di inapprossimabilità $m^{\frac{1}{2} - \varepsilon}$, possiamo osservare che il fattore di approssimazione ottenuto è sostanzialmente il migliore possibile rispetto all'esponente di $m$.

---

Riguardo il fattore di approssimazione, questo non comporta la truthfulness o l'efficienza del meccanismo, ma garantisce che l'obiettivo del meccanismo (massimizzare il social welfare) sia raggiunto in maniera ragionevolmente buona, anche se non ottima.  
Quindi con un meccanismo di questo tipo non è detto che massimizzeremo il social welfare (ciò comporterebbe la risoluzione di un problema NP-hard), ma possiamo comunque garantire che il social welfare ottenuto sia almeno $\frac{1}{\sqrt{m}}$ volte quello ottimo.

Il concetto fondamentale della lezione è proprio che la caratterizzazione dei OP problems ci permette di superare i limiti computazionali di VCG, rinunciando all'ottimalità della soluzione ma mantenendo la truthfulness.