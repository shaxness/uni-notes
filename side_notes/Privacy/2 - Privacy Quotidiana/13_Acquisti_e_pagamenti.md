# Capitolo 13 — Acquisti e pagamenti

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

Un acquisto genera almeno due registrazioni distinte. **L’ordine** descrive i prodotti scelti, le quantità e le modalità di consegna. **Il pagamento** documenta il trasferimento di una somma a favore di un esercente. Un riferimento comune permette al negozio di associare il pagamento all’ordine corretto.

Questa distinzione spiega perché un negozio può sapere esattamente che cosa hai comprato senza conoscere il numero della tua carta. Allo stesso modo, la banca può registrare un addebito presso una libreria senza ricevere i titoli dei libri acquistati.

## 13.1 Dati di fatturazione, consegna e ricevute digitali

Le informazioni richieste durante un acquisto dipendono da tre funzioni principali.

- **Fatturazione.** Identifica il soggetto a cui intestare il documento fiscale. I dati richiesti variano secondo il tipo di operazione e di documento.
- **Consegna.** Permette di recapitare il prodotto al destinatario, che può essere diverso dall’acquirente.
- **Comunicazioni sull’ordine.** Consentono di inviare conferme, ricevute, aggiornamenti sulla spedizione e istruzioni per il reso.

Consideriamo un libro ordinato online come regalo. Chi paga, chi riceve il pacco e chi legge la conferma dell’ordine possono essere tre persone diverse. Per capire chi conosce il titolo del libro occorre seguire il percorso dell’informazione.

| Soggetto | Dati che può ricevere | Che cosa determina il livello di dettaglio |
| --- | --- | --- |
| Negozio | Prodotti, quantità, prezzo, recapiti e indirizzi | Campi dell’ordine e dati associati all’account |
| Intermediario di pagamento | Importo, valuta, esercente, riferimento dell’ordine ed eventuali dati aggiuntivi | Informazioni trasmesse dal sistema di vendita |
| Banca che ha emesso la carta | Importo, data, descrizione dell’esercente e altri dati dell’operazione | Circuito e tipo di transazione |
| Corriere | Destinatario, punto di consegna, recapiti e dati del collo | Etichetta e documenti di trasporto, incluse eventuali dichiarazioni doganali |
| Chi accede alla casella email | Tutto ciò che compare nella conferma o negli allegati | Contenuto della ricevuta e visibilità delle notifiche |

La tabella descrive flussi tipici. Alcuni sistemi di pagamento ricevono anche il dettaglio degli articoli. Occorre quindi verificare i dati effettivamente trasmessi prima di concludere che un intermediario conosca solo il totale.

### Acquisto come ospite e punti di ritiro

L’**acquisto come ospite** evita la creazione di un account permanente presso il negozio. Il venditore conserva comunque le informazioni necessarie per gestire l’ordine, l’assistenza e gli obblighi applicabili. Uno stesso indirizzo email può inoltre collegare acquisti effettuati in momenti diversi.

Un **punto di ritiro** può evitare di comunicare il domicilio come indirizzo di consegna. Il servizio può comunque richiedere un recapito, un codice di ritiro o un documento di identità. L’eventuale indirizzo di fatturazione resta un dato separato.

