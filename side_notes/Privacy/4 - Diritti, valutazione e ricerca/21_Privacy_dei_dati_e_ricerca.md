# Capitolo 21 — Privacy dei dati e ricerca

*Privacy e anonimato su Internet · Parte IV — Diritti, valutazione e ricerca*

Un’università vuole studiare quante persone utilizzano il servizio di supporto psicologico. Per rispondere può pubblicare un conteggio, distribuire ai ricercatori una tabella con una riga per studente oppure calcolare un totale insieme ad altri atenei. **La scelta di ciò che si rende disponibile determina quali informazioni personali si possono dedurre.**

In questo capitolo useremo dati interamente inventati. La domanda di partenza è come produrre risultati utili limitando ciò che si può apprendere sui singoli partecipanti.

## 21.1 Anonimizzazione, pseudonimizzazione e rischio di reidentificazione

La **pseudonimizzazione** sostituisce o trasforma gli identificatori in modo che l’attribuzione dei dati a una persona richieda informazioni aggiuntive, custodite separatamente e protette. Per esempio, un’università può sostituire le matricole con codici casuali e conservare la tabella di corrispondenza in un archivio ad accesso limitato.

I ricercatori possono così collegare le risposte dello stesso partecipante in anni diversi. Per l’università che conserva la corrispondenza, i dati rimangono personali.

L’**anonimizzazione** mira a rendere le persone non più identificabili, tenendo conto dei mezzi ragionevolmente utilizzabili per riconoscerle. La valutazione dipende anche dalle informazioni esterne disponibili e dai soggetti che riceveranno i dati.

| Tecnica | Esempio | Effetto sull’analisi |
| --- | --- | --- |
| Soppressione | Eliminare il comune di residenza | Si perde il dettaglio geografico |
| Generalizzazione | Sostituire l’età esatta con una fascia | Restano possibili confronti tra fasce |
| Aggregazione | Pubblicare il totale degli accessi per semestre | Si perde la sequenza individuale degli accessi |
| Perturbazione | Aggiungere una quantità casuale a un conteggio | Il risultato pubblicato può differire dal valore esatto |

Nessuna di queste trasformazioni, considerata isolatamente, certifica l’anonimato. Anche un totale esatto può rivelare un dato personale quando riguarda un gruppo di cui si conoscono tutti i componenti.

## 21.2 Incrocio di archivi e dati ausiliari

I **dati ausiliari** sono le informazioni che un osservatore possiede oltre all’archivio pubblicato. Possono provenire da elenchi pubblici, da precedenti pubblicazioni o dalla conoscenza personale dei partecipanti.

Un archivio di ricerca riporta fascia d’età, corso di laurea e sede. Questi attributi sono **quasi-identificatori** perché, combinati con informazioni esterne, possono contribuire a riconoscere una persona. L’uso del servizio di supporto è invece l’**attributo sensibile** che si vuole proteggere.

La pubblicazione può produrre tre rischi distinti.

| Rischio | Informazione acquisita |
| --- | --- |
| Identificazione | A quale persona corrisponde una determinata riga |
| Rivelazione di un attributo | Quale valore sensibile riguarda una persona, anche senza individuarne la riga |
| Rivelazione dell’appartenenza | Se una persona compare in un archivio la cui stessa composizione è informativa |

Per esempio, sapere che qualcuno compare in un’indagine aperta a tutti gli studenti ha un significato diverso dal sapere che compare in un registro riservato agli utenti del servizio psicologico. **Anche il criterio di inclusione nell’archivio può rivelare informazioni.**

## 21.3 k-anonimato, ℓ-diversità e t-vicinanza

Consideriamo dodici partecipanti a un’indagine. Ogni persona compare una sola volta. Dopo aver generalizzato l’età, i ricercatori mantengono due quasi-identificatori, fascia d’età e sede.

Le righe che hanno gli stessi valori per tutti i quasi-identificatori formano una **classe di equivalenza**. La tabella riassume le dodici righe originali in tre classi.

