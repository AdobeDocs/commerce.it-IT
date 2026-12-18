---
title: Impostare l'autenticazione dell'acquirente
description: Consenti agli acquirenti di accedere al proprio account [!DNL Adobe Commerce] da un agente di IA in modo che il server MCP acquisti possa gestire il carrello, gli ordini e il profilo per loro conto.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# Configurare l’autenticazione dell’acquirente

Autenticazione acquirente consente a un acquirente di accedere al proprio account [!DNL Adobe Commerce] da un agente di IA, in modo che possa inviare richieste al server MCP acquirente come acquirente connesso.

[!DNL Adobe Commerce] funge da server di autorizzazione OAuth 2.0. L&#39;acquirente effettua sempre l&#39;accesso al negozio, quindi l&#39;agente non vede mai la password dell&#39;acquirente:

1. L&#39;agente invia l&#39;acquirente alla pagina di accesso della vetrina.
1. L’acquirente effettua l’accesso o crea un account.
1. [!DNL Adobe Commerce] restituisce un codice di autorizzazione una tantum all&#39;agente.
1. L&#39;agente scambia il codice con un token di accesso e un token di aggiornamento.
1. Il server MCP acquirente chiama l&#39;API GraphQL [!DNL Adobe Commerce] con il token di accesso. Il token può chiamare solo le operazioni GraphQL coperte dai relativi ambiti.

Il flusso utilizza la concessione del codice di autorizzazione OAuth 2.0 con PKCE (Proof Key for Code Exchange). L&#39;individuazione dei prodotti non richiede l&#39;autenticazione dell&#39;acquirente.

>[!NOTE]
>
>In data [!DNL Adobe Commerce Optimizer], gli acquirenti effettuano l&#39;accesso al proprio server di autorizzazione OAuth 2.0 e solo gli strumenti personalizzati ricevono il token dell&#39;acquirente. Consulta [Configurare l&#39;autenticazione acquirente per Adobe Commerce Optimizer](authentication/aco-merchant.md) e, per i generatori di agenti, [Configurare un agente di IA per l&#39;autenticazione acquirente](authentication/aco-agent.md).

## Prima di iniziare {#before-you-begin}

