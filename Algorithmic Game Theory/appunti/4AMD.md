Il **Mechanism Design** si occupa di progettare sistemi dove si vuole ottenere un certo *outcome* interagendo con agenti egoistici e razionali.  
Rispetto ai giochi visti cambia la prospettiva: nella **GT** sono date le regole del gioco e si vuole studiarne gli equilibri, nel **MD** si vogliono progettare le regole del gioco in modo da ottenere un certo risultato desiderato.

Le caratteristiche fondamentali in questo scenario sono: 
- gli agenti egoisti che vogliono massimizzare la propria utilità
- il fatto che gli agenti hanno info private che il sistema non conosce 

es. supponiamo di voler calcolare il cammino minimo in un grafo, dove ogni arco appartiene a ogni agente che conosce il costo reale --> il sistema conosce la topologia ma non i pesi degli archi --> si vuole progettare un **meccanismo che incentivi gli agenti a rivelare le info private** affinché si possa calcolare una soluzione ottima rispetto ai valori reali.

## Single Item Auction
Consideriamo un'asta tramite cui il sistema vuole vendere un oggetto (es. urlo di Munch). Partecipano tre agenti, e ognuno di essi attribuisce un valore privato all'oggetto:
- $t_1 = 10$
- $t_2 = 12$
- $t_3 = 7$

Questi valori sono detti **tipi privati** e rappresentano il massimo prezzo che ogni agente è disposto a pagare per l'oggetto. Il sistema vuole assegnare l'oggetto all'agente che lo valuta maggiormente (in questo caso 2), ma non conosce i valori reali. 

Chiede quindi agli agenti di fare offerte in busta chiusa: $r = (r_1, r_2, r_3)$ dove $r_i$ è il **tipo riportato** dall'agente $i$, che non coincide necessariamente con il tipo privato $t_i$. 

Il sistema deve progettare un **meccanismo** fatto di due componenti:
- una **regola di allocazione** che stabilisce il vincitore
- uno **schema di pagamento** che stabilisce quanto il vincitore deve pagare (sia $k$ il vincitore --> $p_k$)

