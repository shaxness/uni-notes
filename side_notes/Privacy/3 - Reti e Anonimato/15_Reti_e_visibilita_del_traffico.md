# Capitolo 15 — Reti e visibilità del traffico

*Privacy e anonimato su Internet · Parte III — Reti e anonimato*

Quando apri una pagina HTTPS, il provider Internet può osservare l’indirizzo IP a cui ti colleghi. In alcune condizioni può anche leggere il nome del sito. Il percorso della pagina e i termini di ricerca sono invece protetti durante il trasferimento.

Per capire da cosa dipendano queste differenze, seguiremo una richiesta dal browser al server. Useremo un indirizzo fittizio.

```text
https://catalogo.example.org/cerca?q=astronomia#risultati
```

| Componente | Valore | Funzione |
| --- | --- | --- |
| Schema | `https` | Indica al browser di usare HTTP su una connessione protetta |
| Nome dell’host | `catalogo.example.org` | Identifica il servizio da raggiungere |
| Percorso | `/cerca` | Indica la risorsa richiesta al server |
| Query | `q=astronomia` | Contiene il termine di ricerca |
| Frammento | `#risultati` | Indica una sezione o uno stato della pagina gestito dal browser |

**Chi conosce il nome del sito non conosce necessariamente la ricerca effettuata.** Per stabilire quali informazioni siano disponibili a un osservatore occorre distinguere i diversi livelli della comunicazione.

## 15.1 Indirizzi IP pubblici e privati, IPv4, IPv6 e NAT

Un **indirizzo IP** identifica un’interfaccia di rete nel contesto in cui viene utilizzato. I router leggono l’indirizzo di destinazione dei pacchetti per inoltrarli verso la rete corretta.

| Caratteristica | IPv4 | IPv6 |
| --- | --- | --- |
| Lunghezza | 32 bit | 128 bit |
| Esempio riservato alla documentazione | `192.0.2.24` | `2001:db8:1::24` |
| Configurazione domestica comune | Indirizzi privati tradotti dal router | Indirizzi globali assegnati ai dispositivi, spesso affiancati da indirizzi locali |

Un indirizzo **pubblico** può essere instradato su Internet. Un indirizzo **privato IPv4** può essere riutilizzato in reti indipendenti. Due computer in abitazioni diverse possono avere entrambi l’indirizzo `192.168.1.20` senza entrare in conflitto.

Gli intervalli IPv4 riservati alle reti private sono `10.0.0.0/8`, `172.16.0.0/12` e `192.168.0.0/16`. Il numero dopo la barra indica quanti bit iniziali identificano il prefisso di rete. Per esempio, `192.168.0.0/16` comprende gli indirizzi da `192.168.0.0` a `192.168.255.255`.

### Come funziona il NAT

Il **NAT** (*Network Address Translation*) modifica gli indirizzi IP durante il passaggio tra reti. Nei router domestici è comune il **NAPT**, che traduce anche le porte di trasporto. Una porta è un numero che permette di distinguere gli estremi delle comunicazioni TCP o UDP su uno stesso indirizzo.

Supponiamo che due dispositivi aprano contemporaneamente una connessione TCP verso lo stesso server HTTPS sulla porta 443. Il router dispone di un solo IPv4 pubblico. Usiamo valori di esempio.

| Dispositivo | Origine nella rete locale | Origine vista dal server |
| --- | --- | --- |
| Portatile | `192.168.1.20:51000` | `203.0.113.8:62001` |
| Smartphone | `192.168.1.21:51000` | `203.0.113.8:62002` |

Il router conserva le corrispondenze necessarie per riconsegnare le risposte. Il server distingue le due connessioni grazie alle porte, ma il solo IP pubblico non indica quale dispositivo le abbia aperte.

Con il **Carrier-Grade NAT** (CGNAT), anche il provider può condividere un indirizzo pubblico fra più abbonati. Per ricondurre una connessione a una linea possono servire anche porta, protocollo, orario preciso e registri di traduzione. Identificare la linea lascia ancora aperta la questione di chi stesse usando il dispositivo.

### IPv6 e indirizzi temporanei

