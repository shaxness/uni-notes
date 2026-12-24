# Capitolo 11 — Smartphone e oggetti connessi

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

Uno smartphone può **rilevare un dato**, **renderlo disponibile a un’app** e **trasmetterlo a un servizio online**. Sono tre operazioni distinte. Per esempio, un orologio registra una corsa, il telefono ne riceve il percorso e un’app sportiva lo pubblica sul profilo dell’utente. Ogni passaggio ha un controllo diverso.

Gli esempi si riferiscono soprattutto ad Android e Samsung Galaxy. I nomi e la posizione delle voci possono variare con la versione di Android e dell’interfaccia Samsung One UI. In caso di differenze, usa la ricerca nelle Impostazioni.

## 11.1 Permessi delle app e accesso in background

Un **permesso** autorizza un’app ad accedere a una risorsa del dispositivo, come il microfono, la posizione o la rubrica. La scelta più utile consiste nel concedere l’accesso necessario alla funzione che si vuole usare, per il tempo richiesto.

| Funzione | Accesso proporzionato | Alternativa |
| --- | --- | --- |
| Consultare il meteo della propria città | Posizione approssimativa durante l’uso | Inserire manualmente la città |
| Seguire un percorso a piedi | Posizione precisa durante la navigazione | Consultare una mappa senza localizzazione in tempo reale |
| Allegare una fotografia | Accesso alla singola immagine tramite il selettore di sistema, se disponibile | Condividere la foto dalla galleria |
| Inviare un messaggio vocale | Microfono durante la registrazione | Inviare un messaggio di testo |

Su Android, per alcune risorse puoi scegliere tra accesso **solo questa volta**, **durante l’uso** o **negato**. Per la posizione, alcune app possono richiedere anche l’accesso **sempre**. La scelta fra posizione precisa e approssimativa riguarda invece il livello di dettaglio del dato.

Un’app opera in **background** quando svolge attività senza che la sua interfaccia sia in primo piano. Spegnere lo schermo non interrompe necessariamente un’attività avviata dall’utente. Un navigatore può continuare a seguire il tragitto tramite un *servizio in primo piano*, normalmente accompagnato da una notifica. Per questo la navigazione a schermo spento, da sola, non dimostra che l’app abbia il permesso di localizzarti sempre.

### Controllare gli accessi su Samsung Galaxy

- **Autorizzazioni concesse.** Apri *Impostazioni → Applicazioni*, seleziona l’app e consulta *Autorizzazioni*. Puoi verificare a quali risorse ha diritto di accedere.
- **Accessi recenti.** Cerca *Dashboard della privacy* o la sezione relativa all’uso delle autorizzazioni. Seleziona una risorsa per vedere quali app l’hanno utilizzata di recente.
- **Accesso in corso.** Quando compare il punto verde nella parte superiore dello schermo, abbassa il pannello delle notifiche e tocca l’indicatore per identificare l’app che utilizza fotocamera o microfono.

La dashboard documenta gli accessi alle risorse monitorate. Per stabilire se l’app abbia inviato il dato a un server occorrono informazioni ulteriori.

## 11.2 GPS, celle telefoniche, Wi-Fi e Bluetooth

La posizione dello smartphone può essere stimata combinando più segnali. **Disattivare il GPS non elimina tutte le possibilità di localizzazione.**

| Tecnologia | Come contribuisce alla localizzazione | Limite |
| --- | --- | --- |
| GPS e altri sistemi satellitari (GNSS) | Il ricevitore calcola la posizione dai segnali dei satelliti | La ricezione può peggiorare negli edifici |
| Rete cellulare | L’operatore conosce le celle con cui il telefono comunica | La precisione dipende dalla rete e dall’area |
| Wi-Fi | Le reti rilevate possono essere confrontate con archivi di punti di accesso geolocalizzati | La stima dipende dall’aggiornamento degli archivi |
| Bluetooth | La prossimità a un trasmettitore di posizione nota può indicare la presenza in una zona | La potenza del segnale varia con distanza e ostacoli |

Il ricevitore GPS può calcolare la posizione localmente senza trasmetterla ai satelliti. La comunicazione delle coordinate a un servizio avviene in un passaggio successivo. La rete cellulare, invece, deve mantenere informazioni sulla zona in cui si trova un telefono connesso per gestirne le comunicazioni.

Su Android conviene distinguere tre controlli.

1. **Posizione del dispositivo.** Regola la disponibilità dei servizi di localizzazione per le app.
2. **Precisione della localizzazione di Google.** Sui dispositivi compatibili consente di integrare GPS e sensori con ulteriori segnali, tra cui reti Wi-Fi e celle telefoniche.
3. **Ricerca Wi-Fi e Bluetooth.** Le opzioni di scansione possono consentire la ricerca di reti o dispositivi vicini anche quando le normali connessioni sono disattivate.