- Verifica che la distribuzione soddisfi i [prerequisiti](prerequisites.md).
- Assicurati che la vetrina e l&#39;istanza [!DNL Adobe Commerce] siano servite tramite HTTPS.
- [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."} [Installa il modulo di abilitazione dell&#39;autenticazione MCP Shopper](authentication/install-module.md).
- Assicurati che il tuo ruolo di amministratore possa accedere alle pagine di Shopper MCP. I ruoli con accesso a tutte le risorse, ad esempio **[!UICONTROL Administrators]**, dispongono già dell&#39;accesso. I ruoli personalizzati non ricevono automaticamente le nuove risorse. Consulta [Autorizzazioni amministratore](#admin-permissions).

## Autorizzazioni amministratore {#admin-permissions}

MCP acquirente aggiunge una risorsa **[!UICONTROL Agentic Commerce]** al livello superiore della struttura di risorse del ruolo. Per concederla a un ruolo personalizzato, vai a **[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**, apri il ruolo e seleziona le risorse nella scheda **[!UICONTROL Role Resources]**. Vedi [Ruoli utente](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

>[!NOTE]
>
>[!BADGE Solo SaaS]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce as a Cloud Service (infrastruttura SaaS gestita da Adobe)."} Ogni istanza include ruoli predefiniti. **[!UICONTROL Administrators (Default)]** e **[!UICONTROL Integrations (Default)]** hanno accesso a tutte le risorse, incluso **[!UICONTROL Agentic Commerce]**. **[!UICONTROL Developers (Default)]** e **[!UICONTROL Users (Default)]** non includono le risorse **[!UICONTROL Agentic Commerce]**. Non è possibile rinominare o eliminare i ruoli predefiniti, ma è possibile modificarne le risorse allo stesso modo. Prima di fare clic su **[!UICONTROL Save Role]**, aprire la scheda **[!UICONTROL Role Info]** e fare clic su **[!UICONTROL Confirm Identity]** accanto a **[!UICONTROL Verify Identity with Adobe IMS]**. Il ruolo viene salvato solo dopo la verifica dell’identità di Adobe.

| Risorsa | Consente l’accesso a | ID risorsa |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | Pagina **[!UICONTROL OAuth 2.0 Clients]** | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | La pagina **[!UICONTROL Shopper MCP]** e **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

Le risorse **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** e **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** mostrano le sezioni MCP e OAuth2 Shopper nella pagina di configurazione di Commerce, ma non concedono l&#39;accesso alla pagina stessa. Per aprire la pagina di configurazione (**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**), il ruolo necessita anche della risorsa principale con lo stesso nome. Select entrambi nella struttura risorse ruolo.

Le modifiche apportate al ruolo diventano effettive al successivo accesso di un utente. Dopo aver modificato un ruolo, chiedi agli utenti con tale ruolo di uscire e accedere di nuovo.

Le pagine si trovano in menu diversi, a seconda dell’interfaccia utente di amministrazione:

| Interfaccia utente amministratore | Client OAuth 2.0 | Acquirente MCP |
| --- | --- | --- |
| Unified Shell UI [!BADGE Solo SaaS]{type=Positive tooltip="Applicabile solo ai progetti Adobe Commerce as a Cloud Service e Adobe Commerce Optimizer (infrastruttura SaaS gestita da Adobe)."} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| Interfaccia classica | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## Passaggio 1: registrare un client OAuth 2.0 {#register-client}

Un client OAuth 2.0 identifica l’applicazione che richiede l’accesso per l’acquirente.

1. In Amministrazione Commerce aprire la pagina **[!UICONTROL OAuth 2.0 Clients]**. Per il percorso del menu, vedi [Autorizzazioni amministratore](#admin-permissions).

1. Fare clic su **[!UICONTROL New Client]**.

1. Immetti **[!UICONTROL Name]**. I nuovi client sono attivi.

1. In **[!UICONTROL Redirect URIs]** immettere un URI per riga. L’URI di reindirizzamento di ogni richiesta deve corrispondere esattamente a uno di questi valori.

   Ogni URI deve essere assoluto e non deve contenere alcun frammento (`#`). Utilizzare `https`, `http` in `localhost`, `127.0.0.1` o `[::1]` per i test locali o uno schema di utilizzo privato come `com.example.app:` per le app native.

1. In **[!UICONTROL Allowed Scopes]**, selezionare gli ambiti che il client può richiedere. Vedi [Ambiti](#scopes).

1. Fare clic su **[!UICONTROL Save Client]**.

   ![Modulo client OAuth 2.0](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. Copia **[!UICONTROL Client ID]** e il segreto client dal messaggio di conferma.

>[!WARNING]
>
>Il segreto client viene visualizzato una sola volta. Archivialo in un gestore dei segreti. Non inserirlo mai nel codice vetrina, nelle intestazioni di richiesta MCP o nel controllo del codice sorgente.

>[!IMPORTANT]
>
>Agli acquirenti non viene richiesto di approvare il cliente su una schermata di consenso quando effettuano l’accesso tramite una vetrina headless. La registrazione di un cliente lo approva per ogni acquirente che effettua l’accesso. Registrare solo i client considerati attendibili e concedere solo gli ambiti necessari.

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### Ambiti {#scopes}

| Ambito | Consente all&#39;agente di |
| --- | --- |
| `cart_read` | Leggi il carrello |
| `cart_write` | Aggiungi, aggiorna e rimuovi articoli del carrello ed estrai |
| `customer_orders_read` | Leggi gli ordini dei clienti |
| `customer_profile_read` | Leggi le informazioni sull&#39;account dell&#39;acquirente |
| `customer_profile_write` | Aggiorna le informazioni sull&#39;account dell&#39;acquirente |
| `customer_addresses_read` | Leggi gli indirizzi dell&#39;acquirente |
| `customer_addresses_write` | Aggiungi, aggiorna ed elimina gli indirizzi dell&#39;acquirente |
| `wishlist_read` | Leggi la lista dei desideri del cliente |

Un token di accesso può chiamare solo le operazioni GraphQL associate ai relativi ambiti. Ogni altra operazione viene rifiutata con un errore `graphql-authorization`. Per le query di catalogo, archivio e CMS non è necessario un ambito.

## Passaggio 2: configurare le impostazioni della vetrina {#storefront-settings}

Il server MCP acquirente riceve l’URL della vetrina e gli URL dei criteri per ogni visualizzazione dello store. Commerce utilizza l’URL di accesso per inviare gli acquirenti alla pagina di accesso corretta.

1. In Amministrazione Commerce, vai a **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**.

1. Select la visualizzazione dello store nel selettore **[!UICONTROL Scope]**.

1. Espandere la sezione **[!UICONTROL Storefront]** e rivedere i valori. I campi vuoti mostrano un valore suggerito.

   | Campo | Descrizione |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | Home page della vetrina dove gli acquirenti continuano il carrello. |
   | **[!UICONTROL Sign-in URL]** | Pagina iniziale in cui gli acquirenti effettuano l’accesso per collegare il proprio account con un agente di intelligenza artificiale. Vedi [Passaggio 3](#sign-in-page). [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."} Il valore suggerito è la pagina di accesso nativa (`customer/account/login`) o `customer/login` quando il modulo CDN [!DNL Fastly] è configurato con un ID servizio e un token API e il servizio [!DNL Fastly] viene indirizzato a [!DNL Edge Delivery Services]. |
   | **[!UICONTROL Privacy Policy URL]** | Pagina informativa sulla privacy della vetrina. |
   | **[!UICONTROL Terms of Service URL]** | Pagina Condizioni del servizio della vetrina. |

   Tutti i valori devono essere `https` URL assoluti.

   ![Impostazioni vetrina MCP acquirente](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. Fare clic su **[!UICONTROL Save Config]**.

   Fino a quando non salvi, l’URL della vetrina e l’URL di accesso utilizzano i valori suggeriti. L’informativa sulla privacy e i termini degli URL del servizio vengono pubblicati solo dopo il salvataggio.

## Passaggio 3: preparare la pagina di accesso {#sign-in-page}

Nella pagina di accesso l&#39;agente invia l&#39;acquirente. La pagina riceve i parametri della richiesta OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) nella relativa stringa di query.

Segui la guida per la tua vetrina:

| Vetrina | Guida |
| --- | --- |
| Commerce Storefront con tecnologia [!DNL Edge Delivery Services] | [Preparare la pagina di accesso di Commerce Storefront](authentication/eds-storefront.md) |
| Altra vetrina headless | [Prepara una pagina di accesso headless per la vetrina](authentication/headless-storefront.md) |
| Vetrina Luma [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."} | [Prepara la pagina di accesso della vetrina Luma](authentication/luma-storefront.md) |

### Instrada i percorsi OAuth 2.0 in [!DNL Fastly] {#fastly}

[!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."}

È possibile impostare l&#39;emittente del server autorizzazioni in **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**. Se si lascia vuoto il campo, il server utilizza l&#39;URL di base protetto della visualizzazione archivio.

Se [!DNL Fastly] utilizza sia la vetrina [!DNL Edge Delivery Services] che [!DNL Adobe Commerce] sullo stesso dominio, configurare Fastly per instradare le richieste per i percorsi seguenti a [!DNL Adobe Commerce]:

- `/oauth2ac/*`: endpoint di autorizzazione
- `/rest/V1/oauth2ac/*`: endpoint token, revoca e introspezione
- `/.well-known/oauth-authorization-server`: metadati server autorizzazioni
- `/.well-known/oauth2ac/jwks`: chiavi di firma

Se [!DNL Adobe Commerce] viene eseguito su un dominio diverso rispetto alla vetrina, impostare **[!UICONTROL Issuer]** sul dominio vetrina e instradare gli stessi percorsi dalla rete CDN vetrina a [!DNL Adobe Commerce]. I metadati creano ogni endpoint dall&#39;autorità di certificazione.

Mantieni le intestazioni cache inviate da [!DNL Adobe Commerce]: le risposte token non sono memorizzabili in cache e i metadati e le chiavi di firma sono memorizzabili in cache per un breve periodo di tempo.

## Passaggio 4: attivare MCP acquirente {#activate}

Activation registra il tuo store con Shopper MCP Server, in modo che gli agenti AI possano trovare i tuoi vetrine e accedere ai tuoi acquirenti.

1. In Amministrazione Commerce aprire la pagina **[!UICONTROL Shopper MCP]**. Per il percorso del menu, vedi [Autorizzazioni amministratore](#admin-permissions).

1. Fare clic su **[!UICONTROL Activate]**.

   **[!UICONTROL Status]** modifica in **[!UICONTROL Active]** e **[!UICONTROL Last published]** mostra la data e l&#39;ora di attivazione. **[!UICONTROL Registry entry]** elenca gli endpoint pubblicati e le visualizzazioni archivio.

   ![Pagina MCP acquirente](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

Per applicare gli aggiornamenti dopo aver aggiunto o modificato le visualizzazioni dello store o modificato le impostazioni della vetrina, fare clic su **[!UICONTROL Republish]**.

Per disattivare MCP acquirente, fare clic su **[!UICONTROL Deactivate]**.  La disattivazione non rimuove l’archivio dal Registro di sistema.

L’ambiente Commerce Services Connector determina il registro: le chiavi di produzione vengono pubblicate in produzione e le chiavi sandbox vengono pubblicate in sandbox. Per gli endpoint del Registro di sistema, vedere [Endpoint per area geografica e ambiente](connect.md#endpoints).

## Passaggio 5: verificare la configurazione {#verify}

1. Apri i metadati del server autorizzazioni e conferma che restituisca `200` con l&#39;autorità di certificazione, gli endpoint e gli ambiti:

   | Distribuzione | URL metadati |
   | --- | --- |
   | [!DNL Adobe Commerce] sull&#39;infrastruttura cloud o [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."} locale | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE Solo SaaS]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce as a Cloud Service (infrastruttura SaaS gestita da Adobe)."} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. Verificare che nella pagina MCP acquirente sia visualizzato **[!UICONTROL Active]**.

1. In un ambiente non di produzione, connetti un agente di intelligenza artificiale, chiedi di mostrare il carrello e accedi quando ti invia alla vetrina. Verifica che l’agente restituisca il carrello.

Nei metadati sono elencati gli endpoint di token, revoca e introspezione, le chiavi di firma (JWKS) e i metodi di autenticazione client supportati (`client_secret_basic`, `client_secret_post`).

## Passaggio successivo {#next-step}

[Connessione al server MCP dell&#39;acquirente](connect.md)
