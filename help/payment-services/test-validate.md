---
title: Test e convalida
description: I test e la convalida garantiscono che le funzioni di [!DNL Payment Services] funzionino come previsto e forniscono le migliori opzioni di pagamento per i clienti
exl-id: 95b4615e-73b0-41e8-83e2-e65a0b22f10f
feature: Payments, Checkout, Paas, Saas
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# Test e convalida

Prima di esporre [!DNL Payment Services] per [!DNL Adobe Commerce] e [!DNL Magento Open Source] agli acquirenti, è consigliabile eseguire il test nell&#39;ambiente sandbox _e_ in produzione. I test e la convalida garantiscono che le funzioni di [!DNL Payment Services] funzionino come previsto e forniscono le migliori opzioni di pagamento per il tuo negozio e i tuoi clienti.

## Test in ambiente sandbox

Il test di [!DNL Payment Services] in un ambiente sandbox è un passaggio importante di convalida, anche se si tratta di un ambiente simulato connesso solo alla sandbox PayPal, non a banche e commercianti reali.

1. Completa l&#39;estrazione dal tuo Negozio con [Campi carta di credito](payments-options.md#credit-card-fields) o con uno dei [pulsanti di pagamento PayPal](payments-options.md#paypal-payment-buttons). Per ulteriori informazioni sull&#39;utilizzo di carte di credito false per i test, vedere [Verifica delle credenziali](#testing-credentials).
1. Acquisisci (quando l&#39;azione di pagamento è [impostata su `Authorize and Capture`](production.md#set-payment-services-as-payment-method)), [rimborsi](refunds.md) o [annulli](voids.md) l&#39;ordine completato.

È inoltre possibile [creare una fattura](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice){target="_blank"} per un ordine, se l&#39;azione di pagamento è impostata su `Authorize` anziché su `Authorize and Capture`.

1. Entro 24-48 ore, visualizzare la transazione e altre informazioni nel [report Pagamenti](payouts.md).

1. Vedi i dettagli dell&#39;ordine nel [report sullo stato del pagamento dell&#39;ordine](order-payment-status.md).

### Test sugli ambienti di sviluppo locali

Il test dei metodi di pagamento PayPal, PayLater e Venmo negli ambienti di sviluppo locali richiede che l&#39;ambiente sia accessibile da Internet. Questi metodi di pagamento utilizzano un [callback di spedizione lato server](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) che richiede a PayPal di comunicare con l&#39;istanza di Commerce per recuperare le opzioni di spedizione e calcolare i totali.

>[!INFO]
>
>Per garantire risultati accurati, verifica sempre con un URL accessibile. Se non utilizzi un URL accessibile a Internet, il callback di spedizione non può funzionare, il che si traduce in un flusso di pagamento diverso rispetto alla produzione.

Per esporre l’ambiente locale:

1. Utilizza un servizio di tunneling come [ngrok](https://ngrok.com/) per creare un URL accessibile al pubblico per l&#39;ambiente locale.

1. Per corrispondere all’URL non elaborato, aggiorna la configurazione dell’URL di base di Commerce:

   ```bash
   bin/magento config:set web/unsecure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento config:set web/secure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento cache:flush
   ```

1. Completa i test con i metodi di pagamento PayPal, PayLater o Venmo.

1. Ripristina la configurazione dell’URL di base originale al termine del test.

Se il tempo di risposta dell&#39;endpoint è superiore a 5 secondi, PayPal visualizza un messaggio di errore nel pop-up.

#### Sviluppo locale Apple Pay

Apple Pay richiede una configurazione aggiuntiva per lo sviluppo locale. Apple Pay utilizza la registrazione del dominio per verificare che il tuo sito sia autorizzato ad accettare pagamenti Apple Pay. Apple deve quindi essere in grado di raggiungere il dominio per convalidare un file di verifica del dominio in `/.well-known/apple-developer-merchantid-domain-association`.

Per lo sviluppo locale, l’ambiente deve soddisfare i seguenti requisiti:

* **Accessibile al pubblico**, Apple deve essere in grado di raggiungere il dominio da Internet.
* **Protocollo HTTPS**, Apple Pay funziona solo su connessioni sicure.

L&#39;utilizzo di un servizio di tunneling come [ngrok](https://ngrok.com/) soddisfa entrambi i requisiti. Dopo aver configurato ngrok come descritto in precedenza, [registra il dominio sandbox](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains) con PayPal utilizzando l&#39;URL **ngrok**.

### Verifica delle credenziali

Durante il test e la convalida della sandbox è necessario utilizzare numeri di carta di credito falsi, in modo da non creare spese effettive per un account di carta di credito esistente.

Utilizza il generatore di carte di credito di PayPal per [generare informazioni casuali sulla carta di credito](https://developer.paypal.com/credit-card-number-generator) per il test.

Per testare Apple Pay in modalità sandbox:

* Crea un account [Apple sandbox tester](https://developer.apple.com/apple-pay/sandbox-testing/#create-a-sandbox-tester-account), completo di informazioni false sulla carta di credito e sulla fatturazione.
* [Registra i domini sandbox](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains).

>[!NOTE]
>
>A volte l&#39;elaborazione dei pagamenti sandbox di PayPal è lenta e il servizio può occasionalmente andare in tilt. Questa situazione non è un&#39;indicazione della velocità e dell&#39;efficienza del processo di pagamento dei prodotti vivi.

## Test in produzione

Si consiglia vivamente di testare [!DNL Payment Services] in produzione con carte di credito e banche reali prima di esporre questa funzionalità agli acquirenti. Anche se il test di [!DNL Payment Services] in sandbox è importante, il test in produzione è il metodo più affidabile per garantire che [!DNL Payment Services] funzioni come previsto.

È possibile eseguire il test di [!DNL Payment Services] in produzione utilizzando uno dei metodi seguenti:

* Scegli un momento in cui sai che gli acquirenti non fanno ordini.
* Utilizza un archivio Web temporaneamente inaccessibile agli acquirenti, ma che è accessibile per i test.

Completa i test di produzione con carte di credito reali e account PayPal, testando l&#39;intero ciclo di vita di un pagamento, inclusa l&#39;acquisizione e il rimborso. Il completamento dell&#39;intero flusso di pagamento e di pagamento durante il test offre un&#39;immagine chiara del funzionamento della funzionalità [!DNL Payment Services] quando gli acquirenti in tempo reale la utilizzano.

Verificare che le informazioni visualizzate nei rendiconti bancari per i metodi di pagamento utilizzati nei test di produzione siano corrette e previste (inclusa la descrizione della propria attività).

### Test di Apple Pay in produzione

Per testare Apple Pay in modalità di produzione, devi [registrare i domini di produzione](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal).
