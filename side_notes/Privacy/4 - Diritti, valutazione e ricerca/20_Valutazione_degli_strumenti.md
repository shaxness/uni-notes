# Capitolo 20 — Valutazione degli strumenti

*Privacy e anonimato su Internet · Parte IV — Diritti, valutazione e ricerca*

Per valutare uno strumento di privacy, trasforma la promessa del fornitore in una **domanda verificabile**. «Questa VPN è privata?» può significare almeno tre cose. Il sito vede il mio IP domestico? Il gestore conserva lo storico delle destinazioni? Se il tunnel cade, il dispositivo torna a comunicare direttamente?

Una prova dal browser può aiutare a rispondere alla prima domanda. Per la seconda servono informazioni sui sistemi del gestore. La terza dipende dal comportamento del programma e del sistema operativo in caso di interruzione. **Ogni conclusione richiede una prova pertinente.**

## 20.1 Modello di finanziamento, proprietà e conflitti di interesse

Il **modello di finanziamento** descrive come un progetto copre i costi di sviluppo, manutenzione e gestione. È utile per capire quali incentivi economici possono influire sulle scelte tecniche e commerciali.

| Modello | Che cosa verificare |
| --- | --- |
| Abbonamento | Quali dati di fatturazione rimangono associati all’account e chi gestisce i pagamenti? |
| Piano gratuito finanziato dagli abbonati | Quali differenze di raccolta dati e protezione esistono tra i piani? |
| Pubblicità | Gli annunci dipendono dal contenuto corrente o da un profilo costruito nel tempo? |
| Donazioni e finanziamenti istituzionali | Chi finanzia il progetto e come viene garantita la manutenzione? |
| Provvigioni sulle vendite | Chi pubblica il confronto guadagna se il lettore sceglie un determinato prodotto? |

La gratuità, da sola, non dimostra che un servizio venda i dati. Un abbonamento, a sua volta, può coesistere con telemetria, profilazione e accordi commerciali.

### Chi controlla il servizio?

Distingui il **marchio** dalla società che stipula il contratto, dall’eventuale gruppo proprietario e dai fornitori che gestiscono parti dell’infrastruttura. Le condizioni del servizio e l’informativa aiutano a identificare i soggetti coinvolti.

Un **conflitto di interesse** si presenta quando chi formula una valutazione ha anche un interesse economico nel suo esito. Se un sito confronta cinque VPN e riceve una commissione solo da due, cerca i criteri di selezione, i risultati delle prove e le condizioni di affiliazione. Una classifica priva di questi elementi è difficile da verificare.

## 20.2 Informativa, dati raccolti, telemetria e promesse no-log

Una dichiarazione *no-log* ha un significato preciso solo se specifica **quali dati sono esclusi dalla registrazione**, quali vengono conservati e per quanto tempo. Nel caso di una VPN, conviene separare almeno quattro categorie.

| Categoria | Esempi | Domanda decisiva |
| --- | --- | --- |
| Attività | Destinazioni IP e richieste DNS | È possibile ricostruire i servizi visitati? |
| Connessione | IP di origine, orari, server scelto, volume | È possibile associare una sessione a un account? |
| Diagnostica | Errori, versione del programma, identificatori di installazione | Gli eventi si possono collegare nel tempo? |
| Amministrazione | Email, fatture, pagamenti, assistenza | Quali informazioni identificano il cliente anche in assenza di registri di navigazione? |

Un gestore può dichiarare di non conservare le destinazioni visitate e registrare comunque la data dell’ultimo accesso. Le due affermazioni sono compatibili. Il valore della garanzia dipende da quale informazione vuoi proteggere.

### Come leggere una dichiarazione sulla telemetria

La **telemetria** è l’invio di misure sul funzionamento o sull’utilizzo del software. Per valutarla, cerca il contenuto trasmesso, la frequenza, la presenza di identificatori e le impostazioni predefinite.

**Esempio — Firefox.** Mozilla distingue la raccolta dei dati tecnici e di interazione dal segnale giornaliero usato per stimare il numero di utenti attivi. Disattivare la prima opzione lascia un controllo separato per il secondo. In *Impostazioni → Privacy e sicurezza*, esamina quindi le singole voci relative alla raccolta dati.

Se un’informativa usa soltanto l’espressione «dati anonimi», verifica come vengono prodotti. Un codice casuale stabile può permettere di riunire mesi di utilizzo sotto lo stesso profilo anche quando il nome dell’utente è assente.

## 20.3 Codice aperto, build riproducibili e aggiornamenti

Un programma **open source** rende disponibile il codice sorgente con una licenza che ne permette lo studio, la modifica e la redistribuzione. Per valutare il programma installato bisogna distinguere il sorgente pubblicato, il pacchetto distribuito e il software eseguito sui server.