| Classe | Fascia d’età | Sede | Partecipanti | Ha usato il servizio | Non lo ha usato |
| --- | --- | --- | ---: | ---: | ---: |
| A | 18–24 | Nord | 4 | 4 | 0 |
| B | 18–24 | Sud | 4 | 1 | 3 |
| C | 25–30 | Nord | 4 | 1 | 3 |
| **Totale** | | | **12** | **6** | **6** |

### k-anonimato — Quante righe sono indistinguibili?

Una tabella soddisfa il **k-anonimato** se ogni classe di equivalenza contiene almeno $k$ righe. Il massimo valore di $k$ garantito dalla tabella coincide con la dimensione della classe più piccola.

$$
k = \min(4,4,4) = 4
$$

L’archivio soddisfa il 4-anonimato rispetto ai due quasi-identificatori scelti. Supponiamo ora di sapere che una persona ha partecipato all’indagine e appartiene alla classe A. Tutti e quattro i membri hanno utilizzato il servizio. Possiamo quindi dedurre la risposta della persona senza sapere quale sia la sua riga.

### ℓ-diversità — Quanti valori sensibili sono presenti?

Nella variante detta **ℓ-diversità per valori distinti**, ogni classe deve contenere almeno $\ell$ valori differenti dell’attributo sensibile.

Le classi B e C contengono entrambe le risposte possibili. La classe A contiene soltanto «sì». L’intero archivio non soddisfa quindi la 2-diversità.

Anche la presenza di due risposte diverse può offrire una protezione limitata. Una classe di cento persone con 99 «sì» e un «no» soddisfa la 2-diversità per valori distinti, ma rende una risposta molto più probabile dell’altra.

### t-vicinanza — Quanto cambia la distribuzione?

La **t-vicinanza** (*t-closeness*) richiede che, in ogni classe, la distanza tra la distribuzione dell’attributo sensibile e quella dell’intero archivio sia al massimo $t$. Il valore dipende dalla misura di distanza scelta.

Per questo esempio binario usiamo la distanza di variazione totale, che coincide con la differenza assoluta tra le proporzioni di «sì». Nell’intero archivio la proporzione è $6/12 = 0{,}50$.

| Classe | Proporzione di «sì» | Distanza dalla proporzione complessiva |
| --- | ---: | ---: |
| A | 1,00 | 0,50 |
| B | 0,25 | 0,25 |
| C | 0,25 | 0,25 |

Con una soglia $t=0{,}25$, le classi B e C rispettano il limite. La classe A lo supera. A parità di misura, una soglia più piccola impone un vincolo più severo.

**Che cosa cambia eliminando la sede?** Le classi A e B confluiscono in un gruppo di otto persone con cinque «sì». La proporzione diventa $5/8=0{,}625$ e la distanza scende a $0{,}125$. La classe C rimane invariata. L’archivio ora soddisfa tutti e tre i criteri scelti, ma i ricercatori perdono la possibilità di confrontare le sedi nella tabella pubblicata.

