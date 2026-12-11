---
title: Risoluzione dei problemi di [!DNL Live Search]
description: Risolvere i problemi comuni relativi a [!DNL Live Search], tra cui classificazione, risultati duplicati, codici di errore, facet e tempistica di sincronizzazione.
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# Risoluzione dei problemi di [!DNL Live Search]

In questo argomento vengono descritti i problemi che i commercianti incontrano più spesso con [!DNL Live Search], il motivo per cui si verificano e come risolverli. Utilizzalo con [Best practice](best-practice.md) per individuare un problema di rilevanza e con [Aggiungi regole](rules-add.md) per la configurazione merchandising.

Ogni problema segue lo stesso schema: il sintomo, la sua causa e come risolverlo.

## Pertinenza della ricerca e classificazione {#relevance}

Questi problemi si verificano quando la ricerca restituisce i prodotti giusti nell’ordine errato o restituisce prodotti scarsamente correlati.

### Un prodotto primario si posiziona al di sotto dei propri accessori {#primary-below-accessories}

**Sintomo:** un acquirente cerca un prodotto specifico, spesso in base allo SKU o al nome del modello, ma gli accessori correlati o le varianti di valore inferiore sono superiori.

**Esempio:** un commerciante vende una barra luminosa LED di punta sotto il numero di modello `LH2569`. La ricerca di `LH2569` restituisce un coperchio della barra luminosa, quindi un modello della barra luminosa diverso, prima di `LH2569`.

**Causa:** Per impostazione predefinita, [!DNL Live Search] è classificato in base alla rilevanza del testo basato su parole chiave, non in base all&#39;intento dell&#39;acquirente. Diversi fattori comunemente si combinano per causare questo:

- **Normalizzazione della lunghezza del campo:** nomi di prodotto più brevi, tipici degli accessori, possono ottenere un punteggio maggiore o uguale a nomi descrittivi più lunghi, anche quando il nome più lungo corrisponde meglio.
- **Frequenza parole chiave:** Se il termine di ricerca compare più spesso nei nomi e nelle descrizioni degli accessori rispetto al prodotto principale, il punteggio basato sulla frequenza favorisce l&#39;accessorio.
- **Dati comportamentali sottili:** Se i segnali di classificazione intelligenti, come *Più acquistati* e *Più visualizzati*, non si sono ancora accumulati per lo SKU principale, la rilevanza del testo non viene contrastata.
- **Nessun attributo che distingue i prodotti primari dagli accessori:** Senza un incremento, una regola o un attributo dedicato, [!DNL Live Search] non ha alcun segnale per preferire uno rispetto all&#39;altro.

