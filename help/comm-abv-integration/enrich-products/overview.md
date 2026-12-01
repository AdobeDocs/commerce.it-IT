---
title: Panoramica sull’arricchimento
description: Scopri come trovare opportunità Commerce in [!DNL Adobe Brand Visibility], leggerne le metriche e gli stati dei suggerimenti e confrontare l'arricchimento del catalogo dei prodotti e della pagina dei dettagli dei prodotti.
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# Panoramica sull’arricchimento

Dopo aver [connesso un catalogo di e-commerce](../connect-to-abv/overview.md), [!DNL Adobe Brand Visibility] offre due opportunità Commerce:

| opportunità | Funzionamento | Dove vanno le modifiche approvate |
| --- | --- | --- |
| [Arricchimento del catalogo prodotti](enrich-product-catalog.md) | Suggerisce nomi di prodotto e descrizioni più chiari in cui la copia è sottile, vaga o incoerente. | Il tuo catalogo. La destinazione dipende dall&#39;[origine catalogo](../overview.md#supported-sources). |
| [Arricchimento della pagina dei dettagli del prodotto](enrich-product-detail-pages.md) | Identifica i dettagli del prodotto a cui gli agenti di intelligenza artificiale non possono accedere nella vetrina. | Distribuito agli agenti di IA all&#39;edge della rete CDN tramite [Ottimizza in Edge](https://experienceleague.adobe.com/it/docs/brand-visibility/using/resources/optimize-at-edge/overview). Il negozio rivolto verso il cliente è invariato. |

## Opportunità aperte con Commerce {#open-opportunities}

1. Nella barra a sinistra di [!DNL Adobe Brand Visibility], fai clic su **[!UICONTROL Opportunities]**.
1. Fare clic su **[!UICONTROL Commerce Opportunity]**.
1. Selezionare **[!UICONTROL Product Catalog Enrichment]** o **[!UICONTROL Product Detail Page Enrichment]**.

![Filtro opportunità Commerce e tipi di ottimizzazione](../assets/abv-opportunities.png)

## Metriche dell’opportunità {#metrics}

| opportunità | Cosa è elencato |
| --- | --- |
| Arricchimento del catalogo dei prodotti | URL valutati per la qualità dell’arricchimento |
| Arricchimento pagina dettagli prodotto | Pagine di prodotti con lacune nella visibilità dei dati del catalogo |

Entrambe le visualizzazioni includono **Traffico agente**, che segnala le visite e le interazioni avviate dagli agenti di intelligenza artificiale.

## Stati di suggerimento {#suggestion-states}

Entrambe le opportunità organizzano i suggerimenti in queste visualizzazioni:

| Visualizza | Contiene |
| --- | --- |
| [!UICONTROL Current Suggestions] | Elementi nuovi o attivi da rivedere. |
| [!UICONTROL Fixed Suggestions] | Elementi distribuiti o risolti. L&#39;arricchimento del catalogo prodotti mostra lo stato **[!UICONTROL Applied]**. L&#39;arricchimento della pagina dei dettagli del prodotto mostra lo stato **[!UICONTROL Optimized]** e un&#39;azione **[!UICONTROL View Live]**. |
| [!UICONTROL Ignored Suggestions] | Elementi che non si è scelto di risolvere. |

Un suggerimento di catalogo distribuito è contrassegnato **[!UICONTROL Stale]** quando il valore del catalogo live non corrisponde più al suggerimento, ad esempio dopo un&#39;importazione o una modifica manuale in Amministrazione. Consulta [Override del catalogo e acquisizione](enrich-product-catalog.md#overrides-ingestion).

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

Per i passaggi di revisione, distribuzione e rollback nell&#39;interfaccia [!DNL Adobe Brand Visibility], consulta la [[!DNL Adobe Brand Visibility] documentazione sulle opportunità](https://experienceleague.adobe.com/it/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog).
