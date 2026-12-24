# Capitolo 18 — Limiti dell’anonimato

*Privacy e anonimato su Internet · Parte III — Reti e anonimato*

**L’anonimato dipende dall’osservatore, dalle informazioni a sua disposizione e dal periodo considerato.** Nel capitolo 17 il catalogo online vedeva l’indirizzo IP di un nodo di uscita Tor. Se il lettore accedeva al proprio profilo, il catalogo poteva comunque attribuire la ricerca a un account. Restava invece incerto da quale connessione Internet fosse partita.

Per valutare una garanzia di anonimato occorre precisare quale collegamento si vuole proteggere. Identificare un account, riconoscere una persona e stabilire chi ha comunicato con chi sono problemi distinti.

## 18.1 Anonimato del mittente, del destinatario e della relazione

Consideriamo uno scambio di messaggi tra due gruppi di persone. Un osservatore potrebbe sapere chi ha inviato qualcosa e chi ha ricevuto qualcosa, senza riuscire ad associare ogni invio alla consegna corrispondente.

| Proprietà | Informazione da proteggere | Domanda dell’osservatore |
| --- | --- | --- |
| **Anonimato del mittente** | Legame tra un messaggio e chi lo ha inviato | Chi ha scritto questo messaggio? |
| **Anonimato del destinatario** | Legame tra un messaggio e chi lo ha ricevuto | A chi era destinato? |
| **Anonimato della relazione** | Legame tra i due partecipanti allo scambio | Alice ha comunicato con Bruno? |

### Esempio — Partecipanti noti, relazioni incerte

Alice e Carla inviano un messaggio ciascuna. Bruno e Diego ricevono un messaggio ciascuno. L’osservatore conosce questi quattro eventi e ignora l’abbinamento tra invii e consegne.

| Ipotesi | Messaggio di Alice | Messaggio di Carla |
| --- | --- | --- |
| A | A Bruno | A Diego |
| B | A Diego | A Bruno |

Se le due ipotesi sono equiprobabili, l’osservatore ha il 50% di probabilità di indovinare a chi abbia scritto Alice. Sa con certezza che Alice ha partecipato allo scambio, ma rimane incerto sulla relazione Alice–Bruno.

La **riservatezza del contenuto** è una proprietà distinta. Un servizio di messaggistica può proteggere il testo con cifratura end-to-end e conoscere ugualmente gli account coinvolti nella consegna.

## 18.2 Separazione delle identità nel tempo

Uno **pseudonimo stabile** permette di riconoscere lo stesso autore in momenti diversi. Questa continuità è utile per costruire una reputazione e mantenere una conversazione, ma estende nel tempo le conseguenze di un’eventuale identificazione.

Se una persona pubblica per anni con uno pseudonimo e in seguito lo associa al proprio nome, chi dispone dello storico può rileggere anche i vecchi interventi alla luce della nuova informazione. Si parla di **identificazione retrospettiva**.

### L’effetto delle osservazioni ripetute

Supponiamo che più interventi provengano dallo stesso autore e che ogni pubblicazione richieda la sua presenza in quel momento. In tre occasioni, le persone compatibili con questa condizione sono le seguenti.

| Osservazione | Persone compatibili |
| --- | --- |
| Prima | A, B, C, D |
| Seconda | B, C, D, E |
| Terza | C, E, F, G |

Ogni osservazione lascia quattro possibilità. Soltanto C compare in tutti e tre gli insiemi. L’**intersezione** restringe quindi a una persona l’insieme dei candidati compatibili con le ipotesi iniziali.

La conclusione cambia se i post possono essere programmati, se più persone gestiscono l’account o se gli elenchi sono incompleti. In questi casi la presenza dell’autore al momento della pubblicazione non è più una condizione affidabile. Un risultato unico può dipendere da un’ipotesi sbagliata.

### Quali strumenti separano davvero le attività?

| Strumento | Che cosa separa | Che cosa può ancora collegare le attività |
| --- | --- | --- |
| Profili distinti di Firefox | Cookie, cronologia e configurazioni locali | Stesso account, recapiti o contenuti pubblicati |
| Nuova identità di Tor Browser | Dati della sessione e circuiti per la navigazione successiva | Nuovo accesso allo stesso profilo e storico conservato dal servizio |
| Utenti Linux distinti | File e sessioni secondo i permessi | Servizi cloud condivisi e dati sincronizzati |

La scelta dipende dal rischio. Per evitare di pubblicare con l’account sbagliato possono bastare profili del browser visivamente distinti. Se due persone condividono un computer e devono proteggere i rispettivi documenti, servono anche account separati del sistema operativo.

