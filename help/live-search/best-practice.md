---
title: Best practice per [!DNL Live Search]
description: Scopri le best practice per l'implementazione di [!DNL Live Search] nel tuo store.
role: Admin, Developer
exl-id: f7700339-fb13-42fe-a249-17cd4ba36e1b
TQID: https://experienceleague.adobe.com/X9zgHooEzDJe-zzmLLXHdVVVFUHVX4be47dOUaJyUXU
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 41eabd906260d2e48fd86f830ae6ca87c6359e22
workflow-type: tm+mt
source-wordcount: '3023'
ht-degree: 0%
---
# Best practice

Questo articolo aiuta i commercianti a migliorare la funzionalità di ricerca sul sito, garantendo un’esperienza di acquisto fluida ed efficiente che massimizza i tassi di conversione. Seguendo le strategie descritte, imparerai a implementare funzionalità di ricerca avanzate e a perfezionare continuamente lo strumento di ricerca per ottenere prestazioni ottimali con Adobe Commerce [!DNL Live Search].

Esistono diversi fattori chiave che determinano la rilevanza e l’efficacia dei risultati della ricerca:

- Dati di prodotto ben strutturati garantiscono che gli algoritmi di ricerca possano far corrispondere efficacemente i prodotti alle query. La bassa qualità dei dati sui prodotti porta a risultati di ricerca meno rilevanti. Per avere un impatto diretto sul successo della strategia di merchandising:
  - Imposta gli attributi corretti come ricercabili con il loro peso corrispondente.
  - Assicurati che i dati all’interno di tali attributi siano pertinenti.
- Un’esperienza di ricerca ben progettata crea fiducia nei clienti e infonde fiducia nella possibilità di trovare ciò di cui hanno bisogno.
- Le regole di ricerca sono fondamentali in quanto possono aumentare la visibilità di alcuni prodotti in base alla popolarità, ai nuovi arrivi, ai criteri promozionali o a qualsiasi altra strategia di merchandising per soddisfare le esigenze aziendali.
- La navigazione a facet consente ai clienti di perfezionare le ricerche e ottenere rapidamente risultati rilevanti.

Per capire in che modo [!DNL Live Search] assegna priorità a **corrispondenze esatte e vicine, corrispondenze dello stesso campo e tra campi diversi** e come questi fattori interagiscono con i pesi e le regole di ricerca, vedere [Corrispondenza e classificazione della ricerca](search-relevance-matching.md).

Per gestire [!DNL Live Search], vai a **Marketing** > *SEO &amp; Search* > **[!DNL Live Search]** nell&#39;amministratore Adobe [!DNL Commerce]. 

## Ottimizzazione della funzionalità di ricerca

In questa sezione imparerete a ottimizzare le funzionalità di ricerca utilizzando funzionalità quali il completamento automatico, i sinonimi e i facet.

### Completamento automatico

Il completamento automatico, noto anche come completamento automatico o suggerimento automatico, è una funzione di ricerca interattiva che visualizza dinamicamente i suggerimenti agli acquirenti man mano che immettono i termini di ricerca. In questo modo i clienti possono trovare i prodotti in modo rapido e semplice, offrendo suggerimenti in tempo reale in base alle loro esigenze.

Il widget [!DNL Live Search] [[!DNL popover]](storefront-popover.md) abilita le opzioni di ricerca di completamento automatico per suggerire i prodotti più comuni. Con ogni carattere digitato dal cliente, il popover si aggiorna con i prodotti suggeriti e le miniature dei risultati di ricerca principali.

[!DNL Live Search] inizia a restituire risultati quando l&#39;utente ha digitato due caratteri. Per una corrispondenza parziale, il numero massimo di caratteri per parola è 20. Il numero di caratteri in una query di ricerca durante la digitazione non è configurabile.

Ulteriori informazioni sul widget [popover](storefront-popover.md).

### Sinonimi e errori di ortografia

