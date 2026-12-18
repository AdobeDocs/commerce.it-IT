---
title: Note sulla versione di [!DNL Adobe Commerce as a Cloud Service]
description: Scopri tutte le funzionalità e i miglioramenti più recenti di [!DNL Adobe Commerce as a Cloud Service].
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="Solo SaaS" type="Positive" url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce as a Cloud Service e Adobe Commerce Optimizer (infrastruttura SaaS gestita da Adobe)."
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# Note sulla versione

Le seguenti note sulla versione contengono aggiornamenti a [!DNL Adobe Commerce as a Cloud Service].

>[!NOTE]
>
>Se utilizzi Adobe Commerce on-premise o Adobe Commerce sull&#39;infrastruttura cloud, consulta le [note sulla versione di Adobe Commerce](https://experienceleague.adobe.com/it/docs/commerce-operations/release/notes/overview).

## Modifiche all’interfaccia di amministrazione

L&#39;amministratore [!DNL Adobe Commerce as a Cloud Service] ora funziona come gli altri prodotti Adobe già in uso, con gli stessi strumenti di navigazione superiore, lo stesso selettore prodotto e lo stesso commutatore organizzazione. Effettua l’accesso una volta per spostarti facilmente tra i prodotti e le istanze di Commerce, senza dover effettuare accessi separati per Commerce Cloud Manager e ogni istanza. Un selettore di istanza e la navigazione Commerce ricercabile ti aiutano a trovare dove devi andare più velocemente.

Ogni esperienza di amministrazione ha un proprio URL. I collegamenti delle istanze in Commerce Cloud Manager aprono la nuova esperienza di amministrazione di Commerce per impostazione predefinita, utilizzando **[!UICONTROL Admin URL (Unified Shell UI)]**. L’interfaccia classica rimane supportata, quindi puoi continuare a utilizzare flussi di lavoro familiari durante l’adattamento alla nuova esperienza. Per utilizzare l&#39;interfaccia classica, aprire il pannello dei dettagli dell&#39;istanza e selezionare **[!UICONTROL Admin URL (Classic UI)]**. Gli URL amministratore e i segnalibri esistenti continuano ad aprire l’interfaccia classica.

