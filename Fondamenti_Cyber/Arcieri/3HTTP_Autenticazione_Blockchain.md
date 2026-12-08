### Il protocollo HTTP

Saliamo di livello rispetto a quanto visto nelle lezioni precedenti: dal TCP/IP passiamo al protocollo **HTTP (Hypertext Transfer Protocol)**, che opera a livello applicativo.

La caratteristica fondamentale di HTTP è che si tratta di un **protocollo stateless**, i.e. ogni richiesta può essere trattata indipendentemente dalle precedenti. Il server non deve necessariamente ricordare la storia delle interazioni con il client per poter elaborare una nuova richiesta.

Questo paradigma ha contribuito alla scalabilità dei sistemi web: se il server non deve mantenere informazioni temporanee per ogni client anche tra una richiesta e l'altra --> si riduce la quantità di risorse necessarie per gestire un elevato numero di utenti.

*Attenzione*: HTTP è stateless, ma ciò non significa che TCP lo sia, né che un'applicazione web non possa mantenere uno stato. Inoltre HTTP è un protocollo, mentre **REST** è uno stile architetturale che impone, tra gli altri, il vincolo di interazioni stateless.

HTTP nasce per consentire la distribuzione e la consultazione di risorse, ad es. documenti scientifici. Si può osservare un'analogia tra alcuni metodi HTTP e le operazioni **CRUD** (*Create, Read, Update, Delete*) delle basi di dati:

| Operazione CRUD | Metodo HTTP | Significato indicativo |
|---|---|---|
| Create | POST | Invio di dati, eventualmente per creare una risorsa |
| Read | GET | Recupero di una rappresentazione della risorsa |
| Update | PUT | Creazione o sostituzione della risorsa all'URI indicato |
| Delete | DELETE | Richiesta di rimozione della risorsa |

La corrispondenza non è rigorosa: ad es. POST può anche richiedere l'esecuzione di un'operazione, senza creare necessariamente una nuova risorsa.

Una **risorsa** è identificata da una URI. Il path `/pregiata` può corrispondere a un file presente nella document root del web server (che non coincide necessariamente con la root del file system), ma anche a un'applicazione associata a quel path, che genera dinamicamente la risposta.

---

### Autenticazione in ambiente HTTP: il login

Supponiamo di avere un browser $BR$ e un web server $WS$ che mette a disposizione sia risorse pubbliche, sia risorse **privilegiate**, per le quali è necessario autenticarsi ed essere autorizzati all'accesso.

Il browser invia una richiesta `GET /pregiata`. Il server si accorge che il client non ha fornito le informazioni necessarie per accedere alla risorsa --> gli restituisce una form per inserire username e password.

Una volta compilata la form, il browser invia le credenziali al server, normalmente attraverso una richiesta POST, ad es. `POST /login`, nella cui parte dati troviamo `username=alfa&password=beta`.

Il web server verifica la validità delle credenziali. Supponiamo siano corrette: come fa il server a sapere quale risorsa era stata richiesta inizialmente dal browser? E soprattutto come fa, alla prossima richiesta, a sapere che l'utente si è già autenticato?

Se trattasse ciascuna richiesta senza informazioni aggiuntive, il server non sarebbe in grado di associare il nuovo GET al precedente login --> chiederebbe nuovamente username e password.

Si pongono quindi due problemi distinti:
- mantenere l'informazione relativa alla risorsa originariamente richiesta;
- fornire al browser un testimone dell'avvenuta autenticazione, da presentare nelle richieste successive.

#### Il campo hidden della form HTML

Per risolvere il primo problema, possiamo appoggiare l'informazione relativa alla pagina richiesta direttamente sul browser.

Quando il server genera la form di login, può inserire al suo interno, oltre ai campi per username e password, un campo di tipo `hidden` che contiene il path originario:

```html
<form method="POST" action="/login">
    <input type="text" name="username">
    <input type="password" name="password">
    <input type="hidden" name="resource" value="/pregiata">
    <button type="submit">Login</button>
</form>
```

Il campo hidden non viene normalmente mostrato all'utente, ma viene inviato insieme agli altri dati della form. Quindi alla ricezione del POST il server dispone sia delle credenziali sia dell'informazione relativa alla risorsa desiderata, senza aver dovuto conservare quest'ultima in memoria tra le due richieste.

*Nota di sicurezza*: hidden non significa segreto o non modificabile! Il server deve validare il valore ricevuto e verificare che l'utente sia autorizzato alla risorsa. Le credenziali devono essere trasmesse mediante HTTPS, non nella query string di una GET.

