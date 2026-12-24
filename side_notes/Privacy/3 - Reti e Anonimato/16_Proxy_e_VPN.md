# Capitolo 16 — Proxy e VPN

*Privacy e anonimato su Internet · Parte III — Reti e anonimato*

Un **proxy** è un intermediario al quale un’applicazione affida una richiesta o una connessione. Una **VPN** (*Virtual Private Network*) crea una rete privata virtuale attraverso una rete esistente. Nelle VPN di accesso remoto, il dispositivo stabilisce un tunnel cifrato verso un gateway, cioè il nodo che lo collega alla rete di destinazione.

La differenza pratica riguarda **chi decide il percorso del traffico**. Con un proxy configurato in Firefox è il browser a contattare l’intermediario. Con una VPN di sistema, le regole di rete possono instradare nel tunnel anche le connessioni di programmi che ignorano l’esistenza della VPN.

## 16.1 Proxy HTTP, SOCKS e tunnel VPN

Riprendiamo l’indirizzo del capitolo precedente.

```text
https://catalogo.example.org/cerca?q=astronomia#risultati
```

Per confrontare le tecnologie, supponiamo che il browser verifichi correttamente il certificato del sito e che nessun intermediario aziendale decifri la connessione HTTPS per ispezionarla.

### Proxy HTTP e metodo CONNECT

Per una pagina HTTP in chiaro, il browser può inviare la richiesta al proxy, che la legge e la inoltra al server. Per raggiungere un sito HTTPS tramite un proxy HTTP, il browser usa normalmente il metodo **CONNECT**.

1. Il browser chiede al proxy di aprire una connessione verso `catalogo.example.org:443`.
2. Il proxy apre la connessione e conferma che il tunnel è disponibile.
3. Il browser negozia TLS con il server del catalogo attraverso il tunnel. La richiesta contenente `/cerca?q=astronomia` viaggia all’interno di TLS.

Il proxy conosce il nome richiesto nel primo passaggio, ma non può leggere il termine di ricerca protetto da HTTPS. Se anche il collegamento tra browser e proxy usa TLS, la richiesta CONNECT è protetta dagli osservatori di quel primo tratto.

**HTTPS verso il sito e TLS verso il proxy proteggono due tratti diversi.** Un proxy HTTP raggiunto in chiaro può trasportare una sessione HTTPS sicura, lasciando però leggibile sulla rete locale il nome contenuto nella richiesta CONNECT.

### Proxy SOCKS

**SOCKS5** permette a un’applicazione di chiedere a un intermediario di stabilire una connessione senza dover interpretare il protocollo applicativo. Può gestire connessioni TCP e, se client e server lo supportano, inoltrare datagrammi UDP.

L’applicazione può fornire al proxy un indirizzo IP già risolto oppure un nome di dominio. Nel primo caso la risoluzione DNS è avvenuta prima della richiesta al proxy. Nel secondo può occuparsene il proxy. La scelta determina chi riceve la query DNS.

SOCKS5, da solo, non garantisce la cifratura del traffico. Se l’applicazione usa HTTPS, il contenuto web resta protetto da HTTPS.

### Tunnel VPN

Una VPN come **WireGuard** trasporta pacchetti IP all’interno di altri pacchetti. Questo meccanismo si chiama *incapsulamento*.

| Elemento | Destinazione nell’esempio | Visibilità sul tratto tra computer e gateway VPN |
| --- | --- | --- |
| Pacchetto esterno | Server VPN | L’indirizzo del server VPN è visibile |
| Pacchetto interno | Server del catalogo | L’indirizzo del catalogo è protetto dal tunnel |
| Richiesta HTTPS | Risorsa `/cerca?q=astronomia` | Il contenuto è protetto anche da TLS |

Il gateway rimuove la protezione del tunnel VPN e inoltra il pacchetto interno. La cifratura HTTPS continua fino al server che termina TLS. Se il sito usasse HTTP in chiaro, il contenuto sarebbe invece leggibile dopo l’uscita dal tunnel.

