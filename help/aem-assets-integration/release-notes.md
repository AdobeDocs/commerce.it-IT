---
title: Note sulla versione dell’integrazione AEM Assets
description: Consulta le note sulla versione per informazioni su tutte le versioni di Integrazione di AEM Assets.
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# Note sulla versione dell’integrazione AEM Assets

Queste note sulla versione descrivono tutte le versioni di AEM Assets Integration e includono:

![Nuove](../assets/new.svg) nuove funzionalità
![Problema risolto](../assets/fix.svg) correzioni e miglioramenti
![Problema noto](../assets/bug.svg) Problemi noti

Per le modifiche e le correzioni delle funzionalità rilasciate al di fuori della normale versione di rilascio delle funzionalità, controlla le sezioni _Aggiornamenti dei servizi ospitati_.

Ulteriori informazioni sulle prossime versioni, sul supporto del prodotto e sulle versioni di Adobe Commerce che supportano l&#39;estensione per l&#39;integrazione di AEM Assets. Consulta gli argomenti [Pianificazione delle versioni](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule) e [Disponibilità del prodotto](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability) di Adobe Commerce.

## Aggiornamenti dei servizi in hosting

Queste note sulla versione descrivono le modifiche e le correzioni apportate alle funzioni e sono state rilasciate al di fuori delle normali versioni del servizio ospitato.

+++Aggiornamenti dei servizi in hosting

_11 settembre 2025_

![Nuovo problema](../assets/new.svg) Aggiornamento degli [endpoint di corrispondenza automatica personalizzati](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} con un nuovo attributo `asset_matches`.

_11 febbraio 2025_

![Nuovo problema](../assets/new.svg) Ora gli esercenti possono sincronizzare le immagini per prodotti e categorie.

+++

## v1.4.13

_14 dicembre 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.6 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1368 --> che impediva l&#39;eliminazione di un&#39;immagine da [!DNL AEM Assets] se all&#39;immagine non era stato assegnato alcun ruolo immagine. [!DNL Catalog Service]Queste eliminazioni ora si sincronizzano con [!DNL Catalog Service], pertanto l&#39;immagine non viene più visualizzata nella vetrina.

## v1.4.12

_28 ottobre 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.6 e successive.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-1335 --> È stata corretta la gestione delle immagini delle categorie quando si cambiava la proprietà della visualizzazione tra Adobe Commerce e AEM Assets. Le selezioni delle risorse AEM ora sono memorizzate in un attributo `asset_role_image` dedicato, che viene mantenuto quando la proprietà cambia. Le operazioni di lettura ed esportazione delle immagini delle categorie utilizzano il valore AEM asset-role quando AEM Assets è responsabile della visualizzazione, inclusi i valori specifici della visualizzazione store durante l’esportazione. Gli URL di consegna risorse HTTP/HTTPS AEM esistenti nella categoria `image` vengono migrati al nuovo attributo senza sovrascrivere i valori dei ruoli delle risorse esistenti.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-2180 -->. Il campo categoria GraphQL `asset_role_image` è stato corretto e restituiva `null` quando Adobe Commerce è responsabile della visualizzazione e il valore categoria asset-role quando AEM Assets è responsabile della visualizzazione.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-2180 --> a causa del quale i ruoli delle risorse AEM non venivano esportati correttamente nel feed del prodotto. Ora i ruoli delle risorse di AEM vengono esportati correttamente.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-1338 -->. Sono state aggiornate le dipendenze dei pacchetti, inclusi il ripristino dei requisiti espliciti per Adobe IMS, gli eventi Commerce e i pacchetti ID servizi, e la rimozione del requisito `magento/framework` esplicito.

## v1.4.9

_7 ottobre 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> che causava la visualizzazione di un errore `Deprecated Functionality` durante la creazione di una categoria nell&#39;amministratore, perché `null` veniva utilizzato come offset dell&#39;array. Ora il modulo **New Category** viene caricato senza l&#39;avviso di rimozione e le categorie possono essere create correttamente.

## v1.4.8

