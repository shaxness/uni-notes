# Capitolo 14 — Intelligenza artificiale e dati personali

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

Per valutare la privacy di un servizio di intelligenza artificiale occorre distinguere **quali dati riceve**, **per quanto tempo li conserva** e **per quali scopi li utilizza**. Un servizio può elaborare un documento per riassumerlo, conservare la conversazione nell’account ed escluderla dall’addestramento dei modelli. Sono tre decisioni indipendenti.

## 14.1 Prompt, allegati, cronologia e memoria

Il **prompt** è la richiesta inviata al sistema. Il **contesto** comprende le informazioni che il modello riceve per generare una risposta. A seconda dell’applicazione, può includere messaggi precedenti, estratti di documenti, preferenze personali e risultati ottenuti da servizi esterni.

| Elemento | Funzione | Esempio |
| --- | --- | --- |
| Prompt | Esprime la richiesta corrente | «Riassumi il secondo capitolo» |
| Allegato | Fornisce materiale da elaborare | Il PDF dell’intero libro |
| Cronologia | Conserva le conversazioni nell’account | Una chat che puoi riaprire in seguito |
| Memoria | Riutilizza informazioni tra conversazioni | La preferenza per esempi su Debian |
| Istruzioni personalizzate | Definiscono indicazioni ricorrenti | «Usa un linguaggio tecnico e conciso» |

**Cronologia e contesto hanno estensioni diverse.** Una conversazione può essere disponibile per intero nell’interfaccia, mentre il modello riceve soltanto alcune parti o un riepilogo. Anche il contrario è possibile. Una nuova chat può ricevere informazioni memorizzate durante conversazioni precedenti.

### Allegare un documento o incollare un estratto?

Se carichi un PDF di cento pagine e chiedi di riassumere la pagina 12, la richiesta circoscrive il compito del modello. Il servizio ha comunque ricevuto il file completo. Per limitare i dati trasmessi, prepara **prima del caricamento** un estratto contenente le sole pagine necessarie.

Lo stesso principio vale per gli screenshot. Una schermata che documenta un errore può includere il nome dell’account, le altre schede del browser e un’anteprima delle notifiche. Ritagliare la finestra pertinente riduce le informazioni condivise.

### Che cosa eliminare in ChatGPT

In ChatGPT una stessa informazione può essere presente in più punti dell’account. Per rimuoverla, verifica separatamente le copie pertinenti.

- **Conversazioni.** Archiviare una chat la nasconde dall’elenco principale, ma la conserva nell’account.
- **Memoria.** Disattivare la memoria lascia intatte le chat precedenti. Se un dato è stato memorizzato, controlla anche le informazioni salvate nelle impostazioni di personalizzazione.
- **Libreria.** Eliminare la conversazione non elimina un file salvato separatamente nella Libreria. Viceversa, dopo la rimozione del file possono rimanere nelle chat citazioni, riassunti e altri contenuti ricavati dal documento.

Per esempio, se una risposta riporta i recapiti presenti in un curriculum, la rimozione del PDF dalla Libreria lascia da verificare anche la conversazione che contiene quei recapiti.

## 14.2 Conservazione, revisione umana e uso per addestramento

L’**inferenza** è l’esecuzione di un modello già addestrato per produrre una risposta. L’**addestramento** è il processo attraverso cui si aggiornano i parametri del modello a partire da dati di esempio. Il fatto che un assistente utilizzi un’informazione appena fornita dimostra che può accedervi durante la risposta. Da solo, questo comportamento non prova che i parametri del modello siano stati modificati.

| Processo | Domanda da verificare nell’informativa |
| --- | --- |
| Inferenza | Dove vengono elaborati il prompt e gli allegati? |
| Conservazione | Per quanto tempo restano disponibili chat, file e registri? |
| Revisione umana | Chi può consultare i contenuti e in quali circostanze? |
| Addestramento | I contenuti possono contribuire a migliorare modelli futuri? |
| Personalizzazione | Quali informazioni vengono riutilizzate per rispondere allo stesso utente? |

### Esempio pratico — ChatGPT con un account personale

Per escludere le nuove conversazioni dall’addestramento, apri **Impostazioni → Controlli dati** e disattiva **Migliora il modello per tutti** (*Improve the model for everyone*). Puoi continuare a conservare la cronologia.

