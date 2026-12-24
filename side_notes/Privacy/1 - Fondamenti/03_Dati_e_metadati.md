# Capitolo 3 — Dati e metadati

*Privacy e anonimato su Internet · Parte I*

Il **contenuto** di una comunicazione è l’informazione scambiata. I **metadati** descrivono la comunicazione stessa, per esempio chi ha contattato chi, quando e per quanto tempo.

Un registro telefonico può mostrare che un numero ha chiamato più volte un centro medico. Anche senza conoscere le conversazioni, chi consulta il registro può formulare ipotesi sul motivo delle chiamate. **Il registro documenta i contatti. Il loro significato resta da verificare.**

## 3.1 Contenuto, mittente, destinatario, orari e frequenza

I metadati possono descrivere una comunicazione, un file o un evento registrato da un sistema. Alcuni servono al funzionamento del servizio, altri vengono generati per finalità come la diagnostica o l’analisi dell’utilizzo.

| Oggetto | Contenuto | Esempi di metadati |
| --- | --- | --- |
| Messaggio | Testo, immagini e allegati | Account coinvolti, ora di invio, dimensione |
| Telefonata | Audio della conversazione | Numeri coinvolti, ora di inizio, durata |
| Fotografia | Immagine | Data dello scatto, modello della fotocamera, eventuali coordinate GPS |
| Documento | Testo e figure | Autore indicato nelle proprietà, data di modifica, numero di versione |

La distinzione dipende dal livello di osservazione. L’indirizzo del destinatario è un metadato dell’email. Quando il browser trasmette l’email a un servizio di posta tramite HTTPS, quell’indirizzo fa parte dei dati protetti durante il trasferimento al server.

### Che cosa rimane visibile con la cifratura?

Con la **cifratura end-to-end**, il contenuto viene cifrato sul dispositivo del mittente e decifrato sui dispositivi dei destinatari. La visibilità dei metadati dipende dal protocollo e dalla posizione dell’osservatore.

- Il **gestore della rete locale** può osservare gli indirizzi IP con cui comunica il dispositivo, gli orari e le dimensioni dei pacchetti. Se la comunicazione passa per un server, l’IP osservato può appartenere al server.
- Il **servizio di messaggistica** può conoscere informazioni necessarie alla consegna, come un identificatore del destinatario. I dati disponibili sul mittente e quelli conservati nei registri variano da servizio a servizio.
- Il **destinatario** può leggere il messaggio e vedere le informazioni mostrate dall’applicazione.

Un singolo invio può produrre più pacchetti e una connessione può trasportare diversi messaggi. Contare i pacchetti di rete, quindi, non equivale a contare i messaggi.

La **frequenza** si calcola dividendo il numero di eventi per la durata dell’intervallo osservato. Quattordici chiamate in sette giorni corrispondono in media a due al giorno. Per distinguere un contatto quotidiano da quattordici chiamate concentrate in una sola giornata servono gli orari dei singoli eventi.

## 3.2 Dati dichiarati, osservati e dedotti

La classificazione per **origine** distingue ciò che una persona comunica, ciò che un sistema registra e ciò che ricava dai dati disponibili.

| Categoria | Come si ottiene | Esempio |
| --- | --- | --- |
| **Dato dichiarato** | L’utente fornisce esplicitamente l’informazione. | Indica Roma come città di residenza. |
| **Dato osservato** | Il sistema registra un evento o una caratteristica. | Il server registra l’indirizzo IP di una connessione. |
| **Dato dedotto** | Una regola o un modello produce una stima a partire da altri dati. | Il servizio stima la città da cui si collega l’utente in base all’IP. |

La categoria descrive la provenienza del dato, non la sua attendibilità. La residenza dichiarata può essere obsoleta. L’indirizzo IP può essere registrato correttamente e appartenere a un punto di uscita della rete lontano dall’utente. Anche una stima accurata della posizione attuale non dimostra dove la persona risieda.

Questa classificazione è indipendente dalla distinzione fra contenuto e metadati. L’ora di accesso è contemporaneamente un **metadato della sessione** e un **dato osservato**. L’ipotesi che l’utente lavori di notte, formulata dopo numerosi accessi notturni, è invece un dato dedotto.

## 3.3 Identificatori diretti e quasi-identificatori

Un **identificatore diretto** permette di individuare una persona nel contesto considerato. Ne sono esempi il codice fiscale e, per un’università che dispone dell’anagrafe degli iscritti, la matricola.

Un **quasi-identificatore** è un attributo che può contribuire all’identificazione, soprattutto in combinazione con altri dati. Alcuni esempi sono l’anno di nascita, il comune di residenza e il corso frequentato.

Consideriamo un archivio didattico privo di nomi e matricole.

| Profilo | Anno di nascita | Comune | Corso |
| --- | ---: | --- | --- |
| A | 2001 | Roma | Matematica |
| B | 2001 | Roma | Fisica |
| C | 2001 | Tivoli | Matematica |
| D | 2002 | Roma | Matematica |