Ulteriori informazioni sono disponibili in [Amministratore Commerce in Adobe Unified Experience](https://experienceleague.adobe.com/it/docs/commerce-admin/start/admin/admin-unified-experience).

## Gennaio 2027 - #1 sulla versione {#latest}

[!BADGE Sandbox]{type=Caution tooltip="Gli elementi elencati sono attualmente disponibili solo negli ambienti Sandbox. Adobe rende disponibili le nuove versioni negli ambienti Sandbox per fornire il tempo di testare le modifiche imminenti prima che la versione sia disponibile negli ambienti di produzione."}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

I seguenti elementi sono stati rilasciati negli ambienti Sandbox il 5 gennaio 2027.

>[!BEGINSHADEBOX]


### Aggiungi le chiavi pubbliche per le visualizzazioni del catalogo privato

La nuova pagina **[!UICONTROL Public Access Keys]** consente di aggiungere la propria chiave pubblica e di assegnarla a una visualizzazione catalogo, in modo da poter utilizzare una coppia di chiavi RSA che si genera e si gestisce all&#39;esterno di Commerce per accedere a [visualizzazioni catalogo privato](https://experienceleague.adobe.com/it/docs/commerce/optimizer/setup/restricted-access-keys). <!-- COMOPT-2946 -->

### Consenti prodotti esauriti negli elenchi dei desideri

La nuova impostazione **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** consente agli acquirenti di salvare i prodotti esauriti nelle liste dei desideri senza mostrare i prodotti esauriti altrove nel negozio. <!-- ACCS-2409 -->

Per abilitare questa impostazione, passare a [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options] e impostare **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** su **Sì**.

### Annulla gli articoli ordine selezionati dalla vetrina

La nuova mutazione GraphQL `cancelOrderItems` consente ai clienti che hanno effettuato l&#39;accesso di annullare gli elementi selezionati in base ai propri ordini: <!-- ACCS-2447 -->

Questa mutazione richiede di abilitare [l&#39;annullamento dell&#39;ordine](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow) per l&#39;archivio.

### Crea fatture non pagate e registra i pagamenti esterni

È ora possibile creare una fattura nello stato **In sospeso** senza acquisire il pagamento, quindi registrare il pagamento dopo averlo raccolto fuori da Commerce. <!-- ACCS-2227 -->

* Per creare una fattura non pagata, impostare `deferred_payment` su `true` in una richiesta `POST /V1/order/:orderId/invoice`. Questa impostazione sostituisce `capture: true`.

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* Dopo aver incassato il pagamento, invia una richiesta `POST /V1/invoices/:invoiceId/capture` senza un importo. Commerce registra il pagamento per l&#39;intero importo della fattura e aggiorna i totali della fattura, dell&#39;ordine e del pagamento senza contattare un provider di pagamenti.

### Identificare l’utente amministratore in base agli eventi

Le sottoscrizioni agli eventi possono ora includere il nome utente e l’e-mail dell’utente amministratore che ha apportato una modifica. Utilizza `context_admin_user.get_username` e `context_admin_user.get_email` come [origini campo di contesto](https://developer.adobe.com/commerce/extensibility/events/context-fields), ad esempio nelle sottoscrizioni `observer.sales_order_save_after` e `observer.sales_order_status_history_save_after`. <!-- ACCS-1889 -->

### Recuperare le catene di modifica degli ordini tramite GraphQL

La query GraphQL `customer.order_chains` restituisce le catene di modifica degli ordini di un cliente. Una catena è un ordine originale e ogni ordine modificato da esso. <!-- ACCS-2226 -->

`OrderChain` contiene quanto segue:

* `anchor_number`, `order_count` e `order_numbers` identificano l&#39;ordine originale ed elencano gli ordini nella catena.
* `items` consolida gli articoli linea in ogni ordine della catena, con le quantità ordinate, fatturate, spedite e rimborsate. <!-- ACCS-2248 -->
* `current_order_number` e `current_order` restituiscono l&#39;ordine più recente della catena, `original_order` restituisce l&#39;ordine originale e `orders` restituisce ogni ordine della catena, prima il più vecchio. <!-- ACCS-2318 -->
* `totals` restituisce i totali delle vendite aggregati in ogni ordine della catena. <!-- ACCS-2226 -->

Per gli utenti aziendali B2B, `order_chains` e `chain_totals` seguono le stesse regole di visibilità degli ordini aziendali della query `customer.orders`. <!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>Questa funzione è disabilitata per impostazione predefinita. Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

### Salva l&#39;altro motivo di restituzione tramite REST

Gli endpoint REST `POST /V1/returns` e `PUT /V1/returns/:id` ora accettano e restituiscono `reason_other` per gli elementi restituiti. In questo campo viene memorizzato il testo che spiega il ritorno quando il motivo dell&#39;elemento è **Altro**. <!-- ACCS-2348 -->

### Inviare gli acquirenti alla pagina di accesso corretta dagli agenti di IA

[!DNL Commerce Shopper MCP Server] ora riceve l&#39;URL di accesso di ogni visualizzazione dello store, pertanto gli agenti di IA inviano gli acquirenti alla pagina di accesso del sito Web in cui esiste il loro account. Vedere [Configurare le impostazioni della vetrina](/help/shopper-mcp/authentication.md#storefront-settings). <!-- AGENTCOM-2780 -->

### Impostare le quantità definite dall&#39;utente per le opzioni della casella di controllo e del bundle a selezione multipla

In [!DNL Commerce Admin], è ora possibile selezionare **[!UICONTROL User Defined]** per le selezioni nelle opzioni bundle **[!UICONTROL Checkbox]** e **[!UICONTROL Multiple Select]**. Gli acquirenti possono quindi impostare la quantità di ciascun prodotto selezionato quando aggiungono il bundle al carrello con la mutazione GraphQL `addProductsToCart`. <!-- ACCS-2500 -->

>[!IMPORTANT]
>
>Questa funzione è disabilitata per impostazione predefinita. Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

### Mostra gli attributi personalizzati della nota di credito nelle griglie di amministrazione

[!DNL Admin UI SDK] app possono ora utilizzare [colonne griglia attributi personalizzati nota di credito](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns) per visualizzare gli attributi personalizzati della nota di credito nella griglia della nota di credito. <!-- ACCS-2157 -->

Il filtraggio di queste colonne richiede il filtraggio degli attributi personalizzati della nota di credito, che è disabilitato per impostazione predefinita. Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

### Iscriviti agli eventi di abbonamento alle newsletter

È ora possibile iscriversi all&#39;evento `observer.newsletter_subscriber_save_after` per ricevere le modifiche degli abbonati alle newsletter. Il payload dell&#39;evento include `subscriber_id`, `store_id`, `customer_id`, `subscriber_email`, `subscriber_status` e `change_status_at`. <!-- ACCS-2186 -->

I valori riservati nei payload degli eventi, come password e token, sono [mascherati](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads) allo stesso modo di [!DNL Adobe Commerce] nell&#39;infrastruttura cloud e on-premise.

### Cambia la valuta del carrello per gli ordini amministratore

Il nuovo endpoint REST di amministrazione di `PUT /V1/carts/:cartId/currency` passa un carrello a un&#39;altra valuta consentita per il relativo archivio, come il selettore di valuta nella pagina di amministrazione di **[!UICONTROL Create New Order]**. <!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### Aggiorna attributi personalizzati articolo ordine

Il nuovo endpoint REST `POST /V1/orders/items/:itemId/customAttributes` aggiunge, aggiorna o rimuove attributi personalizzati su un elemento dell&#39;ordine esistente. <!-- ACCS-2304 -->

* Inviare gli attributi in un array `customAttributes`. Gli attributi corrispondono a `attribute_code` e gli attributi che non sono presenti nella richiesta vengono mantenuti.
* Invia un valore vuoto per rimuovere un attributo.

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* Il tipo di GraphQL `ProductReview` ora include `product_sku`, `product_name` e `product_url_key`. <!-- ACCS-2291 -->

* Le mutazioni di GraphQL `subscribeProductAlertStock` e `subscribeProductAlertPrice` ora restituiscono un errore quando gli avvisi di back-in-stock o di prezzo sono disabilitati per l&#39;archivio. <!-- ACCS-2450 -->

* Sono state migliorate le prestazioni delle query ordine di GraphQL, ad esempio `customer.orders` e `guestOrder`, che restituiscono molti ordini o elementi. <!-- ACCS-2531 -->

* È stato risolto un problema relativo al salvataggio di nomi di visualizzazioni di siti Web, store e store contenenti caratteri speciali. <!-- ACCS-2558 -->

* L’aggiunta di un prodotto a un carrello tramite l’API REST ora non riesce se il prodotto non è assegnato ad alcun sito web.

* È stato risolto un problema a causa del quale la modifica della categoria principale di un archivio restituiva un errore. <!-- PR #2196 (no ticket) -->

* È stato risolto un problema che impediva il salvataggio di un prodotto bundle con molte opzioni e selezioni. <!-- ACCS-2553 -->

* È stato risolto un problema che causava l’eliminazione di un prodotto configurabile e poteva causare il blocco del pagamento da parte dei carrelli con elementi nascosti e quantità e totali non corretti. <!-- ACCS-2585, AC-20513 -->

* È stata migliorata l&#39;eliminazione di un prodotto incluso nei preventivi negoziabili. <!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Dicembre 2026 - #2 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione l’8 dicembre 2026.

>[!BEGINSHADEBOX]

### Allega file PDF alle e-mail personalizzate

L&#39;endpoint REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) accetta ora un array `attachments` facoltativo che consente di inviare file, ad esempio un&#39;etichetta di ritorno, con un&#39;e-mail. <!-- ACCS-2224 -->

1. Carica il file con gli [endpoint di caricamento predefiniti](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads), impostando `mediaResourceType` su `CUSTOM_EMAIL_ATTACHMENT`.
1. Invia `key` restituito dal caricamento nell&#39;array `attachments`, con un elemento `filename` facoltativo da mostrare al destinatario.

### Annulla gli articoli ordine selezionati

Il nuovo endpoint REST [`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) annulla gli elementi dell&#39;ordine selezionati senza influire sul resto dell&#39;ordine. <!-- ACCS-2379, ACCS-2380 -->

L&#39;annullamento degli elementi selezionati non comporta l&#39;annullamento di pagamenti o l&#39;attivazione di webhook di annullamento dell&#39;intero ordine.

### Identificare gli elementi del carrello non salvati nei webhook

I webhook non elaborati dell&#39;agente di raccolta [totali](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items) e della [raccolta imposte](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) utilizzano ora le chiavi della riga del carrello aggiunte nei [webhook Adobe Commerce 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes), in modo che le app possano funzionare con gli elementi del carrello prima che vengano salvati:

* I payload totali del webhook dell&#39;agente di raccolta (sconti, tariffe personalizzate e prezzi degli articoli) includono `line_key` e `parent_line_key` di ogni elemento del carrello.
* Le righe prodotto in `oopQuote.items` del payload del webhook di raccolta imposte includono `line_key` dell&#39;elemento del carrello corrispondente. <!-- CEXT-7102, ACCS-2275 -->
* Nelle risposte al prezzo dell&#39;articolo e allo sconto, fare riferimento a un articolo non salvato dal relativo `line_key`. Utilizzare `line_key` invece di `item_id` in una voce `price_updates` o le chiavi di riga elenco in `discount_item_id_array`.
* Gli elementi del carrello nei payload del webhook dell&#39;agente di raccolta dei totali fuori processo ora includono `is_virtual`, che include elementi non salvati. <!-- ACCS-2383 -->

### Contrassegna le tariffe di spedizione come non disponibili

Una risposta del webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` può ora includere un `error_message` per una tariffa. La vetrina mostra il gestore con il messaggio e `available: false`. Le altre tariffe del vettore rimangono disponibili. Per nascondere una tariffa senza un messaggio, continuare a utilizzare `remove: true`. <!-- ACCS-2359 -->

### Rimborso dei pagamenti fuori processo online

I metodi di pagamento fuori elaborazione ora possono visualizzare il pulsante **[!UICONTROL Refund Online]** quando si crea una nota di credito da una fattura. Per visualizzarlo per un metodo di pagamento, aggiungi `{"key": "allow_online_refunds", "value": "true"}` al `custom_config` del metodo di pagamento. <!-- ACCS-2200 -->

Il nuovo webhook `plugin.magento.out_of_process_payment_methods.api.refund_request.execute` sincrono invia i dettagli del rimborso all&#39;app di pagamento prima che Commerce salvi la nota di credito, specificando se il rimborso è online o offline. L&#39;app può rifiutare il rimborso o restituire un `comment` aggiunto da Commerce alla nota di credito come commento interno. Consulta [Rimborsi per pagamenti fuori elaborazione](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds).

### Recuperare i prodotti confrontati per la creazione di ordini amministratore

I nuovi [endpoint REST per amministratori](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists) restituiscono i prodotti confrontati di un cliente, pertanto una pagina Crea ordine personalizzata creata con [!DNL Admin UI SDK] può aggiungerli al carrello.

* `GET /V1/customers/:customerId/compare-list/items` restituisce i prodotti nell&#39;elenco di confronto del cliente. <!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items` restituisce i prodotti confrontati di recente del cliente. <!-- ACCS-2332 -->

Le mutazioni GraphQL `createCompareList`, `addProductsToCompareList` e `assignCompareListToCustomer` registrano ora i prodotti confrontati di recente per i clienti connessi, pertanto questi prodotti vengono visualizzati anche nell&#39;ordine di creazione dell&#39;amministratore. <!-- ACCS-2333 -->

Questa funzionalità richiede l&#39;attivazione di [report](https://experienceleague.adobe.com/it/docs/commerce-admin/config/general/reports). Passa a [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options] e controlla le seguenti impostazioni:

* Imposta **[!UICONTROL Enable Reports]** su **[!UICONTROL Yes]**
* Imposta **[!UICONTROL Enable "Add Product To Compare List" Report]** su **[!UICONTROL Yes]**

### Imposta date di scadenza per i singoli coupon

Le regole di prezzo del carrello che utilizzano un coupon specifico ora possono impostare una [data di scadenza per ogni codice coupon](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates). <!-- CCSAAS-5883 -->

Per utilizzare le date di scadenza del coupon, attivare **[!UICONTROL Use individual coupon expiration dates]** nella regola prezzo carrello. Questa opzione è disponibile per le regole [!UICONTROL Specific Coupon] che non generano automaticamente i codici coupon.

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* L&#39;API REST dell&#39;indirizzo della società ora restituisce `is_default` nelle risposte `GET` e lo accetta quando crei o aggiorni un indirizzo. <!-- USF-4552 -->

* La mutazione GraphQL `addProductsToRequisitionList` ora conferma che l&#39;elenco delle richieste di acquisto appartiene al cliente prima di aggiungere prodotti. <!-- CCSAAS-5854 -->

* È stato risolto un problema a causa del quale l’API REST dell’azienda B2B troncava i nomi e gli indirizzi delle aziende restituendo una risposta corretta. I nomi delle società ora supportano fino a 255 caratteri. <!-- CCSAAS-5581 -->

* È stato risolto un problema a causa del quale lo spostamento di una categoria tramite l’API REST restituiva il successo ma non collocava la categoria nella posizione corretta. <!-- ACCS-2203 -->

* È stato risolto un problema a causa del quale gli errori di convalida degli indirizzi, inclusi quelli restituiti dai webhook di convalida degli indirizzi, venivano sostituiti da un messaggio generico di tipo &quot;Impossibile salvare l’indirizzo&quot;. <!-- CEXT-7068 -->

* È stato risolto un problema a causa del quale `company.addresses.items.custom_attributes` restituiva un array vuoto nelle risposte di GraphQL. <!-- USF-4541 -->

* È stato risolto un problema a causa del quale il ruolo Utente predefinito per le società appena create non includeva l&#39;autorizzazione per la visualizzazione degli indirizzi aziendali. <!-- USF-4556 -->

* È stato risolto un problema che impediva ai clienti di accedere dopo che un utente amministratore aveva terminato una sessione di acquisto assistito da venditore. <!-- USF-4160 -->

* È stato risolto un problema a causa del quale i collegamenti dei prodotti nelle e-mail di avviso di back-in-stock e prezzo potevano utilizzare l&#39;URL errato. <!-- ACCS-2347 -->

* È stato risolto un problema che impediva la modifica o l&#39;eliminazione di un webhook in [!DNL Commerce Admin]. <!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Dicembre 2026 - #1 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 2 dicembre 2026.

>[!BEGINSHADEBOX]

### Inviare copie delle e-mail personalizzate

L&#39;endpoint REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) accetta ora array `ccEmails` e `bccEmails` facoltativi per inviare copie di un&#39;e-mail ad altri destinatari. <!-- ACCS-2225 -->

### Assegna origini magazzino tramite REST

I seguenti nuovi endpoint REST per amministratori forniscono [funzioni di assegnazione origine](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination) e disponibilità: <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources` e `PUT /V1/carts/:cartId/nominated-sources` leggono e impostano l&#39;origine inventario nominata per ogni elemento del carrello.
* `GET /V1/inventory/source-availability` restituisce la disponibilità per origine per un archivio.
* `GET /V1/inventory/stock-availability` restituisce la quantità vendibile a livello di magazzino per un negozio.

### Reimposta prezzi articoli carrello personalizzati

È ora possibile rimuovere un [prezzo personalizzato](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) da un elemento del carrello senza eliminare e aggiungere nuovamente l&#39;elemento. Impostare l&#39;attributo di estensione `reset_custom_price` su `true` in una richiesta `PUT /V1/carts/:cartId/items/:itemId`. <!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### Escludi articoli carrello da sconti

È ora possibile escludere singoli elementi del carrello dagli sconti delle regole di prezzo del carrello impostando l&#39;attributo di estensione `apply_discounts` su `false` nelle richieste `POST /V1/carts/:quoteId/items` e `PUT /V1/carts/:cartId/items/:itemId`. <!-- ACCS-2190 -->

### Recupera elenchi di desideri cliente

I seguenti nuovi endpoint REST consentono di recuperare [elenchi di desideri dei clienti](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists): <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists` restituisce gli elenchi dei desideri del cliente.
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items` restituisce gli elementi in una lista dei desideri con le opzioni di prodotto salvate.

### Tariffe doganali imposte

Le tariffe personalizzate restituite dal webhook `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` vengono ora inviate al webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` come elementi con codice `oope_custom_fee_<fee code>`, a scopo fiscale. <!-- ACCS-2274 -->

### Cercare eventi e webhook in Admin

Le pagine **[!UICONTROL Events List]** ([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List]) e **[!UICONTROL Webhooks List]** ([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List]) in [!DNL Commerce Admin] hanno un layout riprogettato e ricercabile. È possibile eseguire ricerche per modulo, evento o nome del webhook, selezionare un elemento per visualizzarne lo schema di payload (nomi e tipi di campi) in un riquadro accanto all&#39;elenco e copiare lo schema come JSON. <!-- CEXT-6999 -->

### Applica impostazioni rubrica società durante la registrazione in vetrina

La mutazione GraphQL [`createCompany`](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings) ora accetta un input `config` facoltativo che applica le impostazioni della rubrica della società (`address_book_enabled` e `custom_shipping_address_enabled`) al momento della creazione della società. <!-- USF-4527 -->

Questa opzione è disabilitata per impostazione predefinita. Per abilitarlo, passare a [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General] e impostare **[!UICONTROL Allow Company Configuration on Storefront Registration]** su **Sì**. Questo campo viene visualizzato solo se **[!UICONTROL Allow Company Registration from the Storefront]** è impostato su **Sì**.

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È disponibile un&#39;impostazione facoltativa per ridurre le chiamate ripetute al webhook `collect_taxes`. Contatta il tuo Customer Success Manager Adobe Commerce per abilitarlo.

* Il payload del webhook `collect_taxes` ora include `is_virtual` per ogni elemento e `parent_code` per gli elementi secondari dei bundle a prezzo dinamico. <!-- CEXT-7035, CEXT-7049 -->

* È stato risolto un problema a causa del quale la mutazione GraphQL `addProductsToCart` poteva restituire il prezzo originale per i nuovi elementi invece dei prezzi degli elementi restituiti dal webhook. <!-- CEXT-7019 -->

* È stato risolto un problema che impediva al webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` di rimuovere le tariffe fornite dai vettori di spedizione fuori processo. <!-- ACCS-2251 -->

* È stato risolto un problema a causa del quale le modifiche apportate al webhook `observer.rma_save_before` non venivano salvate tramite REST quando si utilizzavano attributi personalizzati. <!-- CCSAAS-5728 -->

* È stato risolto un problema a causa del quale l’amministratore restituiva un errore 404 dopo la creazione di un preventivo negoziabile. <!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Novembre 2026 - #2 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 18 novembre 2026.

>[!BEGINSHADEBOX]

### Recensioni prodotto

[Le recensioni dei prodotti](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews) sono ora disponibili per [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-2277, ACCS-432 -->

Le recensioni dei prodotti sono disabilitate per impostazione predefinita. Per abilitare le revisioni, passare a [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews], deselezionare la casella di controllo [!UICONTROL Use System Value] e impostare [!UICONTROL Enabled] su **Sì**.

Utilizzare la query GraphQL [`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) per recuperare le revisioni e la mutazione [`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review) per creare le revisioni.

### Attributi personalizzati

Questa versione introduce diverse nuove funzionalità REST e GraphQL per la gestione degli attributi personalizzati:

* **Note di credito**
  * L&#39;endpoint REST `GET /V1/creditmemos` può ora filtrare le note di credito in base ai valori degli attributi personalizzati. Utilizza il nome del campo `custom_attributes.<code>` nei criteri di ricerca, ad esempio `searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`. <!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >Questa funzione è disabilitata per impostazione predefinita. Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

* **Ordini**
  * Il nuovo endpoint REST `POST /V1/orders/:orderId/customAttributes` aggiunge o aggiorna attributi personalizzati in un ordine esistente. <!-- ACCS-2137 -->
* **Restituisce**
  * Le RMA (Return Merchandise Authorizations) ora supportano attributi personalizzati nella restituzione stessa, oltre agli elementi restituiti. <!-- CEXT-6925 -->
    * Gli endpoint REST di `/V1/returns` salvano e restituiscono `custom_attributes` al ritorno.
    * Il tipo di GraphQL `Return` include un campo `custom_attributes`.
  * Quando un mittente ha un attributo personalizzato `return_address`, Commerce utilizza tale indirizzo anziché l&#39;indirizzo del mittente configurato. È possibile impostare questo attributo tramite gli endpoint REST `/V1/returns` o il webhook `observer.rma_save_before`. <!-- ACCS-2184 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema a causa del quale il salvataggio delle impostazioni di integrazione [!DNL AEM Assets] tramite l&#39;endpoint REST `PUT /V1/system/config` non sincronizzava le immagini del prodotto. <!-- ACCS-2282 -->

* È stato risolto un problema a causa del quale il selettore SKU per regali in una regola di prezzo del carrello regali non si apriva quando erano abilitate più origini inventario. <!-- ACCS-2208 -->

* È stato risolto un problema che impediva agli acquirenti B2B di restituire gli articoli spediti sullo storefront quando i prodotti venivano rimossi dal catalogo condiviso della loro azienda. <!-- ACCS-2283, AC-19727 -->

* È stato risolto un problema a causa del quale i clienti ricevevano un’e-mail aggiuntiva &quot;Sei stato collegato a un’azienda&quot;. <!-- ACCS-2292, ACCS-856 -->

* Le offerte e i modelli di preventivo negoziabili ora includono un campo GraphQL `created_by` che include il nome del venditore e il nome dell&#39;acquirente. <!-- USF-4511 -->

* È stato risolto un problema a causa del quale l&#39;endpoint REST `POST /V1/customers` restituiva un errore 400. <!-- CCSAAS-5786 -->

* Quando si salva un cliente, gli indirizzi non vengono più salvati nuovamente. <!-- CCSAAS-5599 -->

* È stato risolto un problema a causa del quale gli ordini simultanei per lo stesso prodotto con [!UICONTROL Manage Stock] disattivato potevano non riuscire. <!-- CCSAAS-5778, ACP2E-5457 -->

* È stato risolto un problema a causa del quale l&#39;endpoint REST `POST /V1/invoice/:invoiceId/refund` restituiva un errore quando si rimborsava l&#39;intera quantità fatturata rimanente. <!-- CCSAAS-5794, AC-16056 -->

* Migliorate le prestazioni dell&#39;endpoint REST `GET /V1/products`. <!-- CCSAAS-4664 -->

* Le importazioni CSV dei prodotti ora supportano gli URL delle immagini che non terminano con un’estensione del nome file. <!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Novembre 2026 - #1 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 10 novembre 2026.

>[!BEGINSHADEBOX]

### Applicare attributi personalizzati quando si aggiungono prodotti al carrello

È ora possibile applicare attributi personalizzati agli elementi del carrello con la mutazione [`addProductsToCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products) specificando una matrice di coppie chiave/valore nel campo `CartItemInput.custom_attributes`. <!-- ACCS-1980 -->

### Modifica attributi articolo reso

Il nuovo `observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) consente di leggere un ritorno e i relativi elementi prima che venga salvato e quindi di modificare i valori degli attributi. <!-- ACCS-2062 -->

* Il payload include gli elementi restituiti quando il salvataggio crea o modifica elementi, ad esempio quando viene creato un ritorno in [!DNL Commerce Admin], tramite REST o tramite la mutazione GraphQL `requestReturn`.
* Il webhook viene eseguito come parte del salvataggio del ritorno. Se un webhook richiesto ha esito negativo, il risultato non viene salvato.

### Escludi articoli da spedizioni

Il nuovo `plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) ti consente di escludere gli articoli dell&#39;ordine da nuove spedizioni, ad esempio gli articoli evasi da terze parti. <!-- ACCS-2088 -->

### Includi indirizzi di spedizione

I nuovi ordini non virtuali creati tramite gli endpoint REST `POST /V1/orders` e `PUT /V1/orders/create` richiedono ora un [indirizzo di spedizione](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders). Le richieste senza indirizzo di spedizione restituiscono un errore HTTP 400. Questa modifica impedisce agli ordini privi di informazioni di spedizione di causare errori di e-mail degli ordini. <!-- CCSAAS-5351 -->

Per creare un ordine senza un indirizzo di spedizione:

* Impostare `is_virtual` su `1` se l&#39;ordine contiene solo prodotti digitali.
* Ordinare da un carrello utilizzando l&#39;endpoint `PUT /V1/carts/:cartId/order`.

### Recupera [!DNL AEM Assets] immagini categoria

I tipi di GraphQL `CategoryInterface` e `CategoryTree` ora includono un campo [`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images) che restituisce l&#39;immagine della categoria assegnata da [!DNL AEM Assets]. <!-- ACCS-2180 -->

### Recupera saldi credito del negozio cliente

Il nuovo endpoint REST [`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) restituisce il saldo del credito dell&#39;archivio del cliente. Questo endpoint richiede l&#39;autorizzazione [!UICONTROL Manage Store Credit Balances]. <!-- CCSAAS-5274 -->

### Recupera totali righe articolo fattura

Il tipo di GraphQL [`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) ora include un campo `row_total` che restituisce il subtotale delle righe memorizzato per un elemento fattura. <!-- USF-4460 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema a causa del quale venivano restituite [!DNL AEM Assets] immagini di prodotto senza ruoli immagine nelle query di prodotto di GraphQL. Per ripristinare i ruoli immagine per i prodotti esportati prima di questa correzione, [risincronizza il feed dati prodotto](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports). <!-- ACCS-2180 -->

* È stato risolto un problema a causa del quale le opzioni di prodotto configurabili, ad esempio colore o dimensione, mancavano da `selected_options` nelle risposte degli ordini di GraphQL quando l&#39;elemento dell&#39;ordine aveva anche opzioni personalizzate. <!-- CCSAAS-5722 -->

* È stato risolto un problema a causa del quale le regole della Rubrica società venivano applicate agli utenti aziendali sui siti Web in cui le società erano disabilitate. <!-- ACCS-2138 -->

* È stato risolto un problema a causa del quale l&#39;endpoint REST `POST /V1/orders/:orderId/edit/start` restituiva un errore 404 quando si modificava un ordine con un indirizzo di spedizione modificato. <!-- ACCS-2220 -->

* È stato risolto un problema che causava l&#39;errore della mutazione GraphQL `requestReturn` quando veniva inviato un attributo personalizzato facoltativo dell&#39;elemento restituito con un valore vuoto. <!-- CCSAAS-5628 -->

* È stato risolto un problema che causava l&#39;arresto dell&#39;elaborazione dell&#39;inventario quando i prodotti venivano eliminati dopo un&#39;azione di massa [!UICONTROL Update attributes]. <!-- CCSAAS-5713 -->

* È stato risolto un problema a causa del quale le e-mail di promemoria per il carrello abbandonato potevano inviare ulteriori e-mail di promemoria. <!-- CCSAAS-5707 -->

* È stato risolto un problema che impediva l’invio delle e-mail di avviso relative al prezzo e al magazzino. <!-- ACCS-2268 -->

* È stato risolto un problema a causa del quale il webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` poteva omettere `custom_attributes`. <!-- CEXT-6870, CEXT-6959 -->

* È stato risolto un problema a causa del quale la mutazione GraphQL `addProductsToCart` poteva restituire un errore durante l&#39;utilizzo del raccoglitore dei totali out-of-process. <!-- ACCS-2263, CEXT-6986 -->

* È stato risolto un problema a causa del quale le query e le mutazioni del carrello di GraphQL potevano restituire un errore dopo l&#39;eliminazione di un prodotto configurabile da un carrello.<!-- CCSAAS-5721 -->

* È stato risolto un problema che poteva causare il timeout del salvataggio o del recupero di un cliente con molti indirizzi salvati. <!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Ottobre 2026 - #3 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 28 ottobre 2026.

>[!BEGINSHADEBOX]

### Aggiungi variabili personalizzate per ordinare le e-mail dei commenti

Il `observer.email_order_comment_set_template_vars_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) è ora disponibile. Utilizzala per aggiungere o modificare le variabili del modello nell’e-mail di commento dell’ordine prima che venga eseguito il rendering dell’e-mail. <!-- ACCS-2087 -->

### Rimborso del credito del negozio

L&#39;endpoint REST [`POST /V1/creditmemo/refund`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit) ora accetta un campo `extension_attributes.refund_to_store_credit_amount` facoltativo che rimborsa tutta o parte di una nota di credito al credito dell&#39;archivio del cliente.<!-- ACCS-2068 -->

Due [nuove autorizzazioni per ruolo amministratore](https://experienceleague.adobe.com/it/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources) controllano l&#39;accesso per archiviare il credito: <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### Inviare e-mail transazionali

È ora possibile sottoscrivere i seguenti eventi in [!DNL Adobe I/O Events] e utilizzare [!DNL App Builder] per inviare e-mail transazionali da una piattaforma e-mail di terze parti: <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` - A un cliente viene inviata l&#39;e-mail di assegnazione della società. Il payload include i dettagli della società e del cliente.
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` - Gli ordini sono contrassegnati come pronti per il ritiro in-store.
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` - Ordine fornitore rifiutato.

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema a causa del quale la visualizzazione di nuovi ordini, fatture e spedizioni nelle griglie di vendita [!DNL Commerce Admin] poteva richiedere più tempo. <!-- ACCS-2122 -->

* È stato risolto un problema a causa del quale il salvataggio di un prodotto poteva impostare su 0 la quantità vendibile dei prodotti correlati. <!-- ACCS-2139 -->

* È stato risolto un problema che consentiva l&#39;aggiunta al carrello di prodotti senza assegnazione di categoria tramite GraphQL senza le autorizzazioni di categoria appropriate. <!-- CCSAAS-5560 -->

* È stato risolto un problema a causa del quale lo spostamento di una categoria poteva creare una categoria duplicata. <!-- MDEE-1473 -->

* È stato risolto un problema che impediva il corretto funzionamento degli endpoint REST `/V1/products/external-media`. <!-- ACCS-1776 -->

* È stato risolto un problema a causa del quale l&#39;endpoint REST `PUT /V1/companyCredits/:id` restituiva un errore 400 quando il campo `credit_comment` non era vuoto. Il commento viene ora salvato. <!-- ACCS-2141 -->

* Gli avvisi, le avvertenze e gli avvisi di PHP non causano più errori nelle richieste. Questi messaggi vengono registrati e la richiesta viene completata. <!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Ottobre 2026 - #2 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 20 ottobre 2026.

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### Gestire le aree nazionali personalizzate

I nuovi [endpoint REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions) consentono alle integrazioni di gestire aree personalizzate, ad esempio stati o province, per i paesi che non sono coperti dai dati di area predefiniti.

Le aree predefinite (di sistema) non possono essere modificate o rimosse. Questi endpoint richiedono l&#39;autorizzazione [!UICONTROL Manage Country Regions]. <!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` - Elencare ed eseguire ricerche nelle aree geografiche per un paese.
* `POST /V1/directory/countries/:countryId/regions` - Crea fino a 500 aree personalizzate in una singola richiesta. Se una qualsiasi area non supera la convalida, non viene creata alcuna area.
* `PUT /V1/directory/countries/:countryId/regions/:regionId` - Aggiornare un&#39;area personalizzata.
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` - Elimina un&#39;area personalizzata.

### Iscriviti a eventi di indirizzo cliente

Le integrazioni possono ora sottoscrivere i seguenti eventi tramite [!DNL Adobe I/O Events] per sincronizzare le modifiche alle rubriche cliente registrate. Gli indirizzi di pagamento guest non attivano questi eventi. <!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` - L&#39;indirizzo di un cliente è stato eliminato.
* `observer.customer_address_save_commit_after` - Un indirizzo cliente è stato creato o aggiornato.

### Convalidare i file caricati e importati

È ora possibile fornire un checksum SHA-256 facoltativo quando si richiede un URL di caricamento preceduto. Invia lo stesso valore nell&#39;intestazione `x-amz-checksum-sha256` quando carichi il file. <!-- ACCS-1464 -->

* GraphQL - Specificare il campo `checksum_sha256` come input per la mutazione [`initiateUpload`](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation).
* REST - Utilizza il nuovo endpoint [`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum) con il campo `checksumSha256`.

### Visualizzare i totali degli ordini in una catena di modifica degli ordini

Il tipo di GraphQL `Customer` ora include un campo `chain_totals(filter: CustomerChainTotalsFilterInput)` che restituisce totali aggregati in ogni ordine in una catena di modifica dell&#39;ordine. Filtra in base a qualsiasi numero di ordine nella catena con `original_number`. È supportata solo la condizione `eq`. Questo campo utilizza lo stesso flag di funzionalità del filtro di ordinamento `original_number`, disattivato per impostazione predefinita. <!-- ACCS-1443 -->

[!DNL Commerce Admin] può anche visualizzare i totali consolidati in una catena di modifica degli ordini nella griglia [!UICONTROL Order Chains] ([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains]) e in un riepilogo [!UICONTROL Order Chain Totals] nella visualizzazione dei dettagli della catena degli ordini.

Per abilitare questi campi, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

### Verifica disponibilità a livello di stock

La nuova query GraphQL [`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) restituisce disponibilità a livello di stock per un massimo di 100 SKU. <!-- ACCS-2079 -->

>[!IMPORTANT]
>
>Questa versione include modifiche alla query GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability).
>
>* I campi `is_saleable` e `backorder_message` sono stati rimossi da `sourceAvailability`. Richiedi loro la query `stockAvailability`.

### Magazzino e quantità dei feed del prodotto

I feed di prodotto ora esportano le impostazioni relative alla quantità di inventario e carrello tramite l&#39;attributo di prodotto personalizzato `ac_inventory` e la classe fiscale e l&#39;attributo impostati tramite gli attributi di prodotto personalizzati `ac_tax_class` e `ac_attribute_set`. <!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

Poiché questi endpoint esterni sono stati modificati, è necessario [risincronizzare manualmente il feed di dati](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports).


### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema a causa del quale le immagini delle categorie non venivano restituite in GraphQL quando [!DNL AEM Assets] era il proprietario della visualizzazione. <!-- ACCS-1943 -->

* È stato risolto un problema a causa del quale la creazione di una categoria poteva restituire un errore durante l&#39;utilizzo di [!DNL AEM Assets]. <!-- CCSAAS-5562 -->

* È stato risolto un problema che impediva l&#39;invio delle e-mail di condivisione del registro regali. <!-- CCSAAS-5312 -->

* È stato risolto un problema a causa del quale la mutazione GraphQL `placeOrder` poteva restituire un errore durante la richiesta dei titoli delle imposte di spedizione. <!-- CCSAAS-5569 -->

* È stato risolto un problema che causava l&#39;interruzione della sincronizzazione dei feed del prodotto in caso di etichette per gli archivi eliminati o di assenza di etichette nelle opzioni degli attributi. <!-- ACCS-2097 -->

* È stato risolto un problema a causa del quale il posizionamento di un ordine da un carrello creato tramite `PUT /V1/carts/:cartId/order` poteva non riuscire dopo l&#39;autorizzazione del pagamento. <!-- ACCS-2091, PAY-6857 -->

* È stato risolto un problema a causa del quale la creazione di un ordine dal carrello di un cliente in [!DNL Commerce Admin] poteva modificare il totale delle autorizzazioni di pagamento e rimuovere gli indirizzi dal carrello del cliente. <!-- ACCS-2100 -->

* L’applicazione o la rimozione di uno sconto sulla spedizione tramite l’API REST mentre un ordine viene effettuato dallo stesso carrello ora restituisce un errore ripetibile. <!-- ACCS-2077 -->

* Gli eventi di salvataggio dei prodotti (`observer.catalog_product_save_commit_after` e `observer.catalog_product_save_after`) ora includono i prodotti correlati correnti, di upselling e di cross-selling quando i collegamenti ai prodotti vengono aggiunti, aggiornati o rimossi. <!-- ACCS-2049 -->

* Gli endpoint REST di `/V1/returns` ora salvano e restituiscono attributi personalizzati. <!-- CCSAAS-5588 -->

* È stato risolto un problema a causa del quale il campo `telephone` era obbligatorio nell&#39;input GraphQL `CartAddressInput`, il che poteva impedire la visualizzazione dei metodi di spedizione al momento del pagamento. <!-- ACCS-1944 -->

* È stato risolto un problema che causava l&#39;esportazione di prezzi speciali con un intervallo di date utilizzando il fuso orario predefinito invece del fuso orario del sito Web. <!-- ACCS-2101 -->

* È stato risolto un problema che impediva la corretta interazione di spese e imposte di spedizione per gli ordini effettuati tramite GraphQL. <!-- ACCS-1995 -->

* È stato risolto un problema che impediva l&#39;abilitazione di [!UICONTROL Company] e [!UICONTROL Shared Catalog] nell&#39;ambito del sito Web. <!-- ACCS-1999 -->

* È stato risolto un problema a causa del quale alcuni prodotti configurabili interrompevano la sincronizzazione con il catalogo quando un prodotto secondario presentava un valore vuoto per un attributo configurabile. <!-- ACCS-2107 -->

* È stato risolto un problema che consentiva l&#39;invio di [!UICONTROL New Return] e-mail senza gli elementi restituiti elencati quando non era stata impostata la condizione, la risoluzione o il motivo di un elemento. <!-- CCSAAS-5585 -->

* È stato risolto un problema che impediva il caricamento della pagina [!UICONTROL Catalog] > [!UICONTROL Categories] in [!DNL Commerce Admin] per gli archivi con attributi di categoria privi di tipo di input. <!-- CCSAAS-5582 -->

* È stato risolto un problema che impediva l&#39;apertura dell&#39;ambito [!UICONTROL Global] in [!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]. <!-- CCSAAS-5583 -->

* È stato risolto un problema che impediva agli utenti amministratori senza autorizzazione di modificare il prezzo o lo stato del prodotto di aprire la pagina [!UICONTROL Add Product]. <!-- CCSAAS-5584 -->

* È stato risolto un problema che impediva l’apertura del modulo sull’aliquota in modalità multi-store. <!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Ottobre 2026 - #1 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 7 ottobre 2026.

>[!BEGINSHADEBOX]

### Accedi ai dettagli della società nel webhook delle tariffe di spedizione

Il payload del webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` ora include gli attributi personalizzati del carrello `company_id` e della società, pertanto [!DNL App Builder] integrazioni di spedizione possono determinare l&#39;idoneità, ad esempio la spedizione gratuita, senza chiamare [!DNL Commerce]. Mappa i campi `rateRequest.company` nella configurazione [!UICONTROL Hook Fields] del webhook. <!-- CCSAAS-5485 -->

### Gestire le regole del prezzo di catalogo in REST

I nuovi [endpoint REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules) consentono alle integrazioni di gestire ed eseguire ricerche in [regole prezzo catalogo](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) a livello di programmazione. <!-- ACCS-1621 -->

I seguenti endpoint sono protetti dall&#39;autorizzazione `Magento_CatalogRule::promo_catalog`, che protegge anche la schermata Regola prezzo catalogo amministratore. Per utilizzare questo endpoint è necessario l’accesso amministratore o a livello di integrazione.

* `GET /V1/catalogPriceRules/metadata` - Scopri le azioni di sconto consentite e gli attributi della condizione, con i relativi operatori e le origini di valore.
* `GET /V1/catalogPriceRules/search` - Elenca e cerca le regole con i criteri di ricerca standard (filtri, ordinamento, paging).
* `GET /V1/catalogPriceRules/:ruleId` - Ottiene una regola, inclusa la struttura completa delle condizioni.
* `POST /V1/catalogPriceRules` - Crea una regola.
* `PUT /V1/catalogPriceRules/:ruleId` - Aggiornare una regola. Inviare solo i campi che si desidera modificare.
* `DELETE /V1/catalogPriceRules/:ruleId` - Elimina una regola.

### Proteggere i caricamenti prefirmati con reCAPTCHA

È ora possibile richiedere la convalida [!DNL Google reCAPTCHA] sulla mutazione GraphQL [`initiateUpload`](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload) per proteggere i caricamenti di file prefirmati. Per abilitare questa impostazione in [!DNL Admin], passa a [!UICONTROL **Abilita per il caricamento prefirmato**] in [!UICONTROL **Archivi**] > [!UICONTROL **Configurazione**] > [!UICONTROL **Sicurezza**] > [!UICONTROL **Google reCAPTCHA Storefront**]. <!-- CCSAAS-5490 -->

### Creare attributi personalizzati per i resi con REST

Gli endpoint REST API `/V1/returns` accettano attributi personalizzati per gli elementi restituiti (RMA), pertanto le integrazioni back-end come i sistemi di gestione degli ordini possono sincronizzare i campi restituiti senza utilizzare l&#39;API GraphQL storefront.

Impostare i valori degli attributi file e immagine con una chiave del flusso `/V1/media/initiate-upload` e `finish-upload`. <!-- CCSAAS-5502 -->

### Limita la registrazione della società ospite

Una nuova opzione di configurazione consente di impedire ai clienti guest non autenticati di registrare una società dalla vetrina tramite la mutazione GraphQL `createCompany`.

Questa opzione non è disponibile in [!DNL Commerce Admin]. Per abilitarlo, impostare il flag di configurazione `btob/company/restrict_guest_company_registration` su `1` con l&#39;endpoint REST API [`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config):

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

Quando è abilitato, [!DNL Commerce] blocca i chiamanti guest sia dalla mutazione `createCompany` che dalla query `isCompanyEmailAvailable`. <!-- ACCS-1823 -->

### Controllo di un ordine tramite GraphQL

L&#39;oggetto di input GraphQL `CustomerOrdersFilterInput` ora supporta un campo `original_number` che consente di filtrare qualsiasi numero di ordine in una catena di modifica dell&#39;ordine. La risposta restituisce l&#39;ordine originale e tutti gli ordini creati dalle modifiche successive come un&#39;unica catena, corrispondente al filtro `order_original_id` in REST. <!-- ACCS-1442 -->

Per abilitare questa funzione, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

### Pianifica regole prezzo catalogo per data e ora

Ora puoi impostare l&#39;ora del giorno per una [regola del prezzo di catalogo](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) per iniziare o terminare in [!DNL Commerce Admin]. <!-- ACCS-1762 -->

### Applicare sconti di spedizione personalizzati tramite l’API REST per l’amministrazione

Ora puoi applicare uno [sconto sulla spedizione](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts) arbitrario a un carrello tramite l&#39;API REST di amministrazione, per i casi che non rientrano in una regola del prezzo del carrello.

Utilizzare `POST /V1/carts/:cartId/shipping-discount` per impostare lo sconto. Per utilizzare questo endpoint è necessario l’accesso amministratore o a livello di integrazione. <!-- ACCS-1156 -->

### Aggiungi articoli carrello a un prezzo personalizzato

È ora possibile impostare un [prezzo personalizzato per un elemento del carrello](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) aggiungendo l&#39;attributo di estensione `custom_price` agli endpoint REST standard per aggiungere o aggiornare l&#39;elemento del carrello (`POST /V1/carts/:cartId/items` e `PUT /V1/carts/:cartId/items/:itemId`). Per impostare un prezzo personalizzato, devi fornire un token di amministrazione o di integrazione. Le richieste con un prezzo negativo o un tipo di prodotto non supportato, ad esempio un prodotto bundle con prezzi dinamici, vengono rifiutate. <!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

Anche gli endpoint `GET /V1/carts/:cartId` e `GET /V1/carts/:cartId/items` restituiscono il valore `custom_price`.

### Isolare i carrelli creati dall’amministratore dai carrelli di vetrina

Una funzione di consenso, disabilitata per impostazione predefinita, isola i carrelli che gli amministratori e le integrazioni possono creare tramite l’API REST dal carrello vetrina attivo del cliente. Quando è abilitato, `POST /V1/customers/:customerId/carts` crea sempre un nuovo carrello inattivo che l&#39;amministratore e i chiamanti all&#39;integrazione possono gestire attraverso gli endpoint REST del carrello senza modificare il carrello della vetrina. <!-- ACCS-1153 -->

Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

### Inviare e-mail transazionali tramite piattaforme di terze parti

I nuovi eventi consentono di inviare e-mail transazionali da una piattaforma e-mail di terze parti, ad esempio [!DNL Salesforce Marketing Cloud], tramite [!DNL App Builder]. Iscriviti ai seguenti eventi tramite [!DNL Adobe I/O Events]: <!-- ACCS-1929 -->

* `observer.customer_balance_save_after` - Un saldo a credito dell&#39;archivio è stato salvato. Aggiungi una regola di abbonamento in cui `notify_by_email` è uguale a `1` per ricevere un evento per ogni e-mail di notifica del credito dell&#39;archivio.
* `observer.giftcard_item_email_send_after` - Viene inviata un&#39;e-mail gift card per un ordine. Il payload include tutti i codici gift card per l&#39;articolo.
* `plugin.customer.api.account_management.activate` - Un cliente conferma il proprio account.
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` - Un preventivo negoziabile è stato rifiutato.

### Limiti API in blocco

L&#39;API [Bulk](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints) ora applica un numero massimo di entità per richiesta. Le richieste che superano il limite restituiscono un errore. Il campo non configurabile [!UICONTROL Maximum Entities Per Bulk Request] nel [Riferimento configurazione](https://experienceleague.adobe.com/it/docs/commerce-admin/config/general/bulk-api) mostra il limite. Per ulteriori informazioni, vedere [Protezione API](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints). <!-- ACCS-703 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* [!DNL Commerce Admin] visualizza ora un avviso quando si crea o si modifica un webhook che include l&#39;intestazione Adobe I/O Runtime `X-OW-EXTRA-LOGGING` impostata su `on`. L’intestazione è destinata al debug e non è consigliata in produzione. <!-- CCSAAS-5486 -->

* I file caricati tramite URL di caricamento S3 prefirmati ora dispongono di scansioni aggiuntive per rilevare eventuali malware. <!-- ACCS-1463 -->

* È stato risolto un problema a causa del quale la quantità vendibile poteva essere riportata in modo insufficiente per i prodotti, il che poteva bloccare in modo errato i controlli delle scorte add-to-cart, REST e GraphQL. <!-- ACCS-1908 -->

* È stato risolto un problema che causava la visualizzazione di righe duplicate nella griglia del cliente [!DNL Commerce Admin] per i clienti B2B appartenenti a un&#39;azienda. <!-- ACCS-1143 -->

* È stato risolto un problema a causa del quale il salvataggio della configurazione dell&#39;integrazione [!DNL AEM Assets] non registrava il tenant. <!-- ACAP-1317 -->

* È stato risolto un problema a causa del quale un prezzo speciale poteva durare più a lungo della sua data di scadenza. <!-- CCSAAS-5499 -->

* È stato risolto un problema che impediva il caricamento della griglia [!UICONTROL Return Items] per un reso in sospeso. <!-- CCSAAS-5514 -->

* È stato risolto un problema a causa del quale la richiesta di prezzi o totali del carrello poteva restituire un errore se il carrello conteneva un articolo esaurito. <!-- CEXT-6776 -->

* È stato risolto un problema a causa del quale il consumer di inventario poteva sopraffare la coda di messaggi quando tentava di trovare uno SKU mancante. <!-- ACCS-1976 -->

* La query GraphQL `customerDownloadableProducts` ora restituisce i metadati dei file per i prodotti scaricabili configurati con un URL esterno, in modo che gli storefront possano determinare il tipo di file e se aprire o scaricare la risorsa. <!-- ACCS-1735 -->

* La query GraphQL `sourceAvailability` ora applica le autorizzazioni di categoria e catalogo condiviso B2B, pertanto gli acquirenti ricevono scorte per origine solo per i prodotti che possono vedere. <!-- ACCS-1888 -->

* È stato risolto un problema che impediva ai clienti di impostare una password dal collegamento dell&#39;e-mail di benvenuto e impediva la visualizzazione dei nuovi clienti creati nella griglia clienti [!DNL Commerce Admin]. <!-- ACCS-1979 -->

* È stato risolto un problema a causa del quale gli ordini modificati tramite l’API REST per la modifica degli ordini potevano salvare gli articoli con prezzo errato. <!-- ACCS-1982 -->

* È stato risolto un problema a causa del quale i prodotti rimossi dal catalogo condiviso di un’azienda rimanevano visibili nella vetrina e venivano rilasciati automaticamente dal carrello. <!-- CCSAAS-5544 -->

* È stato risolto un problema a causa del quale un prodotto catalogo condiviso in una categoria negato al gruppo di clienti veniva visualizzato nella vetrina ma non poteva essere aggiunto al carrello. L&#39;autorizzazione di rifiuto di una categoria ha ora la precedenza sull&#39;appartenenza a un catalogo condiviso. <!-- CCSAAS-5549 -->

* È stato risolto un problema a causa del quale il posizionamento di un ordine tramite GraphQL poteva restituire un errore se un articolo IVA sulla spedizione non aveva alcun titolo. <!-- CCSAAS-5552 -->

* È stato risolto un problema a causa del quale l&#39;endpoint REST `GET /V1/customers/:customerId/companyRoles` restituiva autorizzazioni vuote per un amministratore della società. <!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Settembre 2026 - #2 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati aggiunti agli ambienti di produzione il 22 settembre 2026.

>[!BEGINSHADEBOX]

### Allega file e immagini per restituire le richieste

I clienti ora possono caricare file e immagini durante l&#39;invio di una richiesta di ritorno tramite la mutazione GraphQL [`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment) nella vetrina. Utilizzare la mutazione [`initiateUpload`](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation) per caricare il file, quindi assegnare la chiave restituita a un attributo personalizzato dell&#39;elemento restituito. <!-- CCSAAS-5410 -->

