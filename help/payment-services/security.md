---
title: Sicurezza e conformità
description: Verifica i requisiti di sicurezza e conformità per il sito.
exl-id: 083c5a12-1d78-48b5-b9e3-612b104ce7e0
feature: Payments, Checkout, Compliance
redirect_from: https://experienceleague.adobe.com/docs/commerce-merchant-services/payment-services/security.html?lang=it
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
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '727'
ht-degree: 0%
---
# Sicurezza e conformità

La sicurezza è la preoccupazione principale di [!DNL Payment Services] e non vengono trasmesse informazioni private o regolamentate dal settore delle carte di pagamento (PCI) a [!DNL Payment Services].

## Sicurezza di Commerce

[!DNL Adobe Commerce] e [!DNL Magento Open Source] includono il supporto per diverse funzionalità di sicurezza.

Consulta [Sicurezza](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/security/security){target="_blank"} nella guida utente di base per rivedere le best practice sulla sicurezza e scoprire come gestire le sessioni e le credenziali dell&#39;amministratore, implementare CAPTCHA e gestire le restrizioni per i siti Web.

## Conformità PCI

Il settore delle carte di pagamento (Payment Card Industry, PCI) ha stabilito una serie di requisiti per le imprese che accettano il pagamento tramite carta di credito su Internet. Oltre a mantenere un ambiente sicuro, i commercianti che gestiscono le informazioni della carta di credito del cliente sono responsabili del rispetto di alcune linee guida standard.

Per ulteriori informazioni, vedere [Linee guida per la conformità PCI](https://experienceleague.adobe.com/it/docs/commerce-admin/start/compliance/payments/compliance-pci){target="_blank"}.

Gli esercenti possono completare un [questionario di autovalutazione (SAQ)](https://www.pcisecuritystandards.org/merchants/){target="_blank"}, che è uno strumento di auto-convalida per valutare la sicurezza dei dati dei titolari della carta.

### Campi carta di credito

Con i campi della carta di credito, non vengono trasmessi dati regolamentati PCI ai servizi. Non è necessario archiviare o mantenere tali dati, il che riduce notevolmente i problemi di conformità PCI.

### 3DS

PCI 3-D Secure (3DS) consente l&#39;autenticazione dell&#39;acquirente con l&#39;emittente della carta di credito quando si effettuano acquisti online con carta di credito. Questo ulteriore livello di sicurezza contribuisce a prevenire le frodi online ed è richiesto come parte delle normative di conformità dell&#39;Unione europea (UE).

[!UICONTROL Payment Services] fornisce funzionalità 3DS per consentire ai commercianti di rispettare le normative UE e proteggere clienti e commercianti da attività fraudolente nei loro negozi.

Se sei un commerciante all&#39;interno dell&#39;UE o della Gran Bretagna in cui è richiesta la conformità 3DS, devi attivare manualmente 3DS (è `Off` per impostazione predefinita) nel [Amministratore configurazione](configure-admin.md#credit-card-fields).

3DS è supportato per i campi **[Carta di credito](configure-admin.md#credit-card-fields)** e **[[!DNL Google Pay]](configure-admin.md#google-pay)**. Ogni metodo di pagamento dispone di una propria impostazione di autenticazione 3D Secure nell&#39;amministratore, che può essere impostata su `Always`, `When required` o `Off`.

In [!DNL Payment Services] 2.17.0 o versione successiva, gli acquirenti che pagano con una [carta di credito salvata](vaulting.md) possono anche completare i problemi di autenticazione 3DS richiesti dall&#39;emittente. Una carta salvata non esenta un pagamento dall&#39;autenticazione richiesta dall&#39;emittente della carta.

>[!IMPORTANT]
>
>Il requisito 3DS si applica alle operazioni in cui la banca dell&#39;impresa e del titolare della carta si trova nello [Spazio economico europeo](https://www.efta.int/eea) (SEE) e in Gran Bretagna. I commercianti degli Stati Uniti non richiedono 3DS, ma possono abilitarlo per le loro transazioni se lo desiderano.

Gli ordini effettuati per l&#39;acquirente dal personale del commerciante o del negozio non sono configurati con le misure di conformità 3DS. Tuttavia, se l&#39;emittente della carta richiede 3DS, questo passaggio non può essere ignorato, indipendentemente dalla configurazione [!UICONTROL Payment Services].

>[!MORELIKETHIS]
>
> * Per ulteriori informazioni, vedere [3DS nelle impostazioni](configure-admin.md#3ds).
> * Per ulteriori informazioni sulle carte di credito specifiche per i test 3DS, consulta le [schede di test](https://developer.paypal.com/v5/expanded/3d-secure/test-scenarios) nella documentazione per gli sviluppatori di PayPal.

### Vaulting delle carte

Quando un acquirente [archivia, o &quot;salva&quot;, le informazioni sulla sua carta di credito](vaulting.md) per acquisti futuri nei tuoi negozi, le informazioni minime sulla carta di credito vengono condivise con l&#39;acquirente (ultime quattro cifre, data di scadenza della carta e marchio della carta). Le informazioni relative alla carta di credito vengono memorizzate presso il fornitore dei servizi di pagamento. Quando una carta scade, o non hanno più bisogno delle informazioni salvate, possono eliminare quel token in modo che le informazioni non vengano più memorizzate dal provider di pagamenti.

Per ulteriori informazioni, vedere [Archivio carte di credito](vaulting.md).

### Pulsanti di pagamento PayPal

Con i pulsanti di pagamento PayPal non vengono trasmessi dati regolamentati PCI ai servizi. Non è necessario archiviare o mantenere tali dati, il che riduce notevolmente i problemi di conformità PCI.

Per motivi di sicurezza, PayPal non passa l&#39;indirizzo di fatturazione durante il pagamento: paese, e-mail e nome sono le uniche informazioni di fatturazione utilizzate. Facoltativamente, puoi abilitare l&#39;estrazione PayPal del tuo sito per restituire l&#39;indirizzo di fatturazione completo contattando PayPal e completando un processo di verifica.

PayPal ha anche la protezione integrata contro le frodi che utilizza l&#39;apprendimento automatico per aiutarti a combattere le frodi. Per ulteriori informazioni, consulta la [documentazione sulla protezione del venditore](https://www.paypal.com/us/webapps/mpp/security/seller-protection) di PayPal.

## Protezione dalle frodi

Con l&#39;estensione [Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html) è possibile abilitare la protezione antifrode automatizzata per Payment Services. Per ulteriori informazioni, vedere [Protezione antifrode Signifyd](fraud-protection.md).

PayPal fornisce altre opzioni per la [protezione dalle frodi](https://www.paypal.com/us/cshelp/article/what-is-fraud-protection-help1014){target=_blank} nella documentazione per gli sviluppatori:

* Per ulteriori informazioni, vedere [Protezione antifrode avanzata](https://www.paypal.com/us/enterprise/fraud-protection-advanced#fraud-protection-advanced){target=_blank}.
* Per ulteriori informazioni, vedere [Protezione chargeback](https://www.paypal.com/us/cshelp/article/what-is-chargeback-protection-help608){target=_blank}.
