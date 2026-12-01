---
title: Arricchimento del catalogo prodotti
description: Scopri come [!DNL Adobe Brand Visibility] arricchisce i nomi e le descrizioni dei prodotti, come verificare gli aggiornamenti nel catalogo e come altri processi di acquisizione interagiscono con essi.
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# Arricchimento del catalogo dei prodotti

L’opportunità di arricchimento del catalogo dei prodotti trova prodotti i cui nomi e descrizioni sono troppo generici, troppo tecnici o troppo ambigui per l’interpretazione da parte di modelli in linguaggio di grandi dimensioni (LLM). [!DNL Adobe Brand Visibility] utilizza i dati del catalogo connesso per generare suggerimenti più chiari e completi.

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

Per rivedere e distribuire i suggerimenti, vedere [Arricchire il catalogo dei prodotti](https://experienceleague.adobe.com/it/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog) nella documentazione di [!DNL Adobe Brand Visibility]. Questa pagina spiega cosa accade nel catalogo dopo la distribuzione.

## Dove va l’arricchimento implementato {#where-enrichment-goes}

| Origine catalogo | Risultato |
| --- | --- |
| [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o locale oppure [!DNL Adobe Commerce as a Cloud Service] | Il nome e la descrizione arricchiti vengono applicati al prodotto nel catalogo [!DNL Adobe Commerce]. |
| [!DNL Adobe Commerce Optimizer] | I valori arricchiti sono archiviati nel livello [!DNL Adobe Brand Visibility]. Il catalogo di base è invariato. |
| Piattaforma commerce di terze parti | I valori arricchiti sono archiviati nel livello [!DNL Adobe Brand Visibility] in [!DNL Adobe Commerce Optimizer]. L&#39;[integrazione di sincronizzazione](../connect-to-abv/third-party/sync-back.md) li scrive nella piattaforma. |

## Verifica aggiornamenti catalogo {#verify-catalog-updates}

Dopo aver distribuito un arricchimento in [!DNL Adobe Brand Visibility], verificare il prodotto nel catalogo.

### [!DNL Adobe Commerce] catalogo {#verify-commerce}

Questi passaggi si applicano a [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o on-premise e a [!DNL Adobe Commerce as a Cloud Service].

1. Accedere all&#39;amministratore [!DNL Adobe Commerce].
1. Vai a **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Cerca lo SKU, utilizzando i filtri e il selettore della vista archivio in base alle esigenze.
1. Apri il prodotto in modalità di modifica.

   Il modulo del prodotto mostra il nome del prodotto arricchito.

   ![Campo nome prodotto dopo [!DNL Adobe Brand Visibility] arricchimento](../assets/abv-admin-name.png)

1. Espandere **[!UICONTROL Content]** e individuare il campo di descrizione.

   Se hai implementato modifiche alla descrizione, viene visualizzata la descrizione arricchita.

   ![Campo descrizione dopo [!DNL Adobe Brand Visibility] arricchimento](../assets/abv-admin-description.png)

Per mantenere un valore immesso manualmente invece dell&#39;arricchimento, selezionare **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** o **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**.

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

Leggi il prodotto tramite una visualizzazione catalogo che include il livello [!DNL Adobe Brand Visibility]. La risposta restituisce il catalogo di base con il nome arricchito e la descrizione uniti in. Per un esempio di query, vedere [Leggi il prodotto arricchito](../connect-to-abv/third-party/sync-back.md#build-sync-back-app).

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### Piattaforma commerce di terze parti {#verify-third-party}

1. Verificare i valori arricchiti in [!DNL Adobe Commerce Optimizer], come descritto nella sezione precedente.
1. Conferma che l’integrazione di sincronizzazione ha ricevuto l’evento catalogo e ha scritto i valori arricchiti nel campo scelto sulla piattaforma.

### Vetrina {#verify-storefront}

Cerca lo SKU nella vetrina e apri la pagina dei dettagli del prodotto. Verifica che il nome e la descrizione corrispondano all’arricchimento approvato. Controlla anche i canali a valle che utilizzano gli stessi campi catalogo.

## Ripristino dello stato precedente di un arricchimento {#rollback}

Ripristino dello stato precedente l&#39;arricchimento in [!DNL Adobe Brand Visibility].

- **[!DNL Adobe Commerce Optimizer]e terze parti:** [!DNL Adobe Commerce Optimizer] rimuove il valore del livello, pertanto la vista catalogo restituisce il valore di base originale. Per una piattaforma di terze parti, l’integrazione di sincronizzazione riscrive il valore originale. Vedi [Gestione rollback](../connect-to-abv/third-party/sync-back.md#handle-rollback).
- **[!DNL Adobe Commerce]sull&#39;infrastruttura cloud o locale oppure [!DNL Adobe Commerce as a Cloud Service]:** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## Override e acquisizione del catalogo {#overrides-ingestion}

Per un catalogo [!DNL Adobe Commerce], altri processi, come le chiamate API REST, le importazioni CSV, i feed PIM e le modifiche manuali in Admin, possono aggiornare gli stessi campi prodotto di [!DNL Adobe Brand Visibility].

| Cosa succede | Risultato |
| --- | --- |
| Un processo esterno invia il valore esistente **prima** della distribuzione | Il valore distribuito tramite [!DNL Adobe Brand Visibility] rimane attivo. L’opportunità non viene ripristinata automaticamente. |
| Un processo esterno invia un valore **new** | [!DNL Adobe Commerce] accetta il nuovo valore. [!DNL Adobe Brand Visibility] contrassegna l&#39;opportunità come **[!UICONTROL Stale]**. |
| Qualcuno modifica il valore manualmente in Admin | Il valore Admin ha la precedenza. [!DNL Adobe Brand Visibility] contrassegna l&#39;opportunità come **[!UICONTROL Stale]**. Quando l&#39;analisi viene eseguita nuovamente, potete ridefinire la previsione dell&#39;opportunità o accettare un nuovo suggerimento. |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## Best practice {#best-practices}

- Documenta il sistema proprietario dei nomi e delle descrizioni dei prodotti per evitare conflitti con i processi PIM o di feed.
- Coordina le distribuzioni in blocco con i team SEO (Search Engine Optimization) e del brand.
- Risincronizza o rianalizza dopo le principali importazioni di catalogo in modo che le opportunità riflettano il catalogo corrente.

## Prova la demo {#demo}

Vedi l&#39;opportunità di arricchimento del catalogo prodotti nell&#39;[ambiente demo Frescopa](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3).

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