Con IPv6, il computer può comunicare mediante un indirizzo globale proprio. I sistemi operativi possono generare **indirizzi temporanei** per ridurre la possibilità di riconoscere nel tempo una singola interfaccia. Se il prefisso della rete rimane stabile, più connessioni possono comunque essere associate alla stessa rete.

Un indirizzo globale non implica che chiunque possa aprire una connessione verso il dispositivo. L’accettazione del traffico in ingresso dipende anche dalle regole del firewall e dai servizi in ascolto.

## 15.2 Indirizzo MAC e rete locale

L’**indirizzo MAC** identifica un’interfaccia nelle comunicazioni sul collegamento locale, per esempio Ethernet o Wi-Fi. Nelle reti più comuni è composto da 48 bit, rappresentati da sei coppie di cifre esadecimali, come `02:11:22:33:44:55`.

Quando il portatile invia un pacchetto a un server esterno, lo consegna prima al router della rete locale. Il router estrae il pacchetto IP e lo inoltra usando una nuova intestazione adatta al collegamento successivo. **Il MAC del portatile non attraversa Internet fino al sito visitato.**

La **randomizzazione del MAC** permette di usare un indirizzo alternativo, per esempio diverso per ciascuna rete Wi-Fi. Se il dispositivo conserva lo stesso MAC casuale per una determinata rete, il gestore può riconoscerlo alle connessioni successive su quella rete. La randomizzazione non modifica l’indirizzo IP pubblico osservato dai siti.

### Verifica locale su Debian

I comandi seguenti consultano la configurazione del computer senza richiedere privilegi amministrativi.

```bash
ip -br link
ip -br address
ip route show default
ip -6 route show default
```

- `ip -br link` mostra le interfacce e, dove previsto, i relativi indirizzi MAC.
- `ip -br address` elenca gli indirizzi IPv4 e IPv6 assegnati localmente.
- Gli ultimi due comandi mostrano le rotte predefinite IPv4 e IPv6 della tabella principale.

Su un computer con Docker possono comparire anche interfacce virtuali come `docker0`. La voce `dev` nella rotta predefinita aiuta a individuare l’interfaccia di uscita ordinaria. In presenza di NAT, l’elenco degli indirizzi locali non basta a conoscere l’IPv4 pubblico visto dal sito.

## 15.3 Router, provider Internet, resolver DNS, CDN e sito di destinazione

Per aprire il catalogo dell’esempio, il browser deve ottenere un indirizzo IP per `catalogo.example.org`. Se manca una risposta valida in cache, viene interrogato un **resolver DNS**, un servizio che cerca la risposta per conto del client.

Una volta ottenuto l’indirizzo, il browser invia la richiesta web verso la destinazione. Il resolver ha fornito un’informazione necessaria alla connessione. La pagina web normalmente non passa attraverso di lui.

```mermaid
flowchart TD
    B["Browser"] --> R["Router locale"]
    R --> P["Provider Internet"]
    P -->|"1 · Richiesta del nome"| D["Resolver DNS"]
    D -->|"Risposta con indirizzo IP"| P
    P -->|"2 · Connessione HTTPS"| C["Server della CDN"]
    C -->|"3 · Se occorre recuperare la risorsa"| O["Server di origine"]
```

Lo schema mostra un resolver esterno e un sito che utilizza una CDN. La risposta DNS torna al browser attraverso il provider e il router. Le frecce della connessione web indicano il percorso della richiesta.

Una **CDN** (*Content Delivery Network*) è una rete di server che distribuisce contenuti per conto dei siti. Se una risorsa è già in cache, il nodo della CDN può rispondere direttamente. Altrimenti può richiederla al **server di origine**, che ospita il servizio del titolare del sito.

Se la connessione TLS del browser termina sulla CDN, quest’ultima può leggere la richiesta HTTP, compreso `/cerca?q=astronomia`. L’eventuale collegamento HTTPS tra CDN e origine costituisce una seconda connessione protetta. Il server di origine può ricevere l’indirizzo del visitatore tramite un’intestazione inoltrata dalla CDN.

## 15.4 HTTP, HTTPS, TLS, nomi di dominio, SNI ed ECH

**HTTP** definisce il formato delle richieste e delle risposte web. Quando HTTP viaggia in chiaro, un osservatore lungo il percorso può leggere il nome dell’host, il percorso, la query, le intestazioni e il corpo dei messaggi.

