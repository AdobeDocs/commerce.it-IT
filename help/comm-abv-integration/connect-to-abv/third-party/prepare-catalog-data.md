---
title: Preparare i dati del catalogo
description: Pianifica come mappare i dati di prodotti di terze parti al catalogo [!DNL Adobe Commerce Optimizer] in modo che [!DNL Adobe Brand Visibility] possa generare un arricchimento di alta qualità.
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# Preparare i dati del catalogo

[!DNL Adobe Brand Visibility] può utilizzare solo i dati inviati. Un catalogo completo in [!DNL Adobe Commerce Optimizer] produce un arricchimento migliore e aiuta gli agenti di intelligenza artificiale a far corrispondere i prodotti alle richieste degli acquirenti. Invia tutti i dati di prodotto che hai, non solo i campi obbligatori.

## Mappare tre tipi di informazioni sul prodotto {#map-information}

Gli agenti di intelligenza artificiale cercano tre tipi di informazioni sul prodotto. Pianifica la mappatura per coprire ciascuno di essi:

| Tipo | Cosa copre | Esempi | [!DNL Adobe Commerce Optimizer] campi |
| --- | --- | --- | --- |
| Core | Fatti di base | Nome, prezzo, disponibilità, descrizione, marchio, categoria | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| Significato e intento | Descrizione del prodotto e a chi serve | Pubblico, materiale, colore, misura, cura, compatibilità, casi d’uso | `attributes` (uno per caratteristica), `description` |
| Relazioni | Come si relazionano i prodotti | Varianti, prodotti simili, accessori, fasci | `configurations`, `links`, `bundles` |

Iniziare con una lingua e un set limitato di prodotti in una sandbox [!DNL Adobe Commerce Optimizer], quindi espandere.

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## Organizzazione dei dati del catalogo in [!DNL Adobe Commerce Optimizer] {#how-aco-organizes-data}

- Tutti i dati relativi a prodotti e prezzi vengono memorizzati in un unico catalogo di base.
- Ogni prodotto viene inviato una volta per origine catalogo, identificato da `source.locale`, ad esempio `en-US`. Se vendi in più lingue, invia una versione di ciascun prodotto per lingua.
- Prima di inviare i prodotti, definisci gli attributi di ciascuna lingua, inclusi il codice, l’etichetta, il tipo di dati e il comportamento di ricerca ed elenco.
- Categorie, listini prezzi e prezzi vengono inviati separatamente dai prodotti.
- Le visualizzazioni e i criteri del catalogo, creati nell&#39;interfaccia utente [!DNL Adobe Commerce Optimizer], controllano l&#39;origine del catalogo, i livelli e i sottoinsiemi di dati restituiti durante la lettura del catalogo.
- Acquisizione asincrona. L&#39;API accetta la richiesta (`{"status": "ACCEPTED", "acceptedCount": n}`) e la elabora in background. Utilizzare la pagina [!UICONTROL Data Sync] per confermare che i dati sono arrivati.

>[!IMPORTANT]
>
>Invia entità in questo ordine: metadati di attributi, categorie, prodotti, listini prezzi e prezzi. Attributi e categorie di riferimento dei prodotti. I prezzi fanno riferimento ai listini prezzi.

Per informazioni dettagliate, consulta la [[!DNL Adobe Commerce Optimizer] documentazione sull&#39;API di acquisizione dati](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api).

## Passaggio successivo {#next-step}

[Passaggio 1: inserire il catalogo](ingest-catalog.md)