Chi sa che una studentessa è nata nel 2001 restringe la ricerca ad A, B e C. Sapendo che risiede a Roma rimangono A e B. Conoscendo anche il corso di Matematica rimane soltanto A.

Il profilo è **unico nell’archivio**. Per attribuirlo con certezza alla studentessa occorre sapere che è inclusa nell’archivio e che gli attributi coincidono correttamente. L’unicità nel campione, da sola, non dimostra l’identità.

Anche un identificatore casuale può avere valore informativo. Se un sito assegna al browser un codice persistente, può collegare visite successive senza conoscere il nome del visitatore. Il codice identifica in primo luogo il profilo del browser, che potrebbe essere condiviso da più persone.

## 3.4 Grafo sociale e abitudini di utilizzo

Un **grafo sociale** rappresenta le relazioni tra soggetti. Si indica con $G = (V, E)$, dove $V$ è l’insieme dei **nodi** ed $E$ l’insieme degli **archi**. In un servizio di messaggistica i nodi possono rappresentare account e gli archi gli scambi di messaggi.

Un grafo è **orientato** se distingue la direzione dello scambio. È **pesato** se associa a ogni arco un valore, per esempio il numero di messaggi inviati in una settimana.

| Mittente | Destinatario | Messaggi nella settimana |
| --- | --- | ---: |
| A | B | 12 |
| B | A | 3 |
| A | C | 1 |

A ha scritto a due account distinti e ha inviato tredici messaggi. Il suo **grado uscente** è 2, mentre la somma dei pesi degli archi uscenti è 13. Il primo valore misura quanti destinatari diversi ha contattato. Il secondo misura il volume degli invii.

Il grafo mostra che A e B si sono scritti in entrambe le direzioni. La frequenza degli scambi, da sola, non permette di stabilire se siano amici, colleghi o operatori di un servizio.

Gli orari aggiungono una dimensione temporale. Accessi regolari nei giorni feriali possono suggerire una routine lavorativa. Prima di attribuirla a una persona occorre escludere altre spiegazioni plausibili, come una sincronizzazione automatica o un account condiviso.

## 3.5 Raccolta, condivisione, conservazione e cancellazione

Il **ciclo di vita dei dati** comprende le operazioni che un’informazione subisce dalla sua acquisizione alla sua eliminazione. Ogni fase può modificare chi ha accesso al dato e quali informazioni può ricavarne.

| Fase | Aspetto da verificare |
| --- | --- |
| **Raccolta** | Quali campi vengono acquisiti e con quale precisione? |
| **Elaborazione** | Quali profili, classificazioni o statistiche vengono prodotti? |
| **Condivisione** | Chi riceve i dati e può conservarne una copia autonoma? |
| **Conservazione** | Per quanto tempo restano disponibili dati originali, registri e backup? |
| **Cancellazione** | Quali copie e dati derivati vengono eliminati, e con quali tempi? |

Un motore di ricerca potrebbe cancellare le singole query dopo trenta giorni e conservare per un anno il numero di ricerche per argomento associato a ciascun account. Alla scadenza dei trenta giorni, il conteggio non permette di leggere le parole esatte, ma può ancora rivelare interessi individuali.

Anche l’**unità di aggregazione** è importante. Un totale per account conserva il collegamento con il singolo profilo. Un totale per l’intero servizio descrive l’attività complessiva. Quando il gruppo è molto piccolo, perfino un totale collettivo può rivelare informazioni sui partecipanti.

## Ripasso

| Informazione disponibile | Che cosa documenta | Che cosa resta da verificare |
| --- | --- | --- |
| Registro di una chiamata | Numeri coinvolti e orari | Identità di chi ha parlato e motivo della chiamata |
| Indirizzo IP | Indirizzo di rete osservato | Posizione e identità dell’utente |
| Profilo unico in un archivio | Una sola riga corrisponde agli attributi | Appartenenza della persona all’archivio |
| Scambi frequenti fra account | Intensità dei contatti registrati | Natura della relazione |
| Cancellazione dei messaggi | Rimozione del contenuto dalle copie interessate | Permanenza di metadati, backup e profili derivati |

## Riferimenti essenziali

- [EFF · Why Communication Metadata Matters](https://ssd.eff.org/module/why-metadata-matters) — Informazioni ricavabili dai metadati delle comunicazioni.
- [RFC 6973 · Privacy Considerations for Internet Protocols](https://www.rfc-editor.org/rfc/rfc6973.html#section-5) — Correlazione, identificazione e uso secondario dei dati.
- [RFC 8446 · TLS 1.3, appendice E.3](https://www.rfc-editor.org/rfc/rfc8446.html#appendix-E.3) — Informazioni osservabili nel traffico cifrato.
- [NIST SP 800-188 · De-Identifying Government Datasets](https://csrc.nist.gov/pubs/sp/800/188/final) — Identificatori, quasi-identificatori e rischio di reidentificazione.
- [W3C · Privacy Principles](https://www.w3.org/TR/privacy-principles/) — Minimizzazione e trattamento dei dati sul web.
