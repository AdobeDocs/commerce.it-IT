---
title: Installare il modulo di abilitazione all’autenticazione MCP Shopper
description: Installa il modulo di abilitazione dell'autenticazione MCP per acquirente su [!DNL Adobe Commerce] nell'infrastruttura cloud o on-premise per aggiungere il server OAuth 2.0 e registrare lo store con il server MCP per acquirente.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# Installare il modulo di abilitazione dell’autenticazione MCP acquirente

[!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."}

Il modulo di abilitazione dell&#39;autenticazione MCP acquirente aggiunge il server OAuth 2.0 [!DNL Adobe Commerce] che consente agli acquirenti di accedere da un agente AI e di registrare lo store con il server MCP acquirente. Si tratta del primo passaggio della [configurazione dell&#39;autenticazione acquirente](../authentication.md).

## Quando hai bisogno di questo modulo {#when-needed}

| Vuoi che gli agenti | Il modulo è necessario? |
| --- | --- |
| Cerca, sfoglia e confronta prodotti | No |
| Gestire un carrello guest | No |
| Leggi o aggiorna il carrello, gli ordini, gli indirizzi, il profilo o la lista dei desideri di un acquirente registrato | Sì, in [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o on-premise |

Il modulo non fornisce dati di catalogo. Consulta [Prerequisiti](../prerequisites.md#catalog-data).

[!DNL Adobe Commerce as a Cloud Service] include queste funzionalità, pertanto non è necessario installare il modulo.

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## Prima di iniziare {#before-you-begin}

- Completa i [prerequisiti](../prerequisites.md).
- Configura le chiavi API di Commerce Services Connector per l’ambiente di produzione o sandbox che desideri connettere. Vedere [Connettore servizi Commerce](https://experienceleague.adobe.com/it/docs/commerce/user-guides/integration-services/saas).

## Installare il modulo {#install}

1. Aggiungi il modulo. Installa inoltre il server OAuth 2.0 [!DNL Adobe Commerce] (`adobe-commerce/module-oauth2-server`):

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. In modalità di produzione, compila il codice e distribuisci il contenuto statico.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

Il server OAuth 2.0 è attivo non appena il modulo è installato.

## Passaggio successivo {#next-step}

[Configurare l’autenticazione dell’acquirente](../authentication.md)