Per impostazione predefinita, Live Search gestisce gli errori di ortografia. Per includere le parole utilizzate dagli acquirenti che sono diverse dalle parole specificate nel catalogo, impostare i sinonimi. Non vuoi perdere una vendita perché qualcuno sta cercando un &quot;divano&quot;, mentre il tuo prodotto è elencato come un &quot;divano&quot;. È possibile acquisire un&#39;ampia gamma di termini di ricerca immettendo tutte le possibili parole utilizzate dai clienti per trovare i prodotti. Per migliorare i risultati, [imposta i sinonimi in uno o due modi](synonyms-add.md#step-2-define-the-synonym-by-type).

#### Suggerimenti per ottimizzare i sinonimi

- Mappa i nomi dei marchi e le abbreviazioni ai loro nomi completi, ad esempio &quot;HP&quot; in &quot;Hewlett-Packard&quot; e i soprannomi di prodotto comuni, ad esempio &quot;iPhone&quot; in &quot;Apple iPhone&quot;.
- Includi un gergo specifico per il settore e termini utilizzati dagli acquirenti in modo intercambiabile, ad esempio &quot;scarpe da ginnastica&quot; e &quot;scarpe da corsa&quot;.
- Aggiorna regolarmente l’elenco dei sinonimi in base alle nuove tendenze di ricerca, alle aggiunte di prodotti e al comportamento degli acquirenti.
- Verifica l’efficacia delle mappature dei sinonimi analizzando i risultati della ricerca e il feedback degli acquirenti. Per migliorare precisione e rilevanza, perfeziona le mappature.

Ulteriori informazioni sui sinonimi:

- [Tipi di sinonimi](synonyms-type.md)
- [Creare sinonimi](synonyms-add.md)
- [Gestire i sinonimi](synonyms-manage.md)
- [Supporto linguistico](settings.md#language)

### Facet

Le funzionalità di filtro e facet sono un componente fondamentale del sito [!DNL Commerce], progettato per migliorare l&#39;esperienza dell&#39;acquirente consentendo agli acquirenti di limitare i risultati di ricerca e trovare i prodotti in modo più efficiente. Questa funzionalità consente agli acquirenti di ordinare all’interno di vasti cataloghi di articoli applicando criteri specifici, rendendo il processo di acquisto più veloce, semplice e soddisfacente. Implementando filtri e facet efficaci e facet facet facet, puoi aiutare i clienti a trovare esattamente ciò di cui hanno bisogno in modo rapido ed efficiente, aumentando in ultima analisi i tassi di soddisfazione e di conversione.

Per impostare un attributo di prodotto come facet, è necessario che siano impostate le seguenti [proprietà](facets-add.md#step-1-add-a-facet):

- **[!UICONTROL Use in Search]** -  `Yes`
- **[!UICONTROL Use in Layered Navigation]** -  `Filterable (with results)`
- **[!UICONTROL Use in Search Results Layered Navigation]** -  `Yes`

#### Suggerimenti per ottimizzare i facet

- Determina gli attributi più rilevanti per i prodotti e impostali come [facet dinamici](facets-type.md). 
- Imposta e ordina gli attributi del prodotto che sono coerenti all’interno del catalogo e altamente rilevanti per i tuoi prodotti, in modo da migliorare la rilevanza e le funzionalità di filtro per gli acquirenti.
- Assicurati che le etichette dei facet siano facili da comprendere e denominate in modo coerente all’interno del sito. Ad esempio, utilizza &quot;Fascia di prezzo&quot; invece di &quot;Costo&quot;.
- Evita di sopraffare gli acquirenti limitando il numero di sfaccettature a quelle più importanti. Troppe opzioni possono causare affaticamento decisionale. Per impostazione predefinita, [!DNL Live Search] è limitato a un massimo di 100 attributi configurati come facet e 30 bucket restituiti all&#39;interno di ogni facet. I commercianti idonei possono richiedere un aumento fino a un massimo di 500 facet tramite [Supporto Adobe](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"}; l&#39;approvazione è soggetta a valutazione di idoneità e prestazioni. Ulteriori informazioni sulle [limitazioni del facet](boundaries-limits.md#facets).
- Consenti agli acquirenti di selezionare più criteri di filtro contemporaneamente per perfezionare i risultati. Ad esempio, consentendo agli acquirenti di selezionare sia il rosso che il blu.
- Visualizza il numero di prodotti disponibili accanto a ogni opzione di sfaccettatura per dare agli acquirenti un&#39;idea dei risultati di ricerca che possono aspettarsi.
- Per mantenere pulita e gestibile l’interfaccia, in particolare sui dispositivi mobili, implementa sezioni facet comprimibili.
- Consenti agli acquirenti di reimpostare facilmente singoli facet o tutti i filtri selezionati per avviare una nuova ricerca.

Ulteriori informazioni sui facet:

- [Tipi di facet](facets-type.md)
- [Aggiungi facet](facets-add.md)
- [Gestione facet](facets-manage.md) (modifica, fissaggio di un facet, eliminazione, pubblicazione)
- [Fatturazione del prezzo](settings.md#price-faceting)

## Migliorare la rilevanza dei risultati di ricerca

Questa sezione illustra come migliorare la rilevanza dei risultati di ricerca implementando regole di ricerca efficaci e utilizzando i metadati del prodotto per garantire che sia possibile eseguire ricerche in attributi precisi e dettagliati.

### Immagini

Assicurati che i prodotti secondari dei prodotti configurabili dispongano di immagini con i ruoli corretti. Se mancano prodotti principali o secondari, il risultato della ricerca non conterrà immagini.

>[!NOTE]
>
>Le immagini nei risultati della ricerca variano a seconda del termine di ricerca. Se il termine di ricerca determina che un prodotto secondario è più rilevante, le immagini del prodotto secondario sostituiscono quelle del prodotto principale.

### Cerca regole

Per ottimizzare il tasso di conversione e i ricavi, devi implementare regole di ricerca efficaci. Regola le classificazioni dei prodotti in base ai dati di vendita, ai livelli di magazzino e alle promozioni con [Ricerca merchandising](rules.md).

È fondamentale stabilire una regola di ricerca predefinita ben ponderata. La [regola predefinita](rules.md#default-rule) determina il modo in cui i risultati della ricerca vengono inizialmente ordinati e visualizzati agli acquirenti, migliorando la loro esperienza complessiva e aumentando la probabilità di acquisto. Il monitoraggio regolare e l&#39;adeguamento di questa regola garantiscono che continui a soddisfare le esigenze dei clienti e gli obiettivi aziendali in modo efficace.

#### Suggerimenti per ottimizzare le regole di ricerca

- Aggiungi o incrementa prodotti con elevati volumi di vendita o attività di vendita recenti.
- Dai priorità ai prodotti con valutazioni elevate e recensioni positive.
- Assicurati che gli articoli in magazzino abbiano una classificazione più alta.
- Dare leggermente priorità ai prodotti con margini di profitto più elevati senza compromettere la rilevanza.
- Evidenzia i prodotti in vendita o inclusi nelle promozioni speciali.
- Impostare automaticamente le regole di ricerca durante i periodi di promozione o di vendita utilizzando l&#39;intervallo di date durante il periodo di promozione.
- Utilizza sempre il pannello &quot;Test della regola&quot; per visualizzare in anteprima come la tua strategia di classificazione intelligente influisce sui risultati effettivi della ricerca per query diverse.
- Quando abiliti la classificazione intelligente, sintonizza **[Aumento classificazione intelligente](rules-add.md#intelligent-ranking-boost)** nell&#39;editor regole per bilanciare i segnali in stile popolarità con rilevanza testuale e verificare i risultati per le query di destinazione in **Verifica la regola**. L&#39;incremento di classificazione intelligente non è disponibile per la strategia **Nessuno**.
- Personalizza i risultati della ricerca in base al comportamento dei singoli acquirenti utilizzando [classificazione intelligente](rules-add.md#intelligent-ranking), ad esempio &quot;consigliato per te&quot;, &quot;più visualizzato&quot; e così via. Per personalizzare il comportamento dell’acquirente, devi assicurarti che l’evento sia implementato correttamente. Per i commercianti Luma, l’evento è disponibile per impostazione predefinita. Per le implementazioni headless o personalizzate, devi [implementare eventi](https://developer.adobe.com/commerce/services/shared-services/storefront-events/) in base alle tue esigenze specifiche.

Ulteriori informazioni sulle regole di ricerca:

- [Area di lavoro merchandising](rules-workspace.md#set-the-scope)
- [Requisiti](rules.md#requirements)
- [Regola di ricerca predefinita](rules.md#default-rule)
- Gestire le regole di ricerca
  - [Crea](rules-add.md)
  - [Modifica, visualizza, elimina](rules-manage.md)
- Raccolta dati
  - [[!DNL Live Search] eventi](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)
  - [Raccolta eventi di Adobe Commerce](https://developer.adobe.com/commerce/services/shared-services/storefront-events/reference/event-framework)
  - [Eventi Commerce GitHub](https://github.com/adobe/commerce-events/tree/main/examples) 

### Utilizzo dei metadati del prodotto

Assicurati che gli attributi di prodotto precisi e dettagliati siano [configurati come ricercabili](workspace.md#set-attributes-as-searchable). Tieni presente che gli attributi SKU, nome e categoria sono ricercabili per impostazione predefinita e non possono essere esclusi dalla ricerca. Per ottenere risultati ottimali, non utilizzare spazi negli SKU.

La scelta degli attributi da rendere ricercabili ha un grande impatto sulla qualità della ricerca. Rendere ricercabili troppi attributi può ridurre la rilevanza e causare corrispondenze impreviste, anche se aumenta il numero di risultati restituiti. Questa sezione spiega come selezionare gli attributi ricercabili deliberatamente per bilanciare copertura e rilevanza.

**Attributi ricercabili consigliati:**

- **Nome prodotto** - Intento elevato, descrive direttamente il prodotto.
- **Descrizione principale** - Dettagli concisi del prodotto che gli acquirenti si aspettano di trovare.
- **Marchio** - Gli acquirenti eseguono spesso ricerche per marchio.
- **Stile/numero modello** - Identificatori specifici con intento di cancellazione.
- **Funzioni chiave** - Importanti caratteristiche distintive (ad esempio, &quot;impermeabile&quot;, &quot;wireless&quot;).
- **Materiale/Tessuto** - Per le categorie di moda e mobili.

**Evita di rendere questi attributi ricercabili:**

- **Descrizioni o specifiche lunghe** - Troppo testo crea disturbi e corrispondenze impreviste.
- **Percorsi categoria** - Può causare risultati irrilevanti a causa di termini di tassonomia ampi.
- **Codici SKU interni con caratteri misti** - Crea falsi positivi per corrispondenze parziali.
- **Campi amministrativi** - Note interne o codici magazzino non rilevanti per gli acquirenti.
- **Contenuto HTML o tag di formattazione** - Il contenuto tecnico non migliora la rilevanza.

#### Problemi comuni causati da attributi ricercabili non corretti

Rendere ricercabili gli attributi errati può frustrare gli acquirenti e creare escalation di supporto.

| Esempio | Scenario | Consiglio |
|---------|----------|----------------|
| **Effetti collaterali di stemming e completamento automatico** | Un commerciante rende ricercabili lunghe descrizioni dei prodotti. Un acquirente cerca il &quot;barattolo&quot; (cercando i contenitori). A causa della corrispondenza parziale e di stemming, vengono visualizzati i prodotti con &quot;can&quot; come parte di parole più grandi nelle loro descrizioni, come &quot;American&quot;, &quot;canopy&quot; o &quot;canvas&quot;. Prodotti che non hanno nulla a che vedere con la superficie dell&#39;intento dell&#39;acquirente, e perdono fiducia nella ricerca. | Riduci i campi ricercabili ad attributi ad alto intento come il nome del prodotto e la descrizione principale. Convalida i termini di ricerca principali per identificare le corrispondenze problematiche. Utilizza le regole di merchandising di ricerca o i reindirizzamenti per gestire casi edge specifici noti. |
| **La classificazione per popolarità amplifica la corrispondenza rumorosa** | Un esercente imposta la classificazione su &quot;Più acquistati&quot; e include i percorsi delle categorie e le descrizioni lunghe come attributi ricercabili. Un acquirente cerca &quot;borsa per laptop&quot;. L&#39;ampia corrispondenza restituisce borse per notebook, accessori per notebook, borse per altri scopi e laptop stessi. Poiché i notebook vengono acquistati più frequentemente rispetto alle borse per notebook, sono in cima alla classifica. Il cliente percepisce la classificazione come errata, anche se il sistema funziona come configurato. | Rimuovi attributi rumorosi che possono essere cercati, come i percorsi delle categorie. Una volta che il set di corrispondenza è più preciso, applica strategie di classificazione basate sulla popolarità. Monitora le analisi di ricerca per identificare le query in cui si verifica questo modello. |
| **Il percorso della categoria crea falsi positivi** | Un commerciante rende ricercabile l’intero percorso di categoria (ad esempio, &quot;Home > Cucina > Accessori > Piccoli elettrodomestici&quot;). Un acquirente cerca &quot;ufficio domestico&quot;. I prodotti della categoria &quot;Home&quot; corrispondono anche se sono articoli da cucina, perché &quot;Home&quot; esiste nel loro percorso di categoria. Gli elettrodomestici da cucina, l&#39;arredamento della casa e altri prodotti non correlati appaiono nei risultati, diluendo la rilevanza. | Non rendere ricercabili i percorsi delle categorie; utilizza i facet per consentire agli acquirenti di filtrare per categoria. Se il filtro delle categorie è fondamentale per la strategia di ricerca, implementalo tramite regole di merchandising anziché tramite attributi ricercabili. |

#### Ponderare gli attributi ricercabili in modo appropriato

Per aumentare la rilevanza della ricerca, assegnare un peso a ogni attributo ricercabile. Gli attributi con un peso maggiore appaiono più elevati nei risultati di ricerca. L’ordinamento della pertinenza è influenzato da più criteri, ad esempio il peso della ricerca. Ciò significa che a volte gli attributi con un peso di ricerca inferiore possono comunque avere maggiore rilevanza degli attributi con un peso di ricerca maggiore. Altri criteri possono includere il numero di corrispondenze in un dato attributo, la posizione del termine di ricerca trovato e la struttura generale del testo prima e dopo un termine di ricerca.

**Priorità peso:**

- **Peso massimo (9-10):** Nome prodotto, marchio
- **Peso Medium (6-8):** Numero modello, descrizione primaria, caratteristiche chiave
- **Peso ridotto (3-5):** Descrizioni secondarie, materiali, specifiche

Assicurati che ogni prodotto abbia contenuti rilevanti all’interno di ogni attributo ricercabile. Si sconsiglia di impostare un attributo come ricercabile se contiene grandi quantità di contenuto, in quanto ciò può ridurre la rilevanza dei risultati di ricerca.

#### Risoluzione dei problemi

Se i risultati della ricerca risultano casuali o irrilevanti, utilizza questo elenco di controllo prima di inoltrarli come difetti del prodotto. Per scenari di classificazione specifici, ad esempio una classificazione di prodotto principale sotto i relativi accessori, consulta [Risoluzione dei problemi [!DNL Live Search]](playbook.md#relevance).

1. **Verifica la configurazione dell&#39;attributo ricercabile:**

   - Elenca tutti gli attributi attualmente impostati come ricercabili.
   - Identifica eventuali attributi ampi o rumorosi (descrizioni lunghe, percorsi di categoria, campi amministrativi).
   - Rimuovi lo stato ricercabile dagli attributi che non rappresentano l’intento dell’acquirente.

1. **Convalida corrispondenze query rispetto agli attributi di base:**

   - Verifica le query di ricerca più comuni.
   - Verifica che i risultati corrispondano principalmente al nome del prodotto e al marchio, anziché al testo tangenziale.
   - Verifica se i risultati imprevisti condividono solo corrispondenze deboli nel contenuto in formato lungo.

1. **Verifica con e senza campi rumorosi:**

   - Rimuove temporaneamente lo stato ricercabile dai campi Percorso categoria e Descrizione lunga.
   - Esegui nuovamente le query problematiche per verificare se la rilevanza migliora.
   - Se i risultati migliorano, regola definitivamente la configurazione.

1. **Usa regole merchandising per le eccezioni:**

   - Per specifiche query note che richiedono una gestione speciale, crea regole di ricerca mirate.
   - Non cercare di risolvere i casi limite rendendo più ricercabili gli attributi.
   - Utilizza i reindirizzamenti per ricerche di nomi di marchi o per errori ortografici comuni.

1. **Monitora e ripeti:**

   - Utilizza l&#39;[Area di lavoro prestazioni](performance.md) per tenere traccia della percentuale di risultati pari a zero e delle percentuali di click-through.
   - Rivedi le principali query di ricerca settimanalmente per identificare nuovi pattern.
   - Regola gli attributi e i pesi ricercabili in base ai dati, non alle ipotesi.

Ulteriori informazioni sugli attributi del prodotto per la ricerca:

- [Imposta attributi come ricercabili](workspace.md#set-attributes-as-searchable)
- [Assegna peso agli attributi](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search-results#weighted-search)

## Monitoraggio dei risultati di ricerca

Per ottimizzare i risultati della ricerca con [!DNL Live Search], monitorare i KPI per capire come gli acquirenti interagiscono con la funzionalità di ricerca. Questi dati ti aiutano ad aggiornare e perfezionare regolarmente le regole di ricerca.

È possibile monitorare questi KPI all&#39;interno dell&#39;[!DNL Live Search] [Area di lavoro prestazioni](performance.md) in cui sono disponibili le metriche seguenti: 

- **Ricerche univoche** - Numero di query di ricerca distinte eseguite sul sito [!DNL Commerce]. Il sistema conta ogni ricerca univoca una sola volta, anche se gli stessi acquirenti o acquirenti diversi la ripetono più volte. Questa metrica ti aiuta a comprendere la diversità dei termini di ricerca utilizzati dai clienti e fornisce informazioni approfondite sui prodotti o sulle informazioni che gli acquirenti stanno cercando. Il tracciamento delle ricerche univoche consente di:

  - Identifica le tendenze di ricerca più comuni e gli elementi cercati di frequente.
  - Rileva potenziali lacune nel catalogo dei prodotti o nel contenuto.
  - Ottimizza la funzionalità di ricerca aggiungendo [sinonimi](synonyms.md), creando o aggiornando le regole di ricerca.

- **Posizione media clic** - Indica la posizione media dei risultati della ricerca su cui gli acquirenti hanno fatto clic dopo aver eseguito una query di ricerca sul sito. Questa metrica fornisce informazioni sulla rilevanza e l’efficacia dei risultati della ricerca.

  Una posizione di clic media più bassa (più vicina a 1) suggerisce che gli acquirenti trovano rapidamente i risultati rilevanti, indicando che la tua strategia di ricerca è efficace. Ti aiuta a capire il comportamento degli acquirenti e fino a che punto sono disposti a scorrere per trovare il prodotto desiderato. Se la posizione di clic media è alta, potrebbe indicare che i risultati più rilevanti non vengono visualizzati nella parte superiore, il che richiede una revisione e un’ottimizzazione della strategia di ricerca.

- **Tasso di click-through (CTR)** - Misura la percentuale di acquirenti che fanno clic su un risultato di ricerca dopo aver eseguito una query di ricerca. Un CTR elevato indica che i risultati della ricerca sono pertinenti e attraenti per gli acquirenti, mentre stanno cliccando sui risultati che trovano. Il monitoraggio del CTR può aiutare a identificare le aree da migliorare. Un CTR basso suggerisce che i risultati della ricerca non corrispondono all&#39;intento dell&#39;acquirente, richiedendo la necessità di perfezionare le regole di ricerca, migliorare i dati dei prodotti o migliorare la presentazione dei risultati.

- **Tasso di conversione**: indica l&#39;efficacia della funzionalità di ricerca nel promuovere le vendite e raggiungere gli obiettivi aziendali. Riflette l&#39;efficacia complessiva della funzionalità di ricerca nel soddisfare le esigenze dei clienti e facilitare un&#39;esperienza di acquisto fluida. Un alto tasso di conversione indica che i risultati della ricerca sono altamente pertinenti e persuasivi, portando gli acquirenti a completare gli acquisti. Se il tasso di conversione è basso, suggerisce problemi relativi alla rilevanza della ricerca, alla disponibilità del prodotto o al percorso complessivo di acquirenti dalla ricerca all’acquisto.

- **Nessun risultato** - Misura la percentuale di query di ricerca sul sito [!DNL Commerce] che non restituiscono alcun risultato. Questa metrica è fondamentale per comprendere quanto spesso le ricerche degli acquirenti non hanno esito positivo e può fornire informazioni su potenziali lacune nel catalogo dei prodotti o nella configurazione della ricerca. Un elevato tasso di zero risultati può frustrare gli acquirenti, portando a una scarsa esperienza di acquisto e a una potenziale perdita di clienti. Può indicare prodotti o categorie mancanti nel catalogo che gli acquirenti stanno cercando, guidando le decisioni sull’inventario e sull’elenco dei prodotti.

  Per ridurre la percentuale di risultati pari a zero, puoi effettuare le seguenti operazioni:

  - Offri termini di ricerca alternativi o correlati, ad esempio [sinonimi](synonyms.md) quando non vengono trovate corrispondenze esatte.
  - Esamina regolarmente le query senza risultati per identificare i pattern e apportare le modifiche necessarie al catalogo dei prodotti e alle impostazioni di ricerca.

- **Risultati popolari** - Migliora i risultati della ricerca allineandoli alle preferenze e ai comportamenti degli acquirenti.

Puoi utilizzare questi dati di metrica per ottimizzare la funzionalità di ricerca nei seguenti modi:

- Per classificare i prodotti più popolari più in alto nei risultati di ricerca, implementa le regole. Ai prodotti su cui si fa clic frequentemente o acquistati può essere data priorità per essere visualizzati nella parte superiore. Cura manualmente gli elenchi dei prodotti più popolari per specifiche query di ricerca e assicurati che questi elementi siano visualizzati in modo evidente.
- Evidenzia i prodotti attualmente in tendenza o che hanno recentemente registrato un picco di popolarità. Questa strategia è efficace durante gli eventi stagionali, le vacanze o i periodi promozionali. A questo scopo, utilizza la classificazione intelligente che si adatta meglio al tuo caso d’uso e alle tue esigenze aziendali durante la configurazione di una regola di ricerca.
- Evidenzia i filtri o i facet più comuni; se gli acquirenti spesso filtrano in base a determinati marchi o gamme di prezzo, rendi tali opzioni più evidenti fissando i facet e ordinandoli di conseguenza.
- Quando una ricerca restituisce zero risultati, utilizza i dati dei risultati più comuni per suggerire prodotti alternativi o categorie correlate che hanno un elevato coinvolgimento degli acquirenti.
- Per identificare parole chiave importanti, analizza i termini di ricerca più comuni e i dati di prodotto. Per migliorare la pertinenza della ricerca, ottimizza gli attributi ricercabili del prodotto con queste parole chiave.
- Analizza regolarmente i dati dei risultati per comprendere le tendenze in evoluzione, le preferenze e i comportamenti degli acquirenti, identificare i termini di ricerca principali e rilevare eventuali problemi. Utilizza questo ciclo di feedback per perfezionare e migliorare continuamente le regole di ricerca e le offerte di prodotti.

Per ottenere i dati corretti all&#39;interno del report [!DNL Live Search], è necessario assicurarsi che l&#39;evento sia implementato correttamente. Per i commercianti Luma, l’evento è disponibile per impostazione predefinita. Per le implementazioni headless o personalizzate, devi [implementare eventi](https://developer.adobe.com/commerce/services/shared-services/storefront-events/) in base alle tue esigenze specifiche.
