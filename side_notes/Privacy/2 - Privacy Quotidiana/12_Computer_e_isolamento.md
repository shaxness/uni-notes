# Capitolo 12 — Computer e isolamento

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

L’**isolamento** limita le risorse che un programma o un utente può leggere, modificare o utilizzare. Per valutarlo occorre identificare ciò che resta condiviso tra due ambienti, per esempio file, appunti, dispositivi, rete o credenziali.

Un programma eseguito in una macchina virtuale può leggere i documenti che l’utente ha condiviso con quella macchina. Per proteggere la cartella personale, la prima domanda è quindi **quali file devono essere accessibili al programma per svolgere il suo compito?**

## 12.1 Aggiornamenti, provenienza del software e privilegi

La sicurezza di un programma dipende dalla provenienza del pacchetto, dalla disponibilità degli aggiornamenti e dai privilegi con cui viene eseguito.

Su Debian, **APT** verifica la firma dei metadati dei repository e usa le impronte contenute negli indici per controllare i pacchetti scaricati. Questa procedura permette di verificare che il pacchetto corrisponda a quello distribuito dal repository autorizzato. La fiducia nella fonte rimane una scelta dell’amministratore.

Per controllare la provenienza di Firefox ESR si può eseguire questo comando senza privilegi amministrativi.

```bash
apt-cache policy firefox-esr
```

L’output indica la versione installata, quella candidata all’installazione e le fonti note ad APT. Il comando consulta gli indici locali. Se questi sono datati, la versione candidata potrebbe non essere la più recente disponibile.

Il **principio del privilegio minimo** consiste nell’assegnare a ogni programma solo i diritti necessari alla sua funzione. Su Linux, un’applicazione eseguita come utente ordinario può normalmente leggere i documenti accessibili a quell’utente. Anche senza privilegi amministrativi può quindi avere accesso a informazioni riservate.

Una distinzione importante riguarda Docker. Nella configurazione tradizionale, il servizio Docker opera come amministratore. L’appartenenza al gruppo `docker` consente di impartire al servizio operazioni con privilegi equivalenti a quelli di `root`. L’assenza di accesso a `sudo`, da sola, non descrive tutti i poteri dell’account.

## 12.2 Cifratura del disco, blocco schermo e accesso fisico

La **cifratura del disco** protegge i dati memorizzati quando il volume è bloccato. Il **blocco dello schermo** impedisce l’uso ordinario di una sessione già aperta senza una nuova autenticazione.

| Stato del computer | Protezione effettiva |
| --- | --- |
| Spento, con volume cifrato bloccato | Per leggere i dati protetti occorre sbloccare il volume |
| Acceso, con schermo bloccato | L’accesso interattivo è limitato, ma i processi già avviati possono continuare a leggere i file |
| In sospensione nella RAM | La memoria resta alimentata e può contenere le chiavi dei volumi aperti |
| Acceso, con sessione sbloccata | Chi usa la sessione dispone dei permessi dell’utente e può trovare account già autenticati |

Su Debian, **LUKS** è un formato per la gestione dei volumi cifrati. Un controllo preliminare della struttura del disco si può effettuare con il seguente comando.

```bash
lsblk -o NAME,TYPE,FSTYPE,MOUNTPOINTS
```

La voce `crypto_LUKS` indica un contenitore LUKS rilevato. La voce `crypt` nella colonna `TYPE` identifica una mappatura crittografica attiva. Segui la struttura ad albero per capire se il file system montato su `/` o su `/home` si trova all’interno del volume cifrato. Se `/home` non compare separatamente, può appartenere al file system principale.

**La presenza di un volume LUKS non dimostra che tutti i dati siano cifrati.** Controlla anche lo spazio di swap, le altre partizioni e i dischi esterni. Su un computer in dual boot, la protezione del volume Linux non si estende automaticamente ai file salvati nella partizione dell’altro sistema operativo.

Su GNOME, la scorciatoia `Super + L` blocca la sessione. Il blocco automatico è utile per le assenze brevi. Se il rischio principale è il furto del portatile durante un viaggio, lo spegnimento completo offre una protezione maggiore della sospensione per i volumi cifrati che richiedono lo sblocco all’avvio.

## 12.3 Telemetria, registri di sistema e file temporanei

Un’applicazione può produrre tracce dell’attività anche quando l’utente non salva esplicitamente un documento.

| Tipo di dato | Funzione | Esempi di informazioni presenti |
| --- | --- | --- |
| **Telemetria** | Trasmettere misure sul funzionamento o sull’utilizzo del software | Versione, prestazioni, funzioni utilizzate |
| **Registri locali** (*log*) | Documentare eventi e facilitare la diagnosi | Orari, nomi utente, percorsi, messaggi di errore |
| **File temporanei** | Conservare dati di lavoro o consentire il recupero | Bozze, anteprime, copie di salvataggio automatico |
| **Rapporti di arresto anomalo** | Analizzare un errore del programma | Stato del processo ed eventuali porzioni di memoria |