_5 ottobre 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1339 --> a causa del quale le immagini delle categorie provenienti da AEM Assets non venivano esportate nel catalogo o restituite nelle risposte di GraphQL quando AEM Assets era il proprietario della visualizzazione. Per esportare l’immagine, riassegna la risorsa AEM alla categoria dopo aver applicato la correzione.

## v1.4.7

_18 settembre 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1317 --> che impediva il salvataggio della configurazione **[!UICONTROL AEM Assets Integration]**, incluso il caricamento `workspace.json`, con `Commerce Async Config Save` (introdotto in Adobe Commerce 2.4.7) abilitato, e la registrazione o l&#39;aggiornamento del tenant con ARES. La configurazione è stata salvata correttamente, ma i valori OAuth di App Builder sono rimasti invariati. Le credenziali caricate vengono ora elaborate correttamente dal consumatore asincrono.

>[!IMPORTANT]
>
>Se si utilizza una corrispondenza personalizzata con Salva configurazione asincrona abilitata, caricare nuovamente il file `workspace.json` dopo l&#39;aggiornamento. Per istruzioni, vedere [Salvataggio configurazione asincrona](synchronize/custom-match.md#async-config-save).

## v1.4.6

_8 settembre 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1272 --> I ruoli immagine AEM personalizzati vengono ora mantenuti durante la sincronizzazione. I valori personalizzati nel campo metadati di AEM `commerce:roles` vengono acquisiti e mappati ai dati della galleria di contenuti multimediali del prodotto Commerce, oltre ai quattro ruoli standard (`image`, `small_image`, `thumbnail` e `swatch_image`). Per ulteriori dettagli, vedere [Corrispondenza automatica personalizzata](synchronize/custom-match.md).

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerce ora può verificare la presenza di aggiornamenti asincroni dell&#39;estensione dell&#39;integrazione di AEM Assets e avvisare gli amministratori dell&#39;amministratore quando è disponibile una nuova versione. Gli amministratori possono inoltre eseguire un controllo manuale utilizzando `bin/magento aem:assets:check-update`. Per ulteriori dettagli, vedere [Verificare la disponibilità di aggiornamenti dell&#39;estensione](get-started/check-for-updates.md).

## v1.4.5

_3 agosto 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1321 --> di compatibilità con le versioni precedenti relativo alla visibilità delle risorse nella visualizzazione archivio. Le richieste di sincronizzazione risorse esistenti che non specificano le viste nascoste degli archivi continuano a funzionare senza modifiche.

## v1.4.4

_30 luglio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg) Ora i commercianti possono nascondere specifiche visualizzazioni dello store per una risorsa AEM. Quando AEM Assets contrassegna un’immagine come nascosta per una o più visualizzazioni del negozio, Commerce la esclude dalla vetrina. La galleria multimediale del prodotto Admin ora include un campo **[!UICONTROL Store View Visibility]** che mostra quali visualizzazioni dello store nascondono l&#39;immagine. <!-- Issue ACAP-1308 -->

![È stato risolto un problema](../assets/fix.svg) a causa del quale il pacchetto di integrazione di Page Builder richiedeva erroneamente il pacchetto `magento/module-page-builder`, impedendo l&#39;installazione indipendente del pacchetto.

## v1.4.2

_10 luglio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg) che causava l&#39;accumulo di valori vuoti per gli attributi del ruolo risorsa (immagine, immagine piccola, miniatura e immagine campione), causando la mancanza di immagini nelle visualizzazioni archivio non predefinite. Ora, questi attributi hanno ambito globale e le righe vuote esistenti della vista store vengono rimosse in modo che le immagini ereditino correttamente dalla vista store predefinita. <!-- Issue ACCS-1401 -->

## v1.4.1

_15 giugno 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg) a causa del quale l&#39;intestazione di sezione **[!UICONTROL OBSERVABILITY]** non era presente nel menu Admin **[!UICONTROL System]** quando l&#39;integrazione AEM Assets era abilitata, lasciando il collegamento **[!UICONTROL Subscription List]** senza intestazione. <!-- Issue ACAP-1302 -->