**HTTPS** protegge lo scambio HTTP tramite TLS. Un osservatore passivo esterno alla connessione non può normalmente leggere il percorso, i termini cercati, i cookie o il contenuto della risposta. Il nome dell’host può però comparire anche prima dell’invio della richiesta HTTP.

### SNI ed ECH

Uno stesso indirizzo IP può ospitare più siti. L’estensione **SNI** (*Server Name Indication*) permette al client di indicare il nome del servizio richiesto nel messaggio iniziale di TLS, il *ClientHello*. Il server può così scegliere la configurazione e il certificato appropriati.

In una connessione ordinaria senza ECH, il nome indicato nello SNI è leggibile da un osservatore di rete anche con TLS 1.3. **ECH** (*Encrypted Client Hello*) cifra la parte interna del *ClientHello*, che contiene il nome effettivo del servizio. Resta visibile un messaggio esterno con un nome pubblico che può essere condiviso da più siti.

Perché ECH protegga il nome occorrono un client compatibile, la configurazione del servizio e una negoziazione riuscita. L’indirizzo IP di destinazione resta visibile. Se è dedicato a un solo sito, può essere sufficiente per dedurre la destinazione.

Il frammento `#risultati` del nostro esempio segue una regola diversa. Il browser lo gestisce localmente e lo esclude dalla richiesta HTTP iniziale. Uno script della pagina può comunque leggerlo e trasmetterlo in una richiesta successiva.

## 15.5 DNS tradizionale, DNS over HTTPS e DNS over TLS

La richiesta DNS per il catalogo contiene il nome `catalogo.example.org`. Per risolverlo non occorrono né il percorso `/cerca` né il termine `astronomia`.

| Protocollo | Trasporto abituale | Visibilità sul tratto tra client e resolver |
| --- | --- | --- |
| DNS tradizionale | UDP o TCP, porta 53 | Nome richiesto e risposta leggibili in chiaro |
| DNS over TLS (DoT) | TLS su TCP, porta 853 | Contenuto cifrato. La porta dedicata rende generalmente riconoscibile il servizio DNS |
| DNS over HTTPS (DoH) | HTTPS, normalmente porta 443 | Contenuto cifrato all’interno di richieste HTTPS |

**Il resolver continua a conoscere il nome richiesto** anche quando il collegamento è cifrato. Se il provider Internet gestisce anche il resolver scelto, può conoscere la query in qualità di gestore del servizio DNS.

Il punto in cui inizia la cifratura è altrettanto importante. Se il portatile invia DNS in chiaro al router e soltanto il router usa DoT verso un resolver esterno, la richiesta resta in chiaro sul primo tratto.

### Impostazione consigliata su Firefox

In **Impostazioni → Privacy e sicurezza → DNS su HTTPS**, Firefox permette di scegliere diversi livelli di protezione.

- **Protezione predefinita.** Può usare il resolver di sistema quando il servizio cifrato non è disponibile o quando lo richiedono le condizioni della rete.
- **Protezione massima.** Se la risoluzione sicura non riesce, Firefox mostra un avviso e permette di valutare un’eccezione per il dominio.

La modalità massima è utile se vuoi essere avvisato prima di usare un percorso alternativo. Su reti aziendali o universitarie alcuni nomi interni potrebbero richiedere il resolver locale. L’impostazione di Firefox riguarda le risoluzioni gestite dal browser. Le altre applicazioni possono seguire le impostazioni DNS del sistema operativo.

## 15.6 Contenuto, destinazioni, dimensioni e tempi osservabili lungo il percorso

Riprendiamo la ricerca di «astronomia». Supponiamo che il dispositivo sia integro, il browser contatti direttamente una CDN tramite HTTPS e il provider osservi passivamente il traffico. Consideriamo una nuova connessione con una richiesta DNS effettiva a un resolver esterno, senza VPN o Tor.

| Configurazione | Nome visibile nella richiesta DNS al provider? | Nome effettivo leggibile nello SNI dal provider? | Termine di ricerca leggibile dal provider? |
| --- | --- | --- | --- |
| DNS in chiaro e TLS senza ECH | Sì | Sì | No |
| DNS cifrato e TLS senza ECH | No | Sì | No |
| DNS in chiaro e TLS con ECH riuscito | Sì | No | No |
| DNS cifrato e TLS con ECH riuscito | No | No | No |

