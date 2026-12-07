---
title: Arrestare il traffico indesiderato con la sicurezza avanzata
description: Scopri la sicurezza avanzata per Adobe Commerce su infrastruttura cloud, cosa protegge, cosa non protegge e perché richiede una configurazione efficace.
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe)."
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# Sicurezza avanzata: arresta il traffico indesiderato prima che raggiunga il negozio

Adobe Commerce Advanced Security è un componente aggiuntivo opzionale che aiuta a proteggere la vetrina Adobe Commerce on Cloud Infrastructure da traffico automatizzato e di volumi elevati. Questo traffico può interrompere le vendite, rallentare il sito e mettere a rischio i clienti e i loro dati. Advanced Security aggiunge tre protezioni ai bordi della rete, prima che il traffico raggiunga il punto vendita: gestione dei bot, limitazione della velocità avanzata e protezione DDoS Layer 7 (livello applicazione). La sicurezza avanzata è basata su Fastly, la rete per la distribuzione di contenuti (CDN) che già serve la vetrina Commerce on Cloud.

Questa pagina spiega, a livello aziendale, cosa fa Advanced Security, cosa non fa e cosa devi fare per ottenere il massimo da essa. Per informazioni tecniche, vedere la [guida di Adobe Commerce Advanced Security](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/cdn/advanced-security).

>[!BEGINSHADEBOX]

**Tre informazioni da sapere prima di iniziare**

1. **La sicurezza avanzata è disponibile solo per Adobe Commerce su infrastruttura cloud (PaaS).** Richiede un abbonamento attivo a Commerce on Cloud Infrastructure ed è disponibile a un costo aggiuntivo.

1. **L&#39;attivazione è il primo passaggio, non l&#39;ultimo.** La sicurezza avanzata inizia con una linea di base di protezione. Per essere efficace per la vetrina, la gestione dei bot e le regole di limitazione della frequenza devono essere configurate per il traffico e il caso d’uso.

1. **Si tratta di un livello di protezione, non di tutta la protezione.** La sicurezza avanzata protegge la vetrina dal traffico da bot, se configurata con limiti di velocità, problemi dinamici o problemi del browser in base al modello di traffico. Funziona insieme alle altre protezioni e pratiche di sicurezza e non le sostituisce.

>[!ENDSHADEBOX]

## Funzionamento di Advanced Security

La sicurezza avanzata si concentra sul traffico che arriva al negozio e sulla scelta delle operazioni da eseguire prima che raggiunga il negozio.

- **Gestione bot**: distingue i visitatori automatizzati utili, come i crawler di motori di ricerca, da quelli dannosi e decide come gestirli: consenti, blocca, sfida o limita. Aiuta con tentativi di accesso automatizzati, acquisizione di account e creazione di account falsi, test delle carte, raschiamento dei contenuti, accumulo di inventario e crawler di intelligenza artificiale indesiderati.

- **Limitazione avanzata della frequenza**: limita la frequenza con cui un visitatore può ripetere richieste a pagine, API e risorse specifiche. È particolarmente utile quando il traffico indesiderato si estende su più indirizzi e non può essere arrestato bloccando singoli IP.

- **Protezione DDoS di livello 7**: assorbe un&#39;enorme quantità di richieste progettate per sopraffare la vetrina, lavorando automaticamente al limite. Questo si basa sulla protezione DDoS di livello 3 e 4 già inclusa in Commerce on Cloud Infrastructure.

## Il primo passo è abilitare la sicurezza avanzata {#enabling-advanced-security-is-the-first-step}

Quando Adobe abilita la sicurezza avanzata nel progetto, il servizio viene attivato e viene applicata una policy di base. Ciò include il blocco del traffico classificato come sospetto bot non valido in `sigsci_tags`, visualizzabile in New Relic. Se è necessario bloccare altro traffico in base a `sigsci_tags`, è necessario aggiungere altre regole.

