# Capitolo 8 — Email e messaggistica

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

La privacy di una comunicazione dipende da **chi può leggerne il contenuto**, **quali metadati restano visibili** e **dove vengono conservate le copie**. Un messaggio può essere cifrato durante tutto il percorso e comparire in chiaro nella notifica sul telefono del destinatario.

## 8.1 Intestazioni email, oggetto e immagini remote

Un’email comprende un’**intestazione** (*header*), formata da campi che descrivono il messaggio, e un **corpo** (*body*), che può contenere testo, immagini e allegati. Il programma di posta mostra normalmente solo una parte delle intestazioni.

| Campo | Informazione | Limite da ricordare |
| --- | --- | --- |
| `From` | Nome e indirizzo dichiarati dell’autore | Il nome visualizzato, da solo, non autentica il mittente |
| `To` e `Cc` | Destinatari visibili e destinatari in copia | Gli indirizzi sono leggibili dagli altri destinatari |
| `Reply-To` | Indirizzo proposto per la risposta | Può differire dall’indirizzo del mittente |
| `Subject` | Oggetto del messaggio | Può restare leggibile anche quando il corpo è cifrato |
| `Received` | Passaggi registrati dai server di posta | Gli indirizzi IP presenti possono appartenere ai server intermedi |
| `Message-ID` | Identificatore del messaggio | Può collegare copie dello stesso messaggio in archivi diversi |

La **copia conoscenza nascosta** (`Ccn` o `Bcc`) permette di inviare un messaggio a più persone senza mostrare a ciascuna gli indirizzi inseriti in quel campo. È utile, per esempio, per una comunicazione a famiglie che non si conoscono. I server incaricati della consegna devono comunque conoscere gli indirizzi a cui recapitare il messaggio.

**L’oggetto può rivelare da solo un’informazione sensibile.** Se il destinatario sa già di quale pratica si tratta, «Documenti richiesti» espone meno dettagli di un oggetto che riporta nome, diagnosi e data della visita.

### Immagini remote

Un’immagine incorporata nel messaggio arriva insieme all’email. Un’immagine **remota** viene invece richiesta a un server esterno. Se l’indirizzo della risorsa contiene un codice associato al destinatario, il caricamento può segnalare quale copia del messaggio è stata visualizzata. Sistemi intermedi e caricamenti automatici rendono incerta l’effettiva lettura da parte di una persona.

