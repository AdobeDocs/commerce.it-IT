---
title: 'Passaggio 1: inserire il catalogo'
description: Crea o distribuisci un'applicazione di acquisizione che invia un catalogo di e-commerce di terze parti a [!DNL Adobe Commerce Optimizer], quindi crea una visualizzazione catalogo.
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# Passaggio 1: inserire il catalogo

Crea o distribuisci un&#39;applicazione di acquisizione in [!DNL Adobe App Builder] che legge i dati di prodotto dalla piattaforma e li invia a [!DNL Adobe Commerce Optimizer]. Creare quindi una visualizzazione del catalogo utilizzata da [!DNL Adobe Brand Visibility] e dall&#39;applicazione di sincronizzazione per leggere il catalogo.

Prima di iniziare, [prepara i dati del catalogo](prepare-catalog-data.md).

![Schema dell&#39;applicazione di acquisizione del catalogo](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## Scegli il tuo approccio {#choose-approach}

| La tua piattaforma | Approccio |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | Utilizza il kit di avvio SFCC [!DNL Adobe Commerce Optimizer] ([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit)) e la cartuccia SFCC [!DNL Adobe Commerce Optimizer] ([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges)), entrambi disponibili su GitHub. |
| [!DNL SAP Commerce] | Un connettore predefinito è pianificato per l’inizio di dicembre 2026. |
| Qualsiasi altra piattaforma | Crea la tua applicazione di acquisizione in App Builder con il SDK [!DNL Adobe Commerce Optimizer]. Utilizza SFCC Starter Kit come riferimento. |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## Creare un’applicazione di acquisizione {#build-ingestion-app}

1. **Configura SDK.** Utilizzare il SDK TypeScript (`@adobe-commerce/aco-ts-sdk`) o Java SDK. Configura il client con le tue credenziali, l’ID tenant, l’area geografica e l’ambiente. SDK fornisce metodi di creazione, aggiornamento ed eliminazione per prodotti, metadati di prodotto, categorie, listini prezzi e prezzi.
1. **Mappa i dati.** Mappa i dati della piattaforma sullo schema [!DNL Adobe Commerce Optimizer], inclusi campi, attributi personalizzati, ruoli immagine, varianti e `variantReferenceId`, route di categorie e impostazioni internazionali. Mantieni la mappatura in un&#39;unica posizione nel codice in modo che sia facile da aggiornare.
1. **Invia entità nell&#39;ordine:** metadati attributo, categorie, prodotti, listini prezzi e prezzi.
1. **Implementare le modalità di sincronizzazione.** La maggior parte delle applicazioni di acquisizione fornisce tre servizi:

   | Modalità | Utilizzala per |
   | --- | --- |
   | Sincronizzazione completa | Carica l’intero catalogo la prima volta o ricrealo. |
   | Sincronizzazione delta | Invia solo le modifiche apportate dall&#39;ultima esecuzione. Pianificalo con un segnale di allarme App Builder, che corrisponde alla frequenza con cui cambia il catalogo. Il riferimento Salesforce viene eseguito ogni ora dopo 15 minuti. |
   | Sincronizzazione su richiesta | Invia un elenco specifico di SKU per test e correzioni. |

1. **Rileva modifiche per la sincronizzazione delta.** Utilizza le marche temporali dell’ultima modifica, un processo di tracciamento delle modifiche, un file di esportazione o webhook. Il riferimento Salesforce utilizza una cartuccia che tiene traccia degli oggetti modificati e li espone tramite un’API personalizzata.

## Verificare l’acquisizione {#verify-ingestion}

1. In [!DNL Adobe Commerce Optimizer], vai a **[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**.
1. Selezionare l&#39;origine del catalogo (impostazioni internazionali) inviata.
1. Verifica il numero totale di prodotti e di prodotti ricevuti di recente.
1. Cerca uno SKU e apri i dati JSON per verificare che i campi e gli attributi siano arrivati come previsto.

## Creare una vista catalogo {#create-catalog-view}

Nell&#39;interfaccia utente [!DNL Adobe Commerce Optimizer], creare una visualizzazione catalogo per l&#39;origine del catalogo inviata. Includere il livello [!DNL Adobe Brand Visibility] in modo che la lettura di un prodotto tramite la visualizzazione restituisca il nome e la descrizione arricchiti.

Prendi nota dell’ID della vista catalogo. È necessario eseguire i passaggi 2 e 3.

## Passaggio successivo {#next-step}

[Passaggio 2: sincronizzare i dati arricchiti](sync-back.md)