La gestione dei bot e le limitazioni di frequenza sono diverse e devono essere personalizzate. Ogni vetrina presenta traffico, pagine e rischi propri. Per ottenere la protezione prevista, queste regole devono essere personalizzate, ad esempio:

- Quali pagine e API attirano il traffico più indesiderato, ad esempio le pagine di accesso, creazione di account, pagamento, ricerca o prodotto.

- Che tipo di attività stai visualizzando, ad esempio ripetuti tentativi di accesso, raschiamento di contenuti o false iscrizioni di account.

- Come desideri gestire ogni tipo di traffico: bloccato, contestato, limitato o consentito.

- Come trattare i crawler e i fetcher di intelligenza artificiale che accedono al contenuto.

Fino a quando questa configurazione non è completa, il tuo archivio dispone solo della protezione di base e potresti ancora vedere traffico indesiderato. Advanced Security non è un interruttore che si accende e dimentica. Rivederlo regolarmente, perché i pattern di attacco cambiano nel tempo.

La protezione DDoS Layer 7 funziona automaticamente e non richiede configurazione.

>[!NOTE]
>
>**Funzionamento attuale della configurazione e pianificazione.** Al momento, è necessario richiedere le modifiche alla configurazione tramite un [ticket di supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket) e il team di supporto le implementa. All’inizio del 2027, Adobe prevede di rilasciare un’interfaccia self-service nel modulo Fastly per Adobe Commerce, in modo da poter gestire le tue regole bot.

## Utilizzare la sicurezza avanzata

1. **Valuta le tue esigenze.** Utilizza l&#39;app [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) in New Relic per rivedere i tuoi pattern di traffico e bot e parlare con il team del tuo account Adobe per verificare se la sicurezza avanzata è adatta.

1. **Acquisto.** Contatta il team del tuo account Adobe o il rappresentante commerciale Adobe.

1. **Abilitazione richiesta.** Invia un ticket di supporto che includa l’ID del progetto Commerce on Cloud Infrastructure e gli ambienti da abilitare, ad esempio Produzione e staging. L’abilitazione viene generalmente completata entro pochi giorni lavorativi e Adobe conferma quali protezioni sono attive.

1. **Richiedi la configurazione per il tuo caso d&#39;uso.** Invia un ticket di supporto che descriva ciò che visualizzi e ciò che desideri proteggere: le pagine o API interessate, il tipo di attività e come desideri che venga gestita. Il supporto configura le regole con te.

1. **Monitora e perfeziona.** Gli eventi di sicurezza vengono visualizzati nei registri CDN inoltrati al tuo [account New Relic](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management). Rivedi regolarmente e invia un ticket ogni volta che hai bisogno di regole regolate. Una volta che l’interfaccia self-service è disponibile, puoi apportare queste modifiche autonomamente.

>[!TIP]
>
>Quando richiedi la configurazione, includi esempi dai registri di New Relic e dalle date e pagine interessate. Dettagli specifici aiutano a configurare regole adatte alla tua vetrina.

## Cosa è incluso e cosa non è incluso

La sicurezza avanzata è un livello all&#39;interno di un approccio più ampio. Nelle tabelle seguenti vengono raggruppate le funzionalità aggiunte da Advanced Security, quelle già incluse in Commerce on Cloud Infrastructure e quelle che rimangono al di fuori dell’offerta. Si tratta di una sintesi e non sono esaustive.

### Aggiunto da Advanced Security (costo aggiuntivo, solo PaaS)

