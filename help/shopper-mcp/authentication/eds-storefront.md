---
title: Prepara la pagina di accesso di Commerce Storefront
description: Aggiungi il passaggio di consegne OAuth 2.0 per gli agenti AI blocchi di accesso e creazione account di Commerce Storefront con tecnologia [!DNL Edge Delivery Services].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# Preparare la pagina di accesso di Commerce Storefront

Nella pagina di accesso l&#39;agente invia l&#39;acquirente. La pagina riceve i parametri della richiesta OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) nella relativa stringa di query.

In Commerce Storefront con tecnologia [!DNL Edge Delivery Services], l&#39;handoff OAuth 2.0 viene eseguito nei blocchi `commerce-login` e `commerce-create-account`. Se la vetrina è costruita sulla [piattaforma di avvio di Commerce](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491), segui [Accedi o crea un account per gli agenti AI con OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/) per aggiornare questi blocchi.

## Passaggio successivo {#next-step}

Torna a [Configura autenticazione acquirente](../authentication.md#activate) e attiva MCP acquirente.
