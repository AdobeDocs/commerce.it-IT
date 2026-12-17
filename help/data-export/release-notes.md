---
title: Note sulla versione [!DNL SaaS Data Export Extension]
description: Informazioni aggiornate sulla versione di [!DNL Data Export Extension] per Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Services, Release Notes
recommendations: noCatalog
exl-id: 8ae51d3d-8c12-4607-b7e5-985033143a84
TQID: 'https://experienceleague.adobe.com/l3Z3-ncMTQ3j-4s6xL9X8ZYtlBHqzhBfMLc2jL4Kv6A'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: f87a3d1cd1e8c0923fcf2dc5a763a5c1da4f1251
workflow-type: tm+mt
source-wordcount: '3867'
ht-degree: 0%
---
# Note sulla versione [!DNL SaaS Data Export Extension]

Queste note sulla versione descrivono le versioni più recenti dell&#39;estensione [!DNL SaaS data export]. È disponibile il supporto per la versione principale rilasciata corrente. Vengono fornite a titolo di riferimento le note sulla versione per le versioni precedenti.

Gli aggiornamenti includono:

![Nuove](../assets/new.svg) nuove funzionalità
![Correzioni](../assets/fix.svg) correzioni e miglioramenti
![Bug](../assets/bug.svg) problemi noti

>[!NOTE]
>
>L&#39;estensione [!DNL SaaS data export] è una raccolta di moduli installati automaticamente con [!DNL Live Search], [!DNL Product Recommendations] e [!DNL Catalog Service]. È possibile controllare la versione installata nel sistema utilizzando [!DNL Composer]. In alcuni casi, potrebbe essere utile aggiornare l’estensione di esportazione dei dati sul sistema per rilevare correzioni o nuove funzionalità senza aggiornare la versione del servizio Commerce.

## Versioni del 2026 {#release-notes-2026}

### Versione 103.6.4

_16 dicembre 2026_

![Correzione](../assets/fix.svg) di una condizione che ha causato un errore nella compilazione dell&#39;iniezione di dipendenza. <!--MDEE-1501-->

### Versione 103.6.3

_9 dicembre 2026_

![Correzione](../assets/fix.svg) è stata aggiunta la possibilità di definire e gestire attributi di categoria personalizzati dall&#39;amministratore. <!--MDEE-1463-->
![Correzione](../assets/fix.svg) della gestione del prezzo del livello corretta quando vengono applicati diversi tipi di sconto. <!--MDEE-1494-->
![Correzione](../assets/fix.svg) Aggiornamenti corretti della disponibilità dei prodotti quando si cambia scorta. <!--MDEE-729-->

### Versione 103.6.2

_4 dicembre 2026_

![Correzione](../assets/fix.svg) **È stata migliorata la convalida degli URL per le richieste API.** Questa correzione riduce il rischio di esposizione delle credenziali a destinazioni non desiderate. <!--MDEE-1495-->

### Versione 103.6.1

_16 novembre 2026_

![Correzione](../assets/fix.svg): rimossi i moduli `InventoryDataExporter` e `SaaSInventory`. Di conseguenza, alcuni dati relativi all’inventario non vengono più esportati. <!--MDEE-1482-->
![Correzione](../assets/fix.svg) Rimuovere i metapacchetti obsoleti. <!--MDEE-1197-->

### Versione 103.6.0

_21 ottobre 2026_

![Nuovi](../assets/new.svg) **Attributi di riepilogo della revisione dei prodotti** - Aggiunti attributi di prodotto gestiti dal sistema per il conteggio delle revisioni approvate (`ac_review_count`) e la valutazione media (`ac_rating_summary`). Quando è abilitata la sincronizzazione del riepilogo delle revisioni, questi valori vengono esportati in Catalog Service in modo che le vetrine possano visualizzare i conteggi delle revisioni e le classificazioni a stella. <!--MDEE-1414-->

### Versione 103.5.2

_19 ottobre 2026_

![Correzione](../assets/fix.svg) **Identificazione categoria coerente**—È stata ripristinata l&#39;identificazione del feed categoria utilizzando l&#39;ID categoria e il codice di visualizzazione archivio nell&#39;API GraphQL di [Catalog Service per i servizi Storefront](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/){page="_blank"} supportati in Adobe Commerce as a Cloud Service, Adobe Commerce on Cloud e on-premise. Questo aggiornamento evita che i movimenti di categoria contrassegnino erroneamente le categorie come eliminate. <!--MDEE-1473-->

![Correzione](../assets/fix.svg) **Elaborazione dell&#39;opzione di attributo affidabile in PHP 8.5**: è stata corretta la gestione del valore dell&#39;opzione di attributo per evitare errori di esportazione del feed di prodotto quando le etichette di opzione fanno riferimento a un archivio mancante. <!--MDEE-1472-->

![Correzione](../assets/fix.svg) **Sincronizzazione affidabile del prodotto configurabile in PHP 8.5**—È stato risolto un problema che impediva la corretta sincronizzazione dei prodotti configurabili a causa di valori di attributi figlio nulli. <!--MDEE-1474-->

### Versione 103.5.1

_14 ottobre 2026_

![Correzione](../assets/fix.svg) **Il tipo di attributo Numero è ora disponibile durante la creazione di attributi di prodotto nell&#39;interfaccia utente di amministrazione**. Questo attributo abilita l’ordinamento numerico e il filtro degli intervalli in Live Search. <!--MDEE-1416 -->

### Versione 103.5.0

_13 ottobre 2026_

