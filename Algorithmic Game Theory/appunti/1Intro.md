L'**Algorithmic Game Theory AGT** è una disciplina che nasce dall'intersezione di due aree di ricerca: 
- **Theory of Algorithms**
- **Game Theory**

Ci concentreremo sull'applicazione dell'Algorithmic Game Theory ai sistemi distribuiti non cooperativi, i.e. dove gli agenti perseguono obiettivi individuali.

La teoria degli algoritmi si occupa principalmente di problemi di tipo computazionale, tra le domande principali alla base di questa disciplina troviamo:
- **Computability**: quali problemi possono essere risolti da un algoritmo?
- **Computational Complexity**
- **Quality of the solution**: quanto è buona la soluzione trovata rispetto a quella ottimale? (algoritmi di approssimazione)

La **Game Theory** è invece una branca della matematica che studia l'interazione tra individui razionali (**players**) che perseguono obiettivi personali (**selfish**).  
Le domande fondamentali qui sono:
- Qual è il risultato (**outcome**) dell'interazione tra questi individui egoisti?
- Quali obiettivi sociali sono compatibili con il comportamento egoistico degli individui?

es. traffico stradale: ogni mattina un insieme di persone deve scegliere quale strada fare, e ciascuno vuole minimizzare il proprio tempo di percorrenza --> strada più veloce... ma se tutti la scelgono allora diventa congestionata!

Le due discipline nascono in scenari diversi:
- Nella teoria degli algoritmi su sistemi distribuiti agenti *obbedienti*, *faulty* o *bizantini*... nella GT classica invece agenti **strategici** (*selfish*)
- Nella teoria degli algoritmi sistemi di grandi dimensioni e risorse limitate, in GT classica invece pochi giocatori e risorse illimitate

Agente strategico non è necessariamente un avversario: il suo obiettivo non è far fallire il sistema, ma **massimizzare il beneficio personale** --> se rispettare il protocollo è conveniente, lo rispetterà.

L'AGT nasce in quanto talvolta nelle reti moderne le assunzioni delle due discipline possono essere contemporaneamente vere --> grande numero di utenti, risorse limitate, ma utenti autonomi e selfish --> **sono da considerare contemporaneamente sia gli aspetti strategici che computazionali**.

---

## Basics of Game Theory: games and equilibria
Un **game** è caratterizzato da tre elementi fondamentali:
1. **Players**
2. **Rules and strategies**: le regole del gioco, che stabiliscono *quali* azioni possono essere compiute dai giocatori, *quando* e *come*.
3. **Payoffs**: rappresenta il guadagno/costo per ciascun giocatore per ogni possibile combinazione di strategie.

Si distinguono due tipi di payoff: **utility** (che il giocatore vuole massimizzare) oppure **cost** (da minimizzare).  
La cosa importante è che il payoff non dipende solo dalla strategia scelta da lui, ma anche da quelle adottate dagli altri giocatori.

L'obiettivo della GT è **prevedere il possibile risultato dell'interazione tra i giocatori**, introducendo opportuni concetti di **equilibrio**.  
Per iniziare consideriamo giochi *one-shot*, ossia tali per cui i giocatori scelgono la propria strategia senza conoscere quella degli altri, e alla fine del round ricevono il payoff terminando il gioco.

### Prisoner's Dilemma e DSE
Si tratta di uno dei giochi più famosi della GT e mostra come il comportamento razionale e selfish degli individui possa portare a un risultato collettivamente svantaggioso.

Gualà e Miriam hanno commesso due reati: uno minore (delle quali la polizia ha le prove) e uno più grave (RIP Luigi Amato, ma la polizia non può dimostrarlo). I due vegnono interrogati separatamente e ciascuno può scegliere tra due strategie:
- **Don't implicate D** == non accusare l'altro
- **Implicate D** == accusare l'altro, collaborando e ricevendo una riduzione della pena

Il gioco può essere rappresentato tramite una matrice di payoff:

