Ci occupiamo ora di studiare come sia possibile sintetizzare informazioni in possesso dei singoli individui di una rete, al fine di ottenere un'unica informazione cumulativa.

Si vogliono aggregare le informazioni individuali per:
- prendere una decisione collettiva, scegliendo la migliore tra una serie di alternative;
- stilare una graduatoria (**ranking**) delle alternative possibili

Con Herding abbiamo visto come una cascata informativa possa indurre gli individui a prendere decisioni sbagliate, nonostante ognuno si comporti razionalmente --> non è sempre buona idea imitare il comportamento della massa.

Tuttavia nel 2004 James Surowiecki, nel libro *The Wisdom of Crowds*, sostiene che il comportamento aggregato di un numero elevato di persone (dove *ciascuna ha informazioni molto limitate*) può **produrre risultati molto accurati**.  
L'assunzione fondamentale alla base di questa affermazione è che gli individui operino le proprie scelte **indipendentemente gli uni dagli altri** --> non conoscono le scelte effettuate dagli altri.

Quindi sia in Herding che in questo modello ogni individuo riceve un segnale privato, però:
- in Herding le decisioni sono prese sequenzialmente, mentre in Wisdom of Crowds vengono prese simultaneamente/segretamente
- in Herding gli individui osservano le decisioni precedenti, mentre in WoC non osservano le decisioni degli altri
- in Herding può instaurarsi una cascata informativa sbagliata, mentre in WoC l'aggregazione delle informazioni può portare alla decisione corretta

Definiamo quindi questo nuovo modello di *decision making* con le seguenti ipotesi.

**1. Ogni individuo deve prendere la decisione tra due alternative, $X$ e $Y$, dove una delle quali è oggettivamente corretta mentre l'altra sbagliata**

Si indica con $X \gt Y$ il fatto che $X$ sia l'alternativa corretta.  
Le due alternative sono equiprobabili a priori:
$$\Pr(X \gt Y) = \Pr(Y \gt X) = \frac{1}{2}$$

**2. Ogni individuo riceve un segnale privato, $x$ oppure $y$, e l'alternativa di ricevere un segnale a favore dell'alternativa corretta è maggiore di $\frac{1}{2}$:**
$$\Pr(x \mid X \gt Y) = \Pr(y \mid Y \gt X) = q > \frac{1}{2}$$
quindi:
$$\Pr(x \mid Y \gt X) = \Pr(y \mid X \gt Y) = 1 - q < \frac{1}{2}$$

Il segnale privato è quindi informativo, ma non necessariamente corretto.

