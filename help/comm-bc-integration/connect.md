---
title: Connetti [!DNL Adobe Brand Concierge] a Commerce
description: Connetti [!DNL Adobe Brand Concierge] all'archivio [!DNL Adobe Commerce] nell'interfaccia utente del compositore, controlla le abilità Commerce preconfigurate e verifica i risultati nell'anteprima.
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# Connetti [!DNL Adobe Brand Concierge] a Commerce

Connetti [!DNL Adobe Brand Concierge] al server MCP acquirente [!DNL Adobe Commerce] nell&#39;interfaccia utente del compositore [!DNL Adobe Brand Concierge]. Quindi, rivedi le abilità di Commerce e testale nell’anteprima.

>[!IMPORTANT]
>
>Dall&#39;interfaccia utente del compositore [!DNL Adobe Brand Concierge], è possibile configurare la connessione solo per [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o on-premise. Per i progetti Commerce che utilizzano [!DNL Adobe Commerce as a Cloud Service] o [!DNL Adobe Commerce Optimizer], contatta il tuo account manager [!DNL Adobe Commerce] e il team di implementazione di Adobe per richiedere la configurazione.

## Prerequisiti {#prerequisites}

- L&#39;organizzazione dispone del provisioning per [!DNL Adobe Brand Concierge]. Per ottenere l’accesso, contatta il team del tuo account Adobe. Consulta la [[!DNL Adobe Brand Concierge] documentazione](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home){target="_blank"}.
- La distribuzione di Commerce ha configurato [!DNL Catalog Service] e [!DNL Live Search] e soddisfa i [prerequisiti del server MCP Shopper](/help/shopper-mcp/prerequisites.md) rimanenti.
- Hai l’ID ambiente e la chiave API pubblica di Commerce Services Connector per l’ambiente Commerce che desideri connettere. Un amministratore di Commerce può fornire entrambi. Consulta [Identificare l&#39;ambiente](/help/shopper-mcp/connect.md#identify-environment).

## Scegli il percorso di configurazione {#deployment}

Il percorso di configurazione dipende da dove viene distribuito il progetto Adobe Commerce:

- **[!DNL Adobe Commerce]sull&#39;infrastruttura cloud o locale:** Continuare con [connettersi al server MCP acquirente](#connect).
- **[!DNL Adobe Commerce as a Cloud Service]o [!DNL Adobe Commerce Optimizer]:** Contatta il tuo account manager [!DNL Adobe Commerce] per richiedere la configurazione della connessione.  Dopo aver configurato la connessione, continuare a [Rivedere le abilità di Commerce](#review-skills).

## Connessione al server MCP dell&#39;acquirente {#connect}

1. Nell&#39;interfaccia utente del compositore [!DNL Adobe Brand Concierge], aprire **[!UICONTROL Browse integrations]**.

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. Fare clic sulla scheda **[!UICONTROL Commerce MCP]**.

   Verrà aperto il pannello di configurazione **[!UICONTROL Commerce MCP]**.

   ![Pannello di configurazione MCP di Commerce nella pagina Sfoglia integrazioni dell&#39;interfaccia utente del compositore](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. Completare i campi, quindi fare clic su **[!UICONTROL Done]**. Vedi [Campi di connessione](#fields).

### Campi di connessione {#fields}

| Campo | Obbligatorio | Descrizione |
| --- | --- | --- |
| [!UICONTROL Instance name] | Sì | Nome che identifica la connessione Commerce in [!DNL Adobe Brand Concierge], ad esempio `Commerce MCP`. |
| [!UICONTROL Environment ID] | Sì | ID dell’ambiente Commerce. Dopo averlo immesso, fare clic su **[!UICONTROL Fetch details]** per caricare le opzioni di visualizzazione del sito Web, dello store e dello store. |
| [!UICONTROL Website code] | Sì | Sito Web da connettere. Select dall&#39;elenco. |
| [!UICONTROL Store code] | Sì | Archivio a cui connettersi. Select dall&#39;elenco. |
| [!UICONTROL Store view code] | Sì | La vista store da connettere. Determina la lingua e i dati correlati visualizzati dagli acquirenti. Select dall&#39;elenco. |
| [!UICONTROL API key] | Sì | Chiave API pubblica di Commerce Services Connector per lo stesso ambiente. Non immettere la chiave privata. |
| [!UICONTROL Magento endpoint] | No | L&#39;URL di Commerce GraphQL, in genere l&#39;URL di base dell&#39;archivio più `/graphql`. |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Esaminare le competenze Commerce {#review-skills}

Dopo la connessione, [!DNL Adobe Brand Concierge] aggiunge le due abilità Commerce. Entrambi sono preconfigurati dai modelli, quindi nella maggior parte dei casi devi solo rivedere e accettare ogni abilità.

![Schede delle abilità per l&#39;individuazione del catalogo Adobe Commerce e il confronto dei prodotti Adobe Commerce nella pagina Sfoglia abilità](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### Rivedi l’abilità di individuazione del catalogo {#catalog-discovery}

1. Nella pagina **[!UICONTROL Browse skills]**, fare clic su **[!UICONTROL Adobe Commerce Catalog Discovery]**.
1. Rivedi la descrizione delle abilità e le istruzioni, e modificale se l’esperienza richiede un comportamento diverso.
1. Accetta la configurazione.

### Rivedi l’abilità di confronto dei prodotti {#product-comparison}

1. Nella pagina **[!UICONTROL Browse skills]**, fare clic su **[!UICONTROL Adobe Commerce Product Comparison]**.
1. Rivedi la descrizione delle abilità e le istruzioni, e modificale se l’esperienza richiede un comportamento diverso.
1. Accetta la configurazione.

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## Testare l’integrazione {#test}

Utilizzare l&#39;anteprima per verificare che [!DNL Adobe Brand Concierge] restituisca i prodotti corretti dal catalogo.

1. Apri l’anteprima.
1. Immettere una domanda di prodotto, ad esempio `Show me running shoes under $100`.
1. Verificare che i prodotti restituiti siano presenti nella visualizzazione del negozio connesso e che i nomi e i prezzi siano corretti.

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

Se la ricerca non restituisce alcun risultato, verificare che [!DNL Live Search] sia abilitato e che i dati del catalogo siano disponibili. Se i risultati mostrano prodotti o dati di archivio errati, verifica l’ID ambiente e i codici di visualizzazione del sito web, store e store. Per ulteriori verifiche, vedere [Connessione e strumenti](/help/shopper-mcp/troubleshooting.md#connection).

## Argomenti correlati {#related}

- [Panoramica sull&#39;integrazione di [!DNL Adobe Brand Concierge]](overview.md)
- [Panoramica del server MCP dell’acquirente](/help/shopper-mcp/overview.md)
- [[!DNL Adobe Brand Concierge] documentazione](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)