Se vuoi limitare la precisione concessa a una sola app, intervieni sul suo permesso. Modificare le impostazioni generali può peggiorare anche la localizzazione delle app per cui la precisione è utile.

## 11.3 Identificatori pubblicitari e librerie di tracciamento

L’**ID pubblicità** è un identificatore fornito sui dispositivi Android dotati di Google Play Services. Le app autorizzate a leggerlo possono utilizzarlo per associare eventi pubblicitari allo stesso dispositivo o profilo utente.

| Operazione | Effetto |
| --- | --- |
| Reimpostazione | Sostituisce l’identificatore corrente con uno nuovo |
| Eliminazione | Le richieste dell’ID pubblicità ricevono una sequenza di zeri |
| Cancellazione dei dati di una singola app | Rimuove i dati locali dell’app, senza eliminare automaticamente l’ID pubblicità o lo storico sul server |

Per intervenire sul Galaxy, cerca *ID pubblicità* o *Annunci* nelle Impostazioni. Se non desideri rendere disponibile questo identificatore, scegli **Elimina ID pubblicità**, dove presente. L’operazione lascia possibili altre forme di collegamento, per esempio attraverso un account usato in più applicazioni.

### Librerie di terze parti

Un **SDK** (*Software Development Kit*) è un insieme di strumenti e componenti software che gli sviluppatori possono integrare in un’app. Alcuni SDK gestiscono pubblicità, statistiche di utilizzo o segnalazioni di errori. Una libreria eseguita all’interno dell’app può avere accesso ai dati che l’app le rende disponibili.

