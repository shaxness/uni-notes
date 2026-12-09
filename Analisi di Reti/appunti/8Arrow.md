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

# Sistemi di voto
Finora abbiamo considerato solo due metodi per ottenere una decisione collettiva a partire da un insieme di decisioni individuali: maggioranza e unanimità.

In entrambi i casi le alternative tra cui scegliere erano solo due, ma in generale possono essere **molteplici** e spesso non vogliamo decretare un singolo vincitore, ma **stilare un ranking completo delle alternative**.

Definiamo quindi un **sistema di voto** come una regola che permette di derivare una decisione collettiva a partire da un insieme di decisioni individuali.

## Voto individuale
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

## Formalizzazione dei sistemi di voto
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
Supponiamo ora che i voti individuali siano espressi tramite ranking. Allora il voto del votante $h$ sarà:
$$r_h = \left<a_{h_1}, a_{h_2}, \dots, a_{h_n}\right>$$
A ciascun ranking $r_h$ possiamo associare una funzione peso
$$w_h: A \to \mathbb{R}$$
che assegna un valore numerico a ciascuna alternativa, in funzione della posizione occupata nel ranking (es. $w_h(a_{h_i}) = 100 - 10i$). 

Tipicamente la funzione peso è decrescente rispetto alla posizione occupata nel ranking: $w_h(a_{h_i}) \gt w_h(a_{h_{i+1}})$ --> un'alternativa che compare prima nel ranking riceve un peso maggiore.

In un sistema di voto posizionale, dopo aver associato a ciascun votante $h \in [k]$ una funzione peso $w_h$, si procede come segue. 

Si calcola il **peso totale** di ciascuna alternativa $a \in [n]$:
$$w(a) = \sum_{h=1}^{k} w_h(a)$$
per poi ordinare le alternative in senso non crescente rispetto al peso totale, ottenendo così un ranking collettivo.

#### Borda Count
Il **Borda Count** è un particolare sistema di voto posizionale.  

Per ogni votante $h \in [k]$, al ranking $r_h = \left<a_{h_1}, a_{h_2}, \dots, a_{h_n}\right>$ associamo la funzione peso biunivoca:
$$\rho_h : A \to \{0,1, \dots, n-1\}$$
definita da $\rho_h(a_{h_i}) = n - i$

Quindi il primo classificato riceve $n-1$ punti, il secondo $n-2$ etc.. il penultimo $1$ punto e l'ultimo $0$.

Calcoliamo il punteggio totale per ogni alternativa $a \in [n]$:
$$\rho(a) = \sum_{h=1}^{k} \rho_h(a)$$
e come detto ordiniamo le alternative per punteggio non crescente.

#### Borda Count ed ex aequo
Anche nei sistemi di voto posizionali può manifestarsi una situazione problematica riconducibile al paradosso di Condorcet: stavolta sotto forma di **ex aequo**.

Consideriamo nuovamente i tre amici in vacanza: 
$$r_M = \left<C, M, H\right>, \quad r_P = \left<M, H, C\right>, \quad r_R = \left<H, C, M\right>$$
Poiché $n=3$, il Borda Count assegna 2 punti alla prima, 1 alla seconda e 0 alla terza --> tutte le alternative ottengono lo stesso punteggio ($3$).

Quindi non riusciamo ad individuare un ranking stretto e univoco senza introdurre un'ulteriore regola...  
Il problema dell'ex aequo può essere affrontato in diversi modi, ad es. dividendo premi, ricorrendo a ballottaggi o usando una regola di spareggio casuale.

#### Rilevanza delle alternative irrilevanti
Ci occupiamo ora di un altro problema caratteristico dei sistemi di voto posizionali.

Supponiamo che 5 critici cinematografici debbano assegnare un premio a uno dei film: Via col vento ($VV$) o il Padrino ($IP$).  
Tre critici preferiscono $VV$, mentre i rimanenti $IP$.

Allora abbiamo:
$$\begin{aligned} r_1 = r_2 = r_3 = \left<VV, IP\right> \\ r_4 = r_5 = \left<IP, VV\right> \end{aligned}$$
per cui, applicando il Borda Count, otteniamo che $VV$ vince con 3 punti totali contro 2 di $IP$.

