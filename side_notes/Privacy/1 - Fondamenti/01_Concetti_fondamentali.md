# Capitolo 1 — Concetti fondamentali

*Privacy e anonimato su Internet · Parte I*

**Una persona può essere anonima per i lettori di un forum e identificabile per il gestore.** Per valutare una garanzia di privacy occorre specificare quale informazione si vuole proteggere, da chi e in quali condizioni.

## 1.1 Privacy, riservatezza, sicurezza e anonimato

| Concetto | Definizione | Domanda di riferimento |
| --- | --- | --- |
| **Privacy** | Tutela della persona rispetto alla raccolta, all’uso e alla diffusione delle informazioni che la riguardano. | Chi usa i miei dati e per quale scopo? |
| **Riservatezza** | Proprietà per cui solo i soggetti autorizzati possono accedere a un’informazione. | Chi può leggere il messaggio? |
| **Sicurezza informatica** | Protezione dei sistemi e delle informazioni da accessi indebiti, alterazioni e interruzioni. | Quali eventi possono compromettere il sistema o i dati? |
| **Anonimato** | Condizione in cui un osservatore non riesce a distinguere una persona dalle altre come autrice o destinataria di un’azione. | Chi può attribuirmi questa attività? |

La sicurezza informatica comprende tre obiettivi fondamentali. La **riservatezza** limita l’accesso ai dati. L’**integrità** li protegge da modifiche o distruzioni indebite. La **disponibilità** garantisce che gli utenti autorizzati possano accedere a dati e servizi quando ne hanno bisogno.

Riservatezza e anonimato possono variare indipendentemente. Un messaggio privato firmato è riservato rispetto al pubblico, ma il destinatario sa chi lo ha scritto. Una domanda pubblica anonima è leggibile da tutti, anche se i lettori ignorano chi l’ha inviata.

**Esempio tecnico.** HTTPS protegge il contenuto della comunicazione tra browser e server durante il transito. Il server che riceve la richiesta può leggerla e associarla a un account tramite un cookie di sessione. La protezione del canale, da sola, non garantisce l’anonimato verso il sito.

## 1.2 Identità reale, pseudonimi stabili e identità temporanee

L’**identità anagrafica** riguarda la persona fisica. Un **account** è il profilo registrato presso un servizio. Una **sessione** è il contesto in cui il servizio riconosce una serie di interazioni, per esempio dopo l’accesso.

Una persona può avere più account e lo stesso account può avere più sessioni attive. Un registro che documenta l’uso di un account, da solo, non dimostra chi fosse davanti al dispositivo.

Uno **pseudonimo** è un identificatore usato al posto del nome. La sua durata determina quali attività si possono collegare attraverso quel valore.

| Identificatore | Attività collegabili attraverso il solo identificatore |
| --- | --- |
| Pseudonimo stabile | Tutti gli interventi pubblicati con lo stesso pseudonimo |
| Codice temporaneo per conversazione | Domanda iniziale e relative risposte |
| Codice distinto per messaggio | Solo le operazioni riferite a quel messaggio |

Uno pseudonimo stabile permette di costruire una reputazione. Se in seguito viene associato al nome dell’autore, anche gli interventi passati possono diventare attribuibili. Un codice temporaneo può invece scadere e restare comunque nei registri del servizio.

### Pseudonimizzazione e anonimizzazione

Nel GDPR, la **pseudonimizzazione** è un trattamento che richiede informazioni aggiuntive per attribuire i dati a una persona specifica. Queste informazioni devono essere conservate separatamente e protette. Per chi dispone della corrispondenza, i dati restano personali.

L’**anonimizzazione** rende la persona non più identificabile, tenendo conto dei mezzi ragionevolmente utilizzabili per riconoscerla. Eliminare il nome può essere insufficiente se altri dati, combinati fra loro, permettono di risalire alla persona.

## 1.3 Identificabilità, collegabilità e osservabilità

Un osservatore può rilevare un’attività, collegarla ad altre o attribuirla a una persona. Le tre capacità sono distinte.

| Proprietà | Che cosa può stabilire l’osservatore? | Esempio |
| --- | --- | --- |
| **Osservabilità** | Che un evento è avvenuto. | Il contatore indica una nuova domanda. |
| **Collegabilità** | Che due o più eventi sono correlati. | Due domande mostrano lo stesso codice di profilo. |
| **Identificabilità** | A quale persona si può ricondurre un evento o un profilo. | Il gestore associa il codice alla matricola di Marta. |

La **collegabilità** spiega come sia possibile creare un profilo senza conoscere il nome dell’utente. Un sito che riconosce lo stesso browser in visite successive può raggruppare le pagine consultate e dedurne interessi. Se più persone condividono il browser, il profilo può mescolare le loro attività.

