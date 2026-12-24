# Capitolo 5 — Account e identità separate

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

**Separare le identità** significa limitare i collegamenti tra attività svolte in contesti diversi. **Proteggere un account** significa impedire accessi indesiderati e conservarne il controllo anche dopo la perdita di un dispositivo.

I due obiettivi richiedono misure diverse. Un alias email riduce il riutilizzo dello stesso indirizzo tra servizi. Una password unica impedisce che la divulgazione della password di un servizio esponga automaticamente gli altri account.

## 5.1 Email principale, alias, numeri di telefono e nomi utente

La **casella email principale** è spesso il punto di recupero di molti account. Chi ne ottiene il controllo può ricevere i link di reimpostazione delle password. Per questo la casella e i suoi metodi di recupero hanno priorità nella protezione degli accessi.

Un **alias email** è un indirizzo alternativo che recapita i messaggi a una casella esistente. Assegnando un alias diverso a ogni servizio, si può interrompere l’inoltro da un singolo indirizzo senza cambiare gli altri.

| Soluzione | Vantaggio | Limite |
| --- | --- | --- |
| Indirizzo con suffisso, come `nome+forum@example.org` | Facilita i filtri di posta, se il provider lo supporta | L’indirizzo di base è facilmente riconoscibile |
| Alias casuale per servizio | I siti ricevono indirizzi diversi | Il gestore degli alias conosce la destinazione dell’inoltro |
| Caselle indipendenti | Permettono di separare credenziali, accessi e recupero | Richiedono manutenzione e controlli distinti |

Anche il **numero di telefono**, il **nome utente** e la **foto del profilo** possono collegare due account. Un numero usato per il recupero può essere noto alla piattaforma anche quando è nascosto agli altri utenti. Uno pseudonimo raro riutilizzato su più siti, invece, è un indizio visibile a chiunque consulti i profili pubblici.