Supponiamo ora che prima della votazione finale il comitato aggiunga come terza alternativa Pulp Fiction ($PF$). Tutti i critici ritengono che $PF$ sia inadatto alla competizione --> se tutti votassero onestamente:
$$\begin{aligned} r_1 = r_2 = r_3 = \left<VV, IP, PF\right> \\ r_4 = r_5 = \left<IP, VV, PF\right> \end{aligned}$$
per cui $\rho(VV) = 3 \cdot 2 + 2 \cdot 1 = 8$, $\rho(IP) = 3 \cdot 1 + 2 \cdot 2 = 7$, $\rho(PF) = 0$ --> vincerebbe ancora $VV$.

Tuttavia i critici che preferiscono $IP$ potrebbero sfruttare la presenza della nuova alternativa a proprio vantaggio, decidendo di votare in modo non sincero $\left<IP, PF, VV\right>$ invece che $\left<IP, VV, PF\right>$.

In questo modo i nuovi ranking fanno sì che i punti assegnati a $PF$ siano "sottratti" a $VV$ --> $\rho(VV) = 3 \cdot 2 + 2 \cdot 0 = 6$, $\rho(IP) = 3 \cdot 1 + 2 \cdot 2 = 7$, $\rho(PF) = 3 \cdot 0 + 2 \cdot 1 = 2$ --> vincerebbe $IP$.

La cosa importante da osservare è che **la posizione relativa delle due alternative $VV$ e $IP$ nei ranking individuali non è cambiata**, ma *è cambiata solo la posizione di una terza alternativa, che comunque non aveva possibilità di vincere in entrambe le votazioni*.

<img src="imgs/8_4.png" width="400">
 
La presenza di un'alternativa irrilevante ha permesso quindi di modificare la posizione relativa delle due alternative principali nella graduatoria finale.

Questa è chiaramente caratteristica indesiderabile dei sistemi di voto posizionali, e sarà proprio questo esempio a motivare il secondo principio alla base del Teorema di Arrow.

### Sistemi di voto affidabili
Fino a questo momento abbiamo incontrato tre sistemi di voto, ciascuno con i propri problemi:

<img src="imgs/8_5.png" width="600">

Ci si chiede quindi se sia possibile progettare un sistema di voto affidabile, tale per cui cioè siano soddisfatti almeno due principi fondamentali:
- rappresentare le scelte dei votanti nel caso in cui esse siano tutte concordi (**principio di unanimità (U)**)
- non consentire l'uso di alternative irrilevanti per orientare la graduatoria finale (**principio di indipendenza dalle alternative irrilevanti (IAI)**)

Ci si potrebbe chiedere il perché non sia stato introdotto un ulteriore requisito che impedisca il verificarsi del paradosso di Condorcet... la risposta è che d'ora in poi si considereranno solo sistemi di voto nei quali il voto collettivo è espresso tramite ranking.  

Abbiamo dimostrato come un ranking corrisponda sempre a una relazione binaria completa e transitiva --> imponendo che il sistema di voto produca sempre un ranking, stiamo già imponendo che la relazione di preferenza collettiva sia transitiva --> **il paradosso di Condorcet viene eliminato alla radice**.

---

Introduciamo ora formalmente i due principi che vorremmo fossero rispettati da un sistema di voto affidabile. 

Sia $\sigma$ un sistema di voto, $[n]$ l'insieme delle alternative e $[k]$ l'insieme dei votanti.  
Per ogni $h \in [k]$ il votante $h$ esprime un ranking $r_h = \left<a_{h_1}, a_{h_2}, \dots, a_{h_n}\right>$

Sia $r$ il voto collettivo corrispondente ai voti individuali $r_1, r_2, \dots, r_k$ secondo il sistema di voto $\sigma$:
$$\sigma(r_1, r_2, \dots, r_k, r) = True$$
Si introducono inoltre:
- $\rho_h$: funzione peso relativa al Borda Count associata al ranking individuale $r_h$
- $\rho$: funzione peso relativa al Borda Count associata al ranking collettivo $r$

