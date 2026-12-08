---
title: Onboarding del flusso [!DNL Payment Services]
description: Connetti l'istanza a [!DNL Payment Services] completando l'onboarding per la distribuzione Adobe Commerce, con sandbox e passaggi di produzione per PaaS, on-premise e SaaS.
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 0%
---
# Onboarding del flusso [!DNL Payment Services]

Per iniziare a utilizzare [!DNL Payment Services], devi completare alcuni passaggi di onboarding. Per maggiori informazioni, seleziona l’opzione Adobe Commerce di seguito che si allinea al meglio all’istanza e alla versione della tua organizzazione.

Questo diagramma di flusso mostra il processo generale per l&#39;onboarding di [!DNL Payment Services] in tutte le versioni:

![Flusso di onboarding](assets/flow-payment-services.png){width="700" zoomable="yes"}

Di seguito trovi la versione Adobe Commerce specifica da integrare con [!DNL Payment Services].

## Implementazione di Hyvä

Se il tuo archivio utilizza Hyvä, completa l&#39;installazione, l&#39;onboarding e la configurazione di [!DNL Payment Services] prima di installare il modulo di compatibilità. Consulta [Temi Hyvä](hyva-themes.md) e [Estrazione Hyvä](hyva-checkout.md) per i requisiti e le istruzioni di installazione.

## Identificare l’istanza e la versione

### ADOBE COMMERCE o MAGENTO OPEN SOURCE | v2.4.7+

Questi diagrammi di flusso mostrano il processo generale per l&#39;onboarding di [!DNL Payment Services] con un Adobe Commerce o Magento Open Source più recente della versione v2.4.7.

>[!BEGINTABS]

>[!TAB Sandbox]

Questo diagramma di flusso mostra il processo sandbox di onboarding con un Adobe Commerce o Magento Open Source successivo alla versione v2.4.7, dove [!DNL Payment Services] è incluso con Adobe Commerce.

![Flusso di onboarding](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

**Passaggi per l&#39;onboarding delle versioni v2.4.7+ Parte 1: Sandbox**

1. [Connetti l&#39;istanza](connect.md#configure-commerce-services) ai servizi Commerce. Questa connessione deve essere completata una sola volta per ogni istanza di Commerce. [!BADGE Solo PaaS]{type=Informative tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe)."}
1. [Configurare il servizio sandbox](sandbox.md#sandbox-onboarding)
1. Verifica dei pagamenti in un ambiente [sandbox](sandbox.md#test-in-sandbox-environment).

[![ulteriori informazioni](assets/learn-more-button.svg)](https://helpx.adobe.com/it/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Produzione]

Questo diagramma di flusso mostra i passaggi di produzione necessari per abilitare [!DNL Payment Services].

![Flusso di onboarding](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Passaggi per l&#39;onboarding delle versioni v2.4.7+ Parte 2: Produzione**

1. Per iniziare a elaborare i pagamenti di prova, [imposta [!DNL Payment Services] come metodo di pagamento](production.md#set-payment-services-as-payment-method) in modalità sandbox.
1. [Richiedi il pagamento del diritto](production.md#request-payments-entitlement-from-adobe) per abilitare l&#39;onboarding in tempo reale.
1. [Completa l&#39;onboarding degli esercenti](production.md#complete-merchant-onboarding) per abilitare i pagamenti live per i tuoi siti Web Commerce.
1. [Ottieni il tuo [!DNL Payment Services] ID commerciante](production.md#configure-pricing-tier) e forniscilo alle vendite per configurare il piano tariffario corretto.
1. [Attiva [!DNL Payment Services] in modalità live](production.md#enable-live-payments) per iniziare l&#39;elaborazione dei pagamenti live.
1. Test dei pagamenti in ambienti [sandbox](sandbox.md#test-in-sandbox-environment) e [production](production.md#test-in-production).

[![ulteriori informazioni](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### ADOBE COMMERCE o MAGENTO OPEN SOURCE | v2.4.0-2.4.6 [!BADGE Solo PaaS]{type=Informative tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe)."}

Questi diagrammi di flusso mostrano il processo generale per l&#39;onboarding di [!DNL Payment Services] con Adobe Commerce o Magento Open Source versioni da 2.4.0 a 2.4.6. Per iniziare l&#39;onboarding, scaricare e installare [!DNL Payment Services].

>[!BEGINTABS]

>[!TAB Sandbox]

Questo diagramma di flusso mostra i passaggi sandbox necessari per l&#39;onboarding di [!DNL Payment Services] con Adobe Commerce o Magento Open Source versioni da 2.4.0 a 2.4.6.

![Flusso di onboarding](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**Passaggi di onboarding per le versioni v2.4.0-2.4.6 Parte 1: Sandbox**

1. [Installare l&#39;estensione [!DNL Payment Services] &#x200B;](install.md#get-payment-services) se necessario.
1. [Ottieni credenziali API](connect.md#obtain-api-credentials).
1. [Connetti l&#39;istanza](connect.md#configure-commerce-services) ai servizi Commerce. Questa connessione deve essere completata una sola volta per ogni istanza di Commerce.
1. [Configurare il servizio sandbox](sandbox.md#sandbox-onboarding)
1. Verifica dei pagamenti in un ambiente [sandbox](sandbox.md#test-in-sandbox-environment).

[![ulteriori informazioni](assets/learn-more-button.svg)](https://helpx.adobe.com/it/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Produzione]

Questo diagramma di flusso mostra il processo generale per abilitare [!DNL Payment Services] in un ambiente di produzione con Adobe Commerce o Magento Open Source versioni da 2.4.0 a 2.4.6.

![Flusso di onboarding](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Passaggi di onboarding per le versioni v2.4.0-2.4.6 Parte 2: Produzione**

1. Per iniziare a elaborare i pagamenti di prova, [imposta [!DNL Payment Services] come metodo di pagamento](production.md#set-payment-services-as-payment-method) in modalità sandbox.
1. [Richiedi il pagamento del diritto](production.md#request-payments-entitlement-from-adobe) per abilitare l&#39;onboarding in tempo reale.
1. [Completa l&#39;onboarding degli esercenti](production.md#complete-merchant-onboarding) per abilitare i pagamenti live per i tuoi siti Web Commerce.
1. [Ottieni il tuo [!DNL Payment Services] ID commerciante](production.md#configure-pricing-tier) e forniscilo alle vendite per configurare il piano tariffario corretto.
1. [Attiva [!DNL Payment Services] in modalità live](production.md#enable-live-payments) per iniziare l&#39;elaborazione dei pagamenti live.
1. Pagamenti di prova, in entrambi gli ambienti [sandbox](sandbox.md#test-in-sandbox-environment) e [production](production.md#test-in-production).

[![ulteriori informazioni](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>Se non configuri i servizi Commerce nell’amministratore (parte 1), non puoi impostare pagamenti sandbox o live.

>[!MORELIKETHIS]
>
> * [Risoluzione dei problemi [!DNL Payment Services] installazione](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [Conto sandbox PayPal non verificato](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [Dati di report](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-26837) ritardati [!DNL Payment Services] 
> * [Il test della carta di credito non riesce con PayPal durante l&#39;elaborazione dei pagamenti in un ambiente Sandbox](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [Disabilita l&#39;estensione [!DNL Payment Services] &#x200B;](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)