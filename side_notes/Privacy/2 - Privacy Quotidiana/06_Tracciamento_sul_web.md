# Capitolo 6 — Tracciamento sul web

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

Il **tracciamento sul web** consiste nel raccogliere e collegare informazioni sulle attività di un utente o di un browser nel tempo. Può riguardare le visite a un singolo sito, la navigazione tra siti diversi o l’uso di più dispositivi.

Per capire come funziona, conviene distinguere tre operazioni. Un sito **registra un evento**, come la visualizzazione di un prodotto. Un identificatore permette di **collegare più eventi** allo stesso profilo. Dalla sequenza delle visite un sistema può **dedurre un interesse**, per esempio l’intenzione di acquistare un computer.

## 6.1 Cookie di prima e terza parte, local storage e cache

Un **cookie** è un dato che il browser conserva e può inviare automaticamente nelle richieste HTTP compatibili con le regole del cookie e le impostazioni del browser. Un sito può usarlo per mantenere una sessione autenticata, ricordare la lingua scelta o riconoscere un visitatore.

La distinzione tra **prima parte** e **terza parte** dipende dal sito aperto nella barra degli indirizzi. Se visiti un quotidiano, un cookie del quotidiano viene usato in un contesto di prima parte. Un cookie di un servizio pubblicitario esterno incorporato nella pagina viene usato in un contesto di terza parte.

La stessa distinzione non basta a stabilire la finalità del cookie. Anche un sito che utilizza esclusivamente cookie di prima parte può tracciare le pagine visitate e gli acquisti effettuati.

| Meccanismo | Che cosa conserva | Come viene usato |
| --- | --- | --- |
| **Cookie** | Piccoli valori, come un identificatore di sessione | Il browser può allegarli automaticamente alle richieste HTTP |
| **Local storage** | Coppie chiave-valore che possono persistere dopo la chiusura del browser | Gli script della stessa origine possono leggerle e trasmetterle esplicitamente |
| **Cache HTTP** | Copie di risorse, come immagini e fogli di stile | Il browser le riutilizza per ridurre i tempi di caricamento e il traffico |

Per **origine** si intende la combinazione di protocollo, nome dell’host e porta. Due pagine della stessa origine possono condividere il local storage anche se hanno percorsi diversi.

**Cancellare la cache** elimina le copie locali delle risorse selezionate. Per rimuovere cookie e local storage occorre cancellare anche i dati dei siti. Nessuna di queste operazioni elimina automaticamente lo storico già conservato sui server.

## 6.2 Pixel, script di terze parti e parametri nei link

Un **pixel di tracciamento** è una risorsa, spesso un’immagine invisibile, il cui caricamento genera una richiesta a un server. La richiesta può comunicare l’ora, l’indirizzo IP da cui proviene e un identificatore incluso nell’indirizzo della risorsa.

In una newsletter, il mittente può assegnare a ogni destinatario un’immagine con un indirizzo diverso. Quando il server riceve la richiesta, registra il caricamento associato a quell’indirizzo. Un programma di posta potrebbe però scaricare l’immagine in anticipo o tramite un server intermediario. **Il caricamento del pixel non dimostra che una persona abbia letto il messaggio.**

Uno **script di terze parti** è codice fornito da un soggetto esterno e incluso nella pagina. Quando viene eseguito direttamente nel contesto della pagina, può registrare eventi come clic, scorrimenti e interazioni con i moduli, secondo il codice e i permessi disponibili.

Anche un semplice collegamento può trasmettere informazioni. Consideriamo questo URL fittizio.

```text
https://negozio.example/prodotto?id=42&utm_source=newsletter&click_id=7f3a
```

| Parametro | Funzione nell’esempio |
| --- | --- |
| `id=42` | Seleziona il prodotto da mostrare |
| `utm_source=newsletter` | Indica la provenienza della visita, potenzialmente comune a molti lettori |
| `click_id=7f3a` | Identifica un singolo clic che il servizio può collegare ad altri eventi |

Per condividere il prodotto in questo esempio basta conservare `?id=42`. Eliminare tutto ciò che segue il punto interrogativo potrebbe impedire l’apertura della pagina corretta. La pulizia del link prima della condivisione evita di trasmettere alcuni parametri al destinatario, ma il sito potrebbe averli già ricevuti durante la prima visita.