**Strumento consigliato — [Exodus Privacy](https://reports.exodus-privacy.eu.org/).** Il catalogo permette di consultare rapporti sulle autorizzazioni dichiarate e sulle librerie di tracciamento riconosciute nel codice delle app Android. È utile per confrontare due applicazioni che svolgono la stessa funzione.

Prima di interpretare un rapporto, verifica la versione analizzata. Exodus esegue un’**analisi statica**, cioè esamina il codice senza osservare l’app durante l’uso. Una libreria rilevata potrebbe essere inattiva. Un rapporto con zero traccianti riconosciuti non esclude che l’app invii dati direttamente ai propri server.

## 11.4 Condivisione della posizione e account familiari

L’autorizzazione concessa a un’app di mappe le permette di determinare dove ti trovi. La **condivisione della posizione** stabilisce invece quali persone possono ricevere aggiornamenti sui tuoi spostamenti.

Su Google Maps, apri il menu del profilo e seleziona *Condivisione della posizione*. Controlla chi può vederti, per quanto tempo e attraverso quale account. Se vuoi interrompere la condivisione con una persona, selezionala e scegli *Interrompi*. Sospendere temporaneamente gli aggiornamenti sul dispositivo è una scelta diversa dalla revoca per un singolo destinatario.

Chi riceve la posizione tramite Google può vedere anche informazioni come lo stato della batteria. Per un incontro occasionale conviene scegliere una durata limitata. Se la condivisione avviene tramite un link, considera anche la possibilità che venga inoltrato.

### Tre funzioni da controllare separatamente

| Funzione | Verifica utile |
| --- | --- |
| Condivisione volontaria | Quali persone ricevono la mia posizione in tempo reale? |
| Localizzazione di un dispositivo smarrito | Chi può accedere all’account o al servizio che individua il telefono? |
| Supervisione familiare | Quali account sono supervisionati e quali funzioni di localizzazione sono configurate? |

Per gli adulti di una famiglia è preferibile usare account individuali e condividere soltanto le risorse necessarie. Usare le stesse credenziali su più telefoni può rendere accessibili anche foto, contatti e copie di sicurezza.

**Strumento per iPhone — [Controllo di sicurezza](https://support.apple.com/it-it/guide/personal-safety/ips2aad835e1/web).** La funzione *Gestisci condivisione e accesso* permette di rivedere le informazioni condivise con persone e app. Per i servizi esterni all’ecosistema Apple occorre controllare anche le impostazioni dei rispettivi account.

## 11.5 Dispositivi indossabili, dati sanitari, assistenti vocali e domotica

### Smartwatch e applicazioni per l’attività fisica

I **dispositivi indossabili** (*wearable*) raccolgono misurazioni come frequenza cardiaca, passi, durata del sonno e percorsi degli allenamenti. Dalla combinazione di questi dati si possono dedurre orari abituali, luoghi frequentati e periodi di inattività.

Un percorso di corsa pubblicato senza indicare il proprio indirizzo può comunque mostrare il portone da cui si parte ogni mattina. Se l’app lo consente, nascondi le porzioni iniziali e finali del percorso oppure condividi solo distanza e durata.

**Strumento consigliato — [Connessione Salute di Android](https://support.google.com/android/answer/12201227?hl=it)** (*Health Connect*). Consente di gestire quali categorie di dati le app compatibili possono leggere o scrivere. Per esempio, un’app che mostra il totale dei passi può avere bisogno di leggere i passi, senza accedere ai dati sul sonno.

Se un’app ha già copiato i dati nel proprio archivio, la revoca del permesso interrompe gli accessi futuri attraverso Connessione Salute. Per eliminare le copie precedenti bisogna controllare anche l’app che le ha ricevute e il relativo servizio cloud.

### Assistenti vocali

Per valutare un assistente vocale occorre distinguere **rilevamento della parola di attivazione**, **elaborazione della richiesta** e **conservazione della registrazione**. Ogni fase può svolgersi sul dispositivo o coinvolgere un servizio remoto, secondo il prodotto e la funzione.

Disattivare il salvataggio delle registrazioni audio non implica che le richieste successive vengano elaborate interamente sul dispositivo. Verifica separatamente la cronologia testuale, le registrazioni già presenti e le impostazioni dell’assistente effettivamente in uso. Per esempio, Google distingue i controlli dell’Attività web e app da quelli delle app Gemini.

### Domotica e accessi condivisi

Una casa connessa può produrre informazioni sulla presenza delle persone anche senza telecamere. Gli orari di apertura della porta, l’accensione delle luci e i cambiamenti del termostato possono descrivere una routine domestica.

**Esempio — Samsung SmartThings.** L’invito di un membro a una posizione, come *Casa*, può consentirgli di controllare più dispositivi associati a quella posizione. Prima di invitarlo, verifica quali dispositivi comprende e quali permessi riceverà. Quando una persona lascia l’abitazione, controlla anche gli accessi nelle app dei singoli produttori e gli eventuali codici delle serrature.

Una rete Wi-Fi separata per gli oggetti connessi può limitare la comunicazione con computer e telefoni se il router applica regole di isolamento tra le reti. Il solo cambio del nome della rete non garantisce questa separazione. Verifica anche che le funzioni locali necessarie, come il controllo delle luci dal telefono, continuino a funzionare.

## Ripasso — Controlli periodici sullo smartphone

- [ ] Quali app possono conoscere la mia posizione precisa anche quando non le uso?
- [ ] Quali app hanno utilizzato di recente microfono e fotocamera?
- [ ] Le impostazioni di scansione Wi-Fi e Bluetooth sono adatte alle funzioni che uso?
- [ ] Ho verificato la disponibilità dell’ID pubblicità e le librerie delle app più invasive?
- [ ] Con chi condivido la posizione e fino a quando?
- [ ] Quali app possono leggere i dati dello smartwatch? Dove ne conservano una copia?
- [ ] Chi ha ancora accesso alla casa connessa e alle registrazioni degli assistenti vocali?

## Riferimenti essenziali

- Android — [Autorizzazioni delle app](https://support.google.com/android/answer/9431959?hl=it), [dashboard della privacy](https://support.google.com/android/answer/13530434?hl=it) e [impostazioni di localizzazione](https://support.google.com/android/answer/3467281?hl=it).
- Samsung — [Indicatore di fotocamera e microfono sui Galaxy](https://www.samsung.com/it/support/mobile-devices/significato-del-punto-verde-nella-parte-superiore-dello-schermo/) e [membri di SmartThings](https://www.samsung.com/ca/support/apps-services/invite-members-using-the-smartthings-app/).
- [EFF · Localizzazione dei telefoni cellulari](https://ssd.eff.org/module/mobile-phones-location-tracking) e [Google · Condivisione della posizione](https://support.google.com/maps/answer/7326816?hl=it).
- [Google Play · ID pubblicità](https://support.google.com/googleplay/android-developer/answer/6048248?hl=it) e [Exodus Privacy · Metodo di analisi](https://exodus-privacy.eu.org/en/page/faq/).
- Google — [Eliminazione dei dati da Connessione Salute](https://support.google.com/android/answer/12201232?hl=it) e [gestione delle registrazioni audio](https://support.google.com/accounts/answer/6030020?hl=it).
- [Privacy Guides · Panoramica di Android](https://www.privacyguides.org/it/os/android-overview/) e [Apple · Guida alla sicurezza personale](https://support.apple.com/it-it/guide/personal-safety/welcome/web).