Le ulteriori ipotesi del modello sono:
- ogni individuo sceglie in accordo con il proprio segnale privato
- ciascun individuo esprime segretamente la propria scelta tra $X$ e $Y$ (es. inserendo una scheda in un'urna) 
- si prende una decisione collettiva sulla base delle scelte individuali.

Questo modello rappresenta quanto avviene ad es. nelle votazioni a scrutinio segreto.

### Teorema della giuria di Condorcet
Supponiamo che l'alternativa corretta sia $X$ (i.e. $X \gt Y$) e che il numero di individui coinvolti nella decisione sia $k$.  
Sia $r_i$ la scelta effettuata dall'individuo $i$.  
Allora la frazione di individui che sceglie l'alternativa corretta $X$ è $\frac{|\{i: 1 \le i \le k, r_i = X\}|}{k}$.

Il **Teorema della giuria di Condorcet** afferma che, nel modello di decision making appena definito, se $X \gt Y$, allora: 
$$\lim_{k \to \infty} \left(\frac{|\{i: 1 \le i \le k, r_i = X\}|}{k}\right) = q \quad q.c.$$
ossia 
$$\Pr\left(\lim_{k \to \infty} \left(\frac{|\{i: 1 \le i \le k, r_i = X\}|}{k} = q\right)\right) = 1$$
ossia al crescere del numero di individui, la frazione di coloro che scelgono l'alternativa corretta converge quasi certamente a $q$.

Questo risultato è una conseguenza della legge forte dei grandi numeri, assumendo che i segnali privati siano $i.i.d.$.  
Definendo le v.a.
$$Z_i = \begin{cases} 1 & \text{se } r_i = X \\ 0 & \text{se } r_i = Y \end{cases}$$
poiché ogni individuo vota in accordo con il proprio segnale privato --> $Z_i \sim \text{Bernoulli}(q)$ --> $\mathbb{E}[Z_i] = q$ e quindi, per la legge forte dei grandi numeri:
$$ \frac{1}{k} \sum_{i=1}^{k} Z_i \xrightarrow[k \to \infty]{q.c.} q$$
dove la quantità a sx non è altro che la frazione di individui che sceglie $X$.

**Conseguenze del Teorema**: poiché per Hp $q \gt \frac{1}{2}$, se la decisione collettiva viene presa in accordo con la **maggioranza** degli individui --> **la probabilità di prendere la decisione corretta tende a 1 al crescere del numero di votanti**.

Questo teorema mostra come l'aggregazione di molte informazioni individuali, ciascuna caratterizzata da un certo grado di incertezza, possa pordurre informazione collettiva estremamente affidabile --> chiara manifestazione della **saggezza della folla** di Surowiecki.

---

Una delle ipotesi fondamentali del teorema di Condorcet è che ciascun individuo voti in accordo con il proprio segnale privato: questo comportamento è detto **voto sincero**. 

Esistono però situazioni in cui un individuo può ritenere corretto votare in disaccordo con il proprio segnale privato --> **voto non sincero**.  
Avevamo osservato un fenomeno simile con Herding, dove però gli individui potevano osservare le scelte fatte dagli altri.

Vediamo un esempio di voto non sincero però con il modello di WoC: consideriamo due urne:
- **UG** con 10 palline gialle
- **UV** con 9 palline verdi, e una gialla.

Un'urna è scelta casualmente --> $\Pr(UG) = \Pr(UV) = \frac{1}{2}$, e le regole del gioco sono le seguenti:
1. tre giocatori, ciascuno estrae segretamente una pallina dall'urna scelta e la reinserice
2. i tre giocatori dichiarano simultaneamente quale ritengono essere l'urna selezionata, e se la **maggioranza** indovina tutti vincono. Altrimenti nessuno vince 

(nota qui la differenza rispetto ad Herding: risposte simultanee invece che sequenziali, e decisione collettiva per cui o tutti vincono o tutti perdono).

Per il Teorema di Bayes, se il giocatore estrae una gialla:
$$\Pr(UG \mid g) = \frac{\Pr(g \mid UG) \Pr(UG)}{\Pr(g \mid UG) \Pr(UG) + \Pr(g \mid UV) \Pr(UV)} = \frac{1 \cdot 1/2}{1 \cdot 1/2 + 1/10 \cdot 1/2} = \frac{10}{11}$$

Se invece il giocatore estrae una verde, dato che le verdi sono presenti solo in UV, allora:
$$\Pr(UV \mid v) = 1$$

Se il giocatore dovesse indovinare individualmente --> gli converrebbe votare in accordo con il proprio segnale privato.  

Però qui la decisione è collettiva --> ci si rende conto in particolare che **il nostro voto è determinante solo se gli altri due giocatori votano in disaccordo con il nostro segnale privato** --> ma se votano in disaccordo, allora uno di loro ha votato **UV** -->  dato che **abbiamo assunto che entrambi abbiano votato sinceramente** assumiamo quindi che la pallina verde l'abbia effettivamente estratta --> l'urna è sicuramente **UV** --> ci conviene votare **UV**. 

Ossia **la strategia che ci conviene adottare è votare sempre UV, indipendentemente dal segnale privato ricevuto** --> se estraggo una pallina gialla, il mio voto è non sincero.

La strategia dipende dall'ipotesi fondamentale che gli altri due votino sinceramente: se invece gli altri adottasero lo stesso ragionamento, tutti voterebbero UV deterministicamente, indipendentemente dall'urna selezionata.


--- 

Una situazione analoga si presenta nel caso delle giurie, durante i processi.  
Assumendo che $\Pr(C) = \Pr(I) = \frac{1}{2}$ a priori (dove $C$ indica che l'imputato è colpevole e $I$ che è innocente), ciascun giurato riceve un segnale privato $c$ o $i$ tale che:
$$\Pr(c \mid C) = \Pr(i \mid I) = q > \frac{1}{2}$$

Affinché l'imputato venga condannato però, non è sufficiente che $\Pr(C \mid S) > \frac{1}{2}$ (dove $S$ indica l'insieme dei segnali privati ricevuti dai giurati), ma è necessario che 
$$\Pr(C \mid S) \gg \frac{1}{2}$$
ossia che nel senso del modello **la colpevolezza sia stabilita oltre ogni ragionevole dubbio**.

A questo scopo si introduce la regola dell'**unanimità** --> l'imputato è condannato solo se tutti i giurati votano per la colpevolezza.

Il voto del singolo giurato è quindi determinante **solo se tutti gli altri votano per la colpevolezza**.  
Poniamoci quindi nel caso estremo in cui io ho segnale $i$ a favore dell'innocenza, e gli altri $k-1$ giurati hanno ricevuto segnale $c$ --> vogliamo calcolare $\Pr(C \mid ic^{k-1})$.

Applicando Bayes:
$$\Pr(C \mid ic^{k-1}) = \frac{\Pr(ic^{k-1} \mid C) \Pr(C)}{\Pr(ic^{k-1} \mid C) \Pr(C) + \Pr(ic^{k-1} \mid I) \Pr(I)}$$
assumendo che i segnali privati siano $i.i.d.$:
$$\Pr(ic^{k-1} \mid C) = (1-q)q^{k-1} \quad \text{e} \quad \Pr(ic^{k-1} \mid I) = q(1-q)^{k-1}$$
Sostituendo:
$$\Pr(C \mid ic^{k-1}) = \frac{(1-q)q^{k-1} \cdot \frac{1}{2}}{(1-q)q^{k-1} \cdot \frac{1}{2} + q(1-q)^{k-1} \cdot \frac{1}{2}} = \frac{q^{k-2}}{q^{k-2} + (1-q)^{k-2}}$$

Dividendo numeratore e denominatore per $q^{k-2}$ otteniamo:
$$\Pr(C \mid ic^{k-1}) = \frac{1}{1 + \left(\frac{1-q}{q}\right)^{k-2}}$$
ma poiché $q > \frac{1}{2}$, allora $\frac{1-q}{q} < 1$ e quindi al crescere di $k$ tende a 0, e quindi:
$$\lim_{k \to \infty} \Pr(C \mid ic^{k-1}) = 1$$

Ossia al crescere del numero di giurati, se solo uno di essi ha segnale di innocenza, la probabilità condizionata che l'imputato sia colpevole tende comunque ad 1 --> **nell'unico caso in cui il mio voto è determinante**, comunque se la giuria è sufficientemente numerosa e **assumendo che tutti votino sinceramente** ha più senso votare per la colpevolezza, anche se il mio segnale privato è a favore dell'innocenza --> di nuovo voto non sincero e voto sempre per la colpevolezza.

## Sistemi di voto
Finora abbiamo considerato solo due metodi per ottenere una decisione collettiva a partire da un insieme di decisioni individuali: maggioranza e unanimità.

In entrambi i casi le alternative tra cui scegliere erano solo due, ma in generale possono essere **molteplici** e spesso non vogliamo decretare un singolo vincitore, ma **stilare un ranking completo delle alternative**.

Definiamo quindi un **sistema di voto** come una regola che permette di derivare una decisione collettiva a partire da un insieme di decisioni individuali.

### Voto individuale
Per formalizzare il concetto di sistema di voto, dobbiamo prima formalizzare quello di **voto individuale**.  
Siano:
- $A = \{a_1, a_2, \dots, a_n\}$ l'insieme delle alternative tra cui scegliere (identificabile con $[n] = \{1, 2, \dots, n\}$)
- $V = \{v_1, v_2, \dots, v_k\}$ l'insieme dei votanti (identificabile con $[k] = \{1, 2, \dots, k\}$)

Ciascun votante $v_h \in V$ può esprimere il voto in due forme possibili: **ranking** o **relazione binaria**.

Con **ranking** il voto di $v_h$ può essere espresso come:
$$r_h = \left<a_{h_1}, a_{h_2}, \dots, a_{h_n}\right>$$
dove al primo posto alternativa preferita, al secondo la seconda preferita, e così via fino all'ultima alternativa, quella meno gradita.

Sia $\Pi(A)$ l'insieme delle permutazioni degli elementi di $A$ --> abbiamo che $r_h \in \Pi(A)$, ossia **un ranking è una permutazione dell'insieme delle alternative**.

Nel modello considerato non sono ammessi ex aequo, quindi ciascun votante esprime un ranking completo delle alternative.

Con il voto espresso come **relazione binaria** invece il voto di $h$ può essere espresso mediante la relazione $\gt_h$.

La scrittura $a \gt_h a'$ significa che il votante $a$ preferisce l'alternativa $a$ all'alternativa $a'$.  
La relazione di preferenza deve essere completa e transitiva, sempre priva di ex aequo:
- **completezza** == per ogni coppia di alternative distinte $a, a' \in A$ vale:
    $$a \gt_h a' \quad \text{oppure} \quad a' \gt_h a$$
    per cui il votante deve essere in grado di esprimere ua preferenza tra ogni coppia di alternative
- **transitività** == per ogni terna di alternative $a, a', a'' \in A$:
    $$a \gt_h a' \quad \text{e} \quad a' \gt_h a'' \implies a \gt_h a''$$

> **Teorema**
> 
> Le due rappresentazioni di voto **ranking** e **relazione binaria** sono **equivalenti**.
>
> **Ranking --> RB**  
>
> Questo passaggio è immediato, consideriamo il ranking:
> $$r_h = \left<a_{h_1}, a_{h_2}, \dots, a_{h_n}\right>$$
> Per ogni $i,j \in [n]$ tali che $i \lt j$, definiamo $a_{h_i} \gt_h a_{h_j}$, ossia l'alternativa che compare prima nel ranking è preferita a quella che compare dopo --> abbiamo ottenuto una relazione completa e transitiva.
>
> **RB --> Ranking**
>
> Qui l'idea è dimostrare che se $\gt_h$ è completa e transitiva --> esiste un'alternativa preferita a tutte le altre. Una volta individuata l'alternativa:
> 1. La collochiamo al primo posto del ranking
> 2. La rimuoviamo dall'insieme delle alternative
> 3. Osserviamo che la relazione resta completa e transitiva anche sull'insieme rimanente --> ripetiamo il procedimento iterativamente.
>
> Il punto cruciale è quindi dimostrare che esiste un'alternativa preferita a tutte le altre, e per farlo introduciamo un lemma:
>
> **Lemma**
> 
> Se $\gt_h$ è una relazione binaria completa e transitiva sull'insieme $A = \{a_1, a_2, \dots, a_n\}$, allora esiste un'alternativa $l \in [n]$ tale che, per ogni $j \in [n] \setminus \{l\}$ vale che:
> $$|\{i \in [n]: a_l \gt_h a_i\}| \gt |\{i \in [n]: a_j \gt_h a_i\}|$$
>
> ossia esiste un'unica alternativa che batte un numero di alternative strettamente maggiore rispetto a tutte le altre alternative.  
> 
> (attenzione al fatto che non stiamo ancora dimostrando che questa alternativa batta tutte le altre, ma solo che è quella che ne batte il maggior numero)
>
> **Dimostrazione**
>
> Per ogni $j \in [n]$ definiamo:
> $$p_j = |\{i \in [n]: a_j \gt_h a_i\}|$$
> i.e. $p_j$ è il numero di alternative battute da $a_j$ secondo le preferenze di $v_h$.
>
> Poiché $p_1, \dots, p_n$ sono un insieme finito di numeri --> esiste necessariamente un massimo, ossia esiste $l \in [n]$ tale che:
> $$p_l \ge p_j \quad \forall j \ne l$$
> Ora basta dimostrare che la disuguaglianza è stretta, ossia che il massimo è unico.  
> 
> Supponiamo quindi per assurdo esista $m \in [n] \setminus \{l\}$ tale che $p_m = p_l$ tale che $p_m = p_l$.  
> Ma poiché la relazione $\gt_h$ è completa, allora due casi:
> 
> **Caso 1:** $a_m \gt_h a_l$ --> allora per transitività:
> $$a_m \gt_h a_l \quad \land \quad a_l \gt_h a_i \implies a_m \gt_h a_i$$
> ossia $a_m$ batte tutte le alternative battute da $a_l$, oltre che $a_l$ stesso
>
> Ossia formalmente:
> $$\{i: a_l \gt_h a_i\} \cup \{l\} \subseteq \{i: a_m \gt_h a_i\}$$ 
> dove l'unione a sx è disgiunta (un'alternativa non può battere se stessa) --> quindi passando alle cardinalità:
> $$p_l + 1 \le p_m \quad \implies \quad p_l < p_m$$
> contraddicendo l'ipotesi per cui $p_l = p_m$.
>
> **Caso 2:** $a_l \gt_h a_m$ --> si ragiona esattamente allo stesso modo, ma scambiando i ruoli di $l$ e $m$ --> si ottiene che $p_m < p_l$, contraddicendo ancora l'ipotesi per cui $p_l = p_m$.
>
> $\blacksquare$
>
> Possiamo quindi usare il Lemma appena dimostrato per dimostrare il seguente teorema.
>
> **Teorema**
>
> Se $\gt_h$ è una relazione binaria completa e transitiva sull'insieme $A = \{a_1, a_2, \dots, a_n\}$, allora esiste $l \in [n]$ tale che:
> $$\forall j \in [n] \setminus \{l\}, \quad a_l \gt_h a_j$$
> ossia esiste un'alternativa che è preferita a tutte le altre.
>
> **Dimostrazione**
>
> Sappiamo per il Lemma appena dimostrato che esiste un'alternativa $a_l$ tale che $p_l \gt p_j \quad \forall j \ne l$.
>
> Supponiamo per assurdo che $a_l$ non sia preferita a tutte le altre alternative.  
> Per completezza della relazione binaria, deve allora esiste un'alternativa $a_m$ con $m \ne l$ tale che $a_m \gt_h a_l$.
>
> Quindi per la transitività:
> $$a_l \gt_h a_i  \implies  a_m \gt_h a_i$$
> per cui, esattamente come visto nella dimostrazione precedente:
> $$\{i: a_l \gt_h a_i\} \cup \{l\} \subseteq \{i: a_m \gt_h a_i\}$$
> da cui passando alle cardinalità:
> $$p_m \ge p_l + 1 \gt p_l$$
> che è assurdo in quanto per il Lemma $p_l \gt p_m$ in quanto unico massimo.
>
> Quindi non esiste alcuna alternativa preferita ad $a_l$ e, per completezza della relazione:
> $$\forall j \ne l, \quad a_l \gt_h a_j$$
>
> $\blacksquare$
>
> Il teorema appena dimostrato ci permette finalmente di costruire il ranking associato alla relazione $\gt_h$: ad ogni iterazione applichiamo nuovamente il teorema per individuare l'alternativa preferita a tutte le altre, la collochiamo al primo posto del ranking, la rimuoviamo dall'insieme delle alternative e ripetiamo il procedimento fino a quando non rimane più alcuna alternativa.

