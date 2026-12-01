---
name: publish-information-center-article
description: Prepara e pubblica gli articoli di approfondimento e guida del Centro informazioni di Adobe Commerce provenienti dai ticket di assunzione Jira, inclusi gli articoli presentati nell’ambito di un’iniziativa epica. Utilizza quando ti viene richiesto di eseguire la pipeline di pubblicazione del Centro informazioni, preparare un articolo di acquisizione per la pubblicazione o pubblicare un articolo Approfondimenti e linee guida. Mantieni il contenuto inviato, convalida le linee guida di Experience League, genera rapporti di revisione, conferma le modifiche con ambito e apri una richiesta di pull con l’etichetta del nuovo argomento.
argument-hint: "Jira article ticket URL or key, and optional epic key"
source-git-commit: a1d0cb477b877620a08e5b247837f7114bd1b685
workflow-type: tm+mt
source-wordcount: '1773'
ht-degree: 0%
---

# Pipeline per la pubblicazione di articoli nel Centro informazioni

## Input e salvaguardie

- Richiedi un URL o una chiave per il ticket articolo. Leggi la descrizione, il materiale di origine, gli allegati, il posizionamento suggerito, i dettagli dell’autore, i revisori e la tempistica della pubblicazione.
- Se viene fornito un articolo epic, identificane i ticket ed esegui questa pipeline per ogni articolo richiesto. Non inventare un epic o elaborare biglietti non richiesti.
- Ispeziona il ramo, le linee guida dell’archivio e la struttura di lavoro prima di modificarla. Mantenere le modifiche non correlate e posizionare nell&#39;area intermedia solo i file appartenenti alla pubblicazione.
- Utilizza un ramo articolo dedicato. Se l’articolo descrive una funzionalità non rilasciata, conferma il ramo target o la tempistica della pubblicazione con l’utente.
- Mantenere il contenuto inviato, le attestazioni, gli esempi, l’ordine e la voce dell’autore. Non riscrivere per stile, ridurre, espandere o riorganizzare i contenuti senza un’approvazione esplicita.
- Correggere errori di grammatica o sintassi chiari. Correggere le imprecisioni tecniche solo con prove autorevoli; chiedere se una correzione potrebbe cambiare il significato o se le prove sono inconcludenti.
- Prima di agire sui commenti di revisione, presentare le modifiche proposte e chiedere all&#39;utente quali applicare. Non modificare, rispondere o risolvere i thread automaticamente. Mantieni aperte le domande differite sui contenuti per lo SME e registra le decisioni dell’utente nel rapporto sulle modifiche ai contenuti.
- Chiedi informazioni mancanti o ambigue. Non dedurre i titoli degli autori, le autorizzazioni fotografiche, i metadati non supportati, l’approvazione dell’origine, lo stato di avvio o le correzioni sostanziali.
- Conservare il materiale e i report di origine interni nell&#39;area di lavoro della sessione, a meno che l&#39;utente non richieda un&#39;altra posizione appropriata. Non inserire mai URL interni, credenziali, dettagli di acquisizione o materiale non approvato nei contenuti pubblicati o nelle descrizioni pubbliche di PR.
- Utilizza gli strumenti autenticati disponibili per il recupero dell’origine. Se l&#39;accesso non riesce, richiedere l&#39;accesso o il file di origine; non sostituire mai una pagina di accesso, un riepilogo di ricerca o una bozza ricostruita per l&#39;articolo inviato.
- Carica la struttura del documento Adobe applicabile, la sintassi Markdown, lo stile editoriale, l’ottimizzazione SEO (Search Engine Optimization) e l’individuazione, la localizzazione, la coerenza dei contenuti e le competenze relative al glossario di Commerce prima di eseguire l’authoring o la convalida.

## Processo

### Passaggio 1: creare il file Markdown dell’articolo