Su Debian con systemd, **journald** raccoglie i messaggi di sistema e dei servizi. Per consultare le ultime venti voci del registro dei servizi del proprio utente, se disponibili, si può usare il comando seguente.

```bash
journalctl --user -n 20 --no-pager
```

L’assenza di risultati può dipendere dalla configurazione del registro o dai permessi. Prima di pubblicare un estratto su un forum di assistenza, controlla se contiene nomi di file, indirizzi email, URL privati o altri dati personali.

In Firefox puoi rivedere le opzioni di raccolta dati in **Impostazioni → Privacy e sicurezza**. Le preferenze di telemetria del browser riguardano i dati inviati a Mozilla. I siti visitati gestiscono separatamente i propri registri.

## 12.4 Linux e Debian — Utenti, permessi, LUKS e AppArmor

Linux applica diversi livelli di controllo. LUKS stabilisce se il volume può essere aperto. Una volta aperto, i permessi del file system stabiliscono quali utenti possono accedere ai dati. **AppArmor** può imporre restrizioni ulteriori a programmi specifici.

### Leggere i permessi

I comandi seguenti mostrano l’identità dell’utente corrente, i gruppi di appartenenza e i permessi della cartella personale.

```bash
id
ls -ld "$HOME"
```

In un risultato come `drwxr-x---`, la prima lettera indica una directory. I nove caratteri successivi si leggono a gruppi di tre, nell’ordine **proprietario, gruppo, altri utenti**.

| Permesso | Su un file | Su una directory |
| --- | --- | --- |
| `r` | Leggere il contenuto | Elencare i nomi delle voci |
| `w` | Modificare il contenuto | Creare, eliminare o rinominare voci, di norma insieme a `x` |
| `x` | Eseguire il file come programma | Attraversare la directory e accedere alle voci di cui si conosce il nome |

Nell’esempio il proprietario dispone di tutti e tre i permessi. Il gruppo può elencare e attraversare la directory. Gli altri utenti non hanno accesso tramite questi permessi. I singoli file possono avere restrizioni ulteriori. Eventuali liste di controllo degli accessi (*ACL*) richiedono una verifica separata.

### Limitare un programma con AppArmor

Un **profilo AppArmor** definisce quali operazioni sono consentite a un programma. Per esempio, un lettore di documenti può essere autorizzato a leggere una cartella di lavoro ed escluso dall’accesso a una cartella contenente chiavi private, anche se entrambe appartengono allo stesso utente.

In modalità *enforce* il sistema applica le restrizioni del profilo. In modalità *complain* registra normalmente le operazioni che violerebbero le regole, con alcune eccezioni per i divieti espliciti. La presenza di AppArmor sul computer non implica che ogni applicazione sia coperta da un profilo attivo.

## 12.5 Sandbox, container, macchine virtuali e isolamento delle attività

Una **sandbox** è un ambiente che limita le risorse accessibili a un programma. I container e le macchine virtuali possono essere usati per realizzare forme di isolamento con confini differenti.

| Tecnologia | Che cosa separa | Che cosa rimane condiviso |
| --- | --- | --- |
| **Flatpak** | Accesso dell’app a file, dispositivi e servizi, secondo i permessi | Kernel del sistema e risorse autorizzate |
| **Docker** | Vista dei processi, rete e file system secondo la configurazione | Kernel Linux dell’host, cartelle montate e servizi esposti |
| **Macchina virtuale** | Sistema operativo ospite con un proprio kernel | Hardware mediato dall’hypervisor ed eventuali integrazioni con l’host |

### Flatpak — Controllare i permessi di un’applicazione

Flatpak è utile per limitare l’accesso delle applicazioni desktop ai file personali. I **portali** permettono, per esempio, di concedere accesso al documento scelto tramite una finestra di selezione senza esporre tutta la cartella personale.

Se Flatpak è installato, puoi elencare le applicazioni e controllare i permessi statici di una di esse.

```bash
flatpak list --app
flatpak info --show-permissions org.gimp.GIMP
```

Il secondo comando presuppone che GIMP sia installato tramite Flatpak. Puoi sostituire `org.gimp.GIMP` con l’identificatore di un’app presente nel primo elenco. Controlla in particolare la voce `filesystems`. Il valore `home` indica un accesso ampio alla cartella personale. Il comando non riepiloga tutte le autorizzazioni concesse dinamicamente tramite i portali.

### Docker — Valutare le cartelle condivise

Un **bind mount** rende una cartella dell’host disponibile all’interno del container. Se il montaggio è in lettura e scrittura e i permessi lo consentono, il programma nel container può modificare anche i file originali.

