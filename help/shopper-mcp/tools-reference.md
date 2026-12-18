---
title: Guida di riferimento per gli strumenti del server MCP per gli acquirenti
description: Esaminare gli strumenti di rilevamento del prodotto, gestione del carrello e pagamento forniti da Shopper MCP Server, con le dipendenze e l'ordine di chiamata per ciascuno di essi.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# Riferimento strumenti

Shopper MCP Server fornisce strumenti per l&#39;individuazione dei prodotti, la gestione del carrello, il pagamento e il pagamento. Gli strumenti disponibili dipendono dalla distribuzione. Vedere [Disponibilità per distribuzione](overview.md#availability). La risposta in tempo reale di `tools/list` per la connessione è autorevole.

## Individuazione prodotto {#product-discovery}

| Strumento | Finalità | Dipendenza o nota |
| --- | --- | --- |
| `product_search` | Cerca i prodotti utilizzando una frase, filtri, ordinamento e impaginazione. | Richiede [!DNL Live Search] su [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o locale. |
| `searchable_attributes` | Elenca i codici di attributo disponibili per il filtraggio e l’ordinamento. | Richiede [!DNL Live Search] su [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o locale. Utilizza questi codici di attributo nei filtri di ricerca. |
| `product_facets` | Restituisce i valori e i conteggi dei filtri disponibili per un contesto di ricerca. | Richiede [!DNL Live Search] su [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o locale. |
| `search_categories` | Trovare categorie candidate per una frase. | Richiede [!DNL Live Search] su [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o locale. |
| `product_data` | Recupera i dettagli del prodotto per SKU esatta. | I dati del catalogo devono essere disponibili. Effettua prima la ricerca se devi trovare lo SKU. |
| `product_variants` | Recupera varianti e combinazioni di opzioni per un prodotto configurabile. | I dati del catalogo devono essere disponibili. |
| `categories_data` | Recupera una categoria e fino a tre livelli di discendenti per ID categoria. | Utilizza i dati delle categorie di Commerce. |
| `product_recommendations` | Recupera le unità di consigli per un prodotto e un contesto di pagina. | Richiede [!DNL Product Recommendations] su [!DNL Adobe Commerce] nell&#39;infrastruttura cloud o locale. |

## Gestione carrello {#cart-management}

Gli strumenti del carrello che agiscono sul carrello di un acquirente connesso richiedono l’autenticazione di quest’ultimo. I flussi del carrello guest non richiedono l’autenticazione.

Per i tenant con un client OAuth 2.0 nel registro MCP, invia `X-Agent-ID`, `X-Agent-Key` e `X-Session-Id` e il MCP ottiene il token. Vedi l&#39;[elenco completo](./authentication/aco-agent.md#headers) delle intestazioni richieste. L’MCP può restituire:

- `auth_required`: apri `authorizationUrl` e riprova dopo che il webhook ha confermato l&#39;accesso
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| Strumento | Finalità | Dipendenza o nota |
| --- | --- | --- |
| `add_to_cart` | Se necessario, crea un carrello guest e aggiungi i prodotti. | Salva l’ID carrello restituito per le operazioni successive. |
| `get_cart` | Recupera il contenuto del carrello, i dettagli dell’articolo e i totali. | Richiede l’ID del carrello. |
| `remove_from_cart` | Rimuovi un articolo del carrello in base al suo articolo UID. | Richiede l’ID carrello e l’articolo UID. |
| `update_cart_items` | Modifica le quantità degli articoli del carrello esistenti. Una quantità di `0` rimuove l&#39;articolo. | Richiede il token acquirente. |
| `merge_guest_cart` | Sposta un carrello ospiti nel carrello del cliente dopo che quest’ultimo ha effettuato l’accesso. Se il carrello attivo del cliente è vuoto, il carrello viene assegnato al cliente e mantiene il suo stato di pagamento (merge_strategy: &quot;assigned&quot;); in caso contrario, gli articoli ospiti vengono uniti nel carrello del cliente e il carrello viene disattivato (merge_strategy: &quot;merge&quot;). | Richiede il token acquirente. |

## Pagamento e pagamento {#checkout}

Gli strumenti di pagamento e di pagamento sono disponibili per l&#39;[accesso anticipato](early-access.md) solo in Nord America (NA), Unione Europea (UE), Regno Unito (UK), Singapore (SG) e Australia (AU). Non sono ancora disponibili in India (IN) e Giappone (JP). Vedi [Disponibilità regionale](early-access.md#regions).

| Strumento | Finalità | Dipendenza o nota |
| --- | --- | --- |
| `set_guest_email` | Imposta l’indirizzo e-mail su un carrello degli ospiti. | Utilizzato per il pagamento come ospite. |
| `set_shipping_address` | Imposta l’indirizzo di spedizione per il carrello. | Obbligatorio prima di recuperare i metodi di spedizione. |
| `get_available_shipping_methods` | Recupera i metodi di spedizione per il carrello. | Impostare prima l&#39;indirizzo di spedizione. |
| `set_shipping_method` | Select è un metodo di spedizione. | Utilizzare un metodo restituito da `get_available_shipping_methods`. |
| `set_billing_address` | Impostare l&#39;indirizzo di fatturazione o indicare che corrisponde all&#39;indirizzo di spedizione. | Obbligatorio prima di recuperare i metodi di pagamento e di effettuare un ordine. |
| `get_available_payment_methods` | Recupera i metodi di pagamento disponibili per il carrello. | Imposta prima l’indirizzo di fatturazione. |
| `get_payment_configuration` | Elencare i metodi di pagamento [[!DNL Payment Services]](/help/payment-services/guide-overview.md) abilitati per una posizione di vetrina, ad esempio pagamento o carrello. Sola lettura. Non ha bisogno di un carrello. | Richiede [!DNL Payment Services]. Chiamarlo prima di `create_payment_order` per verificare che un metodo wallet sia abilitato. Se la risposta include un valore `capability`, il metodo non è abilitato per tale posizione. |
| `create_payment_order` | Crea un ordine [!DNL Payment Services] ([!DNL PayPal]) per il carrello. | Richiede [!DNL Payment Services]. Chiamalo prima di `set_payment_method` per qualsiasi metodo wallet ([!DNL Google Pay], [!DNL Apple Pay] o [!DNL PayPal] pulsanti avanzati). Non idempotente: ogni chiamata crea un nuovo ordine [!DNL PayPal], quindi non riprovare dopo un timeout o un errore fino a quando non si conferma che la chiamata precedente non è riuscita. |
| `set_payment_method` | Select un metodo di pagamento. | Utilizza un metodo configurato per l’archivio Commerce. Per un metodo wallet [!DNL Payment Services], passare `mp_order_id` e `id` restituiti da `create_payment_order`. |
| `get_payment_order` | Recuperare lo stato di un ordine [!DNL Payment Services] ([!DNL PayPal]). Sola lettura. | Richiede [!DNL Payment Services]. Verificare che lo stato sia `APPROVED` prima di chiamare `place_order`. Se lo stato è ancora `CREATED`, l&#39;acquirente non ha confermato il pagamento e `place_order` non riesce. |
| `place_order` | Invia il carrello come ordine. | Irreversibile. Richiede articoli del carrello, un indirizzo di fatturazione e un metodo di pagamento. A meno che il carrello non sia virtuale, richiede anche un indirizzo e un metodo di spedizione. |
| `guest_order` | Recupera i dettagli dell&#39;ordine degli ospiti in base al numero dell&#39;ordine, all&#39;e-mail e al cognome di fatturazione. | I dettagli devono corrispondere all’ordine. |
| `guest_order_by_token` | Recuperare i dettagli dell&#39;ordine guest in base al token dell&#39;ordine restituito da `place_order`. | Usalo al posto di `guest_order` quando hai il token. Funziona su ogni versione di Commerce, mentre i campi di ricerca necessari per `guest_order` variano da una versione all&#39;altra. |
| `customer_orders` | Recupera gli ordini del cliente connesso, quelli più recenti o i dettagli completi di un ordine in base al numero dell&#39;ordine. | Richiede il token acquirente. Utilizzalo al posto di `guest_order` per i clienti registrati, perché le ricerche degli ordini degli ospiti non restituiscono i loro ordini. Restituisce gli ordini solo dalla vista negozio connessa. |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

Gli strumenti di pagamento selezionano un metodo di pagamento già configurato per lo store Commerce. I metodi wallet [!DNL Payment Services] utilizzano strumenti aggiuntivi. Consulta [Configurazione [!DNL Google Pay]](payments-integration.md) e [Ordine di chiamata per pagamenti wallet di Payment Services](#wallet-payments). Per altre integrazioni di processori per pagamenti, contattare il proprio rappresentante [!DNL Adobe Commerce].

### Richiama ordine per pagamento guest {#guest-checkout}

1. Imposta l&#39;e-mail ospite con `set_guest_email`.
1. Impostare l&#39;indirizzo di spedizione con `set_shipping_address`.
1. Recupera i metodi di spedizione con `get_available_shipping_methods`, quindi selezionane uno con `set_shipping_method`.
1. Imposta l&#39;indirizzo di fatturazione con `set_billing_address`.
1. Recupera i metodi di pagamento con `get_available_payment_methods`, quindi selezionane uno con `set_payment_method`.
1. Rivedi il carrello con l’acquirente e ottieni la conferma.
1. Invia l&#39;ordine con `place_order`.

>[!CAUTION]
>
>`place_order` è irreversibile. Ottieni sempre la conferma dell&#39;acquirente prima di chiamarlo.

### Richiama ordine per [!DNL Payment Services] pagamenti wallet {#wallet-payments}

Per [!DNL Google Pay], [!DNL Apple Pay] e [!DNL PayPal] pulsanti avanzati, sostituire il passaggio 5 del [ordine di chiamata di pagamento guest](#guest-checkout) con i passaggi seguenti:

1. Verificare che il metodo wallet sia abilitato con `get_payment_configuration`.
1. Crea un ordine [!DNL Payment Services] con `create_payment_order` e salva i `id` e `mp_order_id` restituiti.
1. Chiedi al cliente di confermare il pagamento nel portafoglio.
1. Impostare il metodo di pagamento con `set_payment_method`. Passa `mp_order_id` come `payments_order_id` e `id` come `paypal_order_id`.
1. Verificare che lo stato dell&#39;ordine sia `APPROVED` con `get_payment_order`.

Rivedi quindi il carrello con l&#39;acquirente e invia l&#39;ordine con `place_order`.

Per un flusso [!DNL Google Pay] completo, incluse le [!DNL PayPal] chiamate effettuate dall&#39;applicazione e il codice di esempio, vedere [Configurazione [!DNL Google Pay]](payments-integration.md).

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## Strumenti personalizzati {#custom-tools}

Gli strumenti personalizzati registrati vengono visualizzati in `tools/list` insieme agli strumenti predefiniti. Consulta [Creare un server di strumenti personalizzato](custom-tools/create-server.md).
