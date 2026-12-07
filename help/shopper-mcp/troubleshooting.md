---
title: Risolvere i problemi relativi al server MCP acquirente
description: Risolvi i problemi comuni relativi alla connessione al server MCP di Shopper, agli strumenti e al server degli strumenti personalizzati e scopri cosa inviare ad Adobe quando hai bisogno di aiuto.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# Risoluzione dei problemi

Utilizzare questi controlli per risolvere i problemi più comuni relativi alle connessioni del server MCP e ai server di strumenti personalizzati.

## Connessione e strumenti {#connection}

| Sintomo | Verifiche |
| --- | --- |
| Errore di autenticazione o convalida tenant | Verifica l’endpoint, l’ID dell’ambiente o del tenant e le intestazioni specifiche per la distribuzione. Per [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o on-premise, verifica che la chiave API corrisponda all&#39;ambiente selezionato. |
| Test di connessione non riuscito | Controlla l’accesso alla rete, le regole del firewall, il supporto TLS, il percorso dell’endpoint, il formato della richiesta e le intestazioni richieste. |
| Strumenti di ricerca mancanti o con errori | Verificare che [!DNL Live Search] sia abilitato e che i dati del catalogo siano disponibili. |
| Strumento Consigli mancante | Verificare che [!DNL Product Recommendations] sia abilitato per il tenant. |
| Prodotti o dati di archivio errati | Controlla l’ID dell’ambiente e i codici di visualizzazione del sito web, dello store e dello store. |
| Carrello o chiamata di pagamento non riuscita | Verificare che la distribuzione supporti lo strumento, che siano presenti i valori del carrello o dell&#39;indirizzo richiesti e, se applicabile, che `X-Magento-Admin-Endpoint` sia impostato. |
| Mancano **[!UICONTROL OAuth 2.0 Clients]** o **[!UICONTROL Shopper MCP]** nel menu di amministrazione | Concedi le risorse **[!UICONTROL Agentic Commerce]** al ruolo dell&#39;utente. I ruoli personalizzati non li ricevono automaticamente. Consulta [Autorizzazioni amministratore](authentication.md#admin-permissions). |
| Strumenti personalizzati mancanti da `tools/list` | Eseguire `php bin/onboard-custom-tools get` per confermare la registrazione e `refresh` dopo aver distribuito le modifiche allo strumento. Consulta [Registrare gli strumenti personalizzati](custom-tools/register.md). |

Per l&#39;elenco completo delle intestazioni, vedere [Connessione al server MCP acquisti](connect.md#headers).

## Server strumenti personalizzati {#custom-tools}

| Stato | Significato | Cosa controllare |
| --- | --- | --- |
| `401` | Token bearer mancante o non valido o scaduto | Aggiornamento dei token |
| `503` | Impossibile raggiungere IMS | Riprova e controlla lo stato della rete o di IMS. |
| `500` | Errore server imprevisto | I registri delle azioni |

Per visualizzare i registri delle azioni, elenca le attivazioni recenti e apri quella desiderata. Il server registra il motivo del rifiuto IMS al livello `info`.

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

Se modifichi `.env` o il codice dello strumento, esegui di nuovo `aio app deploy`.

## Contatta Adobe {#contact}

Se un problema persiste, contatta il rappresentante [!DNL Adobe Commerce] con:

- Identificatore dell’ambiente
- Endpoint
- Risposta di errore
- Esempio di richiesta bonificata

Redigi i segreti e i dati dei clienti prima di inviarli.