### Controlla l&#39;aspetto dell&#39;origine dell&#39;inventario

Ogni origine inventario ora include un interruttore [!UICONTROL **Visibile su Storefront**] nella [pagina di modifica origine](https://experienceleague.adobe.com/it/docs/commerce-admin/inventory/sources/sources-add) in [!DNL Commerce Admin] ([!UICONTROL **Archivi**] > [!UICONTROL **Inventario**] > [!UICONTROL **Origini**]). La query GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) restituisce informazioni sulle scorte solo per le origini contrassegnate come visibili. Le origini sono nascoste per impostazione predefinita. <!-- ACCS-1645 -->

### Guida alle spedizioni multi-source

Quando un ordine contiene articoli nominati per diverse origini di magazzino, la pagina [!DNL Commerce Admin] [!UICONTROL **Selezione Source**] ora ti guida automaticamente attraverso la selezione dell&#39;origine appropriata per ciascun articolo. <!-- ACCS-1832 -->

### Eseguire una query sui dettagli della disponibilità dell&#39;origine per la vetrina

La query GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) ora restituisce informazioni aggiuntive per gli storefront:

* Ogni origine include il relativo `name` e un flag `is_pickup_location_active`, pertanto gli storefront possono visualizzare i nomi delle origini e identificare i percorsi di prelievo attivi nel negozio. <!-- ACCS-1614 -->

