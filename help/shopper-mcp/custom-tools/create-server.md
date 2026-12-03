---
title: Creare un server Strumenti personalizzato
description: Generare, configurare, testare e distribuire un server MCP autenticato IMS per gli strumenti personalizzati del server MCP Acquirente con il modello [!DNL Adobe App Builder].
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# Creare un server strumenti personalizzato

Gli strumenti personalizzati aggiungono funzionalità specifiche al server MCP di Shopper quando le tue esigenze vanno oltre gli [strumenti predefiniti](../tools-reference.md). Puoi generarli nel tuo server MCP su [!DNL Adobe App Builder], distribuirli a [!DNL Adobe I/O Runtime] e quindi [registrarli](register.md) in modo che Shopper MCP Server elenchi i tuoi strumenti insieme ai propri.

Questa pagina consente di generare il server dal modello [!DNL Adobe App Builder], configurare l&#39;autenticazione e distribuirlo con gli strumenti di esempio. Per aggiungere strumenti personalizzati, vedere [Definire strumenti personalizzati](define-tools.md).

Il supporto per gli strumenti personalizzati è in [accesso anticipato](../early-access.md) per [!DNL Adobe Commerce] sull&#39;infrastruttura cloud e on-premise e [!DNL Adobe Commerce as a Cloud Service]. Supporto pianificato per [!DNL Adobe Commerce Optimizer].

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## Informazioni fornite dal modello {#template}

Il modello è disponibile nel catalogo modelli [!DNL Adobe App Builder] come `@adobe/generator-app-commerce-merchandising-mcp-custom-tools`. Esso prevede:

- Applicazione [!DNL Adobe App Builder] con un&#39;azione di runtime, `mcp-tool`, che utilizza HTTP Streamable senza stato per MCP. Restituisce le risposte JSON e non utilizza le sessioni.
- Convalida del token [!DNL Adobe Identity Management Services] (IMS) su ogni richiesta.
- Un helper `defineTool()` per dichiarare gli strumenti con uno schema di input Zod e un gestore, più due strumenti di esempio.
- unit test, configurazione lint e test del fumo end-to-end per l&#39;endpoint distribuito.

## Prerequisiti {#prerequisites}

- La tua organizzazione è connessa a Shopper MCP Server e ha accesso anticipato a strumenti personalizzati. Gli strumenti personalizzati estendono una connessione esistente. Non forniscono l&#39;accesso al server MCP Shopper. Consulta [Accesso anticipato](../early-access.md#request).
- I dati del catalogo sono disponibili tramite [!DNL Catalog Service] o il modulo di abilitazione del catalogo MCP [Acquirente](../install-enablement-module.md).
- Installazione di [!DNL Node.js] 22 o versione successiva completata.
- Sono disponibili [!DNL Adobe I/O CLI] (`aio`), un progetto [!DNL Adobe Developer Console] con accesso [!DNL Adobe App Builder] e un&#39;area di lavoro di runtime (Stage o Produzione).
- Facoltativo: un client che supporta MCP per il test, ad esempio cURL, [!DNL MCP Inspector], [!DNL Cursor] o [!DNL Claude Desktop].

