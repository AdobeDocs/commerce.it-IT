---
title: Prerequisiti del server MCP per gli acquirenti
description: Esaminare i servizi Commerce, i dati del catalogo e i requisiti di accesso per la connessione della distribuzione di [!DNL Adobe Commerce] al server MCP Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# Prerequisiti

Shopper MCP Server risponde alle richieste con i servizi Commerce, ad esempio catalogo, ricerca e consigli. Quali servizi configuri e come, dipende dalla distribuzione. Per ogni implementazione, è necessario configurare e utilizzare i servizi necessari per i casi d’uso. L&#39;installazione o l&#39;inclusione di un servizio non è sufficiente.

Completa i passaggi seguenti in ordine.

## Passaggio 1: identificare il tipo di distribuzione {#deployment}

| Distribuzione | Servizi Commerce | Configurazione |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Incluso | Ignora [Passaggio 2](#catalog-data). [Configura i servizi](#services) necessari per i tuoi casi d&#39;uso. |
| [!DNL Adobe Commerce Optimizer] | Incluso | Ignora [Passaggio 2](#catalog-data). [Configura i servizi](#services) necessari per i tuoi casi d&#39;uso. |
| [!DNL Adobe Commerce] su infrastruttura cloud o locale | Installato separatamente | [Rendi disponibili i dati del catalogo](#catalog-data), quindi [configura i servizi](#services) necessari per i tuoi casi d&#39;uso. |

## Passaggio 2: rendere disponibili i dati del catalogo {#catalog-data}

Questo passaggio si applica solo a [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o on-premise. Scegliere un&#39;opzione:

| Opzione | Quando utilizzarlo |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | Hai già utilizzato [!DNL Catalog Service] o intendi utilizzarlo. |
| [Modulo di abilitazione catalogo MCP acquirente](install-enablement-module.md) | Si desidera esportare i dati del catalogo in [!DNL Adobe Commerce] servizi SaaS senza configurare [!DNL Catalog Service]. |

>[!IMPORTANT]
>
>Il modulo di abilitazione del catalogo MCP per acquirente condivide le informazioni del catalogo, inclusi prodotti, attributi, prezzi e categorie, con i servizi SaaS di Adobe. Prima di installarlo, verifica che l’organizzazione approvi questa condivisione di dati.

## Passaggio 3: configurare i servizi necessari {#services}

Chiedi all’amministratore di Commerce di configurare ogni servizio necessario per i tuoi casi d’uso:

| Servizio | Cosa consente | Utilizzato da |
| --- | --- | --- |
| Dati del catalogo: [[!DNL Catalog Service]](/help/catalog-service/overview.md) o il [modulo di abilitazione del catalogo MCP Acquirente](#catalog-data) ([!DNL Adobe Commerce] sull&#39;infrastruttura cloud o locale). Incluso in [!DNL Adobe Commerce as a Cloud Service] e [!DNL Adobe Commerce Optimizer]. | Dati su prodotti, categorie e varianti | Tutti gli strumenti di individuazione dei prodotti |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce]) o [Individuazione prodotto](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | Ricerca di prodotti, facet di ricerca e ricerca di categorie | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. Vedere [Passaggio 4](#live-search). |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce]) o [Consigli](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | Consigli di prodotto | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) ([!DNL Adobe Commerce] sull&#39;infrastruttura cloud o locale, [!DNL Adobe Commerce as a Cloud Service]) | Pagamenti del wallet, ad esempio [!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. Vedi [Configurazione [!DNL Google Pay]](payments-integration.md). |

## Passaggio 4: impostare la ricerca {#live-search}

Il comportamento degli strumenti di ricerca dipende dalla configurazione della ricerca:

| Configurazione della ricerca | Risultato |
| --- | --- |
| [!DNL Live Search] o l&#39;individuazione del prodotto è configurata | Shopper MCP Server utilizza la configurazione di ricerca, inclusi facet, classificazione e regole di merchandising. Gli agenti di intelligenza artificiale restituiscono gli stessi risultati che gli acquirenti vedono sul tuo negozio. |
| Nessun servizio di ricerca configurato | Shopper MCP Server torna a una ricerca di base. I risultati potrebbero essere diversi dalla vetrina. |
| Si utilizza un altro provider di ricerca, ad esempio [!DNL Algolia] | Non è necessario configurare [!DNL Live Search]. Porta le API del provider nel server MCP di Shopper con [strumenti personalizzati](custom-tools/create-server.md), che sono in [accesso anticipato](early-access.md). |

Per ottenere risultati coerenti, configura [!DNL Live Search] nell&#39;amministratore di Commerce anche se la vetrina non lo utilizza.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## Passaggio 5 (facoltativo): installare il modulo di abilitazione all’autenticazione MCP di Shopper {#authentication}

Installa questo modulo solo se gli agenti devono agire per gli acquirenti registrati, ad esempio per il pagamento autenticato, e solo su [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o on-premise. Il modulo non fornisce dati di catalogo. Vedi [Quando hai bisogno di questo modulo](authentication/install-module.md#when-needed).

- [!DNL Adobe Commerce as a Cloud Service] include le funzionalità del modulo. Vai a [Configura autenticazione acquirente](authentication.md).
- [!DNL Adobe Commerce Optimizer] non utilizza il modulo. Vedi [Configurare l&#39;autenticazione acquirente per Adobe Commerce Optimizer](authentication/aco-merchant.md).

## Ottieni accesso {#request-access}

L’individuazione dei prodotti e la gestione del carrello sono generalmente disponibili. Gli strumenti di pagamento e personalizzati sono disponibili per i clienti che partecipano al programma di accesso anticipato. Per partecipare, vedi [Accesso anticipato](early-access.md).

Adobe assegna un endpoint e i dettagli di connessione per il tenant e l’ambiente. Per ottenerli, contatta il tuo rappresentante [!DNL Adobe Commerce]. Esegui il test in un ambiente non di produzione prima di utilizzare la produzione.

## Passaggi successivi {#next-step}

| Distribuzione | Passaggio successivo |
| --- | --- |
| [!DNL Adobe Commerce] su infrastruttura cloud o locale | Se hai scelto il modulo nel passaggio 2, [installa il modulo di abilitazione del catalogo MCP acquisti](install-enablement-module.md). Per gli acquirenti registrati, [installa il modulo di abilitazione dell&#39;autenticazione MCP acquirente](authentication/install-module.md). Quindi [connettersi al server MCP Shopper](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | Per gli acquirenti registrati, [imposta l&#39;autenticazione acquirente](authentication.md). Quindi [connettersi al server MCP Shopper](connect.md). |
| [!DNL Adobe Commerce Optimizer] | [Connessione al server MCP acquirente](connect.md). |
