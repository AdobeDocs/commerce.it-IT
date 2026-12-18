---
title: Configurare un agente di IA per l’autenticazione acquirente su Adobe Commerce Optimizer
description: Eseguire l'onboarding dell'agente di IA con il registro MCP, inviare le credenziali dell'agente e una sessione dell'acquirente al server MCP dell'acquirente, gestire le richieste di accesso, ricevere notifiche webhook e riprovare le chiamate dello strumento per i commercianti [!DNL Adobe Commerce Optimizer].
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# Configurare un agente di IA per l’autenticazione dell’acquirente

Utilizzare questa guida per aggiungere l&#39;accesso acquirente a un agente di IA che chiama il server MCP acquirente per un commerciante [!DNL Adobe Commerce Optimizer]. Scoprirai come integrare l’agente e includerne le credenziali e un ID sessione acquirente nelle richieste. La guida illustra inoltre come gestire le richieste di accesso, ricevere notifiche e riprovare a effettuare chiamate

Per informazioni sul funzionamento del flusso e sulla configurazione del commerciante, vedere [Funzionamento](aco-merchant.md#how-it-works).

## Prima di iniziare {#before-you-begin}

- Disponi delle credenziali server-to-server OAuth fornite da Adobe per ottenere un token del servizio IMS per l’API MCP Registry. Consulta [Ottenere un token di servizio IMS](aco-merchant.md#ims-token).
- Hai un endpoint HTTPS pubblico che può ricevere le notifiche del webhook.
- Hai un posto in cui memorizzare un segreto (la chiave API dell’agente), ad esempio un gestore di segreti.
- Dal commerciante, si dispone dell&#39;ID tenant (`X-Environment-Id`) e dell&#39;ID visualizzazione (`X-View-Id`).

Per gli URL del server MCP Acquirente e del registro MCP, vedere [Ottenere l&#39;endpoint](../connect.md#get-endpoint) e [Endpoint per area geografica e ambiente](../connect.md#endpoints).

## Passaggio 1: registrare l&#39;agente {#register-agent}

Chiama `onboardAgent` nel registro MCP con l&#39;URL del webhook:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl` è un URL `https://` assoluto su un host pubblico, al massimo 2048 caratteri. Vedere [Passaggio 4](#webhook).
- La risposta contiene `agentId` e `apiKey` (64 caratteri esadecimali minuscoli). Invia sempre la chiave esattamente come restituito.
- La registrazione di un agente non è associata a un commerciante. Utilizza le stesse credenziali per ogni tenant [!DNL Adobe Commerce Optimizer].

>[!WARNING]
>
>La chiave API viene visualizzata una sola volta. Archivialo in un gestore dei segreti. Non inserirlo mai nel controllo del codice sorgente, negli URL o nei registri.

## Passaggio 2: inviare le credenziali dell’agente e una sessione dell’acquirente {#headers}

Invia queste intestazioni a ogni chiamata al server MCP dell’acquirente:

| Intestazione | Obbligatorio | Valore |
| --- | --- | --- |
| `X-Agent-ID` | Sempre | `agentId`. |
| `X-Agent-Key` | Sempre | `apiKey`, esattamente come restituito alla registrazione. |
| `X-Environment-Id` | Sempre | ID tenant del commerciante. |
| `X-View-Id` | Sempre | ID di visualizzazione [!DNL Adobe Commerce Optimizer] del commerciante. Necessario per instradare la chiamata come [!DNL Adobe Commerce Optimizer]. |
| `X-Session-Id` | Quando un utensile ha bisogno di un acquirente | ID per la conversazione dell&#39;acquirente: almeno 32 caratteri da `A-Z`, `a-z`, `0-9`, `.`, `_` e `-`. Invialo a ogni chiamata di quella conversazione. |
| `X-Mcp-Registry` | Sempre | `true`. L&#39;acquirente MCP Server legge quindi la registrazione del commerciante dal registro MCP. Senza questa intestazione, gli strumenti personalizzati del commerciante non vengono caricati e l’accesso del cliente non è disponibile. |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- Genera ID sessione con un generatore casuale sicuro, ad esempio `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` (43 caratteri).
- Considera l’ID sessione come un cookie di sessione: inimmaginabile, mai in URL o registri e mai condiviso tra acquirenti.
- Un ID sessione appartiene al tuo agente. Se un altro agente invia lo stesso ID sessione, ottiene una sessione separata e il proprio accesso.
- Riutilizzare lo stesso ID sessione per riutilizzare l&#39;accesso dell&#39;acquirente. Quando il token di accesso scade entro 5 minuti, la chiamata successiva lo aggiorna o chiede all’acquirente di accedere nuovamente se non è disponibile alcun token di aggiornamento utilizzabile. Utilizza un nuovo ID sessione per ricominciare, ad esempio quando l’acquirente si disconnette o un altro acquirente utilizza l’agente.
- Le credenziali dell&#39;agente mancanti o errate restituiscono l&#39;HTTP `401` con `{"error": "unauthorized", "message": "Invalid agent credentials."}`.

## Passaggio 3: gestire le richieste di accesso {#sign-in-requests}

Quando uno strumento non può essere eseguito senza un acquirente connesso, il risultato dello strumento ha `isError: true` e il relativo contenuto di testo è un oggetto JSON:

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | Quando | Cosa fare |
| --- | --- | --- |
| `auth_required` | L&#39;acquirente non ha ancora effettuato l&#39;accesso o deve ripetere l&#39;accesso. | Mostra `authorizationUrl` all&#39;acquirente. Scade alle `expiresAt`, dopo 10 minuti. Ricorda `state` per questa conversazione e attendi il webhook ([Passaggio 4](#webhook)). |
| `session_id_required` | `X-Session-Id` mancante o non valido. | Invia un `X-Session-Id` valido e riprova. |
| `auth_unavailable` | L’accesso non è al momento disponibile oppure il token del cliente è stato rifiutato dal runtime del commerciante. | Riprova più tardi. Se l’errore persiste, contatta il commerciante. |

>[!NOTE]
>
>Non passare mai i token cliente da solo. Gli strumenti non accettano un argomento `auth_token` e l&#39;intestazione `Authorization` inviata non viene mai inoltrata a [!DNL Adobe Commerce] o a strumenti personalizzati.

## Passaggio 4: ricevere notifiche webhook {#webhook}

Al termine dell’accesso, il server di autenticazione MCP invia:

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | Quando | `error` |
| --- | --- | --- |
| `AUTHORIZED` | L&#39;acquirente ha effettuato l&#39;accesso e i token sono archiviati. | Assente |
| `DENIED` | L&#39;acquirente o il server di autorizzazione del commerciante ha negato la richiesta. | Codice di errore OAuth 2.0, ad esempio `access_denied` o `invalid_scope`. Assente quando il server di autorizzazione ha restituito un codice non standard. |
| `FAILED` | Impossibile completare l&#39;accesso. | `invalid_grant`, `temporarily_unavailable` o `server_error` |

- Rispondi con qualsiasi `2xx` entro 5 secondi. `5xx` risposte, timeout ed errori di connessione vengono ritentati, con 3 tentativi di backoff totali ed esponenziali da 0,5 secondi. `3xx` e `4xx` risposte non vengono ritentate e i reindirizzamenti non vengono seguiti.
- La consegna è la cosa migliore. Se non arriva alcuna notifica, lasciare che l&#39;acquirente ti dica che è tutto finito, e riprovare comunque.
- Utilizzare `tenantId` e `state` per trovare la conversazione.

>[!IMPORTANT]
>
>Le notifiche non sono firmate e non contengono mai token o l’ID sessione. Considerali come un segnale per riprovare, non come prova di accesso.

## Passaggio 5: ritenta la chiamata dello strumento {#retry}

| Notifica | Passaggio successivo |
| --- | --- |
| `AUTHORIZED` | Riprovare la stessa chiamata dello strumento con gli stessi `X-Session-Id` e intestazioni. Shopper MCP Server ora passa il token del cliente allo strumento personalizzato. |
| `DENIED` | Seleziona `error`. Per `access_denied` o nessun errore, informare l&#39;acquirente che l&#39;accesso è stato annullato. Quando si richiama nuovamente lo strumento, viene avviato un nuovo accesso. Per `temporarily_unavailable`, riprova più tardi. Per qualsiasi altro codice, ad esempio `invalid_scope`, `unauthorized_client` o `server_error`, il commerciante deve prima correggere la propria configurazione. Non riprovare più. |
| `FAILED` | Per `invalid_grant` o `temporarily_unavailable`, chiamare di nuovo lo strumento per avviare un nuovo accesso. Per `server_error`, il commerciante deve prima correggere la propria configurazione. |

## Gestisci credenziali agente {#manage}

Ruota la chiave API:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

La nuova chiave viene visualizzata una sola volta. La chiave precedente continua a funzionare fino alla scadenza delle convalide memorizzate nella cache, per un massimo di circa 2 minuti (120 secondi).

Elimina l&#39;agente:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## Risoluzione dei problemi {#troubleshooting}

| Problema | Soluzione |
| --- | --- |
| L&#39;agente ottiene HTTP `401` `Invalid agent credentials.` | Controllare sia `X-Agent-ID` che `X-Agent-Key` e verificare che la chiave non sia stata ruotata e che l&#39;agente non sia stato eliminato. |
| `onboardAgent` o `rotateAgentApiKey` ha esito negativo con `Agent key generation is temporarily unavailable`. | Nessun agente o chiave creato o modificato. Riprova più tardi. |
| Strumenti personalizzati del commerciante mancanti in `tools/list`. | Invia `X-Mcp-Registry: true`. Gli strumenti personalizzati vengono caricati solo dal registro MCP. |
| L&#39;agente ottiene `auth_unavailable` invece di un collegamento di accesso. | Verificare di aver inviato `X-Mcp-Registry: true`. In caso contrario, la registrazione o il runtime del commerciante non è configurato correttamente. Consulta la [risoluzione dei problemi del commerciante](aco-merchant.md#troubleshooting). |
| Il webhook non arriva mai. | Verificare che l&#39;URL del webhook sia un URL `https://` pubblico, risponda a `2xx` entro 5 secondi e non esegua il reindirizzamento. La consegna è molto impegnativa, quindi prova a chiamare di nuovo lo strumento. |

## Limiti {#limits}

| Elemento | Valore |
| --- | --- |
| Collegamento di accesso (`state`) | Valido per 10 minuti. Può essere utilizzato una volta. |
| `X-Session-Id` | Almeno 32 caratteri da `A-Z`, `a-z`, `0-9`, `.`, `_` e `-`. |
| Webhook | 3 tentativi, 5 secondi ciascuno, backoff esponenziale da 0,5 secondi. |
| URL webhook | `https://`, host pubblico, al massimo 2048 caratteri. |

## Passaggio successivo {#next-step}

[Connettersi al server MCP acquirente](../connect.md) e verificare che gli strumenti personalizzati del commerciante siano visualizzati in `tools/list`.