<img src="imgs/1_1.png" width="400">

Il primo giocatore seleziona una riga, l'altro una colonna.  
Ogni elemento della matrice contiene una coppia contenente rispettivamente gli anni di carcere del primo e del secondo --> in questo caso il payoff è un costo da minimizzare per il giocatore.

Dal punto di vista di Gualà: se Miriam non accusa, gli conviene scegliere di accusarla affinché si faccia solo un anno invece che 2.  
Se invece Miriam lo accusa --> gli conviene accusarla affinché si faccia 4 anni invece che 5!

Quindi indipendentemente da ciò che farà Miriam, a Gualà conviene accusarla. La strategia I è detta in particolare **dominant strategy**. 

Si può fare il ragionamento speculare anche per Miriam --> dato che entrambi i giocatori hanno una strategia dominante, possiamo prevedere che entrambi la sceglieranno --> il risultato del gioco sarà $s^* = (I, I)$, con payoff $p(s^*) = (4, 4)$.  
La configurazione $s^*$ è chiamata **Dominant Strategy Equilibrium DSE** (equilibrio delle strategie dominanti).

Si parla di "dilemma" proprio perché se entrambi non si accusassero, sconterebbero solo 2 anni a testa, molto meglio che 4. Tuttavia la configurazione $(D, D)$ non è un equilibrio perché ciascun giocatore ha individualmente l'interesse di deviare da quella strategia per scendere a 1 anno di pena.  
Chiaro quindi che **una configurazione di equilibrio non è necessariamente una configurazione socialmente ottimale**.

Esistono anche concetti di equilibrio che considerano coalizioni possibili tra i giocatori, ma nel corso ci concentreremo sul caso dove ogni giocatore agisce individualmente.

---

Una rappresentazione equivalente al Prisoner's Dilemma lo possiamo trovare nelle reti: consideriamo due ISP, il primo vuole inviare traffico da $s_1$ a $t_1$, il secondo da $s_2$ a $t_2$.  
Ogni ISP controlla solo un insieme di archi e può scegliere però un qualsiasi percorso nella rete per inviare il proprio traffico.

<img src="imgs/1_2.png" width="400">

Si assume che ogni arco (lungo) abbia costo 1 per l'ISP che lo controlla --> un ISP può avere interesse a scegliere un percorso che utilizzi maggiormente gli archi dell'altro ISP... si ottiene una matrice dei costi che è esattamente la stessa del Prisoner's Dilemma.

### Formal representation of a game
Formalizziamo i concetti visti negli esempi.  
Consideriamo un gioco con $N$ giocatori razionali. 

Indichiamo l'insieme dei giocatori con
$$\mathcal{N} = \{1, 2, ..., N\}$$
e, per ogni giocatore $i \in \mathcal{N}$, definiamo:
$$S_i = \text{insieme delle strategie possibili per il giocatore } i$$
Allora il giocatore $i$ sceglie una strategia $s_i \in S_i$.

---

Una volta che tutti i giocatori hanno scelto la propria strategia, si ottiene un vettore
$$s = (s_1, s_2, ..., s_N) \in S_1 \times S_2 \times ... \times S_N = S$$
chiamato **strategy profile**, dove $S$ è l'insieme di tutti i possibili profili di strategie (il profilo $s \in S$ è cioè una singola configurazione del gioco).

A ciascun giocatore $i$ è associata una **funzione di payoff**:
$$p_i: S_1 \times S_2 \times ... \times S_N \to \mathbb{R}$$
Cioè, per ogni profilo di strategie $s$, la quantità
$$p_i(s) = p_i(s_1, s_2, ..., s_N)$$
è **il payoff (costo/utilità) ottenuto dal giocatore $i$ per quella specifica configurazione del gioco**.

Si può quindi associare ad ogni profilo di strategie un vettore di payoff:
$$p(s) = (p_1(s), p_2(s), ..., p_N(s))$$