* Il tipo `SourceAvailability` ora include `is_saleable` e `backorder_message` campi, pertanto le vetrine possono gestire [!UICONTROL Add to Cart] in base alla vendita effettiva anziché alle scorte fisiche. <!-- ACCS-1858 -->

### Recuperare le autorizzazioni del cliente

Un nuovo endpoint REST [!DNL Commerce] (`GET /V1/customers/:customerId/companyRoles`) restituisce tutti i ruoli e le autorizzazioni aziendali assegnati a un cliente. Il tipo GraphQL `CompanyBasicInfo` ora include anche `role_id`, `role_name` e i dati delle autorizzazioni, pertanto le integrazioni possono recuperare le assegnazioni del ruolo aziendale di un utente in tutti gli account associati in una singola richiesta. <!-- ACCS-1617 -->

### Iscriviti a un webhook di salvataggio fattura

Il webhook `observer.sales_order_invoice_save_after` consente di eseguire la logica dopo il salvataggio di una fattura. <!-- CEXT-6706 -->

### Visualizza informazioni sull&#39;origine nominata

Quando un ordine contiene articoli con un&#39;origine di magazzino designata, [!DNL Commerce Admin] contrassegna tali articoli nella pagina di visualizzazione dell&#39;ordine e nella schermata di selezione dell&#39;origine della spedizione, in modo che i commercianti possano evadere gli ordini dall&#39;origine corretta. <!-- ACCS-941 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* Carrello ottimizzato e caricamento prezzo livello di pagamento per evitare problemi con un numero elevato di cataloghi condivisi. <!-- ACCS-1150 -->

* È stato risolto un problema a causa del quale le modifiche all’attributo del file non venivano rispettate. <!-- CCSAAS-5395 -->

* È stato risolto un problema a causa del quale i dati di sostituzione del prodotto potevano essere incoerenti. <!-- ACCS-1844 -->

* È stato risolto un problema che poteva causare un errore 401 in modo intermittente nelle richieste API REST simultanee. <!-- CCSAAS-5417 -->

* È stato risolto un problema a causa del quale la data di inizio o di fine di una regola del prezzo del carrello poteva funzionare in modo imprevisto quando non veniva impostata un’ora esplicita. <!-- ACCS-1856 -->

