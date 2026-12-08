---
title: Protezione contro le frodi Signifyd
description: Abilita la protezione antifrode automatizzata per [!DNL Payment Services] con Signifyd.
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Security, Paas, Saas
exl-id: 440296bb-a6ff-408b-8195-3027916e4f84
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# Protezione contro le frodi significative

È possibile abilitare la protezione antifrode automatica per [!DNL Payment Services] con l&#39;estensione [Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html).

Adobe Commerce supporta Signifyd versioni 5.4.0 e successive. [!DNL Payment Services] supporta flussi Signifyd di pre-autenticazione e post-autenticazione.

L&#39;integrazione Signifyd/[!DNL Payment Services] fornisce copertura per carte di credito, carte di debito, carte di vaulting, pagamento tramite Admin e metodi di pagamento PayPal e Apple Pay. Mentre alcuni dettagli delle transazioni non sono condivisi tra Payment Services e Signifyd, Signifyd fornisce una copertura completa dei rischi per tutti i metodi di pagamento, garantendo un alto livello di protezione.

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button) non è compatibile con Signifyd.

Per informazioni sull&#39;installazione e la configurazione dell&#39;estensione, consulta la [documentazione di Signifyd](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#downloadandinstallingmagento2extension).

## Onboarding

Comunica direttamente con Signifyd per integrare l&#39;estensione da utilizzare con [!DNL Payment Services]. Non è necessaria alcuna configurazione di [!DNL Payment Services]. Una volta installata, puoi configurare l’estensione Signifyd in Admin. Signifyd gestisce qualsiasi supporto relativo a questa estensione.

Durante l’onboarding con Signifyd è necessario:

1. Contatta Signifyd per impostare un nuovo account.
1. Per impostazione predefinita, Signifyd è [inserito nell&#39;elenco Consentiti](https://github.com/signifyd/magento2/blob/main/docs/RESTRICT-PAYMENTS.md) per garantire che Signifyd non venga attivato per altre opzioni di pagamento attualmente non supportate. Se si desidera limitare un particolare metodo di pagamento, è necessario apportare modifiche.
1. Conferma con Signifyd che PayPal non rifiuterà gli ordini che potrebbero essere approvati da Signifyd tramite l&#39;impostazione di protezione dalle frodi del commerciante in PayPal.
1. Abilita l&#39;estensione Signifyd per la compatibilità con [!DNL Payment Services]:
   * Quando si utilizza [!DNL Payment Services] in modalità _Live_, Signifyd deve essere in modalità Produzione.
   * Quando si utilizza [!DNL Payment Services] in modalità _Sandbox_, Signifyd deve essere in modalità di test.

## Configurazione

Poiché Signifyd esegue alcune azioni sugli ordini, è necessario configurare l&#39;estensione in modo che si comporti in modo appropriato in base all&#39;azione di pagamento impostata per [!DNL Payment Services].

Queste opzioni di configurazione non sono compatibili con Payment Services e l’integrazione Signifyd:

* Quando [!DNL Payment Services] è configurato con l&#39;azione di pagamento `Authorize` _e_ Signifyd è in modalità `PostAuth` con l&#39;opzione _[!UICONTROL Decline Guarantees]_&#x200B;impostata su **Crea nota di credito**.

  Motivo: [!DNL Payment Services] crea una transazione di autorizzazione che Signifyd tenta quindi di rimborsare.


* [!DNL Payment Services] è configurato con l&#39;azione di pagamento `Authorize and Capture` _e_ Signifyd è in modalità `PostAuth` con l&#39;opzione _[!UICONTROL Decline Guarantees]_&#x200B;impostata su **Annulla ordine**.

  Motivo: [!DNL Payment Services] crea una transazione di acquisizione che Signifyd tenta quindi di annullare.


Consulta la documentazione di Signifyd per informazioni sulla [configurazione dell&#39;estensione](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#configuringmagento2extension).

Per ulteriori informazioni sui flussi di lavoro degli ordini[&#128279;](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#howmagento2works), consulta la documentazione di Signifyd.