Per convertire un documento, per esempio, è preferibile rendere disponibile una cartella contenente soltanto la copia da elaborare, in sola lettura, e una seconda cartella vuota per i risultati. La sola lettura tutela l’integrità degli originali. Se il programma dispone di accesso alla rete, rimane possibile la trasmissione dei dati letti.

### GNOME Boxes — Separare un ambiente di lavoro

**[GNOME Boxes](https://help.gnome.org/users/gnome-boxes/stable/index.html.en)** è una scelta pratica su Debian con GNOME per provare un altro sistema operativo o mantenere un ambiente di studio separato. Per le macchine virtuali locali utilizza tecnologie come QEMU, KVM e libvirt.

Prima di attivare cartelle condivise, appunti bidirezionali o dispositivi USB, valuta quali scambi servono davvero. Una macchina virtuale con accesso all’intera cartella personale conserva un kernel separato, ma offre ai programmi ospiti un percorso diretto verso quei documenti.

## 12.6 Sistemi live, persistenza e Qubes OS

Un **sistema live** si avvia da un supporto esterno, come una chiavetta USB, senza richiedere l’installazione sul disco interno. In una sessione live ordinaria, le modifiche apportate all’ambiente di lavoro sono generalmente temporanee.

La **persistenza** consente di conservare tra un avvio e l’altro dati o configurazioni selezionati. Un sistema live senza persistenza può comunque scrivere su un disco interno montato o salvare dati su un servizio remoto. La fine della sessione non annulla queste operazioni.

| Strumento | Quando sceglierlo | Limite principale |
| --- | --- | --- |
| [Debian Live](https://www.debian.org/CD/live/) | Provare Debian o utilizzare temporaneamente un ambiente distinto dal sistema installato | La sessione può accedere ai dischi montati e ai servizi online |
| [Qubes OS](https://doc.qubes-os.org/en/latest/introduction/intro.html) | Separare stabilmente attività con requisiti di fiducia differenti | Richiede hardware compatibile e una gestione consapevole degli scambi tra ambienti |

**Qubes OS** usa l’hypervisor Xen per organizzare il desktop in ambienti isolati chiamati *qube*. Si possono dedicare ambienti distinti alla posta personale, al lavoro e alla consultazione di documenti esterni. Un *disposable* è un ambiente temporaneo le cui modifiche locali vengono scartate alla chiusura.

La distinzione fondamentale è la durata della separazione. Debian Live permette di avviare un ambiente alternativo. Qubes OS consente di lavorare contemporaneamente in più ambienti separati. In entrambi i casi, accedere allo stesso account online può collegare le attività agli occhi del servizio.

## Ripasso — Quale protezione scegliere?

| Obiettivo | Misura da valutare |
| --- | --- |
| Proteggere i file in caso di furto del portatile | LUKS sui volumi interessati e spegnimento completo |
| Separare persone che usano lo stesso computer | Account Linux distinti e permessi sulle cartelle |
| Limitare l’accesso di un’app ai documenti | Flatpak con permessi mirati o profilo AppArmor |
| Eseguire un servizio con dipendenze proprie | Container con accessi limitati alle risorse dell’host |
| Provare un sistema operativo con un kernel separato | Macchina virtuale con GNOME Boxes |
| Avviare un ambiente temporaneo da USB | Debian Live |
| Separare stabilmente più attività sul desktop | Qubes OS |

## Riferimenti essenziali

- Debian — [Sicurezza di APT](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html), [permessi Linux](https://www.debian.org/doc/manuals/debian-reference/ch01.en.html), [cryptsetup e LUKS](https://manpages.debian.org/trixie/cryptsetup-bin/cryptsetup.8.en.html) e [AppArmor](https://manpages.debian.org/trixie/apparmor/apparmor.7.en.html).
- [GNOME · Blocco automatico](https://help.gnome.org/gnome-help/privacy-screen-lock.html), [systemd · journalctl](https://manpages.debian.org/trixie/systemd/journalctl.1.en.html) e [Firefox · Telemetria](https://support.mozilla.org/en-US/kb/telemetry-clientid).
- Flatpak — [Permessi della sandbox](https://docs.flatpak.org/en/latest/sandbox-permissions.html) e [flatpak info](https://manpages.debian.org/trixie/flatpak/flatpak-info.1.en.html).
- Docker — [Sicurezza del motore](https://docs.docker.com/engine/security/), [gruppo docker](https://docs.docker.com/engine/install/linux-postinstall/) e [bind mount](https://docs.docker.com/engine/storage/bind-mounts/).
- [GNOME Boxes · Tecnologie utilizzate](https://help.gnome.org/users/gnome-boxes/stable/supported-protocols.html.en), [Debian Live · Persistenza](https://live-team.pages.debian.net/live-manual/html/live-manual/customizing-run-time-behaviours.en.html) e [Qubes OS · Ambienti temporanei](https://doc.qubes-os.org/en/latest/user/how-to-guides/how-to-use-disposables.html).
