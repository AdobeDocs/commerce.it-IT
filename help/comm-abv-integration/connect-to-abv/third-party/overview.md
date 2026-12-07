---
title: Funzionamento dell’integrazione con Commerce di terze parti
description: Scopri come un catalogo di e-commerce di terze parti si connette a [!DNL Adobe Brand Visibility] tramite [!DNL Adobe Commerce Optimizer], dall'acquisizione alla sincronizzazione.
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# Funzionamento dell’integrazione con e-commerce di terze parti

I commercianti su piattaforme come [!DNL Salesforce B2C Commerce], [!DNL SAP Commerce] o una piattaforma gestita internamente possono utilizzare [!DNL Adobe Brand Visibility] senza eseguire la riorganizzazione. Mantenere la piattaforma commerce, la vetrina e il sistema di catalogo e inviare il catalogo prodotti a [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] utilizza tale catalogo per generare [PDP e l&#39;arricchimento del catalogo](../../enrich-products/overview.md) per la revisione e l&#39;approvazione.

>[!NOTE]
>
>Questa funzionalità è disponibile sia con [!DNL Adobe Commerce Optimizer] che con [!DNL Adobe Commerce Optimizer] headless. Questa guida utilizza [!DNL Adobe Commerce Optimizer] per fare riferimento a entrambi.

## Flusso dei dati {#data-flow}

Nell&#39;immagine seguente viene illustrato l&#39;invio di un catalogo di e-commerce di terze parti a [!DNL Adobe Brand Visibility] tramite [!DNL Adobe Commerce Optimizer].

![Panoramica sull&#39;integrazione di terze parti](../../assets/abv-integration-overview.png)

| Direzione | Cosa si muove |
| --- | --- |
| **Catalogo esterno a[!DNL Adobe Brand Visibility]** | Il catalogo connesso fornisce dati di prodotti e URL utilizzati da [!DNL Adobe Brand Visibility] per generare opportunità e suggerimenti. |
| **[!DNL Adobe Brand Visibility]a catalogo e vetrina** | L&#39;arricchimento del catalogo approvato è scritto come descritto in [Origini catalogo supportate](../../overview.md#supported-catalog-sources). L’arricchimento PDP approvato viene fornito agli agenti di intelligenza artificiale nella vetrina tramite Ottimizza in Edge. |

Il video seguente illustra l’integrazione tra Adobe Brand Visibility e Adobe Commerce Optimizer utilizzando una vetrina Salesforce Commerce Cloud.

>[!VIDEO](https://video.tv.adobe.com/v/3509189?captions=ita)

## Vantaggi {#benefits}

- **Nessuna riformattazione.** [!DNL Adobe Commerce Optimizer] funziona insieme alla piattaforma, alla vetrina e al sistema di cataloghi esistenti.
- **Un feed per entrambe le ottimizzazioni.** Un singolo feed di catalogo a [!DNL Adobe Commerce Optimizer] potenzia l&#39;arricchimento e l&#39;arricchimento del catalogo PDP.
- **Arricchisci una volta, utilizza ovunque.** Dopo aver sincronizzato nuovamente l’arricchimento del catalogo, questo raggiunge la vetrina, i mercati, i feed pubblicitari e altri canali che utilizzano il catalogo.
- **Nessuna modifica della vetrina per l&#39;arricchimento PDP.** Viene distribuito solo agli agenti di intelligenza artificiale sul server Edge CDN, in modo da non modificare il codice o i modelli della vetrina.
- **Rimani in controllo.** Rivedi e approva ogni suggerimento prima che venga pubblicato e ripristina lo stato precedente in qualsiasi momento. Adobe non scrive mai direttamente nella piattaforma commerce.

## Architettura {#architecture}

![Architettura di e-commerce di terze parti](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **Invia il catalogo a [!DNL Adobe Commerce Optimizer].** Un&#39;integrazione in esecuzione in [!DNL Adobe App Builder] legge i dati di prodotto dalla piattaforma e li invia a [!DNL Adobe Commerce Optimizer].
1. **Rivedi i suggerimenti in [!DNL Adobe Brand Visibility].** [!DNL Adobe Brand Visibility] analizza le pagine di catalogo e di prodotto e genera suggerimenti PDP e di arricchimento del catalogo. Puoi rivederli, modificarli e approvarli.
1. **Distribuire le ottimizzazioni approvate.**
   - **Arricchimento PDP (3a):** [!DNL Adobe Brand Visibility] distribuisce le ottimizzazioni PDP approvate nel server Edge CDN tramite Ottimizza in Edge. Gli agenti di intelligenza artificiale ricevono la pagina arricchita. Gli acquirenti ricevono la tua pagina originale.
   - **Arricchimento catalogo (3b):** [!DNL Adobe Brand Visibility] scrive le ottimizzazioni del catalogo approvate in [!DNL Adobe Commerce Optimizer] come livello. Il catalogo di base in [!DNL Adobe Commerce Optimizer] è invariato.
1. **Recuperare il catalogo ottimizzato.** [!DNL Adobe Commerce Optimizer] genera un evento quando un prodotto è ottimizzato. Una seconda integrazione App Builder ascolta l’evento, legge il prodotto ottimizzato e lo scrive nel catalogo come fonte di verità.

### Cosa cambia e dove {#what-changes}

| | Arricchimento PDP | Arricchimento del catalogo |
| --- | --- | --- |
| Cosa cambia | Una versione della pagina del prodotto con interfaccia IA e dati di prodotto strutturati | Nome e descrizione del prodotto |
| Dove vive il cambiamento | All’estremità della rete CDN | In [!DNL Adobe Commerce Optimizer] come livello [!DNL Adobe Brand Visibility], quindi nel catalogo dopo averlo sincronizzato |
| Chi lo vede | Solo agenti di IA | Tutti, su ogni canale che utilizza il catalogo |
| Modifiche al backend di catalogo o e-commerce | Nessuno | Solo ciò che viene scritto dall&#39;integrazione di sincronizzazione |
| Lavoro sviluppatore | Acquisizione del catalogo | Acquisizione del catalogo e integrazione di sincronizzazione |
| Rollback | Ripristino dello stato precedente in [!DNL Adobe Brand Visibility]. Il bordo smette di servire l&#39;ottimizzazione. | Ripristino dello stato precedente in [!DNL Adobe Brand Visibility]. [!DNL Adobe Commerce Optimizer] rimuove il livello e l&#39;integrazione di sincronizzazione ripristina i valori originali. |

## Concetti chiave {#key-concepts}

| Termine | Definizione |
| --- | --- |
| Origine catalogo di verità | Il sistema in cui vengono gestiti oggi i dati dei prodotti, ad esempio la piattaforma commerce o il sistema di gestione delle informazioni sui prodotti (PIM, Product Information Management). |
| Catalogo base | I dati del prodotto non modificati inviati a [!DNL Adobe Commerce Optimizer]. |
| Origine catalogo | Set di dati di prodotto specifico per le impostazioni locali in [!DNL Adobe Commerce Optimizer], ad esempio `en-US`. Invii ogni prodotto una volta per origine di catalogo. |
| Livello catalogo | Un set di sostituzioni memorizzato sopra il catalogo di base senza modificarlo. [!DNL Adobe Brand Visibility] scrive l&#39;arricchimento del catalogo in un livello denominato [!DNL Adobe Brand Visibility]. |
| Vista catalogo | Visualizzazione configurata del catalogo [!DNL Adobe Commerce Optimizer] che definisce l&#39;origine e i livelli del catalogo restituiti. La lettura di un prodotto tramite una vista catalogo restituisce il catalogo di base con i livelli uniti in. |

## Tecnologie Adobe {#adobe-technologies}

| Tecnologia | Ruolo in questa soluzione |
| --- | --- |
| [!DNL Adobe Brand Visibility] | Fornisce informazioni sulla visibilità AI. Genera, distribuisce e ripristina le ottimizzazioni di PDP e cataloghi. |
| [!DNL Adobe Commerce Optimizer] | Servizio SaaS (Software as a Service), catalogo e merchandising. Memorizza il catalogo di base e il livello [!DNL Adobe Brand Visibility] e fornisce la pagina [!UICONTROL Data Sync], le visualizzazioni del catalogo e gli eventi del catalogo. |
| [!DNL Commerce Cloud Manager] | Fornisce l&#39;ID tenant [!DNL Adobe Commerce Optimizer], l&#39;area geografica e il tipo di ambiente. |
| API e SDK di acquisizione dati [!DNL Adobe Commerce Optimizer] | API REST e SDK TypeScript/JavaScript e Java per l’invio di prodotti, metadati di attributi, categorie, listini prezzi e prezzi. |
| API GraphQL per merchandising [!DNL Adobe Commerce Optimizer] | Legge il prodotto ottimizzato tramite una vista catalogo. |
| [!DNL Adobe Developer Console] | Crea il progetto, le credenziali, i servizi API e le registrazioni di eventi per le integrazioni. |
| [!DNL Adobe App Builder] e [!DNL Adobe I/O Runtime] | Ospita le integrazioni di acquisizione e sincronizzazione back come azioni di runtime, con pianificazione e archiviazione dello stato dell’applicazione. |
| [!DNL Adobe I/O Events] | Distribuisce [!DNL Adobe Commerce Optimizer] eventi catalogo all&#39;azione di runtime di sincronizzazione. |

## Prerequisiti {#prerequisites}

Oltre ai [prerequisiti generali](../../prerequisites.md), è necessario:

| Cosa ti serve | Perché | Dove prenderlo |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer] tenant (inizia con una sandbox) | Memorizza il catalogo e il catalogo ottimizzato. | [!DNL Commerce Cloud Manager]. Prendere nota dell&#39;ID tenant, dell&#39;area geografica (ad esempio `na1`) e del tipo di ambiente. |
| [!DNL Adobe Developer Console] progetto nella stessa organizzazione Adobe, creato dal modello [!DNL Adobe App Builder] | Ospita le applicazioni di acquisizione e sincronizzazione. | [!DNL Adobe Developer Console] |
| Servizi API: [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events] e [!DNL I/O Management API] | Consenti alle applicazioni di inviare dati a [!DNL Adobe Commerce Optimizer] e di sottoscrivere i relativi eventi. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## Ciclo di vita dell&#39;implementazione {#implementation-lifecycle}

![Ciclo di vita implementazione](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| Passaggio | Configurazione | Proprietario | Completato quando |
| --- | --- | --- | --- |
| Prima di iniziare: [Prepara i dati del catalogo](prepare-catalog-data.md) | Mappatura di campi tra la piattaforma e [!DNL Adobe Commerce Optimizer] | Sviluppatore e merchandiser | La mappatura riguarda i dati di base, di intento e di relazione. |
| [Passaggio 1: inserire il catalogo](ingest-catalog.md) | Un’applicazione di acquisizione e una vista catalogo | Sviluppatore | I prodotti vengono visualizzati nella pagina [!UICONTROL Data Sync] e possono essere letti tramite la visualizzazione del catalogo. |
| [Passaggio 2: sincronizzare i dati arricchiti](sync-back.md) | Applicazione di sincronizzazione che scrive nomi e descrizioni arricchiti nella piattaforma | Sviluppatore | L&#39;applicazione è distribuita e sottoscritta a [!DNL Adobe Commerce Optimizer] eventi catalogo. |
| [Passaggio 3: Connessione [!DNL Adobe Commerce Optimizer]](../optimizer.md) | Connessione tra [!DNL Adobe Brand Visibility] e il tenant | Amministratore [!DNL Adobe Brand Visibility] | [!DNL Adobe Brand Visibility] mostra la connessione come attiva. |

Dopo aver completato questi passaggi, [!DNL Adobe Brand Visibility] legge il catalogo da [!DNL Adobe Commerce Optimizer] e l&#39;arricchimento del catalogo approvato torna automaticamente all&#39;origine di verità del catalogo.
