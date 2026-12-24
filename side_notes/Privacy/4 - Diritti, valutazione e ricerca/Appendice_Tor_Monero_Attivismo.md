# Appendice pratica — Tor, Monero, Mullvad VPN e attivismo politico

*Privacy e anonimato su Internet · Guida conclusiva*

Questa appendice raccoglie quattro guide consultabili separatamente. Se vivi in un Paese in cui l’uso di Tor o delle VPN può comportare conseguenze personali, **leggi prima la sezione 4**, anche prima di scaricare il software. Un collegamento a un sito di download o a un servizio di assistenza può lasciare tracce sul dispositivo e sulla rete.

## 1. Accedere al dark web con Tor Browser

### 1.1 Che cosa cercare

Il **deep web** comprende pagine non indicizzate dai motori di ricerca ordinari, come una casella email privata. Il **dark web** comprende servizi accessibili attraverso reti o software specifici. Su Tor questi servizi usano indirizzi che terminano in `.onion`.

Tor Browser permette di visitare anche normali siti HTTPS. La differenza è nel percorso. Per raggiungere un sito ordinario il traffico esce da Tor attraverso un relay. Per un servizio onion la connessione rimane nella rete Tor.

### 1.2 Prima connessione su Debian con GNOME

1. Apri la [pagina ufficiale di Tor Browser](https://www.torproject.org/download/) e scegli la versione Linux adatta al computer. Conserva l’archivio `.tar.xz` e la firma associata `.asc`.
2. Prima di eseguire il programma, segui la [procedura ufficiale di verifica della firma](https://support.torproject.org/tor-browser/getting-started/verifying-tor-browser/). La verifica controlla la provenienza dell’archivio. Se fallisce, interrompi l’installazione e verifica versione, firma e chiave.
3. In **File** di GNOME, estrai l’archivio in una cartella personale. Apri la cartella estratta e avvia `start-tor-browser.desktop`. Per avviare questa copia nella tua home non occorre `sudo`.
4. Se GNOME apre il file come testo, apri un terminale nella cartella che contiene il file ed esegui il comando seguente.

```bash
./start-tor-browser.desktop
```

Se il file verificato è privo del permesso di esecuzione, puoi assegnarlo al tuo utente e riprovare.

```bash
chmod u+x start-tor-browser.desktop
./start-tor-browser.desktop
```

5. All’avvio scegli **Connetti**. Quando la connessione è pronta, visita [Tor Check](https://check.torproject.org/) da Tor Browser. Il risultato riguarda la richiesta effettuata da quella finestra. Firefox, Telegram e gli altri programmi del computer continuano a usare le rispettive configurazioni.
6. Per la prima visita onion, apri [onion.torproject.org](https://onion.torproject.org/) **dentro Tor Browser**. Cerca la voce `www.torproject.org` nell’elenco dei servizi attivi e apri il collegamento sottostante.

Per facilitare il confronto, questo è l’indirizzo pubblicato dal Tor Project per il proprio sito al momento della verifica.

```text
http://2gzyxa5ihm7nsggfxnu52rck2vv4rvmdlkiu3zzui5du4xyclen53wid.onion/
```

Se leggi il capitolo in un altro browser, copia l’indirizzo nella barra di Tor Browser. Controlla l’intero indirizzo sulla fonte ufficiale. Un servizio onion autentica la connessione rispetto all’indirizzo richiesto e cifra il percorso fino al servizio anche quando l’URL inizia con `http://`. Per un sito web ordinario con lo stesso prefisso, invece, il tratto dopo il nodo di uscita rimarrebbe in chiaro.

### 1.3 Dove trovare gli indirizzi onion

Il formato degli indirizzi onion rende difficile ricordarli a memoria. Per trovarli si utilizzano tre tipi di risorse:

- **Fonte ufficiale:** un’organizzazione pubblica direttamente il proprio indirizzo onion sul sito HTTPS o in un documento firmato.
- **Directory:** un elenco di indirizzi, normalmente organizzati per argomento, mantenuto da uno o più gestori.
- **Motore di ricerca:** uno strumento che indicizza parte dei contenuti onion e restituisce risultati in funzione di una ricerca.

| Risorsa | Tipologia | Funzione e limiti |
| --- | --- | --- |
| [Elenco ufficiale del Tor Project](https://onion.torproject.org/) | Directory ufficiale | Servizi del progetto. Consulta gli indirizzi attivi, non quelli storici (*Legacy*) |
| Sito HTTPS ufficiale dell’organizzazione | Fonte primaria | Il riferimento preferibile quando conosci già l’ente o la testata. Cerca anche l’indicazione *Onion-Location* |
| [SecureDrop Directory](https://securedrop.org/directory/) | Directory specializzata | Canali di comunicazione di organizzazioni giornalistiche. Verifica le istruzioni della redazione |
| [Ahmia](https://ahmia.fi/) | Motore di ricerca | Ricerca per argomento; indice parziale e nessuna garanzia sull’identità dei gestori |
| Tor.Taxi | Directory indipendente | Raccolta di indirizzi e informazioni sui servizi, con finalità dichiarate di contrasto al phishing |
| Daunt | Directory indipendente | Altra raccolta di indirizzi onion. Non è un servizio del Tor Project |
| Hidden Wiki | Wiki non ufficiali | Raccolte eterogenee di collegamenti. Esistono numerose copie e non vi è un’autorità centrale che ne garantisca l’affidabilità |

**Tor.Taxi.** È una directory curata da terzi, conosciuta per la raccolta di indirizzi onion, segnalazioni di phishing, indirizzi alternativi (*mirror*) e informazioni storiche sul Dark Web. Un mirror è un indirizzo alternativo con cui un'organizzazione rende disponibile un servizio. La directory non è affiliata al Tor Project: il fatto che un collegamento sia riportato in un elenco non dimostra né che il servizio sia legittimo né che il suo gestore sia affidabile. Lo stesso vale per Daunt e per le raccolte chiamate Hidden Wiki.

Per esercitarti, privilegia i servizi di organizzazioni riconoscibili, le risorse ufficiali del Tor Project e i canali SecureDrop. Le directory indipendenti possono contenere anche riferimenti a contenuti illeciti, fraudolenti o pericolosi; non sono una certificazione e non occorre visitarli per studiare la rete Tor.

### 1.4 Come verificare l’autenticità di un indirizzo onion

Un indirizzo onion v3 contiene **56 caratteri prima di `.onion`**. La lunghezza corretta, da sola, non dimostra l'identità di un servizio. Un sito contraffatto può avere un indirizzo valido, riprodurre la grafica dell'originale e usare un nome simile.

| Metodo | Cosa permette di verificare |
| --- | --- |
| Pubblicazione sul sito HTTPS ufficiale | Che l'organizzazione riconosca quell'indirizzo come proprio |
| *Onion-Location* | Che il sito HTTPS raggiunto annunci un servizio onion alternativo |
| Confronto dell'indirizzo completo | Che due fonti riportino esattamente lo stesso indirizzo |
| Firma digitale OpenPGP (PGP) | Che un documento contenente l'indirizzo sia stato firmato con una determinata chiave e non sia stato modificato |

PGP è un sistema di crittografia a chiave pubblica. Il gestore può firmare una comunicazione che contiene il proprio indirizzo onion; il lettore può controllare la firma tramite la relativa chiave pubblica. La verifica è significativa **solo se la chiave è già associata al soggetto autentico attraverso una fonte attendibile**. Una chiave e una firma entrambe pubblicate da un impostore non costituiscono una prova della sua identità.

Il protocollo onion autentica il servizio rispetto all'indirizzo a cui ci si connette, non rispetto al nome commerciale o all'identità dichiarata nella pagina. Per una destinazione importante consulta prima le fonti ufficiali e controlla tutto l'indirizzo. Anche i segnalibri possono essere tracce locali.

Non inserire un indirizzo onion riservato in un motore di ricerca pubblico. Un gateway web che promette di aprire siti onion da un browser ordinario introduce un ulteriore intermediario.

**Riferimenti:** [Tor Project — servizi onion](https://support.torproject.org/tor-browser/features/onion-services/), [Tor Project — firme OpenPGP e verifica del software](https://support.torproject.org/tor-browser/getting-started/verifying-tor-browser/), [materiale di formazione sulla sicurezza informatica che documenta Tor.Taxi](https://leadership.hias.hants.gov.uk/pluginfile.php/12496/mod_resource/content/0/Ransomware%20Awareness%20Seminar%20Hampshire%20Primary%20Schools%20Published%20Version.pdf).

### 1.5 Se qualcosa non funziona

- **Tor Check funziona ma un sito onion non si apre.** Ricontrolla l’indirizzo sulla fonte ufficiale. Il servizio può essere offline o riservato a utenti autorizzati.
- **Tor Browser non si connette.** Controlla data e ora del computer e consulta il [supporto del Tor Project](https://support.torproject.org/it/). Se sospetti un blocco di rete e l’uso di Tor può esporti a conseguenze, valuta il rischio prima di riprovare.
- **Un sito chiede di installare un’estensione o un lettore speciale.** Interrompi la procedura. Le estensioni possono cambiare l’impronta del browser e ottenere accesso alle pagine.
- **Hai scaricato un documento.** Un lettore esterno può caricare risorse tramite la rete ordinaria. Per i PDF utilizza il visualizzatore integrato quando possibile. Per materiale sensibile segui le istruzioni della redazione o dell’organizzazione destinataria.

Per approfondire, consulta le guide del Tor Project su [installazione](https://support.torproject.org/tor-browser/getting-started/installing/), [servizi onion](https://support.torproject.org/tor-browser/features/onion-services/) e [precauzioni d’uso](https://support.torproject.org/tor-browser/security/using-tb-safely/).

## 2. Monero (XMR) — Come funziona

**Monero** è una criptovaluta progettata per limitare le informazioni che un osservatore può ricavare dal registro pubblico delle transazioni. XMR è il simbolo dell’unità monetaria. La rete conserva una blockchain pubblica, ma protegge per impostazione predefinita diversi elementi che in Bitcoin sono direttamente osservabili.

### 2.1 Le tre informazioni protette

| Informazione | Meccanismo | Effetto |
| --- | --- | --- |
| Destinatario | *Stealth address* | Il pagamento genera una destinazione monouso. Chi consulta il registro non vede direttamente l’indirizzo pubblicato dal destinatario |
| Provenienza dei fondi | Firme ad anello (*ring signatures*) | La firma dimostra che si può spendere uno degli output del gruppo senza indicare pubblicamente quale sia quello effettivamente speso |
| Importo | *Ring Confidential Transactions* (RingCT) | La rete può verificare la validità degli importi senza pubblicarne i valori in chiaro |

Un **output** è un risultato di una transazione che può essere speso in seguito. Il portafoglio del destinatario esamina la blockchain con le proprie chiavi per riconoscere gli output che gli appartengono. La rete deve anche impedire che lo stesso output venga speso due volte. A questo scopo usa un valore crittografico chiamato *key image*, che consente di riconoscere un tentativo di doppia spesa senza esporre direttamente l’output di origine.

### 2.2 Dove finisce la protezione

Se acquisti un libro pagando in XMR, il negozio conosce il prodotto, l’importo richiesto e i dati di consegna che gli hai comunicato. Un intermediario che ha verificato la tua identità può conservare i dati delle operazioni svolte sul suo servizio. Un nodo remoto contattato direttamente dal portafoglio può osservare l’IP della connessione.

**Riservatezza della blockchain, riservatezza della rete e anonimato dell’acquirente sono proprietà diverse.** Per approfondire il protocollo, consulta la documentazione del progetto su [Monero](https://www.getmonero.org/get-started/what-is-monero/), [indirizzi monouso](https://www.getmonero.org/resources/moneropedia/stealthaddress.html), [firme ad anello](https://www.getmonero.org/resources/moneropedia/ringsignatures.html), [RingCT](https://www.getmonero.org/resources/moneropedia/ringCT.html) e [nodi remoti](https://www.getmonero.org/resources/moneropedia/remote-node.html).

## 3. Mullvad VPN — Funzionamento e limiti

**Mullvad VPN** è un servizio commerciale che crea un tunnel cifrato tra il dispositivo e un server del gestore. Con il traffico instradato nel tunnel, il sito vede normalmente l’IP di uscita di Mullvad. Il provider locale vede la connessione al server VPN, insieme a tempi e volumi.

### 3.1 Account, costo e registri

Mullvad genera un **numero di account** senza richiedere email o password al momento della registrazione. Il numero consente di accedere all’account e va custodito come una credenziale. Al momento della verifica, il [listino ufficiale](https://mullvad.net/en/pricing) indica 5 € al mese per un massimo di cinque dispositivi.

Il gestore dichiara di non conservare registri dell’attività di navigazione. La sua [informativa sui registri](https://mullvad.net/en/help/no-logging-data-policy) distingue i dati del traffico dalle informazioni che possono derivare dai pagamenti o dalle richieste di assistenza. Un account senza email può quindi avere comunque una storia amministrativa.

### 3.2 Cosa controllare su Debian

Mullvad distribuisce un [client ufficiale per Linux](https://mullvad.net/en/help/install-mullvad-app-linux). L’installazione di sistema richiede privilegi amministrativi. Una volta installato, due funzioni dell’app meritano attenzione.

| Funzione | Effetto pratico |
| --- | --- |
| *Kill switch* integrato | Blocca il traffico protetto quando la connessione VPN cade inaspettatamente |
| *Lockdown mode* | Mantiene il blocco anche quando disconnetti volontariamente la VPN. Può quindi impedire la normale navigazione finché la modalità resta attiva |

Per una verifica ordinaria puoi usare [Mullvad Connection Check](https://mullvad.net/en/check). Mostra il risultato osservato dal browser per IP, DNS e WebRTC. Non certifica la politica sui registri del gestore né il percorso di ogni altra applicazione. Consulta anche il [manuale dell’app](https://mullvad.net/en/help/using-mullvad-vpn-app).

### 3.3 Mullvad VPN, Mullvad Browser e Tor Browser

**Mullvad VPN** instrada il traffico selezionato attraverso il gestore. **[Mullvad Browser](https://mullvad.net/en/browser)** è un browser con protezioni contro il fingerprinting e non crea da solo un tunnel VPN. **Tor Browser** integra un browser con la rete Tor e permette di raggiungere i servizi onion.

Per leggere un sito onion è sufficiente Tor Browser. Aggiungere una VPN modifica il percorso e introduce un altro soggetto di fiducia. Prima di combinare i due strumenti occorre chiarire quale rischio specifico si intende ridurre e quali nuove dipendenze si accettano.

## 4. Attivismo politico in un contesto repressivo — Limitare l’esposizione

In un ambiente repressivo, una misura utile online può avere conseguenze fisiche o legali. La priorità è proteggere le persone, comprese quelle che compaiono nei messaggi, nelle fotografie e nelle rubriche. Le indicazioni seguenti sono generali. Senza conoscere il Paese, le reti disponibili e il livello di sorveglianza, non è possibile raccomandare una connessione sicura in ogni circostanza.

### 4.1 Prima di scegliere uno strumento

Scrivi una breve valutazione usando ruoli generici. Evita di creare un nuovo elenco di persone e attività sensibili.

| Domanda | Esempio |
| --- | --- |
| Quale conseguenza temo? | Che venga resa pubblica l’identità di una persona che ha fornito una testimonianza |
| Chi potrebbe ottenere i dati? | Un gestore di rete, chi ha accesso al telefono, un membro del gruppo o un destinatario involontario |
| Quali copie esistono? | Chat, galleria, backup, cartella condivisa, anteprime delle notifiche |
| Quali informazioni posso evitare di raccogliere? | Nome completo, indirizzo di casa, rubrica intera o posizione precisa |
| Quando devo fermarmi? | Se il canale cambia improvvisamente, il contatto non è verificabile o il dispositivo potrebbe essere compromesso |

Prima di usare Tor, una VPN o un’app di messaggistica, valuta con una fonte locale affidabile se il loro uso o anche la sola presenza sul dispositivo comporti rischi. In un contesto ad alto rischio, chiedi un parere personalizzato prima di cambiare abitudini o strumenti.

### 4.2 Il Wi-Fi pubblico è preferibile?

**Non automaticamente.** Il sito può vedere l’IP del locale invece di quello domestico. Rimangono però possibili collegamenti con la presenza fisica, l’accesso alla rete e gli account utilizzati.

| Rete | Informazioni potenzialmente disponibili | Rischio da considerare |
| --- | --- | --- |
| Domestica | Contratto della linea, indirizzi assegnati, orari e volumi | Collegamento dell’attività a un’abitazione o a un nucleo familiare |
| Mobile | SIM, rete cellulare, orari e celle utilizzate | Associazione fra telefono, abbonamento e zona geografica |
| Wi-Fi pubblico | Registri di accesso, eventuale numero richiesto dal portale, orari, presenza nel luogo | Telecamere, persone vicine, reti imitate e accessi legati a un acquisto |
| Aziendale o universitaria | Credenziali istituzionali, registri e possibili strumenti di gestione del dispositivo | Visibilità dell’organizzazione sull’attività e sul computer |

Se devi usare un Wi-Fi pubblico, verifica con il gestore il nome della rete, disattiva la connessione automatica e la condivisione locale dei file. Non ignorare gli avvisi sui certificati e non installare profili di gestione o certificati sconosciuti richiesti da un portale. HTTPS protegge il contenuto in transito verso il sito autentico. Non protegge lo schermo da chi ti sta accanto.

**Esempio.** Una rete che richiede la verifica via SMS può associare l’ora di accesso a un numero di telefono. Se la tua preoccupazione principale è la presenza documentata in quel luogo, cambiare l’IP visto dal sito non risolve il problema.

### 4.3 Ridurre l’esposizione quotidiana

**Dispositivo.** Mantieni sistema e applicazioni aggiornati, usa un codice di sblocco robusto, attiva il blocco automatico e nascondi le anteprime delle notifiche. Verifica la cifratura del disco sul portatile. Un dispositivo sbloccato può esporre chat e documenti anche con il disco cifrato.

**Account.** Proteggi prima la casella email che permette di recuperare gli altri account. Usa password uniche e, quando disponibili, passkey o chiavi di sicurezza. Prepara un metodo di recupero accessibile anche se perdi il telefono. Controlla le sessioni attive e le applicazioni autorizzate.

**Conversazioni.** Per scambi sensibili valuta [Signal](https://support.signal.org/hc/it), se appropriato nel contesto locale. Verifica l’identità dell’interlocutore attraverso un canale indipendente già conosciuto. Controlla i [dispositivi collegati](https://support.signal.org/hc/it/articles/360007320551-Dispositivi-collegati). Un messaggio a scomparsa può essere copiato dal destinatario e una chat di gruppo espone il contenuto a tutti i partecipanti.

**Gruppi e documenti.** Limita l’accesso alle informazioni alle persone che ne hanno effettivamente bisogno. Evita di distribuire rubriche, elenchi completi dei partecipanti e collegamenti pubblici a cartelle di lavoro. Rivedi i permessi quando cambia la composizione del gruppo.

**Foto e testimonianze.** Prima di pubblicare considera volti, voci, tatuaggi, riflessi, documenti visibili, coordinate e orari. Chiedi il consenso delle persone coinvolte. Se un file può servire come prova, conserva l’originale in modo sicuro e prepara una copia separata per la diffusione. Chiedi assistenza qualificata prima di modificare o cancellare materiale probatorio.

### 4.4 Se sospetti una compromissione

1. **Dai priorità alla sicurezza fisica.** Se c’è un pericolo immediato, interrompi l’attività e ricorri a un contatto o servizio locale che ritieni sicuro.
2. **Usa un altro dispositivo fidato per chiedere aiuto**, se disponibile. Un dispositivo compromesso può mostrare all’osservatore anche i messaggi con cui stai cercando assistenza.
3. **Annota solo i fatti essenziali**, se farlo è sicuro. Indica quando è comparso l’avviso, quale account riguarda e quali anomalie hai osservato. Batteria scarica e rallentamenti, da soli, non dimostrano un’infezione.
4. **Distingui un accesso abusivo all’account da un sospetto controllo del dispositivo.** Nel primo caso, da un dispositivo fidato puoi proteggere l’email, rivedere le sessioni e correggere i metodi di recupero. Se temi sorveglianza mirata o ritorsioni, valuta con un esperto l’ordine delle azioni prima di effettuare cambiamenti visibili.
5. **Evita un ripristino di fabbrica impulsivo.** Può cancellare prove utili e lasciare intatti gli accessi abusivi agli account online. Non inoltrare pubblicamente registri, documenti o schermate che espongano altre persone.

### 4.5 Assistenza e riferimenti

- **[Access Now · Digital Security Helpline](https://www.accessnow.org/help/helpline-faq/)** offre assistenza tecnica gratuita, 24 ore su 24, alla società civile, inclusi attivisti e giornalisti. Il [Digital First Aid Kit](https://digitalfirstaid.org/support/) riporta il contatto `help@accessnow.org` e il collegamento alla chiave pubblica. Nel primo messaggio descrivi brevemente il problema e chiedi di concordare un canale sicuro. Evita nomi di terzi e allegati sensibili.
- **[Security in a Box](https://www.securityinabox.org/en/)** raccoglie guide pratiche per chi difende i diritti umani, dalla protezione dei dispositivi alla gestione dei rischi.
- **[EFF · Piano di sicurezza](https://ssd.eff.org/module/your-security-plan)**, [localizzazione dei telefoni](https://ssd.eff.org/module/mobile-phones-location-tracking) e [partecipazione a una manifestazione](https://ssd.eff.org/module/attending-protest) — Materiali per la valutazione preventiva. Le indicazioni giuridiche riferite agli Stati Uniti non vanno trasferite automaticamente ad altri Paesi.
- **[FTC · Wi-Fi pubblico](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know)** — Protezione HTTPS e limiti delle reti aperte.

**Regola conclusiva.** Prima di inviare un messaggio, pubblicare una foto o condividere un archivio, valuta che cosa potrebbe accadere se il destinatario, il dispositivo o l’account diventassero accessibili a terzi. Se il rischio per una persona rimane elevato, riduci le informazioni condivise o rinvia l’invio fino a quando avrai un canale adeguato.