**Applicazione consigliata — [Thunderbird](https://support.mozilla.org/it/kb/contenuti-remoti-nei-messaggi).** Su Debian è una scelta pratica per gestire più caselle. Blocca per impostazione predefinita i contenuti remoti nelle email. Se occorre visualizzare un’immagine, puoi autorizzarne il caricamento per il singolo messaggio. Il blocco non impedisce il tracciamento di un collegamento su cui fai clic.

## 8.2 Cifratura tra server e cifratura end-to-end

Quando invii un’email a un altro provider, il messaggio passa normalmente dal tuo dispositivo al server del mittente, poi al server del destinatario e infine al dispositivo di chi legge.

Con la **cifratura del trasporto** tramite TLS, ogni connessione protetta ha i propri estremi. Il server che riceve il messaggio può leggerlo prima di inoltrarlo attraverso una nuova connessione. Il lucchetto HTTPS della webmail riguarda il collegamento tra browser e webmail. Da solo non documenta la protezione dei passaggi successivi.

Con la **cifratura end-to-end** (E2EE), il messaggio viene cifrato prima della consegna ai server intermedi. Soltanto i dispositivi autorizzati dei partecipanti dispongono delle chiavi necessarie per leggerlo. Nella posta elettronica alcuni dati necessari alla consegna rimangono visibili.

| Servizio o modalità | Protezione del contenuto | Condizione importante |
| --- | --- | --- |
| Thunderbird con OpenPGP | Cifratura end-to-end per i messaggi inviati in modalità cifrata | Occorre disporre della chiave pubblica autentica di ogni destinatario |
| Proton Mail tra account Proton Mail | Cifratura end-to-end automatica di corpo e allegati | L’oggetto non è cifrato end-to-end |
| Proton Mail verso un indirizzo esterno ordinario | La modalità standard non garantisce E2EE | Per proteggerne il contenuto si può usare OpenPGP o un messaggio protetto da password |
| Signal | Cifratura end-to-end predefinita per messaggi, gruppi e chiamate | I dispositivi dei partecipanti possono leggere il contenuto |
| Telegram, chat cloud e gruppi | Cifratura tra client e server | La cronologia cloud è disponibile sui dispositivi collegati all’account |
| Telegram, chat segrete | Cifratura end-to-end | Solo conversazioni individuali, legate ai dispositivi di origine |

**Come scegliere.** Per una conversazione riservata tra persone che possono usare la stessa app, Signal riduce il rischio di scegliere per errore una modalità priva di E2EE. Se serve l’email, Proton Mail semplifica lo scambio tra utenti Proton. Thunderbird con OpenPGP è utile quando si vogliono mantenere indirizzi di provider diversi e i partecipanti possono gestire le proprie chiavi.

Se proteggi un messaggio con una password, comunicala al destinatario attraverso un canale indipendente già verificato. Inviarla alla stessa casella insieme al collegamento lascia entrambi gli elementi accessibili a chi controlla quella casella.

## 8.3 Identificatori, sincronizzazione dei contatti e gruppi

Nelle app di messaggistica conviene distinguere tre funzioni che possono usare identificatori diversi.

- **Registrazione.** Quale dato richiede il servizio per creare l’account?
- **Reperibilità.** Chi può trovare il profilo conoscendo il numero di telefono o il nome utente?
- **Visibilità.** Quali dati vedono i partecipanti dopo l’inizio della conversazione?

Signal richiede un numero di telefono per registrarsi. Un **nome utente** permette però di iniziare una conversazione senza comunicare il proprio numero all’altra persona. In **Impostazioni → Privacy → Numero di telefono** puoi controllare separatamente chi può vedere il numero e chi può trovarti tramite quel numero. Modificare la visibilità non cancella il recapito dalle rubriche di chi lo conosce già.

La **ricerca dei contatti** serve a riconoscere quali persone della rubrica utilizzano il servizio. Il permesso di leggere la rubrica riguarda l’accesso dell’app ai dati sul telefono. Il modo in cui l’app confronta, trasmette o conserva questi dati dipende dal servizio. Per contattare poche persone può bastare scambiare direttamente nomi utente o codici QR.

### Gruppi e appartenenza

L’appartenenza a un gruppo può rivelare un interesse o una relazione anche a chi non legge i singoli messaggi. In un gruppo di supporto, per esempio, il semplice elenco dei membri può essere sensibile.

Prima di entrare o invitare altre persone, verifica quali dati del profilo vedranno gli altri iscritti, chi può aggiungere membri e se i nuovi partecipanti avranno accesso alla cronologia precedente. La cifratura protegge il gruppo dagli osservatori esterni. Ogni partecipante autorizzato può comunque conservare ciò che riceve.

## 8.4 Verifica dei contatti e dispositivi collegati

La **verifica del contatto** permette di controllare che le chiavi usate nella conversazione corrispondano a quelle dell’interlocutore atteso. In Signal, ogni conversazione individuale dispone di un **numero di sicurezza**, rappresentato anche da un codice QR.

1. Apri la conversazione, seleziona il nome del contatto e visualizza il numero di sicurezza.
2. Se siete insieme, confrontate i codici QR tramite l’app. A distanza, confrontate la sequenza numerica attraverso un canale indipendente di cui conoscete già l’autenticità.
3. Se i valori coincidono, puoi contrassegnare il contatto come verificato.

Un cambio di telefono o una reinstallazione può modificare il numero di sicurezza. Se la variazione è inattesa e devi inviare informazioni sensibili, ripeti il controllo. Il codice verifica la corrispondenza delle chiavi. L’associazione con la persona dipende da come hai effettuato il confronto.

### Dispositivi collegati

Collegare un computer alla messaggistica aggiunge un altro dispositivo autorizzato a leggere le conversazioni. **Signal Desktop** è utile per scrivere da Debian, ma la riservatezza dipende anche da chi può accedere alla sessione del computer.

In Signal, controlla periodicamente **Impostazioni → Dispositivi collegati** sul telefono e scollega quelli che non usi più. La revoca interrompe l’accesso futuro attraverso quel collegamento. Eventuali file già salvati separatamente sul computer richiedono una verifica distinta.

## 8.5 Messaggi effimeri, notifiche e copie di backup

I **messaggi effimeri** vengono eliminati automaticamente secondo un timer. Sono utili per limitare la quantità di cronologia disponibile se in futuro qualcuno accede al dispositivo.

In Signal il timer di un messaggio inviato parte dall’invio, mentre quello della copia ricevuta parte dalla lettura. Le due copie possono quindi scomparire in momenti diversi. Il destinatario può inoltre fotografare lo schermo o conservare il contenuto prima della scadenza.

| Possibile copia | Rischio | Misura utile |
| --- | --- | --- |
| Anteprima sullo schermo bloccato | Lettura da parte di persone vicine | Nascondere testo e nome del mittente nelle notifiche |
| Allegato salvato nella galleria | Permanenza dopo la scomparsa del messaggio | Controllare il salvataggio automatico e la sincronizzazione delle foto |
| Cronologia sul computer | Accesso da una sessione lasciata aperta | Attivare il blocco automatico e rivedere i dispositivi collegati |
| Backup | Accesso a una copia storica o perdita della possibilità di ripristino | Verificare cifratura, contenuti inclusi e disponibilità della chiave |

**Backup sicuri di Signal.** La funzione è facoltativa e utilizza la cifratura end-to-end. Se la attivi, conserva la chiave di recupero in un luogo protetto accessibile anche dopo la perdita del telefono. Il PIN di Signal e la chiave di recupero del backup hanno funzioni diverse. Il PIN da solo non ripristina la cronologia.

## 8.6 Chiamate dirette, relay e visibilità dell’indirizzo IP

Nelle chiamate via Internet il percorso dell’audio e del video determina quali indirizzi di rete possono essere osservati. La cifratura dei contenuti e la visibilità dell’IP sono proprietà distinte.

| Percorso | Che cosa vede l’interlocutore a livello di rete? | Conseguenza |
| --- | --- | --- |
| Diretto, *peer-to-peer* | Può vedere l’indirizzo IP usato dall’altro dispositivo per la chiamata | Il percorso può essere più breve |
| Tramite *relay* | Vede l’indirizzo del server che inoltra il traffico | Il relay riceve le connessioni e può introdurre latenza |

In una chiamata end-to-end, un relay può inoltrare i pacchetti cifrati senza conoscere il contenuto dell’audio. Il gestore del relay può tuttavia osservare informazioni di rete come gli indirizzi di provenienza e gli orari delle connessioni.

**Impostazione utile in Signal.** Per le chiamate individuali, se vuoi evitare di esporre il tuo IP all’interlocutore, cerca nelle impostazioni di privacy l’opzione per inoltrare sempre le chiamate tramite i server Signal (*Always Relay Calls*). Il percorso aggiuntivo può ridurre la qualità della chiamata. Il vantaggio riguarda la visibilità dell’IP per l’altra persona, che continua a riconoscere il profilo con cui sta parlando.

## Ripasso — Quale protezione scegliere?

| Obiettivo | Scelta consigliata |
| --- | --- |
| Evitare che tutti i destinatari vedano gli indirizzi altrui | Campo Ccn |
| Limitare il tracciamento tramite immagini nelle email | Blocco dei contenuti remoti di Thunderbird |
| Cifrare email tra provider diversi | OpenPGP con chiavi verificate |
| Usare una chat di gruppo cifrata end-to-end per impostazione predefinita | Signal |
| Avviare una chat senza condividere il numero con il contatto | Nome utente Signal e verifica delle impostazioni del numero |
| Verificare l’interlocutore prima di uno scambio sensibile | Confronto del numero di sicurezza tramite un canale indipendente |
| Ridurre la cronologia disponibile sui dispositivi | Timer dei messaggi, controllo degli allegati e dei backup |
| Limitare l’esposizione dell’IP all’interlocutore durante una chiamata | Inoltro tramite relay |

## Riferimenti essenziali

- [RFC 5322 · Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322.html#section-3.6) — Campi delle intestazioni email.
- Thunderbird — [Contenuti remoti](https://support.mozilla.org/it/kb/contenuti-remoti-nei-messaggi) e [OpenPGP](https://support.mozilla.org/en-US/kb/openpgp-thunderbird-howto-and-faq).
- [Proton Mail · Cifratura dei messaggi](https://proton.me/support/proton-mail-encryption-explained) e [Telegram · FAQ](https://www.telegram.org/faq/it).
- Signal — [Cifratura delle conversazioni](https://support.signal.org/hc/en-us/articles/360007320391-Is-it-private-Can-I-trust-it), [numero di telefono e nomi utente](https://support.signal.org/hc/it/articles/6712070553754-Privacy-del-numero-di-telefono-e-nomi-utente), [numero di sicurezza](https://support.signal.org/hc/en-us/articles/360007060632-What-is-a-safety-number-and-why-do-I-see-that-it-changed).
- Signal — [Dispositivi collegati](https://support.signal.org/hc/it/articles/360007320551-Dispositivi-collegati), [messaggi a scomparsa](https://support.signal.org/hc/it/articles/360007320771-Imposta-e-gestisci-messaggi-a-scomparsa), [backup sicuri](https://support.signal.org/hc/en-us/articles/9708267671322-Signal-Secure-Backups) e [inoltro delle chiamate](https://signal.org/blog/signal-is-expensive/).
- Privacy Guides — [Sicurezza dell’email](https://www.privacyguides.org/it/basics/email-security/) e [comunicazioni in tempo reale](https://www.privacyguides.org/it/real-time-communication/).