**Strumento consigliato — [uBlock Origin per Firefox](https://addons.mozilla.org/it/firefox/addon/ublock-origin/).** L’estensione di Raymond Hill usa liste di filtri per bloccare richieste verso risorse pubblicitarie e di tracciamento. È utile soprattutto per evitare il caricamento di pixel e script conosciuti. Può interferire con alcuni servizi incorporati e ha una copertura limitata sulle elaborazioni che avvengono interamente sul server.

## 6.3 Fingerprinting di browser e dispositivo

Il **browser fingerprinting** consiste nel combinare caratteristiche osservabili del browser e del dispositivo per ottenere un’impronta utile a riconoscere visite successive. Può funzionare anche senza memorizzare un identificatore nel browser.

Tra le caratteristiche utilizzabili rientrano lingua, fuso orario, dimensioni dello schermo, funzionalità supportate e risultati di operazioni grafiche. Nel *canvas fingerprinting*, per esempio, uno script fa disegnare al browser un testo o un’immagine. Le differenze di resa grafica tra sistemi possono contribuire a distinguerli.

L’utilità di un’impronta dipende da due proprietà.

- **Distintività.** Quanti altri browser presentano la stessa combinazione di caratteristiche?
- **Stabilità.** Quanto rimane simile l’impronta dopo aggiornamenti o cambiamenti di configurazione?

Un’impronta rara ma molto variabile è difficile da seguire nel tempo. Una stabile ma comune a migliaia di browser distingue poco i singoli visitatori. Cancellare i cookie lascia invariate molte delle caratteristiche utilizzate per calcolarla.

**Strumento di verifica — [Cover Your Tracks di EFF](https://coveryourtracks.eff.org/).** Il test mostra alcune caratteristiche rilevabili e valuta le protezioni del browser in scenari di prova. L’unicità è riferita al campione del test. Un risultato favorevole non certifica l’anonimato. Anche personalizzazioni insolite possono rendere il browser più riconoscibile.

## 6.4 Tracciamento tra siti e tra dispositivi

Il **tracciamento tra siti** (*cross-site tracking*) collega attività svolte su siti differenti. Supponiamo che un quotidiano e un negozio incorporino lo stesso servizio pubblicitario.

Se il browser permette al servizio di leggere su entrambi i siti il cookie `utente=824`, il servizio può associare allo stesso profilo la lettura di un articolo e la visita al negozio. Con il **partizionamento dei cookie**, il browser separa lo spazio disponibile alla terza parte in base al sito principale visitato. Il servizio non ritrova automaticamente sul negozio il cookie usato sul quotidiano.

**Applicazione consigliata — [Firefox](https://support.mozilla.org/it/kb/protezione-antitracciamento-avanzata-firefox-desktop).** Su desktop, la Protezione totale per i cookie è inclusa nella modalità Normale. L’icona dello scudo accanto alla barra degli indirizzi consente di controllare le protezioni applicate alla pagina. Il partizionamento è utile anche quando una risorsa esterna deve restare accessibile per far funzionare il sito.

Il **tracciamento tra dispositivi** (*cross-device tracking*) cerca invece di collegare, per esempio, un telefono e un computer.

| Metodo | Esempio | Limite dell’attribuzione |
| --- | --- | --- |
| **Deterministico** | Accesso allo stesso account da entrambi i dispositivi | L’account potrebbe essere condiviso |
| **Probabilistico** | Combinazione di IP pubblico, orari e abitudini ricorrenti | Più persone possono condividere rete e abitudini |

Il partizionamento dei cookie protegge uno specifico meccanismo di collegamento. Se accedi allo stesso servizio dal telefono e dal computer, il gestore può riconoscere entrambi gli accessi attraverso l’account.

## 6.5 Aste pubblicitarie in tempo reale, profilazione e data broker

La **pubblicità contestuale** seleziona gli annunci in base alla pagina corrente. Una guida al trekking può mostrare scarponi da montagna a tutti i lettori. La **pubblicità comportamentale** usa invece informazioni sulle attività associate a un profilo, per esempio precedenti visite a negozi di articoli sportivi.

La **profilazione** trasforma gli eventi raccolti in valutazioni su interessi, preferenze o comportamenti probabili. Un’etichetta come «interessato al trekking» è una deduzione e può essere errata.

Il **Real-Time Bidding** (RTB) è un meccanismo di compravendita automatizzata di singole visualizzazioni pubblicitarie. In una versione semplificata dell’asta si distinguono tre passaggi.

1. Quando la pagina richiede un annuncio, la piattaforma invia ai potenziali acquirenti una richiesta di offerta. Può includere informazioni sullo spazio pubblicitario, sul contesto della pagina e, se disponibili, sul dispositivo o sul profilo.
2. I sistemi degli acquirenti valutano l’opportunità e decidono se presentare un’offerta e di quale importo.
3. La piattaforma seleziona l’offerta vincente secondo le regole dell’asta e viene mostrato l’annuncio.

Una conseguenza importante per la privacy è che **anche i partecipanti che non vincono possono aver ricevuto informazioni nella richiesta di offerta**. L’annuncio visibile sulla pagina rivela solo una parte dei soggetti coinvolti.

I **data broker** sono intermediari che raccolgono e combinano dati da fonti diverse per fornire a terzi informazioni, profili o segmenti di pubblico. Possono operare senza un rapporto diretto con le persone descritte. Asta, profilazione e intermediazione dei dati sono attività distinte. Un’asta può basarsi anche sul solo contesto della pagina.

## 6.6 Banner di consenso e interfacce ingannevoli

In Italia, secondo le indicazioni del Garante, i **cookie tecnici** necessari a fornire il servizio richiesto possono essere utilizzati senza consenso preventivo. I cookie di profilazione richiedono il consenso prima dell’attivazione. I cookie statistici possono essere assimilati a quelli tecnici soltanto a determinate condizioni.

Le **interfacce ingannevoli** (*dark patterns*) orientano le scelte attraverso la presentazione delle opzioni. Alcuni segnali sono un pulsante di accettazione molto evidente, un percorso di rifiuto inutilmente complesso e formule ambigue basate su doppie negazioni.

Secondo il modello indicato dal Garante, la chiusura del banner tramite la X deve mantenere le impostazioni predefinite, con i tracciamenti facoltativi disattivati. Il semplice scorrimento della pagina, da solo, non costituisce un consenso valido.

**Rifiutare, bloccare e cancellare agiscono in momenti diversi.** Il rifiuto comunica una scelta al sito. Un filtro può impedire al browser di effettuare una richiesta. La cancellazione rimuove dati locali già memorizzati. Nascondere graficamente un banner, da solo, non garantisce nessuno di questi risultati.

## Ripasso — Quale protezione scegliere?

| Obiettivo | Strumento o azione | Limite |
| --- | --- | --- |
| Separare i cookie di terze parti tra siti | Protezione totale per i cookie di Firefox | Restano possibili collegamenti tramite account |
| Ridurre il caricamento di traccianti conosciuti | uBlock Origin | I filtri non coprono ogni richiesta |
| Valutare l’impronta del browser | Cover Your Tracks | Il risultato dipende dal campione e dal test |
| Evitare di inoltrare identificatori nei link | Rimuovere i parametri superflui prima della condivisione | Alcuni parametri servono al funzionamento della pagina |
| Eliminare identificatori locali già salvati | Cancellare cookie e dati dei siti | Lo storico sul server può rimanere disponibile |

## Riferimenti essenziali

- MDN — [Cookie di terze parti](https://developer.mozilla.org/en-US/docs/Web/Privacy/Guides/Third-party_cookies), [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage), [cache HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) e [fingerprinting](https://developer.mozilla.org/en-US/docs/Glossary/Fingerprinting).
- [FTC · Cross-Device Tracking](https://www.ftc.gov/system/files/documents/reports/cross-device-tracking-federal-trade-commission-staff-report-january-2017/ftc_cross-device_tracking_report_1-23-17.pdf) — Collegamento tra dispositivi.
- [Google · Real-time bidding](https://developers.google.com/authorized-buyers/rtb/get-started/start) — Esempio tecnico di un sistema di aste pubblicitarie.
- [FTC · People Search Sites](https://consumer.ftc.gov/articles/what-know-about-people-search-sites-sell-your-information) — Un esempio di attività dei data broker.
- Garante per la protezione dei dati personali — [Linee guida sui cookie e gli altri strumenti di tracciamento](https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/9677876) e [domande frequenti](https://www.garanteprivacy.it/faq/cookie).