**Strumento utile — [SimpleLogin](https://simplelogin.io/).** Un alias dedicato a ciascun negozio permette di ricevere le conferme senza diffondere ovunque l’indirizzo principale. Mantienilo attivo finché può servirti per resi, garanzie o recupero dell’account. Se usi lo stesso numero di telefono e lo stesso indirizzo di consegna, gli ordini rimangono potenzialmente collegabili attraverso questi dati.

## 13.2 Carte, portafogli digitali e intermediari di pagamento

Il **PAN** (*Primary Account Number*) è il numero che identifica una carta di pagamento. La sua esposizione al venditore dipende da come viene raccolto e trattato durante la transazione.

Anche quando la pagina di pagamento sembra parte del negozio, i campi della carta possono essere forniti direttamente da un intermediario. In questo caso il browser può trasmettere il numero all’intermediario e il negozio può ricevere soltanto un riferimento per gestire l’operazione.

### Carte virtuali e tokenizzazione

Una **carta virtuale** fornisce credenziali digitali utilizzabili per pagare. A seconda dell’emittente, il numero può essere stabile, avere una durata limitata oppure essere destinato a un solo acquisto.

La **tokenizzazione** sostituisce il numero della carta con un valore alternativo, detto *token*. Nei sistemi di pagamento EMV, l’utilizzo del token può essere limitato a un dispositivo, un esercente o uno specifico contesto di pagamento.

Il token può rimanere stabile per più operazioni. Nei pagamenti contactless con Apple Pay, per esempio, il dispositivo presenta un numero associato alla carta sul dispositivo e genera un codice di sicurezza dinamico per la singola transazione. **Il fatto che il codice cambi a ogni pagamento non implica che cambi anche il numero presentato al terminale.**

| Strumento | Quando è utile | Quali informazioni restano disponibili |
| --- | --- | --- |
| Carta virtuale temporanea della banca | Acquisto online occasionale senza inserire i dati della carta principale | L’emittente riconduce il pagamento al cliente e il negozio conserva l’ordine |
| Google Wallet o Apple Pay | Pagamento contactless con una carta compatibile senza comunicare al terminale il PAN della carta fisica | L’esercente riceve i dati della transazione e un numero sostitutivo |
| PayPal | Pagamento online senza trasmettere direttamente al venditore le credenziali della carta collegata | PayPal gestisce l’operazione e il venditore può ricevere dati personali e di spedizione |
| Contanti | Acquisto in presenza senza registrare un addebito sulla carta | Restano lo scontrino ed eventuali collegamenti tramite tessera fedeltà o fattura nominativa |

### Quale applicazione scegliere?

**[Google Wallet](https://support.google.com/wallet/answer/7643925?hl=it)** è una scelta pratica su Android per ridurre l’esposizione del numero della carta nei pagamenti contactless. Verifica che la carta sia supportata. Le funzioni previste per i pagamenti in negozio possono differire da quelle offerte durante gli acquisti online.

Per un acquisto online occasionale, controlla prima se l’app della tua banca consente di creare una carta virtuale temporanea. Per esempio, **[Intesa Sanpaolo Mobile](https://www.intesasanpaolo.com/content/internetbanking/it/faq/common/faqHome/carte.privati.html)** offre, per le carte abilitate, numeri usa e getta o di durata. Per abbonamenti, prenotazioni con deposito e addebiti successivi verifica la compatibilità con il tipo di carta scelto.

**[PayPal](https://www.paypal.com/it/legalhub/paypal/privacy-full)** può essere utile se il negozio lo accetta e preferisci gestire il pagamento attraverso un intermediario. Prima di confermare, controlla quale indirizzo di spedizione è selezionato e quali dati verranno comunicati al venditore.

## 13.3 Programmi fedeltà e collegamento degli acquisti

Una **tessera fedeltà** introduce un identificatore stabile che il negozio può associare a più scontrini. Può essere una carta fisica, un codice nell’app o un numero cliente recuperato alla cassa tramite un recapito.

Supponiamo che un supermercato registri gli articoli acquistati e, quando viene presentata la tessera, associ lo scontrino al relativo profilo.

| Acquisto | Pagamento | Tessera | Collegamento tramite il programma fedeltà |
| --- | --- | --- | --- |
| Lunedì | Contanti | F482 | Profilo F482 |
| Mercoledì | Carta fisica | F482 | Profilo F482 |
| Sabato | Google Wallet | F482 | Profilo F482 |
| Domenica | Contanti | Assente | Nessun collegamento tramite la tessera |

Nei primi tre casi cambia il metodo di pagamento, ma la catena può ricostruire la sequenza degli acquisti attraverso lo stesso codice. Nell’ultimo caso manca questo collegamento specifico. Potrebbero esisterne altri, come una richiesta di consegna a domicilio.

### Raccolta punti, profilazione e marketing

Queste attività hanno scopi distinti.

- **Fidelizzazione.** Calcolare i punti accumulati e verificare il diritto a uno sconto.
- **Profilazione.** Analizzare frequenza, categorie di prodotti e abitudini di spesa per stimare interessi o preferenze.
- **Marketing diretto.** Inviare comunicazioni promozionali attraverso email, SMS o altri canali.

Un’offerta uguale per tutti può essere marketing senza profilazione individuale. Viceversa, un servizio può elaborare un profilo di acquisto anche senza inviare newsletter. Per capire quali attività vengono svolte, consulta le finalità descritte nell’informativa del programma e le preferenze disponibili nell’account.

Anche l’**app che conserva le tessere** e il **programma fedeltà del negozio** svolgono funzioni diverse. Tenere il codice a barre solo sul telefono può ridurre i dati affidati a un ulteriore servizio. Quando il codice viene letto alla cassa, il negozio riceve comunque lo stesso identificatore.

## 13.4 Registri pubblici delle transazioni e pseudonimia

Nei pagamenti con carta, i dettagli dell’operazione sono normalmente accessibili ai soggetti coinvolti secondo i rispettivi ruoli. In alcune reti di pagamento basate su **blockchain pubbliche**, come Bitcoin, le transazioni registrate sulla rete sono invece consultabili da chiunque.

Una transazione Bitcoin utilizza come **input** risultati di transazioni precedenti e crea nuovi **output**. Ciascun output indica un importo e le condizioni per spenderlo. Gli indirizzi sono una rappresentazione comune delle destinazioni di pagamento.

| Informazione | Visibilità nella blockchain di Bitcoin |
| --- | --- |
| Collegamenti tra transazioni | Pubblici attraverso i riferimenti agli output precedenti |
| Importi degli output | Pubblici |
| Nome anagrafico del titolare | Generalmente assente dai dati ordinari della transazione |
| Prodotti acquistati | Generalmente documentati dal venditore fuori dalla blockchain |

Si parla di **pseudonimia** perché un indirizzo può fungere da riferimento pubblico senza riportare il nome della persona che lo controlla. Un indirizzo, inoltre, può appartenere a un servizio che gestisce fondi per più clienti.

Consideriamo un’associazione che pubblica sul proprio sito un indirizzo Bitcoin per ricevere donazioni. Chi consulta il registro può osservare i trasferimenti verso quell’indirizzo. Il collegamento con il nome dell’associazione proviene dal sito. I nomi dei donatori e le ragioni dei versamenti non si ricavano automaticamente dal registro.

La persistenza del registro ha una conseguenza importante. Un’informazione pubblicata oggi può rendere interpretabili transazioni avvenute in passato. Inoltre, una singola operazione può includere più output, compreso un eventuale resto. Sommarli tutti e interpretare il risultato come prezzo di un acquisto può portare a una conclusione errata.

## Ripasso — Prima di confermare un acquisto

- [ ] Mi serve un account permanente o posso acquistare come ospite?
- [ ] Ho distinto i recapiti necessari alla consegna dai dati facoltativi per le promozioni?
- [ ] Il metodo di pagamento protegge il numero della carta? Quali altri dati riceve il venditore?
- [ ] La tessera fedeltà collega questo scontrino agli acquisti precedenti?
- [ ] Chi può leggere la ricevuta nella casella email o nelle notifiche?
- [ ] Potrò recuperare la conferma d’ordine se mi servirà un reso o un intervento in garanzia?

## Riferimenti essenziali

- [EDPB · Account obbligatori sui siti di commercio elettronico](https://www.edpb.europa.eu/documents/recommendation/recommendations-22025-on-the-legal-basis-for-requiring-the-creation-of_en) — Acquisto come ospite e minimizzazione dei dati.
- [EMVCo · Payment Tokenisation](https://www.emvco.com/news-publications/the-what-why-and-how-of-emv-payment-tokenisation/) e [Apple · Privacy e sicurezza di Apple Pay](https://support.apple.com/it-it/101554) — Numero sostitutivo e autorizzazione del pagamento.
- [Garante per la protezione dei dati personali · Fidelity card](https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/1103045) — Distinzione tra fidelizzazione, profilazione e marketing.
- [Bitcoin.org · Proteggi la tua privacy](https://bitcoin.org/it/proteggi-la-tua-privacy) — Visibilità pubblica delle transazioni.
- Privacy Guides — [Pagamenti privati](https://www.privacyguides.org/it/advanced/payments/) e [servizi finanziari](https://www.privacyguides.org/it/financial-services/).
