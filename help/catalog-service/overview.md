---
title: '[!DNL Catalog Service]'
description: 'Accelera la tua vetrina Adobe Commerce con [!DNL Catalog Service]: un''API GraphQL ad alte prestazioni che riduce i tempi di caricamento delle pagine per le pagine dei prodotti, le pagine delle categorie e i risultati delle ricerche.'
role: Admin, Developer
recommendations: noCatalog
exl-id: 525e3ff0-efa6-48c7-9111-d0b00f42957a
TQID: https://experienceleague.adobe.com/CEbJ8-hkc0AGQ4RnRNMDXA6mMijvhPGAfsxyC4eT39Y
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: e8818fe6-9c8b-4bc0-9ef8-377a10b7bc75
    internal-label: Architecture
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '1493'
ht-degree: 0%
---
# [!DNL Catalog Service] per Adobe Commerce

[!DNL Catalog Service] per l&#39;estensione Adobe Commerce migliora i tempi di caricamento della vetrina fornendo dati di catalogo ottimizzati e di sola lettura tramite un&#39;API GraphQL dedicata. Questo servizio è progettato specificamente per migliorare le esperienze di pagina relative al prodotto, velocizzando il caricamento delle pagine e migliorando i tassi di conversione.

I dati rich view-model forniti da [!DNL Catalog Service] includono dettagli di prodotto, attributi, inventario e prezzi, consentendo il rendering rapido delle esperienze di vetrina relative al prodotto, ad esempio:

* Pagine dettagli prodotto
* Pagine di elenco prodotti e categorie
* Pagine dei risultati di ricerca
* Caroselli di prodotti
* Pagine di confronto dei prodotti
* Qualsiasi altra pagina che riproduce i dati di prodotto, come le pagine del carrello, dell’ordine e dell’elenco dei desideri

## Vantaggi e caratteristiche principali

* **Caricamenti di pagina più veloci**: query ottimizzate per un recupero dei dati del catalogo fino a 10 volte più veloce rispetto al sistema GraphQL di base
* **Tassi di conversione migliorati**: i tempi di caricamento più rapidi consentono una migliore esperienza utente
* **Tipi di prodotto semplificati**: lo schema unificato basato su tipi di prodotto semplici e complessi riduce la complessità per gli sviluppatori
* **Migliore precisione del prezzo**: supporto per valori a 16 cifre con 4 cifre decimali
* **Architettura separata**: un sistema GraphQL separato per i dati del catalogo garantisce prestazioni elevate senza influire sulle operazioni principali di Commerce
* **Sincronizzazione dei dati in tempo reale**: Catalog Service viene mantenuto sincronizzato con l&#39;applicazione Adobe Commerce tramite l&#39;estensione SaaS Data Export, garantendo che le query restituiscano i dati del catalogo più aggiornati
* **Eventi catalogo**: pubblica le notifiche di modifica del catalogo tramite [!DNL Adobe I/O Events] in modo che le integrazioni possano reagire agli aggiornamenti di prodotto, categoria e prezzo senza eseguire il polling di GraphQL
* **Dashboard di gestione dati**: monitora e gestisci le operazioni di sincronizzazione dei dati dall&#39;interfaccia di amministrazione di Adobe Commerce
* **Integrazione Mesh API**: è possibile eseguire l&#39;integrazione con [Mesh API per Adobe Developer App Builder](https://developer.adobe.com/graphql-mesh-gateway/) per combinare i sistemi Adobe Commerce GraphQL con altre API interne e di terze parti per estendere lo schema GraphQL di Catalog Service e aggiungere dati o funzionalità personalizzate

## Panoramica dell’architettura