La rilevanza del testo domina spesso la classificazione perché il suo punteggio è illimitato, mentre l’influenza comportamentale è limitata. Consulta [Aumento intelligente della classificazione](rules-add.md#intelligent-ranking-boost).

**Risoluzione:**

1. Eseguire la query nel riquadro **[!UICONTROL Test your rule]** per visualizzare la classificazione dei risultati principali. Vedi [Aggiungi regole](rules-add.md).

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. Ridurre la duplicazione delle parole chiave. Assicurati che i nomi e le descrizioni degli accessori non ripetano inutilmente il numero di modello del prodotto principale.
1. Crea una [regola di merchandising di ricerca](rules-add.md) con targeting per fissare o aumentare lo SKU primario per la propria query.
1. Verifica che la classificazione intelligente e l’evento siano configurati correttamente, in modo che i segnali comportamentali possano accumularsi. Vedi [Utilizzo dei metadati del prodotto](best-practice.md#leverage-product-metadata) e [[!DNL Live Search] eventi](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search).
1. Ripetere il test nel riquadro **[!UICONTROL Test your rule]** e monitorare **[!UICONTROL Avg. click position]** nell&#39;area di lavoro [Prestazioni](performance.md).

### Le corrispondenze a parole parziali e stemming restituiscono prodotti correlati {#partial-word-stemming}

**Sintomo:** Le ricerche restituiscono prodotti che corrispondono solo a una parte di una parola o a una forma diversa della parola.

**Esempi:**

- **Termini composti:** La ricerca di &quot;gelato&quot; restituisce prodotti che contengono solo &quot;ghiaccio&quot; o solo &quot;crema&quot;, anche se non sono prodotti gelati.
- **Stemming:** [!DNL Live Search] riduce le parole nella loro forma radice, in modo che &quot;camminare&quot; e &quot;camminare&quot; corrispondano entrambi a &quot;camminare&quot;. A volte una parola deriva da un frammento breve che corrisponde anche a un prodotto non correlato.

**Causa:** [!DNL Live Search] suddivide le parole composte in parti e inserisce le parole nella radice per supportare le corrispondenze parziali. Per alcuni termini, questo fa emergere prodotti non correlati.

**Risoluzione:**

1. Conferma il comportamento con l’esatto termine di ricerca e i prodotti interessati.
1. Se un termine specifico genera in modo errato, aggiungi un [sinonimo](synonyms-add.md) che mappa i moduli divisi e combinati, oppure regola una regola di ricerca, per ridurne l&#39;impatto.
1. Se il problema riguarda un termine di ricerca di valore elevato, apri un ticket di supporto con la query esatta e i risultati correnti e previsti. Il supporto può applicare un’eccezione di origine mirata per termini specifici.

### Le varianti di nome modello e numero restituiscono risultati imprevisti {#model-variations}

**Sintomo:** Le ricerche restituiscono risultati irrilevanti quando gli acquirenti immettono nomi o identificatori di modelli in un formato diverso dai dati del catalogo.

**Esempio:** un acquirente cerca `1855pro2`, ma il prodotto è archiviato come `18-55 Pro II`.

**Causa:** le differenze di spaziatura, punteggiatura e numeri romani possono impedire che la query corrisponda all&#39;identificatore come visualizzato nel catalogo. Di conseguenza, la ricerca può restituire prodotti non correlati o omettere il prodotto previsto.

**Risoluzione:**

- Aggiungi [sinonimi](synonyms-add.md) che mappano i formati, ad esempio `1855pro2` a `18-55 Pro II`.
- Quando molti prodotti richiedono varianti, crea un attributo di prodotto ricercabile contenente alias comuni, ad esempio `1855pro2`, `18-55 Pro II` e `18 55 Pro 2`:

  1. In **[!UICONTROL Storefront Properties]** per l&#39;attributo, impostare **[!UICONTROL Use in Search]** su **[!UICONTROL Yes]**.
  1. Nei prodotti pertinenti, aggiungi i termini di ricerca che desideri associare.
  1. Attendere il successivo ciclo di sincronizzazione e indicizzazione.

  Il prodotto viene ora visualizzato per i termini aggiuntivi.

## Precisione dei risultati di ricerca {#accuracy}

Questi problemi si verificano quando i risultati includono prodotti duplicati, prodotti esclusi o differiscono tra le superfici vetrina.

### Lo stesso prodotto viene visualizzato più volte {#duplicate-results}

**Sintomo:** lo stesso prodotto viene visualizzato più di una volta nei risultati.

**Causa:** In genere, lo SKU di un prodotto è stato modificato mentre il prodotto era abilitato.

**Risoluzione:**

1. Riportate lo SKU al valore originale.
1. Disattiva il prodotto e salvalo.
1. Attendi che il prodotto non venga più visualizzato nei risultati di ricerca.
1. Aggiorna lo SKU al nuovo valore.
1. Abilita nuovamente il prodotto e salvalo.

Per evitare questo problema, disattiva sempre un prodotto prima di modificarne lo SKU, attendi la sincronizzazione, quindi aggiornalo e attivalo.

### Prodotti mancanti nelle pagine di ricerca, categoria o elenco {#missing-products}

**Sintomo:** Il numero di prodotti visualizzati è inferiore al previsto. Ad esempio, con una dimensione di pagina pari a 12 vengono restituiti solo 11 prodotti.

**Cause e risoluzioni:**

- **Configurazione esaurita non corrispondente:** Se **[!UICONTROL Enable Product Listing Widgets]** è impostato su **[!UICONTROL No]** e **[!UICONTROL Display Out of Stock Products]** è impostato su **[!UICONTROL No]**, l&#39;API [!DNL Live Search] restituisce prodotti esauriti, ma la vetrina li rimuove quando esegue il rendering della pagina. Verifica che le modifiche dello stato delle scorte siano sincronizzate e svuota la cache della pagina di Commerce. I risultati vengono inoltre memorizzati nella cache per un massimo di 15 minuti. **[!UICONTROL Display Out of Stock Products]** non è disponibile nell&#39;amministratore [!DNL Adobe Commerce as a Cloud Service]. Consulta [Gestione prodotti esauriti](manage-out-of-stock-products.md).
- **Lo SKU è stato modificato senza prima disabilitare il prodotto:** Vedere [Lo stesso prodotto viene visualizzato più di una volta](#duplicate-results).

Per risolvere i problemi, esegui una query GraphQL direttamente sull’indice del catalogo e confronta i risultati con quelli visualizzati nella pagina della vetrina. Vedi [GraphQL](graphql.md).

### Il popover e la pagina dei risultati mostrano risultati diversi {#popover-mismatch}

**Sintomo:** Il popover e la pagina dei risultati della ricerca restituiscono risultati diversi per la stessa query.

**Causa:** il popover e la pagina dei risultati utilizzano configurazioni o cache diverse. Nelle implementazioni ibride o personalizzate, possono inoltre utilizzare diverse tecnologie di ricerca. Vedi [Widget vetrina](storefront-widgets.md).

**Risoluzione:** Verificare che entrambi chiamino [!DNL Live Search] nello stesso modo e che nessuna implementazione di ricerca legacy o di fallback sia ancora parzialmente attiva.

## Errori durante la query {#errors}

Questi errori vengono restituiti quando si esegue una query su [!DNL Live Search], dalla vetrina o direttamente tramite l&#39;API.

### Codice di errore 1001: indice non trovato {#error-1001}

**Causa:** l&#39;indice di prodotto per la query non è ancora stato creato oppure l&#39;adesione o la sincronizzazione non è stata completata.

**Risoluzione:**

1. Conferma che il tuo account sia attivo.
1. Conferma che i dati del catalogo e i metadati dell’attributo siano stati sincronizzati correttamente.
1. Se il problema persiste dopo il tempo di sincronizzazione previsto, contatta il supporto con l’ID ambiente e la query esatta. Per i tempi di sincronizzazione, vedere [Indicizzazione](indexing.md).

### Codice errore 1002: errore di esecuzione della ricerca {#error-1002}

**Causa:** i metadati dell&#39;attributo non corrispondono alla configurazione facet per l&#39;attributo. Ad esempio, il tipo di dati o di filtro è diverso.

**Risoluzione:**

1. In Amministrazione, vai a **[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**.
1. Confrontare la configurazione facet con i metadati degli attributi interessati.
1. Se rilevi una mancata corrispondenza, ad esempio un tipo di dati numerico, a selezione multipla, di input front-end o di dati, rimuovi l’attributo dai facet, aggiungilo nuovamente e pubblicalo.
1. Attendi almeno 15 minuti prima di eseguire di nuovo la query.
1. Se il problema riguarda viste store specifiche, ripeti questi passaggi per ciascuna vista store.

### &quot;ID client non valido&quot; o errori di chiave API {#api-key-errors}

**Causa:** La chiave API (`x-api-key`) non corrisponde all&#39;ambiente che si sta chiamando.

**Risoluzione:**

- Per l&#39;endpoint di produzione (`catalog-service.adobe.io/graphql`), utilizzare **[!UICONTROL Production Public Key]** da Commerce Services Connector.
- Per l&#39;endpoint sandbox (`catalog-service-sandbox.adobe.io/graphql`), utilizzare **[!UICONTROL Sandbox Public Key]**.

Verifica che la chiave corrisponda all’ambiente, quindi esegui di nuovo il test.

## Facet e filtro {#facets}

Questi problemi influiscono su quali facet vengono visualizzati e quante opzioni vengono restituite.

### Un attributo non viene visualizzato nell&#39;elenco dei facet {#attribute-missing-from-facets}

**Causa:** L&#39;attributo non è filtrabile o i relativi metadati non sono stati sincronizzati.

**Risoluzione:**

- Conferma che l’attributo abbia le seguenti proprietà della vetrina. Per istruzioni,
vedere [Aggiungere un facet](facets-add.md).
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- Verificare che i metadati dell&#39;attributo siano stati sincronizzati correttamente in [!DNL Catalog Service].

### Una query facet non restituisce facet {#no-facets}

**Causa:** facet non configurati per la visualizzazione archivio oppure i metadati degli attributi non sono stati sincronizzati.

**Risoluzione:**

- Verifica che i facet siano configurati per la visualizzazione archivio.
- Verificare che i metadati dell&#39;attributo siano sincronizzati con il servizio di indicizzazione.

### Le opzioni facet hanno un limite massimo di 100 {#facet-cap}

**Causa:** Per impostazione predefinita, un facet restituisce fino a 100 opzioni.

**Risoluzione:** Per aumentare il limite, apri un ticket di supporto che descriva le dimensioni del catalogo e il caso d&#39;uso. Adobe valuta l’impatto sulle prestazioni prima di aumentarlo per il tuo ambiente. Vedi [Limiti e limiti](boundaries-limits.md#facets).

## Tipi di prodotto {#product-types}

Alcuni tipi di prodotto richiedono una versione minima del modulo di esportazione dei dati.

### Il bundle e i prodotti raggruppati non vengono visualizzati correttamente {#bundle-grouped}

**Causa:** I prodotti raggruppati e il bundle sono supportati, ma richiedono la versione 101.3.1 o successiva di `commerce-data-export`.

**Risoluzione:** Conferma la versione del modulo e, se necessario, aggiornala prima di risolvere ulteriori problemi.

## Modifiche alla configurazione e tempi di sincronizzazione {#sync-timing}

Le modifiche nell’amministratore o nel catalogo richiedono tempo per raggiungere i risultati di ricerca. Utilizzare questa sezione quando una modifica non viene visualizzata come previsto.

### Una modifica non si riflette ancora nei risultati di ricerca {#change-not-reflected}

**Causa:**

- I risultati della ricerca vengono memorizzati nella cache per un massimo di 15 minuti.
- Le modifiche ai metadati degli attributi del prodotto, ad esempio le impostazioni ricercabili, ordinabili o filtrabili, e le modifiche ai sinonimi richiedono una reindicizzazione.

Per quanto tempo richiede ogni tipo di modifica, vedi [Indicizzazione](indexing.md).

**Risoluzione:** Per ignorare la cache durante il test, eseguire una delle operazioni seguenti:

- Nell&#39;amministratore [!DNL Live Search], utilizzare il riquadro **[!UICONTROL Test your rule]** quando si aggiunge una regola.
- Passa l&#39;intestazione HTTP `Magento-Is-Preview: true`.

## Limiti di merchandising e sinonimi {#limits}

[!DNL Live Search] limita il numero di regole, sinonimi e attributi che è possibile configurare.

### Hai raggiunto un limite di merchandising, sinonimo o attributo {#limit-reached}

**Causa:** [!DNL Live Search] applica limiti predefiniti per proteggere le prestazioni su larga scala, ad esempio 50 regole di merchandising per la ricerca e 200 sinonimi per visualizzazione archivio. Altri limiti si applicano agli eventi di classificazione manuali per regola, agli attributi ordinabili, filtrabili e ricercabili e ai valori facet.

**Risoluzione:** Se le dimensioni del catalogo o il caso d&#39;uso richiedono un limite più alto, apri un ticket di supporto che descriva il catalogo e la configurazione. Adobe valuta gli aumenti caso per caso. Vedi [Limiti e limiti](boundaries-limits.md).

## Domande frequenti {#faq}

+++Posso combinare una strategia di classificazione intelligente, come Più acquistati, con un’opzione di ordinamento manuale?

No. Le strategie di classificazione intelligenti non possono essere combinate con opzioni di ordinamento regolari.

+++

+++È possibile creare un ordinamento manuale per un attributo, ad esempio per visualizzare prima i marchi principali anziché in ordine alfabetico?

No. L&#39;ordinamento manuale per un attributo non è attualmente supportato.

+++

+++È possibile disabilitare [!DNL Live Search] nelle pagine delle categorie e utilizzarlo solo per la pagina di ricerca?

No. [!DNL Live Search] applica il merchandising delle categorie per impostazione predefinita ovunque sia abilitato. Vedi [merchandising categoria](category-merch.md).

+++

+++[!DNL Live Search] supporta l&#39;inventario multiorigine?

Sì. [!DNL Live Search] versione 4.0.0 o successiva supporta Inventory management (precedentemente noto come Multi-Source Inventory o MSI) quando `commerce-data-export` è versione 102.2.0 o successiva. Consulta le [note sulla versione](release-notes.md).

+++

+++Il widget PLP e il popover utilizzano la stessa origine dati?

No. Il popover utilizza direttamente il servizio di ricerca. Il widget PLP utilizza il servizio Catalog Storefront Service, che fornisce più dati, come i nomi delle categorie e le informazioni sulle varianti, al costo di una latenza leggermente superiore. Vedi [Widget vetrina](storefront-widgets.md).

+++

+++Quanto tempo ci vuole per definire una classificazione intelligente in base al nuovo comportamento degli acquirenti?

I segnali di classificazione intelligenti, come *Most Purchased* e *Most Viewed*, dipendono dall&#39;attività dell&#39;acquirente raccolta tramite evento ed elaborata più volte al giorno. Consenti diversi giorni o settimane di traffico rappresentativo prima di valutare l’impatto.

+++

## Ulteriore aiuto {#more-help}

Per ulteriori informazioni sulla risoluzione dei problemi, vedere i seguenti articoli della Knowledge Base:

- [Catalogo [!DNL Live Search] non sincronizzato](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [La classificazione del dashboard e dei risultati di ricerca [!DNL Live Search] non è corretta](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search] facet non sono ordinati alfabeticamente](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

Se hai bisogno di ulteriore assistenza, contatta il [Supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