| Funzionalità | Funzionamento del negozio | Azione richiesta da te |
|---|---|---|
| **Gestione bot** | Identifica il traffico automatizzato, separa i bot utili da quelli dannosi e può consentire, bloccare, sfidare o limitare ciascuno di essi. | **Sì.** Una regola di base che blocca i bot non validi sospetti è attivata per impostazione predefinita. Ulteriori regole sono configurate con il Supporto Adobe per la vetrina.<br><br>La regola predefinita blocca solo il traffico associato a `suspected-bad-bot`. |
| **Gestione bot AI** | Rileva crawler e recuperi di IA e consente di impostare criteri per la gestione di ciascuno di essi. | Verifica `sigsci_tags` nei registri di New Relic per le richieste mappate dal crawler di IA e aggiungilo come regola per il blocco o la limitazione della frequenza. |
| **Limitazione avanzata della velocità** | Limita le richieste ripetute a pagine, API e risorse specifiche, anche quando il traffico proviene da più indirizzi. | Sì. Configurato con il Supporto Adobe per le pagine e le API da proteggere.<br><br>È necessario fornire l&#39;URL o il percorso che deve essere limitato alla tariffa. Se è necessaria una limitazione della velocità di copertura, questa può essere basata sull’agente utente, il dominio, il percorso regex, l’IP e così via. |
| **Sfide dinamiche** | Scegli automaticamente una sfida adatta per i visitatori sospetti, con un impatto minimo sui veri acquirenti. | **Sì, dove necessario.** Configurato con il supporto di Adobe.<br><br>Il caso d&#39;uso per optare per una sfida del browser o una sfida dinamica si verifica in presenza di attacchi distribuiti tra URL con parametri di query variabili, ad esempio `?query=1&size=5`. |
| **Protezione DDoS di livello 7** | Assorbe i flussi di richieste a livello di applicazione al limite prima che raggiungano il negozio. | No. Funziona automaticamente una volta attivato. |

### Già incluso con Adobe Commerce su infrastruttura cloud

| Funzionalità | Funzionamento del negozio | Azione richiesta da te |
|---|---|---|
| **Protezione DDoS di livello 3 e 4** | Protezione da attacchi a livello di rete. Abilitato automaticamente con la rete CDN Fastly. | No. |
| **Firewall applicazione Web (WAF)** | Protezione gestita contro attacchi comuni alle applicazioni web, tra cui OWASP Top Ten. Disponibile negli ambienti di produzione. | No. Gestito da Adobe. |
| **Controlli VCL Fastly esistenti** | Regole personalizzate come IP, blocco geografico e user-agent. La sicurezza avanzata non li modifica e continua a lavorare insieme a loro. | Facoltativo. Gestisci le tue regole. |

### Non fa parte di Advanced Security

| Funzionalità | Funzionamento del negozio | Azione richiesta da te |
|---|---|---|
| **Prevenzione delle frodi** | La sicurezza avanzata protegge il traffico ai margini. Non valuta i pagamenti o le transazioni per frode. | Utilizza una soluzione dedicata per la prevenzione delle frodi. |
| **Gestione dell&#39;identità del cliente e degli accessi** | La gestione delle modalità di accesso di clienti e amministratori e di ciò a cui possono accedere rimane parte della configurazione del tuo negozio. | Utilizza le tue procedure e gli strumenti di gestione delle identità e degli accessi. |
| **Procedure di sicurezza e conformità delle applicazioni** | Lo sviluppo sicuro, i test di vulnerabilità e i programmi di conformità alle normative non rientrano nell’ambito della sicurezza avanzata. | Utilizza strumenti e processi dedicati. |

>[!NOTE]
>
>Nessun singolo prodotto di sicurezza è in grado di fermare ogni minaccia. La sicurezza avanzata è progettata per ridurre l&#39;impatto del traffico automatizzato e di volumi elevati sulla vetrina. Non sostituisce un programma di sicurezza completo. Per una panoramica completa delle responsabilità di Adobe e dei clienti, vedere il [modello di responsabilità condivisa](https://experienceleague.adobe.com/it/docs/commerce-operations/security-and-compliance/shared-responsibility).

## Esempi di traffico da bot e opzioni di ottimizzazione

Di seguito sono riportati alcuni esempi di come utilizzare le opzioni di ottimizzazione in base al modello di traffico osservato.