>[!NOTE]
>
>Se implementi il catalogo utilizzando il catalogo componibile con Adobe Commerce Optimizer o Adobe Commerce Optimizer Connector, consulta la [Guida di Adobe Commerce Optimizer](../optimizer/overview.md#architecture) e la [Guida per gli sviluppatori di Merchandising Services](https://developer.adobe.com/commerce/services/optimizer/merchandising-services/).

[!DNL Catalog Service] utilizza [GraphQL](https://graphql.org/) per richiedere e ricevere i dati del catalogo, inclusi prodotti, attributi di prodotto, inventario e prezzi. GraphQL è un linguaggio di query che un client front-end utilizza per comunicare con l’API (Application Programming Interface) definita su un back-end come Adobe Commerce. GraphQL è un metodo di comunicazione diffuso perché è leggero e consente a un integratore di sistemi di specificare il contenuto e l’ordine di ciascuna risposta.

Adobe Commerce fornisce due sistemi GraphQL con scopi diversi:

### Sistema core GraphQL

* **Scopo**: API completa per tutte le operazioni di Commerce
* **Funzionalità**: query (lettura) e mutazioni (scrittura) per prodotti, clienti, carrello, pagamento e altro ancora
* **Limitazione**: le query di prodotto non sono ottimizzate per la velocità
* **Caso d&#39;uso**: operazioni generali di Commerce e operazioni di scrittura

### Sistema GraphQL di Catalog Service

* **Scopo**: solo query del catalogo prodotti ad alte prestazioni
* **Funzionalità**: query di sola lettura per prodotti, attributi, inventario e prezzi
* **Vantaggio**: notevolmente più veloce del sistema di base per i dati di prodotto
* **Caso d&#39;uso**: esperienze di prodotto in vetrina in cui la velocità è un fattore critico

I dati disponibili per Catalog Service vengono forniti dall’estensione SaaS Data Export. Questa estensione sincronizza i dati tra l’applicazione Commerce e i servizi Commerce connessi per garantire che le query sugli endpoint API di GraphQL Services restituiscano i dati del catalogo più recenti. Per informazioni sulla gestione e la risoluzione dei problemi relativi alle operazioni di esportazione dei dati SaaS, vedere la [Guida all&#39;esportazione dei dati SaaS](../data-export/overview.md).

Quando i dati del catalogo in [!DNL Catalog Service] cambiano, gli eventi del catalogo inviano una notifica ai consumatori abbonati tramite [!DNL Adobe I/O Events]. Utilizza questi eventi per annullare la validità delle cache, aggiornare gli indici di ricerca o sincronizzare i sistemi esterni senza eseguire il polling dell’API di GraphQL. Per i tipi di evento, le garanzie di consegna e la configurazione, consulta la [Guida agli eventi catalogo e all&#39;integrazione di Adobe I/O](catalog-events-guide.md).

I clienti [!DNL Catalog Service] possono utilizzare l&#39;[Indicizzatore prezzi SaaS](../price-index/price-indexing.md), che fornisce aggiornamenti dei prezzi e tempi di sincronizzazione più rapidi.

## Dettagli dell’architettura

Il diagramma seguente illustra le differenze a livello di architettura tra il sistema GraphQL di base e il sistema GraphQL di Catalog Service, illustrando come questi sistemi collaborino per ottimizzare le prestazioni della vetrina:

![Diagramma dell&#39;architettura del catalogo](assets/catalog-service-architecture.png)

### Funzionamento dei sistemi

**Sistema GraphQL di base (approccio tradizionale):**
L’app web progressiva (PWA) invia le richieste direttamente all’applicazione Commerce, che elabora ogni richiesta tramite più sottosistemi prima di restituire una risposta. Questo percorso di andata e ritorno in più passaggi può causare tempi di caricamento delle pagine lenti, che potrebbero comportare tassi di conversione più bassi.

**Servizio catalogo (approccio ottimizzato):**
Catalog Service funge da gateway dei servizi di Storefront che accede a un database dedicato e ottimizzato contenente dettagli dei prodotti, attributi, varianti, prezzi e categorie. Il servizio mantiene la sincronizzazione con Adobe Commerce tramite l’indicizzazione automatizzata, aggirando il tradizionale ciclo di richiesta-risposta per ridurre notevolmente la latenza.

I sistemi GraphQL di base e di servizio non comunicano direttamente tra loro. Puoi accedere a ogni sistema da un URL diverso e le chiamate richiedono informazioni di intestazione diverse. I due sistemi GraphQL sono progettati per essere utilizzati insieme. Il sistema GraphQL [!DNL Catalog Service] potenzia il sistema di base per rendere più veloci le esperienze di presentazione dei prodotti.

Facoltativamente, puoi implementare [Mesh API per Adobe Developer App Builder](https://developer.adobe.com/graphql-mesh-gateway/) per integrare i due sistemi Adobe Commerce GraphQL con API private e di terze parti e altre interfacce software tramite Adobe Developer. La mesh può essere configurata in modo da garantire che le chiamate instradate a ciascun endpoint contengano le informazioni di autorizzazione corrette nelle intestazioni.

## Dettagli architetturali

Le sezioni seguenti descrivono alcune delle differenze tra i due sistemi GraphQL.

### Gestione schema

Poiché Catalog Service funziona come un servizio, gli integratori non devono preoccuparsi della versione sottostante di Commerce. La sintassi delle query è la stessa per tutte le versioni. Inoltre, lo schema è coerente per tutti i commercianti. Questa coerenza semplifica la definizione delle best practice e aumenta in modo significativo il riutilizzo dei widget della vetrina.

### Semplificazione dei tipi di prodotto

Lo schema riduce la diversità dei tipi di prodotto a due casi d’uso:

* **Prodotti semplici**: Catalog Service mappa i tipi di prodotti Adobe Commerce semplici, virtuali, scaricabili e gift card su `simpleProductViews`. Questo tipo dispone di:
  * Un unico prezzo fisso e quantità
  * Un prezzo regolare (prima degli sconti) e il prezzo finale (dopo gli sconti)
  * Supporto per attributi di prodotto come colore, dimensione e altre caratteristiche

* **Prodotti complessi**: Catalog Service mappa i tipi di prodotto configurabili, raggruppati e raggruppati di Adobe Commerce su `complexProductViews`. I prodotti complessi sono raccolte di più prodotti semplici che possono essere configurati o raggruppati insieme.
  * Ogni componente prodotto semplice può avere il proprio prezzo.
  * Gli acquirenti possono specificare le quantità dei singoli componenti.
  * Le opzioni di prodotto (come dimensioni, colore, materiale) sono unificate e funzionano allo stesso modo indipendentemente dal tipo di prodotto. Ogni selezione di opzioni punta a un prodotto semplice specifico con i propri attributi e prezzo. Il prodotto finale rimane indefinito fino a quando l&#39;acquirente non seleziona tutte le opzioni richieste.

<!--
>[!NOTE]
>
>Custom product types introduced by third-party extensions are not covered by this mapping. For [!DNL Commerce Shopper MCP Server] deployments (Early Access), a catalog enablement module can represent these custom types as simple products in the catalog data sent to the [!DNL Catalog Service]. See [Support for custom product types in SaaS catalog data export](../data-export/custom-product-types.md).
-->

#### Attributi di visualizzazione del prodotto

Sia i prodotti semplici che quelli complessi dispongono di attributi definiti dal cliente che possono essere visualizzati nella vetrina. Questi attributi vengono restituiti come [ProductViewAttributes](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/products/#productviewattribute-type). In Adobe Commerce, gli attributi disponibili vengono definiti al momento della creazione del prodotto. Puoi aggiungere attributi aggiuntivi dal backend di Adobe Commerce o a livello di programmazione. Vedi [Estendere e personalizzare i dati del feed di esportazione dei dati SaaS](../data-export/extensibility-and-customizations.md).

>[!TIP]
>
>Anziché aggiungere tipi di dati al backend di Commerce, è possibile utilizzare [Mesh API con Catalog Service](mesh.md) per estendere lo schema GraphQL di Catalog Service per aggiungere dati o configurare dati di catalogo esistenti per abilitare nuove funzionalità.

### Prezzi

I prodotti semplici rappresentano l&#39;unità di vendita di base che ha un prezzo. [!DNL Catalog Service] calcola il prezzo regolare prima degli sconti e il prezzo finale dopo gli sconti. I calcoli dei prezzi possono includere imposte sui prodotti fisse. Escludono le promozioni personalizzate.

Un prodotto complesso non ha un prezzo stabilito. Catalog Service restituisce invece i prezzi dei semplici collegati. Ad esempio, un esercente può inizialmente assegnare gli stessi prezzi a tutte le varianti di un prodotto configurabile. Se determinate dimensioni o colori sono impopolari, il commerciante può ridurre i prezzi di tali varianti. Pertanto, il prezzo del prodotto complesso (configurabile) presenta inizialmente una fascia di prezzo, che riflette il prezzo sia delle varianti standard che di quelle impopolari. Dopo che l&#39;acquirente ha selezionato un valore per tutte le opzioni disponibili, la vetrina visualizza un solo prezzo.

Catalog Service assicura aggiornamenti e calcoli accurati dei prezzi grazie al supporto di prezzi con valori elevati (fino a 16 cifre) e alta precisione decimale (fino a 4 cifre decimali).

>[!NOTE]
>
> I clienti Commerce con [!DNL Catalog Service] possono sfruttare gli aggiornamenti più rapidi delle modifiche dei prezzi e i tempi di sincronizzazione sui loro siti Web con l&#39;[indicizzatore dei prezzi SaaS](../price-index/price-indexing.md).

## Implementazione

Il processo di attuazione prevede:

1. [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."} **[Installa e configura Catalog Service](installation.md)**. Installa e configura l&#39;estensione Catalog Service e configura la connessione SaaS utilizzando [!DNL Commerce Services Connector].
1. **Aggiorna codice vetrina**: integra le query GraphQL di Catalog Service nel tuo front-end.
1. **Instrada query**: tutte le query di Catalog Service passano attraverso il gateway GraphQL (URL fornito durante l&#39;onboarding)
1. **Monitoraggio e risoluzione dei problemi relativi alla sincronizzazione dei dati**: verificare prestazioni migliorate e monitorare i risultati
1. **(Facoltativo) [Configura eventi catalogo](catalog-events-guide.md)**—Configura sottoscrizioni [!DNL Adobe I/O Events] per ricevere notifiche di modifica del catalogo per l&#39;annullamento della validità della cache, l&#39;indicizzazione della ricerca o la sincronizzazione del sistema esterno.
