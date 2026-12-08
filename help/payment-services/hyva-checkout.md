---
title: Installa [!DNL Payment Services] per l'estrazione di Hyvä
description: Installa e configura il modulo di compatibilità di Payment Services per Hyvä Checkout.
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# Installa [!DNL Payment Services] per l&#39;estrazione di Hyvä

Installare il modulo di compatibilità [!DNL Payment Services] per utilizzare [!DNL Payment Services] con Hyvä Checkout su [!DNL Adobe Commerce] nel cloud o on-premise oppure [!DNL Magento Open Source].

## Requisiti

| Componente | Versione richiesta |
| --- | --- |
| [!DNL Adobe Commerce] o [!DNL Magento Open Source] | 2.4.6 o successiva |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0 o successiva |
| Pagamento Hyvä | 1.3.6 o successiva |
| PHP | Versione supportata dalla versione di Commerce installata |

Prima di installare il modulo di compatibilità:

* [Installa [!DNL Payment Services]](install.md), completa [onboarding](onboard.md) e [configura l&#39;estensione](configure-admin.md).
* Verifica che il Checkout di Hyvä sia attivo.
* Verifica di disporre dell’accesso Composer agli archivi di Magento e Hyvä.

## Installare il modulo

Esegui i seguenti comandi dalla directory principale del progetto Commerce.

Per [!DNL Adobe Commerce] sull&#39;infrastruttura cloud, incorpora queste modifiche nel flusso di lavoro di compilazione e distribuzione del progetto. Consulta [Installare l&#39;estensione [!DNL Payment Services] extension](install.md) per le convenzioni di installazione cloud e on-premise.

1. Installare il pacchetto:

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. Abilita il modulo e aggiorna il database:

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. Solo in modalità di produzione, compila l’iniezione di dipendenza e distribuisci il contenuto statico:

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   Sostituire `en_GB` con le impostazioni locali o le impostazioni locali utilizzate dalla distribuzione.

1. Cancella la cache:

   ```bash
   bin/magento cache:clean
   ```

## Configurare i metodi di pagamento

1. Nella barra laterale _Admin_, passa a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Nel pannello a sinistra, espandi **[!UICONTROL Sales]** e scegli **[!UICONTROL Payment Methods]**.
1. Espandere **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]**, quindi espandere **[!UICONTROL Payment Services]**.
1. Configura i metodi di pagamento e i posizionamenti che desideri offrire nella pagina del prodotto, nel mini-carrello e nella pagina del carrello. Consulta [Apple Pay](configure-admin.md#apple-pay), [Google Pay](configure-admin.md#google-pay) e [Pulsanti di pagamento PayPal](configure-admin.md#paypal-payment-buttons), inclusi Pay Later e Venmo.
1. Fai clic su **[!UICONTROL Save Config]** per salvare le modifiche.
1. Passare a **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, quindi fare clic su **[!UICONTROL Flush Cache]** per aggiornare tutte le cache non valide.

Se necessario, è anche possibile regolare **[!UICONTROL Hyvä Checkout Messages]**. Per impostazione predefinita, tutti i messaggi sono attivati e la durata del messaggio è di 5 secondi.

## Disponibilità e limitazioni

* Fastlane non è supportato dai moduli di compatibilità di Hyvä ed è automaticamente nascosto da Hyvä Checkout.
* I pulsanti del portafoglio vengono visualizzati solo quando il dispositivo, il browser, il paese e il portafoglio dell&#39;acquirente sono idonei.
* Apple Pay richiede la verifica di ogni dominio in cui vengono utilizzati i relativi pulsanti. Consulta [Configurazione di Apple Pay](configure-admin.md#apple-pay).

Per convalidare la configurazione del pagamento, vedi [Verifica e convalida](test-validate.md).