![È stato risolto il problema](../assets/fix.svg) che causava la visualizzazione di un avviso PHP non elaborato durante il salvataggio della configurazione dell&#39;integrazione di AEM Assets, invece che di un messaggio non crittografato nelle istanze in cui l&#39;API Dynamic Media Open non era abilitata. Viene visualizzato un messaggio di errore chiaro e generico. <!-- ACAP-1298 -->

## v1.4.0

_12 giugno 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1101 --> È stata migliorata la stabilità complessiva e le prestazioni di elaborazione degli eventi tramite chiamate di aggiornamento delle risorse in batch.

## v1.3.7

_2 giugno 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1246 --> L&#39;amministratore di Commerce include un elenco [!UICONTROL Sync Status] incentrato sulle risorse per eseguire ricerche, filtrare, ordinare e rivedere AEM Assets sincronizzato in base agli attributi delle risorse anziché alle associazioni di prodotti. Consulta [Visualizzare lo stato di sincronizzazione di AEM Assets](get-started/sync-status.md){target=_blank}.

## v1.3.6

_14 maggio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1268 --> Quando si importano immagini o risorse da AEM in una raccolta multimediale di prodotti Commerce, il testo alternativo viene ora trasferito come parte della sincronizzazione. Il testo alternativo può essere impostato per ogni visualizzazione store in AEM Assets. Vedi [Testo alternativo localizzato nei metadati di AEM Assets](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}.

## v1.3.5

_1 aprile 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1223 --> che causava la visualizzazione di set duplicati di ruoli immagine prodotto nell&#39;amministratore per i prodotti configurabili.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> in `UpdateAssetImageRolesDataPatch` che causava una violazione del vincolo di integrità durante gli aggiornamenti o le patch di dati.

## v1.3.4

_11 marzo 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue PAY-1041 --> Aggiunto supporto per Adobe Commerce 2.4.9-beta1 e PHP 8.5.

![Nuovo problema](../assets/new.svg)<!-- Issue ACCS-169 --> I campi **[!UICONTROL Program ID]**, **[!UICONTROL Environment ID]** e [**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} ora vengono compilati automaticamente come elenchi a discesa in base alla sessione IMS dell&#39;utente [&#128279;](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}.

## v1.2.14

_13 febbraio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACCS-171 --> di [corrispondenza personalizzata](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match) a causa del quale i dati dell&#39;area di lavoro non salvati venivano visualizzati nel menu a discesa delle azioni di runtime dopo il ricaricamento della pagina.

## v1.2.13

_10 febbraio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACCS-171 --> Aggiunto un campo **[!UICONTROL Adobe I/O Workspace Configuration]** che semplifica la configurazione di [corrispondenza personalizzata](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}. Gli esercenti ora possono caricare il file App Builder `workspace.json` per compilare automaticamente le credenziali OAuth e gli endpoint di azione di runtime.

## v1.2.12

_29 gennaio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1206 --> che impediva la rimozione di `no_selection` valori obsoleti negli attributi personalizzati per i ruoli delle risorse durante la sincronizzazione delle risorse e impediva la corretta visualizzazione di alcune immagini in Edge Delivery Services.

## v1.2.11

_15 gennaio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-1180 -->. La pagina di modifica del prodotto è stata migliorata nascondendo le dimensioni e le dimensioni dei file per le risorse AEM, in quanto sono ottimizzate dinamicamente da CDN. Ora, quando l’integrazione AEM Assets è abilitata, le pagine vengono eseguite correttamente.

## v1.2.10

_12 gennaio 2026_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1178 --> che impediva l&#39;aggiornamento degli attributi personalizzati del prodotto tramite API REST se il prodotto conteneva un&#39;immagine e l&#39;integrazione AEM Assets era abilitata. Ora gli attributi personalizzati del prodotto vengono aggiornati correttamente tramite API REST.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1172 --> a causa del quale le immagini nascoste dei prodotti non venivano visualizzate come nascoste nell&#39;interfaccia utente di amministrazione nella pagina di modifica del prodotto. Ora lo stato di visibilità delle immagini viene visualizzato correttamente.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1170 --> che impediva la sincronizzazione delle immagini di prodotto da AEM Assets con Adobe Commerce a causa di un errore di deserializzazione. Ora tutti gli attributi immagine (`image`, `small_image` e `swatch_image`) vengono sincronizzati correttamente.