**Strumento consigliato — [ARX](https://arx.deidentifier.org/overview/privacy-criteria/).** Permette di indicare quali colonne sono quasi-identificatori, definire gerarchie di generalizzazione e confrontare diversi modelli di protezione. È utile per studiare quanta informazione si perde applicando ciascun vincolo. I risultati dipendono dalle colonne e dai rischi specificati.

## 21.4 Privacy differenziale, budget di privacy e composizione

I criteri precedenti descrivono proprietà di una tabella. La **privacy differenziale** (*Differential Privacy*, DP) descrive il comportamento di un algoritmo casuale che pubblica un risultato. L’obiettivo è limitare quanto la partecipazione di una persona possa modificare la probabilità di osservare quel risultato.

### Definizione e interpretazione

Consideriamo due archivi *adiacenti* $D$ e $D'$ che differiscono per l’aggiunta o la rimozione di tutti i dati di una persona. Un algoritmo casuale $M$ soddisfa la privacy differenziale pura con parametro $\varepsilon$ se, per ogni coppia di archivi adiacenti e ogni insieme di risultati possibili $S$, vale

$$
\Pr[M(D)\in S] \leq e^{\varepsilon} \Pr[M(D')\in S].
$$

Poiché la relazione di adiacenza è simmetrica, la disuguaglianza vale anche scambiando i due archivi. Le probabilità dipendono dalla casualità dell’algoritmo.

Se $\varepsilon=\ln 2$, il fattore massimo è 2. Se un certo intervallo di risultati ha probabilità del 10% con un archivio, nell’archivio adiacente la sua probabilità deve essere compresa fra il 5% e il 20%. **Il parametro limita un rapporto tra probabilità.** Da quel valore non si ricava direttamente la probabilità di identificare una persona.

### Esempio — Pubblicare un conteggio

Nell’indagine, sei persone hanno usato il servizio. La **sensibilità** di un conteggio indica di quanto può cambiare al massimo il risultato esatto tra due archivi adiacenti.

Se ogni persona contribuisce al conteggio al massimo una volta, la sensibilità è 1. Il meccanismo di Laplace pubblica il conteggio esatto più una quantità casuale centrata sullo zero, con parametro di scala

$$
b=\frac{\text{sensibilità}}{\varepsilon}.
$$

Con $\varepsilon=0{,}5$ si ottiene $b=2$. Se in una singola esecuzione il rumore estratto è $+1{,}3$, il valore pubblicato è $7{,}3$. La scala 2 non è un limite massimo all’errore. Valori di rumore maggiori sono possibili.

Il conteggio delle **visite** richiede un ragionamento diverso. Se una persona può effettuare dieci visite, la sua presenza può cambiare il totale di dieci unità. Per proteggere la persona occorre stabilire un limite al contributo individuale e tenerne conto nel calcolo della sensibilità.

### Budget e composizione

Il **budget di privacy** stabilisce un limite alla perdita di privacy ammessa per una serie di elaborazioni. Nella composizione sequenziale di base della privacy differenziale pura, per risultati che riguardano le stesse persone si sommano i parametri delle singole pubblicazioni.

$$
\varepsilon_{\text{totale}} \leq \varepsilon_1 + \varepsilon_2 + \varepsilon_3.
$$

Tre conteggi con parametri 0,3, 0,4 e 0,2 comportano un limite complessivo di 0,9. Con un budget iniziale di 1, il margine residuo secondo questa regola è 0,1.

Ricalcolare una statistica sui dati originali con nuovo rumore e divulgarla di nuovo può consumare altro budget. Creare un grafico o arrotondare un risultato già pubblicato, senza consultare nuovamente i dati riservati, è invece **post-elaborazione** e non comporta un costo aggiuntivo di privacy differenziale.

**Strumento consigliato — [OpenDP](https://docs.opendp.org/en/stable/).** È una libreria per costruire elaborazioni differenzialmente private, utile per approfondire il rapporto fra unità protetta, contributo individuale e rumore. Prima di scegliere i parametri bisogna stabilire se si intende proteggere una persona, una visita o un altro evento.

## 21.5 Calcolo multipartitico sicuro e prove a conoscenza zero

Il **calcolo multipartitico sicuro** (*Secure Multi-Party Computation*, MPC) permette a più soggetti di calcolare insieme una funzione sui rispettivi dati privati. Nei limiti del modello di sicurezza adottato, ciascuno apprende soltanto ciò che è ricavabile dai propri dati e dal risultato che è autorizzato a ricevere.

Tre università vogliono conoscere il numero complessivo di studenti che hanno utilizzato il servizio. Un protocollo MPC può consentire di ottenere il totale senza consegnare a un unico ateneo gli elenchi individuali delle altre sedi.

Occorre valutare anche ciò che il risultato rivela. Se partecipano soltanto due atenei e il totale è 120, l’ateneo che ha contribuito con 80 può dedurre che l’altro ha contribuito con 40. Questa informazione deriva dal totale stesso.

Una **prova a conoscenza zero** (*Zero-Knowledge Proof*, ZKP) permette a un soggetto di dimostrare la verità di un’affermazione senza rivelare ulteriori informazioni sul dato segreto utilizzato per dimostrarla.

Per esempio, il titolare di una credenziale digitale rilasciata da un ente attendibile può dimostrare di aver compiuto 18 anni senza comunicare la data di nascita completa, se il sistema di credenziali supporta questa funzione. Il servizio può comunque riconoscere l’account utilizzato o registrare l’ora della verifica.

| Obiettivo | Tecnica pertinente |
| --- | --- |
| Calcolare un totale tra più organizzazioni senza centralizzare i dati di partenza | MPC |
| Limitare ciò che il totale pubblicato rivela sulla partecipazione individuale | Privacy differenziale |
| Dimostrare un requisito senza esibire tutti gli attributi della credenziale | Prova a conoscenza zero |

Le tecniche possono essere combinate. Gli atenei possono calcolare una statistica mediante MPC e prevedere che il solo risultato reso disponibile all’esterno sia protetto con privacy differenziale.

## 21.6 Privacy by design e privacy by default

L’articolo 25 del GDPR distingue la **protezione dei dati fin dalla progettazione** (*privacy by design*) dalla **protezione dei dati per impostazione predefinita** (*privacy by default*).

La prima interviene sulle scelte che determinano il funzionamento del sistema. La seconda riguarda ciò che accade senza che l’utente o l’operatore debba modificare le impostazioni.

| Fase | Scelta di progettazione | Impostazione predefinita |
| --- | --- | --- |
| Raccolta | Chiedere la fascia d’età se la data di nascita è superflua | Modulo privo di campi identificativi non necessari |
| Conservazione | Separare recapiti e risposte quando serve ricontattare i partecipanti | Accesso alla corrispondenza riservato agli incaricati autorizzati |
| Analisi | Definire in anticipo quali statistiche produrre | Esportazione iniziale dei soli risultati necessari |
| Pubblicazione | Valutare gruppi piccoli, dati ausiliari e pubblicazioni precedenti | Condivisione pubblica dei dati individuali disattivata |
| Fine della ricerca | Stabilire tempi e responsabilità di cancellazione | Scadenze di conservazione applicate automaticamente dove possibile |

## Conclusione — Come scegliere la protezione

Se l’università vuole conoscere soltanto il numero di persone che hanno utilizzato il servizio, può evitare di distribuire un archivio con una riga per studente. Se invece deve studiare l’evoluzione individuale nel tempo, può essere necessario mantenere un collegamento pseudonimo fra più rilevazioni. Le due domande di ricerca richiedono dati e protezioni differenti.

Il metodo seguito nel libro si può riassumere in quattro domande.

1. **Quale informazione deve restare riservata e rispetto a chi?**
2. **Quali dati servono davvero per ottenere il risultato?**
3. **Quali collegamenti restano possibili dopo aver applicato la protezione?**
4. **Che cosa cambia se i dati vengono conservati, combinati o pubblicati di nuovo?**

Una valutazione completa indica sempre il risultato ottenuto e il limite che rimane. Nell’esempio della tabella, eliminare la sede impedisce di dedurre con certezza la risposta di tutti i membri della classe A dai soli dati pubblicati. Il prezzo è la perdita del confronto geografico. È questo il compromesso da discutere prima della pubblicazione.

## Riferimenti essenziali

- [EDPB · Anonimizzazione e pseudonimizzazione](https://www.edpb.europa.eu/topics/ai-and-technology/anonymisation-pseudonymisation_en) e [NIST SP 800-188 · De-Identifying Government Datasets](https://csrc.nist.gov/pubs/sp/800/188/final).
- [ARX · Privacy Models](https://arx.deidentifier.org/overview/privacy-criteria/) — k-anonimato, varianti della ℓ-diversità e t-vicinanza.
- [NIST SP 800-226 · Guidelines for Evaluating Differential Privacy Guarantees](https://www.nist.gov/publications/guidelines-evaluating-differential-privacy-guarantees) e [OpenDP · Documentazione](https://docs.opendp.org/en/stable/).
- [NIST · Privacy-Enhancing Cryptography](https://csrc.nist.gov/projects/pec) e [prove a conoscenza zero](https://csrc.nist.gov/projects/pec/zkproof).
- [EDPB · Linee guida 4/2019 sull’articolo 25 del GDPR](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-42019-article-25-data-protection-design-and_en).
- [Privacy Enhancing Technologies Symposium](https://petsymposium.org/) — Articoli scientifici e atti del convegno.