1. Recupera l’articolo effettivamente inviato, non solo la descrizione dell’assunzione. Conservate una copia di origine nell&#39;area di lavoro della sessione per il confronto.
1. Leggere gli articoli rappresentativi e le linee guida per la governance interna in `help/information-center/guidance-and-insights/`.
1. Utilizza il **posizionamento suggerito** per selezionare la sottocartella in `help/information-center/guidance-and-insights/`. Chiedi se è mancante o ambiguo.
1. Se l’origine è Markdown, crea un nuovo articolo Markdown in tale posizione. In caso contrario, converti l’origine in Markdown utilizzando i pattern di articolo esistenti senza modificarne il significato o eliminarne il contenuto.
1. Utilizza un nome di file descrittivo, in minuscolo e sillabato. Aggiungi i metadati richiesti per titolo e descrizione e una H1 maiuscola/minuscola.
1. Segui i pattern di metadati verificati senza copiare gli identificatori generati come `exl-id`, `TQID` o rivedere i timestamp. Utilizzare solo valori di tassonomia verificati.

### Passaggio 2: aggiornare la panoramica e il sommario

1. Aggiungi un collegamento descrittivo agli articoli e un riepilogo basato sull&#39;origine all&#39;indice degli articoli **Inizia l&#39;esplorazione** in `help/information-center/guidance-and-insights/overview.md`. Mantenere l&#39;intestazione e tutte le voci e i riepiloghi degli articoli esistenti; non sostituire l&#39;indice o rimuovere le voci a meno che l&#39;utente non approvi esplicitamente.
1. Aggiungere l&#39;articolo in Approfondimenti e indicazioni in `help/information-center/TOC.md`, seguendo la sintassi, il rientro e l&#39;ordinamento esistenti.
1. Mantenere gli ID e le voci di sezione esistenti. Conferma che l’articolo sia elencato una sola volta nei sommari e non presenti collegamenti locali interrotti.
1. Confronta l’indice della panoramica con il ramo di base: tutte le voci esistenti devono rimanere e il nuovo articolo deve apparire esattamente una volta. Verifica che il ramo inviato contenga anche l’indice completo. Distingue la versione PR non pubblicata dalla pagina live; la nuova voce non verrà visualizzata in produzione finché le modifiche della pubblicazione non vengono unite e distribuite.
1. Chiedi conferma prima di aggiungere una nuova sezione di navigazione di primo livello, che richiede una revisione dell’architettura delle informazioni.

### Passaggio 3: generare e aggiungere il banner

1. Ispeziona i banner di approfondimento e guida esistenti per dimensioni, palette, composizione e markup degli articoli.
1. Genera un banner originale ispirato all’articolo inviato. Un SVG autonomo è adatto quando corrisponde ai modelli esistenti.
1. Archiviarlo in `help/information-center/assets/guidance-and-insights/` con un nome file descrittivo e fare riferimento a esso dall&#39;articolo.
1. Copia le figure dell’articolo fornito nella stessa cartella delle risorse senza modificare gli originali. Rinomina le copie in base al loro contenuto, utilizzando nomi sillabati minuscoli e aggiorna ogni riferimento all&#39;articolo. Verificare le copie identiche ai byte prima di eseguire il commit. Se un hook dell’archivio esistente le ottimizza in modo senza perdite, verifica successivamente dimensioni identiche e pixel decodificati; chiedi conferma prima di accettare qualsiasi modifica visiva.
1. Aggiungi testo alternativo descrittivo. Mantieni le risorse entro i limiti di dimensione di Experience League, evita dipendenze esterne o contenuti SVG eseguibili e mantieni l’origine modificabile, se applicabile.
1. Rendering e ispezione del banner per verificarne la leggibilità, il ritaglio, il contrasto e la coerenza. Non richiedere la convalida visiva se erano possibili solo controlli sorgente o XML.
1. Chiedi informazioni su branding, immagini, autorizzazioni o trattamento del testo incerti.

### Passaggio 4: aggiungi l’autore

1. Seguite il pattern di articolo esistente per il posizionamento della linea di base e la tabella HTML.
1. Utilizza il nome dell’autore verificato e il titolo della pubblicazione. Chiedi se il ruolo fornito è di stenografia o se il titolo pubblico previsto non è chiaro.
1. Cerca il ritratto dell&#39;autore in `help/information-center/assets/guidance-and-insights/`.
1. Se l&#39;immagine non è presente, richiedere all&#39;utente di aggiungerla; non creare un ritratto o sostituire l&#39;immagine di un&#39;altra persona.
1. Se il ritratto pertinente non è tracciato o la sua approvazione non è chiara, conferma che si tratta della risorsa di pubblicazione prevista prima di includerla.
1. Utilizza testo alternativo verticale descrittivo e corrisponde alle dimensioni immagine esistenti.

