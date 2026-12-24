# Capitolo 2 — Modello di minaccia

*Privacy e anonimato su Internet · Parte I*

Un **modello di minaccia** (*threat model*) descrive che cosa si vuole proteggere, da chi, in quali condizioni e con quali misure. Serve a stabilire quali rischi hanno la priorità e a valutare se una protezione è adeguata allo scopo.

Per esempio, pubblicare una domanda senza firma può nascondere l’autore agli altri lettori. Se il portale conserva il collegamento tra messaggio e account, il gestore può ancora identificarlo. **La stessa misura offre garanzie diverse a seconda dell’osservatore.**

## 2.1 Dati, persone e relazioni da proteggere

Un **bene da proteggere** (*asset*) è ciò a cui si attribuisce valore. Nel campo della privacy può essere un dato, come il contenuto di un messaggio, oppure una relazione, come il legame tra una persona e un’attività online.

Per definire l’obiettivo occorre individuare anche le persone esposte e la conseguenza che si vuole evitare. La pubblicazione della rubrica di un telefono, per esempio, può rivelare sia i recapiti dei contatti sia la loro relazione con il proprietario.

| Concetto | Significato | Esempio |
| --- | --- | --- |
| **Bene** | Ciò che si vuole proteggere | Riservatezza della corrispondenza |
| **Minaccia** | Evento potenzialmente dannoso | Un’altra persona legge le email |
| **Vulnerabilità** | Debolezza che rende possibile o facilita l’evento | Sessione aperta su un computer condiviso e incustodito |
| **Impatto** | Conseguenza dell’evento | Divulgazione di informazioni personali |
| **Contromisura** | Intervento che riduce la probabilità o l’impatto | Disconnessione al termine dell’uso e blocco automatico dello schermo |

Il **perimetro** del modello delimita i dispositivi, i servizi, le persone e il periodo considerati. Proteggere un messaggio durante l’invio e proteggerlo dopo la consegna sono due obiettivi distinti. Nel secondo caso occorre considerare anche il dispositivo del destinatario e le eventuali copie di backup.

## 2.2 Osservatori locali, gestori dei servizi e terze parti

Un **osservatore** è un soggetto che può acquisire informazioni su un’attività. La sua posizione determina quali dati può vedere direttamente e quali può soltanto dedurre.

| Osservatore | Informazioni potenzialmente accessibili |
| --- | --- |
| Persona fisicamente vicina | Testo sullo schermo, notifiche e gesti |
| Altro utente del dispositivo | File locali, cronologia e sessioni ancora aperte, secondo i permessi |
| Gestore della rete Wi-Fi o provider Internet | Indirizzi IP di destinazione, orari, volumi di traffico e, in alcuni casi, nomi di dominio |
| Gestore del sito | Richieste ricevute, indirizzo IP di provenienza, cookie e dati dell’account |
| Fornitore esterno di analisi | Eventi, identificatori e attributi che il sito o il browser gli trasmettono |

La tabella descrive capacità possibili. Per conoscere quelle effettive bisogna verificare l’architettura del servizio, i permessi e i dati conservati.

**Esempio.** Su un dispositivo integro, una connessione HTTPS correttamente autenticata protegge il testo di una richiesta da un osservatore passivo sulla rete Wi-Fi. Il server che termina la connessione può leggere la richiesta. Chi ha accesso alla sessione aperta sul dispositivo può invece leggere la risposta direttamente dallo schermo.

Un **confine di fiducia** è un punto del sistema in cui cambiano i soggetti che controllano i dati o le garanzie applicabili. Quando un portale esporta un archivio verso un fornitore esterno, la cancellazione dell’originale potrebbe lasciare intatta la copia esportata.

## 2.3 Sorveglianza di massa e sorveglianza mirata

La **sorveglianza di massa** interessa un’ampia popolazione senza richiedere la selezione preventiva di ciascun individuo. La **sorveglianza mirata** concentra l’osservazione su persone, account, dispositivi o gruppi specifici.

La distinzione riguarda sia la **raccolta** sia la **consultazione** dei dati. Le due fasi possono avere portate diverse.

| Fase | Esempio | Portata |
| --- | --- | --- |
| Raccolta | Il sistema registra gli accessi di tutti gli utenti per un anno. | Estesa all’intera utenza |
| Consultazione | Un incaricato esamina gli accessi di un solo account nell’ultimo mese. | Mirata |

La conservazione permette un’**analisi retrospettiva**. Un soggetto può ricostruire oggi attività avvenute prima che una persona diventasse di suo interesse.

Per valutare questa possibilità contano la durata della conservazione e il livello di dettaglio dei dati. Un totale mensile per sito mostra quanto è stato usato il servizio. Un totale mensile per account consente anche di confrontare le abitudini dei singoli utenti.

## 2.4 Capacità degli osservatori e possibili collaborazioni

Un osservatore **passivo** esamina le informazioni disponibili senza modificare il processo osservato. Un osservatore **attivo** può intervenire sul processo, per esempio cambiando i dati che un sistema registra.