![Correzione](../assets/fix.svg) **Visibilità attributi accurata nei metadati esportati**-È stato risolto un problema a causa del quale il campo di visibilità attributi esportava l&#39;impostazione di visibilità amministratore invece dell&#39;impostazione di visibilità storefront. I servizi Commerce connessi ricevono ora la visibilità corretta per ogni attributo. <!--MDEE-932-->

![Nuovi](../assets/new.svg) **Filtri di intervallo per attributi di prodotto numerici**-Aggiornati attributi di prodotto per supportare il tipo di input **Numero**. Questo tipo di input si applica agli attributi che memorizzano valori decimali, inclusi numeri negativi, senza visualizzare un simbolo di valuta. Vengono esportati con metadati che consentono a [!DNL Live Search] di generare facet di intervallo, in modo che gli acquirenti possano filtrare in base a misurazioni quali la temperatura operativa. <!--MDEE-1416-->

![Correzione](../assets/fix.svg) **Valori di attributi di prezzo personalizzati coerenti**-I valori di attributi di prezzo personalizzati vengono ora esportati con due posizioni decimali, nella valuta predefinita del negozio, in modo che la formattazione del prezzo nella vetrina corrisponda al formato dei dati del prezzo.<!--MDEE-1459-->

### Versione 103.4.35

_17 settembre 2026_

![Correzione](../assets/fix.svg) aggiornamenti per supportare l&#39;integrazione di Adobe Commerce Optimizer con Adobe Commerce.<!--MDEE-1464-->

### Versione 103.4.34

_2 settembre 2026_

![Correzione](../assets/fix.svg) aggiornamenti per supportare l&#39;integrazione di Adobe Commerce Optimizer con Adobe Commerce.<!--MDEE-1417-->

### Versione 103.4.33

_1 settembre 2026_

![Correzione](../assets/fix.svg) **Risincronizzazioni più rapide per i cataloghi con più viste store**-I feed di prodotti e categorie ora filtrano per vista store prima di estrarre i dati, anziché estrarre ogni vista store e successivamente eliminare i risultati irrilevanti. Questo aggiornamento migliora in modo significativo le prestazioni di risincronizzazione per i cataloghi con molte visualizzazioni dello store, soprattutto quando si utilizza Adobe Commerce Optimizer. <!--MDEE-1441-->

### Versione 103.4.32

_25 agosto 2026_

![Nuove](../assets/new.svg) **Le opzioni personalizzabili incluse nel feed del prodotto**-Le opzioni personalizzabili del prodotto, ad esempio campioni colore, selezioni dimensioni o campi di personalizzazione, vengono ora esportate come attributo del prodotto `customizable_options`. L&#39;attributo include il titolo di ogni opzione, se necessario, e i relativi valori disponibili, in modo che i servizi Commerce connessi possano visualizzare dati accurati sulle opzioni personalizzabili nella vetrina. <!--MDEE-1029-->

![Correzione](../assets/fix.svg) **Sincronizzazione delle autorizzazioni per le categorie affidabili**-È stato risolto un problema che impediva la completa risincronizzazione del feed delle autorizzazioni per le categorie per le configurazioni in cui manca un ID sito Web, causando errori di sincronizzazione. <!--MDEE-1411-->

### Versione 103.4.31

_7 agosto 2026_

![Correzione](../assets/fix.svg) **Riduci elaborazione non necessaria**-L&#39;estensione SaaS Data Export ora ignora l&#39;indicizzazione per ridurre l&#39;elaborazione non necessaria se Commerce Services Connector non è configurato. <!--MDEE-1413-->
![Correzione](../assets/fix.svg) Non utilizzare row_id. <!--MDEE-830-->

### Versione 103.4.30

_10 luglio 2026_

![Correzione](../assets/fix.svg) è stata corretta la funzionalità Filtro griglia stato feed in base all&#39;ID nella pagina Stato sincronizzazione feed dati in Amministrazione Commerce, in modo che i record di feed corrispondenti vengano visualizzati correttamente quando si filtra in base all&#39;ID feed. <!--MDEE-1396-->
![New](../assets/new.svg) ha aggiunto un&#39;opzione `--force` al comando `bin/magento saas:resync` per risincronizzare tutti i feed di dati selezionati anche quando sono già visualizzati come sincronizzati, semplificando gli scenari di risincronizzazione e ripristino completi. <!--MDEE-1334-->

### Versione 103.4.29

_6 luglio 2026_

![Correzione](../assets/fix.svg) è stato risolto un problema che causava la variazione dell&#39;ordine dei collegamenti di prodotti correlati, di upselling e di cross-selling nel feed dei prodotti, con conseguente reinvio dei prodotti invariati a ogni esecuzione di `bin/magento saas:resync --feed products`. Questi collegamenti ora vengono esportati in un ordine coerente, pertanto i prodotti vengono risincronizzati solo quando cambiano effettivamente. <!--MDEE-1391-->
![Correzione](../assets/fix.svg) è stato risolto un problema a causa del quale i feed dei prezzi inviavano prezzi base completi invece dei prezzi delle regole del catalogo per i siti Web nei fusi orari precedenti a UTC (ad esempio, Stati Uniti e Canada) nelle prime ore del mattino in UTC. I prezzi delle regole di catalogo ora vengono consegnati correttamente indipendentemente dal fuso orario di un sito web. <!--MDEE-1401-->

### Versione 103.4.28

_11 giugno 2026_

![Correzione](../assets/fix.svg) **URL di categoria accurati dopo aggiornamenti pianificati**-È stato risolto un problema a causa del quale le modifiche all&#39;URL di categoria pianificati potevano lasciare dei tag duplicati o non aggiornati nei servizi Commerce connessi. I collegamenti di navigazione per categorie e per categorie di prodotti ora mostrano l’URL aggiornato dopo l’applicazione della modifica.

