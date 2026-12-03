---
title: Preparare una pagina di accesso headless per Storefront
description: Implementa il passaggio di consegne OAuth 2.0 per gli agenti di intelligenza artificiale nelle pagine di accesso e di creazione account di una vetrina headless personalizzata con l’API GraphQL [!DNL Adobe Commerce].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# Preparare una pagina di accesso per la vetrina headless

Se la vetrina non è basata su Commerce Storefront con tecnologia [!DNL Edge Delivery Services], implementa questo contratto nelle pagine di accesso e account. Le pagine completano la richiesta OAuth 2.0 con l&#39;API GraphQL [!DNL Adobe Commerce].

1. Leggi i parametri della richiesta dalla stringa di query della pagina di accesso:

   | Parametro | Obbligatorio | Descrizione |
   | --- | --- | --- |
   | `response_type` | Sì | Deve essere `code`. |
   | `client_id` | Sì | ID del client OAuth 2.0 registrato in Commerce Admin. |
   | `redirect_uri` | Sì | Deve corrispondere esattamente a un URI di reindirizzamento registrato per il client. |
   | `code_challenge` | Sì | Richiesta di verifica del codice PKCE. |
   | `code_challenge_method` | Sì | Deve essere `S256`. |
   | `scope` | No | Ambiti separati da spazi. Senza di esso, si applicano gli ambiti consentiti del client. |
   | `state` | No | Restituito invariato al cliente. |

1. Mantenere i parametri durante l&#39;accesso o la creazione di un account da parte dell&#39;acquirente, ad esempio in `sessionStorage` per la scheda del browser corrente. Non contengono alcun segreto.

1. Effettuare l&#39;accesso come di consueto, ad esempio con la mutazione `generateCustomerToken`.

1. Chiamare la mutazione `issueOauthAuthorizationCode` tramite HTTPS, con il token cliente nell&#39;intestazione `Authorization: Bearer`:

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. Invia il browser a `redirect_url`, ad esempio con `window.location.assign()`. L&#39;URL contiene `code`, `state` e `iss` o un OAuth 2.0 `error` gestito dall&#39;agente. Il codice può essere utilizzato una volta e scade dopo cinque minuti.

Se la mutazione restituisce un errore GraphQL, non reindirizzare. Mostra invece l’errore all’acquirente. Ciò si verifica quando il client o l’URI di reindirizzamento non è valido, la richiesta non utilizza HTTPS o il token non è un token cliente.

Per consentire agli acquirenti di visualizzare e rimuovere gli agenti collegati, ad esempio nella pagina dell&#39;account, utilizzare la query `customerOauthAuthorizations` e la mutazione `revokeOauthAuthorization(client_id)`.

## Passaggio successivo {#next-step}

Torna a [Configura autenticazione acquirente](../authentication.md#activate) e attiva MCP acquirente.
