# Capitolo 4 — Protezione dei dati

*Privacy e anonimato su Internet · Parte I*

La **cifratura** trasforma un dato leggibile (*testo in chiaro*) in un dato cifrato mediante un algoritmo e una chiave. La **decifratura** permette di recuperare il dato originale con la chiave appropriata.

Per valutare la protezione di un sistema occorre individuare **dove il dato viene cifrato, dove torna leggibile e chi controlla le chiavi**. Queste tre informazioni permettono di capire, per esempio, se il gestore di un servizio cloud può leggere i documenti degli utenti.

## 4.1 Cifratura a riposo, in transito e end-to-end

La cifratura **a riposo** protegge i dati memorizzati. La cifratura **in transito** li protegge durante il trasferimento. L’espressione **end-to-end** indica quali soggetti possono decifrare il contenuto lungo l’intero percorso della comunicazione.

| Protezione | Esempio | Chi può leggere il contenuto? |
| --- | --- | --- |
| A riposo | Disco di un portatile cifrato con LUKS | Chi riesce a sbloccare il volume e dispone dei permessi di lettura |
| In transito | Browser collegato a un sito tramite HTTPS | Il browser e il server su cui termina la connessione TLS |
| End-to-end | Messaggio cifrato sul dispositivo del mittente e decifrato su quelli dei destinatari | I dispositivi autorizzati dei partecipanti |

Le tre protezioni possono coesistere. Un’app di messaggistica può cifrare un messaggio sul telefono, inviarlo al servizio tramite TLS e conservarne una copia locale su un dispositivo con memoria cifrata.

### Esempio — Archiviazione nel cloud

Consideriamo due servizi che dichiarano di cifrare i documenti sia in transito sia a riposo.

- **Cifratura lato server.** Il servizio riceve il documento tramite HTTPS, lo cifra prima di salvarlo e gestisce le chiavi. Se può usare quelle chiavi per decifrarlo, ha la capacità tecnica di leggerlo.
- **Cifratura lato client con chiavi sotto il controllo esclusivo dell’utente.** Il dispositivo cifra il documento prima dell’invio. Il servizio riceve il file già cifrato e non dispone delle chiavi per leggerne il contenuto.

Nel secondo caso il gestore potrebbe comunque conoscere la dimensione del file, l’ora del caricamento e, se il programma lo lascia in chiaro, il nome del documento.

## 4.2 Chiavi, certificati e autenticità dell’interlocutore

Una **chiave crittografica** è un parametro usato da un algoritmo per eseguire un’operazione, come cifrare un messaggio o verificarne la firma.

| Sistema | Chiavi | Impiego tipico |
| --- | --- | --- |
| **Simmetrico** | Una chiave segreta condivisa tra chi cifra e chi decifra | Cifratura di file e del traffico di una sessione |
| **Asimmetrico** | Una coppia di chiavi correlate, una pubblica e una privata | Firme digitali, accordo sulle chiavi e cifratura a chiave pubblica |

Nella cifratura a chiave pubblica, il mittente usa la **chiave pubblica del destinatario** e il destinatario decifra con la propria **chiave privata**. In uno schema di firma, invece, l’autore firma con la propria chiave privata e gli altri verificano la firma con la chiave pubblica corrispondente.

Resta un problema di autenticità. Se ricevo una chiave pubblica accompagnata dal nome di una persona, come posso verificare che appartenga proprio a lei?

### Certificati e HTTPS

Un **certificato digitale** associa una chiave pubblica a uno o più identificatori, per esempio i nomi di dominio di un sito. Nella normale autenticazione di un server web con TLS 1.3, il browser esegue tre controlli fondamentali.

1. Verifica la validità temporale del certificato e la catena di firme fino a un’autorità di certificazione considerata attendibile.
2. Controlla che il certificato sia valido per il nome del sito richiesto.
3. Verifica la firma con cui il server dimostra di possedere la chiave privata corrispondente.

Durante l’apertura della connessione, browser e server ricavano chiavi simmetriche di sessione per proteggere il traffico. **Un certificato valido autentica il dominio richiesto.** Anche un sito ingannevole può avere un certificato valido per il proprio dominio.

Nelle app di messaggistica l’utente può talvolta verificare le chiavi di un contatto confrontando un **codice di sicurezza** di persona o tramite un canale indipendente già autenticato.

## 4.3 Integrità, firme digitali e funzioni hash

L’**integrità** riguarda la possibilità di rilevare modifiche ai dati. L’**autenticità dell’origine** riguarda la possibilità di verificare da quale soggetto o chiave provengono. La **riservatezza** riguarda chi può leggerli.

Una funzione hash crittografica, come SHA-256, calcola a partire da un dato un’impronta (*digest*) di lunghezza fissa. SHA-256 produce 256 bit, rappresentabili con 64 caratteri esadecimali. Lo stesso file produce sempre la stessa impronta.

| Strumento | Che cosa consente di verificare? | Requisito |
| --- | --- | --- |
| **Hash** | Corrispondenza del file con un’impronta di riferimento | Impronta di riferimento attendibile |
| **MAC** (*Message Authentication Code*) | Integrità e provenienza da un soggetto che conosce il segreto condiviso | Chiave segreta condivisa |
| **Firma digitale** | Integrità e provenienza dalla chiave privata di firma | Chiave pubblica autentica del firmatario |