Abbiamo così dimostrato l'equivalenza tra le due forme di voto individuale:
$$Ranking \iff RB$$
Questa equivalenza sarà importante in seguito, in quanto potremo scegliere di rappresentare i voti individuali nel modo più conveniente in base al sistema di voto.

### Formalizzazione dei sistemi di voto
Un sistema di voto come detto è una regola che permette di associare un voto collettivo a un insieme di voti individuali.
 
Poiché i nomi delle alternative e dei votanti sono irrilevanti, identifichiamo:
$$A = [n] \quad \text{e} \quad V = [k]$$

Un voto aggregato per $n$ alternative e $k$ votanti è una funzione:
$$f_{n,k}: \Pi([n])^k \to \Pi([n])$$
tale che:
$$f_{n,k}(r_1, r_2, \dots, r_k) = r$$
dove:
$$r_1, r_2, \dots, r_k, r \in \Pi([n])$$

Sarebbe a dire che la funzione riceve $k$ ranking individuali e restituisce un singolo ranking collettivo:

<img src="imgs/8_1.png" width="400">

Un **sistema di voto** è formalizzato tramite un **predicato** $\sigma$, che specifica le regole che devono essere rispettate dal voto aggregato.  
Si scrive:
$$\sigma(r_1, r_2, \dots, r_k, r) = True$$
se il ranking collettivo $r$ specifica el regole del sistema di voto applicato ai ranking individuali $r_1, r_2, \dots, r_k$.