### Versione 103.4.27

_4 giugno 2026_

![Correzione](../assets/fix.svg) **I prodotti bundle rimangono visibili dopo gli aggiornamenti simultanei del catalogo**-È stato corretto un problema a causa del quale i prodotti bundle non venivano visualizzati nella vetrina quando i prodotti configurabili e bundle venivano aggiornati contemporaneamente. Dopo aver aggiornato `magento/module-data-exporter` alla versione 103.4.27, il feed dei prodotti viene automaticamente pianificato per la risincronizzazione al fine di correggere le incoerenze dei dati del bundle esistenti in [!DNL Catalog Service], [!DNL Live Search] e altri servizi Commerce connessi.
<!--MDEE-1379-->

### Versione 103.4.26

_2 giugno 2026_

![Correzione](../assets/fix.svg) **Aggiornamenti del feed di prodotto dopo modifiche alla valuta**-Quando si modificano le impostazioni della valuta dell&#39;archivio, i prodotti interessati vengono nuovamente messi in coda per l&#39;esportazione in modo che Live Search, Catalog Service, Product Recommendations e altri servizi Commerce connessi visualizzino prezzi aggiornati. <!--MDEE-1376-->

![Correzione](../assets/fix.svg) **Le categorie figlio riflettono lo stato padre disabilitato**-Quando si disabilita una categoria principale, le categorie figlio vengono ora esportate come inattive in modo che i servizi Commerce connessi non considerino i prodotti di tali categorie come individuabili. <!--MDEE-1369-->

### Versione 103.4.25

_19 maggio 2026_

![Correzione](../assets/fix.svg) **Pulizia ottimizzata dei dati di feed obsoleti** I record di feed lasciati da entità eliminate vengono ora rimossi in modo più efficiente, riducendo l&#39;utilizzo dell&#39;archiviazione del database.<!--MDEE-1355-->

### Versione 103.4.24

_5 maggio 2026_

![Correzione](../assets/fix.svg) **Risoluzione dei problemi più semplice dai registri di esportazione**-Molti errori e avvisi relativi alle esportazioni ora includono codici di registro coerenti. Questi codici consentono di tracciare i problemi più rapidamente quando si lavora con il supporto o con la documentazione. Per informazioni dettagliate, vedere [Riferimento codici di registro](troubleshooting/log-codes-reference.md).
<!--MDEE-1276-->

![Correzione](../assets/fix.svg) **Risincronizzazione automatica quando cambiano le etichette delle opzioni di attributo**-Modifica delle etichette delle opzioni dell&#39;attributo del prodotto per una visualizzazione archivio (inclusi gli attributi a selezione multipla) ora mette in coda i prodotti interessati per l&#39;esportazione di nuovo in modo che Live Search, Product Recommendations, Catalog Service e altri servizi Commerce connessi visualizzino le etichette del facet e del filtro aggiornate nelle visualizzazioni acquirente. In precedenza, le modifiche apportate solo alle etichette potevano lasciare i cataloghi SaaS con parole non aggiornate fino a quando una modifica più ampia del prodotto non attivava la sincronizzazione.
<!--MDEE-1337-->

![Correzione](../assets/fix.svg) **Stato affidabile e visibilità quando mancano i dati dell&#39;ambito predefinito**-L&#39;esportazione del prodotto gestisce le lacune nell&#39;ambito amministratore predefinito in modo che i servizi connessi vengano attivati, disabilitati e visualizzati correttamente. I valori specifici dello store impostati hanno comunque la precedenza.

<!--MDEE-1341-->

![Correzione](../assets/fix.svg) **Le autorizzazioni del catalogo vengono rispettate in più gruppi di store**-Nelle impostazioni di store complessi, i prodotti consentiti rimangono individuabili in Live Search ed esperienze correlate per i gruppi di clienti corretti invece di essere nascosti quando le regole delle autorizzazioni sono in conflitto.

<!--MDEE-1334-->

![Correzione](../assets/fix.svg) **Avviso più chiaro prima di reimpostare un feed completo**-L&#39;utilizzo di `saas:resync` con l&#39;opzione `--cleanup-feed` spiega ora che lo stato di esportazione locale è reimpostato e SaaS può non essere sincronizzato con il catalogo. Utilizza questa opzione solo per le ricompilazioni complete dell’ambiente, non per la risoluzione dei problemi di routine.


### Versione 103.4.23

_20 aprile 2026_

![Correzione](../assets/fix.svg) **Errori SQL risolti durante l&#39;eliminazione degli attributi EAV statici**-Il plug-in ProductAttributeDelete non genera più errori SQL durante l&#39;eliminazione degli attributi EAV statici, garantendo una gestione degli attributi più fluida e una maggiore affidabilità del sistema. <!--MDEE-1336-->
![Correzione](../assets/fix.svg) **Esportazione del percorso di categoria fissa dopo lo spostamento della categoria**- Assicura che il feed delle categorie aggiorni correttamente `url_path` quando una categoria viene spostata in un altro elemento padre, impedendo percorsi di categoria mancanti o non aggiornati nei servizi Commerce connessi.<!--MDEE-1331-->
![Correzione](../assets/fix.svg) **Gli aggiornamenti delle categorie pianificati migliorati per i prodotti correlati**. Gli aggiornamenti pianificati per gli URL delle categorie ora interessano solo le categorie previste, preservando l&#39;integrità dei dati e impedendo modifiche non intenzionali ai prodotti correlati. Ora le modifiche pianificate all’URL della categoria vengono applicate correttamente ai dati esportati, mantenendo la navigazione della vetrina e i servizi collegati allineati al catalogo corrente.
<!--MDEE-1321-->