| Verifica | Che cosa dimostra | Che cosa rimane incerto |
| --- | --- | --- |
| Sorgente pubblico | Il codice disponibile può essere esaminato | Se qualcuno abbia controllato le parti rilevanti |
| Firma del pacchetto o dei metadati del repository | Il pacchetto corrisponde a quello distribuito dalla fonte autenticata | Se sia stato prodotto proprio dal sorgente pubblicato |
| Build riproducibile | A parità di sorgente, ambiente e istruzioni si possono ottenere artefatti identici bit per bit | Se il codice rispetti le promesse di privacy |
| Ricompilazione indipendente coincidente | Il risultato ricostruito coincide con lo specifico pacchetto confrontato | Come siano configurati i server del fornitore |

Una **build** è il processo che trasforma il sorgente negli artefatti distribuiti. Se due compilazioni differiscono, la causa può essere un orario incorporato nel file, una diversa versione del compilatore o una dipendenza. La differenza richiede una spiegazione prima di trarre conclusioni sulla provenienza del pacchetto.

### Esempio pratico su Debian

[reproduce.debian.net](https://reproduce.debian.net/) pubblica i risultati dei tentativi di ricostruire i pacchetti distribuiti da Debian. Per confrontare un risultato con il proprio sistema occorre identificare pacchetto, versione e architettura. Se usi Firefox ESR, puoi leggere questi dati senza privilegi amministrativi.

```bash
dpkg-query -W -f='${Package} ${Version} ${Architecture}\n' firefox-esr
apt-cache policy firefox-esr
```

Il primo comando mostra i dati del pacchetto installato. Il secondo permette di confrontare la versione installata con quella candidata secondo gli indici APT locali. Un rapporto relativo a una versione o architettura diversa non verifica direttamente la tua copia.

Per gli **aggiornamenti**, considera anche chi distribuisce le correzioni. Debian può applicare una correzione a una versione stabile senza adottare l’ultima versione principale pubblicata dallo sviluppatore. Per interpretare il numero di versione consulta gli [avvisi di sicurezza Debian](https://www.debian.org/security/).

## 20.4 Audit — Indipendenza, perimetro, data e correzioni

Un **audit** è una valutazione condotta secondo obiettivi e criteri definiti. L’espressione «servizio sottoposto ad audit» lascia aperta la domanda più importante. Quale affermazione è stata effettivamente verificata?

Per leggere un rapporto, individua cinque elementi.

1. **Indipendenza.** Chi ha eseguito la verifica, chi l’ha commissionata e quali rapporti esistono tra le parti?
2. **Perimetro.** Quali componenti, versioni, piattaforme e configurazioni erano inclusi? Quali erano esclusi?
3. **Periodo.** Quando si sono svolte le verifiche? Il prodotto è cambiato da allora?
4. **Metodo.** I revisori hanno esaminato sorgenti, configurazioni dei server, registri operativi o soltanto documentazione?
5. **Correzioni.** Quali problemi sono stati risolti? Un revisore ha verificato le modifiche successive?

### Caso reale — L’audit delle applicazioni Mullvad del 2024

Nel [resoconto pubblicato l’11 dicembre 2024](https://mullvad.net/en/blog/the-report-for-the-2024-security-audit-of-the-app-is-now-available), Mullvad riferisce che quattro specialisti di X41 D-Sec hanno esaminato le applicazioni VPN sulle piattaforme supportate tra il 23 ottobre e il 28 novembre 2024. L’attività ha incluso l’esame del codice sorgente e prove sulle applicazioni. Il resoconto riporta anche la verifica delle correzioni apportate durante l’esame.

| Domanda | Conclusione sostenuta dal resoconto |
| --- | --- |
| Le applicazioni sono state esaminate da un soggetto esterno? | Sì, nel periodo e nel perimetro indicati |
| Sono state verificate delle correzioni? | Sì, il resoconto riferisce un controllo delle modifiche |
| Il gestore conserva registri delle destinazioni sui server? | La verifica delle applicazioni non basta per rispondere |
| La versione installata oggi è identica a quella esaminata? | Occorre confrontare versioni e modifiche successive |

Quando è disponibile il rapporto tecnico integrale, confrontalo con il comunicato del fornitore. Il comunicato riassume i risultati. Il rapporto permette di esaminare le esclusioni, le condizioni di prova e gli eventuali problemi rimasti aperti.

## 20.5 Rapporti di trasparenza e richieste delle autorità

Un **rapporto di trasparenza** descrive le richieste di informazioni ricevute da un’organizzazione e il modo in cui sono state gestite. Prima di confrontare due servizi, controlla l’unità di misura. Una richiesta può coinvolgere più account e uno stesso account può essere oggetto di più richieste.

Occorre inoltre distinguere una richiesta respinta per motivi procedurali da una richiesta alla quale il gestore non può rispondere perché non dispone dei dati richiesti. Le due situazioni possono produrre lo stesso risultato statistico per ragioni diverse.

### Caso reale — Come interpretare un dato di Proton VPN

Per il **2024**, il [rapporto di trasparenza di Proton](https://proton.me/legal/transparency) riporta nella sezione dedicata a Proton VPN 53 ordini ricevuti e 53 respinti. Il gestore precisa che conteggia le richieste pervenute attraverso i canali ufficiali svizzeri e che le richieste riguardavano l’identificazione di utenti a partire dall’IP di un server e da un riferimento temporale.

Il dato descrive una categoria precisa di richieste per un determinato servizio e periodo. Non consente di concludere che Proton non possieda alcuna informazione amministrativa sugli abbonati, né di estendere il risultato a Proton Mail.

I rapporti di trasparenza sono dichiarazioni del fornitore. Acquistano valore quando specificano criteri di conteggio, categorie di dati e motivi delle risposte. Il numero assoluto di richieste, senza informazioni su dimensioni del servizio e criteri adottati, è un indicatore poco utile per stilare una classifica.

## 20.6 Limiti dei test online e revisione del modello di minaccia

Un test online osserva una determinata interazione tra il dispositivo e il servizio di prova. Il risultato dipende da browser, configurazione, rete e momento della verifica.

| Strumento | Domanda a cui può rispondere | Limite |
| --- | --- | --- |
| [Cover Your Tracks](https://coveryourtracks.eff.org/about) | Quanto è distintiva l’impronta del browser nel campione del test? | Il campione non rappresenta necessariamente tutti gli utenti |
| [Mullvad Connection Check](https://mullvad.net/en/check) | Quali IP e resolver emergono dalle prove del browser? | Altre applicazioni possono seguire percorsi diversi |
| [Tor Check](https://check.torproject.org/) | Questa richiesta raggiunge il sito tramite la rete Tor? | Il risultato non dice se il sito visitato dopo riconoscerà il mio account |

Un risultato favorevole durante una connessione stabile non dimostra il comportamento del programma dopo una sospensione del portatile, un riavvio o un passaggio dal Wi-Fi domestico all’hotspot del telefono. Inoltre, nessuno dei tre test permette di verificare direttamente la conservazione dei registri interni di un fornitore.

### Scheda per confrontare due strumenti

Definisci prima l’attività da svolgere e l’osservatore rispetto al quale vuoi proteggerti. Per ogni requisito annota **esito, fonte e data**. Usa *verificato*, *dichiarato*, *ignoto* o *non soddisfatto* per distinguere la qualità delle informazioni.

| Criterio | Strumento A | Strumento B |
| --- | --- | --- |
| Requisito indispensabile per il mio utilizzo | … | … |
| Proprietà, finanziamento e possibili conflitti | … | … |
| Dati raccolti e tempi di conservazione | … | … |
| Telemetria predefinita e controlli disponibili | … | … |
| Provenienza del software e aggiornamenti | … | … |
| Ultimo audit pertinente e correzioni verificate | … | … |
| Risultati delle prove sulla mia configurazione | … | … |
| Rischio residuo, costi e limiti pratici | … | … |

**Esempio di decisione.** Devi conservare documenti su un cloud e il requisito indispensabile è che il gestore non possa leggerli. Il servizio A offre autenticazione a più fattori, applicazioni open source e audit recenti, ma gestisce direttamente le chiavi che decifrano i documenti. Il servizio B cifra i file sul dispositivo con chiavi sotto il tuo controllo esclusivo. Per questa esigenza B soddisfa il requisito decisivo, a condizione di verificare anche il funzionamento del recupero delle chiavi. Le altre qualità di A non compensano l’assenza di quella proprietà.

### Quando ripetere la valutazione

Rivedi il modello di minaccia quando cambia una condizione su cui si basava la scelta. Tra i cambiamenti più importanti rientrano l’acquisizione del servizio da parte di un’altra società, una nuova informativa, l’introduzione di funzioni cloud, la fine degli aggiornamenti e il passaggio a un uso più delicato.

Per esempio, un’app per prendere appunti può essere adeguata a una lista della spesa. Prima di usarla per documenti riservati di lavoro occorre rivalutare sincronizzazione, accessi e copie di sicurezza, anche se il software è rimasto identico.

## Riferimenti essenziali

- [Privacy Guides · Criteri di valutazione](https://www.privacyguides.org/it/about/criteria/) e [NIST · Privacy Framework](https://www.nist.gov/privacy-framework) — Selezione degli strumenti e gestione del rischio.
- [Mozilla · Dati tecnici e di interazione di Firefox](https://support.mozilla.org/en-US/kb/telemetry-clientid) — Controlli distinti sulla raccolta dei dati.
- [Reproducible Builds · Definizione](https://reproducible-builds.org/docs/definition/) e [Debian · Ricompilazioni indipendenti](https://reproduce.debian.net/) — Corrispondenza tra sorgenti e pacchetti.
- [Mullvad · Audit delle applicazioni 2024](https://mullvad.net/en/blog/the-report-for-the-2024-security-audit-of-the-app-is-now-available) e [Proton · Rapporto di trasparenza](https://proton.me/legal/transparency) — Documenti dei due casi di studio.
- [Signal · Government Communication](https://signal.org/bigbrother/) — Esempi di documentazione relativa a singole richieste delle autorità.
