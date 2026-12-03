---
title: Preparare la pagina di accesso di Luma Storefront
description: Consenti agli acquirenti di accedere per gli agenti di intelligenza artificiale in una vetrina Luma con una pagina di accesso [!DNL Adobe Commerce] e una schermata di consenso.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# Configurare l’accesso per una vetrina Luma

[!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."}

In una vetrina Luma, l’acquirente accede a una pagina [!DNL Adobe Commerce], quindi l’accesso utilizza la sessione cliente [!DNL Adobe Commerce]:

1. Nelle [impostazioni della vetrina](../authentication.md#storefront-settings), mantieni **[!UICONTROL Sign-in URL]** suggerito, nella pagina di accesso nativa (`customer/account/login`), oppure immetti un&#39;altra pagina di accesso della tua vetrina Luma. La pagina deve firmare l&#39;accesso dell&#39;acquirente alla sessione cliente [!DNL Adobe Commerce].

1. Dopo l’accesso, l’acquirente ritorna alla richiesta di autorizzazione e approva l’accesso richiesto in una schermata di consenso. La schermata di consenso non viene visualizzata nuovamente per gli ambiti già approvati dall’acquirente per il client.

## Passaggio successivo {#next-step}

Torna a [Configura autenticazione acquirente](../authentication.md#activate) e attiva MCP acquirente.
