---
title: Configurare l’autenticazione acquirente per Adobe Commerce Optimizer
description: Registra il server di autorizzazione e il client OAuth 2.0 con il registro MCP, inoltra i risultati dell'accesso al server di autenticazione MCP e fai in modo che gli strumenti personalizzati richiedano l'accesso dell'acquirente su [!DNL Adobe Commerce Optimizer].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# Configura autenticazione acquirente per [!DNL Adobe Commerce Optimizer]

L’autenticazione dell’acquirente consente agli agenti di IA di chiamare gli strumenti personalizzati per conto di un acquirente connesso. Il [!DNL Adobe Commerce Optimizer], l&#39;acquirente effettua l&#39;accesso al server di autorizzazione **tuo** OAuth 2.0:

- Adobe non vede mai la password del cliente.
- Adobe ottiene, crittografa, archivia e aggiorna i token dell’acquirente. Gli agenti non ricevono mai i token di acquisto. Ricevono solo un collegamento di accesso.
- Lo strumento personalizzato riceve il token di accesso dell&#39;acquirente nell&#39;intestazione `X-Tool-Authorization` e lo convalida come qualsiasi altra richiesta alle API.

Questa pagina è destinata ai commercianti. I generatori di agenti seguono [Configurare un agente di IA per l&#39;autenticazione dell&#39;acquirente](aco-agent.md).

## Componenti {#components}

| Componente | Di proprietà di | Ruolo |
| --- | --- | --- |
| Server MCP acquirente | Adobe | Endpoint `/mcp` chiamato dagli agenti. Autentica gli agenti, chiama gli strumenti personalizzati e richiede al server di autenticazione MCP i token di acquisto. |
| Registro MCP | Adobe | Memorizza la registrazione del server e del client OAuth 2.0, il runtime degli strumenti personalizzati e le registrazioni degli agenti. La chiami API GraphQL. |
| Server di autenticazione MCP | Adobe | Esegue il flusso del codice di autorizzazione OAuth 2.0 con PKCE sul server di autorizzazione, archivia, crittografa e aggiorna i token dell&#39;acquirente e avvisa gli agenti. |
| Server di autorizzazione OAuth 2.0 | Commerciante | Firma l’acquirente in e invia token al server di autenticazione MCP. |
| Pagina di reindirizzamento (`redirect_uri`) | Commerciante | Riceve il codice di autorizzazione e lo stato dopo l’accesso, li inoltra al server di autenticazione MCP e comunica il risultato all’acquirente. |
| Agente di IA | Generatore di agenti | Chiama il server MCP dell’acquirente, invia l’acquirente a eseguire l’accesso, riceve la notifica e tenta di nuovo. |

## Come funziona {#how-it-works}

1. L&#39;agente chiama uno degli strumenti personalizzati su `/mcp` con le credenziali dell&#39;agente e l&#39;ID sessione dell&#39;acquirente (`X-Session-Id`).
1. Shopper MCP Server chiama il runtime degli strumenti personalizzati. La chiamata non contiene alcun token acquirente, pertanto il runtime risponde HTTP `401`.
1. Il server MCP acquirente richiede al server di autenticazione MCP un token per questo tenant, agente e sessione. Nessuno esiste ancora, quindi lo strumento restituisce `auth_required` con un collegamento di accesso (`authorizationUrl`).
1. L’agente mostra il collegamento all’acquirente, che effettua l’accesso e dà il consenso sul server di autorizzazione.
1. Il server autorizzazioni reindirizza l&#39;acquirente a `redirect_uri`. Il backend inoltra la stringa di query, senza modifiche, al callback del server di autenticazione MCP.
1. Il server di autenticazione MCP scambia il codice nell&#39;endpoint del token, memorizza i token e notifica il webhook dell&#39;agente (`AUTHORIZED`).
1. L&#39;agente ritenta la stessa chiamata dello strumento con lo stesso `X-Session-Id`. Il server MCP Shopper chiama di nuovo il runtime con `X-Tool-Authorization: Bearer <shopper-access-token>`. Il runtime convalida il token e restituisce il risultato.

Le chiamate successive con lo stesso ID sessione riutilizzano il token. Quando il server rilascia i token di aggiornamento, il server di autenticazione MCP aggiorna automaticamente il token di accesso, in modo che l’acquirente non debba effettuare di nuovo l’accesso.

>[!NOTE]
>
>I token per acquirente sono associati a un tenant, un agente e una sessione per acquirente.

## Prima di iniziare {#before-you-begin}

- L&#39;istanza [!DNL Adobe Commerce Optimizer] è stata integrata nel server MCP di Shopper. Consulta [Accesso anticipato](../early-access.md).
- Si dispone di un server di autorizzazione OAuth 2.0 per gli acquirenti che supporta la concessione del codice di autorizzazione con PKCE (`S256`) e client riservati (autenticazione client HTTP Basic).
- Hai un sito web HTTPS pubblico in cui puoi ospitare la pagina di reindirizzamento.
- Hai implementato il runtime degli strumenti personalizzato. Consulta [Creare un server di strumenti personalizzato](../custom-tools/create-server.md).
- Hai le credenziali da server a server OAuth fornite da Adobe per ottenere un token di servizio IMS. Invia questo token al registro MCP e al callback del server di autenticazione MCP.

### Informazioni richieste {#required-information}

| Informazioni | Descrizione | Esempio |
| --- | --- | --- |
| ID tenant | L&#39;ID istanza dell&#39;istanza [!DNL Adobe Commerce Optimizer], inviata dagli agenti in `X-Environment-Id`. Utilizza lo stesso valore in ogni registrazione. | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| ID visualizzazione | L&#39;identificatore di visualizzazione [!DNL Adobe Commerce Optimizer] (`X-View-Id`). | `<your-view-id>` |
| URL vetrina | URL HTTPS pubblico della vetrina (`websiteUrl`). | `https://www.example.com` |
| Endpoint di autorizzazione | URL HTTPS in cui gli acquirenti accedono. | `https://login.example.com/oauth2/authorize` |
| Endpoint token | URL HTTPS che emette token, raggiungibile da Internet. | `https://login.example.com/oauth2/token` |
| ID client e segreto client | Un client riservato creato sul server di autorizzazione per Shopper MCP Server. | `smcp-client` |
| URI di reindirizzamento | Pagina del sito che riceve l&#39;acquirente dopo l&#39;accesso. Vedere [Passaggio 6](#redirect-page). | `https://www.example.com/oauth/smcp-callback` |
| Ambiti (facoltativo) | Gli ambiti OAuth 2.0 necessari per gli strumenti personalizzati. | `openid orders:read` |
| URL runtime | Endpoint MCP del runtime di strumenti personalizzati in [!DNL Adobe I/O Runtime]. Vedi [Passaggio 2](#custom-tools). | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| Credenziali del servizio IMS | OAuth Server-to-Server per chiamare il registro MCP e il callback del server di autenticazione MCP. | Fornito da Adobe |

### Endpoint per ambiente {#endpoints}

| Servizio | Produzione | Sandbox |
| --- | --- | --- |
| Server MCP acquirente (agenti) | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| API GraphQL del registro MCP | UE: `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NA: `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Callback server di autenticazione MCP | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>Inizia nell’ambiente sandbox. Le registrazioni si riferiscono all’ambiente. Ripetili in produzione quando sei pronto per andare live.

## Passaggio 1: ottenere un token di servizio IMS {#ims-token}

Richiedi un token con le credenziali server-to-server OAuth fornite da Adobe in [!DNL Adobe Developer Console]:

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

Invia ogni richiesta del Registro di sistema MCP come GraphQL `POST` al Registro di sistema del tuo ambiente, con il token nell&#39;intestazione `Authorization: Bearer`. Per verificare l’accesso, esegui:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

La risposta restituisce `null` finché non si registra il server autorizzazioni in [Passaggio 3](#register-server). Passa i segreti come variabili di GraphQL anziché in linea.

## Passaggio 2: registrare gli strumenti personalizzati {#custom-tools}

Solo gli strumenti personalizzati possono richiedere l&#39;accesso dell&#39;acquirente su [!DNL Adobe Commerce Optimizer]. Registra prima l’endpoint MCP del runtime strumenti personalizzato:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

Il Registro di sistema utilizza l&#39;URL specificato e non aggiunge `/mcp`. Dopo aver distribuito le modifiche allo strumento, chiamare `refreshCustomTools(tenantId: "<tenant-id>")`.

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## Passaggio 3: preparare il server di autorizzazione OAuth 2.0 {#prepare-server}

Crea un **client riservato** per Shopper MCP Server sul server di autorizzazione e verifica i seguenti requisiti:

| Requisito | Dettagli |
| --- | --- |
| Endpoint di autorizzazione | URL `https://` assoluto che supporta `response_type=code` con PKCE `S256`. Non deve contenere già alcun parametro aggiunto dal server di autenticazione MCP (`response_type`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method`, `scope`) e non deve contenere un frammento (`#`). |
| URI di reindirizzamento | La pagina di reindirizzamento ([Passaggio 6](#redirect-page)), esattamente come è stata registrata in [Passaggio 5](#register-client). |
| Endpoint token | URL `https://` assoluto su un host pubblico. Gli host che rispondono a indirizzi riservati privati, di loopback, locali al collegamento o di altro tipo vengono rifiutati. Accetta l&#39;autenticazione client HTTP Basic (`client_secret_basic`) con un corpo del modulo per `grant_type=authorization_code` (con `code`, `redirect_uri` e `code_verifier`) e `grant_type=refresh_token`. Risponde entro 5 secondi. |
| Risposta token | Contiene `access_token` e `token_type` `Bearer` non vuoti. `expires_in` deve essere più lungo di 5 minuti, perché i token vengono aggiornati 5 minuti prima della scadenza. Senza `expires_in`, sono previsti 30 minuti. `refresh_token` è facoltativo ma consigliato: senza di esso, l&#39;acquirente effettuerà di nuovo l&#39;accesso alla scadenza del token di accesso. `scope` è facoltativo e, se presente, deve essere una stringa separata da spazi. Gli ambiti assegnati vengono letti da esso oppure dall&#39;attestazione `scope` del token di accesso (JWT). Se il server concede un numero di ambiti inferiore a quello richiesto, l&#39;accesso viene comunque eseguito correttamente solo con gli ambiti concessi. |
| Ambiti (facoltativo) | Pubblicare i metadati del server di autorizzazione (RFC 8414) in `https://<storefront-host>/.well-known/oauth-authorization-server` con `scopes_supported`. Il Registro di sistema lo legge quando si registrano gli ambiti ([Passaggio 5](#register-client)). Se il server di autorizzazione viene eseguito su un dominio diverso da quello della vetrina, instradare `/.well-known/oauth-authorization-server` dal CDN della vetrina al server di autorizzazione. |

## Passaggio 4: registrare il server di autorizzazione OAuth 2.0 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| Campo | Obbligatorio | Note |
| --- | --- | --- |
| `tenantId` | Sì | ID tenant (`X-Environment-Id`). |
| `authorizationEndpoint` | Sì | URL `https://` assoluto. Vedi [Passaggio 3](#prepare-server). |
| `tokenEndpoint` | Sì | URL `https://` assoluto su un host pubblico. Vedi [Passaggio 3](#prepare-server). |
| `type` | Con `storefronts` | `ACO` |
| `storefronts` | Se si utilizzano gli ambiti | Una voce per visualizzazione [!DNL Adobe Commerce Optimizer]. Ogni voce richiede `viewId`. Tutti gli URL sono `https://` URL assoluti. La prima vetrina con `websiteUrl` viene utilizzata per leggere i metadati degli ambiti. |
| `customerAccountType` | No | `GLOBAL` o `WEBSITE`: modalità di condivisione degli account del cliente. |

>[!CAUTION]
>
>La registrazione per lo stesso tenant sostituisce tutti i campi eccetto `createdAt`. I campi esclusi vengono cancellati, quindi invia sempre la registrazione completa.

## Passaggio 5: registrare il client OAuth 2.0 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri` è **la tua** pagina di reindirizzamento ([Passaggio 6](#redirect-page)), non un URL Adobe. Deve corrispondere all’URI di reindirizzamento configurato per il client sul server di autorizzazione.
- Il segreto client viene crittografato prima di essere archiviato e non viene mai restituito o registrato.
- `scopes` è facoltativo. Ogni ambito è composto da 1-256 caratteri ASCII stampabili, ad eccezione dello spazio, `"` e `\`. Puoi registrare fino a 50 ambiti distinti. I duplicati vengono rimossi e gli ambiti fanno distinzione tra maiuscole e minuscole. Registra prima il server ([Passaggio 4](#register-server)) con una vetrina `websiteUrl`: ogni ambito deve essere elencato in `scopes_supported` di `https://<websiteUrl-host>/.well-known/oauth-authorization-server`, che viene letto con un timeout di 5 secondi e senza i seguenti reindirizzamenti.
- Gli ambiti sono corretti per ID client. Per modificarli, crea un nuovo client nel server autorizzazioni e registrane l’ID client e il segreto.

### Errori del Registro di sistema {#registry-errors}

| Codice | Significato | Cosa fare |
| --- | --- | --- |
| `BAD_REQUEST` | Campo mancante o non valido, ad esempio non un URL `https`, un ambito non valido o un ambito non supportato. Il messaggio nomina il campo, mai il segreto. | Correggi il campo e invia nuovamente la richiesta. Non è stato memorizzato nulla. |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later` o un altro errore del server. | Riprova più tardi. È sicuro riprovare. |

## Passaggio 6: ospitare la pagina di reindirizzamento {#redirect-page}

Dopo l&#39;accesso, il server autorizzazioni reindirizza il browser dell&#39;acquirente a `redirect_uri` con `code` e `state` oppure con `error` e `state`. Nel **server**, la pagina deve:

1. Inoltra la stringa di query **invariata** al callback del server di autenticazione MCP, `GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>`, con `Authorization: Bearer <ims-service-token>`.
1. Reindirizzare il browser (`302`) a una pagina di risultati il cui URL contiene **no** `code` o `state` e visualizzare un messaggio basato sul risultato. Vedi [Messaggi per l&#39;acquirente](#shopper-messages). Se l&#39;acquirente aggiorna la pagina dei risultati, il callback non viene inviato nuovamente.

Esempio di gestore di reindirizzamento (Node.js ed Express):

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### Risposte di richiamata {#callback-responses}

| Situazione | HTTP | Risposta | Che cosa significa |
| --- | --- | --- | --- |
| Accesso eseguito | `200` | `{"status":"AUTHORIZED"}` | I token vengono archiviati e l’agente viene informato. |
| L&#39;acquirente o il server di autorizzazione ha rifiutato la richiesta | `200` | `{"status":"DENIED","error":"access_denied"}` (esempio) | Non viene memorizzato nulla e l&#39;agente viene avvisato. `error` è il codice di errore OAuth 2.0 restituito dal server. Viene omesso quando il codice non è un errore standard di OAuth 2.0. |
| Il server concede meno ambiti rispetto a quelli richiesti | `200` | `{"status":"AUTHORIZED"}` | I token vengono memorizzati solo con gli ambiti concessi e l&#39;agente riceve una notifica. Lo strumento personalizzato gestisce le chiamate che richiedono un ambito mancante ([Passaggio 7](#custom-tool-responses)). Verificare gli ambiti concessi dal server al client. |
| `code` o `error` mancanti, ripetuti o aggiuntivi | `400` | `invalid_request` | Inoltra la stringa di query originale senza modifiche. |
| Stato sconosciuto, scaduto o utilizzato | `400` | `invalid_state` | I collegamenti di accesso hanno una validità di 10 minuti e possono essere utilizzati una sola volta. Avvia un nuovo accesso. |
| L&#39;endpoint del token ha rifiutato il codice | `400` | `invalid_grant` | Avvia un nuovo accesso. |
| Configurazione client errata | `502` | `server_error` | Correggi la registrazione o il server di autorizzazione, quindi avvia un nuovo accesso. Consulta [Risoluzione dei problemi](#troubleshooting). |
| Dipendenza non disponibile | `503` | `temporarily_unavailable` | Avvia un nuovo accesso. Se il nuovo tentativo restituisce `invalid_state`, il tentativo è già stato utilizzato. |

Le risposte di errore (`4xx` e `5xx`) sono JSON, `{"error": "<code>", "error_description": "..."}`. La tabella mostra il codice `error`.

### Messaggi per l&#39;acquirente {#shopper-messages}

Mostra al cliente un messaggio per ogni risultato:

| Risultato | Risposta callback | Messaggio suggerito |
| --- | --- | --- |
| Accesso eseguito | `"status": "AUTHORIZED"` | Accesso eseguito. Potete tornare alla conversazione. |
| Rifiutato | `"status": "DENIED"` | Accesso rifiutato. Puoi riprovare dalla conversazione. |
| Collegamento scaduto o già utilizzato | `"error": "invalid_state"` | Il collegamento è scaduto o è già stato utilizzato. Richiedetene uno nuovo dalla conversazione. |
| Qualsiasi altro errore o nessuna risposta | Qualsiasi altro errore o timeout | Impossibile completare l&#39;accesso. Riprova dalla conversazione. |

## Passaggio 7: richiesta dell&#39;accesso dell&#39;acquirente agli strumenti personalizzati {#custom-tool-responses}

Rispondi a ciascuna richiesta dal server MCP di Shopper come segue:

| Richiesta | Rispondi con |
| --- | --- |
| `initialize`, `tools/list` | Una risposta normale. Non rispondere mai a `401` qui per un acquirente mancante: un `401` su `initialize` significa che le credenziali del servizio di Shopper MCP Server sono state rifiutate. |
| `tools/call` per uno strumento che richiede un acquirente, senza `X-Tool-Authorization` o con un token non valido o scaduto | Stato HTTP `401`. Shopper MCP Server avvia quindi l’accesso dell’acquirente. |
| `tools/call` con `X-Tool-Authorization: Bearer <shopper-access-token>` | Convalida il token sul server di autorizzazione (firma o introspezione, scadenza, pubblico e ambiti), identifica l’acquirente da esso e restituisce il risultato. |
| `tools/call` con un token valido privo di un ambito di cui lo strumento ha bisogno | Risultato normale dello strumento che spiega l’autorizzazione mancante. Non rispondere a `401`, perché l&#39;accesso concede nuovamente gli stessi ambiti. |
| `tools/call` per uno strumento che non richiede un acquirente | Un risultato normale. |

>[!IMPORTANT]
>
>Identifica l’acquirente solo dal token convalidato, mai dagli argomenti dello strumento. Se il runtime risponde ancora a `401` durante il nuovo tentativo con un token, l&#39;agente riceve `auth_unavailable`, non un nuovo collegamento di accesso.

## Passaggio 8: verificare la configurazione {#verify}

1. Eseguire una query sulla registrazione del server e controllare gli endpoint e gli storefront:

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. Se si utilizzano gli ambiti, verificare che `https://<storefront-host>/.well-known/oauth-authorization-server` li elenchi.

1. Con il generatore di agenti, esegui il test end-to-end nella sandbox:

   1. Chiamare uno strumento personalizzato che richiede un acquirente, con un nuovo `X-Session-Id`. Previsto `auth_required`.
   1. Apri `authorizationUrl` in un browser e accedi con un tecnico.
   1. Verificare che la pagina di reindirizzamento mostri il messaggio di operazione riuscita e che il callback abbia restituito `AUTHORIZED`.
   1. Verificare che il webhook dell&#39;agente riceva `{"status": "AUTHORIZED"}` con lo stesso `state`.
   1. Riprovare la chiamata dello strumento con lo stesso `X-Session-Id`. Aspettati i dati del cliente.
   1. Richiama lo strumento più tardi con lo stesso `X-Session-Id`. Non è necessario alcun nuovo accesso.

   Il runtime riceve `X-Tool-Authorization` solo al nuovo tentativo e l&#39;agente non vede mai un token acquirente.

## Gestisci la registrazione {#maintain}

| Attività | Come |
| --- | --- |
| Ruota il segreto client (consigliato una volta all’anno) | &#x200B;1. Aggiungi un nuovo segreto al client nel server autorizzazioni e mantieni quello precedente.<br>2. Chiamare `rotateOAuth2ClientSecret`, come indicato dopo questa tabella. Il segreto precedente è ancora utilizzato come fallback per 7 giorni.<br>3. Rimuovi il vecchio segreto dal server di autorizzazione entro questi 7 giorni. |
| Cambia ambiti | Crea un nuovo client nel server autorizzazioni e registrane l&#39;ID client e il segreto ([Passaggio 5](#register-client)). I token rilasciati al vecchio client continuano a funzionare fino alla scadenza. |
| Aggiorna endpoint o vetrine | Registrati di nuovo con l&#39;input completo ([Passaggio 4](#register-server)). |
| Rimuovi autenticazione acquirente | Chiama le mutazioni delete, come mostrato dopo questa tabella. |

Ruota il segreto client:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

Rimuovi l’autenticazione dell’acquirente e la registrazione degli strumenti personalizzati:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## Limiti e timeout {#limits}

| Elemento | Valore |
| --- | --- |
| Collegamento di accesso (`state`) | Valido per 10 minuti. Può essere utilizzato una volta. |
| Aggiornamento del token di accesso | 5 minuti prima della scadenza. Si presume che 30 minuti siano senza `expires_in`. |
| Aggiorna conservazione token | 365 giorni dopo l’ultima conservazione. |
| Endpoint token | 5 secondi per richiesta. Deve trovarsi su un host pubblico. |
| Segreto client dopo la rotazione | Il precedente segreto viene mantenuto come fallback per 7 giorni. |
| Ambiti | Al massimo 50 ambiti distinti, ciascuno di 1-256 caratteri. |
| Individuazione di strumenti personalizzati | 15 secondi, 4 MB per risposta, 8 MB in totale e 1000 strumenti. |

## Risoluzione dei problemi {#troubleshooting}

| Problema | Soluzione |
| --- | --- |
| La registrazione degli ambiti non riesce con `BAD_REQUEST`. | Registra prima il server, con una vetrina con `websiteUrl`. `https://<websiteUrl-host>/.well-known/oauth-authorization-server` deve rispondere entro 5 secondi, senza reindirizzamenti ed elencare ogni ambito in `scopes_supported`. La registrazione dello stesso ID client con ambiti diversi viene rifiutata. Utilizza un nuovo client. |
| Il callback restituisce `502` `server_error`. | La registrazione del client o il server di autorizzazione non è configurato correttamente. Verificare che l&#39;ID client e il segreto corrispondano al server autorizzazioni e che l&#39;endpoint del token sia pubblico e risponda con `access_token`, `token_type` `Bearer` e un `expires_in` più lungo di 5 minuti. |
| L&#39;agente ottiene `auth_unavailable` invece di un collegamento di accesso. | Verificare che sia il server autorizzazioni ([Passaggio 4](#register-server)) che il client ([Passaggio 5](#register-client)) siano registrati per questo tenant e che l&#39;endpoint autorizzazione non contenga alcun frammento (`#`) e non contenga già parametri OAuth 2.0 come `client_id` o `scope`. Verifica inoltre che il runtime accetti il token acquirente al nuovo tentativo. |
| Il callback restituisce `invalid_state`. | Il collegamento è scaduto (10 minuti). È già stato utilizzato oppure la richiesta è stata inoltrata due volte. Fai in modo che l’agente chiami di nuovo lo strumento per ottenere un nuovo collegamento. |

### Domande frequenti {#faq}

**Gli agenti visualizzano mai la password o i token dell&#39;acquirente?**

No. L&#39;acquirente accede al server di autorizzazione. Adobe memorizza i token crittografati e li invia solo agli strumenti personalizzati.

**Quali strumenti richiedono l&#39;accesso dell&#39;acquirente?**

Solo strumenti personalizzati che rispondono a HTTP `401` su `tools/call`. Vedere [Passaggio 7](#custom-tool-responses).

**Sono necessari token di aggiornamento?**

No, ma senza di loro l’acquirente effettua di nuovo l’accesso ogni volta che scade il token di accesso.

**L&#39;endpoint token può essere in una rete privata?**

No. Deve risolvere solo in indirizzi pubblici, utilizzare `https://` ed essere raggiungibile da Internet.

## Passaggio successivo {#next-step}

Condividi l&#39;ID tenant, l&#39;ID visualizzazione e l&#39;endpoint del server MCP acquirente con i generatori di agenti che seguono [Configurare un agente di IA per l&#39;autenticazione acquirente](aco-agent.md).
