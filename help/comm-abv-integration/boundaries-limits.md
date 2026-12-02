---
title: Limiti e limiti
description: Scopri cosa automatizza l'integrazione di [!DNL Adobe Brand Visibility] per ogni origine di catalogo, dove il tuo team rimane responsabile e cosa limita la copertura.
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# Limiti e limiti

Utilizzare questa pagina per capire cosa automatizza l&#39;integrazione di [!DNL Adobe Brand Visibility] e dove il team rimane responsabile.

## Cosa fa e cosa non modifica Adobe {#responsibilities}

| Origine catalogo | Handle di Adobe | Gli handle del tuo team |
| --- | --- | --- |
| [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o locale oppure [!DNL Adobe Commerce as a Cloud Service] | Applica l’arricchimento del catalogo approvato ai campi prodotto. | Risoluzione dei conflitti con altri processi di acquisizione. Consulta [Override del catalogo e acquisizione](enrich-products/enrich-product-catalog.md#overrides-ingestion). |
| [!DNL Adobe Commerce Optimizer] | Memorizza l&#39;arricchimento del catalogo approvato come livello. Il catalogo di base è invariato. | Configurazione delle visualizzazioni del catalogo che includono il livello [!DNL Adobe Brand Visibility]. |
| Piattaforma commerce di terze parti | Memorizza l&#39;arricchimento del catalogo approvato in [!DNL Adobe Commerce Optimizer] ed emette eventi di aggiornamento. Adobe non scrive mai direttamente sulla tua piattaforma. | Acquisizione del catalogo in [!DNL Adobe Commerce Optimizer] e generazione dell&#39;integrazione di sincronizzazione che determina cosa viene scritto, quando e in quali campi. |

Per ogni origine, l’arricchimento PDP viene fornito solo agli agenti di IA all’estremità CDN e non modifica il catalogo, il codice della vetrina o il back-end di e-commerce.

## Scansiona e leggibilità dei bot {#crawling}

Gli approfondimenti di Catalog e PDP presuppongono che i bot rilevanti per LLM possano accedere agli URL a cui tieni, e che le pagine siano strutturate in modo tale che l’analisi automatizzata sia affidabile. Questi fattori possono ridurre la copertura:

- Regole robot che bloccano i crawler di intelligenza artificiale
- Muri di autenticazione o di accesso
- Blocco geografico
- Personalizzazione intensa

## Scala {#scale-limits}

I cataloghi di grandi dimensioni e i conteggi URL elevati possono evidenziare la scansiona, l’analisi e la distribuzione Edge.

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## Argomenti correlati {#related-topics}

- [Panoramica dell’integrazione](overview.md)
- [Prerequisiti](prerequisites.md)
- [Panoramica sull’arricchimento](enrich-products/overview.md)