## 16.2 Copertura per applicazione e per dispositivo

Il punto in cui si configura l’intermediario determina quali programmi possono utilizzarlo. La copertura effettiva dipende inoltre dalle eccezioni e dalle regole di instradamento.

| Configurazione | Traffico normalmente interessato | Che cosa verificare |
| --- | --- | --- |
| Proxy nelle impostazioni di Firefox | Richieste del browser compatibili con il proxy | DNS, eccezioni e comunicazioni WebRTC |
| Proxy nelle impostazioni del desktop | Applicazioni che rispettano quelle preferenze | Programmi con impostazioni di rete proprie |
| VPN sul computer | Pacchetti selezionati dalle regole di rete del sistema | IPv4, IPv6, DNS, reti virtuali ed esclusioni |
| VPN sul router | Traffico dei dispositivi che il router inoltra nel tunnel | Quali dispositivi e reti sono inclusi |

Su Firefox puoi consultare **Impostazioni → Generale → Impostazioni di rete**. Il campo *Nessun proxy per* elenca le destinazioni escluse. Se il browser usa un proxy, un download avviato separatamente dal terminale può comunque seguire la connessione ordinaria.

### Esempio — VPN universitaria e VPN commerciale

Una VPN universitaria può assegnare al computer una rotta dedicata alla biblioteca digitale e alle risorse dell’ateneo. La navigazione verso gli altri siti può continuare attraverso il provider domestico. In questa configurazione è normale che un sito pubblico mostri lo stesso IP di prima.

Una VPN commerciale configurata come uscita Internet completa inoltra invece il traffico pubblico attraverso il gateway del gestore. Di norma il sito vede l’IP di uscita della VPN. **La dicitura “VPN connessa” conferma l’esistenza del collegamento. Per sapere quali destinazioni lo usano occorre esaminare le rotte.**

## 16.3 Fiducia nel gestore, registri e giurisdizione

Una VPN cambia la distribuzione delle informazioni tra gli osservatori. Consideriamo una VPN commerciale con instradamento completo, DNS nel tunnel, nessuna eccezione e navigazione HTTPS.

| Osservatore | Informazioni normalmente osservabili |
| --- | --- |
| Gestore del Wi-Fi e provider Internet | IP del server VPN, durata della connessione, direzione e volume del traffico |
| Gestore VPN | IP di provenienza del client, destinazioni IP in uscita, orari e volumi. Può conoscere anche i domini tramite DNS o SNI |
| Resolver DNS | Nomi richiesti e indirizzo da cui riceve le query |
| Sito o CDN che termina HTTPS | IP di uscita della VPN, percorso, query, cookie e dati dell’account |

Il gestore VPN ha la capacità tecnica di osservare alcuni dati mentre inoltra il traffico. **Osservare un dato durante il transito e conservarlo in un registro sono operazioni diverse.** Una dichiarazione *no-log* va letta verificando a quali dati si riferisce.

### Come valutare un servizio VPN

- **Registri di attività.** Il gestore conserva destinazioni, richieste DNS o cronologie di navigazione?
- **Registri di connessione.** Conserva IP di origine, orari, durata, quantità di dati o identificativi di sessione? Per quanto tempo?
- **Dati amministrativi.** Quali informazioni restano associate all’account, ai pagamenti e alle richieste di assistenza?
- **Verifiche indipendenti.** Quali sistemi ha esaminato il revisore? Quando? Il rapporto completo è disponibile?
- **Giurisdizione.** Quale società offre il servizio, dove opera e quali soggetti gestiscono l’infrastruttura?

Un audit dell’applicazione desktop può documentare la qualità del software senza esaminare i registri dei server. Anche il Paese selezionato nell’app indica la località di uscita dichiarata dal servizio e, da solo, non identifica la giurisdizione della società.