* È stato risolto un problema a causa del quale una regola del prezzo del carrello accettava date di inizio o fine inesistenti. <!-- ACCS-1902 -->

* È stato risolto un problema che impediva il salvataggio della configurazione di [!UICONTROL Catalog]. <!-- CCSAAS-5436 -->

* È stato risolto un problema che poteva verificarsi durante l&#39;esecuzione di richieste simultanee all&#39;API di importazione (`POST /V1/import/json`). <!-- ACCS-1053 -->

* È stato risolto un problema a causa del quale la quantità vendibile poteva generare rapporti eccessivi sulla disponibilità per i prodotti con un&#39;origine magazzino designata. <!-- ACCS-1103 -->

* È stato risolto un problema a causa del quale l&#39;API dei commenti dell&#39;ordine (`POST /V1/orders/{id}/comments`) non rispettava la distinzione tra maiuscole e minuscole. <!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Settembre 2026 - #1 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati pubblicati in Produzione l’8 settembre 2026.

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service aggiornato alla versione 2.4.9

[!DNL Adobe Commerce as a Cloud Service] contiene ora tutte le modifiche dalla versione 2.4.9 di [!DNL Adobe Commerce].

Per ulteriori informazioni, consultare le [note sulla versione di Adobe Commerce 2.4.9](https://experienceleague.adobe.com/it/docs/commerce-operations/release/notes/adobe-commerce/2-4-9).

### Sincronizzare le configurazioni sandbox e di produzione tramite l’API REST

I nuovi endpoint API REST [`GET` e `PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) consentono alle integrazioni di leggere e aggiornare i valori di configurazione del sistema Commerce, tra cui:

* Informazioni archivio
* Impostazioni di spedizione e imposte
* Impostazioni metodo di pagamento
* Impostazioni aziendali e B2B

Questi endpoint consentono agli amministratori di sincronizzare la configurazione tra gli ambienti a livello di programmazione anziché riconfigurare manualmente [!DNL Commerce Admin]. L&#39;esecuzione di `GET /V1/system/config` nell&#39;ambiente sandbox e quindi dell&#39;esecuzione di `PUT /V1/system/config` con la configurazione sandbox recuperata in precedenza consente di sincronizzare le modifiche alla configurazione da Sandbox a Produzione. <!-- ACCS-607, CCSAAS-5346 -->

### Eseguire query sulla disponibilità dell’inventario tramite GraphQL

Una nuova query di GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) restituisce la disponibilità delle scorte per origine per uno o più SKU, pertanto i punti vendita, come le pagine di prodotti e categorie, possono visualizzare informazioni accurate sulle scorte per ogni origine inventario.

[Attiva **Disponibilità Per Source**](https://experienceleague.adobe.com/it/docs/commerce-admin/inventory/configuration/global-options). <!-- ACCS-933 -->

### Lettura delle impostazioni persistenti per la condivisione degli account e della lista dei desideri tramite GraphQL

La query GraphQL [`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) ora restituisce i valori di configurazione `persistent_enabled`, `persistent_shopping_cart`, `persistent_options_wishlist` e `share_customer_accounts_scope`, pertanto gli storefront possono accedere alle impostazioni del carrello acquisti permanente e della lista dei desideri senza contattare il supporto tecnico. <!-- USF-4051 -->

### Cerca gli ordini dei clienti per prodotto, SKU o ID ordine

L&#39;input di GraphQL [`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) ora supporta un campo `search` facoltativo che corrisponde al numero d&#39;ordine, allo SKU dell&#39;elemento o al nome dell&#39;elemento, in combinazione con qualsiasi altro filtro fornito. <!-- USF-4290 -->

### Aggiornare ed eliminare modelli e-mail personalizzati tramite l’API

I nuovi endpoint `PUT` e `DELETE` [e-mail personalizzate](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) consentono alle integrazioni di aggiornare ed eliminare modelli e-mail personalizzati. <!-- CCSAAS-5091 -->

### Visualizzare gruppi di opzioni e identificatori del prodotto tramite l’API REST

La chiamata REST `GET /V1/products/:sku/options` ora restituisce `group` e `option_uids` campi per ogni opzione, corrispondenti agli identificatori già disponibili tramite GraphQL. <!-- ACCS-1370 -->

### Nuovi eventi di catalogo condiviso

I seguenti eventi di catalogo condiviso sono ora disponibili per l&#39;abbonamento a utilizzando [!DNL Adobe I/O Events]:<!-- ACCS-1532 -->

* Assegnazione categoria (`observer.shared_catalog_assign_categories`)
* Annullamento assegnazione categoria (`observer.shared_catalog_unassign_categories`)
* Assegnazione società (`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* Annullamento assegnazione società (`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* Revoca assegnazione società a tutti (`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* Salvataggio del catalogo condiviso (`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* Eliminazione catalogo condiviso (`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### Utilizza gli indirizzi della società per ordini fornitore, preventivi e restituzioni

La Rubrica aziendale è ora integrata con flussi di lavoro B2B aggiuntivi. Le aziende che utilizzano una rubrica condivisa visualizzano indirizzi coerenti e con ambito aziendale in:

* Ordini di acquisto
* Acquisto immediato
* Registro regali
* Riordina
* Restituzioni e RMA
* Fatture
* Spedizioni
* Note di credito
* Offerte negoziabili
* Modelli di offerta

Per informazioni dettagliate, incluse le mutazioni di GraphQL e gli endpoint REST, vedere il [log delle modifiche del pacchetto B2B di compatibilità storefront](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20).

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### Nascondi immagini dalle visualizzazioni dello store in [!DNL AEM Assets]

L&#39;integrazione di [!DNL AEM Assets] ora supporta un parametro `hiddenStoreViews`, in modo che le immagini importate possano essere incluse come nascoste in specifiche visualizzazioni archivio. Questo consente di mostrare diverse immagini dei prodotti a diversi punti vendita regionali o demografici. <!-- ACAP-1308 -->

### Onboarding dei conti PayPal nell&#39;ambito del sito Web

Gli esercenti possono ora eseguire in autonomia l&#39;onboarding di un altro conto PayPal nell&#39;ambito del sito Web direttamente da [!DNL Commerce Admin]. La Home di Payment Services ora include un **Collega un altro conto PayPal per un sito Web** che reindirizza alla pagina di configurazione dell&#39;amministratore per i metodi di pagamento. Per ulteriori informazioni, consulta [Collegare un altro conto PayPal per un sito Web](https://experienceleague.adobe.com/it/docs/commerce/payment-services/configure/connect-website-account). <!-- PAY-6961 -->

### Regole di prezzo del carrello omaggio

La regola del prezzo del carrello [**Regalo gratuito**](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift) è ora disponibile in [!DNL Commerce Admin] per gli store front.
<!-- AC-17678 -->

Questa regola ti consente di aggiungere al carrello un prodotto omaggio gratuito quando vengono soddisfatte le condizioni della regola. Quando una regola richiede una scelta, gli acquirenti possono selezionare uno SKU regalo utilizzando la nuova mutazione di GraphQL [`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift), che supporta prodotti regalo configurabili e raggruppabili.

### Pianifica regole prezzo carrello per data e ora

Ora puoi impostare l&#39;ora del giorno in cui vuoi che una [regola prezzo carrello](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information) inizi o termini in [!DNL Commerce Admin]. Nella griglia delle regole di prezzo del carrello vengono visualizzati gli orari pianificati e l&#39;API REST rispetta un orario inviato il `from_date` e il `to_date` invece di impostare la regola su mezzanotte. <!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### Registra le modifiche degli ordini nella cronologia degli ordini

>[!IMPORTANT]
>
>Questa funzione è disabilitata per impostazione predefinita. Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

Quando un ordine viene modificato, Commerce può ora aggiungere un commento leggibile alla cronologia del nuovo ordine che riepiloga le modifiche apportate rispetto all’ordine sostituito. <!-- ACCS-1157 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema che poteva verificarsi quando gli ordini degli ospiti venivano effettuati utilizzando l’e-mail di un cliente registrato. <!-- CCSAAS-5313 -->

* È stato risolto un problema che causava problemi di risorse a causa delle ripetute esecuzioni dell’esportazione dei dati. <!-- CCSAAS-5275 -->

* È stato risolto un problema di fallback con le etichette della raccolta multimediale di GraphQL nell&#39;integrazione [!DNL AEM Assets]. <!-- ACAP-1308 -->

* È stato risolto un problema relativo ai parametri SDK [!DNL PayPal] che poteva influire sul rendering di estrazione. <!-- PAY-6961 -->

* È stato risolto un problema che causava la visualizzazione di metodi di pagamento [!DNL Payment Services] non supportati al momento dell&#39;estrazione. <!-- PAY-6976 -->

* È stato risolto un problema a causa del quale i payload degli eventi con campi con valori array, come gli eventi di assegnazione di società e categorie di catalogo condivisi, potevano contenere oggetti vuoti invece dei dati previsti. <!-- CEXT-6554 -->

* È stato risolto un problema che poteva causare errori di visualizzazione durante la configurazione di diversi attributi dell’indirizzo del cliente o del cliente ricercabili. La griglia clienti ora notifica quando raggiungi il limite. <!-- CCSAAS-5303 -->

* È stato risolto un problema che causava il mancato funzionamento degli URL dell’immagine della categoria nel feed di esportazione dei dati della categoria. <!-- ACCS-1571 -->

* È stato risolto un problema che poteva causare errori intermittenti durante l’assegnazione o la revoca dell’assegnazione concomitante di prodotti tra cataloghi condivisi diversi. <!-- CCSAAS-5287 -->

* Se si imposta l&#39;opzione **Usa in Opzioni di ricerca** su No, l&#39;attributo rimane visibile come colonna della griglia, ma non viene conteggiato per il limite di 16 colonne. <!-- CCSAAS-5370 -->

* È stato risolto un problema che poteva interessare la navigazione dell’amministratore. <!-- CCSAAS-5232 -->

* È stato risolto un problema a causa del quale i carrelli vuoti potevano riportare totali diversi da zero. <!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## Agosto 2026 - #1 sulla versione

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati pubblicati in Produzione il 12 agosto 2026.

>[!BEGINSHADEBOX]

### Iscriviti a un evento per i pagamenti delle fatture

Quando si registra un pagamento di una fattura viene emesso un nuovo evento `observer.sales_order_invoice_pay`, in modo che le integrazioni possano sottoscrivere l&#39;evento anziché eseguire il polling per le modifiche dello stato della fattura. <!-- CEXT-5983 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema che causava un rallentamento nel recupero delle aziende assegnate da un cliente tramite GraphQL. <!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## Luglio 2026

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

I seguenti elementi sono disponibili negli ambienti di produzione dal 28 luglio 2026.

>[!BEGINSHADEBOX]

### Modifica ordini con REST

>[!IMPORTANT]
>
>Questa funzione è disabilitata per impostazione predefinita. Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

I nuovi [endpoint REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) replicano la funzionalità [!DNL Commerce Admin] [!UICONTROL **Modifica ordine**], consentendo alle integrazioni di modificare un ordine a livello di programmazione:

| Metodo | Endpoint | Descrizione |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | Copia l’ordine in un nuovo carrello modificabile e restituisce l’ID del carrello. |
| `POST` | `/V1/orders/{orderId}/edit/submit` | Sottomettere il carrello modificato come nuovo ordine e annullare l&#39;ordine originale. |

Dopo aver chiamato `edit/start`, modifica il carrello restituito utilizzando gli endpoint REST del carrello standard, quindi chiama `edit/submit`. Il nuovo ordine eredita il metodo di pagamento dell&#39;ordine originale a meno che non venga sostituito dal carrello e venga creato come sostituzione collegata dell&#39;originale annullato. Entrambi gli endpoint richiedono la risorsa ACL `Magento_Sales::actions_edit`. <!-- ACCS-1284 -->

### Filtra ordini e fatture per società

Gli endpoint REST API `GET /V1/orders` e `GET /V1/invoices` supportano ora il filtro per `company_id` e `company_name`, consentendo integrazioni B2B per recuperare ordini o fatture per una società specifica in una singola richiesta. <!-- ACCS-1111, CCSAAS-5076 -->

### Importa più codici coupon per file

Il limite per l’importazione di coupon in blocco per file può essere modificato contattando il Customer Success Manager di Adobe Commerce o creando un ticket di supporto. <!-- CCSAAS-5176 -->

### Gestire i modelli e-mail personalizzati tramite l’API

I seguenti nuovi endpoint REST API consentono alle integrazioni di elencare, recuperare e creare [modelli e-mail personalizzati](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/):

| Metodo | Endpoint | Descrizione |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | Elenca i modelli e-mail personalizzati, restituendo l’ID, il codice, l’oggetto e il tipo di ciascun modello. |
| `GET` | `/V1/custom-email/templates/{id}` | Recuperate un singolo modello, inclusi il corpo e gli stili. |
| `POST` | `/V1/custom-email/templates` | Crea un modello e-mail personalizzato e restituisce il relativo ID assegnato dal server. |

Utilizza un ID modello restituito con l&#39;endpoint `POST /V1/custom-email/send` invece di cercare l&#39;ID manualmente.

Tutti gli endpoint `custom-email` richiedono l&#39;accesso alla `Marketing > Communications > Email template` [risorsa ruolo](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources). <!-- CCSAAS-5089, CCSAAS-5090 -->

### Gestire l’intera sequenza degli ordini tramite l’API REST

>[!IMPORTANT]
>
>Questa funzione è sperimentale e deve essere abilitata contattando il Customer Success Manager di Adobe Commerce o creando un ticket di supporto.

I nuovi endpoint REST API [`orderChain`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) consentono alle integrazioni di modificare un ordine utilizzando il relativo ID e risolvere automaticamente l&#39;intera catena di ordini modificati:

| Metodo | Endpoint | Descrizione |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | Creare una fattura per l&#39;ordine, risolvendo gli articoli da fatturare lungo la catena dell&#39;ordine. |
| `POST` | `/V1/orderChain/{id}/cancel` | Annulla l&#39;ordine corrente nella catena. |
| `POST` | `/V1/orderChain/{id}/hold` | Blocca l&#39;ordine. |
| `POST` | `/V1/orderChain/{id}/unhold` | Rimuovere il blocco dall&#39;ordine. |
| `POST` | `/V1/orderChain/{id}/emails` | Invia una notifica e-mail dell’ordine. |
| `POST` | `/V1/orderChain/{id}/comments` | Aggiungi un commento all’ordine. |
| `GET` | `/V1/orderChain/{id}/comments` | Recuperate i commenti dell&#39;ordine. |
| `GET` | `/V1/orderChain/{id}/statuses` | Recupera lo stato dell&#39;ordine corrente. |

`GET` endpoint che supportano il filtro per fatture, spedizioni, note di credito e restituzioni ora supportano il filtro per `order_original_id`. Il filtro per `order_original_id` restituisce dettagli sull&#39;intera catena di ordini, non solo sul singolo ordine. Un endpoint di esempio che supporta questa funzionalità è `GET /V1/invoices`. <!-- ACCS-1004, ACCS-1005 -->

### Cerca nella griglia dell&#39;ordine in base ai valori degli attributi personalizzati

>[!IMPORTANT]
>
>Questa funzione è disabilitata per impostazione predefinita. Per abilitarlo, contatta il tuo Customer Success Manager Adobe Commerce o crea un ticket di supporto.

I commercianti possono ora filtrare la griglia ordini [!DNL Commerce Admin] in base ai valori memorizzati negli attributi personalizzati dell&#39;ordine. Un filtro [!UICONTROL **Attributi personalizzati**] è disponibile nella riga del filtro della griglia dell&#39;ordine.<!-- ACCS-923 -->

### Imposta un&#39;origine magazzino designata per gli articoli del carrello

La nuova mutazione GraphQL `setNominatedSourceOnCartItems` assegna un&#39;origine inventario specifica agli articoli del carrello, supportando scenari quali il prelievo in negozio (BOPIS) e la spedizione dallo store. La mutazione accetta un `cart_id` e un elenco di elementi, ciascuno con un `cart_item_uid` e un `source_code`, e restituisce qualsiasi `rejected_items` con un codice di errore strutturato: `UNKNOWN_SOURCE`, `SOURCE_DISABLED`, `NOT_ENOUGH_QTY` o `SKU_SOURCE_CONFLICT`. Ogni SKU in un carrello viene risolta in un&#39;unica origine nominata e il passaggio di un valore `source_code` nullo o vuoto cancella la nomina. <!-- ACCS-932 -->

### Iscriviti a un evento per i carrelli che corrispondono alle regole dei promemoria

Un nuovo evento `observer.reminder_matched_carts` viene emesso dopo che le regole di promemoria e-mail hanno eseguito la logica corrispondente, riportando le informazioni sui carrelli corrispondenti. Le integrazioni possono abbonarsi a questo evento e inoltrare i dati a un sistema esterno, ad esempio una piattaforma di marketing, invece di affidarsi alle e-mail di promemoria native. <!-- CCSAAS-5173 -->

### Eliminare le e-mail transazionali per area o modello

Una nuova configurazione di [Email Suppression](https://experienceleague.adobe.com/it/docs/commerce-admin/config/services/email-suppression) ([!UICONTROL **Stores**] > [!UICONTROL **Configuration**] > [!UICONTROL **Adobe Services**] > [!UICONTROL **Email Suppression**]) consente agli amministratori di interrompere selettivamente l&#39;invio di e-mail transazionali a [!DNL Commerce]. È possibile eliminare le e-mail per area funzionale (Account cliente, Order Management, Restituzioni, Pagamento, Marketing o B2B) o per un elenco esatto di identificatori modello.<!-- ACCS-1025 -->

### Visualizzare la cronologia delle modifiche degli ordini nell’amministratore

Nella pagina dei dettagli dell&#39;ordine [!DNL Commerce Admin] viene ora visualizzata la sequenza di modifica completa per un ordine che include l&#39;ordine originale e tutti gli ordini figlio creati tramite modifiche successive. I commercianti possono spostarsi tra gli ordini, attivare o disattivare la visibilità degli ordini annullati e accedere a tutte le fatture, le spedizioni, le note di accredito e i commenti degli ordini associati dalla vista sequenza.<!-- ACCS-968 -->

>[!NOTE]
>
>Per abilitare questa funzione, contatta il tuo Customer Success Manager Adobe Commerce.

### Visualizza risorse sincronizzate in [!DNL AEM Assets]

L&#39;integrazione di [!DNL AEM Assets] ora include una pagina [!UICONTROL **Stato sincronizzazione**] ([!UICONTROL **Archivi**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **Stato sincronizzazione**]) con una visualizzazione elenco incentrata sulle risorse di tutte le risorse sincronizzate, inclusi i filtri, le colonne ordinabili come la data dell&#39;ultima sincronizzazione e i dettagli degli errori per le sincronizzazioni non riuscite.<!-- ACAP-1246 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* I cataloghi condivisi di grandi dimensioni ora sono più facili da gestire nell’amministratore, con tempi di caricamento migliorati e una minore probabilità di timeout. <!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* È stato risolto un errore di creazione della spedizione che si verificava durante la creazione di spedizioni per ordini contenenti prodotti configurabili. <!-- ACCS-1095 -->

* È stato risolto un problema in [!DNL Commerce Admin] a causa del quale il menu di navigazione sinistro poteva scomparire. <!-- ACCS-1035 -->

* Sono state migliorate le prestazioni di assegnazione e annullamento dell’assegnazione nei cataloghi condivisi. <!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* Migliorate le prestazioni dell&#39;integrazione di [!DNL AEM Assets]. <!-- ACAP-1242 -->

* È stato corretto un errore che poteva verificarsi durante l&#39;aggiunta di un semplice SKU di prodotto a un prodotto configurabile in [!DNL Commerce Admin]. <!-- ACCS-1132 -->

* È stato risolto un problema a causa del quale la coda di messaggi poteva interrompere l’elaborazione dei nuovi messaggi in caso di accumulo di troppi record obsoleti. <!-- ACCS-1292 -->

* È stato risolto un problema che impediva la creazione dell’ordine di amministrazione con l’errore &quot;SKU non disponibile nel catalogo condiviso&quot;. <!-- ACCS-1318 -->

* È stato risolto un arresto anomalo che si verificava durante la creazione o la modifica di prodotti in bundle. <!-- CCSAAS-5211 -->

* È stato risolto un problema a causa del quale il posizionamento dell&#39;ordine non impegnava le scorte nell&#39;origine designata per gli articoli che utilizzavano il prelievo in-store o la spedizione dal punto vendita. <!-- ACCS-1374 -->

* Le tariffe personalizzate non aggiornate vengono ora cancellate dalla risposta alla query del carrello. <!-- ACCS-1400 -->

* È stato risolto un problema nell&#39;integrazione [!DNL AEM Assets] a causa del quale gli attributi product asset-role perdevano dati locali durante l&#39;esportazione del catalogo. <!-- ACCS-1401 -->

* È stato migliorato l&#39;avviso ricevuto durante il salvataggio di un&#39;integrazione che indica che [!DNL Dynamic Media] non è abilitato. <!-- ACAP-1298 -->

* I campi Nome evento e Alias ora vengono convalidati in minuscolo quando si sottoscrive un evento. <!-- CEXT-6164 -->

* I pattern di regole regex del webhook vengono ora convalidati quando si salva un webhook condizionale. <!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## Giugno 2026 - #1 sulla versione

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 4 giugno 2026.

>[!BEGINSHADEBOX]

### Aggiungere e modificare i codici coupon personalizzati in Amministrazione

Gli esercenti ora possono [creare e modificare codici coupon personalizzati](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes) direttamente da [!DNL Commerce Admin] sulle regole del prezzo del carrello manuale. Un nuovo pulsante [!UICONTROL **Aggiungi coupon personalizzato**] è disponibile nella sezione [!UICONTROL **Gestisci codici coupon**] quando si modifica una regola del prezzo del carrello. <!-- CCSAAS-4508 -->

### Tracciare le spedizioni utilizzando vettori predefiniti e personalizzati

Il tracciamento degli ordini è ora affidabile per i vettori di spedizione predefiniti e personalizzati in [!DNL Commerce Admin], consentendo ai commercianti di fornire esperienze di tracciamento coerenti dopo l&#39;acquisto. In precedenza, la selezione di un vettore come UPS o FedEx e l’applicazione di un ID di tracciamento potevano impedire la visualizzazione del collegamento di tracciamento, pertanto non è necessaria alcuna azione da parte dell’esercente per ripristinare questo comportamento. Il supporto per il collegamento di tracciamento è disponibile anche per [gestori personalizzati](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference) creati con [!DNL App Builder Integration Starter Kit]. <!-- ACCS-891 -->

### Visualizzare i tipi di input degli attributi nella griglia Attributi prodotto

Una nuova colonna [!UICONTROL **Tipo attributo**] è ora visibile nella griglia Attributi prodotto in ([!UICONTROL **Arches**] > _[!UICONTROL Attributes]_>[!UICONTROL **Prodotto**]), che visualizza il tipo di input (come campo di testo, a discesa o sì/no) per ogni attributo di prodotto, inclusi i tipi forniti dalle estensioni. In questo modo è più facile identificare e gestire gli attributi quando si utilizzano set di attributi di grandi dimensioni. <!-- ACCS-925 -->

### Personalizzare l’intestazione Risposta per le e-mail personalizzate

Gli esercenti possono ora configurare l&#39;intestazione [!UICONTROL **Reply-To**] utilizzata dall&#39;endpoint [POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/), in modo che le risposte dei clienti possano essere indirizzate a un indirizzo diverso rispetto al mittente. <!-- ACCS-1037 -->

### Visualizzare i prezzi dei livelli nella pagina di modifica del prodotto in ambienti di catalogo condivisi di grandi dimensioni

I commercianti con un numero elevato di cataloghi condivisi possono ora accedere alla scheda [!UICONTROL **Prezzi livello**] di sola lettura nella pagina di modifica del prodotto in [!DNL Commerce Admin]. <!-- CCSAAS-4922 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema a causa del quale l&#39;endpoint REST POST `V1/async/custom-email/send` restituiva un errore di convalida `UnstructuredArray`. L&#39;endpoint asincrono ora funziona in modo coerente con l&#39;endpoint POST `V1/custom-email/send` sincrono. <!-- ACCS-921 -->

* È stato risolto un problema a causa del quale gli attributi serializzabili personalizzati su entità come Società venivano involontariamente cancellati durante l’aggiornamento dell’entità tramite REST senza includere gli attributi personalizzati nel payload. Gli attributi personalizzati vengono ora mantenuti quando non vengono forniti. <!-- ACCS-946 -->

* È stato risolto un errore di tipo &quot;consumer is not authorized&quot; che poteva impedire gli accessi guest GraphQL se l&#39;intestazione `X-Adobe-Company` era presente nella richiesta. <!-- ACCS-949 -->

* È stato risolto un problema che impediva la modifica o l&#39;eliminazione di una società in [!DNL Commerce Admin] e causava l&#39;errore &quot;Nessuna entità di questo tipo&quot; dopo l&#39;assegnazione di un cliente alla società tramite l&#39;endpoint REST PUT `V1/customers/companies`. <!-- ACCS-856 -->

* È stato risolto un problema relativo agli stati della griglia ordini cliente non aggiornati. <!-- CCSAAS-4915 -->

* È stato risolto un problema in [!DNL Commerce Admin] a causa del quale i file allegati come esempi e collegamenti su prodotti scaricabili restituivano un errore `404` quando si accedeva dalla pagina di modifica del prodotto. <!-- CCSAAS-4394 -->

* È stato corretto un errore di tipo &quot;Chiave array &#39;simple_sku&#39; non definita&quot; che poteva verificarsi durante la creazione di una spedizione per un ordine contenente prodotti configurabili. <!-- CCSAAS-4877 -->

* La query GraphQL `guestOrderByToken` ora restituisce un messaggio di errore più informativo quando viene chiamata con un token non valido, invece di un errore interno del server. <!-- CCSAAS-4921 -->

* La query GraphQL `customer` ora restituisce un messaggio di errore più informativo quando non è possibile caricare gli ordini dei clienti. <!-- ACCS-867 -->

* L&#39;endpoint REST GET `V1/customers/{customerId}` ora restituisce il campo di configurazione `assistance_allowed`. <!-- USF-4132 -->

>[!ENDSHADEBOX]

## #1 sulla versione di maggio 2026

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 7 maggio 2026.

>[!BEGINSHADEBOX]

### Ignora reCAPTCHA per l’autenticazione OTP programmatica

Una nuova opzione di configurazione consente di ignorare la convalida reCAPTCHA per la mutazione GraphQL [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token). Questo abilita i flussi di lavoro di punchout B2B. Lo scambio di password monouso (OTP) viene avviato a livello di programmazione senza una voce del modulo, rendendo superflua la convalida reCAPTCHA. Questa funzionalità si basa sulla funzionalità [accesso al codice una tantum](https://experienceleague.adobe.com/it/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"} introdotta nella versione di marzo 2026. La mutazione `exchangeOtpForCustomerToken` continua a richiedere reCAPTCHA per impostazione predefinita quando reCAPTCHA è abilitato per l&#39;accesso del cliente. Contatta il tuo Customer Success Manager Adobe Commerce per abilitare questa opzione. <!-- ACCS-850 -->

### Modifica ordini parzialmente fatturati

Il pulsante [!UICONTROL **Modifica**] è ora disponibile nella schermata [!UICONTROL **Visualizzazione ordine**] per gli ordini parzialmente fatturati, offrendo agli esercenti maggiore flessibilità per modificare gli ordini ancora in corso. In precedenza, non era possibile modificare gli ordini con fatture, anche quando rimanevano articoli non fatturati. L&#39;ordine può essere modificato se è ancora possibile fatturare qualsiasi articolo nell&#39;ordine. I commercianti con integrazioni personalizzate basate sulla precedente restrizione di modifica devono rivedere i propri flussi di lavoro. <!-- ACCS-849 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema che impediva la restituzione dell&#39;attributo di estensione `stock_item` sull&#39;endpoint dell&#39;elenco REST API `GET /V1/products`. La risposta ora corrisponde al contratto API documentato. <!-- ACCS-819 -->

* È stato risolto un problema a causa del quale i collegamenti per la reimpostazione della password nelle e-mail restituivano un errore 404. <!-- ACCS-797 -->

* Sono state migliorate le prestazioni delle query sulla cronologia degli ordini per le aziende che utilizzano filtri per intervalli di date. <!-- ACCS-859 -->

* È stato risolto un problema a causa del quale gli utenti della società B2B potevano visualizzare gli ordini dei colleghi prima che un utente entrasse a far parte della società. <!-- ACCS-859 -->

* Sono stati risolti i problemi di timeout dell&#39;estrazione che potevano influire sulle prestazioni dell&#39;API REST durante il caricamento delle virgolette con `trigger_recollect` abilitato. <!-- CCSAAS-4904 -->

* Sono stati risolti dei problemi di caricamento delle pagine che potevano verificarsi dopo l&#39;invio di un ordine in [!DNL Commerce Admin]. <!-- CCSAAS-4413 -->

* È stato risolto un problema a causa del quale gli ordini con la stessa marca temporale potevano visualizzare informazioni obsolete sullo stato degli ordini nella griglia degli ordini di vendita. <!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## Aprile 2026 - #3 sulla versione

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 27 aprile 2026.

>[!BEGINSHADEBOX]

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato aggiunto l&#39;endpoint REST API `GET /V1/order-statuses` per recuperare tutti gli stati dell&#39;ordine configurati con le relative assegnazioni di stato. <!-- CEXT-6100 -->

* È stato risolto un problema che ha causato la mancata visualizzazione di `custom_attributes` nello schema REST per entità quali Ordine, Carrello, Fattura, Nota di credito e Società. <!-- CCSAAS-4818 -->

* Risoluzione degli errori di elaborazione dei messaggi duplicati (`MessageLockException`) nel consumer API bulk asincrono. <!-- CCSAAS-4805 -->

* Numero di attributi di prodotto ora eseguono il rendering come da/a filtri intervallo nella griglia di prodotto [!DNL Commerce Admin] quando l&#39;attributo è abilitato per le opzioni di filtro. <!-- ACCS-761 -->

* È stato risolto un problema che impediva la visualizzazione delle immagini del prodotto nelle e-mail di promemoria per l&#39;abbandono del carrello quando si utilizzava [!DNL AEM Assets]. <!-- ACCS-798 -->

* È stato risolto un problema che causava la visualizzazione di un falso errore di &quot;dimensione massima caricamento&quot; durante l’aggiunta di file, esempi o collegamenti a prodotti scaricabili. <!-- ACCS-813 -->

* È stato risolto un problema che poteva causare un errore durante il salvataggio di un prodotto assegnato a più cataloghi condivisi. <!-- ACCS-788 -->

* È stato risolto un problema a causa del quale la query della cronologia degli ordini poteva essere lenta e causare errori di memoria esaurita nel database per le aziende con molti ordini. <!-- ACCS-808 -->

* È stato risolto un problema che poteva impedire la convalida del file di importazione. <!-- CCSAAS-4364 -->

* La configurazione **[!UICONTROL Recently Viewed/Compared Products]** è stata rimossa dalla sezione **[!UICONTROL Catalog]** in **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**, poiché non è supportata nell&#39;amministratore [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-793 -->

>[!ENDSHADEBOX]

## Aprile 2026 - #2 sulla versione

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 16 aprile 2026.

>[!BEGINSHADEBOX]

### Implementare i totali delle virgolette personalizzate con i webhook

Il `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) è ora disponibile in [!DNL Adobe Commerce as a Cloud Service]. Utilizzala per implementare modifiche ai totali delle offerte personalizzate tramite l’estensibilità fuori processo. <!-- CEXT-5896 -->

### Regole promemoria e-mail riutilizzabili (sperimentali)

>[!IMPORTANT]
>
>Questa funzione è sperimentale e deve essere abilitata contattando il Customer Success Manager di Adobe Commerce o creando un ticket di supporto.

[Le regole di promemoria e-mail](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability) ora supportano un&#39;impostazione facoltativa di riutilizzabilità delle regole che consente di applicare nuovamente la stessa regola a un cliente dopo la cessazione della condizione di attivazione originale.

Ad esempio, se un cliente abbandona un carrello, completa l’acquisto e successivamente abbandona un nuovo carrello, la regola può essere nuovamente attivata. Senza questa impostazione, un cliente che cancella il trigger originale viene escluso in modo permanente dalle corrispondenze future della stessa regola.

### Visualizzare il report Transazioni di servizi di pagamento

Se hai abilitato [[!DNL Payment Services]](https://experienceleague.adobe.com/it/docs/commerce/payment-services/get-started/production), la [Interfaccia utente dashboard](../payment-services/payments-home.md) è ora disponibile in [!DNL Commerce Admin], fornendo l&#39;accesso al report [Transazioni](../payment-services/reporting.md#transactions-report-view) per la visualizzazione e la gestione delle transazioni di pagamento. <!-- PAY-6510 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato corretto un errore 500 nella pagina Società di assegnazione catalogo condiviso che poteva verificarsi quando si utilizzavano cataloghi condivisi di grandi dimensioni con il SDK dell&#39;interfaccia utente amministratore. <!-- CCSAAS-4783 -->

* È stato risolto un problema che impediva ai clienti della società di visualizzare i propri ordini se questi erano stati effettuati prima che il cliente fosse assegnato alla società. <!-- ACCS-746 -->

>[!ENDSHADEBOX]

## Aprile 2026

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 1° aprile 2026.

>[!BEGINSHADEBOX]

### Aggiungere file ai prodotti

[!DNL Adobe Commerce as a Cloud Service] ora supporta [l&#39;aggiunta di file ai prodotti](./product-files.md) utilizzando attributi di prodotto di tipo file. È possibile caricare i file manualmente nella pagina di modifica del prodotto, a livello di programmazione tramite l&#39;API REST o in blocco fornendo URL esterni in CSV. <!-- ACCS-535, ACCS-565 -->

### Verifica lo stato di sottoscrizione dell&#39;avviso di prezzo e azioni tramite GraphQL

Le nuove query GraphQL, [`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"} e [`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}, consentono alle vetrine di determinare se un acquirente è già abbonato agli avvisi sulle azioni o sui prezzi per un prodotto. <!-- ACCS-334 -->

### Creare attributi di prodotto numerici che supportano valori negativi

Un nuovo tipo di input dell&#39;attributo di prodotto `numeric` [&#128279;](https://experienceleague.adobe.com/it/docs/commerce-admin/catalog/product-attributes/attributes-input-types) consente ai commercianti di creare attributi decimali che supportano valori negativi. <!-- ACCS-600 -->

### Eseguire una query sulla configurazione reCAPTCHA per più moduli in una richiesta GraphQL

La query [`recaptchaFormConfigs`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs) può restituire dettagli di configurazione per più tipi di modulo in una singola richiesta. <!-- ACCS-628 -->

### Visualizza tutti gli ordini aziendali con una nuova autorizzazione B2B

Un nuovo `view_all_company_orders` [ruolo aziendale](https://developer.adobe.com/commerce/webapi/rest/b2b/roles) consente ai clienti della società B2B di visualizzare tutti gli ordini all&#39;interno della società, inclusi gli ordini storici creati dagli utenti amministratori. <!-- ACCS-675 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* Ora puoi filtrare i risultati dell’API REST per ordini e società utilizzando gli attributi personalizzati applicabili, supportando scenari come le ricerche di ordini nell’ambito della società. <!-- ACCS-633 -->

* È stato risolto un errore che poteva comparire nella console di sviluppo del browser. <!-- CCSAAS-4650 -->

* È stato corretto un errore che poteva verificarsi durante l’annullamento di un ordine guest con commenti sull’ordine. <!-- ACCS-674 -->

* È stato corretto un errore che poteva verificarsi durante l’aggiunta di un prodotto raggruppato con molti articoli associati a un elenco di richieste di acquisto. <!-- ACCS-627 -->

>[!ENDSHADEBOX]

## Marzo 2026 - #2 sulla versione

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione il 24 marzo 2026.

>[!BEGINSHADEBOX]

### Accedi come cliente utilizzando codici occasionali

Gli amministratori ora possono generare [codici occasionali](https://experienceleague.adobe.com/it/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer) per la rappresentazione del cliente tramite l&#39;API [!DNL Commerce Admin] e REST. Il codice una tantum può essere scambiato con un token di accesso del cliente tramite le mutazioni GraphQL `generateCustomerToken` o `exchangeOtpForCustomerToken`, abilitando flussi &quot;Accedi come cliente&quot; senza password per scenari di acquisto assistito dal venditore. <!-- ACCS-404 -->

Per istruzioni sull&#39;implementazione di questa funzionalità tramite API, consulta la documentazione [REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/) e [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token).

### Gestire gli account gift card tramite l’API REST

È ora possibile creare, aggiornare, eliminare e interrogare [account gift card](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/) tramite l&#39;API REST. Inoltre, il supporto per l&#39;importazione in blocco JSON è disponibile tramite l&#39;endpoint `/V1/import/json`, consentendo alle integrazioni di terze parti di sincronizzare in modo programmatico le gift card. <!-- ACCS-476 -->

### Attivare le e-mail transazionali tramite l’API REST

Un nuovo endpoint REST API (`POST /V1/custom-email/send`) consente di [attivare le e-mail transazionali](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) su richiesta specificando un ID modello e-mail, un indirizzo e-mail del destinatario e variabili modello. L’API supporta array nidificati come variabili modello per contenuti e-mail complessi. <!-- ACCS-325, ACCS-481 -->

### Iscriviti al webhook di recupero tariffe spedizione fuori processo

Il webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` è ora disponibile nell&#39;elenco dei webhook di amministrazione in [!DNL Adobe Commerce as a Cloud Service]. Utilizzala per implementare [metodi di spedizione personalizzati](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods). <!-- ACCS-478 -->

### Caricare PDF e altri file tramite gli attributi del prodotto

Un nuovo &quot;file&quot; [Tipo di input attributo](https://experienceleague.adobe.com/it/docs/commerce-admin/catalog/product-attributes/attributes-input-types) consente di creare set di attributi in cui è possibile caricare file, ad esempio PDF, in singoli prodotti. Puoi configurare le estensioni di file consentite e la dimensione massima del file passando a [!UICONTROL **Archivi**] > [!UICONTROL **Configurazione**] > [!UICONTROL _Catalogo_] > [!UICONTROL **Attributi del file di prodotto**]. <!-- ACCS-535, ACCS-565 -->

### Configurare gli attributi personalizzati della società

Gli amministratori ora possono gestire gli attributi personalizzati della società nella pagina di modifica della società in [!DNL Commerce Admin]. Gli attributi personalizzati possono essere configurati, salvati e convalidati dall&#39;interfaccia utente di amministrazione per [!DNL Adobe Commerce as a Cloud Service].

Per configurare gli attributi personalizzati della società, passa a [!UICONTROL **Clienti**] > [!UICONTROL **Società**] e seleziona una società per aprire la pagina di modifica. Quindi seleziona la scheda [!UICONTROL **Attributi personalizzati**] per aggiungere nuovi attributi.
<!-- ACCS-294 -->

### Iscriviti agli avvisi su prezzi e azioni tramite GraphQL

Gli storefront EDS ora funzionano con [avvisi di prezzo e scorte](https://experienceleague.adobe.com/it/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup). <!-- ACCS-334 -->

Inoltre, esistono diverse nuove mutazioni di GraphQL per abbonarsi e annullare l’abbonamento agli avvisi sui prezzi e sulle azioni:

+++Nuove mutazioni GraphQL

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* Il ruolo aziendale [!UICONTROL Sales] > [!UICONTROL View Orders] ora funziona come previsto. <!-- ACCS-604 -->

* L&#39;attributo di estensione del cliente `last_login_at` è ora disponibile tramite l&#39;API REST, consentendo alle integrazioni di recuperare la data di accesso più recente per ogni cliente. <!-- ACCS-555 -->

* È stato risolto un problema relativo ai suggerimenti del modulo di integrazione [!DNL AEM Assets]. <!-- ACCS-209 -->

* È stato risolto un problema che causava un errore in seguito alle azioni di assegnazione e annullamento dell’assegnazione di società in blocco sulla griglia del catalogo condiviso. <!-- CCSAAS-4614 -->

* È stato risolto un problema a causa del quale la determinazione del prezzo del carrello personalizzato veniva sovrascritta quando lo stesso prodotto veniva aggiunto nuovamente al carrello con una quantità o un prezzo personalizzato diverso. <!-- ACCS-529 -->

* Gli UID delle voci dell’elenco richieste di acquisto ora sono coerenti con gli UID del carrello e delle voci dell’elenco dei desideri. <!-- ACCS-349 -->

* È stato corretto un timeout della pagina di modifica del prodotto che poteva verificarsi con cataloghi condivisi di grandi dimensioni. <!-- CCSAAS-4657 -->

* Riabilitazione degli endpoint REST API GET `/V1/directory/countries` e GET `/V1/directory/countries/:countryId` per le integrazioni amministratore, consentendo ai client di cercare dati validi per paese e area geografica. <!-- ACCS-518 -->

* È stato risolto un problema di timeout che poteva verificarsi nell’API REST quando un utente disponeva di un catalogo condiviso di grandi dimensioni. <!-- ACCS-4657 -->

* È stato risolto un problema a causa del quale le aziende B2B bloccate potevano comunque aggiungere prodotti al carrello. <!-- ACCS-552 -->

* Se si dispone di una grande quantità di dati sulle griglie Cliente o Società, i pulsanti di esportazione non sono più disponibili per evitare errori. <!-- ACCS-320 -->

* È stato risolto un problema che impediva la corretta visualizzazione delle dimensioni dei file allegati. <!-- ACCS-566 -->

* È stato risolto un problema relativo alla creazione e all&#39;eliminazione dei tipi di attributi &quot;File&quot; in [!DNL Commerce Admin]. <!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## Marzo 2026 - #1 sulla versione

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione di [!DNL Adobe Commerce as a Cloud Service] il 9 marzo 2026.

>[!BEGINSHADEBOX]

### Strumenti e tutorial di codifica di IA per App Builder

È ora possibile utilizzare gli strumenti per sviluppatori di codifica [AI](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"} per creare nuove applicazioni [!DNL App Builder] e convertire le estensioni PHP [!DNL Adobe Commerce] esistenti in applicazioni [!DNL App Builder]. Sono disponibili i seguenti tutorial per dimostrare come utilizzare gli strumenti:

* [Prerequisiti del tutorial](./tutorials/tutorial-prerequisites.md)
* [Esercitazione sull’estensione delle valutazioni](./tutorials/ratings-extension.md)
* [Esercitazione sull’estensione del metodo di spedizione](./tutorials/shipping-method-extension.md)

### Accedere alla gestione delle app App Builder tramite l’amministratore

[!DNL Commerce Admin] ora include una voce di menu che si collega a [Gestione app](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}, una shell unificata per la gestione di [!DNL App Builder] app associate all&#39;istanza di Commerce. Questa aggiunta è basata sull’ultimo aggiornamento SDK dell’interfaccia utente di amministrazione. <!-- CEXT-5755 -->

### Richiedi modifica limite creazione entità

In precedenza, il limite del numero di siti web, store e visualizzazioni dello store era limitato a 50. È ora possibile inviare una [richiesta di supporto](https://experienceleague.adobe.com/home?lang=it&support-tab=home#support) per modificare questi limiti, se necessario. <!-- ACCS-398 -->

### Personalizzare i messaggi di autenticazione della vetrina con codici di errore strutturati

La mutazione di GraphQL [`generateCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"} ora restituisce codici di errore digitati insieme ai messaggi di errore, consentendo a storefront di visualizzare messaggi di interfaccia utente specifici per motivo dell&#39;errore. I codici di errore disponibili includono: `CUSTOMER_MISSING_EMAIL`, `CUSTOMER_MISSING_PASSWORD`, `CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`, `CUSTOMER_ACCOUNT_NOT_CONFIRMED` e `CUSTOMER_GENERIC_ERROR`. <!-- ACCS-301 -->

### Inviare promemoria e-mail automatizzati per l’inattività del carrello e della lista dei desideri

Il modulo [Promemoria e-mail](https://experienceleague.adobe.com/it/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) (`Magento_Reminder`) è ora attivo in [!DNL Adobe Commerce as a Cloud Service]. Consente ai commercianti di creare regole di promemoria automatizzate che attivano le e-mail ai clienti in base all’inattività del carrello e della lista dei desideri. <!-- CCSAAS-4597 -->

### Webhook eventi di eliminazione categoria per iscrizione

Il webhook `observer.catalog_category_delete_before` è ora disponibile in [!DNL Adobe Commerce as a Cloud Service]. Utilizzalo per eseguire la logica prima che una categoria venga eliminata. <!-- CEXT-5862 -->

### Tracciare gli ordini degli ospiti inviati tramite e-mail registrata

Una nuova configurazione facoltativa a livello di negozio consente ai clienti di [tenere traccia degli ordini dei clienti](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails) che hanno effettuato. Ciò si applica se l’ordine è stato effettuato utilizzando un indirizzo e-mail che corrisponde a un account cliente registrato. <!-- ACCS-289 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un problema che impediva ad alcuni amministratori dell’organizzazione di accedere in modo errato alle istanze del tenant senza diritti per tenant. <!-- ACCS-335 -->

* È stato risolto un problema che poteva provocare la disconnessione di un utente da [!DNL Commerce Admin] quando apportava modifiche a un catalogo condiviso. <!-- ACCS-318 -->

* È stato risolto un problema che causava la visualizzazione errata di alcuni campi webhook nell&#39;interfaccia utente [!DNL Commerce Admin]. <!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## Febbraio 2026 - #2 sulla versione

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione di [!DNL Adobe Commerce as a Cloud Service] il 24 febbraio 2026.

>[!BEGINSHADEBOX]

### Inviare campi di contesto con eventi commerciali

[!DNL Adobe Commerce as a Cloud Service] ora supporta [campi di contesto](https://developer.adobe.com/commerce/extensibility/events/context-fields) nei payload dell&#39;evento, consentendo di includere dati che non fanno parte dell&#39;evento per impostazione predefinita. <!-- CEXT-5713 -->

### Iscriviti agli eventi di salvataggio degli elementi del preventivo utilizzando un nuovo webhook

Il webhook `observer.sales_quote_item_save_before` è ora disponibile in [!DNL Adobe Commerce as a Cloud Service]. Utilizzarlo per eseguire la logica prima del salvataggio di un preventivo. <!-- ACCS-346 -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato corretto un errore che poteva causare problemi di visualizzazione nell&#39;elenco prodotti [!DNL Commerce Admin]. L’elenco dei prodotti ora limita il numero di cataloghi condivisi visualizzati per migliorare le prestazioni. <!-- CCSAAS-1242 -->

* È stato corretto un errore di GraphQL che poteva impedire l’aggiunta di gift card personalizzabili al carrello. <!-- ACCS-313 -->

>[!ENDSHADEBOX]

## Febbraio 2026 - #1 sulla versione

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione di [!DNL Adobe Commerce as a Cloud Service] il 10 febbraio 2026.

>[!BEGINSHADEBOX]

### Personalizza i metodi di spedizione e visualizza i rapporti dell’amministratore

Sono stati apportati i seguenti miglioramenti a [!DNL Commerce Admin]:

* Sono stati migliorati [i payload del webhook di spedizione](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload) out-of-process per includere gli attributi personalizzati dell&#39;indirizzo di spedizione. Questa modifica consente ai commercianti di implementare metodi di spedizione personalizzati. <!-- ACCS-235 -->

* È stato aggiunto l&#39;accesso ai report dell&#39;amministratore, inclusi i report per [Clienti](https://experienceleague.adobe.com/it/docs/commerce-admin/start/reporting/customer-reports), [Marketing](https://experienceleague.adobe.com/it/docs/commerce-admin/start/reporting/marketing-reports), [Prodotti](https://experienceleague.adobe.com/it/docs/commerce-admin/start/reporting/product-reports) e [Vendite](https://experienceleague.adobe.com/it/docs/commerce-admin/start/reporting/sales-reports). <!-- CCSAAS-3085 -->

>[!NOTE]
>
>I report non disponibili in [!DNL Adobe Commerce as a Cloud Service] sono etichettati solo come PaaS ([!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."}).

### Acquisire gli importi delle fatture personalizzate tramite API REST

L&#39;API Fattura ora supporta [importi di acquisizione personalizzati](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts) utilizzando gli attributi di estensione. <!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>A causa di restrizioni legali, l&#39;importo di cattura personalizzato è disponibile solo nell&#39;area Nord America (NA) e in altre aree geografiche in cui è consentita la sovrascrittura dei pagamenti.

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato corretto il filtro Griglia coupon per visualizzare tutti i coupon personalizzati creati tramite l’API o l’importazione. <!-- CCSAAS-4509 -->

* È stato risolto un problema in [!DNL Storefront Compatibility B2B Package] a causa del quale la mutazione `setNegotiableQuoteShippingAddress` non salvava gli indirizzi immessi manualmente nella rubrica del cliente, anche quando `save_in_address_book` era impostato su `true`. <!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* È stato risolto un problema che impediva la corretta visualizzazione delle immagini del prodotto in [!DNL Edge Delivery Services] a causa di valori `no_selection` danneggiati negli attributi personalizzati relativi ai ruoli delle risorse. <!-- ACAP-1206 -->

* È stato risolto un problema che impediva agli account utente federati con valori di nome o cognome null di accedere all’amministratore di Commerce. <!-- ACCS-200 -->

* La configurazione di Asset Selector è stata semplificata fornendo automaticamente gli ID client IMS specifici per regione. I commercianti non dovranno più inviare ticket di supporto per configurare Asset Selector per la mappatura delle immagini delle categorie di prodotti con le risorse. Il sistema ora utilizza automaticamente gli ID client IMS dedicati basati sull’area geografica di Commerce. <!-- ACCS-175 -->

* Vari miglioramenti a livello di prestazioni e ottimizzazione. <!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## Gennaio 2026

[!BADGE Produzione]{type=Neutral tooltip="Gli elementi elencati sono attualmente disponibili negli ambienti di produzione."}

I seguenti elementi sono stati rilasciati negli ambienti di produzione di [!DNL Adobe Commerce as a Cloud Service] il 20 gennaio 2026.

>[!BEGINSHADEBOX]

### Eliminazioni B2B

Sono state apportate le seguenti modifiche ai componenti di rilascio B2B:

* [!DNL Commerce Storefront on Edge Delivery Services] ora include [componenti di eliminazione B2B](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). Sono ora disponibili i seguenti menu a discesa B2B:

  * **[Gestione società](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** - Abilita la gestione del profilo società e le autorizzazioni basate sui ruoli per le vetrine di Adobe Commerce.
  * **[Commutatore società](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** - Fornisce un componente dell&#39;interfaccia utente che consente agli utenti di passare da un&#39;azienda all&#39;altra a cui sono associati.
  * **[Ordini di acquisto](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** - Gestisce i flussi di lavoro degli ordini di acquisto, le regole di approvazione e la cronologia degli ordini di acquisto per le transazioni B2B.
  * **[Gestione dei preventivi](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** - Abilita i preventivi negoziabili per i clienti B2B con flussi di lavoro di richiesta, negoziazione e approvazione.
  * **[Elenchi di richieste](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** - Fornisce gli strumenti per la creazione e la gestione degli elenchi di richieste per acquisti ripetuti e ordini in blocco.

* È stato rilasciato il pacchetto di compatibilità per la vetrina B2B. Questo pacchetto migliora lo schema GraphQL B2B di [!DNL Adobe Commerce] per migliorare lo sviluppo dei sistemi B2B.

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### Collegamenti cliccabili ai tracker di spedizione esterni

Trasforma i numeri di tracciamento della spedizione inclusi nelle e-mail dei clienti da testo normale in collegamenti cliccabili [abilitando gli URL di tracciamento personalizzati](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls). Questa funzionalità è supportata per USPS, UPS, FedEx e DHL. <!-- See PR #716 in commerce-admin -->

### Supporto di Google reCAPTCHA Enterprise

[!DNL Adobe Commerce as a Cloud Service] storefront ora supportano [reCAPTCHA Enterprise](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise). Questa funzione offre una protezione avanzata dei bot utilizzando l’analisi adattiva dei rischi e l’apprendimento automatico per distinguere con precisione gli utenti umani dai bot automatizzati. Rafforza la sicurezza del sito, impedisce le attività fraudolente e riduce lo spam e gli abusi per mantenere un’esperienza di acquisto affidabile. <!-- CCSAAS-4242 -->

### Accesso amministratore specifico per istanza

Ora puoi [assegnare agli utenti l&#39;accesso](./user-management.md#add-users) alle singole [!DNL Adobe Commerce as a Cloud Service] istanze in Admin Console. <!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### Osservabilità

Utilizzando [!DNL App Builder], è possibile ottenere una visibilità più approfondita nell&#39;istanza [!DNL Adobe Commerce as a Cloud Service] con [osservabilità OpenTelemetry](https://developer.adobe.com/commerce/extensibility/observability/), ora disponibile automaticamente. OpenTelemetry fornisce metriche, registri e tracce che consentono di monitorare le prestazioni, risolvere più rapidamente i problemi e ottimizzare la vetrina. Questa funzionalità consente di ottenere informazioni proattive sullo stato del sistema e migliora l’affidabilità per i clienti.

>[!NOTE]
>
>L&#39;osservabilità OpenTelemetry richiede l&#39;utilizzo di [!DNL App Builder] o altre offerte di estendibilità fuori processo (OOPE).

### Determinazione prezzi a livello per le regole di prezzo catalogo

È ora possibile combinare gli sconti per prezzi su più livelli con gli sconti delle regole di catalogo utilizzando [regole di prezzo catalogo](https://experienceleague.adobe.com/it/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules). Questo miglioramento consente di creare strategie di prezzo più dinamiche e competitive, premiando gli acquisti in blocco e applicando contemporaneamente sconti promozionali. Il risultato è una maggiore flessibilità per attrarre clienti, aumentare il valore dell&#39;ordine e favorire le conversioni.<!-- See PR #708 in commerce-admin -->

### Miglioramenti e correzioni di bug

In questa versione sono inclusi i miglioramenti, le ottimizzazioni e le correzioni di bug seguenti:

* È stato risolto un errore che poteva verificarsi durante il caricamento di un file in S3. <!-- CCSAAS-4189 -->

* È stato risolto un errore `User is not entitled to access this instance` che poteva verificarsi quando si accedeva all&#39;amministrazione di Commerce o all&#39;API REST. <!-- CCSAAS-4324 -->

* È stato corretto un errore che si verificava durante l’anteprima o l’accodamento di una newsletter dalla griglia del modello della newsletter. <!-- CCSAAS-4398 -->

* È stato corretto un errore `404` che si verificava facendo clic sul pulsante [!UICONTROL **Ricarica dati**] nel dashboard di amministrazione. <!-- CCSAAS-4468 -->

* È stato risolto un problema a causa del quale gli attributi personalizzati del prodotto non venivano aggiornati tramite l&#39;API REST quando [!DNL AEM Assets integration] era abilitato e il prodotto conteneva immagini. <!-- ACAP-1178 -->

* Vari miglioramenti a livello di prestazioni e ottimizzazione.
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## Novembre 2025

>[!BEGINSHADEBOX]

### Miglioramenti

* [Gestione utenti](./user-management.md) — È stato modificato il ruolo di **Amministratore prodotto** in Admin Console per aggiornare automaticamente l&#39;accesso degli utenti all&#39;Amministratore Commerce. <!-- CCSAAS-3012 -->

* È stata aggiunta la possibilità di caricare e recuperare in Amazon S3 allegati di preventivi negoziabili nonché file e immagini associati a clienti e indirizzi dei clienti utilizzando URL prefirmati in [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/) e [REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/). Con REST è possibile caricare anche immagini di categorie. <!-- CCSAAS-3250 -->

* Sono stati aggiunti gli endpoint `POST /V1/customers` e `PUT /V1/customers/{customerId}` all&#39;[API REST](https://developer.adobe.com/commerce/webapi/rest/reference/) per creare e aggiornare i clienti. Questi endpoint richiedono l’autorizzazione IMS. <!-- CCSAAS-3112 -->

* È stata aggiunta la mutazione [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token), che richiede l&#39;indirizzo e-mail di un acquirente e una password monouso (OTP) e riceve in cambio un token cliente. Questa mutazione viene generalmente utilizzata in scenari in cui un cliente deve eseguire l’autenticazione utilizzando un OTP inviato alla propria e-mail o al proprio telefono.

* Se un indirizzo definito nella schermata di configurazione [!UICONTROL **Archivia indirizzi e-mail**] nell&#39;amministratore contiene un valore che termina con `example.com`, Commerce non invia e-mail a questo indirizzo. Il sistema invece registra che l’e-mail non è stata inviata.  <!-- CCSAAS-3533 -->

#### Attributi ordine personalizzati

* Gli utenti amministratori ora possono visualizzare e modificare [attributi dell&#39;ordine personalizzati](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes) direttamente dalle schermate Visualizzazione ordine, Modifica e Crea nel pannello Amministratore. Questo miglioramento migliora la gestione dei dati degli ordini personalizzati creati tramite GraphQL. <!-- CEXT-5044 -->

>[!ENDSHADEBOX]
