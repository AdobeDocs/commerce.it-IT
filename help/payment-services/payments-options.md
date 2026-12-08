---
title: Opzioni di pagamento
description: Imposta le opzioni di pagamento per personalizzare i metodi disponibili per i clienti del tuo Negozio.
role: Admin, User
level: Intermediate
exl-id: 95e648e6-6cb8-4226-b5ea-e1857212f20a
feature: Payments, Checkout, Configuration, Paas, Saas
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2455'
ht-degree: 0%
---
# Opzioni di pagamento

Con [!DNL Adobe Commerce] e [!DNL Magento Open Source] [!DNL Payment Services], hai a disposizione più opzioni di pagamento.

È possibile configurare queste opzioni di pagamento in [Impostazioni home](payments-home.md) o [Configurazione store](configure-admin.md) (consigliato per le opzioni di pagamento legacy o per una configurazione multi-store).

Esistono comportamenti diversi per ogni metodo di pagamento a seconda della posizione in cui sei nel processo di pagamento:

* Pagina prodotto: la pagina di prodotto di un elemento
* Mini carrello: disponibile facendo clic sull&#39;icona del carrello quando un prodotto è stato aggiunto al carrello
* Carrello acquisti: disponibile facendo clic su _Visualizza e modifica carrello_ dal mini-carrello
* Vista Pagamento—Disponibile quando fai clic su _Procedi al pagamento_ dal mini-carrello o dal carrello

>[!IMPORTANT]
>
>Per poter elaborare i pagamenti, è necessario completare l&#39;onboarding di [!DNL Payment Services].

## Esperienza pagamenti standard e avanzati

[!DNL Payment Services] fornisce **Opzioni di pagamento avanzate** (completamente supportate) e **Opzioni di pagamento standard** (pagamento rapido) e flussi di onboarding, a seconda del paese in cui operi.

