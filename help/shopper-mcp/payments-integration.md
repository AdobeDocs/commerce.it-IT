---
title: Configura [!DNL Google Pay]
description: Accetta [!DNL Google Pay] tramite il server MCP Acquirente con [!DNL Payment Services], incluso il flusso di pagamento, i componenti implementati e il codice di esempio.
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# Configura [!DNL Google Pay]

Gli acquirenti possono pagare con [!DNL Google Pay] in un&#39;interfaccia Web o di chat oppure tramite un agente che agisce per loro conto. Shopper MCP Server gestisce il lato Commerce del pagamento. L&#39;applicazione raccoglie il token [!DNL Google Pay], lo approva con [!DNL PayPal] e inserisce l&#39;ordine.

>[!NOTE]
>
>Gli strumenti di pagamento e di pagamento sono in [accesso anticipato](early-access.md). [!DNL Google Pay] tramite Shopper MCP Server è disponibile per [!DNL Adobe Commerce] su infrastruttura cloud o on-premise e [!DNL Adobe Commerce as a Cloud Service] solo in Nord America (NA), Unione Europea (UE), Regno Unito (UK), Singapore (SG) e Australia (AU). Non è ancora disponibile in India (IN) e Giappone (JP).

## Prerequisiti {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md) è integrato, con [[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button) abilitato.
- L&#39;azione di pagamento [!DNL Google Pay] è impostata su **[!UICONTROL Authorize]** o **[!UICONTROL Authorize and Capture]** (**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_). Vedi [Configura [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay).
- L&#39;utente è responsabile della conformità ai termini di servizio dell&#39;API [!DNL Google Pay], ai criteri di utilizzo accettabili e alle linee guida per il marchio.
- La pagina di pagamento viene distribuita tramite HTTPS.

## Fornito da Shopper MCP Server {#provided}

| Strumento | Utilizzo |
| --- | --- |
| `get_payment_configuration` | ID client [!DNL PayPal], ID commerciante e ambiente |
| `get_cart` | Totale carrello; conferma che gli indirizzi e la spedizione sono impostati |
| `create_payment_order` | Crea l&#39;ordine di pagamento. Restituisce l&#39;ID ordine [!DNL PayPal] e l&#39;ID ordine pagamenti |
| `set_payment_method` | Imposta [!DNL Google Pay] come metodo di pagamento del carrello |
| `place_order` | Inserisce l&#39;ordine. Commerce autorizza o acquisisce il pagamento |

Per informazioni dettagliate su ogni strumento, vedere [Riferimento strumenti](tools-reference.md#checkout).

## Cosa implementare {#implement}

| Componente | Finalità |
| --- | --- |
| Configurazione di [!DNL Google Pay] | Chiamare [!DNL PayPal] `GetGooglePayConfig` per ottenere le impostazioni del gateway per la richiesta [!DNL Google Pay] |
| Raccolta di token | Web: pulsante [!DNL Google Pay] e foglio pagamenti. Agente: la piattaforma agente restituisce `paymentMethodData` |
| Approvazione pagamento | Chiama [!DNL PayPal] `ApproveGooglePayPayment` per allegare il token all&#39;ordine [!DNL PayPal] |
| Settlement | Eseguire i passaggi di pagamento nell&#39;ordine, nel codice dell&#39;applicazione |

## Flusso di pagamento {#payment-flow}

1. Imposta l&#39;indirizzo di spedizione, l&#39;indirizzo di fatturazione e il metodo di spedizione sul carrello. Consulta [Ordine di chiamata per estrazione guest](tools-reference.md#guest-checkout).
1. Genera la richiesta [!DNL Google Pay]: chiama `get_payment_configuration`, quindi [!DNL PayPal] `GetGooglePayConfig`, con il totale del carrello da `get_cart` come prezzo finale (`totalPriceStatus: FINAL`).
1. Raccogli il token [!DNL Google Pay] dell&#39;acquirente (`paymentMethodData`). Sul Web, mostrare il pulsante [!DNL Google Pay] solo quando `isReadyToPay` ha esito positivo.
1. Chiama `create_payment_order`.
1. Chiama [!DNL PayPal] `ApproveGooglePayPayment` con il token e l&#39;ID ordine [!DNL PayPal].
1. Chiamare `set_payment_method` con entrambi gli ID ordine.
1. Chiamare `place_order` e restituire il numero di ordine.

>[!IMPORTANT]
>
>Interrompi al primo errore. Non ritentare automaticamente i passaggi 4-7, perché ogni passaggio crea o modifica un pagamento.

## Sicurezza e gestione dei pagamenti {#security}

- Invia il token [!DNL Google Pay] solo a [!DNL PayPal]. Non registrarlo o trasmetterlo a un modello di lingua.
- Esegui la liquidazione nel codice dell&#39;applicazione, non come chiamate dello strumento scelte da un modello di linguaggio.
- Gestire 3D Secure quando [!DNL PayPal] restituisce `PAYER_ACTION_REQUIRED`. Gli esempi non coprono questo aspetto.

## Test {#testing}

- Utilizza la sandbox [!DNL PayPal]. [!DNL Google Pay] viene eseguito in modalità `TEST`. Consulta [Test delle sandbox](/help/payment-services/sandbox.md).
- Utilizza le [!DNL Google Pay] schede di prova di [!DNL PayPal], ad esempio Visa `4566 2015 6284 9481`.
- I browser consentono `http://localhost` per il test locale.

## Esempio di codice {#example-code}

`call_tool(name, args)` è la chiamata client MCP e restituisce il risultato JSON analizzato. Gli agenti ignorano l&#39;esempio del browser e passano `paymentMethodData` dalla piattaforma agente a `settle_google_pay`.

### Server (Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### Browser {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