(chiaro che la funzione di payoff sia definita sull'intero prodotto cartesiano $S$ e non solo su $S_i$, dato che il payoff del giocatore $i$ dipende dalle strategie di tutti i giocatori e non solo dalla propria)

### Formal DSE Definition
Un **equilibrio delle strategie dominanti DSE** è un **profilo di strategie**
$$s^* = (s_1^*, s_2^*, ..., s_N^*)$$ 
tale che per ogni giocatore $i \in \mathcal{N}$ si ha che $s_i^*$ è una **strategia dominante** per $i$, ossia, **per ogni altro possibile profilo di strategie alternativo** $s = (s_1, s_2, ..., s_i, ..., s_N)$, si ha che:
- se il payoff è **utility**:
   $$p_i(s_1, s_2, ..., s_i^*, ..., s_N) \geq p_i(s_1, s_2, ..., s_i, ..., s_N)$$
- se il payoff è **costo**:
   $$p_i(s_1, s_2, ..., s_i^*, ..., s_N) \leq p_i(s_1, s_2, ..., s_i, ..., s_N)$$

Ossia in pratica si raggiunge l'equilibrio DSE se per ogni giocatore $i$ la strategia $s_i^*$ è strategia dominante, e una strategia dominante è tale se **indipendentemente dalle strategie di tutti gli altri giocatori, il payoff ottenuto dal giocatore con la strategia dominante è migliore di quello ottenuto con qualsiasi altra strategia che scelga** --> un giocatore che ha strategia dominante non deve preoccuparsi di ciò che faranno gli altri giocatori.

Una strategia dominante è cioè una **best response** ad ogni possibile strategia degli altri giocatori.

Il DSE è pertanto un concetto di equilibrio molto forte: 
- ogni giocatore possiede una strategia ottimale, indipendente dalle strategie degli altri giocatori 
- --> i giocatori non devono coordinarsi per trovare una strategia dominante
- se tutti la scelgono si raggiunge l'equilibrio, per cui nessun giocatore ha interesse a deviare dalla propria strategia

Tuttavia, proprio in quanto condizione molto forte, pochi giochi reali ammettono questo tipo di equilibrio, inoltre se esistono più strategie dominanti per un giocatore (ricorda che infatti c'è il $\le$ o $\ge$ nella definizione) allora non è determinato quale specifico DSE verrà raggiunto... 

Con l'**Equilibrio di Nash** si cerca quindi di rilassare il concetto di DSE.

### Nash Equilibrium
Un profilo di strategie
$$s^* = (s_1^*, s_2^*, ..., s_N^*)$$
è un **Equilibrio di Nash NE** se, per ogni giocatore $i$, la strategia $s_i^*$ è una **best response** alle strategie adottate dagli altri giocatori **nel profilo di strategie $s^*$**:
$$(s_1^*, ..., s_{i-1}^*, s_{i+1}^*, ..., s_N^*)$$

Sarebbe cioè a dire che, per ogni altra strategia $s_i \in S_i$ che il giocatore $i$ poteva scegliere:
- se il payoff è **utility**:
   $$p_i(s_1^*, ..., s_{i-1}^*, s_i^*, s_{i+1}^*, ..., s_N^*) \geq p_i(s_1^*, ..., s_{i-1}^*, s_i, s_{i+1}^*, ..., s_N^*)$$
- se il payoff è **cost**:
   $$p_i(s_1^*, ..., s_{i-1}^*, s_i^*, s_{i+1}^*, ..., s_N^*) \leq p_i(s_1^*, ..., s_{i-1}^*, s_i, s_{i+1}^*, ..., s_N^*)$$

Intuitivamente cioè un profilo di strategie è un NE se **nessun giocatore può migliorare il proprio payoff deviando unilateralmente dalla strategia adottata, assumendo che tutti gli altri giocatori mantengano inalterate le proprie strategie**.

Quindi mentre nel DSE ogni giocatore aveva la miglior risposta rispetto a tutte le possibili strategie degli altri, con il NE ogni giocatore ha la miglior risposta rispetto alle strategie effettivamente adottate dagli altri giocatori nel profilo di equilibrio in questione.

Chiaro quindi come valga sempre l'implicazione:
$$DSE \implies NE$$
ma non necessariamente il viceversa.

#### Es: The Battle of the Sexes
Due giocatori vogliono passare la serata insieme.  
Il primo preferisce andare allo stadio, il secondo al cinema, tuttavia per entrambi è più importante passare la serata insieme piuttosto che andare nel luogo preferito.

Gli insiemi delle strategie quindi sono:
$$S_1 = S_2 = \{Stadio, Cinema\}$$
e la matrice dei payoff (stavolta utilità da massimizzare) è:

<img src="imgs/1_3.png" width="400">

Fissiamo il primo giocatore:
- se il secondo sceglie Stadium --> $6 \gt 1$ pertanto la miglior risposta è Stadium.  
- se il secondo sceglie Cinema --> $5 \gt 2$ pertanto la miglior risposta è Cinema.

Quindi la strategia ottimale del primo giocatore dipende da quella adottata dal secondo... il primo giocatore pertanto **non ha una strategia dominante** --> il gioco non ammette un **DSE**.

Invece possiamo individuare due profili di strategie che soddisfano la definizione di NE:
1. $(Stadium, Stadium)$: i payoff sono $(6, 5)$ e a nessuno dei due giocatori conviene deviare unilateralmente (se il primo devia, ottiene 1... se il secondo devia ottiene 2) --> $(Stadium, Stadium) \in NE$
2. $(Cinema, Cinema)$: i payoff sono $(5, 6)$ e a nessuno dei due giocatori conviene deviare --> $(Cinema, Cinema) \in NE$

Attenzione comunque al fatto che se un gioco ammette un NE, non è detto che i giocatori riescano a raggiungerlo: supponiamo nel nostro esempio che i due non possano comunicare.  
Allora il primo potrebbe decidere di andare allo stadio sperando che il secondo faccia lo stesso, e il secondo potrebbe fare la stessa cosa con il cinema --> non si raggiunge nessun NE.

---

Un problema con stessa matrice di payoff del Battle of the Sexes, ma applicato alle reti, è il seguente: due stream di traffico devono raggiungere la rete e devono decidere dove passare.

Passare per $A$ senza congestione costa 1 ma con congestione 5.  
Passare per $B$ senza congestione costa 2 ma con congestione 6.

<img src="imgs/1_4.png" width="400">

---

Ricapitolando il Nash Equilibrium:
- in un NE a nessun agente conviene deviare dalla propria strategia unilateralmente
- ogni agente deve prendere in considerazione quindi le strategie degli altri agenti
- $DSE \implies NE$ ma non sempre vale il viceversa
- se si ripete il gioco **più volte** e i giocatori convergono a una soluzione --> **questa deve essere un NE**

In particolare su l'ultimo punto: immaginiamo di partire da un profilo di strategie arbitrario
$$s^{(0)} = (s_1^{(0)}, s_2^{(0)}, ..., s_N^{(0)})$$
e successivamente permettiamo ai giocatori di modificare individualmente la propria strategia, qualora siano insoddisfatti e possano migliorare il proprio payoff.

Allora possiamo ottenere una sequenza di profili di strategie:
$$s^{(0)} \to s^{(1)} \to s^{(2)} \to ...$$
Si parla di **best-response dynamics** o **improvement dynamics**.  
Se questa dinamica raggiunge un profilo in cui nessun giocatore può più migliorare il proprio payoff modificando unilateralmente la propria strategia, allora **tale profilo è necessariamente un NE**.

Tuttavia attenzione al fatto che **non è detto che la dinamica termini o converga necessariamente a un NE** (es. potrebbero verificarsi cicli!)

### On the existence of Nash Equilibria
Nei giochi visti finora ogni giocatore sceglie **deterministicamente** una strategia appartenente al proprio insieme di strategie --> queste strategie sono dette **pure strategies**.

Un gioco di strategie pure può ammettere **uno**, **più** o **nessun NE**.

Mostriamo quest'ultima possibilità con il gioco di *Matching Pennies*.  
Ogni giocatore può scegliere se mostrare H o T:
- se le facce coincidono --> il primo giocatore vince la moneta del secondo
- se le facce sono diverse --> il secondo vince una moneta dal primo

<img src="imgs/1_5.png" width="400">

Questo è un esempio di gioco **a somma zero**: 
$$\forall s \in S: \quad p_1(s) + p_2(s) = 0$$
ossia il guadagno di un giocatore è esattamente la perdita dell'altro.

Qui se i due giocatori mostrano la stessa faccia --> il secondo ha interesse a cambiare strategia per guadagnare 1 piuttosto che perderlo.  
Se invece però mostrano facce diverse --> il primo ha interesse a cambiare strategia per guadagnare 1 piuttosto che perderlo.

Non esiste quindi alcun profilo di strategie dove entrambi siano soddisfatti della propria scelta, assumendo fissa quella dell'avversario --> $NE_{pure} = \emptyset$.

### Mixed Strategies e Teorema di Nash
Per superare il problema della non esistenza degli equilivri, si può ampliare l'insieme delle strategie disponibili ai giocatori.

Invece di obbligare ciascun giocatore a scegliere deterministicamente una strategia, gli permettiamo di scegliere una distribuzione di probabilità sul proprio insieme di strategie pure.  
Una **mixed strategy** è proprio **una distribuzione di probabilità sull'insieme delle strategie pure di un giocatore**.

es. nel Matching Pennies, una possibile strategia mista è $\Pr(H) = 0.5$ e $\Pr(T) = 0.5$ --> il giocatore sceglie H o T con uguale probabilità.

Una strategia pura può essere vista come un caso particolare di strategia mista, dove tutta la massa di probabilità è concentrata su un'unica strategia.

Quando si usa una strategia mista, poiché il profilo di strategie pure diventa randomizzato --> **il payoff diventa una variabile aleatoria**.  
L'obiettivo di ciascun giocatore diventa quindi **ottimizzare il proprio expected payoff**.

---

> **Teorema di Nash (1951)**: ogni gioco con numero finito di giocatori, ciascuno avente un insieme finito e non vuoto di strategie pure, ammette **almeno un NE in strategie miste**.

Dove un NE in strategie miste è un profilo tale per cui nessun giocatore può migliorare il proprio expected payoff deviando unilateralmente dalla propria strategia mista.

Il Teorema di Nash garantisce quindi l'esistenza di un equilibrio, ma non che:
- sia unico
- esista un equilibrio in strategie pure
- sia efficiente da calcolare
- che i giocatori convergano spontaneamente verso l'equilibrio

es. Matching Pennies con strategia mista equiprobabile si può dimostrare essere un NE in strategie miste, dato che l'expected payoff per entrambi i giocatori è 0 e cambiare distribuzione non porta a un suo miglioramento.

# Analysis of a Game
Quando si studia un gioco nell'ambito dell'Algorithmic Game Theory, ci si pone principalmente 4 domande:
- **Existence**: il gioco ammette un NE?
- **Computation**: se esiste un equilibrio, come possiamo calcolarlo? E quanto ce costa?
- **Convergence**: se permettiamo ai giocatori di aggiornare le proprie strategie, il sistema converge a un equilibrio? Se sì, in quanti passi?
- **Quality**: *quanto è buona una soluzione di equilibrio rispetto alla soluzione socialmente ottima?*

Queste 4 domande sono centrali nel corso: la prima riguarda la GT classica, la seconda e la terza riguardano l'AGT e saranno introdotte successivamente, la quarta studia la perdita di efficienza globale dovuta al comportamento egoistico degli agenti.

## Quality of NE
Ora ci focalizziamo sulla quarta domanda: abbiamo visto come il concetto di NE non garantisce che l'outcome ottenuto sia socialmente ottimo.

Si vuole ora rispondere quindi alla domanda: **quanto è inefficiente un equilibrio, rispetto a una situazione ideale dove tutti i giocatori collaborano al fine di raggiungere un obiettivo comune?**

Per rispondere dobbiamo definire cosa intendiamo per qualità complessiva di un profilo, e lo facciamo tramite una **social-choice function**.

### Social-choice function
Una **social-choice function** è una funzione:
$$C: S \to \mathbb{R}$$
che associa ad ogni profilo di strategie una misura della sua qualità complessiva.

Una scelta naturale per la funzione consiste nella **somma dei payoff individuali dei giocatori**:
$$C(s) = \sum_{i=1}^N p_i(s)$$
Se i payoff rappresentano costi, allora $C$ è il **social cost**, mentre se sono utilità è il **social welfare**.

---

Definiamo con $OPT$ un profilo di strategie che ottimizza la funzione sociale ($OPT \in \argmin_{s \in S} C(s)$ se $C$ è social cost, $OPT \in \argmax_{s \in S} C(s)$ se $C$ è social welfare).

Quindi il social optimum è il risultato ideale che potrebbe essere raggiunto da un coordinatore centrale che cerca di ottimizzare la qualità complessiva.  

Tuttavia come ben sappiamo i giocatori sono selfish e si preoccupano solo di ottimizzare la propria funzione di payoff --> sono due problemi di ottimizzazione distinti, e da questa differenza nasce la possibile inefficienza degli equilibri.

### Price of Anarchy e Price of Stability
Il **Price of Anarchy PoA** misura la perdita di efficienza dovuta al comportamento egoistico degli agenti, considerando il peggior equilibrio di Nash possibile --> è una misura *worst-case*.

Sia 
$$\mathcal{E}(G) = \{s \in S: s \text{ è un NE }\}$$
l'insieme di tutti i NE del gioco $G$.

Allora:
- se i payoff sono costi, l'ottimo sociale minimizza $C$ --> il PoA è definito come:
  $$PoA_G(C) = \sup_{s \in \mathcal{E}(G)} \frac{C(s)}{C(OPT)}$$
  assumendo che $C(OPT) > 0$ --> abbiamo necessariamente $PoA_G(C) \geq 1$.  
  Più il PoA si avvicina a 1, **migliore è la qualità del peggior equilibrio**.
- se i payoff sono utilità, l'ottimo sociale massimizza $C$ --> il PoA è definito come:
  $$PoA_G(C) = \inf_{s \in \mathcal{E}(G)} \frac{C(OPT)}{C(s)}$$
  assumendo che $C(OPT) > 0$ --> abbiamo necessariamente $PoA_G(C) \le 1$ e anche in questo caso più il PoA si avvicina a 1 migliore è la qualità del peggior equilibrio.

Si parla di "prezzo dell'anarchia" proprio perché il PoA misura quanto il comportamento egoistico degli agenti possa peggiorare la qualità complessiva del sistema.

--- 

Il **Price of Stability PoS** misura invece la perdita di efficienza considerando **il miglior equilibrio di Nash possibile** --> è una misura *best-case*:
- minimizzazione:
    $$PoS_G(C) = \inf_{s \in \mathcal{E}(G)} \frac{C(s)}{C(OPT)}$$
- massimizzazione:
    $$PoS_G(C) = \sup_{s \in \mathcal{E}(G)} \frac{C(s)}{C(OPT)}$$

Stiamo rispondendo cioè alla domanda: qual è la minima perdita di efficienza che dobbiamo necessariamente accettare, se vogliamo che la soluzione sia anche equilibrio di Nash?

---

<img src="imgs/1_6.png" width="500">

Si osserva che:
- se un gioco possiede un solo NE, allora $PoA = PoS$
- un bound sul $PoA$ offre garanzia più forte di un bound sul $PoS$
- il $PoA$ è concettualmente simile all'apx ratio di un algoritmo di approssimazione
- a volte è possibile ottenere bound significativo solo sul $PoS$ 
- il $PoS$ identifica la perdita di qualità inevitabile quando si impone un vincolo di stabilità

es. se in un problema di minimizzazione dimostriamo che
$$PoA_G(C) \leq 2$$
allora sappiamo che qualsiasi equilibrio di Nash ha un costo **al più** doppio rispetto all'ottimo sociale.

Se invece dimostriamo che
$$PoS_G(C) \leq 2$$
allora sappiamo ogni equilibrio di Nash ha costo **almeno** doppio rispetto all'ottimo sociale (ne esiste almeno uno che ha questo costo, ed è ottimo, ce ne possono essere altri peggiori).

## Selfish Routing
Consideriamo una rete stradale usata da tanti automobilisti.  
Ognuno di essi vuole minimizzare il proprio tempo di percorrenza, ma la scelta individuale influenza il traffico sulle strade e quindi il tempo di percorrenza degli altri automobilisti.

Il problema può quindi essere modellato come un gioco, dove **players == automobilisti**, **strategies == cammini nella rete**, **payoffs == tempi di percorrenza**; l'obiettivo individuale è minimizzare il **proprio tempo** di percorrenza mentre il social objective è minimizzare il **tempo medio** di percorrenza.

Si considera in particolare il modello del **non-atomic Self Routing** dove:
- esiste un numero molto grande di giocatori egoisti
- ognuno controlla una frazione infinitesimale del traffico totale
- a ogni arco della rete è associata una funzione di latenza
- ogni utente vuole minimizzare il proprio tempo di percorrenza, mentre l'obiettivo sociale è minimizzare quello medio

### Pigou's Game (1920)

<img src="imgs/1_7.png" width="400">

Il collegamento superiore ha una latenza dipendente dalla congestione: in particolare se tutti vanno sopra, allora il tempo di percorrenza $l(x)$ sarà 1 ($x \in [0, 1]$ è la frazione di traffico che passa sopra).

Il NE di questo gioco è ovvio: tutti vanno egoisticamente sopra, per cui il tempo medio di percorrenza è $1 \cdot 1 + 0 \cdot 1 = 1$.

Per capire la qualità di questo NE consideriamo la soluzione ottima: questa è il minimo di $C(x) = x \cdot x + (1-x) \cdot 1 = x^2 + 1 - x = x^2 - x + 1$.  

Passando alla derivata otteniamo $C'(x) = 2x - 1$ e quindi il minimo si ottiene per $x = 0.5$:
$$C(0.5) = 0.5^2 + 1 - 0.5 = 0.25 + 0.5 = 0.75$$

Pertanto la PoA è pari a $1 / 0.75 = 4/3$

### Braess's Paradox
Ci si chiede se si debba tener conto del comportamento egoistico degli utenti quando si progetta una rete: il **paradosso di Braess** evidenzia che la risposta è sì.

<img src="imgs/1_8.png" width="400">

<img src="imgs/1_9.png" width="400">

L'unico NE della rete è quello per cui metà del traffico passa per il percorso superiore e metà per quello inferiore --> tempo di percorrenza medio pari a $1 + 0.5 = 1.5$... si può dimostrare che questo è anche l'**outcome socialmente ottimo**!

Il sindaco decide di costruire una nuova strada a percorrenza zero per ridurre il traffico. Tuttavia progettandola come segue, ad ognuno converrà passarci, per un average time totale pari a 2 che quindi non risulta essere più socialmente ottimo... $PoA = 2 / 1.5 = 4/3$!

<img src="imgs/1_10.png" width="400">

> **Teorema (Roughgarden e Tardos, 2000)**: il Price of Anarchy del Selfish Routing con funzioni di latenza lineari (quindi del tipo $l(x) = ax + b$) è al più $4/3$.

---

**Esercizi**

<img src="imgs/1_12.png" width="400">

<img src="imgs/1_11.png" width="400">
