---
title: Installare il modulo di abilitazione del catalogo MCP per gli acquirenti
description: Installare il modulo di abilitazione del catalogo MCP Shopper in [!DNL Adobe Commerce] sull'infrastruttura cloud o in locale per esportare i dati del catalogo per il server MCP Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# Installare il modulo di abilitazione del catalogo MCP Acquirente

Il modulo di abilitazione del catalogo MCP per acquirente è un metodo facoltativo per [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o per le distribuzioni locali per rendere i dati del catalogo disponibili per il server MCP per acquirente. Esporta i dati del catalogo dall&#39;istanza Commerce ai servizi SaaS [!DNL Adobe Commerce]. Se utilizzi già [!DNL Catalog Service], non è necessario questo modulo.

Il modulo fornisce solo i dati del catalogo. Non configura [!DNL Live Search] o [!DNL Product Recommendations]. Consulta [Configurare i servizi necessari](prerequisites.md#services).

## Prima di iniziare {#before-you-begin}

- Conferma che la tua organizzazione approvi la condivisione di informazioni sul catalogo, inclusi prodotti, attributi, prezzi e categorie, con i servizi Adobe SaaS.
- Verificare che i processi cron e gli indicizzatori siano in esecuzione.

## Installare il modulo {#install}

1. Aggiungi e installa il modulo:

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Configurare le chiavi API di Commerce Services Connector.

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. Avvia la sincronizzazione iniziale del catalogo:

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

La sincronizzazione iniziale può richiedere da circa 30 minuti a diverse ore, a seconda delle dimensioni e della complessità del catalogo.

Per informazioni dettagliate su come il modulo gestisce i tipi di prodotto personalizzati, vedere [Supporto per i tipi di prodotto personalizzati nell&#39;esportazione dei dati del catalogo SaaS](/help/data-export/custom-product-types.md).

## Passaggio successivo {#next-step}

[Connessione al server MCP dell&#39;acquirente](connect.md)