## 16.4 Split tunneling, interruzione del tunnel e kill switch

Il **full tunnel** instrada attraverso la VPN il traffico previsto dalla configurazione completa, salvo le eccezioni necessarie, come il collegamento al gateway VPN. Lo **split tunneling** divide il traffico tra il tunnel e la connessione ordinaria secondo regole basate, per esempio, su reti di destinazione o applicazioni.

Un computer può usare il tunnel per raggiungere la rete dell’università e mantenere una connessione diretta alla stampante domestica. Questa eccezione è intenzionale. Si parla invece di **perdita di traffico** (*leak*) quando una comunicazione che si intendeva proteggere percorre una via esterna al tunnel.

### Che cosa succede se cade la VPN?

Se viene meno una rotta VPN, il sistema può tornare a usare la connessione ordinaria. Un’app che tenta automaticamente di riconnettersi potrebbe allora presentare al sito l’IP della linea domestica.

Un **kill switch** applica regole che bloccano il traffico interessato quando il tunnel non è disponibile. Il comportamento cambia tra applicazioni e modalità.

| Evento | Protezione contro la caduta imprevista | Blocco persistente fuori dal tunnel |
| --- | --- | --- |
| Interruzione improvvisa | Blocca il traffico previsto durante la riconnessione | Mantiene il blocco |
| Disconnessione volontaria | Può consentire la navigazione ordinaria | Mantiene il blocco finché la funzione resta attiva |
| Riavvio prima della connessione VPN | Dipende dall’implementazione | Se configurato per persistere, impedisce la navigazione ordinaria |

**VPN consigliata**: Mullvad VPN. Trasparente rispetto alle capacità tecniche e finalità aziendali, senza esaltazioni simil NordVPN. 

## 16.5 Esposizione di IP, DNS, IPv6 e WebRTC

Una verifica utile parte dal risultato atteso. Per una VPN aziendale con instradamento selettivo e una VPN commerciale a tunnel completo i risultati corretti possono essere diversi.

| Controllo | Possibile anomalia in una VPN a tunnel completo | Come interpretarla |
| --- | --- | --- |
| IPv4 pubblico | Il sito vede ancora l’IPv4 della linea domestica | La connessione del browser potrebbe essere esclusa dal tunnel |
| IPv6 pubblico | Il sito vede l’IPv6 della rete domestica mentre IPv4 passa dalla VPN | Le due famiglie di indirizzi possono seguire rotte diverse |
| DNS | Compare un resolver inatteso | Controllare le impostazioni del browser, del sistema e della VPN |
| WebRTC | Compare un IP pubblico della linea domestica durante la prova | Una comunicazione in tempo reale potrebbe usare un percorso diretto |

**Un resolver diverso da quello della VPN non dimostra da solo una perdita DNS.** Firefox può usare DNS over HTTPS verso un resolver indipendente e raggiungerlo attraverso il tunnel. Il nome del resolver indica chi risponde alle query. Per stabilire da dove sia passata la connessione serve anche conoscere il percorso di rete.

Analogamente, un indirizzo privato come `192.168.1.20` mostrato da un test WebRTC ha un significato diverso dall’IP pubblico della connessione domestica.

### Controllo locale su Debian

I comandi seguenti chiedono al kernel quale percorso sceglierebbe per due destinazioni di esempio riservate alla documentazione. Non richiedono privilegi amministrativi e non inviano pacchetti alle destinazioni.

```bash
ip -4 route get 192.0.2.1
ip -6 route get 2001:db8::1
```

Confronta l’output prima e dopo la connessione VPN. Il campo `dev` indica l’interfaccia scelta e `src` l’indirizzo sorgente locale selezionato. Un nome come `wg0` o `tun0` può indicare un’interfaccia virtuale. Un errore di rete irraggiungibile per IPv6 indica che il sistema non ha trovato una rotta utilizzabile per quella richiesta.