Per informazioni generali, vedere la [[!DNL Adobe App Builder] panoramica](https://developer.adobe.com/app-builder/docs/intro_and_overview/) e la [guida introduttiva](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro).

## Creare il progetto {#create-project}

1. Accedi e crea una cartella di progetto:

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. Inizializza l’applicazione dal modello:

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Rispondete alle richieste del generatore.

   Il nome del progetto (`--project-name`, predefinito `commerce-merchandising-mcp`) deve contenere da 1 a 64 lettere minuscole, cifre o trattini e deve iniziare con una lettera o una cifra.

1. Installa le dipendenze; crea il file di ambiente locale e collega il progetto all’area di lavoro di runtime:

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### Generare un progetto autonomo {#standalone}

Per generare un progetto senza `aio app init`, installare il pacchetto e [Yeoman](https://yeoman.io/learning/){target="_blank"}, quindi eseguire il generatore:

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

L&#39;opzione `--skip-prompt` utilizza i valori specificati anziché richiedere conferma.

### Aggiungere il modello a un progetto esistente {#existing-project}

È inoltre possibile aggiungere il modello a un progetto [!DNL Adobe App Builder] esistente. Il modello aggiunge l&#39;azione di runtime `mcp-tool`, che gestisce le richieste MCP e funge da endpoint del server. Unisce le dipendenze richieste nel progetto e mantiene le azioni e la configurazione esistenti. Se esiste già un&#39;azione denominata `mcp-tool`, il generatore si arresta anziché sostituirlo. Il generatore supporta anche le opzioni action-folder, config-path e full-key-to-manifest di [!DNL Adobe App Builder].


## Esamina i file generati {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

La directory `actions/mcp-tool/` contiene:

| File | Responsabilità |
| --- | --- |
| `index.js` | Routing HTTP, I/O Runtime per la conversione di richieste/risposte Web e la catena middleware |
| `server.js` | `createMcpServer()`, che registra gli strumenti |
| `tools.js` | Definizioni degli strumenti (`defineTool()`) e `registerTools()` |

### Gestione delle richieste da parte del server {#server-behavior}

Il server utilizza il SDK MCP TypeScript ufficiale (`McpServer` con `WebStandardStreamableHTTPServerTransport`). È senza stato: ogni richiesta crea un nuovo server e un nuovo trasporto, le risposte sono sempre JSON e il server non utilizza flussi o sessioni SSE. L&#39;azione è distribuita con `raw-http: true`, pertanto il corpo della richiesta raggiunge il trasporto invariato.

| Metodo | Comportamento | Autenticazione |
| --- | --- | --- |
| `POST` | Gestisce un messaggio o un batch JSON-RPC MCP tramite SDK. | Token IMS richiesto |
| `GET` | Restituisce un controllo di integrità, ad esempio `{ "status": "healthy", ... }`. Una richiesta con `Accept: text/event-stream` restituisce `405`. | Nessuno |
| `OPTIONS` | Gestisce una richiesta di verifica preliminare CORS e restituisce `204`. | Nessuno |
| `DELETE` | Restituisce `200`. Nessuna sessione da terminare. | Token IMS richiesto |

Poiché il server è senza stato, non fare affidamento sullo stato in memoria tra le chiamate.

## Configurare l’autenticazione {#authentication}

Ogni richiesta MCP `POST` deve includere un&#39;intestazione `Authorization` con un token di accesso IMS. Solo il controllo di integrità `GET` e la richiesta di verifica preliminare `OPTIONS` sono pubblici.

Imposta l&#39;ambiente IMS in `.env`:

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

Il server memorizza nella cache i risultati della convalida del token per un massimo di 5 minuti. Può comunque accettare un token revocato mentre il relativo risultato di convalida è memorizzato nella cache. Il server rifiuta sempre i token scaduti.

## Test locale {#test}

Eseguire gli unit test e il puntatore:

```bash
npm test
npm run lint
```

`npm test` esegue l&#39;azione e gli unit test middleware e scrive il code coverage per `actions/` in `coverage/` nei formati di riepilogo del testo e LCOV. `npm run lint` esegue ESLint.

Se necessario, esegui l’azione localmente:

```bash
aio app dev
```

Con `aio app dev`, le azioni vengono eseguite localmente su `localhost:9080` per impostazione predefinita. Con `aio app run`, le azioni vengono distribuite e servite da [!DNL Adobe I/O Runtime] mentre l&#39;interfaccia utente viene eseguita localmente. Per ulteriori dettagli, vedere [Sviluppo app aio rispetto all&#39;esecuzione app aio](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) e [debug in [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging).

## Distribuisci {#deploy}

Generare e distribuire l&#39;applicazione:

```bash
aio app build
aio app deploy
```

`aio app deploy` distribuisce tutte le azioni in [!DNL Adobe I/O Runtime] ed eventuali file statici nella rete CDN. L’output elenca l’URL dell’azione web, che è l’endpoint MCP:

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

Salva questo URL. È necessario per [registrare il server](register.md).

Per rimuovere la distribuzione in seguito, eseguire `aio app undeploy`.

## Passaggio successivo {#next-step}

[Definire gli strumenti personalizzati](define-tools.md)

## Riferimenti {#references}

- [Origine modello](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [SDK TypeScript del protocollo di contesto del modello](https://github.com/modelcontextprotocol/typescript-sdk)