Attenzione qui, non stiamo assumendo che il sistema di voto $\sigma$ sia Borda Count, ma lo stiamo semplicemente usando come strumento per esprimere matematicamente le preferenze. Infatti, poiché la funzione peso è strettamente decrescente rispetto alla posizione del ranking, possiamo scrivere:
$$\begin{aligned} \rho_h(i) \gt \rho_h(j) &\iff i \gt_h j \\ \rho(i) \gt \rho(j) &\iff i \succ j \end{aligned}$$

#### Principio di Unanimità (U)
Il sistema di voto $\sigma$ soddisfa il principio di **unanimità** se:
$$\forall i, j \in [n], \quad \left[ (\forall h \in [k], \rho_h(i) \gt \rho_h(j)) \implies \rho(i) \gt \rho(j) \right]$$
ossia ogni volta che tutti i votanti preferiscono un'alternativa $i$ a una $j$, allora $i$ deve essere preferita da $j$ anche nella graduatoria finale.

#### Principio di indipendenza dalle alternative irrilevanti (IAI)
Il principio afferma che la posizione relativa di due alternative nella graduatoria finale dovrebbe dipendere esclusivamente dalla loro posizione relativa nelle graduatorie individuali, e non dalla posizione occupata da eventuali terze alternative.

Per formalizzare questo principio consideriamo due votazioni distinte:
$$(r_1, r_2, \dots, r_k) \quad \text{e} \quad (r'_1, r'_2, \dots, r'_k)$$
e indichiamo con $r$ e $r'$ i ranking collettivi corrispondenti applicando lo stesso sistema di voto $\sigma$.

Allora diremo che il sistema di voto $\sigma$ soddisfa il principio di indipendenza dalle alternative irrilevanti se, per ogni coppia di alternative $i,j \in [n]$ e per ogni coppia di votazioni:
$$(r_1, r_2, \dots, r_k), (r'_1, r'_2, \dots, r'_k) \in \Pi([n])^k$$
vale la seguente implicazione:
$$
\boxed{
\begin{aligned}
&\Big[
\forall h \in [k]\\
&\quad
(\rho_h(i) > \rho_h(j)
\iff \rho'_h(i) > \rho'_h(j))
\Big]\\[4pt]
&\qquad\implies\\[4pt]
&\Big[
\rho(i) > \rho(j)
\iff \rho'(i) > \rho'(j)
\Big].
\end{aligned}
}
$$
La **condizione a sx** dell'implicazione significa che ogni votante mantiene mantiene la stessa preferenza relativa tra $i$ e $j$ in entrambe le votazioni (non stiamo chiedendo che tutti i votanti siano esattamente concordi, ma solo che **ciascun votante mantenga invariata la propria preferenza relativa** tra $i$ e $j$ nelle due votazioni).

La **condizione conseguente** ci dice che, se la condizione precedente è sodisfatta --> anche tra i due ranking collettivi deve essere mantenuta la stessa preferenza relativa tra $i$ e $j$.

In pratica cioè, se per tutti i votanti la posizione relativa di due alternative $i$ e $j$ non cambia per una certa coppia di votazioni, allora anche nella graduatoria finale la posizione relativa di $i$ e $j$ non deve cambiare tra le due rispettive votazioni collettive.

Importante quindi sottolineare che non è necessario che tutti i votanti abbiano la stessa preferenza tra $i$ e $j$!  
Si noti infatti la differenza tra dire:
$$\forall h \in [k], \quad \rho_h(i) > \rho_h(j)$$
che significa che **tutti i votanti preferiscono $i$ a $j$** e dire:
$$\forall h \in [k], \quad \rho_h(i) > \rho_h(j) \iff \rho'_h(i) > \rho'_h(j)$$
ossia che **tutti i votanti mantengono la propria preferenza relativa tra $i$ e $j$ nelle due votazioni**.

Chiariamo questa cosa con il seguente esempio:

<img src="imgs/8_6.png" width="400">

Supponiamo che il nostro sistema di voto produca, nella prima votazione, un ranking collettivo tale che $\rho(i) > \rho(j)$.  
Poiché nessun votante ha cambiato la propria preferenza relativa tra $i$ e $j$, **IIA** impone che anche nella seconda votazione si abbia $\rho'(i) > \rho'(j)$ --> il secondo votante rimane insoddisfatto in entrambe le votazioni, ma il principio di IIA è soddisfatto!

---

Possiamo ora comprendere perché il Borda Count non soddisfa il principio di IIA: riprendendo l'esempio dei critici, nella prima versione sincera $\rho_h(VV) > \rho_h(IP)$ per i primi tre critici, mentre $\rho_h(IP) > \rho_h(VV)$ per gli altri due.

Nella seconda votazione strategica, queste preferenze restano identiche per ciascun critico --> l'antecedente dell'implicazione che definisce IIA è verificato.  

Tuttavia nel primo ranking collettivo:
$$VV \succ IP$$
mentre nel secondo:
$$IP \succ' VV$$
per cui il conseguente dell'implicazione è falso --> controesempio della proprietà di IIA --> **il Borda Count non soddisfa IIA**.

# Teorema di Impossibilità di Arrow
Il teorema di Arrow individua l'unico tipo di sistema di voto che soddisfa i due principi di unanimità e indipendenza dalle alternative irrilevanti.

L'**enunciato** è il seguente.  
Se il sistema di voto $\sigma$ soddisfa i principi di **U** e **IIA**, allora per ogni numero di votanti $k \ge 1$ e per ogni numero di alternative $n \gt 2$, esiste un votante:
$$j = j_\sigma[n,k] \in [k]$$
tale che, per ogni $k$-upla di ranking su $n$ alternative:
$$\left<r_1, r_2, \dots, r_k\right> \in \Pi([n])^k$$
il voto collettivo derivato in accordo a $\sigma$ dalla $k$-upla è $r = r_j$.

Si può riscrivere sinteticamente l'enunciato usando la notazione della funzione di aggregazione:
$$\forall k \ge 1, \forall n \gt 2, \exists j \in [k]: \forall (r_1, r_2, \dots, r_k) \in \Pi([n])^k, \quad f_{n,k}(r_1, r_2, \dots, r_k) = r_j$$
ossia esiste un solo votante $j$ tale che, indipendentemente dai ranking espressi dagli altri votanti, il ranking collettivo coincide esattamente con il suo ranking individuale. 

Questo votante prende il nome di **dittatore**.

---

Attenzione all'ordine dei quantificatori, abbiamo
$$\exists j \in [k] \quad \forall (r_1, r_2, \dots, r_k) \in \Pi([n])^k$$
e non 
$$\forall (r_1, r_2, \dots, r_k) \in \Pi([n])^k \quad \exists j \in [k]$$
La differenza è sostanziale: il teorema non afferma semplicemente che, ad ogni votazione, il ranking collettivo coincide con quello di uno dei votanti, eventualmente diverso ad ogni votazione.

Afferma piuttosto che, fissato un sistema di voto $\sigma$, il numero di alternative $n$ e il numero di votanti $k$, esiste uno specifico votante $j$ il cui ranking coincide con quello collettivo **per tutte le possibili votazioni**

Il dittatore dipende quindi da $\sigma, n, k$, ma non dai ranking individuali espressi nella particolare votazione.

Si parla di **teorema di impossibilità** in quanto il teorema afferma che, quando ci sono almeno tre alternative, non si può costruire un sistema di voto che soddisfi simultaneamente le proprietà U, IIA e che non sia una dittatura --> la dittatura è l'unico sistema di voto che soddisfa i due principi fondamentali.

---

**Teorema di Arrow**: Se un sistema di voto $\sigma$ soddisfa i principi di **unanimità** (U) e **indipendenza dalle alternative irrilevanti** (IIA), allora per ogni numero di votanti $k \ge 1$ e per ogni numero di alternative $n \gt 2$, esiste un votante:
$$j = j_\sigma[n,k] \in [k]$$
tale che, per ogni votazione:
$$\left<r_1, r_2, \dots, r_k\right> \in \Pi([n])^k$$
il ranking collettivo derivato in accordo a $\sigma$ coincide con il ranking individuale del votante $j$:
$$r = r_j$$
Il votante $j$ prende il nome di **dittatore**.

Come detto, il dittatore è individuato relativamente a:
- un certo sistema di voto $\sigma$
- un certo numero di alternative $n \gt 2$
- un certo numero di votanti $k \ge 1$

Fissati questi tre parametri, il dittatore è sempre lo stesso, indipendentemente da come votano i singoli individui.

L'obiettivo è quindi dimostrare che:
$$\exists j \in [k] \quad \forall (r_1, r_2, \dots, r_k) \in \Pi([n])^k, \quad f_{n,k}(r_1, r_2, \dots, r_k) = r_j$$

## Definizioni preliminari
Prima di procedere con la dimostrazione, dobbiamo introdurre due nuovi concetti: profilo e alternativa polarizzante.

**Profilo** == dati un insieme di $[n]$ alternative e un insieme di $[k]$ votanti, definiamo un **profilo** come una $k$-upla di ranking su $[n]$:
$$P = \left<r_1, r_2, \dots, r_k\right> \in \Pi([n])^k$$
ogni ranking rappresenta quindi il voto individuale di uno dei $k$ votanti.

Il profilo è cioè una votazione completa, che raccoglie i ranking di tutti i votanti.

Ricordiamo inoltre che a ciascun ranking $r_h$ si associa la funzione peso biunivoca di Borda:
$$\rho_h : [n] \to \{0,1, \dots, n-1\}$$
che assegna peso $n-1$ all'alternativa prima classificata e 0 all'ultima.

<img src="imgs/8_7.png" width="400">

Ricordiamo che l'uso della funzione di Borda serve solo a rappresentare matematicamente le posizioni nei ranking --> non stiamo applicando il Borda Count come sistema di aggregazione.

**Alternativa polarizzante** == dati un insieme $[n]$ di alternative, un insieme $[k]$ di votanti e un profilo
$$P = \left<r_1, r_2, \dots, r_k\right>$$
allora un'alternativa $x \in [n]$ è detta **polarizzante per il profilo $P$** se:
$$\forall h \in [k], \quad \rho_h(x) = 0 \lor \rho_h(x) = n-1$$
ossia se ciascun votante la colloca o in prima o in ultima posizione nel proprio ranking.

<img src="imgs/8_8.png" width="400">

Si osserva che l'essere alternativa polarizzante è proprietà di uno specifico profilo --> la stessa alternativa potrebbe non essere polarizzante in un altro profilo.

## Dimostrazione del Teorema di Arrow
La dimostrazione si articola in tre passi:
1. **Studio delle alternative polarizzanti**: si dimostra che un'alternativa polarizzante deve classificarsi prima oppure ultima anche nel ranking collettivo
2. **Individuazione di un dittatore potenziale**: costruiamo una successione di $k+1$ profili e individuiamo un votante $j$ capace di modificare radicalmente la posizione collettiva di un'alternativa $x$ 
3. **Dimostrazione che $j$ è effettivamente il dittatore**: si dimostrerà che, per ogni profilo $Q$ e qualsiasi coppia di alternative, la preferenza collettiva coincide sempre con quella del votante $j$.

Per la dimostrazione si considerano quindi fissati $\sigma$, $n \gt 2$ e $k \ge 1$, assumendo che il sistema di voto soddisfi i principi di **U** e **IIA** e restituisca un ranking collettivo per qualsiasi profilo.

### Passo 1 - Studio delle alternative polarizzanti
Si vuole dimostrare che, se $x$ è alternativa polarizzante per un profilo
$$P = \left<r_1, r_2, \dots, r_k\right>$$
allora, indicando $\rho$ come la funzione peso associata al ranking collettivo corrispondente a $P$, vale che:
$$\rho(x) = 0 \lor \rho(x) = n-1$$
ossia se tutti i votanti classificano $x$ prima o ultima --> anche nel ranking collettivo, $x$ deve essere classificata prima o ultima.

**Dimostrazione**

Assumiamo per assurdo che $0 \lt \rho(x) \lt n-1$ (ossia $x$ occupa una posizione intermedia nel ranking collettivo). 

Ma allora devono esistere due alternative $y, z \in [n]$ tali che:
$$\rho(z) \lt \rho(x) \lt \rho(y)$$
(si osserva esplicitamente che stiamo considerando tre alternative distinte --> entra in gioco prepotentemente l'Hp che $n \gt 2$).

A partire dal profilo $P$, costruiamo un nuovo profilo:
$$P' = \left<r'_1, r'_2, \dots, r'_k\right>$$
con l'obiettivo di modificare i ranking individuali affinché tutti i votanti preferiscano $z$ a $y$, senza però modificare le preferenze relative tra $x$ e $y$ e tra $x$ e $z$.

**Caso 1**: il votante $i$ preferisce già $z$ ad $y$ --> $\rho_i(y) \lt \rho_i(z)$ --> lasciamo invariato il ranking individuale $r'_i = r_i$.

**Caso 2**: il votante $i$ preferisce $y$ ad $z$ --> $\rho_i(y) \gt \rho_i(z)$ --> costruiamo $r'_i$ spostando $z$ immediatamente a sx di $y$, ottenendo:
$$\rho'_i(z) = \rho'_i(y) + 1$$

In questo modo il nuovo profilo $P'$, per costruzione, soddisferà tre proprietà fondamentali:
1. Per ogni votante, l'ordine relativo tra $x$ e $z$ è rimasto invariato:
   $$\forall i \in [k], \quad [\rho_i(x) \gt \rho_i(z) \iff \rho'_i(x) \gt \rho'_i(z)]$$
2. lo stesso anche tra $x$ e $y$:
   $$\forall i \in [k], \quad [\rho_i(x) \gt \rho_i(y) \iff \rho'_i(x) \gt \rho'_i(y)]$$
3. tutti i votanti preferiscono $z$ a $y$:
   $$\forall i \in [k], \quad \rho'_i(z) \gt \rho'_i(y)$$

Possiamo ora applicare **l'Hp di validità di IIA**: poiché per ogni votante la posizione relativa tra $x$ e $z$ è rimasta invariata nel passaggio da $P$ a $P'$ --> per IIA deve restare invariata anche nei rispettivi ranking collettivi:
$$\rho(x) \gt \rho(z) \iff \rho'(x) \gt \rho'(z)$$
ma per l'ipotesi di assurdo sappiamo che
$$\rho(x) \gt \rho(z)$$
pertanto deve valere che
$$\rho'(x) \gt \rho'(z)$$

Applichiamo lo stesso ragionamento alla coppia $x,y$: per ogni votante la posizione relativa è rimasta invariata, quindi per IIA:
$$\rho(y) \gt \rho(x) \iff \rho'(y) \gt \rho'(x)$$
ma per l'ipotesi di assurdo sappiamo che
$$\rho(y) \gt \rho(x)$$
quindi
$$\rho'(y) \gt \rho'(x)$$

Mettendo insieme i risultati:
$$\rho'(z) \lt \rho'(x) \lt \rho'(y)$$
ossia per il principio di IIA il ranking collettivo di $P'$ deve continuare a rispettare l'ordine
$$y \succ' x \succ' z$$

Ma peer costruzioen del profilo $P'$ tutti i votanti preferiscono $z$ a $y$ --> **per il principio di unanimità U** deve valere che
$$\rho'(z) \gt \rho'(y)$$
Abbiamo ottenuto così l'assurdo:
$$\rho'(z) \lt \rho'(x) \lt \rho'(y) \lt \rho'(z)$$

---

Quindi l'ipotesi per cui $0 \lt \rho(x) \lt n-1$ deve essere falsa, si conclude che:
$$\rho(x) = 0 \lor \rho(x) = n-1$$
$\blacksquare$

### Passo 2 - Individuazione di un dittatore potenziale
Vogliamo individuare ora un votante $j$ che eserciti un particolare potere sulla posizione di un'alternativa $x$ nel ranking collettivo.

Per trovarlo, costruiamo una successione di $k+1$ profili:
$$P_0, P_1, \dots, P_k$$
in ciascuno dei quali l'alternativa $x \in [n]$ è polarizzante.

Indichiamo con
$$P_h = \left<r^h_1, r^h_2, \dots, r^h_k\right>$$
il profilo $h$ nella successione di profili.

Quindi:
- $r_i^h$ è il ranking individuale del votante $i$ nel profilo $P_h$
- $\rho^h_i$ è la funzione peso associata a quel ranking individuale
- $r^h$ è il ranking collettivo corrispondente al profilo $P_h$
- $\rho^h$ è la funzione peso associata al ranking collettivo $r^h$
  
Scegliamo ora arbitrariamente un'alternativa $x \in [n]$, allora la successione si costruisce come segue:
1. costruiamo il profilo
    $$P_0 = \left<r^0_1, r^0_2, \dots, r^0_k\right>$$ 
    affinché tutti i votanti collochino $x$ in ultima posizione:
    $$\forall i \in [k], \quad \rho^0_i(x) = 0$$
    mentre le altre alternative possono essere ordinate arbitrariamente.
2. costruiamo il profilo
    $$P_1 = \left<r^1_1, r^1_2, \dots, r^1_k\right>$$
    spostando $x$ dall'ultima alla prima posizione, ma esclusivamente nel ranking del primo votante:
    $$\rho^1_1(x) = n-1, \quad \forall i \in [k] \setminus \{1\}, \quad \rho^1_i(x) = 0$$
    $$\cdots$$

In generale, il profilo 
$$P_h = \left<r^h_1, r^h_2, \dots, r^h_k\right>$$
è costruito in modo tale che:
$$\rho^h_i(x) = n-1 \quad \text{per } i \in [h], \quad \rho^h_i(x) = 0 \quad \text{per } i \in [k] \setminus [h]$$
ossia l'alternativa è prima per i primi $h$ votanti, ultima per i restanti $k-h$.

<img src="imgs/8_9.png" width="400">

Si osserva quindi che $x$ è polarizzante per ciascuno dei profili della successione, e che l'unica differenza tra due profili consecutivi $P_{h-1}$ e $P_h$ è che:
$$\rho^{h-1}_h(x) = 0 \quad \text{mentre} \quad \rho^h_h(x) = n-1$$
(infatti le posizioni delle altre alternative restano invariate tra i due profili).

---

Per il risultato del passo 1, poiché $x$ è polarizzante in ciascun profilo, deve valere:
$$\forall h \in \{0,1,\dots,k\}, \quad \rho^h(x) \in \{0, n-1\}$$
ovvero $x$ può classificarsi solo come prima o ultima in ciascun ranking collettivo.

Possiamo stabilire con certezza la sua posizione collettiva solo nel primo e ultimo profilo per **unanimità**: 
- In $P_0$ tutti i votanti votano $x$ ultima --> $\rho^0(x) = 0$
- In $P_k$ tutti i votanti votano $x$ prima --> $\rho^k(x) = n-1$

Quindi all'inizio $x$ si classifica prima e al termine della successione ultima. Ma per il passo 1 sappiamo che non può mai occupare una posizione intermedia --> **deve esistere un punto della successione nel quale $x$ passa direttamente da ultima a prima posizione** nel ranking collettivo.

Sia $j$ l'indice del primo profilo nel quale $x$ si classifica prima nel ranking collettivo:
$$j = \min\{h \in [k]: \rho^h(x) = n-1\}$$
Questo indice, come detto, esiste necessariamente.

Il profilo precedente $P_{j-1}$ è tale che $\rho^{j-1}(x) = 0$, e **differisce da $P_j$ solo per il ranking del votante $j$** --> il solo cambiamento della sua preferenza ha fatto sì che $x$ passi dall'ultima alla prima posizione nel ranking collettivo --> $j$ sembra esercitare un grande potere sul risultato della votazione... è un **dittatore potenziale**.

**Potenziale** perché ancora abbiamo solo mostrato che $j$, in una successione di profili costruita ad hoc, è in grado di determinare un cambiamento radicale nella posizione collettiva di un'alternativa $x$.  

Non sappiamo ancora però se $j$:
- determini preferenze collettive anche tra alternative diverse da $x$;
- determini il risultato collettivo per profili arbitrari, anche diversi da quelli della successione costruita.

Dimostriamo questo nel passo 3.

### Passo 3 - Dimostrazione che $j$ è effettivamente il dittatore