* **Avanzate** - Tutte le [opzioni di pagamento](../payment-services/payments-options.md) disponibili sono disponibili per gli attuali [paesi completamente supportati](compatibility.md#standard-vs-advanced-payment-services-experience). Durante l&#39;onboarding per abilitare i pagamenti live, seleziona l&#39;[opzione di onboarding avanzata](../payment-services/production.md#advanced-onboarding).

* **Standard** - È disponibile un sottoinsieme di opzioni di pagamento (Pagamento rapido) (carte di credito e debito PayPal) per altri paesi supportati disponibili. [I campi della carta di credito](#credit-card-fields) e [Apple Pay](#apple-pay-button) non sono disponibili per questa opzione di onboarding. Durante l&#39;onboarding per abilitare i pagamenti live, seleziona l&#39;[opzione di onboarding standard](../payment-services/production.md#standard-onboarding).

Per informazioni sul completamento dell&#39;onboarding avanzato e standard, consulta [Abilita [!DNL Payment Services] per la produzione](../payment-services/production.md#complete-merchant-onboarding).

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields] fornisce un pagamento semplice e sicuro per i metodi di pagamento con carta di credito o con carta di debito. Quando un acquirente effettua il check-out utilizzando i campi della carta di credito, inserisce il proprio nome, l’indirizzo di fatturazione e le informazioni sulla carta di credito o di debito per effettuare l’ordine. Le informazioni sui clienti vengono utilizzate in modo sicuro durante la sessione di acquisto per guidarli senza problemi attraverso il flusso di pagamento.

![Campi carta di credito nell&#39;estrazione](assets/credit-card-fields.png){width="500" zoomable="yes"}

## [!UICONTROL Digital Wallets]

### Pulsante [!DNL Fastlane]

[!DNL Fastlane] offre un metodo di pagamento online veloce, sicuro e senza problemi. Durante un **pagamento per gli ospiti**, puoi memorizzare in modo sicuro la tua carta e i dettagli di spedizione per acquisti ancora più veloci in futuro.

>[!NOTE]
>
> I moduli di compatibilità [Temi Hyvä](hyva-themes.md#availability-and-limitations) o [Pagamento Hyvä](hyva-checkout.md#availability-and-limitations) non supportano Fastlane.

* **Accesso immediato per gli acquirenti verificati**: riconosce milioni di clienti fidelizzati e consente pagamenti senza soluzione di continuità in pochi secondi.
* **Aumenta i ricavi**: migliora i tassi di conversione e autorizzazione con un numero maggiore di acquisti completati.
* **Accelera l&#39;estrazione**: semplifica il processo di estrazione con un&#39;esperienza di accesso sicura e senza password.

Quando [!DNL Fastlane] è abilitato, per impostazione predefinita il sistema disabilita l&#39;opzione [!UICONTROL Credit Card Fields].

>[!NOTE]
>
> Nelle istanze sandbox, le transazioni Fastlane non mostrano l’indirizzo di spedizione nella vista Attività transazione.

Per ulteriori informazioni, consulta l&#39;argomento [Fastlane by PayPal](https://www.paypal.com/us/fastlane){target=_blank}.

### Pulsante [!DNL Apple Pay]

Con [!DNL Apple Pay], i commercianti possono fornire un&#39;esperienza di pagamento sicura e semplificata (fino a 99 domini per account commerciante), che può aumentare le conversioni.

* **Safari (macOS e iOS)**: il pulsante [!DNL Apple Pay] riempie automaticamente i dettagli di pagamento, contatto e spedizione memorizzati direttamente dal dispositivo Apple del cliente, sia all&#39;inizio del pagamento (express) che nella pagina di pagamento finale.
* **Chrome, Firefox e Microsoft Edge** — gli acquirenti possono utilizzare [!DNL Apple Pay] sia durante il **pagamento rapido** che al **passaggio di pagamento finale**. Sul desktop, viene visualizzato un **codice QR** in modo che l&#39;acquirente completi il pagamento nel foglio paga di Apple su un **iPhone** (iOS 18 o versione successiva) utilizzando l&#39;app Fotocamera per aprire il flusso del wallet.

Consulta [Novità di Wallet e [!DNL Apple Pay]](https://developer.apple.com/videos/play/wwdc2024/10108/?time=35){target=_blank} (Apple Developer, WWDC24) per una panoramica di Apple di questo flusso.

![Pulsante Apple Pay nel minicart](assets/applepay-button.png){width="500" zoomable="yes"}

Quando è abilitato, il pulsante [!DNL Apple Pay] è visibile dalla pagina del prodotto, dal mini-carrello, dal carrello e dalle visualizzazioni per il pagamento. È possibile configurare [!DNL Apple Pay] nella configurazione dell&#39;archivio o nella Home dell&#39;estensione.

I clienti possono **applicare o rimuovere il codice** di una regola del prezzo del carrello singolo durante l&#39;estrazione rapida di [!DNL Apple Pay].

>[!NOTE]
>
> Il certificato di verifica del dominio Apple Pay è già incluso nel codice [!DNL Payment Services]. Verificare che il percorso `/.well-known/apple-developer-merchantid-domain-association` restituisca un codice di risposta 200. Consulta la [documentazione per gli sviluppatori di PayPal per l&#39;integrazione con Apple Pay](https://developer.paypal.com/v5/apple-pay/integrate#download-and-host-sandbox-domain-association-file).

per ulteriori informazioni sul certificato **Apple Pay Domain verification**.

Per ulteriori informazioni, vedere [Impostazioni](configure-admin.md#apple-pay).

#### Limitazioni per [!DNL Apple Pay] express

**Codici promozionali nel foglio paga [!DNL Apple Pay]**

* I codici promozionali immessi nel foglio paga [!DNL Apple Pay] si applicano solo al flusso rapido. Non vengono applicati quando [!DNL Apple Pay] è selezionato nella pagina di estrazione standard.
* È possibile applicare solo **un** codice promozionale per [!DNL Apple Pay] foglio paga.
* Nessuna pagina di revisione [!DNL Apple Pay]. L&#39;acquirente completa l&#39;acquisto direttamente dal foglio paga.
* Se l&#39;acquirente chiude e riapre il foglio paga [!DNL Apple Pay], il codice promozionale immesso in precedenza non viene memorizzato. Solo l&#39;importo dello sconto rimane visualizzato nei totali.

**Browser non Safari**

* I pulsanti [!DNL Apple Pay] non vengono riprodotti sui dispositivi Android nel flusso di pagamento rapido o standard.
* Per **prodotti virtuali**, il foglio paga [!DNL Apple Pay] richiede ancora un indirizzo di spedizione. L’indirizzo viene utilizzato come stima ottimale dell’indirizzo di fatturazione per calcolare i totali, perché Apple non fornisce l’indirizzo di fatturazione fino a quando l’acquirente non autorizza il pagamento.

### Pulsante [!DNL Google Pay]

Integrando [!DNL Google Pay] nell&#39;esperienza di pagamento, gli esercenti possono raccogliere le informazioni salvate relative al pagamento, ai contatti e alla spedizione dall&#39;account Google dell&#39;acquirente, offrendo un&#39;operazione di pagamento semplice e conveniente tra i browser e le app supportate.

[!DNL Google Pay] è disponibile solo in alcuni paesi o aree geografiche e su alcuni dispositivi. Per ulteriori informazioni, consulta la [[!DNL Google Pay] documentazione](https://developer.paypal.com/v5/google-pay/integrate#link-googlepayintegration).

![Pulsante Google Pay nell&#39;estrazione](assets/google-pay-button.png){width="500" zoomable="yes"}

Quando è abilitato, il pulsante [!DNL Google Pay] è visibile dalla pagina del prodotto, dal mini-carrello, dal carrello e dalle visualizzazioni per il pagamento. Per ulteriori informazioni, vedere [Impostazioni](configure-admin.md).

L&#39;estrazione di [!DNL Google Pay] **express** può mostrare **metodi di spedizione nel foglio di Google Pay**, supportare un passaggio facoltativo di **revisione** (configurare **[Ignora revisione](configure-admin.md#google-pay)**) e includere un campo **codice promozionale** durante l&#39;estrazione.

>[!NOTE]
>
> L&#39;API [!DNL Google Pay] può essere utilizzata solo su siti Web in un contesto sicuro. Consulta la [documentazione sulla risoluzione dei problemi](https://developers.google.com/pay/api/web/support/troubleshooting) per ulteriori informazioni.

#### Limitazioni per [!DNL Google Pay] express

**Spedizione nel foglio paga**

* Il comportamento **shipping-in-sheet** (callback di spedizione lato client) è disponibile solo quando **[!UICONTROL Skip Review]** è impostato su `Yes` nella [configurazione Google Pay](configure-admin.md#google-pay).

**Codici promozionali nel foglio paga [!DNL Google Pay]**

* I codici promozionali immessi nel foglio paga [!DNL Google Pay] si applicano solo al flusso rapido. Non vengono applicati quando [!DNL Google Pay] è selezionato nella pagina di estrazione standard.
* È possibile applicare solo **un** codice promozionale per [!DNL Google Pay] foglio paga, anche se lo store consente più coupon per ordine. (I coupon multipli rimangono supportati nel carrello standard e nel pagamento.)
* I codici promozionali non possono essere applicati ai prodotti gift card.
* Il campo del codice promozionale **non è supportato sui dispositivi Android**.
* I codici aggiunti nel foglio paga [!DNL Google Pay] possono essere rimossi solo dal foglio paga, non dalla pagina del carrello di Commerce.
* In Adobe Commerce 2.4.4-2.4.6, la riga di sconto nel foglio paga di [!DNL Google Pay] potrebbe non mostrare alcun valore a causa di una limitazione della piattaforma.
* In Adobe Commerce 2.4.7, il valore dello sconto potrebbe non essere visualizzato nel foglio paga [!DNL Google Pay] per alcuni prodotti (principalmente prodotti scaricabili) a causa di una limitazione della piattaforma nella risposta di GraphQL.
* Se viene applicata una regola [del prezzo del carrello](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart) automatica (ad esempio, &quot;$50 di sconto quando si spendono più di $200&quot;), questa viene combinata con qualsiasi codice applicato dall&#39;acquirente nel foglio paga. I totali visualizzati nel foglio paga [!DNL Google Pay] potrebbero essere diversi dal riepilogo dell&#39;ordine.

### [!DNL PayPal Payment Buttons]

Con [!DNL PayPal payment buttons], gli acquirenti possono effettuare il check-out utilizzando un metodo di pagamento salvato o un&#39;altra opzione offerta da PayPal. PayPal può salvare i propri indirizzi di spedizione e fatturazione e i dettagli di pagamento per gli acquisti futuri.

![Pulsante PayPal](assets/paypal-button.png){width="350" zoomable="yes"}

È possibile configurare [!UICONTROL PayPal payment buttons] nella configurazione dell&#39;archivio o nella home di [!DNL Payment Services].

Scopri la disponibilità dei metodi di pagamento per paese nella [documentazione sui metodi di pagamento](https://developer.paypal.com/payment-methods) di PayPal.

#### Pulsante [!DNL PayPal]

I clienti possono utilizzare il pulsante PayPal per effettuare il check-out in tutta tranquillità

Il pulsante [!DNL PayPal] è visibile dalla pagina del prodotto, dal mini-carrello, dal carrello e dalle visualizzazioni per il pagamento.

#### Pagina di revisione PayPal Express

In [!DNL Payment Services] 2.17.0 o versione successiva, i commercianti possono configurare una pagina di revisione opzionale per PayPal Express Checkout. Questa pagina è separata dal modale di pagamento PayPal e consente agli acquirenti di rivedere il totale dell&#39;ordine finale e i termini e le condizioni applicabili prima di effettuare un ordine.

Per controllare questo passaggio, usa **[!UICONTROL Skip Review]** nella [configurazione dei pulsanti di pagamento PayPal](configure-admin.md#paypal-payment-buttons):

* `No` - L&#39;acquirente ritorna alla pagina di revisione dell&#39;esercente dopo aver completato il modale di pagamento PayPal e conferma l&#39;ordine prima di effettuarlo.
* `Yes` - La pagina di revisione del commerciante è stata saltata.

L&#39;impostazione della pagina di revisione non sostituisce la responsabilità dell&#39;esercente di soddisfare i requisiti normativi applicabili. L&#39;impostazione esistente [Pagina di revisione di Google Pay](configure-admin.md#google-pay) è configurata separatamente.

#### Pulsante [!DNL Venmo]

I clienti possono effettuare il check-out utilizzando il pulsante [Venmo](https://venmo.com/), che è visibile dalla pagina del prodotto, dal mini-carrello, dal carrello e dalle viste di pagamento.

#### Pulsante di addebito o carta di credito PayPal

I clienti possono effettuare il check-out utilizzando il pulsante PayPal Debit o carta di credito.

Il pulsante PayPal Debit o carta di credito è visibile dalla pagina di pagamento.

Questa opzione può essere utilizzata per presentare un&#39;opzione di pagamento con carta di debito o di credito agli acquirenti con un pulsante ospitato da PayPal come alternativa all&#39;integrazione con carta di credito.

#### Pulsante [!DNL Pay Later]

Offri ai tuoi clienti pagamenti a breve termine senza interessi e altre opzioni di finanziamento in modo che possano acquistare subito e pagare in seguito con il pulsante [!DNL Pay Later].

Il pulsante [!DNL Pay Later] è visibile dalla pagina del prodotto, dal mini-carrello, dal carrello e dalle visualizzazioni per il pagamento.

Consulta le informazioni sulle [offerte Pay Later](https://developer.paypal.com/pay-later/overview#us) nella documentazione per gli sviluppatori di PayPal. Utilizza il menu a discesa **Paese** per selezionare un&#39;area di interesse.

Scopri come disabilitare o abilitare i messaggi [!DNL Pay Later] aggiornando la configurazione di [Impostazioni](configure-admin.md#paypal-payment-buttons).

##### Facoltativo. Configurare la messaggistica a pagamento posticipato

**Configura messaggi** per [Paga più tardi](configure-admin.md#paypal-payment-buttons) consente ai commercianti di modificare gli stili predefiniti per questa opzione di pagamento. Se si imposta **[!UICONTROL Display Pay Later Message]** su `Yes` nella configurazione di [Impostazioni](configure-admin.md#paypal-payment-buttons), verrà visualizzato un pulsante modale **[!UICONTROL Configure Messaging]** che consente di impostare gli stili per **[!UICONTROL PayPal Pay Later messaging]**.

![Messaggistica posticipata](assets/pay-later-messaging.png){width="500" zoomable="yes"}

### Callback di spedizione lato server per i pulsanti di pagamento PayPal

I metodi di pagamento PayPal, PayLater e Venmo utilizzano un [callback di spedizione lato server](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) che consente a PayPal di comunicare direttamente con l&#39;istanza Commerce per recuperare le opzioni di spedizione e calcolare i totali in tempo reale.

Poiché le spese e le tasse di spedizione vengono calcolate dinamicamente tramite callback, l&#39;acquirente visualizza le opzioni di spedizione aggiornate e i totali direttamente nel modale di pagamento PayPal o Venmo. Per PayPal Express Checkout, la [pagina di revisione dell&#39;esercente](#paypal-express-review-page) facoltativa è un passaggio separato dopo il modale di pagamento PayPal, controllato da **[!UICONTROL Skip Review]**.

>[!NOTE]
>
>L’endpoint di callback deve essere disponibile al pubblico e rispondere entro 5 secondi. Se il tempo di risposta supera questo limite, PayPal visualizza un messaggio di errore nel pop-up. Per informazioni sul test locale di questi metodi di pagamento, vedere [Test sugli ambienti di sviluppo locali](test-validate.md#test-on-local-development-environments).

### Utilizza solo i pulsanti di pagamento PayPal

Per attivare rapidamente la modalità di produzione del tuo Negozio, puoi configurare _solo_ pulsanti di pagamento PayPal (Venmo, PayPal e così via.), invece di utilizzare anche l&#39;opzione di pagamento con carta di credito PayPal.

Questo consente di:

* Fornisci varie opzioni di pagamento, tra cui i pulsanti Venmo e PayPal, con l&#39;opzione di disabilitare i campi della carta ospitata PayPal e utilizzare un provider di carta di credito esistente.
* Utilizza il provider di carte di credito esistente per i pagamenti con carta di credito, utilizzando anche le altre opzioni di pagamento di PayPal.
* Utilizza i pulsanti di pagamento di PayPal nelle aree in cui PayPal non supporta le carte di credito come opzione di pagamento.

Per **acquisire pagamenti con _solo_ pulsanti di pagamento PayPal (_non_ l&#39;opzione di pagamento con carta di credito PayPal)**:

1. Assicurati che l&#39;archivio sia [in modalità di produzione](configure-admin.md#general-configuration).
1. [Configura i pulsanti di pagamento PayPal desiderati](configure-admin.md#paypal-payment-buttons) in Impostazioni.
1. Disattiva _l&#39;opzione **[[!UICONTROL Show PayPal Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;nella sezione&#x200B;_[!UICONTROL Payment buttons]_._

Per **acquisire i pagamenti con il provider di carte di credito esistente _e_ i pulsanti di pagamento PayPal**:

1. Assicurati che l&#39;archivio sia [in modalità di produzione](configure-admin.md#general-configuration).
1. [Configura i pulsanti di pagamento PayPal desiderati](configure-admin.md#paypal-payment-buttons).
1. Disattiva _l&#39;opzione **[[!UICONTROL PayPal Show Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;nella sezione&#x200B;_[!UICONTROL Payment buttons]_._
1. Disattiva _l&#39;opzione **[[!UICONTROL Show on checkout page]](configure-admin.md#credit-card-fields)**&#x200B;nella sezione&#x200B;_[!UICONTROL Credit card fields]_ e utilizza l&#39;account [provider di carte di credito esistente](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/payments/payments#payments)._

## Metodi di pagamento locali

I metodi di pagamento locali (LPM, Local Payment Methods) forniscono supporto per metodi di pagamento locali e specifici per regione, come i bonifici bancari e le soluzioni di pagamento localizzato, insieme alle opzioni esistenti basate su carta. I commercianti possono abilitare o disabilitare i moduli LPM disponibili direttamente nella configurazione di Commerce. I moduli LPM estendono le funzionalità di pagamento di Adobe, supportano le esigenze del mercato europeo, migliorano la localizzazione del pagamento e contribuiscono ad aumentare la conversione, l’adozione da parte degli esercenti e la soddisfazione degli acquirenti.

I moduli LPM disponibili includono:

| Metodo di pagamento | Paesi | Valuta |
|----------------|-----------|----------|
| Bancontact | Belgio | EUR |
| SFUMATURA | Polonia | PIAN |
| eps | Austria | EUR |
| iDEAL | Paesi Bassi | EUR |
| MyBank | Italia | EUR |
| Przelewy24 | Polonia | EUR, PLN |

Gli LPM vengono visualizzati ai clienti in base al loro indirizzo di fatturazione e alla valuta di base del sito Web. Un metodo di pagamento viene visualizzato solo quando entrambe le condizioni corrispondono ai requisiti del metodo di pagamento.

Per ulteriori informazioni, vedere [Configurazione dei metodi di pagamento locali](configure-admin.md#local-payment-methods).

## Pulsanti di pagamento rapido

Per favorire un’esperienza di pagamento più rapida, all’inizio del flusso di pagamento sono disponibili opzioni di pagamento rapido. I clienti possono completare l&#39;acquisto utilizzando PayPal, PayPal Pay Later, Venmo, Apple Pay o Google Pay.

Una volta abilitati, i pulsanti di pagamento rapido vengono visualizzati all&#39;inizio del processo di pagamento, fornendo un percorso di acquisto più veloce per i clienti che preferiscono i metodi di pagamento del portafoglio digitale.

Per abilitare i pulsanti di pagamento rapido, configura singolarmente ogni metodo di pagamento:

* **PayPal e paga più tardi**: abilita **[!UICONTROL Show buttons at start of checkout]** nelle impostazioni dei [pulsanti di pagamento PayPal](configure-admin.md#paypal-payment-buttons).

* **Apple Pay**: abilita **[!UICONTROL Show Apple Pay at start of checkout]** nelle impostazioni [Apple Pay](configure-admin.md#apple-pay).

* **Google Pay**: abilita **[!UICONTROL Show Google Pay at start of checkout]** nelle impostazioni [Google Pay](configure-admin.md#google-pay).

>[!NOTE]
>
>La disponibilità del metodo di pagamento dipende dall&#39;ubicazione dell&#39;acquirente. Per simulare diverse aree geografiche per il test sandbox, utilizza la configurazione [Paese dell&#39;acquirente](sandbox.md#buyers-country). Ad esempio, Venmo è disponibile solo negli Stati Uniti. Pay Later (Paga più tardi) è disponibile negli Stati Uniti e nel Regno Unito.

## Opzioni di pagamento

Per trovare la modalità di pagamento preferita dai tuoi acquirenti, configura l&#39;esperienza di pagamento di Adobe Commerce con [!DNL Payment Services]. Caratteristiche quali il vaulting con carta di credito [1&rbrace; e lo svuotamento automatico dell&#39;ordine garantiscono ai clienti una transazione semplice e senza problemi.](vaulting.md)

Con Adobe Commerce e Magento Open Source [!DNL Payment Services], sono disponibili più esperienze di pagamento. Esistono comportamenti diversi per ogni metodo di pagamento a seconda della posizione in cui sei nel processo di pagamento:

* Pagina prodotto: la pagina di prodotto di un elemento

* Mini carrello: disponibile facendo clic sull&#39;icona del carrello quando un prodotto è stato aggiunto al carrello

* Carrello acquisti: disponibile facendo clic su Visualizza e modifica il carrello dal mini-carrello

* Vista Pagamento: disponibile facendo clic su Procedi al pagamento dal mini-carrello o dal carrello

### Ricalcolo ordine

Quando un cliente accede al flusso di pagamento PayPal dal mini-carrello, dal carrello o dalla pagina del prodotto, può controllare l&#39;indirizzo di spedizione selezionato nel modale di pagamento PayPal. Dopo che il cliente ha selezionato il metodo di spedizione, l&#39;importo dell&#39;ordine viene ricalcolato e il cliente può visualizzare le spese di spedizione e le imposte. Per PayPal Express Checkout, la [pagina di revisione dell&#39;esercente](#paypal-express-review-page) opzionale consente al cliente di esaminare il totale finale e i termini e le condizioni applicabili prima di effettuare l&#39;ordine.

Quando un cliente accede al flusso di pagamento dalla pagina di pagamento, il sistema è già a conoscenza dell&#39;indirizzo di spedizione e dell&#39;importo calcolato finale e i totali sono rappresentati in modo appropriato.

Le esenzioni fiscali, le spese di spedizione e l&#39;IVA possono variare notevolmente da un&#39;ubicazione all&#39;altra. Dopo che [!DNL Payment Services] ha ricevuto l&#39;indirizzo e la tariffa di spedizione, ricalcola rapidamente tutti i costi applicabili e li visualizza in modo appropriato durante le ultime fasi del pagamento.

Scopri la disponibilità dei metodi di pagamento per paese nella documentazione relativa ai metodi di pagamento di [PayPal](https://developer.paypal.com/payment-methods){target=_blank}.
