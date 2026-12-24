# Capitolo 10 — File e servizi cloud

*Privacy e anonimato su Internet · Parte II — Privacy quotidiana*

Quando si condivide un file, occorre controllare **che cosa contiene la copia**, **chi può aprirla** e **quali altre versioni restano disponibili**. Un PDF oscurato correttamente serve a poco se il destinatario può aprire anche il documento originale nella stessa cartella condivisa.

## 10.1 EXIF, coordinate GPS e miniature incorporate

I **metadati EXIF** (*Exchangeable Image File Format*) descrivono le condizioni in cui è stata prodotta un’immagine. I campi presenti dipendono dal dispositivo, dalle impostazioni di acquisizione e dai programmi che hanno elaborato il file.

| Campo | Informazione che può rivelare |
| --- | --- |
| `DateTimeOriginal` | Data e ora dello scatto secondo l’orologio del dispositivo |
| `GPSLatitude` e `GPSLongitude` | Coordinate geografiche associate alla foto |
| `Make` e `Model` | Produttore e modello del dispositivo |
| `Software` | Programma che ha elaborato l’immagine |
| `ThumbnailImage` | Miniatura incorporata nel file |

La **miniatura incorporata** è una piccola copia dell’immagine utilizzata per mostrare rapidamente un’anteprima. Se un programma modifica la foto principale senza aggiornare la miniatura, quest’ultima può conservare dettagli eliminati con il ritaglio.

### Controllare una foto su Debian