Quindi è importante distinguere i due concetti:
- $f_{n,k}$ è una funzione che associa ai $k$ ranking individuali un ranking collettivo
- $\sigma$ è un predicato che specifica le regole che il ranking collettivo deve rispettare

Si considerano ora alcuni possibili sistemi di voto, e vediamo quali problemi presentano.

### Sistema di voto a maggioranza 
Supponiamo che i voti individuali dei $k$ votanti siano espressi tramite relazioni binarie $\gt_1, \gt_2, \dots, \gt_k$.

Indichiamo con $\succ$ la relazione binaria che rappresenta il ranking collettivo:
$$\succ = f_{n,k}(\gt_1, \gt_2, \dots, \gt_k)$$

Il sistema di voto a maggioranza è quindi descritto dal predicato $\sigma_{M}$:
$$\begin{aligned} \sigma_{M}(\gt_1, \gt_2, \dots, \gt_k, \succ) = \forall i, j \in [n] \quad \\ [i \succ j \iff |\{h \in [k]: i \gt_h j\}| \gt |\{h \in [k]: j \gt_h i\}|] \end{aligned}$$
ossia **nella votazione finale l'alternativa $i$ è preferita a $j$ se e solo se $i$ è preferita a $j$ dalla maggioranza dei votanti**.