**Applicazione consigliata — [SimpleLogin](https://simplelogin.io/).** È utile per iscriversi a negozi, forum e newsletter con un indirizzo diverso per ciascun servizio. Permette anche di rispondere tramite l’alias. Prima di disattivarlo, verifica se serve ancora per ricevere codici o recuperare l’account. Se tutti gli alias confluiscono nella stessa casella, la sicurezza degli account continua a dipendere da quella casella.

## 5.2 Accesso federato e collegamento tra servizi

L’**accesso federato** permette a un servizio di affidare la verifica dell’identità a un altro soggetto, chiamato *Identity Provider* (IdP). Un esempio è il pulsante «Accedi con Google».

Con **OpenID Connect**, il funzionamento essenziale è il seguente.

1. Il sito indirizza l’utente al gestore dell’identità.
2. Il gestore autentica l’utente o riconosce una sessione già attiva.
3. Il sito riceve e verifica un’attestazione digitale chiamata *ID token*, che contiene un identificatore dell’utente e può includere altri dati, come l’email.

Il sito non riceve la password dell’account usato per l’accesso. Il gestore dell’identità può però sapere a quale servizio l’utente sta accedendo. Inoltre, se quell’account viene sospeso o diventa inaccessibile, l’utente può perdere l’unica via di accesso a più servizi.

**Autenticazione** e **autorizzazione** rispondono a domande diverse. La prima verifica chi sta accedendo. La seconda stabilisce quali operazioni sono consentite. Un’app può usare OpenID Connect per riconoscerti e chiedere, tramite OAuth 2.0, il permesso di leggere il calendario. Conviene valutare separatamente le due richieste.

**Criterio di scelta.** Per un portale universitario può essere utile l’identità istituzionale. Per un archivio personale da conservare dopo la laurea, è preferibile un accesso che resti sotto il proprio controllo anche quando l’ateneo disattiverà l’account.

## 5.3 Profili separati per lavoro, vita privata e attività pseudonime

Un **profilo del browser** raccoglie dati locali come cookie, cronologia, estensioni e credenziali salvate. Profili distinti consentono di mantenere aperte sessioni diverse dello stesso sito e riducono la probabilità di usare per errore l’account sbagliato.

| Profilo | Account e attività | Accorgimento utile |
| --- | --- | --- |
| Università o lavoro | Portali, documenti condivisi, posta istituzionale | Usare un colore riconoscibile per la finestra |
| Personale | Posta privata, acquisti e servizi quotidiani | Mantenere autonomi i metodi di recupero |
| Pseudonimo | Forum e comunità pubbliche | Evitare di riutilizzare avatar e nomi distintivi degli altri profili |

**Applicazione consigliata — [Firefox](https://support.mozilla.org/it/kb/Gestione%20dei%20profili).** Su Debian puoi digitare `about:profiles` nella barra degli indirizzi e creare un profilo per ciascun contesto che vuoi separare. Prima di attivare la sincronizzazione, controlla quali dati verranno condivisi tramite l’account Mozilla.

I profili separano i dati locali del browser. I siti possono comunque osservare lo stesso indirizzo IP pubblico o caratteristiche simili del dispositivo. Inoltre, chi usa lo stesso account del sistema operativo può generalmente aprire gli altri profili. Su un computer condiviso tra persone diverse è preferibile creare utenti distinti del sistema operativo.

## 5.4 Password uniche, gestori di password e passkey

Una **password unica** viene utilizzata per un solo account. Un **gestore di password** genera credenziali casuali, le conserva in un archivio cifrato e può compilare i moduli di accesso in base al sito visitato. Per proteggere l’archivio è importante scegliere una frase di accesso principale lunga, unica e memorizzabile.

### Quale gestore scegliere?

| Applicazione | Quando sceglierla | Aspetto da gestire |
| --- | --- | --- |
| [KeePassXC](https://keepassxc.org/) | Usi soprattutto Debian e vuoi conservare le credenziali in un file cifrato locale | Devi organizzare le copie di sicurezza e l’eventuale sincronizzazione |
| [Bitwarden](https://bitwarden.com/help/vault-sync/) | Alterni computer e smartphone e vuoi ritrovare le credenziali aggiornate su entrambi | Devi proteggere l’account e predisporre un metodo di accesso in caso di perdita del telefono |

Su Debian 13, se vuoi integrare KeePassXC con Firefox, controlla che sia installata la variante `keepassxc-full`, che include il supporto per l’integrazione con il browser. L’estensione corrispondente è **KeePassXC-Browser**.

### Come funziona una passkey

Una **passkey** è una credenziale basata su una coppia di chiavi crittografiche associata a un servizio. Il servizio registra la chiave pubblica. Il dispositivo o il gestore di credenziali custodisce quella privata.

Durante l’accesso, il servizio invia una richiesta contenente un valore casuale. L’utente autorizza l’operazione, per esempio tramite PIN o impronta digitale. Il dispositivo firma i dati della richiesta e il servizio verifica la firma. I dati biometrici restano sul dispositivo.

Le passkey resistono al **phishing** perché il browser verifica il dominio per cui la credenziale può essere utilizzata. Un sito con un nome simile a quello autentico non può richiedere validamente la passkey dell’originale.

Le passkey possono essere **sincronizzate** tra dispositivi oppure **vincolate** a un singolo dispositivo, come una chiave fisica. La distinzione è importante se si perde il telefono o si cambia computer.

## 5.5 Secondo fattore, chiavi fisiche e codici di recupero

L’**autenticazione a più fattori** (MFA) combina fattori di categorie diverse. Le principali sono conoscenza, possesso e caratteristiche biometriche. Una password e un PIN appartengono entrambi alla prima categoria. Una password e un codice generato da un’app configurata sul telefono combinano invece conoscenza e possesso.

| Metodo | Funzionamento | Limite principale |
| --- | --- | --- |
| SMS | Il servizio invia un codice al numero registrato | Dipende dal controllo del numero ed è esposto al phishing |
| TOTP | App e servizio calcolano un codice temporaneo usando un segreto condiviso e l’ora | Il codice può essere inserito per errore in un sito falso |
| Chiave fisica FIDO2 | Il dispositivo autorizza un’operazione crittografica legata al dominio | Richiede un metodo alternativo se la chiave viene persa |

**Applicazione consigliata — [Aegis Authenticator](https://getaegis.app/) per Android.** È utile quando il servizio supporta i codici TOTP. Funziona anche senza connessione e permette di esportare un backup cifrato. Conservane una copia fuori dal telefono e verifica di avere la password necessaria per ripristinarlo.

Per la posta principale e il gestore di password, preferisci una passkey o una chiave FIDO2 quando il servizio le supporta. Prima di affidarti a un solo dispositivo, registra un’alternativa e conserva gli eventuali **codici di recupero** in un luogo protetto e accessibile anche senza quel dispositivo.

## 5.6 Sessioni attive, app autorizzate e phishing

Una **sessione** permette al servizio di riconoscere l’utente dopo l’accesso, spesso tramite un cookie. Un’**autorizzazione** può invece consentire a un’app esterna di continuare ad accedere a determinati dati anche dopo la chiusura del browser.

Per controllare un account occorre quindi esaminare due elenchi distinti.

- **Sessioni e dispositivi.** Verifica gli accessi recenti e termina le sessioni che non riconosci o che appartengono a dispositivi ceduti.
- **Applicazioni autorizzate.** Controlla i permessi concessi e revoca quelli superflui. La revoca può interrompere l’accesso futuro senza cancellare i dati già copiati dall’app.

Il **phishing** induce l’utente a consegnare credenziali, approvare accessi o concedere permessi con l’inganno. Se un messaggio richiede un intervento urgente sull’account, apri direttamente l’app o il sito già noto. Anche una pagina di autorizzazione autentica può presentare richieste eccessive da parte di un’app ingannevole.

## Ripasso — Quale misura scegliere?

| Obiettivo | Misura da valutare |
| --- | --- |
| Ridurre il riutilizzo dell’email principale | Un alias SimpleLogin per servizio |
| Evitare di pubblicare con l’account sbagliato | Profili Firefox distinti e riconoscibili |
| Gestire password uniche | KeePassXC per l’archivio locale o Bitwarden per la sincronizzazione integrata |
| Resistere al phishing durante l’accesso | Passkey o chiave FIDO2 |
| Aggiungere un secondo fattore quando è disponibile il TOTP | Aegis su Android con backup cifrato |
| Recuperare l’account dopo la perdita del telefono | Metodo alternativo già registrato e codici di recupero separati |
| Interrompere accessi indesiderati | Controllo sia delle sessioni sia delle autorizzazioni |

## Riferimenti essenziali

- Privacy Guides — [Creazione degli account](https://www.privacyguides.org/it/basics/account-creation/), [gestori di password](https://www.privacyguides.org/it/passwords/) e [autenticazione a più fattori](https://www.privacyguides.org/it/basics/multi-factor-authentication/).
- [OpenID Foundation · How OpenID Connect Works](https://openid.net/developers/how-connect-works/) — Accesso federato e identità.
- [Debian 13 · KeePassXC](https://packages.debian.org/trixie/keepassxc-full) — Integrazione con il browser.
- [FIDO Alliance · Passkeys](https://fidoalliance.org/passkeys/) e [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) — Autenticazione e resistenza al phishing.
- [Aegis · Documentazione del progetto](https://github.com/beemdevelopment/Aegis) — Codici temporanei e backup.
- Guida di Google — [Dispositivi con accesso all’account](https://support.google.com/accounts/answer/3067630?hl=it) e [collegamenti con app esterne](https://support.google.com/accounts/answer/13533235?hl=it).