[ExifTool](https://manpages.debian.org/trixie/libimage-exiftool-perl/exiftool.1p.en.html), disponibile su Debian nel pacchetto `libimage-exiftool-perl`, permette di leggere i metadati senza caricare il file su un servizio esterno. Per controllare una propria fotografia JPEG si può usare il comando seguente.

```bash
exiftool -a -G1 -s foto.jpg
```

L’opzione `-a` mostra anche i campi duplicati, `-G1` indica il gruppo di provenienza e `-s` visualizza i nomi tecnici dei campi. È utile controllare l’intero elenco perché informazioni simili possono essere registrate anche in formati di metadati diversi da EXIF, come XMP e IPTC.

Se il campo `ThumbnailImage` è presente, puoi estrarre l’anteprima in un nuovo file per confrontarla con la fotografia principale. Scegli un nome di destinazione che non sia già in uso.

```bash
exiftool -b -ThumbnailImage foto.jpg > anteprima.jpg
```

**Quando usare ExifTool e quando usare mat2?** ExifTool è utile per esaminare i singoli campi e le anteprime. Per generare una copia da condividere, [mat2](https://manpages.debian.org/trixie/mat2/mat2.1.en.html), introdotto nel capitolo 9, permette di rimuovere i metadati riconosciuti. Esegui il controllo finale sulla copia esportata, perché il programma di modifica può aver aggiunto nuove informazioni durante il salvataggio.

## 10.2 Autori, revisioni, commenti e livelli nascosti nei PDF

Un documento può contenere informazioni che non compaiono nella normale visualizzazione della pagina. Prima di distribuirlo è utile distinguere tre elementi.

- **Proprietà del documento.** Autore, titolo, organizzazione, date e software utilizzato.
- **Contenuti di revisione.** Commenti, nomi dei revisori, proposte di modifica e testi contrassegnati come eliminati.
- **Oggetti incorporati.** Allegati, immagini, livelli grafici e campi di moduli che possono contenere dati autonomi.

In un documento di testo, nascondere le revisioni cambia ciò che appare sullo schermo. Per preparare una versione definitiva occorre esaminare le modifiche, accettarle o rifiutarle e rimuovere i commenti dalla copia destinata alla distribuzione.

**Applicazione consigliata — [LibreOffice Writer](https://help.libreoffice.org/latest/it/text/shared/optionen/securityoptionsdialog.html).** Le opzioni di sicurezza consentono di attivare avvisi in presenza di commenti e modifiche registrate, oltre a rimuovere alcune informazioni personali al salvataggio. Gli avvisi aiutano a individuare dati dimenticati durante la revisione.

### Il testo invisibile delle scansioni

Il **riconoscimento ottico dei caratteri** (OCR) permette di trasformare il testo di una scansione in caratteri ricercabili. Un PDF può contenere sia l’immagine della pagina sia uno strato di testo invisibile sovrapposto.

Se si copre un nome soltanto nell’immagine, il testo riconosciuto può rimanere selezionabile. Vale anche il caso inverso. Eliminare il testo OCR lascia il nome leggibile nella fotografia della pagina. Una verifica completa deve quindi riguardare entrambe le rappresentazioni.

## 10.3 Oscuramento dei dati e verifica del documento esportato

L’**oscuramento permanente** (*redaction*) rimuove l’informazione dalla copia da distribuire. Un rettangolo nero sovrapposto al testo può limitarsi a coprirlo, lasciando intatti i caratteri sottostanti.

Quando possiedi il documento sorgente, la soluzione più semplice è spesso creare una copia, eliminare i dati superflui e generare un nuovo PDF. Se occorre conservare la disposizione originale della pagina, puoi usare uno strumento dedicato.

### Procedura con LibreOffice

1. Lavora su una copia e seleziona **Strumenti → Oscura**. LibreOffice prepara una versione del documento in Draw.
2. Contrassegna le aree da oscurare. Controlla anche intestazioni, piè di pagina, firme e ricorrenze dello stesso dato.
3. Usa **Esportazione oscurata (nero)** oppure **Esportazione oscurata (bianco)**. Questi comandi finalizzano l’oscuramento. Il comando ordinario *Esporta direttamente in PDF* produce invece una copia destinata alla revisione e può mantenere il testo.
4. Chiudi il documento di lavoro e riapri il PDF esportato in un altro lettore. Verifica che il file selezionato per l’invio sia quello appena controllato.

### Verifica della copia finale

| Controllo | Che cosa cercare |
| --- | --- |
| Ispezione visiva con ingrandimento | Caratteri parzialmente visibili, firme e dati ripetuti |
| Ricerca e copia del testo | Nomi, numeri e frammenti che dovrebbero essere stati rimossi |
| Proprietà e pannelli del lettore PDF | Autore, commenti, livelli e allegati residui |
| Nome del file | Dati identificativi presenti nel nome anche se assenti dalle pagine |

Su Debian, [pdftotext](https://manpages.debian.org/trixie/poppler-utils/pdftotext.1.en.html), incluso nel pacchetto `poppler-utils`, consente un controllo aggiuntivo.

```bash
pdftotext documento_finale.pdf -
```

Il trattino finale invia il testo estratto al terminale. Esegui il controllo in un ambiente riservato. **Un risultato vuoto non dimostra che il documento sia privo di dati sensibili.** Il programma potrebbe non riuscire a estrarre i caratteri, oppure le pagine potrebbero essere semplici immagini.

## 10.4 Link pubblici, permessi, versioni e cestini

In un servizio cloud, l’accesso a un file dipende sia dal **pubblico autorizzato** sia dalle **operazioni consentite**. Sono due impostazioni distinte.

| Modalità di condivisione | Chi può accedere | Impiego appropriato |
| --- | --- | --- |
| Accesso limitato ad account specifici | Persone o gruppi autorizzati | Documenti personali o di lavoro |
| Chiunque abbia il link | Chi ottiene il collegamento, anche per inoltro | Materiale che può circolare oltre i destinatari iniziali |
| Pubblicazione sul web | Pubblico potenzialmente illimitato | Contenuti destinati alla diffusione pubblica |

I ruoli più comuni sono **lettore**, **commentatore** ed **editor**. Se una persona deve soltanto leggere il documento, assegnarle il ruolo di editor amplia inutilmente le operazioni disponibili. Il permesso di sola lettura può comunque consentire il download o la copia del contenuto.

**Esempio — [Google Drive](https://support.google.com/drive/answer/2494822?hl=it).** Per inviare un PDF a un solo destinatario, imposta l’accesso generale su *Con limitazioni*, aggiungi il suo indirizzo e assegna il ruolo di lettore. Controlla anche i permessi ereditati dalla cartella superiore. Se la cartella è già condivisa con un gruppo, altre persone potrebbero avere accesso al file.

### Versioni precedenti e cestino

La **cronologia delle versioni** permette di recuperare stati precedenti dello stesso file. Il **cestino** conserva temporaneamente elementi eliminati. Le regole di conservazione dipendono dal servizio, dal formato e dal tipo di account.

Su Google Drive la gestione delle versioni di un PDF caricato è diversa da quella di un documento creato con Documenti Google. Chi dispone dei permessi necessari potrebbe recuperare una versione precedente contenente dati che nella versione attuale sono stati oscurati.

Per distribuire una copia depurata di un documento riservato, **crea un nuovo file in una cartella con accessi controllati**. Evita di caricarlo come revisione dell’originale condiviso. Se il vecchio collegamento è già circolato, controllane separatamente i permessi. La revoca non elimina le copie che qualcuno ha già scaricato.

## 10.5 Cifratura lato client, sincronizzazione e ripristino dei backup

La **cifratura lato client** avviene sul dispositivo prima del caricamento. Se le chiavi rimangono sotto il controllo esclusivo dell’utente, il fornitore cloud conserva file cifrati senza poter leggerne il contenuto.

**Applicazione consigliata — [Cryptomator](https://docs.cryptomator.org/en/latest/desktop/accessing-vaults/).** È utile per conservare documenti personali su un servizio cloud già in uso. Il programma crea una cassaforte virtuale (*vault*) che presenta due viste degli stessi dati.

- Nella **cartella sincronizzata** si trovano i file cifrati che il programma cloud trasferisce al server.
- Nell’**unità virtuale sbloccata** l’utente apre e modifica i documenti in chiaro. Cryptomator gestisce la cifratura durante il salvataggio.

È essenziale sincronizzare la cartella cifrata. Se si configura un secondo programma per caricare direttamente i documenti dall’unità sbloccata, al servizio possono arrivare copie in chiaro.

Cryptomator protegge contenuti e nomi dei file. Restano osservabili informazioni come dimensioni e orari di modifica. Inoltre, un editor può creare copie temporanee al di fuori della cassaforte. La cifratura lato client limita anche le funzioni che richiedono al servizio di leggere i file, come l’anteprima e la modifica online.

### Sincronizzazione e backup

| Funzione | Obiettivo | Che cosa accade dopo una cancellazione accidentale? |
| --- | --- | --- |
| Sincronizzazione | Mantenere allineate le copie correnti | La cancellazione può propagarsi agli altri dispositivi |
| Cronologia cloud | Recuperare versioni precedenti | Il recupero dipende dai tempi di conservazione e dall’accesso al servizio |
| Backup indipendente | Conservare copie recuperabili in momenti diversi | Si può ripristinare una copia precedente se il backup è integro e accessibile |

**Applicazione consigliata — [restic](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html).** È uno strumento da terminale per creare backup cifrati su disco esterno o in un archivio remoto. Ogni *snapshot* rappresenta lo stato dei file inclusi in una determinata esecuzione del backup.

Per una prova di ripristino su Debian, supponiamo di avere già un archivio restic in `/mnt/backup/archivio`, dedicato a una sola cartella di documenti. Scegli come destinazione una cartella nuova, privata, esterna alla sincronizzazione e con spazio sufficiente.

```bash
restic -r /mnt/backup/archivio snapshots
restic -r /mnt/backup/archivio restore latest --target "$HOME/prova-ripristino"
```

Il primo comando elenca le copie disponibili. Il secondo ripristina l’intero snapshot più recente. Se un documento era già stato eliminato prima dell’ultimo backup, sostituisci `latest` con l’identificatore di uno snapshot precedente alla cancellazione.

Apri alcuni file ripristinati e verificane il contenuto. Se il backup contiene una cassaforte Cryptomator, controlla anche di poterla sbloccare. In questo caso servono sia le credenziali dell’archivio restic sia quelle della cassaforte. Conservare l’unica copia delle credenziali dentro l’archivio che devono aprire renderebbe impossibile il recupero.

## Ripasso — Prima di condividere o archiviare un file

- [ ] Ho controllato metadati, miniature e nome del file finale?
- [ ] Ho verificato commenti, revisioni, allegati e testo OCR?
- [ ] Ho usato l’esportazione oscurata e riaperto il PDF prodotto?
- [ ] Ho controllato destinatari, ruolo assegnato e accessi ereditati dalla cartella?
- [ ] La copia condivisa ha una cronologia separata dall’originale riservato?
- [ ] Il servizio cloud riceve la versione cifrata prevista?
- [ ] Ho provato a ripristinare e aprire i file senza dipendere dagli originali?

## Riferimenti essenziali

- Privacy Guides — [Rimozione di dati e metadati](https://www.privacyguides.org/it/data-redaction/) e [archiviazione sul cloud](https://www.privacyguides.org/it/cloud/).
- [LibreOffice · Oscuramento](https://help.libreoffice.org/latest/it/text/shared/guide/redaction.html) e [Adobe · Dati sensibili nei PDF](https://helpx.adobe.com/acrobat/desktop/protect-documents/redact-pdfs/redactable-data.html).
- Google Drive — [Versioni dei file](https://support.google.com/drive/answer/2409045?hl=it) e [gestione del cestino](https://support.google.com/drive/answer/2375102?hl=it).
- [Cryptomator · Garanzie e limiti della cifratura](https://docs.cryptomator.org/en/latest/security/security-target/).
- restic — [Gestione dell’archivio](https://restic.readthedocs.io/en/stable/045_working_with_repos.html) e [ripristino dei backup](https://restic.readthedocs.io/en/stable/050_restore.html).
