L'esercizio è facoltativo e propedeutico al progetto finale, in quanto mette insieme diverse tecnologie studiate durante il corso.

L'**obiettivo** è realizzare un'applicazione distribuita in **Go** usando **gRPC** per comunicare tra i nodi, e l'applicazione deve implementare un algoritmo di gossiping per la diffusione di un'informazione.

L'idea è avere un sistema di $N$ nodi dove inizialmente solo un nodo conosce una parola, che rappresenta l'info da diffondere. Periodicamente ogni nodo seleziona casualmente uno dei peer che conosce e interagisce con esso secondo la strategia di gossiping scelta.

Devono essere implementate tutte le tre strategie di **anti-entropy gossiping** studiate: **pull**, **push** e **push-pull**.

I requisiti implementativi sono quindi:
- linguaggio Go 
- gRPC come middleware di comunicazione 
- che ogni nodo agisca sia da client che da server gRPC con attività di esecuzione separate
- protezione dello stato condiviso tra client e server tramite **mutex**
- introduzione di un timeout per ogni chiamata RPC
- uso di log per registrare quando ciascun nodo apprende la parola e da quale peer

I seguenti parametri devono esser configurabili tramite file di configurazione, senza dover ricompilare l'applicazione:
- numero di nodi $N$
- intervallo di tempo tra due round di gossiping $\tau$
- strategia di anti-entropy
- lista dei peer conosciuti da ciascun nodo
- parola iniziale da diffondere

Si assume come Hp semplificativa assenza di guasti durante la comunicazione.

---

Viene chiesto poi di effettuare alcuni esperimenti, variando *numero di nodi* e *strategia anti-entropy usata*.  
Per ogni esperimento si vuole misurare il **tempo di convergenza** e il **numero di chiamate RPC**, per poi infine confrontare i risultati e dire perché una certa strategia risulta più efficiente di un'altra.

Se si vuole si può pure fare in gruppo da due, ma si aggiunge la necessità di containerizzare i nodi e orchestrarne l'esecuzione tramite **Docker Compose**.

Il materiale da consegnare è:
- Codice sorgente
- README con le istruzioni per eseguire il codice
- Report di circa una pagina con l'analisi degli esperimenti

Da consegnare tramite email con oggetto: "SDCC consegna esercizio 1"

Consegna entro il 13 gennaio, 1 punto sul voto complessivo che si ottiene se si risponde correttamente a una domanda della prof durante la discussione del progetto.

Per la domanda serve a verificare che si abbia compreso l'esercizio consegnato, e se si ha studiato e compreso l'esercizio non sarà difficile rispondere.

---

Per questo esercizio va bene eseguire tutti i nodi sullo stesso host, ma per il progetto con scenari davvero distribuiti (es. Edge Computing) sarà importante simulare anche le latenze di rete --> a questo scopo si suggerisce il comando Linux `tc` che permette di introdurre latenze e limitare la banda tra due interfacce di rete.