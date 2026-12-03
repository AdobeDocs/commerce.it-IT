---
title: Definire gli strumenti personalizzati
description: Definisci gli strumenti personalizzati per il server di strumenti personalizzati di Shopper MCP Server, inclusi lo schema degli strumenti, il flag di autenticazione, gli strumenti di esempio e le linee guida.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# Definire gli strumenti personalizzati

Definire ogni strumento personalizzato in `actions/mcp-tool/tools.js` con uno schema e un gestore, quindi aggiungerlo all&#39;array `TOOLS`. Prima di iniziare, [crea un server degli strumenti personalizzato](create-server.md).

## Campi di definizione strumento {#fields}

| Campo | Tipo | Obbligatorio | Descrizione |
| --- | --- | --- | --- |
| `name` | stringa | Sì | Nome utilizzato da `tools/call`. |
| `title`, `description` | stringa | No | Mostrato al modello di intelligenza artificiale e al client. Una descrizione chiara aiuta il modello a scegliere lo strumento. |
| `inputSchema` | Forma Zod raw | No | Argomenti dello strumento. SDK li convalida e pubblica lo schema come schema JSON. |
| `annotations` | oggetto | No | Hint MCP standard, ad esempio `readOnlyHint`. |
| `authenticated` | booleano | No (impostazione predefinita: `false`) | Quando `true`, il gestore riceve `{ token, clientId, scopes }` del chiamante come `auth`. Vedi [Il flag di autenticazione](#authenticated). |
| `handler` | funzione | Sì | `({ args, auth, logger }) => CallToolResult` |

## Esempio: chiamare un back-end personalizzato {#example}

Lo strumento seguente cerca un attributo aziendale personalizzato per uno SKU di prodotto. Sostituisci la chiamata di backend con la tua logica.

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

Dopo aver aggiunto lo strumento a `TOOLS`, `tools/list` lo pubblica in questo formato:

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## Flag autenticato {#authenticated}

Il campo `authenticated` controlla se il gestore riceve il contesto di autenticazione del chiamante:

- Quando `authenticated` è `true`, il server degli strumenti personalizzato passa `{ token, clientId, scopes }` del chiamante al gestore come `auth`.
- Quando `authenticated` è `false` o viene omesso, il gestore non riceve alcun contesto di autenticazione.
- Il server rifiuta qualsiasi valore non booleano quando carica la definizione.

Il server degli strumenti personalizzati pubblica sempre il flag in `tools/list` come `_meta.authenticated`, con un valore di `true` o `false`. Questo comunica al server MCP acquirente quali strumenti necessitano dell’intestazione di autorizzazione del chiamante. MCP SDK riserva `_meta` per i dati personalizzati, pertanto i client SDK come `client.listTools()` mantengono il campo.

>[!IMPORTANT]
>
>Se si imposta il flag `authenticated` di uno strumento su `false`, il relativo gestore non riceve il contesto di autenticazione del chiamante. Non rende lo strumento pubblico: ogni richiesta POST MCP richiede ancora l’autenticazione IMS.

## Strumenti di esempio {#example-tools}

Il file `tools.js` generato include due esempi che è possibile utilizzare come modelli e destinazioni per test di fumo:

| Strumento | `authenticated` | Descrizione |
| --- | --- | --- |
| `currentDate` | `false` | Restituisce la data e l&#39;ora correnti dell&#39;orologio runtime, formattato facoltativamente per un fuso orario IANA come `Europe/Bucharest`. Il fuso orario predefinito è UTC. |
| `whoAmI` | `true` | Restituisce l’ID client IMS del chiamante, l’ID utente, il tipo di token e la scadenza. Non restituisce mai il token stesso. Incluso quando gli esempi sono abilitati. |

## Linee guida {#guidelines}

- Impostare `authenticated: true` solo per gli strumenti che richiedono l&#39;identità del chiamante, ad esempio gli strumenti che inoltrano `auth.token` a un&#39;altra API.
- Non registrare o restituire `auth.token`.
- Per utilizzare un segreto lato runtime in un gestore, aggiungerlo come input di azione in `app.config.yaml` e leggerlo dai parametri di azione.

## Proteggi un&#39;altra azione {#protect-action}

Per applicare la stessa protezione IMS a un’altra azione nel progetto, racchiudi il gestore con la catena middleware:

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## Test e ridistribuzione {#redeploy}

1. Aggiungere uno unit test per lo strumento in `test/`, utilizzando come modello i test generati.
1. Eseguire `npm test` e `npm run lint`.
1. Esegui `aio app deploy`.
1. Se il server è già registrato, [aggiorna la registrazione](register.md#manage) in modo che Shopper MCP Server raccolga le definizioni di strumento modificate.

## Passaggio successivo {#next-step}

[Registra strumenti personalizzati](register.md)
