---
title: Arricchimento della pagina dettagli prodotto
description: Scopri in che modo [!DNL Adobe Brand Visibility] utilizza il catalogo connesso per trovare i dettagli dei prodotti nascosti dagli agenti di intelligenza artificiale e distribuisce pagine di prodotti arricchite all'edge della rete CDN.
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# Arricchimento pagina dettagli prodotto

L’opportunità di arricchimento della pagina dei dettagli del prodotto (PDP) trova pagine di prodotto in cui gli agenti di intelligenza artificiale non possono accedere a tutti i dettagli del prodotto disponibili nel catalogo connesso. Confronta il contenuto della vetrina che gli agenti di intelligenza artificiale possono leggere con i dati del catalogo e rileva attributi mancanti, varianti e caratteristiche del prodotto.

Quando distribuisci un&#39;ottimizzazione PDP, questa viene distribuita tramite [Ottimizza in Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview) nel server Edge CDN e viene distribuita solo agli agenti di intelligenza artificiale. Gli acquirenti vedono le pagine invariate e il catalogo, il codice della vetrina e il backend di e-commerce non vengono modificati.

L&#39;arricchimento PDP funziona allo stesso modo per ogni [origine catalogo](../overview.md#supported-sources).

Per rivedere e distribuire i suggerimenti, consulta [Arricchire le pagine dei dettagli del prodotto](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages) nella documentazione di [!DNL Adobe Brand Visibility].

## Verificare un’ottimizzazione implementata {#verify}

1. In [!DNL Adobe Brand Visibility], apri l&#39;opportunità e passa a **[!UICONTROL Fixed Suggestions]**.
1. Trovare la pagina con lo stato **[!UICONTROL Optimized]** e fare clic su **[!UICONTROL View Live]**.
1. Visita la pagina dedicata al cliente per verificare che non sia stata modificata.

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## Ripristino dello stato precedente di un’ottimizzazione {#rollback}

Ripristinare l&#39;ottimizzazione in [!DNL Adobe Brand Visibility]. Il server Edge smette di fornire la versione arricchita e gli agenti AI ricevono la pagina originale.