## 18.3 Correlazione temporale e volumetrica del traffico

La **correlazione del traffico** è il confronto fra comunicazioni osservate in punti diversi della rete per valutare se appartengano allo stesso scambio.

- La **correlazione temporale** riguarda la successione di attività, pause e variazioni nel ritmo di trasmissione.
- La **correlazione volumetrica** riguarda la quantità di dati trasferiti e la loro distribuzione nelle due direzioni.

Quando un lettore scarica un documento dal catalogo tramite Tor, il collegamento vicino al lettore e quello vicino al catalogo trasportano dati protetti e organizzati diversamente. Un trasferimento consistente dal server verso il lettore può però produrre un aumento del traffico osservabile a entrambe le estremità.

Le celle di Tor hanno una lunghezza standard per il trasporto dei dati. Il **numero di celle e i tempi di trasmissione** possono comunque variare. Inoltre, più flussi possono condividere una connessione e la rete può introdurre ritardi. Per questi motivi la somiglianza tra due osservazioni richiede un’interpretazione statistica.

### Perché contano i falsi positivi

Un **falso positivo** si verifica quando due flussi indipendenti vengono classificati come collegati. Immaginiamo una valutazione su 10.000 coppie di flussi di cui conosciamo la relazione effettiva. I valori sono inventati per illustrare il calcolo.

| Relazione effettiva | Coppie esaminate | Coppie segnalate come collegate |
| --- | ---: | ---: |
| Collegate | 100 | 90 |
| Indipendenti | 9.900 | 99 |
| **Totale** | **10.000** | **189** |

Il metodo riconosce il 90% delle coppie realmente collegate e segnala erroneamente solo l’1% di quelle indipendenti. Eppure, fra tutte le segnalazioni, la quota di corrispondenze corrette è

$$
P(\text{collegate} \mid \text{segnalate})
= \frac{90}{90+99} \approx 47{,}6\%.
$$

Le coppie indipendenti sono così numerose che anche un piccolo tasso di errore produce più falsi positivi che corrispondenze corrette. **Riconoscere il 90% dei casi reali e avere ragione nel 90% delle segnalazioni sono due proprietà diverse.**

Questi valori non misurano il livello di anonimato di Tor. Illustrano il ruolo della frequenza iniziale del fenomeno, detta *tasso di base*.

## 18.4 Stilometria, orari, lingua e reti di contatti

La **stilometria** studia quantitativamente le caratteristiche dello stile di scrittura. Nell’attribuzione d’autore si valutano, per esempio, la frequenza delle parole grammaticali, la punteggiatura e la struttura delle frasi.

Un problema centrale è distinguere lo **stile dell’autore** dall’**argomento del testo**. Due studenti che descrivono lo stesso esercizio di programmazione possono usare termini e strutture simili perché seguono la stessa traccia. Lo stesso studente può scrivere in modi molto diversi in una relazione accademica e in una chat.

| Indizio | Possibile interpretazione | Spiegazione alternativa |
| --- | --- | --- |
| Terminologia ricorrente | Stesso autore | Manuale o settore professionale comune |
| Pubblicazioni nelle stesse fasce orarie | Routine condivisa | Orari di lavoro simili o post programmati |
| Lessico regionale | Provenienza geografica | Lingua appresa, citazioni o imitazione |
| Molti contatti in comune | Profili della stessa persona | Appartenenza allo stesso gruppo universitario |

Gli indizi possono dipendere dalla stessa causa. Frequentare un corso spiega contemporaneamente il lessico tecnico, gli orari delle lezioni e i contatti comuni. Trattare questi elementi come tre conferme indipendenti porta a sovrastimare la forza dell’evidenza.

Anche la composizione dell’insieme dei candidati è decisiva. Se un sistema deve scegliere obbligatoriamente fra cinque autori e l’autore reale è un sesto, produrrà comunque un nome. Per interpretare il risultato occorre sapere se il metodo ammette la risposta «nessuno dei candidati».

## 18.5 Osservatori locali e globali, attivi e passivi

Un osservatore si descrive lungo due dimensioni indipendenti. La **copertura** indica quali parti del sistema può osservare. La **capacità di intervento** indica se può influenzare la comunicazione.

| Dimensione | Categoria | Significato |
| --- | --- | --- |
| Copertura | Locale | Osserva un tratto circoscritto, come la rete di accesso |
| Copertura | Globale | Nel modello teorico può osservare tutti i collegamenti rilevanti |
| Intervento | Passivo | Raccoglie informazioni senza modificare il traffico |
| Intervento | Attivo | Può influenzare la comunicazione, per esempio interrompendola |

