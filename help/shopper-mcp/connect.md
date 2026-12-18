---
title: Connessione al server MCP dell'acquirente
description: Collegare un client MCP a Shopper MCP Server identificando l'ambiente, impostando le intestazioni richieste, inizializzando una sessione e verificando gli strumenti.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# Connessione al server MCP dell&#39;acquirente

Connetti il client MCP all’endpoint del server MCP Shopper assegnato al tuo ambiente, invia le intestazioni richieste e verifica che siano restituiti gli strumenti e i dati del catalogo previsti.

## Prima di iniziare {#before-you-begin}

- Verifica che la distribuzione soddisfi i [prerequisiti](prerequisites.md).
- Per gli strumenti per carrello, ordine e account, [imposta l&#39;autenticazione acquirente](authentication.md). In data [!DNL Adobe Commerce Optimizer], [configurare l&#39;autenticazione acquirente per gli strumenti personalizzati](authentication/aco-merchant.md).
- Utilizza un client MCP che supporta HTTP POST e JSON-RPC 2.0.
- Iniziare in un ambiente non di produzione.

## Passaggio 1: identificare l’ambiente {#identify-environment}

Trova l’identificatore per l’istanza e l’ambiente Commerce che desideri connettere. Gli spazi di dati e i tenant sono isolati, pertanto non riutilizzare un identificatore tra ambienti diversi.

| Distribuzione | Identificatore | Dove trovarlo |
| --- | --- | --- |
| [!DNL Adobe Commerce] su infrastruttura cloud o locale | ID ambiente o ID spazio dati SaaS (un UUID) | In Commerce Admin, vai a **[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]**, quindi seleziona lo spazio dati di produzione o non di produzione. |
| [!DNL Adobe Commerce as a Cloud Service] | ID tenant o ID istanza (un valore breve non UUID) e ID cella | In [!DNL Commerce Cloud Manager] o nel segmento tenant dell&#39;endpoint GraphQL storefront o `config.json`. L&#39;ID cella è la tua regione. Ad esempio, in Nord America è `na1` e in Europa è `eu1`. |
| [!DNL Adobe Commerce Optimizer] | Identificatore tenant o istanza assegnato e identificatore di visualizzazione (`X-View-Id`) | Conferma entrambi i valori con il tuo rappresentante [!DNL Adobe Commerce]. |

## Passaggio 2: ottenere l’endpoint {#get-endpoint}

Utilizza l’endpoint assegnato al tenant e all’ambiente. Le serie seguenti sono solo a scopo di riferimento. L&#39;endpoint assegnato è autorevole.

| Distribuzione | Pattern endpoint |
| --- | --- |
| [!DNL Adobe Commerce] su infrastruttura cloud o locale (produzione) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o on-premise (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] (`<cell-id>` è la tua area geografica, ad esempio `na1`) | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] (produzione) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### Endpoint per area geografica e ambiente {#endpoints}

[!DNL Adobe Commerce as a Cloud Service] e [!DNL Adobe Commerce Optimizer] utilizzano i seguenti endpoint MCP Registry e MCP Auth Server per l&#39;autenticazione dell&#39;acquirente. Per l’endpoint del server MCP Acquirente, consulta la tabella in questo passaggio.