## 1.4 Insieme di anonimato e unicità di un profilo

L’**insieme di anonimato** è il gruppo di persone che un osservatore, con le informazioni disponibili, non riesce a distinguere rispetto all’azione considerata.

Supponiamo che un corso abbia 120 iscritti. L’autore di una domanda dichiara di frequentare il laboratorio del martedì e di appartenere al gruppo B. Il docente sa che 30 studenti frequentano quel turno e che solo 4 di loro sono nel gruppo B. Se le dichiarazioni sono vere e il docente non ha altri indizi, restano quattro possibili autori indistinguibili.

Se gli $N$ candidati sono **equiprobabili**, la probabilità di individuare l’autore con un solo tentativo è

$$
P(\text{successo}) = \frac{1}{N}.
$$

Con quattro candidati si ottiene il 25%. Un nuovo indizio può però rendere una persona più probabile delle altre. Se le probabilità assegnate ai candidati sono $p_1, \ldots, p_N$, la scelta migliore per un solo tentativo è il candidato più probabile.

$$
P(\text{successo ottimale}) = \max_i p_i.
$$

| Probabilità dei quattro candidati | Successo al primo tentativo |
| --- | ---: |
| 25%, 25%, 25%, 25% | 25% |
| 70%, 10%, 10%, 10% | 70% |

**Contare i candidati non basta.** Nella seconda riga rimangono quattro possibilità, ma l’osservatore dispone di un indizio che permette di distinguerle.

### Unicità del profilo

Un profilo è **unico** quando la sua combinazione di attributi compare una sola volta nella popolazione osservata. Sistema operativo, lingua e fascia oraria possono essere comuni singolarmente e rari in combinazione.

L’unicità permette di isolare un profilo all’interno di un archivio. Per associarlo a un nome serve un ulteriore collegamento. Inoltre, un profilo unico in un campione di cento utenti potrebbe essere condiviso da migliaia di persone sull’intera rete.

## 1.5 Minimizzazione dei dati e limitazione delle finalità

L’articolo 5 del GDPR distingue tre principi utili anche nella progettazione di un servizio.

- **Minimizzazione dei dati.** Raccogliere e usare dati adeguati, pertinenti e limitati a quanto necessario per lo scopo previsto.
- **Limitazione della finalità.** Definire scopi specifici, espliciti e legittimi ed evitare usi successivi incompatibili con tali scopi.
- **Limitazione della conservazione.** Mantenere le persone identificabili solo per il tempo necessario alle finalità del trattamento, fatte salve le eccezioni previste.

**Esempio.** Un docente vuole sapere quali argomenti ripassare. Può contare le domande per tema senza mostrare le matricole. Se gli studenti devono ricevere risposte, può bastare un codice per conversazione. A corso concluso può conservare il riepilogo per argomento, se non vi sono altre esigenze di conservazione.

Usare lo storico individuale per scegliere i candidati a un tirocinio introduce una nuova finalità. Occorre valutarne la compatibilità con lo scopo originario e le condizioni che renderebbero lecito il trattamento.

## Ripasso

| Se sai che… | Puoi concludere che… | Resta da verificare… |
| --- | --- | --- |
| Il sito usa HTTPS | Il canale tra browser e server è protetto durante il transito. | Se il sito riconosce l’utente. |
| Due messaggi mostrano lo stesso pseudonimo | I messaggi sono collegabili tramite quel valore. | Se li ha scritti la stessa persona. |
| Quattro persone potrebbero aver scritto un messaggio | Restano quattro candidati possibili. | Se hanno la stessa probabilità. |
| Un archivio sostituisce i nomi con codici stabili | Le righe con lo stesso codice restano collegabili. | Se altri attributi consentono l’identificazione. |
| Un servizio elimina i singoli messaggi | Il testo è stato rimosso dall’archivio considerato. | Se conserva copie o conteggi individuali. |

## Riferimenti essenziali

- [Privacy Guides · Perché la privacy è importante](https://www.privacyguides.org/it/basics/why-privacy-matters/) — Privacy, sicurezza e anonimato.
- [RFC 6973 · Privacy Considerations for Internet Protocols, § 3](https://www.rfc-editor.org/rfc/rfc6973.html#section-3) — Terminologia tecnica.
- [W3C · Privacy Principles, § 2.2](https://www.w3.org/TR/privacy-principles/) — Minimizzazione dei dati.
- [GDPR · Testo italiano](https://eur-lex.europa.eu/eli/reg/2016/679/oj/ita) — Considerando 26, articolo 4, punti 1 e 5, e articolo 5.
- [Garante per la protezione dei dati personali · Principi fondamentali del trattamento](https://www.garanteprivacy.it/it/home/principi-fondamentali-del-trattamento) — Sintesi dei principi del GDPR.