Un amministratore di rete che consulta soltanto i registri opera da osservatore locale passivo. Se può anche bloccare determinate connessioni, dispone di una capacità attiva. Un osservatore globale può invece essere del tutto passivo e avere comunque un’ampia capacità di confronto.

Tra locale e globale esistono situazioni intermedie. Per osservare le due estremità di una specifica comunicazione non è necessario vedere tutta Internet. Può bastare che un soggetto sia presente in due punti rilevanti o che due soggetti condividano le rispettive osservazioni.

**Il modello di Tor distribuisce la conoscenza del percorso fra più relay.** La protezione offerta contro un singolo relay va distinta da quella disponibile quando uno stesso osservatore vede sia il traffico in ingresso sia quello in uscita.

## 18.6 Reti a bassa latenza, mixnet e traffico di copertura

La **latenza** è il tempo impiegato dai dati per raggiungere la destinazione. Nella navigazione web, un ritardo elevato si ripete durante il caricamento delle pagine e rende l’interazione poco pratica. Tor cerca quindi di mantenere tempi compatibili con l’uso interattivo.

Una **mixnet** è una rete in cui i nodi, detti *mix*, cercano di rendere difficile associare i messaggi in ingresso a quelli in uscita. A seconda del progetto, possono trattenere i messaggi per intervalli variabili oppure raccoglierli in gruppi e modificarne l’ordine di inoltro.

Il **traffico di copertura** consiste in messaggi aggiuntivi generati dal sistema per rendere meno evidente quando gli utenti stanno comunicando. Consuma banda anche in assenza di contenuti utili. Il **padding** aggiunge dati di riempimento, per esempio per uniformare le dimensioni dei messaggi. Uniformare la dimensione di ogni messaggio lascia comunque osservabile la loro frequenza.

| Scelta progettuale | Beneficio ricercato | Costo o limite |
| --- | --- | --- |
| Inoltro rapido | Navigazione interattiva | Maggiore somiglianza temporale tra ingresso e uscita |
| Ritardi e riordinamento | Maggiore incertezza sulla corrispondenza tra messaggi | Consegna più lenta o variabile |
| Traffico di copertura | Minore evidenza dei periodi di attività | Consumo aggiuntivo di banda ed energia |
| Padding delle dimensioni | Minore informazione sulla lunghezza originale | Aumento dei dati trasmessi |

**Esempio di ricerca — Loopix.** Il sistema descritto da Piotrowska e colleghi combina ritardi casuali indipendenti e traffico di copertura. È utile per studiare come la progettazione di una rete possa modificare le informazioni disponibili a un osservatore. I risultati riguardano il modello e le condizioni sperimentali dello studio. La sola etichetta *mixnet* non determina le garanzie di un servizio.

## Ripasso — Come leggere una promessa di anonimato

- [ ] Quale collegamento viene protetto, quello con il mittente, con il destinatario o tra i due?
- [ ] Quali soggetti possono osservare la comunicazione e quali dati possono condividere?
- [ ] La garanzia riguarda una singola sessione o una sequenza di attività nel tempo?
- [ ] Account, testi e contatti possono rivelare informazioni indipendenti dal percorso di rete?
- [ ] Una corrispondenza è stata verificata oppure è una stima soggetta a falsi positivi?
- [ ] Quali costi introduce la protezione in termini di latenza, banda e facilità d’uso?

## Riferimenti essenziali

- A. Pfitzmann e M. Hansen, [A Terminology for Talking about Privacy by Data Minimization](https://dud.inf.tu-dresden.de/literatur/Anon_Terminology_v0.32.pdf) — Anonimato del mittente, del destinatario e della relazione.
- Tor Project — [Guard e correlazione del traffico](https://support.torproject.org/about-tor/how-tor-works/entry-guards/), [gestione delle identità](https://support.torproject.org/tor-browser/features/managing-identities/) e [circuiti e flussi](https://spec.torproject.org/intro/).
- [The Topic Confusion Task: A Novel Evaluation Scenario for Authorship Attribution](https://aclanthology.org/2021.findings-emnlp.359/), Findings of EMNLP 2021 — Distinzione tra stile e argomento.
- A. M. Piotrowska e altri, [The Loopix Anonymity System](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/piotrowska), USENIX Security 2017 — Mixnet, ritardi e traffico di copertura.
- [Free Haven · Bibliografia sull’anonimato](https://www.freehaven.net/anonbib/) e [Privacy Enhancing Technologies Symposium](https://petsymposium.org/) — Raccolte di studi per approfondire.
