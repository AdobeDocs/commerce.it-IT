---
title: Panoramica del server MCP per gli acquirenti
description: Scopri in che modo Shopper MCP Server consente agli assistenti AI di effettuare ricerche nel catalogo [!DNL Adobe Commerce], gestire i carrelli, estrarre gli acquirenti e quali strumenti supporta ogni distribuzione.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# Panoramica del server MCP dell’acquirente

[!DNL Adobe Commerce] Shopper MCP Server consente agli assistenti AI compatibili di utilizzare gli strumenti MCP (Model Context Protocol) per l&#39;individuazione del catalogo, la gestione del carrello e l&#39;estrazione. Espone le funzionalità Commerce esistenti a qualsiasi agente o client compatibile, incluso [[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md), pertanto il client non deve chiamare direttamente le API REST o GraphQL sottostanti.

Il server MCP acquirente supporta [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o on-premise, [!DNL Adobe Commerce as a Cloud Service] e [!DNL Adobe Commerce Optimizer].

## Come funziona {#how-it-works}

Un client MCP invia le richieste JSON-RPC 2.0 tramite HTTP all’endpoint del server MCP Shopper configurato per l’ambiente di destinazione. Le intestazioni di richiesta identificano il tenant e l&#39;ambiente e specificano l&#39;ambito dati: visualizzazione sito Web, visualizzazione archivio e visualizzazione archivio per [!DNL Adobe Commerce] nel cloud o locale oppure visualizzazione catalogo per [!DNL Adobe Commerce as a Cloud Service with CCDM] e [!DNL Adobe Commerce Optimizer]. Il server MCP acquirente utilizza questo contesto per elaborare la richiesta, quindi:

- Risponde alle richieste di individuazione prodotti dei servizi Commerce, ad esempio servizi di catalogo, ricerca e consigli.
- Indirizza il carrello e le richieste di pagamento al backend Commerce.
- Inoltra le richieste per [strumenti personalizzati](custom-tools/create-server.md) al server [!DNL Adobe App Builder] registrato.

## Casi d’uso {#use-cases}

Gli agenti compatibili possono utilizzare gli strumenti disponibili per supportare questi scenari di vetrina:

- **Trova prodotti.** Interpreta la richiesta di un acquirente, cerca nel catalogo e perfeziona i risultati con filtri o contesto di categoria.
- **Valuta prodotti.** Recupera i dettagli del prodotto e le varianti configurabili, riepiloga le differenze tra i prodotti e, se i consigli sono configurati, suggerisce i prodotti correlati.
- **Gestire un carrello.** Aggiungere prodotti a un carrello guest, visualizzare il contenuto e i totali, modificare le quantità e rimuovere gli articoli.
- **Estrai come ospite** ([accesso anticipato](early-access.md)). Raccogli i dettagli di pagamento dell&#39;ospite, offri le opzioni di spedizione e di pagamento, e invia l&#39;ordine dopo la conferma dell&#39;acquirente. Consulta [Ordine di chiamata per estrazione guest](tools-reference.md#guest-checkout). Per accettare [!DNL Google Pay], vedere [Configurazione [!DNL Google Pay]](payments-integration.md).
- **Estrai come acquirente connesso** ([accesso anticipato](early-access.md)). Dopo che il cliente ha effettuato l&#39;accesso dall&#39;agente, utilizzare il carrello, gli indirizzi e l&#39;account per effettuare il check-out e cercare gli ordini. Vedere [Configurare l&#39;autenticazione acquirente](authentication.md).

Per gli strumenti e le dipendenze dietro ogni scenario, vedi [Riferimento strumenti](tools-reference.md).

Il video seguente mostra un assistente per la spesa demo che utilizza il server MCP Shopper per unire in una conversazione l’individuazione dei prodotti, la gestione del carrello e il pagamento.

>[!VIDEO](https://video.tv.adobe.com/v/3492320?captions=ita)

## Disponibilità per implementazione {#availability}

| Gruppo di strumenti | [!DNL Adobe Commerce] su infrastruttura cloud o locale | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [Individuazione prodotto](tools-reference.md#product-discovery) | Generalmente disponibile | Generalmente disponibile | Generalmente disponibile |
| [Gestione carrello](tools-reference.md#cart-management) | Generalmente disponibile | Generalmente disponibile | Non disponibile ([!DNL Adobe Commerce Optimizer] non ha backend di transazione Commerce). Utilizza [strumenti personalizzati](custom-tools/create-server.md) (pianificati) basati sulle API del tuo sistema commerce di terze parti. |
| [Estrazione](tools-reference.md#checkout) | [Accesso anticipato](early-access.md) | [Accesso anticipato](early-access.md) | Non disponibile ([!DNL Adobe Commerce Optimizer] non ha backend di transazione Commerce). Utilizza [strumenti personalizzati](custom-tools/create-server.md) (pianificati) basati sulle API del tuo sistema commerce di terze parti. |
| [Strumenti personalizzati](custom-tools/create-server.md) | [Accesso anticipato](early-access.md) | [Accesso anticipato](early-access.md) | Pianificato |

La disponibilità dello strumento dipende anche dall’abilitazione della funzione e dalla configurazione del tenant. La risposta in tempo reale di `tools/list` per la connessione è autorevole. Per informazioni sulle funzionalità di accesso anticipato e su come richiedere un invito, vedi [Accesso anticipato](early-access.md).

## Disponibilità regionale {#regions}

| Distribuzione | Aree geografiche supportate | Altre aree geografiche |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Nord America (NA), Unione europea (UE), Australia (AU), Regno Unito (UK), Singapore (SG), India (IN) e Giappone (JP) | Disponibile a breve |
| [!DNL Adobe Commerce Optimizer] | Nord America (NA), Unione europea (UE), Australia (AU), Regno Unito (UK), Singapore (SG), India (IN) e Giappone (JP) | Disponibile a breve |
| [!DNL Adobe Commerce] su infrastruttura cloud o locale | Nord America (NA) | Tutte le regioni indirizzate verso il Nord America |

Gli strumenti di pagamento e di pagamento sono disponibili per l&#39;accesso anticipato solo in Nord America (NA), Unione europea (UE), Regno Unito (UK), Singapore (SG) e Australia (AU). Non sono ancora disponibili in India (IN) e Giappone (JP), anche per l’accesso anticipato. Consulta [Accesso anticipato](early-access.md#regions).

## Introduzione {#get-started}

Segui il percorso per la distribuzione. Per informazioni dettagliate su ciascun passaggio, vedere [Prerequisiti](prerequisites.md).

| Distribuzione | Percorso |
| --- | --- |
| [!DNL Adobe Commerce] su infrastruttura cloud o locale | &#x200B;1. Completa i [prerequisiti](prerequisites.md).<br>2. Facoltativo, per l&#39;estrazione autenticata: [installare il modulo di abilitazione all&#39;autenticazione MCP Shopper](authentication/install-module.md), quindi [configurare l&#39;autenticazione shopper](authentication.md).<br>3. [Connessione al server MCP acquirente](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. Completa i [prerequisiti](prerequisites.md).<br>2. Facoltativo, per estrazione autenticata: [configurare l&#39;autenticazione acquirente](authentication.md).<br>3. [Connessione al server MCP acquirente](connect.md). |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. Completa i [prerequisiti](prerequisites.md).<br>2. [Connessione al server MCP acquirente](connect.md).<br>3. Facoltativo, per l&#39;estrazione: genera [strumenti personalizzati](custom-tools/create-server.md) che chiamano le API di estrazione del sistema commerce di terze parti, quindi [configura l&#39;autenticazione acquirente per gli strumenti personalizzati](authentication/aco-merchant.md) e [configura l&#39;agente di IA](authentication/aco-agent.md). Gli strumenti personalizzati per [!DNL Adobe Commerce Optimizer] sono pianificati. |

In [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o on-premise e in [!DNL Adobe Commerce as a Cloud Service], puoi anche [creare strumenti personalizzati](custom-tools/create-server.md) per funzionalità specifiche dell&#39;azienda.

## Documentazione correlata {#related}

- [Integra [!DNL Adobe Brand Concierge]  con Commerce](/help/comm-bc-integration/overview.md)
- [Configurare i servizi Commerce](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [Storefront](/help/information-center/storefronts/overview.md)
