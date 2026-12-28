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