Nell’ultima riga il provider vede ancora l’IP di destinazione, il nome pubblico esterno di ECH, gli orari, la direzione e le dimensioni dei pacchetti. Il nome effettivo potrebbe essere deducibile da questi elementi. La tabella distingue la **lettura diretta** di un campo dalla possibilità di **inferirne** il valore.

### Che cosa vede ciascun soggetto?

| Osservatore | Informazioni disponibili nell’ultima configurazione |
| --- | --- |
| Router della rete domestica | Interfaccia locale, IP privato, destinazioni IP, tempi e volumi |
| Provider Internet | Connessione dell’abbonato, IP del resolver e della CDN, tempi e volumi |
| Resolver DNS esterno | Nome richiesto e IP da cui riceve la richiesta |
| CDN che termina TLS | IP di provenienza, nome del sito, percorso, query e cookie inviati |
| Server di origine | Informazioni inoltrate dalla CDN per le richieste che lo raggiungono |

Una risposta di grandi dimensioni può suggerire il trasferimento di un video o di un archivio. La dimensione, da sola, non identifica il file. Compressione, cache e richieste simultanee modificano il traffico osservabile.

**Strumento utile — [Monitor di rete di Firefox](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/index.html).** Su Debian premi `Ctrl + Maiusc + E`, apri una pagina pubblica e seleziona una richiesta. Puoi confrontare il dominio, il percorso, le intestazioni e le dimensioni trasferite. Il browser mostra il contenuto perché è uno degli estremi della connessione TLS. Il pannello rappresenta ciò che conosce il browser, non la vista del provider. Evita di condividere esportazioni o schermate contenenti cookie e credenziali.

## Ripasso — Quale informazione protegge ogni meccanismo?

| Meccanismo | Effetto principale | Informazione che può restare visibile |
| --- | --- | --- |
| Randomizzazione del MAC | Riduce il riuso dello stesso identificatore locale | IP pubblico |
| NAT | Traduce gli indirizzi e può condividere un IPv4 pubblico | Destinazioni e connessioni osservabili dal router |
| HTTPS | Protegge il contenuto HTTP lungo il percorso | IP e, senza ECH, nome nello SNI |
| DoH o DoT | Protegge la query nel tratto cifrato verso il resolver | Nome richiesto al resolver |
| ECH | Protegge il nome effettivo nel ClientHello interno | IP, nome esterno ed eventuale DNS in chiaro |

## Riferimenti essenziali

- IETF — [Indirizzi IPv4 privati](https://www.rfc-editor.org/rfc/rfc1918.html), [NAT e NAPT](https://www.rfc-editor.org/rfc/rfc3022.html), [spazio condiviso per CGNAT](https://www.rfc-editor.org/rfc/rfc6598.html) e [indirizzi IPv6 temporanei](https://www.rfc-editor.org/rfc/rfc8981.html).
- [RFC 9724 · Randomizzazione degli indirizzi MAC](https://www.rfc-editor.org/rfc/rfc9724.html) e [Debian · ip route](https://manpages.debian.org/trixie/iproute2/ip-route.8.en.html).
- [Cloudflare · Connessioni TLS tra browser, CDN e origine](https://developers.cloudflare.com/ssl/get-started/) e [MDN · Frammento di un URI](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment).
- IETF — [SNI](https://www.rfc-editor.org/rfc/rfc6066.html#section-3), [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) ed [Encrypted Client Hello](https://www.rfc-editor.org/rfc/rfc9849.html).
- IETF — [Privacy del DNS](https://www.rfc-editor.org/rfc/rfc9076.html), [DNS over TLS](https://www.rfc-editor.org/rfc/rfc7858.html) e [DNS over HTTPS](https://www.rfc-editor.org/rfc/rfc8484.html).
- [Privacy Guides · Panoramica DNS](https://www.privacyguides.org/it/advanced/dns-overview/) e [Mozilla · Livelli di protezione DNS su HTTPS](https://support.mozilla.org/it/kb/configurare-livelli-protezione-dns-su-https-firefox).