Con un MAC, anche chi verifica possiede il segreto necessario a generare un codice valido. Con una firma digitale, la chiave pubblica consente la verifica e può essere distribuita liberamente.

La **cifratura autenticata** (*AEAD*) combina riservatezza e controllo d’integrità. Può inoltre proteggere da modifiche alcuni dati associati, come un’intestazione, lasciandoli leggibili. Se la verifica fallisce, il destinatario deve scartare il messaggio.

### Esempio — Verificare un’immagine Debian

Debian distribuisce le immagini ISO insieme a un elenco di impronte e alla firma digitale dell’elenco. I due controlli hanno funzioni diverse.

1. La **firma** permette di verificare che l’elenco provenga da una chiave di firma Debian riconosciuta come autentica.
2. Il confronto dell’**hash** calcolato sul file scaricato con quello nell’elenco verifica che l’immagine corrisponda alla versione indicata.

Se si confronta il file con un’impronta di provenienza incerta, rimane irrisolta la questione dell’autenticità della fonte.

## 4.4 Custodia delle chiavi e recupero dei dati

Una **password** è un segreto che l’utente può ricordare. Una **chiave di cifratura** può essere generata casualmente dal software e conservata in forma protetta. Nei sistemi di cifratura del disco, la password può servire a sbloccare la chiave che protegge il volume.

Questa separazione spiega perché, in sistemi come LUKS, è possibile cambiare la password senza cifrare nuovamente tutti i dati del disco.

| Operazione | Scopo |
| --- | --- |
| **Custodia** | Limitare l’accesso alle chiavi segrete e private ai soggetti autorizzati |
| **Recupero** | Predisporre un metodo alternativo di accesso in caso di smarrimento della password o del dispositivo |
| **Backup** | Conservare una copia dei dati e verificare che sia possibile ripristinarla e decifrarla |
| **Sostituzione** | Adottare nuove chiavi quando quelle precedenti risultano compromesse |

**Recuperare l’account e recuperare i dati sono operazioni distinte.** Un servizio può consentire di reimpostare la password di accesso senza poter decifrare i vecchi documenti. Se l’unica copia della chiave è andata persa e manca un metodo di recupero, anche un backup integro può risultare inutilizzabile.

Una chiave di recupero va custodita separatamente dal dispositivo protetto. Se l’unica copia si trova sul disco cifrato che deve sbloccare, sarà inaccessibile proprio quando servirà.

## 4.5 Dispositivi compromessi e limiti della cifratura

Un **dispositivo compromesso** è un dispositivo sul quale un soggetto non autorizzato ha acquisito capacità di accesso o controllo. Le conseguenze dipendono dai privilegi ottenuti e dal momento in cui i dati diventano leggibili.

La cifratura del disco protegge i dati di un portatile spento con il volume bloccato. Dopo lo sblocco, il sistema operativo rende i file leggibili alle applicazioni autorizzate. Un programma che dispone degli stessi permessi dell’utente può quindi accedere ai file che l’utente è autorizzato a leggere.

Lo stesso principio vale per la messaggistica end-to-end. Il testo è disponibile sul dispositivo del mittente prima della cifratura e su quello del destinatario dopo la decifratura. Anche le anteprime delle notifiche e le copie di backup possono esporlo, secondo la loro configurazione.

## Ripasso

| Protezione attiva | Che cosa resta da verificare? |
| --- | --- |
| Disco cifrato | Il volume è bloccato? Chi può leggere i file dopo lo sblocco? |
| HTTPS | Il dominio è quello previsto? Quali dati riceve il server? |
| Cifratura end-to-end | Quali dispositivi hanno le chiavi? Come sono protetti i backup? |
| Hash corrispondente | L’impronta di riferimento proviene da una fonte autentica? |
| Firma valida | La chiave pubblica appartiene al firmatario atteso? |
| Backup cifrato | La chiave sarà disponibile anche se il dispositivo originale andrà perso? |

## Riferimenti essenziali

- [EFF · What Should I Know About Encryption?](https://ssd.eff.org/module/what-should-i-know-about-encryption) — Tipi di cifratura e limiti della protezione.
- [Privacy Guides · Software di crittografia](https://www.privacyguides.org/it/encryption/) — Cifratura di file e dischi.
- [RFC 8446 · TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) e [RFC 9525 · Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html) — Autenticazione del server e identità del servizio.
- [RFC 5116 · Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116.html) — Cifratura autenticata con dati associati.
- [NIST · FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) e [SP 800-57, parte 1](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — Firme digitali e gestione delle chiavi.
- [Debian · Verificare l’autenticità delle immagini](https://www.debian.org/CD/verify.it.html) — Verifica delle firme e delle impronte delle immagini ISO.
- [Debian · cryptsetup-luksChangeKey](https://manpages.debian.org/trixie/cryptsetup-bin/cryptsetup-luksChangeKey.8.en.html) — Gestione della frase di accesso a un volume LUKS.
