---
title: Prerequisiti per l'integrazione [!DNL Adobe Brand Visibility]
description: Esaminare i requisiti di accesso, ambiente e vetrina per la connessione di un catalogo commerciale a [!DNL Adobe Brand Visibility].
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# Prerequisiti per l&#39;integrazione di [!DNL Adobe Brand Visibility]

Prima di connettere un catalogo, conferma questi requisiti. Per accedere all’integrazione del catalogo commerciale, contatta il tuo Technical Account Manager.

## Tutte le origini del catalogo {#all-sources}

- **Provisioning:** L&#39;organizzazione dispone del provisioning per [!DNL Adobe Brand Visibility] e dell&#39;autorizzazione per gestire le connessioni del marchio.
- **Ambito:** si sa a quale marchio e visualizzazione store connettersi, incluso l&#39;URL della vetrina e qualsiasi prefisso delle impostazioni locali o del percorso.
- **Ambiente:** sai se stai configurando un ambiente sandbox o di produzione. Non collegare progetti sandbox a dati Commerce di produzione a meno che ciò non sia intenzionale.
- **Ruoli:** I ruoli utente in [!DNL Adobe Experience Cloud] e Commerce assegnano alle persone che approvano le distribuzioni le autorizzazioni necessarie in entrambi i sistemi.
- **Crawlability:** i bot agentici e orientati verso LLM possono scansionare gli URL della vetrina che desideri analizzare. Regole robot, autenticazione, blocco geografico e personalizzazione intensiva possono ridurre la copertura. Vedi [Limiti e limiti](boundaries-limits.md#crawling).

## Requisiti specifici di Source {#source-specific}

| Origine catalogo | Requisiti aggiuntivi |
| --- | --- |
| [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o locale oppure [!DNL Adobe Commerce as a Cloud Service] | I servizi Commerce richiesti e la connettività al catalogo sono abilitati e integri. Un amministratore Commerce può fornire l’ID ambiente, il sito web, archiviare e archiviare i codici di visualizzazione e una chiave API. |
| [!DNL Adobe Commerce Optimizer] | Il catalogo è disponibile e sincronizzato in [!DNL Adobe Commerce Optimizer]. Il Technical Account Manager è disponibile per completare la connessione tenant. |
| Piattaforma commerce di terze parti | Un tenant [!DNL Adobe Commerce Optimizer], un progetto [!DNL Adobe Developer Console] e i servizi API richiesti. Consulta [prerequisiti di terze parti](connect-to-abv/third-party/overview.md#prerequisites). |

## Passaggio successivo {#next-step}

[Scegliere un percorso di connessione](connect-to-abv/overview.md).