### Versione 103.4.22

_13 aprile 2026_

![Correzione](../assets/fix.svg) **Sincronizzazione dati migliorata**

- È stato risolto un problema a causa del quale i prodotti eliminati non venivano rimossi correttamente dai servizi Commerce connessi se il servizio di esportazione non era disponibile durante l’eliminazione. Le operazioni di nuovo tentativo e risincronizzazione ora garantiscono che i prodotti eliminati siano correttamente rispecchiati in SaaS. <!--MDEE-1319-->
- È ora possibile esportare le entità catalogo (prodotti e categorie) nei servizi Commerce connessi anche se mancano i valori degli attributi per la vista archivio di amministrazione. Ciò migliora la compatibilità con le estensioni di terze parti e riduce gli errori di esportazione dovuti a valori predefiniti mancanti. <!--MDEE-1333-->

![Correzione](../assets/fix.svg) è stato risolto un errore nella pagina Stato di sincronizzazione feed dati che poteva verificarsi quando i record di feed contenevano dati imprevisti o mancanti. Il sistema ora gestisce questi casi con facilità, migliorando la stabilità e prevenendo gli arresti anomali. Se si utilizza il connettore Adobe Commerce Optimizer per sincronizzare i dati da Adobe Commerce a Adobe Commerce Optimizer, eseguire l&#39;aggiornamento a [Connettore Adobe Commerce Optimizer versione 1.0.11](https://experienceleague.adobe.com/it/docs/commerce/aco-optimizer-connector/release-notes) o successiva per la correzione.<!--MDEE-1327-->

### Versione 103.4.21

_2 aprile 2026_

![Correzione](../assets/fix.svg) **Maggiore affidabilità della risincronizzazione manuale dell&#39;indicizzatore di autorizzazioni delle categorie**-È stato risolto un problema che poteva causare l&#39;invisibilità temporanea di alcuni prodotti durante l&#39;esecuzione degli indicizzatori in un determinato ordine. Il sistema ora applica l&#39;ordine corretto e attiva automaticamente una risincronizzazione completa quando necessario, assicurando che tutti i prodotti rimangano visibili dopo le operazioni manuali di reindicizzazione. <!--MDEE-1332-->

### Versione 103.4.20

_5 marzo 2026_

![Correzione](../assets/fix.svg) È stata assicurata la compatibilità con le versioni future di PHP aggiornando il processo dell&#39;indice del feed di prodotto per evitare l&#39;uso obsoleto di null come offset dell&#39;array. Ciò migliora la stabilità durante l&#39;indicizzazione.<!--MDEE-1306-->

![Correzione](../assets/fix.svg) È stata migliorata la sincronizzazione dei feed di prodotto per i dati delle categorie. Ora, quando si aggiorna un URL di categoria nell&#39;interfaccia utente di amministrazione di Commerce, il feed di prodotti viene aggiornato automaticamente in modo da riflettere il nuovo percorso della categoria. Non sono richieste azioni manuali e i risultati della ricerca prodotti sono sempre aggiornati dopo la modifica dell&#39;URL di una categoria.<!--MDEE-1294-->

### Versione 103.4.19

_6 febbraio 2026_

![Correzione](../assets/fix.svg) è stato risolto un problema che impediva il corretto funzionamento del comando `di:compile` in PHP 8.5. Il processo di compilazione ora viene completato correttamente, garantendo la compatibilità con la versione PHP più recente.<!--MDEE-1299-->

### Versione 103.4.18

_2 febbraio 2026_