| Pattern di traffico | Cosa controllare | Funzioni disponibili per l&#39;uso | Riferimento |
|---|---|---|---|
| IP singolo o set di IP identificabili che inviano un numero elevato di richieste | Se si tratta di un singolo IP, controlla se è presente la scansione. Se non è legittimo, utilizza il blocco del codice paese o il blocco IP con normali VCL. | Aggiornamento VCL<br>Blocchi di codice paese<br>Regola di blocco di segnale specifica | [Definizione delle condizioni della regola](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[Utilizzo dei segnali di sistema](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| Attacchi automatizzati sugli endpoint REST API senza autenticazione corretta | Verifica gli endpoint API e gli endpoint di percorso specifici. | Limitazione della frequenza in base a:<br>IP<br>Agenti utente<br>Area<br>Percorso | [Utilizzo delle regole avanzate di limitazione della velocità](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| Attacchi di busting della cache mediante parametri di query manipolati | Verificare se il blocco della cache è dovuto alla navigazione filtrata o a modifiche dei parametri di query, ad esempio `?size=9&color=red`. | Problema del browser o sfida dinamica | [Tipi di sfida](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| Crawler o recuperi di IA indesiderati che accedono al contenuto | Verifica se il traffico è taggato come crawler AI, bot verificati e così via. | Blocco basato sul segnale con tag `sigsci_tags` | [Utilizzo dei segnali di sistema](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**Storefront headless.** Se la vetrina è ospitata o distribuita da un provider di vetrine separato, puoi collaborare con tale provider per valutare le funzionalità di gestione e sicurezza dei bot disponibili per le pagine della vetrina. La sicurezza avanzata si applica al traffico gestito tramite il progetto Commerce on Cloud Infrastructure.

## Domande frequenti

**La sicurezza avanzata è disponibile per tutte le offerte Adobe Commerce?**

No. È disponibile solo per progetti Adobe Commerce su infrastruttura cloud (PaaS).

**Il mio archivio sarà completamente protetto non appena la sicurezza avanzata sarà abilitata?**

È possibile ottenere la protezione della linea di base e la protezione automatica DDoS Layer 7. Affinché la gestione dei bot e la limitazione della frequenza siano efficaci nel tuo caso d’uso, è necessario configurarli per la vetrina. Vedere [Abilitare la sicurezza avanzata è il primo passaggio](#enabling-advanced-security-is-the-first-step).

**Posso cambiare le impostazioni?**

Non ancora. Oggi, il supporto Adobe Commerce apporta modifiche alla configurazione tramite un ticket di supporto. Adobe prevede di rilasciare un’interfaccia self-service nel modulo Fastly per Adobe Commerce all’inizio del 2027.

**La protezione avanzata sostituisce il firewall dell&#39;applicazione Web?**

No. Funziona insieme alla protezione WAF e Layer 3 e 4 DDoS già inclusa in Commerce on Cloud Infrastructure.

**La protezione avanzata impedisce le frodi?**

No. La sicurezza avanzata protegge la vetrina dal traffico automatico indesiderato. Non include la prevenzione delle frodi nei pagamenti o nelle transazioni, quindi utilizza a tale scopo una soluzione dedicata di prevenzione delle frodi.

**Posso vedere cosa sta bloccando la sicurezza avanzata?**

L’attività della gestione dei bot e le regole di limitazione della frequenza vengono visualizzate nei registri CDN inoltrati al tuo account New Relic. I dettagli sul traffico bloccato dalla protezione DDoS di Layer 7 sono disponibili su richiesta dal supporto Adobe Commerce.

## Risorse aggiuntive

Per ulteriori informazioni sulla sicurezza avanzata e sulle relative istruzioni di protezione, consulta le risorse seguenti.

### Sicurezza avanzata

- [Sicurezza avanzata di Adobe Commerce](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [Richiedi protezione avanzata](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### Linee guida sulla sicurezza correlate

- [Servizio Web Application Firewall (WAF)](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [Protezione DDoS Layer 3 e 4](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [Modello di responsabilità condivisa](https://experienceleague.adobe.com/it/docs/commerce-operations/security-and-compliance/shared-responsibility)

### Supporto

- [Inviare un ticket di supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