| Servizio | Produzione | Sandbox |
| --- | --- | --- |
| API GraphQL del registro MCP | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`, dove `<region>` è il codice di due lettere della tua area geografica. Consulta [Endpoint del Registro di sistema MCP per area geografica](#registry-endpoints). | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Callback server di autenticazione MCP | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

Gli ambienti sandbox sono disponibili solo in Nord America (NA), pertanto ogni regione utilizza gli endpoint sandbox in Nord America.

#### Endpoint del registro MCP per area geografica {#registry-endpoints}

Utilizza l’endpoint di produzione per l’area del tenant:

| Regione | API GraphQL del registro MCP di produzione |
| --- | --- |
| Nord America (NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Unione europea (UE) | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Regno Unito (UK) | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Singapore (SG) | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Australia (AU) | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| India (IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Giappone (JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## Passaggio 3: raccogliere i valori di intestazione {#headers}

Trovare i codici di visualizzazione del sito Web, dello store e dello store nell&#39;amministratore di Commerce in **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**. Copia ogni valore esattamente come configurato.

Se si utilizza Shopper MCP Server con [!DNL Adobe Brand Concierge], i codici di visualizzazione del sito Web, dello store e dello store vengono recuperati automaticamente.

| Intestazione | Descrizione | Applicabile a |
| --- | --- | --- |
| `X-Environment-Id` | Identificatore da [Passaggio 1](#identify-environment). | Obbligatorio per tutte le distribuzioni |
| `X-Website-Code` | Sito Web di destinazione. Un valore predefinito comune è `base`. | Obbligatorio per tutte le distribuzioni |
| `X-Store-Code` | Archivia il gruppo di destinazione. | Obbligatorio per tutte le distribuzioni |
| `X-Store-View-Code` | Visualizzazione archivio che determina le impostazioni locali restituite e i dati della visualizzazione archivio correlati. | Obbligatorio per tutte le distribuzioni |
| `X-View-Id` | Identificatore di visualizzazione utilizzato per il routing tenant. | Solo [!DNL Adobe Commerce Optimizer] |
| `X-Api-Key` | Chiave API Public Commerce Services Connector per l’ambiente di produzione o sandbox. | [!DNL Adobe Commerce] solo su infrastruttura cloud o locale |
| `X-Magento-Admin-Endpoint` | URL Commerce GraphQL, in genere l&#39;URL di base del negozio più `/graphql`. Indirizza il carrello e le richieste di pagamento al backend Commerce. | [!DNL Adobe Commerce] solo su infrastruttura cloud o locale |
| `X-Customer-Group` | ID gruppo di clienti. Valore predefinito `0` se omesso. | Facoltativo |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | Credenziali agente, sessione acquirente e ricerca nel Registro di sistema. `X-Mcp-Registry: true` è necessario per caricare gli strumenti personalizzati del commerciante. Vedi [Configurare un agente di IA per l&#39;autenticazione dell&#39;acquirente](authentication/aco-agent.md#headers). | Solo autenticazione acquirente [!DNL Adobe Commerce Optimizer] |

>[!WARNING]
>
>`X-Api-Key` è la chiave pubblica, non la metà privata della coppia di chiavi del connettore dei servizi Commerce. Non inserire chiavi private o altri segreti nelle intestazioni di richiesta MCP.

## Passaggio 4: inizializzare la connessione {#initialize}

Invia una richiesta `initialize` con le intestazioni richieste. Sostituire i segnaposto con i valori per l&#39;ambiente e aggiungere `X-Api-Key`, `X-Magento-Admin-Endpoint` o `X-View-Id` se la distribuzione li richiede.

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

Archivia `Mcp-Session-Id` restituito e includilo nelle richieste successive, come richiesto dal client MCP.

## Passaggio 5: verificare la connessione {#verify}

1. Chiamare `tools/list` e verificare che siano visualizzati gli strumenti previsti.

   Il set di strumenti varia in base alla distribuzione, all’abilitazione delle funzioni e alla configurazione del tenant. Vedere [Disponibilità per distribuzione](overview.md#availability).

1. Invia una richiesta `product_search` di base.
1. Verificare che la risposta contenga prodotti della visualizzazione prevista dello store o del catalogo per [!DNL Adobe Commerce Optimizer].

Conferma anche quanto segue:

- L’ID dell’ambiente o del tenant e i codici di visualizzazione del sito web, dello store e dello store corrispondono allo store previsto.
- Sincronizzazione catalogo completata.
- Se [!DNL Product Recommendations] è abilitato, `product_recommendations` restituisce i risultati.
- Gli strumenti Carrello e Pagamento vengono testati solo in un ambiente non di produzione.

Se un controllo non riesce, vedere [Risoluzione dei problemi](troubleshooting.md).

## Facoltativo: instradare un dominio personalizzato {#custom-domain}

È possibile utilizzare un proxy inverso CDN per esporre l&#39;endpoint MCP in un dominio controllato, ad esempio `https://yourdomain.com/mcp`. Configurare il proxy per instradare il percorso `/mcp` all&#39;endpoint assegnato da Adobe e per passare o impostare le intestazioni richieste.

Coordinare la configurazione con il provider CDN e il rappresentante [!DNL Adobe Commerce], quindi verificare l&#39;endpoint, le intestazioni e la configurazione TLS.

## Passaggi successivi {#next-steps}

- Rivedi il [Riferimento strumenti](tools-reference.md).
- [Crea strumenti personalizzati](custom-tools/create-server.md) per funzionalità specifiche dell&#39;azienda.