![Correzione](../assets/fix.svg) è stato risolto un problema a causa del quale i batch di elementi potevano superare il limite consentito durante gli aggiornamenti, causando `items_limit_exceeded` errori durante la sincronizzazione dei dati con [Servizi Commerce](https://experienceleague.adobe.com/it/docs/commerce/user-guides/home) o [Adobe Commerce Optimizer](https://experienceleague.adobe.com/it/docs/commerce/optimizer/setup/data-sync). <!--MDEE-1264-->

![Correzione](../assets/fix.svg) È stata migliorata l&#39;affidabilità delle esportazioni di dati di prodotto aggiungendo logica per registrare gli elementi non riusciti durante la raccolta di opzioni di prodotto bundle. <!--CCSAAS-4458-->

### Versione 103.4.17

_5 gennaio 2026_

![Correzione](../assets/fix.svg) Aggiornamento dell&#39;estensione di esportazione dei dati (`magento/module-data-exporter`) per rimuovere la dipendenza `magento/module-analytics`, che non è più necessaria.<!--MDEE-1260-->

![Correzione](../assets/fix.svg) è stato risolto un problema che impediva l&#39;aggiornamento dei prezzi del livello di un prodotto rimuovendo i vecchi valori, con conseguenti movimenti di prezzo del livello duplicati o obsoleti. Ora, dopo gli aggiornamenti vengono visualizzati solo i prezzi correnti del livello. <!--MDEE-1157-->

![Correzione](../assets/fix.svg) è stato risolto un problema a causa del quale i prodotti con un prezzo di $ 0 o uno sconto del 100% non venivano visualizzati come gratuiti nella vetrina. I prezzi del carrello e della vetrina ora sono costanti. <!--MDEE-1159-->

![Correzione](../assets/fix.svg) della compatibilità di Symfony 7.4 LTS aggiunta alle estensioni di esportazione dei dati per supportare aggiornamenti e integrazioni futuri. <!--MDEE-1272-->

## Versioni precedenti

### Versione 103.4.16

_24 novembre 2025_

![Correzione](../assets/fix.svg) è stato risolto un problema che impediva ad alcuni indicizzatori di passare alla modalità `Update On Schedule` durante l&#39;installazione o l&#39;aggiornamento a causa di implementazioni ActionInterface mancanti in più indicizzatori. Questa correzione assicura la corretta installazione e aggiornamento dell’estensione senza riscontrare errori relativi all’indicizzatore. <!--MDEE-1235-->

### Versione 103.4.15

_22 ottobre 2025_

![Nuovo](../assets/new.svg) Aggiunta del supporto per l&#39;estensione dello stato di sincronizzazione dei feed di dati per monitorare e risolvere i problemi relativi ai trasferimenti di dati da [!DNL Adobe Commerce] ai servizi connessi ([!DNL Catalog Service], [!DNL Live Search] e [!DNL Product Recommendations]). Per informazioni dettagliate sull&#39;installazione e l&#39;utilizzo di questa estensione, vedere [Monitoraggio dello stato di sincronizzazione dei feed di dati](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status) nella *Guida per l&#39;amministratore di Commerce*. <!--MDEE-954-->

### Versione 103.4.14

_10 ottobre 2025_

![Correzione](../assets/fix.svg) è stato risolto un problema che poteva impedire il completamento del processo [mview indexer](https://developer.adobe.com/commerce/php/development/components/indexing/#mview) se la tabella `cde_product_overrides_feed_cl` non era presente. La correzione assicura una reindicizzazione stabile e impedisce errori di processo correlati a questa tabella in ambienti multi-tenant. <!--MDEE-1175-->

### Versione 103.4.13

_24 settembre 2025_

![Correzione](../assets/fix.svg) è stato risolto un problema che causava il ripristino dell&#39;indice dei feed di prodotto a causa della modifica delle impostazioni di Configurazione Web. <!--MDEE-1154-->

![Correzione](../assets/fix.svg) è stato risolto un problema a causa del quale le opzioni e le varianti di prodotto del bundle potevano essere visualizzate più volte nella risposta del servizio Catalogo, in particolare per i prodotti assegnati a più store o siti Web. Con questa correzione, ogni opzione/variante del bundle viene ora restituita solo una volta per prodotto, garantendo display di vetrina precisi e coerenti sia per i commercianti che per i clienti. <!--MDEE-1167-->

### Versione 103.4.12

_18 settembre 2025_

![Correzione](../assets/fix.svg) è stato risolto un problema a causa del quale in Pagina dettagli prodotto (PDP) non venivano visualizzati gli sconti della regola di prezzo del catalogo quando era presente la determinazione dei prezzi per il gruppo di clienti. Il piano PDP ora mostra correttamente il prezzo più basso.<!--MDEE-1158-->

### Versione 103.4.11

_29 agosto 2025_

![Nuovo](../assets/new.svg) [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."}
È stato aggiunto il supporto per attributi di prodotto aggiuntivi per includere nel feed di prodotto i dati di classe fiscale, serie di attributi e inventario dalle configurazioni di prodotto Commerce. I clienti che desiderano includere questi attributi nei feed di esportazione del prodotto devono aggiungere il modulo Attributi prodotto aggiuntivi al proprio progetto Adobe Commerce. Vedi [Aggiungere classe fiscale, set di attributi e attributi di inventario](add-tax-attribute-set-inventory-attributes.md).<!--MDEE-1135-->

![Correzione](../assets/fix.svg) È stato risolto un problema che causava la sincronizzazione errata degli aggiornamenti dei prodotti eliminati se si verificava un errore durante un indice di prodotti completo. Ora, tutte le eliminazioni di prodotti vengono sincronizzate correttamente anche se si verifica un errore durante il processo di indicizzazione. <!--MDEE-1144-->

### Versione 103.4.10

_18 agosto 2025_

![Correzione](../assets/fix.svg) è stato risolto un problema che causava la restituzione di un tipo errato (`text` invece di `OBJECT`) per alcuni attributi creati in modo dinamico. Ora le informazioni sul tipo corrette vengono restituite in modo coerente, eliminando la necessità di risincronizzazioni manuali o soluzioni alternative.<!--MDEE-1131-->

![Correzione](../assets/fix.svg) è stato risolto un problema che poteva impedire la raccolta dei dati di prodotto durante le sincronizzazioni parziali a causa di errori nel provider di inventario LowStock. Questa correzione garantisce che i dati del prodotto vengano esportati in modo affidabile e che nessun ID prodotto venga ignorato a causa di errori relativi a LowStock.<!--MDEE-1132-->

### Versione 103.4.9

_13 agosto 2025_

![Correzione](../assets/fix.svg) è stato risolto un problema che impediva la rigenerazione dei feed dei prezzi del prodotto in seguito all&#39;eliminazione di un prodotto o alla modifica dello SKU del prodotto.<!--MDEE-1125-->

![Correzione](../assets/fix.svg) è stata migliorata l&#39;elaborazione dell&#39;aggiornamento del prodotto per garantire che le modifiche vengano riportate correttamente quando si aggiorna un prodotto appena creato con lo stesso SKU di un prodotto eliminato in precedenza. La sincronizzazione dei prodotti ora utilizza correttamente gli ID prodotto aggiornati, garantendo un&#39;esportazione accurata e affidabile dei dati.<!--MDEE-1126-->

![Correzione](../assets/fix.svg) è stato risolto un problema a causa del quale Catalog Service poteva restituire dati di variante obsoleti per prodotti configurabili garantendo la pubblicazione degli eventi di aggiornamento del prodotto dopo l&#39;eliminazione degli attributi.<!--MDEE-1127-->

### Versione 103.4.8

_6 agosto 2025_

![Nuovo](../assets/new.svg) Aggiunte informazioni sul prezzo del livello al feed dei prezzi. <!--MDEE-1070-->

![Correzione](../assets/fix.svg) L&#39;estensione Data Exporter ora esporta correttamente i prezzi di selezione del bundle con ambito sito Web, garantendo che i prezzi di vendita riflettano valori precisi basati sulla configurazione &quot;Ambito prezzo catalogo&quot;.<!--MDEE-1115-->

![Correzione](../assets/fix.svg) In precedenza, i prodotti venivano sincronizzati con uno stato `lowStock=true` errato quando si utilizzava Inventory management (Multi-source Inventory management) con configurazione di soglia. Questo problema è stato risolto per garantire una segnalazione accurata delle scorte basse.<!--MDEE-1113-->

### Versione 103.4.7

_22 luglio 2025_

![Correzione](../assets/fix.svg) tabelle obsolete rimosse che memorizzavano le autorizzazioni delle categorie per i prodotti. <!--MDEE-1065-->

### Versione 103.4.6

_20 giugno 2025_

![Correzione](../assets/fix.svg) Esporta i dati di prodotto scaricabili di Adobe Commerce utilizzando l&#39;attributo `ac_downloadable` per l&#39;utilizzo con Adobe Commerce Optimizer. <!--MDEE-1043-->

![Correzione](../assets/fix.svg) dell&#39;errore critico di installazione per Adobe Commerce versione 2.4.4. <!--MDEE-1074-->

### Versione 103.4.5

_27 maggio 2025_

L&#39;esportazione dei dati SaaS ![New](../assets/new.svg) ora supporta il tipo di prodotto Adobe Commerce `giftcard`. Nel feed di dati, i prodotti Gift card vengono esportati come prodotti semplici con il tipo di attributo di prodotto `ac_giftcard`. <!--MDEE-1042-->

![Correzione](../assets/fix.svg) È stata migliorata la segnalazione degli errori di esportazione dei dati. I registri ora includono messaggi di errore più dettagliati, inclusi i dettagli tecnici originali per semplificare il debug e la traccia degli errori. <!--MDEE-1064-->

### Versione 103.4.4

_15 maggio 2025_

![Nuovo](../assets/new.svg) aggiunto un messaggio di avviso visualizzato quando l&#39;argomento `cleanup-feed` viene aggiunto al comando CLI `saas:resync`. L&#39;opzione `--cleanup-feed` deve essere utilizzata con cautela e solo in scenari specifici come dopo la pulizia dell&#39;ambiente o con l&#39;opzione `--dry-run`. Se lo utilizzi in altri casi, si possono verificare perdite di dati e problemi di sincronizzazione. <!--MDEE-1047-->

![Correzione](../assets/fix.svg) Aggiunta di `x-request-id` dalla risposta del server per migliorare la tracciabilità. <!--MDEE-1041-->

![Correzione](../assets/fix.svg) è stato risolto un problema che impediva il salvataggio dello stato di sincronizzazione per l&#39;intero batch di feed, causando un&#39;inutile risincronizzazione. <!--MDEE-1049-->

![Correzione](../assets/fix.svg) è stato risolto un problema per cui tutti i feed nel batch di feed venivano ignorati durante la sincronizzazione se un feed conteneva un errore. <!--MDEE-976-->

![Correzione](../assets/fix.svg) aggiunta del supporto per le dimensioni nell&#39;indicizzatore delle autorizzazioni delle categorie. <!--MDEE-654-->

### Versione 103.4.3

_22 aprile 2025_

![Correzione](../assets/fix.svg) è stato risolto un problema a causa del quale i prodotti venivano ignorati durante il processo di esportazione dei dati a causa di attributi EAV mancanti. <!--MDEE-970-->

### Versione 103.4.2

_16 aprile 2025_

![Correzione](../assets/fix.svg) Aggiunta la possibilità di raccogliere payload di entità in `saas-export.log` durante l&#39;esecuzione della risincronizzazione dei test utilizzando il comando `saas:resync --dry-run` con la variabile di ambiente `EXPORTER_EXTENDED_LOG=1`. <!--MDEE-1023-->

### Versione 103.4.1

_10 aprile 2025_

![Correzione](../assets/fix.svg) Aggiunta di un prefisso alle chiavi della cache QueryXml per evitare conflitti di denominazione con altri moduli. <!--MDEE-1019-->

### Versione 103.4.0

_31 marzo 2025_

![Correzione](../assets/fix.svg) Il feed degli override del prodotto non invia più le autorizzazioni se il prodotto non è assegnato a una categoria.<!--MDEE-449-->

### Versione 103.3.21

_11 marzo 2025_

![Nuovo](../assets/new.svg) è stata aggiunta la funzionalità per sincronizzare parzialmente i feed `products`, `productOverrides` e `productAttributes` in base a un elenco specificato di SKU di prodotto. Utilizzare la nuova funzionalità aggiungendo l&#39;opzione `--by-ids` al comando resync CLI: <!--MDEE-606-->

```shell
bin/magento saas:resync --feed=<FEED_NAME> --by-ids='<SKU1>,<SKU2>,<SKU3>'
```

![Correzione](../assets/fix.svg) Riduzione dei potenziali problemi di compatibilità con PHP 8.4 grazie alla risoluzione delle funzionalità obsolete. <!--MDEE-1002-->

### Versione 103.3.20

_28 febbraio 2025_

![Correzione](../assets/fix.svg) sono stati corretti gli errori `BulkException` non tracciabili in `cron.log` migliorando la messaggistica per gli errori relativi agli errori del processo cron di esportazione dei dati del catalogo.<!--MDEE-966-->

![Correzione](../assets/fix.svg) Sono state migliorate le prestazioni del processo di risincronizzazione dei prodotti nelle istanze con un numero elevato di visualizzazioni dello store. <!--MDEE-974-->

### Versione 103.3.19

_13 febbraio 2025_

![Correzione](../assets/fix.svg) Aggiornamento dell&#39;estensione di esportazione dei dati per migliorare l&#39;estensibilità dei feed. <!--MDEE-936-->

![Correzione](../assets/fix.svg) Il processore di esportazione dei dati ora verifica lo stato dell&#39;indicizzatore prima di una risincronizzazione completa per evitare la perdita accidentale di dati nella tabella dei feed.

### Versione 103.3.18

_28 gennaio 2025_

![Correzione](../assets/fix.svg) Gli aggiornamenti di gestione temporanea per le entità prodotto e categoria ora vengono attivati correttamente negli aggiornamenti dei dati di esportazione dei dati.<!--MDEE-963-->

### Versione 103.3.17

_20 gennaio 2025_

![Correzione](../assets/fix.svg) Aggiunta compatibilità per PHP 8.4. <!--MDEE-941-->

### Versione 103.3.16

_6 gennaio 2025_

![Correzione](../assets/fix.svg) I valori dell&#39;opzione possono essere vuoti per i prodotti configurabili per più visualizzazioni dello store. <!--MDEE-926-->

### Versione 103.3.15

_12 dicembre 2024_

![Correzione](../assets/fix.svg) ha garantito il funzionamento stabile dei test di integrazione nelle configurazioni meno recenti. <!--MDEE-869-->

![Correzione](../assets/fix.svg) Interrompi la propagazione delle opzioni di attributo non necessarie. <!--MDEE-882-->

![Correzione](../assets/fix.svg) è stato corretto il messaggio di errore inviato al log di esportazione dei dati quando la serializzazione dei dati non riesce. <!--MDEE-913-->

![Correzione](../assets/fix.svg) è stata migliorata l&#39;affidabilità di semplici aggiornamenti di prodotto con una copertura di test aggiuntiva. <!--MDEE-886-->

### Versione 103.3.14

_8 ottobre 2024_

![Correzione](../assets/fix.svg) L&#39;indicizzatore di esportazione mantiene ora lo stato corretto per gli indicizzatori dipendenti. In precedenza, questi indici venivano erroneamente invalidati e richiedevano ulteriori controlli e convalide che rallentavano le prestazioni di indicizzazione. <!--MDEE-866-->

### Versione 103.3.13

_1 ottobre 2024_

![Correzione](../assets/fix.svg) Prestazioni migliorate del processo di sincronizzazione dei dati aggiungendo una cache locale per i dati delle opzioni degli attributi.<!--MDEE-864-->

### Versione 103.3.12

_25 settembre 2024_

![Correzione](../assets/fix.svg) è stato risolto un problema che aumentava i tempi di sincronizzazione per i prodotti semplici e virtuali. <!--MDEE-861-->

### Versione 103.3.11

_9 settembre 2024_

![Correzione](../assets/fix.svg) Il servizio di esportazione dati ora invia i dati dei prezzi speciali per i prodotti bundle come percentuale, correggendo un problema precedente in cui era stato inviato come prezzo finale. <!--MDEE-854-->

![Correzione](../assets/fix.svg) Aggiornamento dell&#39;implementazione monolog per compatibilità con Monolog 3. <!--MDEE-858-->

### Versione 103.3.10

_26 agosto 2024_

![Correzione](../assets/fix.svg) è stata corretta la filtrazione di più visualizzazioni dello store per il feed di opzioni personalizzate del prodotto. <!--MDEE-842-->

![Correzione](../assets/fix.svg) I feed non validi vengono inviati nuovamente solo dopo la modifica del valore hash del feed.<!--MDEE-848-->

### Versione 103.3.9

_22 luglio 2024_

![Correzione](../assets/fix.svg) Quando un&#39;entità viene eliminata, il flag `deleted` viene ora propagato per i feed del servizio di valutazione per il sito Web (`scopesWebsite`) e il gruppo di clienti (`scopesCustomerGroup`).<!--MDEE-839-->

### Versione 103.3.8

_17 luglio 2024_

![Correzione](../assets/fix.svg) Le opzioni di configurazione disabilitate non vengono più esportate come opzioni attive.<!--MDEE-812-->

![Correzione](../assets/fix.svg) Le opzioni e i valori vengono aggiornati in un prodotto configurabile quando vengono apportate modifiche a un prodotto secondario. <!--MDEE-835-->

![Nuovo](../assets/new.svg) è stata aggiunta la possibilità di includere dati di attributi di sistema aggiuntivi nel feed di attributi di prodotto.

### Versione 103.3.7

_25 giugno 2024_

![Correzione](../assets/fix.svg) Sono state rimosse le dipendenze non necessarie dal modulo InventoryDataExporter.

![Correzione](../assets/fix.svg) versioni richieste modificate per i moduli inventario inclusi nel modulo CatalogInventoryDataExporter per supportare Adobe Commerce versione 2.4.4.

### Versione 103.3.6

_20 giugno 2024_

![Correzione](../assets/fix.svg) sono stati corretti i deadlock che si verificavano durante la reindicizzazione del feed in modalità multithread. Le query sono ora separate in operazioni di inserimento e aggiornamento.

![Correzione](../assets/fix.svg) ottimizzata la query dei prezzi per cataloghi di grandi dimensioni con molti siti Web.

![Nuovo](../assets/new.svg) aggiunta della logica di esecuzione di un nuovo tentativo per rieseguire le transazioni non riuscite quando si verificano deadlock.

### Versione 103.3.5

_5 giugno 2024_

![Correzione](../assets/fix.svg) Imposta la dipendenza per la versione più recente compatibile dell&#39;esportazione dei dati per il modulo comune SaaS.

![Correzione](../assets/fix.svg) L&#39;istanza `ScopeConfig` è stata sostituita con `ServiceConfigInterface` per supportare diverse configurazioni di servizio.

### Versione 103.3.4

_31 maggio 2024_

![Correzione](../assets/fix.svg) Aggiunta del supporto per la registrazione di controllo del trasferimento dei dati aggiungendo un meccanismo per inviare un evento `data_sent_outside` ogni volta che i dati vengono trasmessi dall&#39;istanza di Commerce a un servizio Commerce. <!--MDEE-785-->

### Versione 103.3.3

_21 maggio 2024_

L&#39;esportazione dei dati SaaS ![New](../assets/new.svg) ora memorizza nella cache gli attributi Entity-Attribute-Value (EAV) per la query dei metadati degli attributi.

![Correzione](../assets/fix.svg) è stato risolto un problema che impediva il salvataggio del feed `InventoryStockStatus` durante un nuovo tentativo se il prodotto era stato eliminato.

### Versione 103.3.2

_14 maggio 2024_

![Correzione](../assets/fix.svg) è stato risolto un problema che causava l&#39;assenza del campo `modifiedAt` dai feed di entità rimossi.

### Versione 103.3.1

_8 maggio 2024_

![Correzione](../assets/fix.svg) è stato risolto un problema che causava la visualizzazione di un messaggio `Invalid Template File` durante la reindicizzazione del feed dei prodotti quando Page Builder è installato.

### Versione 103.3.0

_30 aprile 2024_

![Nuovo](../assets/new.svg) è stata eseguita la migrazione delle tabelle dei feed di esportazione immediata nella struttura unificata:
`id`, `source_entity_id`, `feed_id`, `modified_at`, `is_deleted`, `status`, `feed_data`, `feed_hash`, `errors`

![Nuovo](../assets/new.svg) ha eseguito la migrazione dei feed di catalogo e inventario alla soluzione di esportazione immediata.

![Nuovo](../assets/new.svg) ha rinominato i processi cron del feed di esportazione immediata in `*_feed_resend_failed_items`.

![Nuovo](../assets/new.svg) ha rinominato i feed di esportazione immediati, gli ID di visualizzazione dell&#39;indicizzatore e le tabelle di registro delle modifiche.

- tabelle di feed (e ID di visualizzazione dell’indicizzatore):

  - `catalog_data_exporter_products` -> `cde_products_feed`
  - `catalog_data_exporter_product_attributes` -> `cde_product_attributes_feed`
  - `catalog_data_exporter_categories` -> `cde_categories_feed`
  - `catalog_data_exporter_product_prices` -> `cde_product_prices_feed`
  - `catalog_data_exporter_product_variants` -> `cde_product_variants_feed`
  - `inventory_data_exporter_stock_status` -> `inventory_data_exporter_stock_status_feed`

- modifica dei nomi delle tabelle di registro: segue lo stesso pattern di denominazione delle tabelle di feed, ma modifica dei nomi delle tabelle di registro aggiunge un suffisso `_cl`. Esempio: `catalog_data_exporter_products_cl`-> `cde-products_feed_cl`

Se disponi di codice personalizzato che fa riferimento a una di queste entità, aggiorna i riferimenti con i nuovi nomi per garantire che il codice continui a funzionare correttamente.

![Correzione](../assets/fix.svg) Imposta il campo `modified_at` nei dati del feed solo per i feed che lo richiedono.

![Correzione](../assets/fix.svg) Modificare la query `productAttributes` per recuperare solo gli attributi del prodotto.

### Versione 103.2.6

_23 aprile 2024_

![Correzione](../assets/fix.svg) è stato risolto un problema che impediva la reindicizzazione dei feed quando le tabelle hanno un prefisso.

### Versione 103.2.5

_19 aprile 2024_

![Correzione](../assets/fix.svg) Ottimizzata la query del prezzo.

### Versione 103.2.4

_12 aprile 2024_

![Correzione](../assets/fix.svg) è stato corretto lo stato Stock errato visualizzato per un prodotto quando Commerce Inventory management è abilitato.

### Versione 103.2.3

_3 aprile 2024_

![Correzione](../assets/fix.svg) prezzo speciale fisso a livello di sito Web.

![Correzione](../assets/fix.svg) aggiunto mutex per tutti i feed elaborati.

### Versione 103.2.2

_14 marzo 2024_

![Correzione](../assets/fix.svg) Miglioramento della strategia di invio in batch dei feed per i cataloghi di grandi dimensioni. La tabella dei batch ora è compilata con un numero limitato di ID per ridurre l’utilizzo di memoria.

![Correzione](../assets/fix.svg) eliminata dipendenza rigida di CommerceInventoryDataExporter ai moduli MSI.

![Correzione](../assets/fix.svg) Sono stati migliorati `commerce-data-exporter` registri per raccogliere ulteriori informazioni e organizzarli in base a diverse fasi di esportazione.

### Versione 103.2.1

_5 marzo 2024_

- È stata rilasciata la versione aggiornata.

### Versione 103.2.0

_21 febbraio 2024_

- È stata aggiunta la sincronizzazione di dati multi-thread per prodotti e prezzi.