Il controllo riguarda le destinazioni indicate e il contesto del terminale. Regole per applicazione, firewall e reti separate di container o macchine virtuali possono produrre risultati differenti. Il comando non determina quale IP pubblico apparirà al sito.

**Strumento complementare — [Mullvad Connection Check](https://mullvad.net/en/check).** Permette di osservare dal browser l’IP pubblico e i risultati delle prove DNS e WebRTC. Se usi un altro gestore, l’avviso che non sei connesso a Mullvad è previsto. Valuta i singoli risultati rispetto alla tua configurazione. Il sito di prova riceve l’IP con cui lo raggiungi, come qualsiasi altro sito.

## 16.6 Limiti rispetto a login, cookie e fingerprinting

Supponiamo che tu abbia effettuato l’accesso al catalogo del capitolo 15 e che Firefox conservi un cookie di sessione valido. Attivi una VPN e ripeti la ricerca di «astronomia» nella stessa scheda.

| Informazione vista dal catalogo | Prima della VPN | Dopo la VPN |
| --- | --- | --- |
| IP di provenienza | IP della linea domestica | IP di uscita della VPN |
| Cookie di sessione | Identificatore già assegnato | Lo stesso, se ancora valido |
| Account | Profilo autenticato | Stesso profilo, se la sessione continua |
| Termine di ricerca | `astronomia` | `astronomia` |
| Caratteristiche del browser | Configurazione di Firefox | In gran parte invariate |

Il sito può associare le due ricerche allo stesso profilo anche se cambia l’indirizzo IP. Il **login** identifica l’account, il **cookie** collega le richieste alla sessione e il **fingerprinting** può fornire ulteriori indizi sulla continuità del browser.

Per separare due sessioni sono più adatti i contenitori o i profili distinti descritti nel capitolo 7. Per proteggere il contenuto dal gestore VPN rimane essenziale HTTPS. Per valutare l’anonimato rispetto a più osservatori occorre invece considerare l’intera architettura della comunicazione, tema del capitolo 17.

## Ripasso — Quale strumento scegliere?

| Obiettivo | Soluzione da valutare | Limite principale |
| --- | --- | --- |
| Inoltrare solo il traffico web di Firefox | Proxy configurato nel browser | Altre applicazioni possono usare la rete ordinaria |
| Accedere a risorse universitarie riservate | VPN indicata dall’ateneo | Può coprire soltanto le reti dell’università |
| Limitare le destinazioni osservabili dal provider locale | VPN a tunnel completo con DNS instradato nel tunnel | Il gestore VPN acquista visibilità sui flussi |
| Evitare riconnessioni dirette dopo una caduta | Kill switch | Verificare anche disconnessione manuale e riavvio |
| Tenere distinti due account | Profili o contenitori del browser | Il cambio di IP da solo lascia attivi i cookie |

## Riferimenti essenziali

- IETF — [Metodo HTTP CONNECT](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.6), [SOCKS5](https://www.rfc-editor.org/rfc/rfc1928.html) e [gestione degli indirizzi IP in WebRTC](https://www.rfc-editor.org/rfc/rfc8828.html).
- [WireGuard · Funzionamento del tunnel](https://www.wireguard.com/) e [RFC 7359 · Traffico IPv4 e IPv6 nelle VPN](https://www.rfc-editor.org/rfc/rfc7359.html).
- [Mozilla · Impostazioni di connessione in Firefox](https://support.mozilla.org/it/kb/impostazioni-connessione-firefox) e [Debian · ip route](https://manpages.debian.org/trixie/iproute2/ip-route.8.en.html).
- Proton VPN — [Split tunneling](https://protonvpn.com/support/split-tunneling/) e [kill switch avanzato](https://protonvpn.com/support/permanent-kill-switch/).
- Privacy Guides — [Panoramica VPN](https://www.privacyguides.org/it/basics/vpn-overview/) e [malintesi comuni](https://www.privacyguides.org/it/basics/common-misconceptions/).
