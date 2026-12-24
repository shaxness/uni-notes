# Capitolo 7 — Browser e motori di ricerca

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

Il **browser** è il programma che apre le pagine web, gestisce le sessioni e controlla l’accesso dei siti alle risorse del dispositivo. Il **motore di ricerca** è il servizio che riceve una richiesta, detta *query*, e restituisce i risultati.

Digitando «biblioteche aperte domenica» nella barra degli indirizzi di Firefox, si usa Firefox come browser e il motore predefinito per la ricerca. È possibile cambiare motore mantenendo lo stesso browser. Le due scelte incidono su aspetti diversi della privacy.

## 7.1 Navigazione privata, cronologia locale e sincronizzazione

La **navigazione privata**, chiamata *navigazione anonima* in Firefox, limita le tracce conservate dal browser sul dispositivo. Quando si chiude l’ultima finestra privata, Firefox elimina i cookie temporanei della sessione e non conserva le pagine visitate nella cronologia ordinaria.

| Elemento | Che cosa accade in una finestra privata di Firefox? |
| --- | --- |
| Cronologia delle pagine visitate | Le visite non vengono aggiunte alla cronologia ordinaria |
| Cookie e accessi ai siti | Restano separati dalla sessione ordinaria e vengono rimossi alla chiusura dell’ultima finestra privata |
| File scaricati | Rimangono sul dispositivo anche quando scompare la voce dall’elenco dei download |
| Segnalibri creati | Restano disponibili dopo la chiusura |
| Dati registrati dal sito | Seguono le regole del servizio visitato |

**Le finestre private aperte contemporaneamente condividono la sessione privata.** Se accedi a un sito nella prima finestra, puoi risultare già autenticato nella seconda. Per usare due account dello stesso sito in parallelo sono più adatti i contenitori.

La **sincronizzazione** permette di ritrovare su altri dispositivi dati come cronologia ordinaria, schede aperte, segnalibri e password. In Firefox puoi scegliere le categorie da sincronizzare dalle impostazioni di Sync. Su un computer di lavoro conviene verificare quali dati personali diventerebbero accessibili a chi può aprire il profilo.

Cronologia locale e cronologia dell’account sono archivi distinti. Se effettui una ricerca dopo aver eseguito l’accesso a un servizio che salva le query, chiudere la finestra privata non cancella la registrazione sul server.

## 7.2 Isolamento dei siti, profili e contenitori

Il termine **isolamento** comprende meccanismi che separano risorse diverse. Per scegliere quello adatto occorre stabilire se si vogliono separare pagine web, sessioni di accesso o interi ambienti di navigazione.

| Meccanismo | Che cosa separa | Scopo principale |
| --- | --- | --- |
| Isolamento dei siti (*Site Isolation*) | Contenuti di siti diversi in processi distinti | Limitare l’accesso di un sito ai dati di un altro nella memoria del browser |
| Partizionamento dello spazio di archiviazione | Dati di una stessa terza parte in base al sito principale visitato | Ridurre il tracciamento tra siti |
| Contenitore | Cookie e altri dati dei siti tra gruppi di schede dello stesso profilo | Mantenere sessioni indipendenti |
| Profilo | Cronologia, cookie, estensioni, preferenze e altri dati locali | Separare interi contesti di utilizzo |