Per descrivere le capacità di ciascun soggetto conviene distinguere quattro operazioni.

- **Osservazione** — Quali informazioni riceve direttamente?
- **Conservazione** — Quali informazioni può recuperare in seguito?
- **Collegamento** — Quali archivi o eventi può mettere in relazione?
- **Intervento** — Quali impostazioni, flussi o autorizzazioni può modificare?

### Collegamento tra archivi

Due soggetti possono ricavare insieme un’informazione che nessuno dei due possiede separatamente.

| Archivio | Dati presenti |
| --- | --- |
| Pannello del docente | Pseudonimo Olmo, 8 domande inviate |
| Registro della segreteria | Pseudonimo Olmo, matricola 319 |

Se lo pseudonimo è univoco e i due archivi riguardano lo stesso corso e semestre, chi li consulta entrambi può attribuire le otto domande alla matricola 319. In una base di dati questa operazione di collegamento prende il nome di *join*.

**La possibilità tecnica di collegare due archivi non dimostra che qualcuno li abbia collegati.** Nel modello occorre distinguere i fatti verificati dalle ipotesi e indicare quali informazioni mancano. In questo esempio la verifica decisiva riguarda chi può consultare o ricevere entrambi gli archivi.

## 2.5 Probabilità, impatto, costo delle contromisure e rischio residuo

Il **rischio** dipende dalla probabilità che si verifichi un evento e dalla gravità delle conseguenze. Per confrontare due rischi occorre specificare il periodo di riferimento e la persona che subirebbe il danno.

Quando un evento comporta una perdita fissa $L$ e in sua assenza la perdita è nulla, la **perdita attesa** è

$$
\mathbb{E}[L_{\text{totale}}] = p \cdot L
$$

dove $p$ è la probabilità dell’evento nel periodo considerato.

**Esempio.** La probabilità di perdere un archivio nell’arco di un anno è, per ipotesi, del 10%. Ricostruirlo richiede 20 ore. Una copia di sicurezza riduce il tempo di ripristino a 2 ore e richiede un’ora di manutenzione all’anno.

| Voce annuale | Senza backup | Con backup |
| --- | ---: | ---: |
| Probabilità di perdita dell’archivio principale | 10% | 10% |
| Tempo necessario in caso di incidente | 20 ore | 2 ore |
| Tempo medio atteso per il recupero | 2 ore | 0,2 ore |
| Manutenzione | 0 ore | 1 ora |
| **Tempo totale atteso** | **2 ore** | **1,2 ore** |

Il backup riduce **l’impatto** della perdita dell’archivio principale. Nell’esempio la probabilità del guasto resta invariata. Il calcolo presuppone che la copia sia recuperabile e che si verifichi al massimo un incidente all’anno.

Il **rischio residuo** è ciò che rimane dopo l’adozione delle contromisure. Una copia di sicurezza potrebbe essere incompleta o diventare accessibile a persone non autorizzate. Per valutarla occorre quindi considerare sia la possibilità di ripristino sia la riservatezza dei dati copiati.

Quando mancano stime attendibili, è preferibile descrivere gli scenari possibili, le conseguenze e le informazioni da verificare. Una probabilità ignota non equivale al 50%.

## Ripasso — Come costruire un modello di minaccia

| Passaggio | Domanda guida |
| --- | --- |
| 1. Definire l’obiettivo | Quale attività voglio continuare a svolgere e quale informazione voglio proteggere? |
| 2. Individuare gli osservatori | Chi può ottenere quell’informazione, direttamente o tramite altri soggetti? |
| 3. Verificare le capacità | Che cosa può vedere, conservare, collegare o modificare ciascuno? |
| 4. Descrivere il rischio | Quale evento temo, quanto è plausibile e quali conseguenze avrebbe? |
| 5. Scegliere la misura | Quale passaggio dell’evento posso impedire o quale conseguenza posso ridurre? A quale costo? |
| 6. Valutare il risultato | Quale rischio rimane e quali cambiamenti richiederebbero una nuova valutazione? |

## Riferimenti essenziali

- [Privacy Guides · Modelli di minaccia](https://www.privacyguides.org/it/basics/threat-modeling/) — Priorità e obiettivi personali.
- [EFF · Your Security Plan](https://ssd.eff.org/module/your-security-plan) — Costruzione di un piano di sicurezza personale.
- [RFC 6973 · Privacy Considerations for Internet Protocols](https://www.rfc-editor.org/rfc/rfc6973.html) — Minacce e contromisure, §§ 5–7.
- [RFC 7258 · Pervasive Monitoring Is an Attack](https://www.rfc-editor.org/rfc/rfc7258.html) — Monitoraggio esteso delle comunicazioni.
- [OWASP · Threat Modeling](https://owasp.org/www-community/Threat_Modeling) — Flussi di dati e confini di fiducia.
- [NIST SP 800-30 Rev. 1 · Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — Valutazione del rischio, capitolo 3.