Questo sistema di voto è particolarmente semplice e intuitivo quando le alternative tra cui scegliere sono solo due.  
Tuttavia, **quando le alternative sono più di due può manifestarsi un problema**.

Tre amici in vacanza: Mario, Paolo e Roberto devono scegliere quale prodotto acquistare per colazione tra tre alternative: 
- $C$ cioccolata
- $M$ marmellata
- $H$ miele

Le loro preferenze sono le seguenti:

<img src="imgs/8_2.png" width="400">

Formalmente:
$$\begin{aligned} C \gt_M M \gt_M H, \\
M \gt_P H \gt_P C, \\
H \gt_R C \gt_R M \end{aligned}$$
Ciascuno dei tre votanti esprime una relazione binaria completa e transitiva.  

Proviamo a ottenere una relazione binaria collettiva $\succ$ applicando la regola della maggioranza:
- poiché Mario e Rob preferiscono la cioccolata alla marmellata --> $C \succ M$
- poiché Mario e Paolo preferiscono la marmellata al miele --> $M \succ H$
- poiché Paolo e Roberto preferiscono il miele alla cioccolata --> $H \succ C$

Quindi complessivamente
$$C \succ M \succ H \succ C$$
ossia abbiamo ottenuto un **ciclo di preferenze**: se la relazione fosse transitiva dovremmo avere che da $C \succ M$ e $M \succ H$ segue che $C \succ H$, ma invece abbiamo che $H \succ C$...