**Strumento consigliato — [Firefox Multi-Account Containers](https://addons.mozilla.org/it/firefox/addon/multi-account-containers/).** L’estensione di Mozilla permette di aprire, per esempio, la webmail personale e quella universitaria in due schede dello stesso browser, anche quando usano lo stesso dominio. Puoi assegnare un colore a ciascun contenitore e associare determinati siti a un contenitore predefinito.

I contenitori condividono cronologia e segnalibri del profilo. Se vuoi separare anche questi elementi, digita `about:profiles` nella barra degli indirizzi di Firefox e crea un secondo profilo. In entrambi i casi, i siti possono continuare a osservare lo stesso indirizzo IP pubblico.

## 7.3 Protezioni antitracciamento ed estensioni

La **Protezione antitracciamento avanzata** di Firefox combina il blocco di risorse riconosciute come traccianti con la separazione dei dati dei siti. Su Firefox per desktop si configura in **Impostazioni → Privacy e sicurezza**.

- **Normale.** Comprende la Protezione totale per i cookie e privilegia la compatibilità con i siti.
- **Restrittiva.** Estende il blocco dei contenuti traccianti anche alla navigazione ordinaria. Alcuni moduli, video incorporati o sistemi di accesso potrebbero funzionare male.
- **Personalizzata.** Consente di scegliere le categorie da bloccare.

Per l’uso quotidiano su Debian, un punto di partenza è **Firefox in modalità Normale con [uBlock Origin](https://addons.mozilla.org/it/firefox/addon/ublock-origin/)**. Firefox separa i cookie di terze parti tra siti, mentre l’estensione può bloccare le richieste a risorse pubblicitarie e di tracciamento presenti nelle sue liste.

Se una pagina smette di funzionare, controlla il pannello dello scudo di Firefox e quello dell’estensione. Prova a modificare una sola protezione alla volta per il sito interessato e ripristinala se il problema rimane. In questo modo puoi capire quale eccezione sia effettivamente necessaria.

### Permessi delle estensioni

Un’estensione autorizzata a leggere e modificare i dati di tutti i siti può accedere anche al contenuto di pagine riservate. Un filtro dei contenuti può avere bisogno di permessi ampi per funzionare. Prima di installarlo, controlla l’autore, la provenienza, i permessi richiesti e la loro relazione con la funzione dichiarata.

Più estensioni che filtrano le stesse richieste rendono difficile individuare la causa dei malfunzionamenti. Conviene mantenere solo quelle che svolgono una funzione utile e distinta.

## 7.4 Uniformità del browser e personalizzazioni riconoscibili

Come visto nel capitolo 6, il *fingerprinting* combina caratteristiche del browser per distinguere una visita dalle altre. Una strategia difensiva è l’**uniformità**, cioè fare in modo che molti utenti presentino ai siti caratteristiche simili.

Un sito può talvolta dedurre la presenza di un’estensione osservando gli effetti che produce sulla pagina. Anche una combinazione insolita di lingua, caratteri disponibili e dimensioni della finestra può rendere un browser più riconoscibile. Il numero di impostazioni modificate, da solo, è quindi un cattivo indicatore della protezione ottenuta.

**Applicazione consigliata — [Tor Browser](https://support.torproject.org/tor-browser/features/fingerprinting-protections/).** È indicato quando, oltre a limitare il tracciamento, interessa ridurre la riconoscibilità del browser e nascondere ai siti l’indirizzo IP di origine tramite la rete Tor. Limita i caratteri rilevabili e raggruppa le dimensioni visibili della pagina in valori comuni tramite il *letterboxing*, che può produrre margini attorno al contenuto.

Per preservare l’uniformità con gli altri utenti è preferibile mantenere la configurazione prevista dal progetto ed evitare estensioni aggiuntive. Se accedi a un account personale, il servizio può comunque riconoscere quell’account. Il capitolo 17 approfondirà il funzionamento della rete Tor.

## 7.5 Permessi dei siti, geolocalizzazione e WebRTC

I **permessi dei siti** regolano l’accesso a funzionalità del dispositivo. Per decidere se concederli, valuta quale funzione stai usando e per quanto tempo il sito ne avrà bisogno.

| Permesso | Quando può servire | Alternativa o precauzione |
| --- | --- | --- |
| Posizione | Individuare la fermata più vicina | Inserire manualmente una zona o una stazione |
| Microfono | Partecipare a una chiamata | Concedere l’accesso per la singola sessione, quando possibile |
| Fotocamera | Trasmettere video | Lasciarla disattivata se basta l’audio |
| Notifiche | Ricevere avvisi dal sito | Verificare se il testo degli avvisi appare sullo schermo bloccato |

La **geolocalizzazione** del browser può utilizzare segnali come le reti Wi-Fi vicine e l’indirizzo IP per stimare la posizione. Negare il permesso impedisce alla pagina di ottenere la posizione tramite questa funzione. Il sito può ancora stimare un’area geografica approssimativa dall’indirizzo IP della connessione.

### WebRTC

**WebRTC** è un insieme di tecnologie che consente ai browser di scambiare audio, video e dati in tempo reale. Per stabilire una connessione, il browser individua possibili percorsi di rete, detti *candidati ICE*.

In una connessione diretta l’altro partecipante può conoscere l’indirizzo IP usato per comunicare. Quando il traffico passa esclusivamente tramite un server intermediario (*relay TURN*), l’altro partecipante vede l’indirizzo del relay. Il gestore del relay riceve comunque la connessione dell’utente.

**Accesso ai sensori e visibilità degli indirizzi IP sono questioni distinte.** WebRTC può trasportare anche solo dati. Negare il permesso della fotocamera non disattiva tutte le comunicazioni WebRTC.

## 7.6 Query di ricerca, suggerimenti e personalizzazione

La **query** è il testo inviato al motore di ricerca. Può contenere dati identificativi anche senza un account. Cercare una frase esatta copiata da un documento riservato significa trasmettere quella frase al servizio.

La barra degli indirizzi può mostrare risultati di due tipi.

- **Suggerimenti locali.** Il browser recupera corrispondenze dalla cronologia, dai segnalibri o dalle schede aperte.
- **Suggerimenti remoti.** Il browser può inviare al motore predefinito parti della ricerca mentre si digita, prima di premere Invio.

In Firefox, da **Impostazioni → Ricerca**, puoi disattivare i suggerimenti del motore di ricerca mantenendo quelli locali. Disattivare i suggerimenti remoti limita l’invio delle query parziali. La ricerca confermata viene comunque trasmessa al motore scelto.

### Quale motore di ricerca scegliere?

| Motore | Perché sceglierlo | Gestione dichiarata delle ricerche |
| --- | --- | --- |
| [DuckDuckGo](https://duckduckgo.com/) | Per ricerche quotidiane con risultati tradizionali provenienti in larga parte da Bing, integrati con altre fonti | Dichiara di non salvare una cronologia personale delle ricerche né di conservare l’IP insieme alle query |
| [Brave Search](https://search.brave.com/) | Per consultare un indice web indipendente, utilizzabile anche da Firefox | Dichiara di conservare il testo delle query e dati di contesto deidentificati, senza raggrupparli per utente, dispositivo o IP |

Un **indice** è l’archivio delle pagine che il motore utilizza per trovare i risultati. La provenienza dell’indice e la gestione delle query sono criteri distinti. Se una ricerca su DuckDuckGo restituisce risultati poco pertinenti, provare Brave Search permette di consultare un indice diverso senza cambiare browser.

Anche la **personalizzazione** può avere origini diverse. Mostrare risultati italiani in base alla lingua della ricerca è un adattamento al contesto corrente. Ordinare i risultati in base alle ricerche precedenti richiede invece uno storico collegabile all’utente. Due persone possono quindi vedere risultati diversi anche in assenza di un profilo comportamentale.

## Ripasso — Quale strumento usare?

| Obiettivo | Scelta consigliata |
| --- | --- |
| Evitare che una visita compaia nella cronologia ordinaria | Finestra privata, chiudendo tutte le finestre private al termine |
| Usare contemporaneamente due account dello stesso sito | Firefox Multi-Account Containers |
| Separare anche cronologia, preferenze ed estensioni | Profili Firefox distinti |
| Ridurre le richieste verso traccianti conosciuti | Protezioni integrate di Firefox e uBlock Origin |
| Limitare la riconoscibilità del browser e l’esposizione dell’IP ai siti | Tor Browser nella configurazione prevista dal progetto |
| Evitare l’invio di ricerche incomplete | Disattivazione dei suggerimenti remoti |
| Consultare un indice alternativo da Firefox | Brave Search |

## Riferimenti essenziali

- Mozilla — [Navigazione anonima](https://support.mozilla.org/it/kb/Navigazione%20anonima), [sincronizzazione](https://support.mozilla.org/en-US/kb/how-do-i-choose-what-information-sync-firefox) e [gestione dei profili](https://support.mozilla.org/it/kb/Gestione%20dei%20profili).
- Mozilla — [Isolamento dei siti](https://hacks.mozilla.org/2021/05/introducing-firefox-new-site-isolation-security-architecture/), [protezione antitracciamento](https://support.mozilla.org/it/kb/protezione-antitracciamento-avanzata-firefox-desktop), [geolocalizzazione](https://support.mozilla.org/en-US/kb/does-firefox-share-my-location-websites) e [suggerimenti di ricerca](https://support.mozilla.org/en-US/kb/search-suggestions-firefox).
- [RFC 8828 · WebRTC IP Address Handling Requirements](https://www.rfc-editor.org/rfc/rfc8828.html) — Gestione degli indirizzi di rete in WebRTC.
- DuckDuckGo — [Informativa sulla privacy](https://duckduckgo.com/privacy) e [fonti dei risultati](https://duckduckgo.com/duckduckgo-help-pages/results/sources/).
- Brave Search — [Informativa sulla privacy](https://search.brave.com/help/privacy-policy) e [indice di ricerca](https://brave.com/search/).
- Privacy Guides — [Browser desktop](https://www.privacyguides.org/it/desktop-browsers/) e [motori di ricerca](https://www.privacyguides.org/it/search-engines/).