### Passaggio 5: Convalidare e generare rapporti

Genera un rapporto di convalida iniziale di Experience League prima di correggere i risultati. Salvatela nell&#39;area di lavoro della sessione e trasmettetela all&#39;utente.

Per ogni risultato, includi la gravità, il file e la riga, le prove citate, la regola o la fonte tecnica pertinente, la correzione proposta e se è necessaria l’approvazione dell’utente.

Seleziona:

- Metadati richiesti, valori di campo documentati, limiti di titolo e descrizione, allineamento H1 e identificatori generati.
- Gerarchia delle intestazioni, ancoraggi, supporto per Markdown e HTML, formattazione degli elenchi, code fence e sintassi dei componenti ExL.
- Navigazione, collegamenti in entrata, percorsi locali, collegamenti esterni, riferimenti a immagini, testo alternativo, dimensioni delle risorse e rendering di banner/linee.
- Grammatica, ortografia, punteggiatura, maiuscole, terminologia, tag di localizzazione, chiarezza e coerenza dei contenuti.
- Dichiarazioni tecniche relative a documentazione autorevole del prodotto o materiale approvato, inclusa la disponibilità e la tempistica del lancio.
- Fedeltà alla fonte inviata: nessuna omissione, aggiunta di attestazioni, modifiche di significato non intenzionali o modifiche non correlate.

Distinguere i blocchi di pubblicazione dai risultati di stile informativo. Segnala i problemi stilistici senza riscrivere l’articolo in modo silenzioso. Utilizzare gli strumenti di convalida esistenti quando disponibili; identificare esplicitamente i controlli manuali e quelli non disponibili. Non considerare il rendering di anteprima come prova della compatibilità di Experience League.

### Passaggio 6: Correggere i risultati

1. Correggi gli errori di grammatica, sintassi, formattazione, collegamento, metadati e cablaggio delle risorse non ambigui senza modificarne il significato.
1. Chiedi all’utente informazioni su modifiche sostanziali, correzioni tecniche incerte, prove mancanti o riscritture stilistiche.
1. Convalida nuovamente le superfici interessate e confronta con l&#39;origine mantenuta.
1. Aggiorna il rapporto con risultati fissi, approvati, differiti e bloccati. Non contrassegnare l’articolo come pronto per la pubblicazione finché i bloccanti rimangono.

### Passaggio 7: conferma l’articolo preparato

1. Verifica che le modifiche all’articolo con ambito siano pronte e che sia escluso lavoro non correlato.
1. Posiziona nell’area intermedia solo l’articolo, la panoramica, il sommario, le risorse approvate e l’abilità di pubblicazione, se è stato creato o aggiornato per questa attività.
1. Esegui il commit con l’ID del ticket dell’articolo e un messaggio descrittivo. Includi il trailer di co-authoring richiesto.
1. Consenti il completamento degli hook dell’archivio esistenti. Prima di continuare, ispezionane i risultati e riconvalida eventuali risorse trasformate.

### Passaggio 8: rivedere le modifiche salvate

1. Esamina tutte le modifiche di cui è stato eseguito il commit per questa pubblicazione, inclusi l&#39;articolo completo, la panoramica, il sommario, il nome, il banner e le modifiche al flusso di lavoro.
1. Esamina l’origine mantenuta e le linee guida ExL applicabili, non solo il riepilogo delle differenze.
1. Crea un rapporto di revisione delle modifiche confermate nell’area di lavoro della sessione con evidenze, errori e limitazioni di convalida.
1. Presentare i risultati e le modifiche proposte all&#39;utente prima di applicare le correzioni di revisione. Applica solo correzioni approvate; non presumere.
1. Convalida le correzioni e aggiorna il rapporto.

### Passaggio 9: confermare le correzioni di revisione

Esegui il commit delle nuove correzioni con ambito tramite un messaggio descrittivo e un trailer del coautore richiesto. Se non sono state necessarie correzioni, registrare il risultato invece di creare un commit vuoto.