Allora l'utilità di un agente $i$ è data da:
$$u_i = \begin{cases}
t_i - p_i & \text{se vince l'oggetto} \\
0 & \text{altrimenti}
\end{cases}$$
Ribadiamo che l'obiettivo degli agenti è massimizzare la propria utilità, mentre quello del sistema assegnare l'oggetto all'agente che lo valuta di più realmente, indipendentemente dal ricavo dell'asta.

### Primo meccanismo: oggetto gratis
Questo semplice meccanismo prevede che:
- vince chi presenta l'offerta più alta
- il vincitore non paga nulla ($p_k = 0$)

In questo caso tutti gli agenti sono incentivati a dichiarare un valore arbitrariamente grande in quanto ottenere l'oggetto non comporta alcuna spesa, tutti dichiarano infinito per massimizzare l'utile.  
Il meccanismo quindi non permette di trovare il vincitore né tantomeno di capire chi attribuisce *davvero* il valore maggiore all'oggetto.

### Secondo meccanismo: First Price Auction
Qui:
- vince chi presenta l'offerta più alta
- il vincitore paga esattamente quanto ha offerto

Qui gli agenti sono incentivati a offrire meno del tipo privato, di modo da ottenere utile positivo in caso di vittoria.

<img src="imgs/4_1.png" width="400">

### Vickrey Auction (Second Price Auction)
L'asta di Vickrey risolve il problema adottando il seguente meccanismo:
- vince chi presenta l'offerta più alta
- il vincitore **paga quanto offerto dal secondo classificato**

Con questo meccanismo *dichiarare il tipo privato è strategia dominante*

<img src="imgs/4_2.png" width="400">

> **Teorema**: nell'asta di Vickrey, per ogni agente $i$, dichiarare il proprio tipo privato ($r_i = t_i$) è una strategia dominante.
>
> **Dimostrazione**:
> Fissiamo un agente $i$, il suo tipo privato $t_i$ e le offerte degli altri agenti. Sia:
> $$R = \max_{j \neq i} r_j$$
> la migliore offerta effetuata dagli altri agenti.
>
> Osserviamo che l'agente $i$ non conosce $R$, dato che le offerte sono fatte in busta chiusa. Si distinguono due casi.
>
> **Caso 1: $t_i \ge R$**
> - se dichiara la verità, ottiene utile $u_i = t_i - R \ge 0$
> - se dichiara un qualsiasi $r_i \gt R$, vince comunque e ottiene lo stesso utile
> - se dichiara $r_i \lt R$ ottiene utile zero dato che perderebbe l'asta.
>
> **Caso 2: $t_i \lt R$**
> - se dichiara la verità, ottiene utile $u_i = 0$ dato che perde l'asta
> - se dichiara un altro valore $r_i \lt R$ perde comunque
> - se dichiara $r_i \gt R$ allora vince, ma ottiene un utile negativo $u_i = t_i - R \lt 0$ dato che paga più di quanto l'oggetto valga per lui
>
> Quindi anche nel caso 2 mentire non è conveniente (meglio zero che meno di zero...).
>
> In particolare, se l'offerta coincide con $R$ --> vincere o perdere non cambia l'utile dato che in entrambi i casi è pari a zero.  
>
> Ma quindi indipendentemente dalle strategie degli altri agenti, dichiarare la verità massimizza sempre il proprio utile.
>
> $\blacksquare$

NB. nella Vickrey Auction dire la verità non necessariamente l'unica strategia ottima, ma nessun'altra permette di ottenere un utile strettamente maggiore (es. caso 1, lui può anche dichiarare più di quanto vale il suo tipo privato ma non otterrà un utile maggiore).

---

Un'altro modo di vedere la Vicrey Auction è nell'altra sua versione come problema di **minimizzazione**: immaginiamo che il sistema debba assegnare un lavoro (*job*) ad una delle macchine disponibili.  
Il tipo privato $t_i$ rappresenta il costo sostenuto dalla macchina $i$ per eseguire il lavoro, e il sistema vuole assegnare il lavoro alla macchina che lo esegue al costo minore.

Il meccanismo diventa:
- vince chi presenta l'offerta più bassa
- il vincitore riceve un pagamento pari alla secondo offerta più bassa

L'utilità di un agente $i$ sarà pari a $u_i = p_i - t_i$ se vince, e zero altrimenti. Anche in questa versione di minimizzazione, dichiarare la verità è strategia dominante.  

<img src="imgs/4_3.png" width="400">

Useremo da questo momento in poi la notazione relativa ai **problemi di minimizzazione**.

## Formalizzazione del Mechanism Design
Gli ingredienti fondamentali per formalizzare un problema di **Mechanism Design** sono:
- un insieme di $N$ giocatori
- **Tipi privati**: ogni agente $i$ ha un'informazione privata $t_i \in T_i$ (dove $T_i$ è lo spazio dei tipi dell'agente)
- **Feasible outcomes**: l'insieme $F$ di tutti i possibili risultati ammissibili
- **Social Choice Function**: la funzione che identifica il risultato desiderato dal sistema rispetto ai tipi privati $f(t) \in F$, dove $t = (t_1, t_2, ..., t_n)$ è il vettore dei tipi privati di tutti gli agenti
- **Tipi riportati**: i valori dichiarati dagli agenti al sistema $r = (r_1, r_2, ..., r_n)$

Ogni agente ha uno spazio di strategie $S_i$ ed effettua una di esse, noi ci restringiamo ai **Direct Revelation Mechanisms** dove la strategia di un agente consiste nel dichiarare direttamente un valore appartenente allo spazio dei tipi $r_i \in T_i$ dell'agente (chiaramente non è detto che $r_i = t_i$) --> in questo sottinsieme di meccanismi quindi $S_i = T_i$.

Ad es. nell'asta di minimizzazione i risultati ammissibili erano tutti i possibili assegnamenti di un lavoro a una delle macchine disponibili, e la Social Choice Function era:
$$f(t) = \arg\min_i t_i$$
ossia il sistema vuole individuare l'agente con il tipo privato più basso.

---

Per ogni agente $i$ ed ogni outcome ammissibile $x \in F$, definiamo la **funzione di valutazione** 
$$v_i(t_i, x)$$
Nei problemi di minimizzazione questa funzione rappresenta il **costo realmente sostenuto dall'agente $i$ se viene selezionato l'outcome $x$**