OpenAI precisa che, se invii volontariamente una valutazione su una risposta, per esempio tramite il pollice in alto o in basso, l’intera conversazione associata al feedback può essere utilizzata per l’addestramento anche dopo la disattivazione dell’opzione generale.

La **chat temporanea**, finché rimane tale, segue regole diverse.

- Non compare nella cronologia ordinaria.
- Non crea né aggiorna ricordi e non viene utilizzata per migliorare i modelli.
- Gli allegati non vengono salvati nella Libreria.
- OpenAI può conservarne una copia fino a 30 giorni per finalità di sicurezza.

Se all’apertura è disponibile la personalizzazione della chat temporanea, verifica la scelta. Una chat temporanea personalizzata può utilizzare ricordi esistenti e istruzioni personali. Se salvi la conversazione nella cronologia, si applicano le impostazioni delle chat ordinarie.

**Uso per addestramento e accesso umano sono controlli distinti.** Secondo l’informativa di OpenAI per i servizi personali, personale autorizzato e fornitori soggetti a obblighi di riservatezza possono accedere ai contenuti quando necessario, per esempio per indagare su abusi, fornire assistenza o gestire questioni legali. Le condizioni di un servizio aziendale, universitario o di un’API vanno verificate separatamente.

## 14.3 Dati di terzi e documenti riservati

La **minimizzazione** consiste nel fornire soltanto le informazioni indispensabili per ottenere il risultato richiesto. È particolarmente importante quando il materiale riguarda studenti, colleghi, clienti o persone citate in un documento.

Sostituire il nome con un codice può essere insufficiente. La combinazione di istituto, classe, data ed episodio può rendere riconoscibile un alunno anche in assenza del nome. Quando serve solo la struttura di un testo, un esempio inventato spesso conserva tutta l’utilità didattica.

### Come ridurre i dati prima dell’invio

| Obiettivo | Dati da evitare | Materiale sufficiente per iniziare |
| --- | --- | --- |
| Preparare una scheda didattica accessibile | Relazione completa, diagnosi, nominativi e scuola | Classe, obiettivo e requisiti di accessibilità |
| Controllare una formula di un foglio di calcolo | Nomi, IBAN e importi reali dei clienti | Intestazioni, formula e poche righe di dati inventati |
| Capire un errore su Debian | Intero registro, token, indirizzi privati e percorsi personali | Messaggio di errore, versioni e configurazione pertinente |
| Rivedere lo stile di una relazione | Documento integrale con commenti e firme | Un paragrafo ripulito dai riferimenti identificativi |

**Esempio di prompt ridotto**

> Prepara una scheda di geografia per la quinta primaria. Usa frasi brevi, una consegna per volta, due alternative di risposta e uno spazio accanto a ogni frase per inserire un pittogramma.

La richiesta descrive le caratteristiche del materiale da produrre. Per svolgere il compito non occorrono il nome dell’alunno, la sua diagnosi o una copia del piano educativo.

Se la corrispondenza fra persone e codici serve in seguito, conservala separatamente sul dispositivo. Prima di caricare un file verifica anche le proprietà, i commenti, le revisioni e il testo nascosto descritti nel capitolo 10. Chiedere al servizio di anonimizzare l’originale lo espone comunque al servizio stesso.

Per i documenti di lavoro o scolastici, verifica quali strumenti e trattamenti sono autorizzati dall’organizzazione. Se il compito richiede dati riservati che non puoi trasmettere al servizio, usa un ambiente autorizzato oppure lavora con dati fittizi.

## 14.4 Modelli locali, servizi remoti e connettori esterni

Il luogo in cui è installata l’applicazione può essere diverso da quello in cui viene eseguito il modello. Un programma desktop può inviare ogni richiesta a un’API remota. Un browser può invece comunicare con un modello in esecuzione sullo stesso computer.

| Configurazione | Dove viene elaborata la richiesta | Aspetto da verificare |
| --- | --- | --- |
| Servizio cloud | Sui sistemi del fornitore | Conservazione, accessi e uso dei contenuti |
| Applicazione locale con API remota | Sul server che riceve la chiamata API | Quali parti del documento invia l’applicazione |
| Modello locale senza servizi esterni | Sul dispositivo dell’utente | Cronologia, file temporanei e copie di sicurezza |
| Modello locale con ricerca web | Il modello gira sul dispositivo, il servizio di ricerca riceve una query | Quali informazioni vengono inserite nella ricerca |

