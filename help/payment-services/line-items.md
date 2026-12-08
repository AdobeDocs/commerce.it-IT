---
title: Elementi riga per [!DNL Payment Services]
description: Scopri gli elementi riga per [!DNL Payment Services] e come visualizzare gli elementi riga nel dashboard esercente.
feature: Payments, Paas, Saas
role: User
exl-id: f690ff94-f83d-4525-9d52-1dea25a71060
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 0%
---
# Elementi riga per [!DNL Payment Services]

Gli elementi riga per [!DNL Payment Services] sono gli elementi inclusi in un ordine. Queste voci forniscono informazioni quali:

* Dettagli prodotto
* Quantità
* Prezzo (comprese tasse, sconti e altre informazioni rilevanti)

Queste informazioni sono utili per il servizio clienti, la gestione degli ordini e la fatturazione corretta.

## Configurare gli elementi riga

[!DNL Payment Services] abilita gli elementi riga per impostazione predefinita. Per configurarne le impostazioni, segui la procedura riportata di seguito:

1. Nella barra laterale _Admin_, passa a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Vai a **[!UICONTROL Sales]** e seleziona **[!UICONTROL Payment Methods]**.

1. Espandere la sezione _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Nella sezione _[!UICONTROL Payment Services]_, espandere la sezione&#x200B;_[!UICONTROL Line Items]_.

1. Per **[!UICONTROL Line Items Enabled]**, selezionare `Yes` per abilitare (impostazione predefinita) o `No` per disabilitare gli elementi riga.

1. Fai clic su **[!UICONTROL Save Config]** per salvare le modifiche.

>[!IMPORTANT]
>
> Se disponi di estensioni di terze parti che aggiungono agli ordini tariffe personalizzate (come le tariffe di gestione), potresti dover disabilitare le voci. [!DNL Payment Services] calcola gli articoli linea in base ai componenti ordine standard di Commerce (articoli, imposte, spedizione e sconti). Le commissioni di terze parti non riconosciute da [!DNL Payment Services] possono causare una mancata corrispondenza tra il totale della riga e il totale dell&#39;ordine, che potrebbe impedire il completamento dell&#39;estrazione.

## Visualizza righe

Per visualizzare gli elementi riga:

1. Passa alla [dashboard esercente PayPal](https://www.paypal.com/merchant/){target=_blank}.

1. Fai clic su **Attività** > **Tutte le transazioni**.

1. Select l’ordine desiderato e visualizzarne gli elementi:

   > Esempio di elementi riga nella vista del dashboard acquirente

   ![Visualizzazione elementi riga](assets/paypal-shopper-dashboard-line-items-view.png){width="500" zoomable="yes"}

## Attributi degli elementi riga

Le voci vengono generate quando l&#39;ordine viene effettuato tramite Adobe Commerce e le informazioni vengono inviate a PayPal, con i seguenti attributi:

| Attributo | Tipo di dati | Descrizione |
| --- | --- | --- |
| `name` | Stringa! | Il nome dell&#39;elemento. Se un articolo ha più di una linea a causa di quantità multiple o di un problema di arrotondamento delle imposte, il nome dell&#39;articolo rimane invariato per tutte le linee, ma il prezzo visualizzato può variare leggermente a causa dell&#39;arrotondamento. |
| `unit_amount` | Oggetto! | Il prezzo o il tasso unitario dell&#39;articolo. Include i seguenti attributi: `currency_code` e `value`. |
| `tax` | Oggetto | Imposta sull&#39;articolo per ogni unità. Include i seguenti attributi: `currency_code` e `value`. |
| `quantity` | Stringa! | Quantità dell&#39;articolo. Sarà un numero intero. |
| `description` | Stringa | Descrizione dettagliata dell&#39;articolo. |
| `sku` | Stringa | L&#39;unità di gestione delle scorte (o SKU) dell&#39;articolo. |
| `url` | Stringa | `URL` per l&#39;elemento da acquistare. Visibile all&#39;acquirente e utilizzato nelle esperienze dell&#39;acquirente. |
| `upc` | Oggetto | Codice universale del prodotto (o UPC) dell’articolo. |
| `category` | Stringa | Tipo di categoria dell&#39;articolo. |

### Attributi `unit_amount`

L&#39;oggetto `unit_amount` contiene i seguenti attributi:

| Attributo | Tipo di dati | Descrizione |
| --- | --- | --- |
| `currency_code` | Stringa! | Codice valuta ISO-4217 di [tre caratteri](https://developer.paypal.com/api/codes/currency) che identifica la valuta. |
| `value` | Stringa! | Indica il valore dell&#39;elemento. `currency_code` determina il numero richiesto di cifre decimali, se presenti. |

### Attributi `tax`

L&#39;oggetto `tax` contiene i seguenti attributi:

| Attributo | Tipo di dati | Descrizione |
| --- | --- | --- |
| `currency_code` | Stringa! | Codice valuta ISO-4217 di [tre caratteri](https://developer.paypal.com/api/codes/currency) che identifica la valuta. |
| `value` | Stringa! | Indica il valore dell&#39;elemento. Dipende da ogni `currency_code` per il numero richiesto di cifre decimali. |

### Attributi `upc`

L&#39;oggetto `upc` contiene i seguenti attributi:

| Attributo | Tipo di dati | Descrizione |
| --- | --- | --- |
| `type` | stringa! | Il tipo di UPC. |
| `code` | stringa! | Il codice prodotto UPC dell’articolo. |

+++Esempio di elementi riga

```json
{
    "name": "Crown Summit Backpack - 1",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD"
        "value": "3.13"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
},
{
    "name": "Crown Summit Backpack - 2",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD",
        "value": "3.14"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
}
```

+++

Per ulteriori informazioni su questi campi e sulle relative limitazioni, consulta la [documentazione per gli sviluppatori di PayPal sulle righe](https://developer.paypal.com/api/orders/v2/definitions/line_item){target=_blank}.

## Gestisci righe

Adobe Commerce [calcola l&#39;imposta in base all&#39;importo totale per ogni riga](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/taxes/taxes#warning-messages){target=_blank}. Ciò può causare problemi di arrotondamento se vengono ordinate più quantità dello stesso articolo o se nel catalogo vengono visualizzati prezzi comprensivi di imposte. In questi casi, la quantità totale può essere divisa in due righe, ma la quantità sarà uguale al totale degli articoli ordinati.

> Esempio di elementi riga con problemi di arrotondamento nella vista dashboard esercente

![Visualizzazione elementi riga](assets/line-items-example.png){width="600" zoomable="yes"}

+++Come Adobe Commerce calcola un problema di arrotondamento nelle righe

Gli elementi riga per [!DNL Payment Services] risolvono questo problema di arrotondamento in modo che il valore `unit_amount` o `unit_tax` corrisponda all&#39;importo totale per l&#39;ordine. Per risolvere il problema di arrotondamento, un elemento può essere diviso in due righe:

* Quando il problema di arrotondamento viene visualizzato su `unit_amount`, l&#39;esercente rileva una differenza di prezzo su questa linea aggiuntiva.
* Quando il problema di arrotondamento viene visualizzato su `unit_tax`, non verrà visualizzata alcuna differenza sui singoli elementi di riga perché `tax` non è visualizzato nella griglia, ma solo come totale nella parte inferiore.

+++
