---
title: Funzionalità Commerce agenti
description: Esplora le funzionalità di e-commerce di [!DNL Adobe Commerce] per l'individuazione dei prodotti AI, lo shopping conversazionale, l'arricchimento dei dati dei prodotti e la visibilità dei brand.
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# Funzionalità di e-commerce agente

Agentic Commerce utilizza agenti di intelligenza artificiale per aiutare gli acquirenti a scoprire e valutare i prodotti e passare a un acquisto. Gli acquirenti possono delegare parti di un’attività e assumere il controllo quando devono prendere una decisione. Le funzionalità di [!DNL Adobe Commerce] supportano diverse parti del percorso tramite connessioni di agenti, acquisti conversazionali, arricchimento dei dati dei prodotti e visibilità dei brand. Le azioni disponibili dipendono dal prodotto e dalla distribuzione.

## Connetti agenti di IA

Il server MCP Shopper [!DNL Adobe Commerce], basato sul protocollo MCP (Model Context Protocol), espone le funzioni di catalogo e vetrina [!DNL Adobe Commerce] come strumenti per client di IA compatibili. Gli agenti possono utilizzare questi strumenti per cercare prodotti, recuperare i dettagli dei prodotti e gestire i carrelli, se supportati. In questo modo i client possono utilizzare [!DNL Adobe Commerce] senza chiamare direttamente le API REST o GraphQL. Gli strumenti disponibili dipendono dalla distribuzione e dalla configurazione del tenant.

Ulteriori informazioni su [Server MCP acquirente](../../shopper-mcp/overview.md).

## Supporta gli acquisti conversazionali

[!DNL Brand Concierge] può utilizzare gli strumenti del server MCP di Shopper per l&#39;individuazione e il confronto dei prodotti. L&#39;inserimento del catalogo rende disponibili le informazioni sul prodotto a [!DNL Brand Concierge], mentre il server MCP di Shopper fornisce gli strumenti per cercare nel catalogo e recuperare i dettagli del prodotto. Nell&#39;attuale integrazione di [!DNL Adobe Commerce], gli acquirenti continuano a visitare la vetrina per aggiungere prodotti al carrello e completare il pagamento.

Ulteriori informazioni sull&#39;integrazione di [[!DNL Brand Concierge] con Commerce](../../comm-bc-integration/overview.md).

## Migliorare la visibilità dei brand

[!DNL AI Product Discovery] è una funzionalità nativa di [!DNL Adobe Commerce] che arricchisce le informazioni sul prodotto per l&#39;individuazione di IA. L’arricchimento della pagina dei dettagli del prodotto (PDP) prepara i dati sui prodotti strutturati, ad esempio attributi, varianti, opzioni, relazioni tra categorie, prezzi e disponibilità, per i crawler di IA. Utilizza [!DNL Optimize at Edge] senza modificare la vetrina. L’arricchimento del catalogo migliora i nomi e le descrizioni dei prodotti per allinearli alle intenzioni dell’acquirente. Gli esercenti possono rivedere e approvare i suggerimenti prima di applicarli al catalogo [!DNL Adobe Commerce] e le regole di governance del brand possono guidare la copia suggerita. Ulteriori informazioni su [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/it/docs/commerce-admin/ai-product-discovery/guide-overview).

[!DNL Adobe Brand Visibility] è un&#39;integrazione con [!DNL Adobe Commerce] che consente ai commercianti di esaminare le opportunità di visibilità del marchio e dei prodotti nelle esperienze di individuazione basate sull&#39;intelligenza artificiale. L’integrazione varia in base all’architettura del catalogo. I commercianti possono connettere direttamente un catalogo [!DNL Adobe Commerce] o utilizzare [!DNL Adobe Commerce Optimizer] come intermediario per i cataloghi di terze parti. Ulteriori informazioni sull&#39;integrazione di [[!DNL Adobe Brand Visibility] con Commerce](../../comm-abv-integration/overview.md).

## Funzionamento delle funzionalità

Queste funzionalità supportano diverse fasi del percorso del cliente. L&#39;individuazione di prodotti AI e [!DNL Adobe Brand Visibility] aiutano i commercianti a preparare le informazioni sui prodotti e a migliorare la visibilità dei prodotti nelle esperienze di individuazione di IA. Il server MCP Shopper espone le funzioni [!DNL Adobe Commerce] supportate agli agenti e [!DNL Brand Concierge] utilizza i dati di prodotto e gli strumenti del server MCP Shopper per supportare l&#39;individuazione dei prodotti conversazionali. Insieme, supportano l&#39;individuazione e il coinvolgimento per aiutare i clienti a trovare e, in ultima analisi, acquistare prodotti sul punto vendita.

Per maggiori informazioni sull&#39;architettura, consulta [Progettare una piattaforma di e-commerce per acquirenti e agenti di IA](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md).