Questa situazione è nota come **paradosso di Condorcet**: *anche se ciascun votante esprime una preferenza tramite relazione binaria completa e transitiva, la relazione binaria collettiva con sistema di voto a maggioranza non è necessariamente transitiva*.

Sarebbe a dire, formalmente:
$$\gt_1, \gt_2, \dots, \gt_k \text{ complete e transitive} \quad \nRightarrow \quad \succ \text{  transitiva}$$

Ciò significa che **non è sempre possibile associare alla relazione binaria collettiva un ranking completo delle alternative** (nell'esempio, non possiamo stabilire quale delle tre alternative debba essere collocata al primo posto, rispettando i confronti a maggioranza!).

### Sistema di voto a torneo
Il sistema di voto a maggioranza può essere usato come base per costruire un sistema di voto che evita il paradosso di Condorcet: il **torneo**.

Si tratta del sistema usato ad esempio nelle competizioni sportive a eliminazione diretta.

Sipponiamo che i votanti esprimano preferenze secondo relazioni binarie, però a differenza del sistema a maggioranza **non confrontiamo tutte le coppie di alternative in contemporanea, ma costruiamo il risultato finale tramite successione di scontri diretti**.

In ciascuno scontro tra due alternative $a, a'$, $a$ è vincitrice se:
$$|\{h \in [k]: a \gt_h a'\}| \gt |\{h \in [k]: a' \gt_h a\}|$$
assumendo che non si verifichino parità, ogni scontro diretto produce un solo vincitore.

<img src="imgs/8_3.png" width="400">

In questo modo non può manifestarsi un ciclo, perché a ogni passo il confronto è solo tra due alternative.

---

In un torneo non hanno luogo tutti gli scontri possibili, ma solo quelli stabiliti secondo una certa **agenda**.  

Il torneo permette di individuare il vincitore e il finalista sconfitto, che sarà considerato secondo --> per completare la graduatoria, possono essere necessari ulteriori tornei (infatti un'alternativa eliminata al primo turno non è necessariamente peggiore di tutte quelle che hanno raggiunto i turni successivi... potrebbe essere stata eliminata direttamente dall'alternativa vincitrice).

Il problema fondamentale del sistema a torneo è che **l'agenda può avere ruolo determinante nel determinare il vincitore**.

Torniamo all'esempio di prima, ricordando che i confronti di maggioranza sono:
$$C \succ M, \quad M \succ H, \quad H \succ C$$

Allora Mario, che preferisce la cioccolata, propone che il primo scontro avvenga tra marmellata e miele. Ma poiché $M \succ H$, il vincitore è la marmellata, e nel successivo scontro tra marmellata e cioccolata vince $C$ perché $C \succ M$.

Paolo, che preferisce la marmellata, propone invece che si scontrino prima miele e cioccolato --> $H$ vince ma poi perde contro $M$.

Allo stesso modo Roberto può proporre un'agenda che porta alla vittoria il miele facendo scontrare prima cioccolata e marmellata.

Quindi questo sistema di voto è sensibile allo **strategic agenda setting** --> se è vero che il paradosso di Condorcet non si manifesta più direttamente come ciclo nella graduatoria finale, si traduce comunque in dipendenza del risultato dall'agenda.

### Sistemi di voto posizionali