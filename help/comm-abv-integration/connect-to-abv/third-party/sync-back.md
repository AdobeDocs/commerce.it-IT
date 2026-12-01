---
title: 'Passaggio 2: sincronizzare i dati arricchiti indietro'
description: Creare un'applicazione di sincronizzazione che ascolta gli eventi del catalogo [!DNL Adobe Commerce Optimizer] e scrive nomi e descrizioni di prodotti arricchiti nella piattaforma di terze parti.
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# Passaggio 2: sincronizzare i dati arricchiti

Quando si approva l&#39;arricchimento del catalogo in [!DNL Adobe Brand Visibility], viene scritto in [!DNL Adobe Commerce Optimizer] in un livello denominato [!DNL Adobe Brand Visibility]. Il catalogo di base rimane invariato. Un&#39;applicazione di sincronizzazione, un&#39;azione [!DNL Adobe I/O Runtime] in [!DNL Adobe App Builder], ascolta gli eventi del catalogo, legge il prodotto arricchito e scrive i campi modificati nella piattaforma.

![Schema dell&#39;applicazione di sincronizzazione del catalogo](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## Decidere dove vanno i dati arricchiti {#decide-destination}

Rispondi a queste domande prima di creare:

| Domanda | Perché è importante |
| --- | --- |
| Quale campo riceve la descrizione arricchita? | Molte piattaforme hanno descrizioni brevi, lunghe e meta. Scegli il campo che verrà visualizzato nella vetrina nella pagina del prodotto. |
| Come vengono memorizzate le lingue e un aggiornamento le sostituisce o unisce? | Determina se è necessario restituire tutte le impostazioni internazionali per ogni scrittura. |

## Creare l&#39;applicazione di sincronizzazione {#build-sync-back-app}

1. **Iscriviti agli eventi del catalogo.** Nel progetto [!DNL Adobe Developer Console], nella stessa area di lavoro dell&#39;azione Runtime, aggiungi una registrazione eventi:

   - Provider di eventi: `Commerce SaaS Catalog Events`
   - Evento: `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - Metodo di consegna: azione di runtime che punta all’azione di sincronizzazione

   L’evento è solo una notifica. Identifica lo SKU, l’origine del catalogo e il tipo di modifica, ma non contiene il contenuto del prodotto.

1. **Filtra eventi.** Il feed copre ogni modifica di prodotto sul tuo tenant, non solo l’arricchimento. Elabora un evento solo quando `instanceId` corrisponde all&#39;ID tenant e il livello è [!DNL Adobe Brand Visibility]. Ignora tutti gli altri.

1. **Leggi il prodotto arricchito.** Eseguire una query sull&#39;API GraphQL di merchandising [!DNL Adobe Commerce Optimizer] tramite la vista catalogo. L&#39;intestazione `AC-View-ID` seleziona la visualizzazione, che determina le impostazioni locali e i livelli restituiti:

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **Mappare, confrontare e scrivere.**

   - Mappare le impostazioni locali e i campi di [!DNL Adobe Commerce Optimizer] alle impostazioni locali della piattaforma e ai campi scelti.
   - Leggi i valori correnti dalla tua piattaforma. Scrivere solo campi diversi. Se non c&#39;è nulla di diverso, non fare nulla.
   - Scrivere solo le impostazioni locali interessate. Se, al momento dell’aggiornamento, l’API della piattaforma sostituisce un intero campo localizzato, tutti gli altri valori delle impostazioni internazionali vengono rimandati invariati, in modo che non vengano eliminati.
   - Esci o formatta il testo come previsto dalla piattaforma, ad esempio HTML nei campi di descrizione.

## Gestisci rollback {#handle-rollback}

Quando si esegue il rollback dell&#39;arricchimento in [!DNL Adobe Brand Visibility], [!DNL Adobe Commerce Optimizer] rimuove il livello e invia un evento di eliminazione. Consideralo come un aggiornamento: leggi di nuovo il prodotto attraverso la vista catalogo, che ora restituisce i valori di base originali, e riscrivi tali valori.

## Passaggio successivo {#next-step}

[Passaggio 3: Connetti [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]](../optimizer.md)
