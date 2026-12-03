---
title: Registra strumenti personalizzati
description: Registra il server strumenti personalizzato distribuito con Shopper MCP Server utilizzando lo script onboard-custom-tools, quindi aggiorna o rimuovi la registrazione.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# Registra strumenti personalizzati

Dopo aver [distribuito il server degli strumenti personalizzato](create-server.md#deploy), registrare l&#39;endpoint MCP con il server MCP Shopper. La registrazione aggiunge l&#39;endpoint al Registro del server MCP di Commerce Shopper per l&#39;istanza [!DNL Adobe Commerce]. Shopper MCP Server elenca quindi gli strumenti insieme agli strumenti predefiniti e chiama l’endpoint quando un agente utilizza uno strumento personalizzato.

L&#39;endpoint viene registrato con lo script `bin/onboard-custom-tools` fornito da Adobe ed eseguito dall&#39;istanza di Commerce.

## Prima di iniziare {#before-you-begin}

- Distribuisci il server degli strumenti personalizzato e annota il relativo URL dell’endpoint MCP. L&#39;endpoint deve utilizzare HTTPS su `<namespace>.adobeioruntime.net` o `runtime.adobe.io`. Lo script rifiuta altri host.
- Carica lo script `onboard-custom-tools` nella cartella `bin` della cartella principale [!DNL Adobe Commerce].
- Verificare che Commerce Services Connector utilizzi le credenziali JWT [!DNL Adobe Commerce] (modalità `Magento_JWT`). Lo script firma le richieste con queste credenziali. Se il connettore utilizza le credenziali dell’account tecnico IMS, lo script avvisa che il Registro di sistema potrebbe rifiutare la richiesta.

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## Registrare l’endpoint {#register}

Eseguire questi comandi dalla cartella principale [!DNL Adobe Commerce]. Sostituisci l’URL con l’endpoint della tua distribuzione. Il Registro di sistema utilizza l&#39;URL specificato e non aggiunge `/mcp`.

1. Visualizza l&#39;anteprima della richiesta di registrazione senza inviarla:

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. Registra l&#39;endpoint:

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   Per aggiungere il server degli strumenti personalizzato al Registro di sistema sandbox, utilizzare `--env=sandbox`.

1. Conferma la registrazione e gli strumenti individuati:

   ```bash
   php bin/onboard-custom-tools get
   ```

1. Nel client MCP, chiamare `tools/list` e verificare che gli strumenti personalizzati siano visualizzati.

## Gestire la registrazione {#manage}

| Attività | Comando |
| --- | --- |
| Aggiornare le definizioni degli strumenti dopo aver distribuito le modifiche | `php bin/onboard-custom-tools refresh` |
| Visualizza la registrazione corrente e gli strumenti memorizzati | `php bin/onboard-custom-tools get` |
| Sostituisci l’endpoint registrato | Esegui di nuovo `onboard` con il nuovo `--runtime-url` |
| Rimuovi la registrazione | `php bin/onboard-custom-tools delete` |

## Riferimento comando {#reference}

### Comandi {#commands}

| Comando | Descrizione |
| --- | --- |
| `onboard` | Registra o sostituisce l’URL di runtime e recupera i relativi strumenti. Richiede `--runtime-url`. |
| `refresh` | Recupera le definizioni di strumento aggiornate dal runtime registrato. |
| `get` | Visualizza la registrazione corrente e gli strumenti memorizzati. |
| `delete` | Elimina la registrazione. |

### Opzioni {#options}

| Opzione | Descrizione |
| --- | --- |
| `--env=production\|sandbox` | Seleziona le chiavi e il Registro di sistema di Services Connector. Impostazione predefinita: `magento_saas/environment`, quindi `production`. |
| `--runtime-url=<url>` | URL endpoint MCP completo utilizzato da `onboard`. Lo script non aggiunge `/mcp`. |
| `--created-by=<text>` | Nome autore facoltativo memorizzato con la registrazione. |
| `--tenant-id=<id>` | Sostituisce l’ID tenant. L&#39;impostazione predefinita è l&#39;ID dell&#39;ambiente di Services Connector. |
| `--registry-url=<url>` | Sostituisce l&#39;endpoint GraphQL del Registro di sistema. |
| `--dry-run` | Visualizza le intestazioni endpoint, payload e mascherate senza inviare una richiesta. |
| `-h`, `--help` | Visualizza l&#39;utilizzo. |

### Endpoint del Registro di sistema {#registry-endpoints}

| Ambiente | Endpoint GraphQL |
| --- | --- |
| Produzione | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| Sandbox | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## Argomenti correlati {#related}

- [Risoluzione dei problemi](../troubleshooting.md#custom-tools)
