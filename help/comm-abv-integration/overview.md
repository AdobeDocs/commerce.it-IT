---
title: Integra cataloghi Commerce con [!DNL Adobe Brand Visibility]
description: Scopri come collegare un catalogo di e-commerce di Adobe Commerce, Adobe Commerce Optimizer o di terze parti a [!DNL Adobe Brand Visibility] aiuta gli assistenti AI a trovare, comprendere e consigliare i tuoi prodotti.
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# Integra i cataloghi commerce con [!DNL Adobe Brand Visibility]

[!DNL Adobe Brand Visibility] è una soluzione aziendale che consente ai brand di monitorare, analizzare e ottimizzare l&#39;aspetto dei contenuti nelle risposte fornite da LLM (Large Language Model) e assistenti AI. Poiché gli acquirenti utilizzano sempre più strumenti di intelligenza artificiale per ricercare e individuare i prodotti, [!DNL Adobe Brand Visibility] contribuisce a garantire che il tuo marchio e il tuo catalogo siano citati in modo accurato e visualizzati nel contesto.

La connessione di un catalogo di e-commerce consente a [!DNL Adobe Brand Visibility] di passare da informazioni approfondite sui contenuti a **consigli in base al catalogo**. È possibile:

- **Identificare** le lacune e le incoerenze nei dati del catalogo, ad esempio titoli, descrizioni e attributi strutturati, che influiscono sul modo in cui i moduli LLM interpretano i prodotti.
- **Rivedi** ha suggerito miglioramenti con il contesto di supporto, incluse giustificazioni e confronti prima e dopo.
- **Distribuisci** ottimizzazioni approvate nel catalogo e nella vetrina, quindi esegui il rollback quando necessario.

Il vostro catalogo rimane la fonte della verità. Ogni suggerimento viene rivisto e approvato prima della pubblicazione.

>[!NOTE]
>
>Questa guida descrive il lato Commerce dell’integrazione. Per informazioni generali su [!DNL Adobe Brand Visibility], consulta la [[!DNL Adobe Brand Visibility] documentazione](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home).

## Per chi è questa guida {#who-this-is-for}

- **Professionisti del marketing digitale e commercianti** che desiderano che i dati dei prodotti siano precisi e coerenti nelle risposte generate dall&#39;intelligenza artificiale e necessitano di un modo controllato per migliorare la copia del catalogo su larga scala.
- **Amministratori Commerce** proprietari dell&#39;integrità del catalogo, dei processi di amministrazione e delle integrazioni (API, CSV, PIM) che forniscono attributi di prodotto.
- **Sviluppatori** che creano le integrazioni di acquisizione e di sincronizzazione necessarie per una piattaforma commerce di terze parti.

## Tipi di arricchimento {#enrichment-types}

L’integrazione fornisce due tipi di ottimizzazione. Per ulteriori dettagli, vedere la [Panoramica sull&#39;arricchimento](enrich-products/overview.md).

| | Arricchimento del catalogo dei prodotti | Arricchimento della pagina dei dettagli del prodotto (PDP) |
| --- | --- | --- |
| Cosa cambia | Nomi e descrizioni dei prodotti | Una versione della pagina del prodotto con interfaccia IA e dati di prodotto strutturati |
| Chi lo vede | Tutti, su ogni canale che utilizza il catalogo | Solo agenti di IA. Gli acquirenti non vedono le modifiche apportate alle tue pagine. |
| Come viene consegnato | Scritto nel catalogo (vedere la tabella seguente) | [Ottimizza in Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview), al server Edge di Content Delivery Network (CDN) |

## Origini di catalogo supportate {#supported-sources}

Il modo in cui l&#39;arricchimento del **catalogo** viene approvato dipende da dove viene gestito il catalogo. L’arricchimento PDP funziona allo stesso modo per ogni sorgente.

| Origine catalogo | Dove va l’arricchimento del catalogo approvato | Guida alla connessione |
| --- | --- | --- |
| [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o locale oppure [!DNL Adobe Commerce as a Cloud Service] | Applicato ai campi prodotto nel catalogo [!DNL Adobe Commerce]. Gli utenti amministratori possono ignorare i valori arricchiti. | [Connetti un  [!DNL Adobe Commerce] catalogo](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] (incluso headless) | Memorizzato in [!DNL Adobe Commerce Optimizer] come livello di catalogo denominato [!DNL Adobe Brand Visibility]. Il catalogo di base è invariato. | [Connetti un  [!DNL Adobe Commerce Optimizer] catalogo](connect-to-abv/optimizer.md) |
| Piattaforma commerce di terze parti, ad esempio [!DNL Salesforce B2C Commerce] o [!DNL SAP Commerce] | Archiviato in [!DNL Adobe Commerce Optimizer] come livello. L’integrazione di sync-back recupera i valori e li scrive sulla piattaforma. | [Funzionamento dell&#39;integrazione di terze parti](connect-to-abv/third-party/overview.md) |

## Flusso dei dati {#data-flow}

![Panoramica dell&#39;integrazione](./assets/abv-integration-overview.png)

| Direzione | Cosa si muove |
| --- | --- |
| **Catalogo esterno a[!DNL Adobe Brand Visibility]** | Il catalogo connesso fornisce dati di prodotti e URL utilizzati da [!DNL Adobe Brand Visibility] per generare opportunità e suggerimenti. |
| **[!DNL Adobe Brand Visibility]a catalogo e vetrina** | L&#39;arricchimento del catalogo approvato è scritto come descritto in [Origini catalogo supportate](#supported-sources). L’arricchimento PDP approvato viene fornito agli agenti di intelligenza artificiale nella vetrina tramite Ottimizza in Edge. |

## Introduzione {#get-started}

1. Rivedi i [prerequisiti](prerequisites.md).
1. [Scegli un percorso di connessione](connect-to-abv/overview.md) e connetti il catalogo.
1. [Rivedi e distribuisci le opportunità di arricchimento](enrich-products/overview.md).

## Argomenti correlati {#related-topics}

- [Limiti e limiti](boundaries-limits.md)
- [Note sulla versione](release-notes.md)