Ad es. sempre nell'asta di minimizzazione:
$$v_i(t_i, x) = \begin{cases}
t_i & \text{se $x$ assegna il lavoro all'agente $i$} \\
0 & \text{altrimenti}
\end{cases}$$
ossia se la macchina viene selezionata allora deve sostenere il costo per eseguire il lavoro $t_i$, altrimeni non sostiene alcun costo.

Il sistema definisce poi un pagamento $p_i(r)$ per ogni agente in base ai tipi riportati, con utilità dell'agente $i$ quindi pari a:
$$\boxed{u_i(t_i, r) = p_i(r) - v_i(t_i, x(r))}$$
Fondamentale ribadire la differenza tra tutte queste quantità:
- $t_i$ informazione privata reale dell'agente $i$
- $r_i$ informazione dichiarata dall'agente $i$ al sistema
- $v_i(t_i, x(r))$ costo realmente sostenuto nell'outcome $x(r)$ dall'agente $i$ in base al tipo privato reale $t_i$
- $p_i(r)$ pagamento ricevuto dall'agente $i$ in base ai tipi riportati
- u_i(t_i, r)$ guadagno netto dell'agente $i$ in base al tipo privato reale $t_i$ e ai tipi riportati $r$

<img src="imgs/4_4.png" width="400">

Si noti in particolare come la valutazione $v_i$ dipende da $t_i$ e non da $r_i$ --> anche se un agente mente sul proprio costo, comunque quello che dovrà sostenere è quello reale.

---

A questo punto un meccanismo è una coppia
$$M = \left< g(r), p(r) \right>$$
dove:
- $g(r)$ è l'algoritmo che calcola un outcome $x=g(r)$ come funzione dei tipi riportati $r$
- $p(r)$ è lo schema di pagamento che stabilisce come ogni agente deve pagare rispetto ai tipi riportati $r$

<img src="imgs/4_5.png" width="400">

L'**obiettivo** è progettare il meccanismo affinché, all'equilibrio, valga:
$$\boxed{g(r) = f(t)}$$
ossia il sistema deve riuscire a calcolare il risultato desiderato rispetto ai tipi reali pur conoscendo solo quelli dichiarati dagli agenti.

### Meccanismi Truthful
Un meccanismo **implementa la Social Choice Function in strategie dominanti** se esiste un vettore di strategie dominanti $r^*$ tale per cui:
$$g(r^*) = f(t)$$
In particolare un meccanismo si dice **truthful** (o **strategy-proof** o **incentive compatible**) quando dichiarare il proprio tipo privato è una strategia dominante per ogni agente. 

Formalmente sarebbe a dire
$$u_i(t_i, (r_{-i}, t_i)) \ge u_i(t_i, (r_{-i}, r_i))$$
per ogni agente $i$ e per ogni possibile vettore di tipi riportati $r$.

**In un meccanismo truthful quindi $r^* = t$ --> l'algoritmo può essere eseguito sui valori reali, per cui $g(t) = f(t)$.**  
Qui l'idea fondamentale del Mechanism Design: sfruttare l'egoismo degli agenti per ottenere informazioni veritiere.

### Esempi di problemi di Mechanism Design

#### Multiunit Auction
Si vogliono assegnare $k$ oggetti identici a $N$ agenti, con $k \lt N$.

Ogni agente desidera al più un solo oggetto e ha un tipo privato $t_i$ che rappresenta il valore che attribuisce all'oggetto.  
Gli outcome possibili sono
$$F = \{X \subseteq \{1, 2, ..., N\} : |X| = k\}$$
ed il sistema vuole individuare l'insieme di vincitori che massimizza il valore complessivo
$$f(t) = \arg\max_{X \in F} \sum_{i \in X} t_i$$

#### Sponsored Search Auctions
Un motore di ricerca deve assegnare $k$ slot pubblicitari a diverse aziende, e ad ogni posizione $j$ è associata una probabilità di click $\alpha_j$ dove 
$$\alpha_1 \ge \alpha_2 \ge ... \ge \alpha_k$$
Il tipo privato $t_i$ rapprsenta il valore che l'azienda $i$ attribuisce ad un click. 

I feasible outcomes sono $F = \{(x_1, x_2, ..., x_k) : x_i \in \{1, 2, ..., N\}$.  
Se l'agente $i$ ottiene la posizione $j$ pagando $p_i$ per ogni click, allora la sua *utilità attesa* sarà pari a $u_i = \alpha_j (t_i - p_i)$.  

Il sistema vuole massimizzare il valore totale atteso, assegnando le posizioni migliori agli agenti che danno maggior valore ai click.

<img src="imgs/4_6.png" width="400">

#### Public Project
Il sistema deve decidere se realizzare o meno un'opera pubblica (es. costruzione di un ponte) avente costo $C$.  
Ogni cittadino attribuisce all'opera un valore privato $t_i$.

Gli outcome possibili stavolta sono solo $F = \{0, 1\}$ dove $0$ significa non realizzare l'opera e $1$ significa realizzarla.  
Ogni cittadino deve pagare una tassa $p_i$ se l'opera viene realizzata, e la sua utilità sarà pari a:
$$u_i = \begin{cases}
t_i - p_i & \text{se l'opera viene realizzata} \\
0 & \text{altrimenti}
\end{cases}$$

Il sistema vuole costruire il ponte se e soltanto se 
$$\sum_{i=1}^N t_i \gt C$$
quindi il meccanismo deve incentivare i cittadini a dichiarare il proprio valore reale e stabilire i rispettivi pagamenti.

(poi manca l'esempio con Bilateral Trade, che il prof ha saltato)

#### Buying a path in a Network
Si considera un grafo dove ogni arco $e$ appartiene a un agente egoista. Il tipo privato $t_e$ rappresenta il costo reale dell'uso dell'arco.  

Il sistema vuole calcolare il cammino minimo tra due nodi $s$ e $t$ rispetto ai costi reali che non conosce esplicitamente.

Gli outcome ammissibili $F$ sono tutti i possibili cammini tra $s$ e $t$. 

La valutazione di un agente $e$ rispetto ad un outcome $x$ (cammino $P$) è pari a:
$$v_e(t_e, P) = \begin{cases}
t_e & \text{se $e \in P$} \\
0 & \text{altrimenti}
\end{cases}$$

Un agente $e$ può dichiarare un costo $r_e$ arbitrario, e se poi il sistema sceglie un cammino con quell'arco allora l'agente avrà un utile pari a $u_e = p_e - t_e$.

Questo è l'esempio principale da tenere a mente per capire i meccanismi VCG.

## How to design truthful mechanisms?
Prima di passare alle tecniche per progettare meccanismi truthful, chiariamo il fatto che descriveremo risultati validi per *problemi di minimizzazione* (per la massimizzazione comunque risultati simili).

In particolare ribadiamo che:
- per ogni outcome $x \in F$, la **funzione di valutazione** $v_i(t_i, x)$ rappresenta il costo realmente sostenuto dall'agente $i$ se viene selezionato l'outcome $x$
- la **social choice function** $f(t)$ mappa il vettore dei *tipi privati* $t$ in un outcome ottimale $x \in F$ che minimizza il costo totale
- i pagamenti vanno dal meccanismo agli agenti

### Problemi MD utilitaristici

Un problema di Mechanism Design si dice **utilitaristico** se l'obiettivo consiste nel minimizzare la somma delle valutazioni degli agenti:
$$\boxed{f(t) = \arg\min_{x \in F} \sum_{i=1}^N v_i(t_i, x)}$$
Ad esempio, il problema del cammino minimo è utilitaristico dato che 
$$\sum_{e \in P} v_e(t_e, P) = \sum_{e \in P} t_e$$
in quanto gli archi che non appartengono al cammino hanno valutazione zero e l'obiettivo del sistema è minimizzare la somma dei costi reali degli archi selezionati.

Anche l'asta di minimizzazione è problema utilitaristico, dato che la somma delle valutazioni coincide con il costo del vincitore, che noi vogliamo minimizzare.

Per questa classe di problemi esiste una famiglia di meccanismi truthful: i **meccanismi VCG** (Vickrey-Clarke-Groves).

### VCG Mechanisms
Un meccanismo VCG è definito da due componenti principali.

**Algoritmo di allocazione**
$$\boxed{g(r) = \arg\min_{x \in F} \sum_{i=1}^N v_i(r_i, x)}$$
per cui il meccanismo seleziona l'outcome che minimizza la somma delle valutazioni rispetto ai **tipi riportati**

**Schema di pagamento**
$$\boxed{p_i(r) = h_i(r_{-i}) - \sum_{j \neq i} v_j(r_j, g(r))}$$
dove il pagamento dell'agente $i$ è fatto da due termini:
- $h_i(r_{-i})$ è una funzione arbitraria che dipende esclusivamente dalle dichiarazioni degli altri agenti
- $\sum_{j \neq i} v_j(r_j, g(r))$ è la somma delle valutazioni degli altri agenti rispetto all'outcome selezionato.

La caratteristica fondamentale di $h_i$ è che **l'agente $i$ non può modificarla cambiando la propria dichiarazione**.

---

L'**intuizione** sta nel fatto che, sostituendo il pagamento nella formula dell'utilità, otteniamo:
$$u_i(t_i, r) = h_i(r_{-i}) - \sum_{j \neq i} v_j(r_j, x) - v_i(t_i, x)$$
ossia l'utilità dell'agente $i$ è data da una quantità a lui costante, meno la somma dei costi degli altri agenti e del proprio costo reale --> **il pagamento è progettato per far sì che l'obiettivo individuale dell'agente coincida con quello del sistema** (i.e., in quanto problema utilitaristico, minimizzare la somma dei costi degli agenti).

---

**E se il problema non è utilitaristico?** Esistono in questo caso meccanismi general-proof nel caso in cui il tipo sia un singolo parametro (lo vedremo nella prossima lezione).

---

> **Teorema**: ogni meccanismo VCG è truthful per problemi di Mechanism Design utilitaristici.
>
> **Dimostrazione**:
>
> Fissiamo un agente $i$, il suo tipo privato $t_i$ e le dichiarazioni degli altri agenti $r_{-i}$. Sia:
> $$\hat{r} = (r_{-i}, t_i)$$
> Consideriamo ora due scenari: 
> - l'agente $i$ dichiara il vero
> - l'agente $i$ dichiara un valore $r_i \neq t_i$
>
> Gli outcome calcolati dal meccanismo saranno quindi rispettivamente:
> $$x = g(r_{-i}, t_i) = g(\hat{r})$$
> $$x' = g(r_{-i}, r_i)$$
> **Caso 1: l'agente dichiara il vero**:  
> in questo caso la sua utilità sarà pari a:
> $$u_i(t_i, \hat{r}) = h_i(r_{-i}) - \sum_{j \neq i} v_j(r_j, x) - v_i(t_i, x)$$
> inglobiamo l'ultimo termine nella sommatori:
> $$= h_i(r_{-i}) - \sum_{j=1}^N v_j(\hat{r_j}, x)$$
> **Caso 2: l'agente mente**: analogamente:
> $$u_i(t_i, (r_{-i}, r_i)) = h_i(r_{-i}) - \sum_{j \ne i} v_j(r_j, x') - v_i(t_i, x')$$
> quindi
> $$= h_i(r_{-i}) - \sum_{j=1}^N v_j(\hat{r_j}, x')$$
> L'**osservazione fondamentale** qui è che la sommatoria è calcolata rispetto allo stesso vettore $\hat{r} = (r_{-i}, t_i)$ dato che, anche quando l'agente mente, il suo costo effettivo continua a dipendere da $t_i$... cambia solo l'outcome selezionato!
>
> Ma per definizione dell'algoritmo VCG:
> $$x = g(\hat{r}) = \arg\min_{y \in F} \sum_{j=1}^N v_j(\hat{r_j}, y)$$
> e quindi:
> $$\sum_{j=1}^N v_j(\hat{r_j}, x) \le \sum_{j=1}^N v_j(\hat{r_j}, x')$$
> E poiché nel calcolo dell'utile $h_i(r_{-i})$ è costante e identica in entrambi i casi, otteniamo:
> $$\boxed{u_i(t_i, (r_{-i}, t_i)) \ge u_i(t_i, (r_{-i}, r_i))}$$
> quindi dichiarare il proprio tipo privato è una strategia dominante per ogni agente $i$.
> 
> $\blacksquare$

Possiamo vederla intuitivamente facendo riferimento al problema del cammino minimo: supponiamo che $i$ controlli un arco del grafo:
- se dice il vero --> il sistema calcola il cammino minimo $x$ usando il vettore dei pesi $\hat{r} = (r_{-i}, t_i)$ 
- se mente --> il sistema potrebbe calcolare un cammino diverso $x'$

Tuttavia nel calcolo dell'utilità dell'agente, la lunghezza dei due cammini è valutata sempre rispetto allo stesso vettore $\hat{r}$ che contiene il costo reale dell'arco $i$ --> poiché $x$ è già cammino minimo rispetto a quel vettore $\hat{r}$ (questo per definizione dell'algoritmo VCG) --> il cammino $x'$ non può avere costo inferiore rispetto a $x$ --> mentire non può aumentare l'utile dell'agente.

#### Come scegliere la funzione $h_i$?
La dimostrazione precedente vale per ogni funzione $h_i(r_{-i})$, tuttavia non tutte le scelte hanno senso dal punto di vista economico.

Ad es. impostando $h_i(r_{-i}) = 0$ nell'asta di minimizzazione, il pagamento del vincitore sarebbe pari a:
$$p_i = 0 - \sum_{j \neq i} v_j(r_j, g(r)) = 0$$
dato che tutti gli altri agenti hanno valutazione 0 non dovendo eseguire il lavoro.  
In tal modo il vincitore dovrebbe eseguire il lavoro gratuitamente, ottenendo $u_i = 0 - t_i = -t_i$

Gli altri giocatori addirittura otterrebbero un pagamento negativo pari all'opposto dell'offerta del vincitore $-t_i$ (in quanto la sommatoria esclude l'agente di cui stiamo calcolando l'utile, non il vincitore!)

<img src="imgs/4_7.png" width="400">

Cioè il vincitore lavora gratis e i perdenti devono pagare il sistema --> il meccanismo è ancora truthful, ma non è economicamente sensato.

Serve quindi una scelta più opportuna di $h_i$.

#### Clarke Payments
I pagamenti di Clarke costituiscono un caso particolare di meccanismi VCG dove
$$\boxed{h_i(r_{-i}) = \sum_{j \neq i} v_j(r_j, g(r_{-i}))}$$
dove $g(r_{-i})$ è l'outcome ottimale calcolato dal sistema **escludendo l'agente $i$**.

Allora il pagamento diventa:
diventa:
$$
\boxed{
\begin{aligned}
p_i(r)={}&\sum_{j\neq i}v_j(r_j,g(r_{-i}))\\
&-\sum_{j\neq i}v_j(r_j,g(r))
\end{aligned}
}
$$
ossia il pagamento è dao dalla differenza tra:
- costo ottimo sostenuto dagli altri agenti **in assenza** dell'agente $i$
- costo sostenuto dagli altri agenti nell'outcome selezionato dal meccanismo **in presenza** dell'agente $i$

Con i pagamenti di Clarke è possibile dimostrare che le utilità degli agenti sono sempre non negative quando dicono il vero --> sono incentivati a partecipare al meccanismo.

---

<img src="imgs/4_8.png" width="400">

<img src="imgs/4_9.png" width="400">

## Aspetti algoritmici del Mechanism Design
Finora abbiamo studiato come progettare meccanismi truthful. 

L'**Algorithmic Mechanism Design** si occupa anche della loro efficienza computazionale, chiedendosi in particolare:
- qual è la complessità dell'algoritmo $g(r)$ che calcola l'outcome?
- qual è la complessità del calcolo degli $N$ pagamenti?
- che succede se il problema di ottimizzazione sottostante è NP-hard?

La difficoltà aggiuntiva rispetto a un classico problema di ottimizzazione è in particolare che non basta calcolare la soluzione ottima, ma serve anche calcolare i pagamenti...

Per diversi problemi su grafi sono stati trovati tuttavia meccanismi aventi la stessa complessità asintotica di algoritmi centralizzati:

<img src="imgs/4_10.png" width="400">