### Passaggio 10: generare il corpo PR

1. Richiama `create-pr-body`.
1. Confrontare le modifiche dei rami di cui è stato eseguito il commit con la base confermata; escludere le modifiche non correlate della struttura di lavoro.
1. Segui il modello PR dell’archivio e i requisiti per i contributi. Richiama `exl-construct-product-url` per le pagine Experience League interessate.
1. Includi lo scopo in base all’origine, gli URL completi delle pagine interessate, l’ID del ticket non aggiornato, lo stato di convalida ed eventuali gate di avvio o revisione in sospeso.
1. Includi l&#39;elenco di controllo dell&#39;etichetta `new-topic` richiesto e il digest Novità qualificato. Non inserire URL interni nel corpo della PR.
1. Salvate il corpo generato nell&#39;area di lavoro della sessione.

### Passaggio 11: conferma le modifiche rimanenti e invia

1. Eseguire il commit delle modifiche rimanenti; non creare un commit vuoto o rapporti di sessione di commit solo per soddisfare questo passaggio.
1. Se il contenuto impegnato viene modificato dopo la generazione del corpo, rigenera il corpo PR.
1. Verificare il contenuto finale del ramo e inviare il ramo dedicato al telecomando appropriato senza forzare.
1. Non includere file non tracciati non correlati né modificare commit esistenti senza l&#39;approvazione esplicita.

### Passaggio 12: creare la PR

1. Richiama `create-pull-request` e crea il PR utilizzando il corpo generato e il ramo di base confermato.
1. Aggiungi l&#39;etichetta `new-topic` esatta e verifica che sia presente.
1. Controllare lo stato di intestazione, base, corpo, etichette e convalida del PR remoto. Segnala accuratamente i controlli in sospeso o non riusciti.
1. Restituisci i collegamenti ai rapporti PR, di convalida e revisione ed eventuali gate di pubblicazione rimanenti.
1. Non unire automaticamente né rappresentare la creazione di PR come pubblicazione di produzione.

### Passaggio 13: allegare i rapporti di pubblicazione a Jira

1. Crea due rapporti Markdown separati per il ticket articolo:
   - **Correzioni di convalida ExL:** errori di elenco effettivamente corretti, con prove e verifiche precedenti/successive. Distinguere i controlli manuali delle linee guida dai risultati automatizzati di lint o pipeline. Mantieni separati i risultati non risolti; non elencare mai un problema differito come risolto.
   - **Modifiche al contenuto e domande:** confrontare l&#39;origine inviata con l&#39;articolo corrente. Registra le modifiche apportate a prosa, metadati, intestazione, formattazione, nome, immagine e testo alternativo. Distingue le modifiche della pipeline da quelle dei collaboratori successivi e contrassegna le modifiche e i commenti di revisione non risolti per l’approvazione dello SME.
1. Includi il collegamento PR, il percorso dell’articolo, il commit rivisto, lo stato di convalida, le decisioni dell’utente e i gate di pubblicazione/disponibilità generale in sospeso. Non affermare che l&#39;articolo sia immutato o completamente approvato se successivamente ne cambia il significato.
1. Salva i rapporti nell’area di lavoro della sessione; non eseguire il commit dei rapporti di revisione interni nel contenuto pubblicato.
1. Controlla gli allegati dei ticket e i commenti esistenti per evitare la duplicazione dei rapporti. Allega entrambi i rapporti al ticket dell’articolo utilizzando uno strumento Jira autenticato.
1. Aggiungere un commento di Jira che spieghi lo scopo di ogni rapporto, citi gli allegati e richieda risposte alle domande in sospeso relative alle PMI. Specificare esplicitamente lo stato del blocco unione.
1. Verificare che siano stati memorizzati sia gli allegati che i commenti esplicativi. Se un caricamento si interrompe per timeout, controlla gli allegati prima di riprovare.
1. Se le modifiche successive influiscono sui rapporti, allega aggiornamenti con versioni chiare e identifica quali rapporti precedenti sostituiscono. Mostra all’utente i collegamenti del rapporto e le domande rimanenti.
