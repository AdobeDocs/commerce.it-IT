---
title: Panoramica dell'integrazione di [!DNL Adobe Brand Concierge]
description: Scopri come [!DNL Adobe Brand Concierge] utilizza Shopper MCP Server per inserire il catalogo [!DNL Adobe Commerce] nell'individuazione e nel confronto conversazionali dei prodotti.
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# Panoramica sull&#39;integrazione di [!DNL Adobe Brand Concierge]

[!DNL Adobe Brand Concierge] è un&#39;applicazione Adobe che consente di creare esperienze di conversazione all&#39;interno del marchio sul sito Web. Gli acquirenti fanno domande in linguaggio naturale e [!DNL Adobe Brand Concierge] risposte con i contenuti e i prodotti del tuo marchio. Per ulteriori informazioni, consulta la [[!DNL Adobe Brand Concierge] documentazione](https://experienceleague.adobe.com/it/docs/brand-concierge/content/home).

[!DNL Adobe Commerce] si integra con [!DNL Adobe Brand Concierge] in:

- Cataloghi di prodotti complessi e di grandi dimensioni disponibili per l&#39;individuazione e il coinvolgimento personalizzati.
- Fornisci in tempo reale dati accurati su prezzi e inventario, in modo che gli acquirenti possano prendere decisioni di acquisto con cognizione di causa.
- Conversione senza attriti dell&#39;unità con estrazione nel contesto ([in arrivo](#upcoming)).
- Crea fidelizzazione al brand a lungo termine con supporto post-acquisto e raccomandazioni future ([in arrivo](#upcoming)).

Con questa integrazione, gli acquirenti possono trovare i prodotti nel catalogo e confrontarli nella conversazione, utilizzando i dati dei prodotti live.

>[!IMPORTANT]
>
>L&#39;interfaccia utente del compositore [!DNL Adobe Brand Concierge] può configurare la connessione solo per [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o on-premise. Se si utilizza [!DNL Adobe Commerce as a Cloud Service] o [!DNL Adobe Commerce Optimizer], non configurare la connessione. Contatta il tuo account manager [!DNL Adobe Commerce] e il team di implementazione di Adobe configura la connessione.

## Come funziona l’integrazione {#how-it-works}

[!DNL Adobe Brand Concierge] si connette a [!DNL Adobe Commerce] tramite [Shopper MCP Server](/help/shopper-mcp/overview.md). Brand Concierge utilizza gli strumenti MCP (Model Context Protocol) del server per recuperare i dati del catalogo. Non chiama direttamente le API REST o GraphQL sottostanti.

[!DNL Adobe Brand Concierge] organizza le operazioni che il proprio agente può eseguire in *abilità*. Ogni abilità di Commerce utilizza uno o più strumenti server MCP Shopper.

![[!DNL Adobe Commerce] si connette a [!DNL Adobe Brand Concierge] tramite Shopper MCP Server](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## Competenze disponibili {#skills}

| Abilità | Che cosa fa per gli acquirenti | Strumenti server MCP per l&#39;acquirente |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | Trova i prodotti per parola chiave o attributo, cerca le varianti e restituisce i dettagli completi di un prodotto. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | Confronta due o più prodotti uno accanto all’altro. | `product_data` |

L&#39;individuazione del catalogo utilizza strumenti di ricerca, pertanto [!DNL Live Search] deve essere configurato. Consulta [Prerequisiti del server MCP Shopper](/help/shopper-mcp/prerequisites.md#live-search).

L’abilità di individuazione del catalogo utilizza gli strumenti di ricerca per trovare i prodotti nel catalogo Commerce. Questi strumenti si basano su [!DNL Live Search], che deve essere configurato prima di utilizzare l&#39;abilità. Consulta [Prerequisiti del server MCP Shopper](/help/shopper-mcp/prerequisites.md#live-search).

## Funzionalità future {#upcoming}

Adobe prevede di aggiungere queste funzionalità all&#39;integrazione Commerce per [!DNL Adobe Brand Concierge]:

- Carrello durante la conversazione e pagamento
- Supporto post-acquisto
- Consigli di prodotto

Per il momento, gli acquirenti completano gli acquisti sul tuo negozio. Quando sono pronti per l&#39;acquisto, [!DNL Adobe Brand Concierge] li collega alla pagina del prodotto, dove possono aggiungere l&#39;articolo al carrello ed estrarlo.

## Passaggio successivo {#next-step}

[Connetti [!DNL Adobe Brand Concierge] a Commerce](connect.md)