### Due strumenti per usare modelli locali su Debian

**[Ollama](https://docs.ollama.com/linux)** è indicato per chi preferisce il terminale o vuole integrare un modello in un programma. Consente di usare modelli locali e offre anche funzionalità cloud. Per disattivare queste ultime, la documentazione prevede la variabile di ambiente `OLLAMA_NO_CLOUD=1` nel processo che esegue il server Ollama. La modifica richiede il riavvio del server.

Se Ollama è gestito da systemd, impostare la variabile nel terminale da cui si apre il client non modifica l’ambiente del servizio già in esecuzione. Il controllo riguarda inoltre le funzioni cloud di Ollama. Un’interfaccia esterna può effettuare richieste di rete proprie.

**[LM Studio](https://lmstudio.ai/docs/app/offline)** è indicato per chi preferisce un’interfaccia grafica. Una volta scaricati i modelli necessari, consente di conversare e interrogare documenti offline. È una scelta pratica per esaminare appunti locali senza configurare un programma da terminale.

Per verificare una configurazione, usa un documento inventato, disconnetti la rete e ripeti l’intera operazione, dall’apertura del file alla risposta. Se riesce, hai verificato che quella funzione può operare offline. La prova non esclude eventuali sincronizzazioni successive alla riconnessione.

### Documenti indicizzati e connettori

Alcuni assistenti dividono i documenti in frammenti, ne calcolano rappresentazioni numeriche chiamate **embedding** e le usano per recuperare i passaggi pertinenti alla domanda. Questa tecnica è nota come **RAG** (*Retrieval-Augmented Generation*).

Per valutare la riservatezza di un sistema RAG occorre controllare tre passaggi. Dove vengono calcolati gli embedding? Dove viene conservato l’indice? Quale modello riceve i frammenti recuperati? Anche se il modello finale gira sul proprio computer, un servizio remoto di embedding potrebbe aver ricevuto il testo durante l’indicizzazione.

Un **connettore** permette all’assistente di accedere a un servizio esterno, come una casella email o un archivio cloud. I permessi possono includere lettura, ricerca o modifica. Se devi riassumere un singolo documento, confronta l’accesso richiesto dal connettore con l’alternativa di fornire un estratto già preparato.

Prima di confermare un’azione esterna, verifica destinatario, contenuto e allegati. Quando scolleghi il servizio, controlla separatamente le informazioni già riportate nelle conversazioni o salvate in altri archivi.

## Ripasso — Prima di inviare una richiesta

- [ ] Posso ottenere lo stesso risultato con un estratto o con dati inventati?
- [ ] Ho controllato i dati di terzi, i metadati e le parti nascoste degli allegati?
- [ ] So dove vengono elaborati il testo, i documenti e gli eventuali embedding?
- [ ] Ho distinto cronologia, memoria, Libreria e uso per addestramento?
- [ ] Ho verificato quali servizi esterni possono ricevere informazioni o eseguire azioni?
- [ ] Se devo eliminare il materiale, so in quali archivi cercarne le copie?

## Riferimenti essenziali

- [Garante per la protezione dei dati personali · Intelligenza artificiale](https://www.garanteprivacy.it/temi/intelligenza-artificiale) e [W3C · Privacy Principles](https://www.w3.org/TR/privacy-principles/) — Protezione e minimizzazione dei dati.
- OpenAI — [Controlli sui dati](https://help.openai.com/en/articles/7730893-data-controls-faq), [memoria](https://help.openai.com/en/articles/8590148-memory-faq) e [gestione dei file nella Libreria](https://help.openai.com/en/articles/20001052-library-for-chatgpt).
- OpenAI — [Conservazione di chat e file](https://help.openai.com/en/articles/8983778-chat-and-file-retention-policies-in-chatgpt), [accesso ai contenuti nei servizi personali](https://help.openai.com/en/articles/7039943-data-usage-for-consumer-services-faq) e [app collegate](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt).
- [Ollama · Configurazione del servizio locale](https://docs.ollama.com/faq) e [LM Studio · Funzionamento offline](https://lmstudio.ai/docs/app/offline).