#### Session ID e cookie

Il secondo problema viene risolto fornendo al browser un **Session ID (SID)**, i.e. un identificatore o token che permette di associare le richieste successive all'autenticazione già avvenuta.

Uno degli strumenti tecnici utilizzati per trasportare il SID è il **cookie**. Il server, dopo aver verificato le credenziali, inserisce nella risposta HTTP un header di questo tipo:

```http
Set-Cookie: SID=<valore>; Path=/; Secure; HttpOnly; SameSite=Lax
```

Il browser memorizza il cookie e lo invia automaticamente nelle successive richieste compatibili con il suo ambito, tramite l'header:

```http
Cookie: SID=<valore>
```

Il server può quindi validare il SID senza chiedere nuovamente le credenziali.

<img src="imgs/3_1.png" alt="Login e cookie" width="600"/>

Nello schema, seguendo la numerazione della lavagna:
1. Il browser richiede `/pregiata`.
2. WS restituisce la form di login, con il riferimento alla risorsa in un campo hidden.
3. Il browser invia username, password e risorsa richiesta tramite POST.
4. WS verifica le credenziali e l'autorizzazione, e genera il SID.
5. WS restituisce la risorsa e l'header `Set-Cookie` (nel modello semplificato della lezione).
6. Nelle richieste successive il browser presenta il cookie al server.

La risorsa può anche essere restituita mediante un redirect dopo il POST, anziché direttamente nella risposta al login.

Distinguiamo due tipi di cookie:
- **cookie di sessione**: non hanno un attributo di scadenza persistente e normalmente cessano di essere validi lato browser alla fine della sessione di navigazione;
- **cookie persistenti**: hanno una durata stabilita mediante `Expires` o `Max-Age` e possono sopravvivere alla chiusura del browser.

Il professore osserva che mantenere i dati temporaneamente può ridurre l'esposizione su disco. Non è però garantito che un cookie di sessione resti esclusivamente in RAM: il comportamento dipende dal browser e dalle funzionalità di ripristino della sessione. Anche un token in memoria può essere sottratto da un sistema compromesso.

L'invio del cookie dipende da dominio, path e attributi di sicurezza, non dall'identità esatta della URL che lo ha originariamente generato.

---

#### Come costruire il token?

Un primo tentativo potrebbe consistere nell'inserire nel cookie semplicemente lo username. Chiaramente non è sufficiente: un attaccante potrebbe costruire un cookie contenente lo username di un altro utente --> **impersonificazione**.

Una soluzione comune consiste nel generare un SID casuale e mantenere lato server una tabella che associa $SID \Rightarrow informazioni_{sessione}$.

Nella lezione si vuole però studiare un modello nel quale il server non deve mantenere una tabella delle sessioni attive. Ciò riduce il rischio di esaurimento delle risorse dovuto alla creazione di un elevato numero di sessioni (problema di **disponibilità**, possibile DoS).