## v1.2.7

_6 novembre 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1169 --> a causa del quale le immagini delle miniature dei prodotti venivano visualizzate in modo incoerente dopo l&#39;abilitazione dell&#39;integrazione di AEM Assets nelle pagine **Mini carrello**, **Carrello** e **Pagine estratte**. Adesso, le immagini del prodotto vengono riprodotte in modo coerente su tutte le pagine, anche dopo l’aggiornamento della pagina.

## v1.2.6

_24 ottobre 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1163 --> a causa del quale le richieste consecutive di aggiornamento in blocco dei prodotti potevano lasciare il flag di tracciamento dello stato bloccato, impedendo la corretta elaborazione degli aggiornamenti successivi. Ora lo stato viene reimpostato anche in caso di errore.

## v1.2.5

_22 ottobre 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1161 --> che causava un errore di tipo PHP durante l&#39;aggiornamento della posizione di una mappatura immagine esistente nell&#39;amministratore di Adobe Commerce.

## v1.2.4

_17 ottobre 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-1155 -->. È stata migliorata la stabilità complessiva degli attributi personalizzati. Gli attributi personalizzati ora vengono aggiornati correttamente quando si utilizzano API asincrone.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-1074 --> Ora, la [sincronizzazione prodotto-risorsa](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank} non ha esito negativo quando viene definito un URL di collegamento di base.

## v1.2.3

_2 ottobre 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto un problema](../assets/fix.svg)<!-- Issue ACAP-1135 --> che impediva l&#39;aggiornamento degli attributi del prodotto. Gli attributi del prodotto ora vengono aggiornati come previsto e viene restituito un errore appropriato invece di una risposta 200 quando gli aggiornamenti non riescono.

## v1.2.2

_18 settembre 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-1110 -->. È stata migliorata la stabilità generale dell&#39;immagine per il mini carrello, il carrello e le pagine di pagamento. Le immagini su queste pagine ora vengono caricate correttamente.

## v1.2.0

_7 agosto 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1018 --> Ora i commercianti possono scegliere l&#39;origine per le risorse immagine e multimediali selezionando un [Proprietario visualizzazione](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank} durante la configurazione dell&#39;integrazione Assets dall&#39;amministratore.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1078 --> Aggiornamento degli [endpoint di corrispondenza automatica personalizzati](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} con un nuovo attributo `asset_matches`. Questa modifica ti consente di implementare una tua logica di corrispondenza per restituire tutte le risorse associate a un `productSku` specifico.

## v1.1.2

_11 giugno 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-1041 --> Aggiunto supporto per Adobe Commerce 2.4.8 e PHP 8.4.

## v1.1.0

_23 aprile 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-955 --> Ora è possibile utilizzare un [URL di dominio personalizzato](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url) al posto dell&#39;URL di consegna di AEM. Se un commerciante imposta un **nome di dominio personalizzato** nel dashboard di AEM, è necessario aggiungere questo **URL di dominio personalizzato** in Commerce.

![È stato risolto il problema](../assets/fix.svg)<!-- Issue ACAP-987 -->. Sono stati migliorati i registri generali per i processi di sincronizzazione AEM Assets.

## v1.0.22

_12 marzo 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo problema](../assets/new.svg)<!-- Issue ACAP-xx --> Ora, il [ID client IMS del selettore Assets](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization) è richiesto dal selettore Assets per abilitare la mappatura delle immagini AEM Assets con le categorie di prodotto e il contenuto generato da Page Builder.

## v1.0.20

_11 febbraio 2025_

[!BADGE Supportato]{type=Informative tooltip="Supportato"} Adobe Commerce versione 2.4.5 e successive.

![Nuovo](../assets/new.svg)<!-- Issue ACAP-xx --> rilascio di disponibilità generale.
