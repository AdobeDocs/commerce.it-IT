---
title: Connetti un catalogo [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]
description: Connettere un catalogo Adobe Commerce Optimizer, incluso quello contenente un catalogo di e-commerce di terze parti, a [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# Connetti un catalogo [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]

Aggiungi una visualizzazione archivio in [!DNL Adobe Brand Visibility], quindi collabora con il tuo Technical Account Manager per collegare il tuo tenant [!DNL Adobe Commerce Optimizer]. L&#39;arricchimento del catalogo approvato è archiviato in [!DNL Adobe Commerce Optimizer] come livello denominato [!DNL Adobe Brand Visibility]. Il catalogo di base rimane invariato.

>[!IMPORTANT]
>
>Se il catalogo proviene da una piattaforma commerce di terze parti, questo è il passaggio finale della [configurazione di terze parti](third-party/overview.md#implementation-lifecycle). Completa [Passaggio 1: acquisisci il catalogo](third-party/ingest-catalog.md) e [Passaggio 2: sincronizza prima i dati arricchiti](third-party/sync-back.md).

## Prima di iniziare {#before-you-begin}

- Completa i [prerequisiti](../prerequisites.md).
- Verificare che il catalogo sia disponibile e sincronizzato in [!DNL Adobe Commerce Optimizer].
- Disporre dell&#39;ID tenant, dell&#39;area geografica e del tipo di ambiente [!DNL Adobe Commerce Optimizer] (sandbox o produzione) da [!DNL Commerce Cloud Manager].

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## Aggiungi una visualizzazione store {#add-store-view}

1. In [!DNL Adobe Brand Visibility], nella barra a sinistra, vai a **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Trova il brand da configurare, quindi fai clic sulla relativa icona a forma di matita.

   ![Scheda marchio nella gestione Marchi con l&#39;icona di modifica della matita evidenziata](../assets/brand-management-edit-icon.png)

1. Fare clic su **[!UICONTROL Manage connections]**.
1. Selezionare la scheda **[!UICONTROL Commerce]**, quindi fare clic su **[!UICONTROL Add Store View]**.

   ![Modulo di configurazione Commerce](../assets/abv-commerce-config.png)

1. Compila i campi. Vedi [Descrizioni campi](#field-descriptions).
1. Fare clic su **[!UICONTROL Save]**.

Per rimuovere una configurazione della visualizzazione archivio, aprire la relativa voce e fare clic su **[!UICONTROL Delete]**.

## Connetti il tenant {#connect-tenant}

1. Rivolgiti al tuo Technical Account Manager per connettere il catalogo [!DNL Adobe Commerce Optimizer] al tuo tenant [!DNL Adobe Brand Visibility].
1. Attendere il completamento del processo di sincronizzazione o convalida iniziale prima di basarsi sui risultati del catalogo o del controllo per la visualizzazione archivio.
1. Verificare che i dati del catalogo e della vetrina siano disponibili in [!DNL Adobe Brand Visibility].

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## Descrizioni dei campi {#field-descriptions}

| Campo | Obbligatorio | Descrizione |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Sì | URL storefront per la visualizzazione archivio, inclusi eventuali prefissi delle impostazioni locali o del percorso, ad esempio `https://brand.example.com/` o `https://brand.example.com/fr/`. [!DNL Adobe Brand Visibility] tratta questo URL come nell&#39;ambito dei flussi di lavoro di catalogo e controllo. |
| [!UICONTROL Environment ID] | Sì | Identifica l&#39;ambiente [!DNL Adobe Commerce Optimizer] a cui [!DNL Adobe Brand Visibility] si connette. |
| [!UICONTROL Limit maximum characters for product name] | No | Numero massimo di caratteri per i suggerimenti di nomi di prodotto generati. |
| [!UICONTROL Limit maximum characters for product description] | No | Numero massimo di caratteri per i suggerimenti di descrizione del prodotto generati. |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## Passaggio successivo {#next-steps}

[Rivedi opportunità di arricchimento](../enrich-products/overview.md).