L'idea è allora quella di costruire un token autocontenuto, contenente almeno:
- **username** (o un identificatore dell'utente);
- **data di scadenza** assoluta, affinché il server possa verificare autonomamente se il token è ancora valido;
- un valore **random**, per differenziare token emessi in momenti diversi anche per lo stesso utente.

Il professore propone di proteggere queste informazioni mediante AES, utilizzando una chiave segreta nota solo al server. Indichiamo il contenuto con:

$$M = username\ ||\ scadenza\ ||\ random$$

<img src="imgs/3_2.png" alt="Struttura del token" width="500"/>

Il browser non deve conoscere la chiave né decifrare il token: deve semplicemente conservarlo e ripresentarlo. Quando WS riceve il token, ne verifica l'autenticità, recupera le informazioni e controlla la scadenza.

**Precisazione crittografica**: AES (*Advanced Encryption Standard*) è un cifrario a blocchi simmetrico, non fornisce da solo autenticità o integrità. Un CRC non è una protezione contro modifiche intenzionali. Per realizzare correttamente l'idea della lezione si può utilizzare una modalità di cifratura autenticata (**AEAD**, ad es. AES-GCM), con nonce gestito correttamente e tag di autenticazione:

$$ (C,T) = \operatorname{AEAD.Enc}_K(N,M) $$

Il token trasporta nonce $N$, ciphertext $C$ e tag $T$. Il server accetta il contenuto solo se la verifica crittografica ha successo e la scadenza è valida. Se non serve confidenzialità, è anche possibile autenticare i dati con un MAC o una firma digitale.

*Attenzione*: anche se un attaccante non riesce a falsificare il token, potrebbe riutilizzarne uno autentico sottratto a un utente (**replay/session hijacking**). La presenza di un valore casuale non impedisce da sola il replay.

La gestione stateless ha quindi un trade-off: ad es. il logout può eliminare il cookie dal browser, ma un token rubato potrebbe restare valido fino alla scadenza, a meno di introdurre meccanismi di revoca o altre verifiche lato server. Il modello stateful con tabella delle sessioni non è intrinsecamente insicuro: richiede però una gestione adeguata delle risorse.

---

### Identità federata e IAM (Identity and Access Management)

Nel modello appena visto è il web server stesso a verificare username e password. Possiamo però immaginare un'architettura nella quale la gestione delle identità è delegata a un sistema esterno, che indichiamo con **IAM**.

L'idea dell'**identità federata** è che un servizio possa fidarsi dell'identità attestata da un altro soggetto, senza dover necessariamente gestire direttamente le credenziali dell'utente. Pensiamo ad es. alla possibilità di accedere a un sito utilizzando un account Google.

Abbiamo quindi tre attori:
- **BR**, il browser;
- **WS**, il web server che offre la risorsa privilegiata;
- **IAM**, il sistema esterno che autentica l'utente e produce un'attestazione dell'identità.

Sorge subito un problema: se BR chiede `/pregiata` a WS, come fa WS a far sì che il browser si rivolga all'IAM? E come si fa poi a tornare alla risorsa originaria?

#### HTTP Redirect e passaggio dei parametri

HTTP prevede una classe di risposte **3xx** relativa, tra le altre cose, ai reindirizzamenti. Nel nostro esempio utilizziamo `302 Found` e l'header `Location` per indicare al browser la destinazione successiva.

```http
HTTP/1.1 302 Found
Location: https://iam.example/login?from=https%3A%2F%2Fweb.example%2Fpregiata
```

Il browser segue normalmente il redirect senza richiedere un intervento esplicito dell'utente. Nota come non è WS che inoltra direttamente la richiesta HTTP all'IAM: è il **browser** a effettuare la nuova richiesta.

I parametri possono essere trasmessi nel body della richiesta oppure nella **query string** della URL: dopo `?` si possono inserire coppie chiave-valore, separate da `&`, ad es. `?from=...&token=...`.

Per inserire una URL all'interno di un parametro si può utilizzare il **percent-encoding**, i.e. la rappresentazione dei byte mediante `%` seguito da due cifre esadecimali (ad es. `:` diventa `%3A`, `/` diventa `%2F` quando codificati come parte del valore). Non è una cifratura!

#### Funzionamento dell'autenticazione federata

<img src="imgs/3_3.png" alt="Identità federata IAM" width="700"/>

Seguendo lo schema del professore alla lavagna:

1. BR invia a WS una richiesta `GET /pregiata`.
2. WS restituisce `302 Found` con `Location` verso IAM, includendo il parametro relativo alla risorsa originaria (`from`).
3. BR segue il redirect e invia una GET a IAM, trasportando `from`.
4. IAM restituisce la form di login, mantenendo `from` in un campo hidden.
5. BR invia le credenziali e il riferimento alla risorsa tramite POST. IAM verifica le credenziali.
6. Se l'autenticazione ha successo, IAM genera un token e restituisce un nuovo redirect verso WS, includendo il token nella URL, nel modello didattico mostrato a lezione.
7. BR segue il redirect e richiede a WS `/pregiata?token=...`.
8. WS valida il token ricevuto e costruisce il proprio cookie di sessione.
9. WS restituisce la risorsa richiesta e `Set-Cookie: SID=...`.

Perché IAM non può semplicemente fornire al browser il cookie di WS? Perché il browser applica regole di ambito ai cookie: un server non può impostare arbitrariamente un cookie per un dominio estraneo. Nell'esempio IAM e WS appartengono a domini distinti --> è necessario trasferire a WS un'attestazione verificabile, affinché sia WS a creare il proprio cookie.

Il passaggio 8 può essere realizzato, secondo i due modelli descritti a lezione, in due modi:
- WS contatta direttamente IAM per verificare il token e ottenere le informazioni dell'utente; il professore ipotizza un timeout breve (ad es. 3 secondi), non un limite imposto dal protocollo HTTP;
- WS verifica localmente il token in base a un accordo crittografico con IAM, ad es. mediante una chiave condivisa e cifratura autenticata. Un'altra possibilità è verificare una firma prodotta da IAM mediante la sua chiave privata.

<img src="imgs/3_4.png" alt="Modalità di validazione del token" width="650"/>

Il browser ha quindi un ruolo attivo: conserva e trasporta informazioni tra i diversi attori. Nel modello mostrato ogni scambio HTTP è costituito da richiesta e risposta; gli eventuali scambi server-to-server sono transazioni ulteriori, non un inoltro implicito da parte del browser.

#### Considerazioni sulla sicurezza

Lo schema alla lavagna è un modello didattico, non la specifica di un protocollo standard. In una realizzazione effettiva bisogna considerare diverse superfici di attacco:
- **Parametro from** --> se non validato può causare un open redirect; le destinazioni ammesse devono essere controllate.
- **Token nella URL** --> può essere esposto tramite log, cronologia o altri meccanismi; è preferibile trasferire un codice temporaneo monouso, da scambiare sul canale server-to-server.
- **Token contraffatti o riutilizzati** --> verifica crittografica, scadenza, destinatario previsto e associazione alla corretta richiesta di autenticazione.
- **Cookie di sessione** --> protezione con HTTPS, `Secure`, `HttpOnly`, `SameSite` appropriato e durata limitata. Queste misure non sostituiscono le verifiche di autorizzazione.

Il professore cita anche **OAuth**, che viene comunemente associato alle funzionalità di accesso tramite account esterni. Più precisamente, OAuth 2.0 è un framework di autorizzazione delegata, mentre **OpenID Connect (OIDC)** aggiunge un livello di autenticazione sopra OAuth 2.0. Non bisogna identificare automaticamente il diagramma semplificato della lezione con un flusso OAuth/OIDC completo.

---

### Introduzione alle blockchain

La seconda parte della lezione introduce la tecnologia che verrà utilizzata per il progetto: una blockchain permissioned, in particolare **Hyperledger Fabric**.

Una **blockchain** è una struttura dati distribuita nella quale le informazioni vengono organizzate in blocchi collegati crittograficamente. Possiamo pensare a un **ledger** (libro mastro) nel quale vengono registrate le transazioni, seguendo una logica append-only: le nuove registrazioni vengono aggiunte senza sovrascrivere la storia precedente.

<img src="imgs/3_5.png" alt="Ledger e collegamento tra blocchi" width="650"/>

Ogni blocco contiene un riferimento crittografico al precedente. Se venisse alterato un blocco, cambierebbe il suo hash e i riferimenti successivi non sarebbero più coerenti. La resistenza alla manomissione non dipende però dal solo hash, ma anche dalle regole di consenso, dalla distribuzione del ledger e dalle ipotesi di sicurezza del sistema.

#### Permissionless vs Permissioned

| Blockchain permissionless | Blockchain permissioned |
|---|---|
| Partecipazione aperta secondo le regole del protocollo | Partecipazione soggetta ad autorizzazione |
| Non richiede in generale un'identità anagrafica per generare una chiave | Identità dei partecipanti riconosciute dal sistema |
| Es. Bitcoin, Ethereum pubblico | Es. Hyperledger Fabric |

In una blockchain permissioned si possono identificare i soggetti che partecipano al sistema attraverso certificati e altri meccanismi di gestione delle identità. Ciò permette di definire quali attori siano autorizzati a compiere determinate operazioni.

#### Wallet e identità in Bitcoin

Il professore si sofferma sul problema dell'anonimato in Bitcoin. Un wallet gestisce materiale crittografico associato a una o più chiavi, da cui si ricavano gli indirizzi utilizzati per ricevere fondi.

In un sistema a chiave pubblica, dalla chiave privata si può derivare la chiave pubblica, mentre ricavare la privata dalla pubblica deve essere computazionalmente impraticabile:

$$sk \longrightarrow pk \longrightarrow indirizzo$$

<img src="imgs/3_6.png" alt="Chiavi e indirizzo" width="500"/>

Generare un nuovo indirizzo non richiede necessariamente di comunicare il proprio nome a un'autorità centrale. È però più corretto parlare di **pseudonimato**, non di anonimato garantito: le transazioni sono pubbliche, possono essere correlate tra loro e associate a identità reali ad es. tramite exchange o altre informazioni esterne.

*Precisazioni*: non è la maggiore lunghezza della chiave privata a rendere difficile invertirne la derivazione, ma il problema matematico sottostante (in Bitcoin, il logaritmo discreto su curve ellittiche). Gli indirizzi non consentono necessariamente di ricostruire direttamente la chiave pubblica. Bitcoin utilizza SHA-256 in importanti meccanismi di hashing, mentre Ethereum utilizza Keccak-256. Nessuno dei due hash rende automaticamente l'intero sistema immune agli attacchi quantistici, soprattutto per quanto riguarda le firme digitali.

#### Smart contract

Uno **smart contract** è un programma che definisce regole per eseguire operazioni sul sistema distribuito e aggiornare lo stato secondo la logica prevista.

Mentre nell'esempio di una criptovaluta ci interessa soprattutto registrare trasferimenti di valore, nel caso del progetto vogliamo utilizzare gli smart contract per registrare eventi e operazioni relative a una filiera, garantendo la possibilità di ricostruirne la storia.

In Hyperledger Fabric la logica applicativa viene normalmente implementata mediante **chaincode**, che contiene gli smart contract. Non è necessario introdurre una criptovaluta nativa per poter registrare transazioni sul ledger.

#### Hyperledger Fabric

Il professore propone di utilizzare Fabric per realizzare una blockchain permissioned nell'ambiente di laboratorio. Il sistema verrà eseguito tramite Docker e, per l'esercitazione, si prevede di attivare tre nodi sulla stessa macchina.

Le identità e le autorizzazioni dei partecipanti permettono di stabilire chi può invocare determinate operazioni. Anche i componenti della rete dispongono di identità; non significa però che i certificati riguardino esclusivamente i nodi: anche le applicazioni client e gli utenti possono avere identità proprie.

La scelta di tre nodi è una configurazione didattica, non un requisito universale di tutte le blockchain permissioned né una garanzia di tolleranza ai guasti fisici se sono ospitati dalla stessa macchina.

#### Esempio applicativo: certificazione di una filiera

Supponiamo di avere diversi produttori di frutta, distributori e negozi. Ogni partecipante può registrare nella blockchain gli eventi che lo riguardano, nei limiti delle autorizzazioni stabilite:
- il produttore registra la produzione di 500 kg di pere e la consegna al distributore;
- il distributore registra la ricezione del lotto e le successive consegne;
- i negozi registrano i prodotti ricevuti.

<img src="imgs/3_7.png" alt="Tracciabilità della filiera" width="650"/>

Il vantaggio è che si può ricostruire la storia del lotto, verificare quali soggetti hanno registrato le operazioni e confrontare le quantità dichiarate dai diversi partecipanti.

Un secondo esempio fatto a lezione riguarda la filiera dei diamanti: dall'estrazione, passando per il taglio, fino alla commercializzazione. Il ledger registra i passaggi della pietra e le trasformazioni dichiarate, consentendo di individuare incoerenze nella storia registrata.

**Limite importante**: la blockchain protegge la storia dei dati registrati secondo le ipotesi del sistema, ma non garantisce da sola che i dati immessi corrispondano alla realtà fisica. Servono controlli sulla provenienza dei dati e sul collegamento tra bene fisico e identità digitale.

#### Blockchain e database distribuito

Nella lezione si confrontano una blockchain, nella quale più partecipanti mantengono copie della storia delle transazioni, e un database distribuito con dati partizionati tra nodi distinti.

<img src="imgs/3_8.png" alt="Replicazione e partizionamento" width="650"/>

Le differenze importanti sono la gestione condivisa delle modifiche, la possibilità di verificare la storia e la distribuzione della fiducia. Non è però corretto assumere che ogni database distribuito sia necessariamente partizionato o che ogni nodo di qualsiasi blockchain conservi tutto: esistono database replicati, nodi blockchain leggeri e, in Fabric, ledger distinti per canale.

La replicazione comporta costi in termini di memoria, spazio su disco, comunicazione e sincronizzazione. Per questo la scelta di una blockchain deve essere motivata dalle esigenze applicative.

#### Certificati digitali: breve digressione

Il professore cita Let's Encrypt come esempio di autorità di certificazione che consente di ottenere certificati TLS gratuiti mediante una procedura automatizzabile. Una delle modalità di verifica del controllo del dominio consiste nel rendere disponibile un valore di challenge in un percorso HTTP prestabilito. Il certificato attesta il controllo del dominio secondo le verifiche effettuate, non necessariamente l'identità anagrafica del suo proprietario. I certificati hanno durata limitata e devono essere rinnovati.

---

### Indicazioni per il laboratorio e il progetto

Il progetto prevede l'utilizzo di Docker, sia per il WAF (Web Application Firewall) sia per la rete Fabric. 

Alcuni esempi di progetto citati:
- registrazione degli eventi e degli alert di sicurezza su blockchain, per rendere verificabile la storia degli eventi;
- certificazione dei contributi e delle modifiche a un articolo di ricerca;
- certificazione di una filiera, anche semplice, mostrando contemporaneamente le difese adottate.

---
