---
title: Connetti un catalogo [!DNL Adobe Commerce] a [!DNL Adobe Brand Visibility]
description: Connetti un catalogo Adobe Commerce su infrastruttura cloud, locale o Adobe Commerce as a Cloud Service a [!DNL Adobe Brand Visibility] prima di esaminare le opportunità.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# Connetti un catalogo [!DNL Adobe Commerce] a [!DNL Adobe Brand Visibility]

Configura una connessione per la visualizzazione archivio in modo che [!DNL Adobe Brand Visibility] possa accedere al catalogo [!DNL Adobe Commerce]. L’arricchimento del catalogo approvato viene applicato ai campi prodotto in questo catalogo.

Questi passaggi sono gli stessi per [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o on-premise e per [!DNL Adobe Commerce as a Cloud Service].

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## Prima di iniziare {#before-you-begin}

Completa i [prerequisiti](../prerequisites.md) e ottieni quanto segue dal tuo amministratore Commerce:

- URL visualizzazione archivio
- ID ambiente
- Codice del sito web, codice del negozio e codice della vista del negozio
- Chiave API
- Nome host ed endpoint [!DNL Adobe Commerce], se richiesto dall&#39;ambiente

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## Aggiungi una visualizzazione store {#add-store-view}

1. In [!DNL Adobe Brand Visibility], nella barra a sinistra, vai a **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Trova il brand da configurare, quindi fai clic sulla relativa icona a forma di matita.

   ![Scheda marchio nella gestione Marchi con l&#39;icona di modifica della matita evidenziata](../assets/brand-management-edit-icon.png)

1. Fare clic su **[!UICONTROL Manage connections]**.
1. Selezionare la scheda **[!UICONTROL Commerce]**, quindi fare clic su **[!UICONTROL Add Store View]**.

   ![Modulo di configurazione Commerce con i campi obbligatori URL visualizzazione archivio, ID ambiente, Codice sito Web, Codice archivio e Codice visualizzazione archivio](../assets/abv-commerce-paas-config.png)

1. Compila i campi. Vedi [Descrizioni campi](#commerce-connection-fields).
1. Fare clic su **[!UICONTROL Save]**.

Per rimuovere una configurazione della visualizzazione archivio, aprire la relativa voce e fare clic su **[!UICONTROL Delete]**.

## Descrizioni dei campi {#commerce-connection-fields}

| Campo | Obbligatorio | Descrizione |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Sì | URL storefront per la visualizzazione archivio, inclusi eventuali prefissi delle impostazioni locali o del percorso, ad esempio `https://brand.example.com/fr/`. |
| [!UICONTROL Environment ID] | Sì | Identifica l&#39;ambiente [!DNL Adobe Commerce] a cui [!DNL Adobe Brand Visibility] si connette. |
| [!UICONTROL Website Code] | Sì | Codice per il sito Web [!DNL Adobe Commerce]. |
| [!UICONTROL Store Code] | Sì | Codice per l&#39;archivio [!DNL Adobe Commerce]. |
| [!UICONTROL Store View Code] | Sì | Codice per la visualizzazione archivio [!DNL Adobe Commerce]. |
| [!UICONTROL Host Name] | No | Nome host dell&#39;istanza [!DNL Adobe Commerce]. |
| [!UICONTROL Adobe Commerce Endpoint] | No | URL dell&#39;istanza [!DNL Adobe Commerce]. |
| [!UICONTROL API Key] | Sì | Autentica le richieste a [!DNL Adobe Commerce] API. Fare clic su **[!UICONTROL Copy]** per copiare la chiave salvata. |

## Passaggio successivo {#next-steps}

[Rivedi opportunità di arricchimento](../enrich-products/overview.md).
