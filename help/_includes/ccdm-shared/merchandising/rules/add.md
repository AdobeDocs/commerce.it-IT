---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '5284'
ht-degree: 0%
---
La creazione di una regola richiede la selezione della vista catalogo in cui si applica la regola, la configurazione della descrizione e del tipo della regola (ricerca, eliminazione della ricerca, ricerca predefinita, categoria o categoria predefinita), la definizione delle condizioni e della classificazione, se applicabile, la verifica dei risultati se è disponibile un’anteprima e la pubblicazione della regola. Le regole di soppressione della ricerca non mostrano un’anteprima.

## Creare una regola {#create-a-rule}

1. Dal menu, vai a _Merchandising_ > **Regole di merchandising**.
1. (Facoltativo) Select la vista a catalogo in cui si applica la regola utilizzando il menu a discesa **Vista a catalogo**.
La regola creata ha l&#39;ambito della vista selezionata (o di tutte le viste catalogo se è selezionato **Tutte le viste**). Per informazioni sul funzionamento dell&#39;ambito della visualizzazione catalogo, vedere [Visualizzazione catalogo Select](workspace.md#select-catalog-view).

1. Fare clic su **[!UICONTROL Create rule]** per avviare l&#39;editor di regole.

   ![Crea regola](/help/assets/ccdm-shared/rules/create-rule.png){zoomable="yes"}

### Tipi di regole

Ogni tipo di regola dispone di un’icona di informazioni nell’editor con una breve spiegazione. Utilizza il tipo che corrisponde alla posizione in cui gli acquirenti vedono la logica di merchandising:

| Tipo di regola | Finalità |
| --- | --- |
| **Regola di ricerca predefinita** | Classificazione e merchandising predefiniti per la ricerca quando non si applica alcuna regola di ricerca più specifica. Puoi creare una sola regola di questo tipo, non può contenere condizioni. |
| **Regola di categoria predefinita** | Applica la classificazione e il merchandising predefiniti a tutte le categorie senza una regola di categoria specifica. È possibile definire una singola regola di categoria predefinita. Non è richiesto alcun selettore di categoria o alcuna condizione di query di ricerca. |
| **Regola categoria** | Applica il merchandising e la classificazione alle categorie selezionate, controllando l’ordine dei prodotti nelle pagine delle categorie. Ha la precedenza sulla regola di categoria predefinita senza combinare le due regole. |
| **Regola di ricerca** | Applica il merchandising e la classificazione quando gli acquirenti eseguono una ricerca che corrisponde alle condizioni di query della regola. |
| **Regola di eliminazione ricerca** | Impedisce che le query di ricerca corrispondenti restituiscano prodotti, pertanto la vetrina visualizza una pagina dei risultati di ricerca con zero prodotti. La visibilità del prodotto non viene influenzata dalla navigazione tra categorie, dalle pagine di merchandising, dai consigli e dagli URL diretti dei prodotti. |

Nella sezione **Genera la regola**, puoi definire il nome della regola, la pianificazione, il tipo di regola ed eventuali condizioni e classificazioni applicabili. Le regole di soppressione della ricerca bloccano le query corrispondenti invece di classificare i prodotti.

1. Nel campo **[!UICONTROL Name]** immettere un nome per la regola. Tutti i nomi delle regole devono essere univoci.
1. Nel campo **[!UICONTROL Description]** immettere una descrizione per la regola.
1. Nel campo **[!UICONTROL Date range]** specificare la data o l&#39;intervallo di date in cui si desidera attivare la regola.
1. Nella sezione **[!UICONTROL Rule type & conditions]** selezionare il [tipo di regola](#rule-types) che si desidera utilizzare.

>[!BEGINTABS]

>[!TAB Regola di ricerca]

Una regola di ricerca applica la logica di merchandising e classificazione quando gli acquirenti eseguono una ricerca che corrisponde alle condizioni definite.

Le condizioni sono i requisiti per attivare un evento. Una regola può avere fino a dieci condizioni e 25 eventi. Una regola predefinita non può avere condizioni.

![Condizione regola Select](/help/assets/ccdm-shared/rules/rule-set-condition.png){zoomable="yes"}

**Condizione singola**

1. In *Genera la regola*, seleziona la **Condizione** da soddisfare e segui le istruzioni per completare l&#39;istruzione.

   - Query di ricerca contiene: immettere la stringa di testo che deve essere contenuta nella query dell&#39;acquirente. L&#39;impostazione Corrispondenza determina il grado di corrispondenza tra la query dell&#39;acquirente e il catalogo. Opzioni:<br /> Qualsiasi - Qualsiasi parte del testo della query dell&#39;acquirente può corrispondere alla condizione.<br />Tutto - Tutte le query dell&#39;acquirente devono corrispondere alla condizione.
   - Query di ricerca: immettere una stringa di testo che corrisponda esattamente alla query dell&#39;acquirente. Ad esempio: &quot;pantaloni da yoga&quot;. Le regole con `Search query is` e la corrispondenza `All` possono avere una sola condizione.
   - La query di ricerca inizia con - Immettere un carattere o una stringa di testo che deve trovarsi all&#39;inizio della query dell&#39;acquirente.
   - Query di ricerca termina con - Immettere un carattere o una stringa di testo che deve trovarsi alla fine della query dell&#39;acquirente.

   Nel riquadro *Verifica regola* vengono visualizzati immediatamente i risultati, numerati per priorità. Puoi utilizzare il cursore *Risultati per riga* in alto a destra per modificare il numero di prodotti in ogni riga.

1. Per verificare altre query, modifica il testo della query nella casella di ricerca *Verifica la regola* e premi **Invio**.
Inizialmente, il riquadro dei test esegue il rendering della query dalla casella di ricerca Condizioni. Tuttavia, ora sta eseguendo il rendering della query dalla casella di query del test. Nel riquadro dei test viene eseguita una sola query alla volta.
1. Se il risultato ti piace, aggiorna il testo nella casella di ricerca *Condizioni*. Quindi, fai clic in un punto qualsiasi della pagina per aggiornare i risultati nel riquadro del test.
1. Facoltativamente, impostare [Classificazione intelligente](#intelligent-ranking), [Classificazione manuale](#manual-ranking) o [Classificazione attributi](#attribute-ranking) come descritto nelle sezioni seguenti. Gli stessi controlli si applicano alle pagine delle categorie, con le eventuali differenze indicate.

**Più condizioni**

1. Per creare una regola con più condizioni, fare clic su **Aggiungi condizione**.
Una regola può avere fino a dieci condizioni. L&#39;operatore logico che unisce due condizioni si basa sull&#39;impostazione *Match* corrente. Per impostazione predefinita, *Match* è `All` e l&#39;operatore logico è `AND`.

1. Select la seconda condizione e immetti il testo della query richiesto.

1. Per modificare la logica della regola, modifica l&#39;impostazione **Corrispondenza** per determinare la corrispondenza tra i criteri di ricerca dell&#39;acquirente e la condizione della query. Imposta **Corrispondenza** su uno dei seguenti elementi:

   - Qualsiasi - (impostazione predefinita) Tutti gli operatori logici nella regola sono impostati su `OR` e i risultati vengono visualizzati nel riquadro dei test.
   - Tutti: tutti gli operatori logici nella regola sono impostati su `AND` e i risultati vengono visualizzati nel riquadro dei test.

   Il valore *Match* determina l&#39;operatore logico utilizzato per unire più condizioni. La modifica dell&#39;impostazione *Match* comporta la modifica di tutti gli operatori logici nella regola. Impossibile combinare `AND` e `OR` nella stessa regola.

   In questo esempio, invece di cercare &quot;pantaloni yoga&quot;, ci sono due query separate che cercano &quot;yoga&quot; o &quot;pantaloni&quot;. Questa regola è meno specifica e viene attivata più frequentemente nella vetrina rispetto all&#39;altra regola.

1. Per aggiungere un&#39;altra condizione, fare clic su **Aggiungi condizione** e ripetere il processo.
1. Facoltativamente, impostare [Classificazione intelligente](#intelligent-ranking), [Classificazione manuale](#manual-ranking) o [Classificazione attributi](#attribute-ranking) come descritto nelle sezioni seguenti. Gli stessi controlli si applicano alle pagine delle categorie, con le eventuali differenze indicate.

>[!TAB Regola di eliminazione ricerca]

Una regola di soppressione della ricerca blocca i risultati per le query che soddisfano le relative condizioni. Non richiede azioni di classificazione a livello di prodotto. Le query corrispondenti non restituiscono prodotti e la vetrina visualizza una pagina con risultati di ricerca senza prodotti.

>[!NOTE]
>
>Non viene visualizzata un’anteprima per le regole di soppressione della ricerca. Rivedi le condizioni della query prima di pubblicare, quindi verifica le ricerche corrispondenti e non corrispondenti nella vetrina dopo che la regola diventa attiva.

1. In **[!UICONTROL Rule type & conditions]**, selezionare **Regola di eliminazione ricerca**.
1. Select una condizione di query e immetti il testo da trovare:

   | Condizione | Quando la query è bloccata | Esempio |
   | --- | --- | --- |
   | **La query è** | L&#39;intera query corrisponde al testo specificato. | `restricted item` blocca la query esatta. |
   | **La query contiene** | La query include il testo specificato. | `restricted brand` blocca `buy restricted brand shoes`. |
   | **La query inizia con** | La query inizia con il testo specificato. | `restricted brand` blocca `restricted brand accessories`. |
   | **La query termina con** | La query termina con il testo specificato. | `restricted item` blocca `discount restricted item`. |

1. Completa i [passaggi di pianificazione e pubblicazione](#schedule-publish-search-suppression).

Per informazioni sull&#39;ambito e sulle interazioni con altre regole, vedere [Regole di soppressione della ricerca](https://experienceleague.adobe.com/it/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules).

>[!TAB Regola categoria]

Le regole di categoria controllano il modo in cui i prodotti vengono ordinati nelle **pagine di categoria**. Combina **regole di categoria** con **classificazione intelligente** e **azioni manuali** per curare l&#39;individuazione, eseguire promozioni e allineare le pagine di categorie alla tua strategia.

**Categorie di Select**

In **Categorie** selezionare una o più categorie per la regola. Le categorie selezionate vengono visualizzate sotto il controllo per consentirti di confermare l’ambito. Le categorie di Select possono essere suddivise in uno dei modi seguenti:

- **Sfogliare la struttura delle categorie**. Per caricare le categorie figlio immediate, espandere una categoria. Per passare a un livello più profondo, espandi la categoria figlio. L&#39;albero carica un livello alla volta.
- **Cerca per nome categoria** - Immettere un nome categoria nel campo **Cerca e seleziona categorie**. I risultati della ricerca includono nomi di categorie corrispondenti provenienti da tutto il catalogo, incluse categorie al di fuori del ramo attualmente espanso. La ricerca non corrisponde al testo del percorso della categoria.

Se più categorie hanno nomi simili, utilizzare il percorso della categoria visualizzato con ogni risultato (ad esempio, `brakes/aurora`) per selezionare la categoria corretta.

>[!NOTE]
>
>L’espansione di una categoria carica solo le categorie figlie per la navigazione. Non seleziona la categoria né applica la regola alle sue sottocategorie. Select una categoria da aggiungere alla regola. Per applicare la regola alle sottocategorie di una categoria, utilizzare **Applica alle sottocategorie** dal menu Azioni della categoria, come descritto di seguito.

>[!TIP]
>
>Se una categoria figlio non è visibile, espandere la categoria padre per caricare il livello successivo. Se conosci il nome della categoria, utilizza il campo di ricerca invece di navigare nella struttura. Questo comportamento è utile per i cataloghi di grandi dimensioni, in quanto i livelli di categoria vengono caricati su richiesta.

1. Dall’elenco delle categorie selezionate, fai clic sui tre punti accanto a una categoria e seleziona per:

   - **Elimina** - Rimuove la categoria dalla regola.
   - **Applica a sottocategorie** - Applica la regola alle sottocategorie per le quali non è già stata definita una regola di merchandising attiva.
   - **Anteprima** - Visualizza la modalità di visualizzazione della pagina delle categorie nella vetrina.

1. Facoltativamente, impostare [Classificazione intelligente](#intelligent-ranking), [Classificazione manuale](#manual-ranking) o [Classificazione attributi](#attribute-ranking) come descritto nelle sezioni seguenti. Gli stessi controlli si applicano alle regole di ricerca, con eventuali differenze richiamate.

   ![Menu Azioni Categoria](/help/assets/ccdm-shared/rules/category-action-menu.png){zoomable="yes"}

>[!TAB Regola di categoria predefinita]

Una regola di categoria predefinita fornisce logica di classificazione e merchandising per tutte le categorie senza una regola di categoria specifica. A differenza di una regola specifica della categoria, non visualizza un selettore di categoria. Non è necessario selezionare una categoria principale o applicare la regola alle sottocategorie.

In **[!UICONTROL Rule type & conditions]**, seleziona **Regola di categoria predefinita**, quindi configura la logica di classificazione e merchandising. Segui [Crea e gestisci una regola di categoria predefinita](#default-category-rule) per pubblicare e verificare la regola.

Viene applicata una sola regola per categoria. Una regola di categoria esplicita sostituisce la regola di categoria predefinita per quella categoria; le sue azioni non si sovrappongono a quelle della regola predefinita.

>[!ENDTABS]

### Creare e gestire una regola di categoria predefinita {#default-category-rule}

Utilizza una singola **regola di categoria predefinita** per stabilire una strategia di merchandising condivisa senza mantenere una regola per ogni categoria. La descrizione comando delle informazioni del tipo di regola recita: &quot;Applica una logica di classificazione e merchandising predefinita globale a tutte le categorie quando non viene trovata alcuna corrispondenza con una regola di categoria più specifica&quot;.

1. Apri **Merchandising** > **Regole di merchandising**.
1. Select **Tutte le visualizzazioni** o la **Visualizzazione catalogo** specifica in cui deve essere applicata la regola.
1. Fare clic su **[!UICONTROL Create rule]**.
1. Immetti un **Nome** univoco e una **Descrizione** che identifica la regola come predefinita della categoria.
1. In **[!UICONTROL Rule type & conditions]**, selezionare **Regola di categoria predefinita**.

   Non viene visualizzato alcun selettore di categoria. La regola copre automaticamente le categorie senza una regola di categoria specifica; non è richiesta la selezione o l’esportazione della categoria principale.

1. Configura la logica di classificazione e merchandising, ad esempio una strategia di [classificazione intelligente](#intelligent-ranking) o [classificazione manuale](#manual-ranking) azioni per incrementare i prodotti tra le categorie.
1. Imposta l&#39;**intervallo di date**, controlla la configurazione e fai clic su **Salva e pubblica**.
1. Quando la regola diventa attiva, verifica una categoria senza una regola esplicita e una categoria con la propria regola nella vetrina. Il primo utilizza la regola di categoria predefinita, mentre il secondo utilizza solo la regola specifica per la categoria. Attendi fino a 15 minuti per l’aggiornamento dei risultati memorizzati nella cache.

Ad esempio, utilizza la regola di categoria predefinita per classificare i prodotti in base a **Più visualizzati**, mentre una categoria stagionale utilizza la propria regola per promuovere i prodotti della campagna. La categoria stagionale non riceve anche le azioni di classificazione o merchandising della regola predefinita.

Per aggiornare la regola di categoria predefinita, individuarla nell&#39;area di lavoro e selezionare **Altro** (...) > **Modifica**. Modifica la classificazione, le azioni di merchandising o i dettagli, quindi fai clic su **Salva e pubblica**. Modificate il valore di default esistente anziché crearne un altro. Le regole esistenti specifiche per categoria e il loro comportamento non subiscono modifiche.

### Creare e gestire regole di soppressione della ricerca {#search-suppression-rules}

Utilizza questo flusso di lavoro per bloccare i termini di ricerca senza modificare la visibilità del prodotto in altre aree della vetrina.

1. Apri **Merchandising** > **Regole di merchandising**.
1. Select **Tutte le visualizzazioni** o la **Visualizzazione catalogo** specifica in cui è richiesta la restrizione.
1. Fare clic su **[!UICONTROL Create rule]**.
1. Immetti un **Nome** univoco e una **Descrizione** che spieghi la restrizione.
1. In **[!UICONTROL Rule type & conditions]**, selezionare **Regola di eliminazione ricerca**.
1. Configura **La query è**, **La query contiene**, **La query inizia con** o **La query termina con**, come descritto nella scheda **Regola di soppressione della ricerca** precedente.
1. Completa i [passaggi di pianificazione e pubblicazione](#schedule-publish-search-suppression).

#### Pianificare e pubblicare una regola di soppressione della ricerca {#schedule-publish-search-suppression}

1. In **[!UICONTROL Date range]**, impostare la data di inizio e, se necessario, la data di fine per la restrizione. Utilizza una data di inizio futura per pianificare la regola.
1. Esamina le condizioni della query.
1. Fai clic su **Salva e pubblica**.
1. Trovare la regola nell&#39;area di lavoro *Regole di merchandising* e confermarne lo stato e le date. Una regola pianificata diventa effettiva durante il relativo intervallo di date configurato quando è abilitata.
1. Dopo che la regola diventa attiva, verifica che una ricerca corrispondente nella vetrina visualizzi una pagina con risultati di ricerca senza prodotti. L’aggiornamento dei risultati delle query memorizzate nella cache può richiedere fino a 15 minuti.

#### Modificare una regola di soppressione della ricerca

1. Nell&#39;area di lavoro *Regole di merchandising*, individua la regola e apri **Altro** (...) > **Modifica**.
1. Se necessario, aggiorna le condizioni della query, il nome, la descrizione o l’intervallo di date.
1. Esamina le condizioni di query aggiornate.
1. Fai clic su **Salva e pubblica** per pubblicare le modifiche.
1. Quando la regola aggiornata diventa attiva, verifica le ricerche corrispondenti e non corrispondenti nella vetrina. L’aggiornamento dei risultati delle query memorizzate nella cache può richiedere fino a 15 minuti.

Non è possibile modificare l’ambito di visualizzazione del catalogo dopo la creazione. Per applicare la restrizione a un altro ambito, creare una regola in tale vista catalogo.

#### Attivare o disattivare una regola di soppressione della ricerca

1. Nell&#39;area di lavoro *Regole di merchandising*, individua la regola e apri **Altro** (...) menu.
1. Select **Disabilita regola** per interrompere l&#39;applicazione della restrizione di ricerca oppure **Abilita regola** per applicarla in base alle date configurate.
1. Conferma lo stato della regola nell’area di lavoro.

La disattivazione di una regola ne mantiene la configurazione. Per modificarne le condizioni o la pianificazione, modifica e pubblica la regola. Per informazioni dettagliate, consulta [Regole di merchandising Workspace](https://experienceleague.adobe.com/it/docs/commerce/optimizer/merchandising/rules/workspace).

### Classificazione intelligente {#intelligent-ranking}

Classificazione intelligente ordina i prodotti utilizzando **segnali comportamentali** e, se applicabile, IA. Si applica a **regole di ricerca**, **regole di ricerca predefinite**, **regole di categoria** e **regola di categoria predefinita** (pagine di categoria). Per gli acquirenti **ricerche**, la classificazione pesa anche **rilevanza testuale** per la query; **le pagine di categoria** non utilizzano il testo della query allo stesso modo, l&#39;editor si concentra sulle strategie comportamentali.

I proprietari dei negozi possono impostare strategie come le seguenti. Le etichette esatte e le finestre temporali corrispondono all’editor di regole e differiscono leggermente per tipo di regola.

![Classificazioni intelligenti](/help/assets/ccdm-shared/rules/rule-intelligent-ranking.png){zoomable="yes"}

- **Più acquistati** / **Più acquistati**—Classifica per frequenza di acquisto per SKU in una finestra recente (ad esempio, i 7 giorni precedenti per i contesti di ricerca).
- **Più aggiunti al carrello**—Classifica per attività totale del componente aggiuntivo al carrello in una finestra recente (ad esempio, i 7 giorni precedenti per i contesti di ricerca).
- **Più visualizzati** - Classifica per visualizzazioni per SKU in una finestra recente (ad esempio, i 7 giorni precedenti per i contesti di ricerca).
- **Consigliato per te** - Utilizza il segnale `viewed-viewed`: gli acquirenti che hanno visualizzato questo SKU hanno visualizzato anche altri SKU; supporta l&#39;ordinamento personalizzato nelle pagine delle categorie, se disponibile.
- **Di tendenza** - Evidenzia la popolarità recente (per la ricerca, le visualizzazioni di pagina nelle ultime 72 ore per gli eventi in background e 24 ore per gli eventi in primo piano).
- **Nessuno** - Per le ricerche e le inserzioni predefinite, i prodotti sono ordinati per **Rilevanza**. Per **regole categoria**, utilizza l&#39;ordine di merchandising predefinito per la categoria quando non scegli un&#39;altra strategia intelligente.

Select la strategia per la regola. Nel riquadro **[!UICONTROL Test your rule]** sono visualizzati i risultati previsti per le regole orientate alla ricerca; **regole di categoria** utilizzano l&#39;anteprima delle categorie.

#### Segnali comportamentali per prodotti e varianti configurabili {#behavioral-signals-variants}

La classificazione intelligente raccoglie segnali comportamentali rispetto al prodotto specifico con cui un acquirente interagisce. Per un prodotto configurabile, ciò significa che i segnali vengono registrati a livello di **variante** (prodotto semplice), non rispetto all&#39;elemento padre configurabile.

Quando si classifica un prodotto configurabile, la classificazione intelligente aggrega i segnali comportamentali raccolti da tutte le sue varianti e li aggrega fino al padre configurabile. Un punteggio di classificazione di un prodotto configurabile riflette i segnali combinati di ogni variante.

Questa aggregazione si verifica nell’ambito della categoria visualizzata. Una variante fornisce i propri segnali comportamentali solo al punteggio di classificazione dell&#39;elemento padre configurabile per le categorie a cui è assegnata quella **variante**. Se manca una variante da una categoria, i segnali non vengono conteggiati per la classificazione del padre in quella categoria, anche quando il padre configurabile stesso è assegnato lì.

**Best practice:** rivedi le assegnazioni delle categorie per tutte le varianti di prodotto. Conferma che ogni variante venga assegnata a ogni categoria in cui influenza la classificazione.

**Esempio:**

Un merchandiser organizza un catalogo in sottocategorie specifiche per le dimensioni, ad esempio **200g** e **500g**. Un prodotto configurabile ha due varianti, una per ogni dimensione. Se solo la variante 200g viene assegnata alla categoria 200g, gli acquisti e le visualizzazioni della variante 500g non contribuiscono al punteggio di classificazione del prodotto configurabile in quella pagina. Questo comportamento è vero anche se la variante 500g vende bene altrove. Il prodotto configurabile può quindi essere classificato inferiore al previsto, o incoerente con le prestazioni di vendita effettive, nella pagina categoria 200g. L’assegnazione di entrambe le varianti alle rispettive categorie risolve la mancata corrispondenza.

#### Miglioramento intelligente della classificazione {#intelligent-ranking-boost}

Per **Consigliato per te**, **Più visualizzato**, **Più acquistato**, **Più aggiunto al carrello** e **Di tendenza**, l&#39;editor mostra **[!UICONTROL Intelligent Ranking Boost]** (il fattore di incremento). Non viene utilizzato quando si seleziona **Nessuno**.

Usare questo controllo per bilanciare l&#39;influenza dei **segnali comportamentali** sull&#39;ordinamento rispetto alla **rilevanza testuale** nella ricerca e rispetto ad altri segnali di classificazione nelle **pagine categoria** e nelle **inserzioni predefinite**. L&#39;incremento è disponibile per **regole di ricerca**, **regola Tutti i prodotti** e **regole di categoria**; ogni regola memorizza il proprio valore.

| Comportamento | Dettaglio |
| --- | --- |
| Predefinito | `50`. |
| Intervallo | Da `1` (minore influenza sul comportamento) a `1000` (maggiore influenza). |
| Ambito | Si applica solo alle query o alle inserzioni a cui la regola è destinata. Altre regole mantengono i propri valori di incremento. |
| Anteprima | L’anteprima della regola utilizza lo stesso incremento dei risultati live per quella regola. |
| Indicizzazione | Applicato al **momento della query**. Non è necessaria la risincronizzazione del catalogo o la reindicizzazione completa solo perché è stata modificata questa impostazione. |

**Quando aumentare o diminuire l&#39;incremento**

- **Aumenta** l&#39;incremento quando strategie come **Most viewed** (Più visualizzati) dovrebbero presentare SKU con un coinvolgimento maggiore per query ambigue o ampie, senza dover premere manualmente ogni slot.
- **Diminuisci** l&#39;incremento quando vuoi che la qualità della corrispondenza testuale guidi l&#39;elenco in modo più rigoroso e i dati comportamentali per spostare l&#39;ordine solo leggermente.

**Quando utilizzare la classificazione manuale**

Utilizza **pin**, **boost** o **bury** per posizionare i prodotti in posizioni esatte o garantire la visibilità indipendentemente dai segnali a livello di catalogo. **[!UICONTROL Intelligent Ranking Boost]** ottimizza un peso comportamentale **globale** per tale regola, ma non sostituisce il controllo a livello di SKU.

>[!NOTE]
>
> Un **[!UICONTROL Intelligent Ranking Boost]** elevato può superare un **incremento manuale** sullo stesso prodotto. Se una SKU potenziata è inferiore a quanto previsto nell&#39;anteprima della regola o nella vetrina, abbassare **[!UICONTROL Intelligent Ranking Boost]** o **pin** il prodotto in una posizione specifica. In entrambi i casi, il prodotto con classificazione manuale si sposta in alto nell’elenco.

#### Funzionamento del punteggio di classificazione intelligente (ricerca)

Per **risultati di ricerca** (e la query di test nell&#39;editor delle regole), la classificazione intelligente determina l&#39;ordine finale del prodotto combinando due fattori chiave: **rilevanza testuale** e **segnali comportamentali**. Comprendere come questi fattori interagiscono consente di impostare aspettative realistiche per i risultati della ricerca.

**Componenti punteggio:**

- **Rilevanza testuale**: il fattore dominante nel punteggio. Questo misura se il nome, la descrizione e gli attributi di un prodotto corrispondono alla query di ricerca. Il punteggio di rilevanza del testo è illimitato (non ha un limite superiore specifico) e fattori come questi lo influenzano:

  - Frequenza di occorrenza delle parole corrispondenti.
  - Lunghezza (in lettere) dei nomi/delle descrizioni dei prodotti.

- **Segnali comportamentali**: aumento limitato applicato al punteggio di rilevanza del testo. Quando selezioni una strategia di classificazione intelligente come &quot;Più visualizzato&quot; o &quot;Più acquistato&quot;, i prodotti con segnali comportamentali più elevati ricevono un peso relativo maggiore. La forza di questo peso è controllata da **[!UICONTROL Intelligent Ranking Boost]** (vedi [Aumento classificazione intelligente](#intelligent-ranking-boost)). L’incremento rimane limitato, ma puoi aumentare lo spostamento dell’ordine.

**Perché il prodotto più visualizzato potrebbe non essere visualizzato per primo:**

La rilevanza testuale domina spesso la classificazione perché il suo punteggio è illimitato, mentre il modello di incremento limita l’influenza comportamentale. I prodotti con corrispondenze testuali molto forti possono comunque superare le SKU con un coinvolgimento maggiore a meno che non si sollevino **[!UICONTROL Intelligent Ranking Boost]** per quella regola. Anche con valori di incremento più elevati, un intervallo di rilevanza del testo estremo potrebbe non invertire completamente l’elenco; la qualità della corrispondenza del testo rimane un driver primario. Conferma sempre in **[!UICONTROL Test your rule]** le query che ti interessano.

**Esempio:**

Un commerciante utilizza la strategia di classificazione intelligente &quot;Most viewed&quot; (Più visualizzati) e cerca **candle**. Si aspettano che lo SKU del prodotto YAN-K-E-512 appaia all’inizio dei risultati perché ha il conteggio di visualizzazioni più alto. Tuttavia, altri prodotti sono classificati più in alto:

- **Candela Texas** (prima posizione): ha un nome di prodotto più breve e più chiaro che crea un punteggio di rilevanza del testo elevato. Anche se ha meno visualizzazioni di **YAN-K-E-512**, la sua corrispondenza di testo superiore supera l&#39;aumento del comportamento.

- **YAN-K-E-512** (posizione più bassa): nonostante il percentile di visualizzazione più alto nei dati comportamentali &quot;Più visualizzati&quot;, il nome complesso basato su SKU genera un punteggio di rilevanza del testo più basso. Nel **[!UICONTROL Intelligent Ranking Boost]** (`50`) predefinito, l&#39;influenza sul comportamento potrebbe non essere sufficiente per superare tale spazio vuoto di testo. Aumentando l&#39;incremento è possibile spostare **YAN-K-E-512** in alto tra i prodotti che già corrispondono alla query. Anche **YAN-K-E-512** deve corrispondere alla query: almeno un attributo ricercabile per tale SKU deve includere **candle**, altrimenti non viene visualizzato nei risultati e l&#39;incremento non può essere applicato.

**Esempio (query ampia):**

Per una query come **wood**, diversi prodotti possono condividere una rilevanza testuale simile, mentre i conteggi delle visualizzazioni sono diversi. Con la selezione di **Most viewed** (Più visualizzati), l&#39;aumento di **[!UICONTROL Intelligent Ranking Boost]** rende più probabile che lo SKU rilevante storicamente più visualizzato superi le corrispondenze più leggere. Riducendo la spinta, i risultati si avvicinano all&#39;ordine puramente testuale.

Per migliorare la reperibilità dei prodotti mediante le regole, vedere [regole di ricerca](best-practice.md#tips-to-optimize-search-rules).

#### Avvertenze

- Gli apostrofi e le citazioni nelle interrogazioni possono portare ad alcuni problemi minori di classificazione e rilevanza in alcune lingue.
- Se i risultati della classificazione intelligente non sono correlati alle vendite effettive o alle prestazioni di visualizzazione, confermare che tutte le varianti di prodotto pertinenti sono assegnate alla categoria in fase di revisione. Le assegnazioni di categorie di varianti mancanti sono una causa comune e facilmente ignorata di un comportamento di classificazione imprevisto. Consulta [Segnali comportamentali per prodotti e varianti configurabili](#behavioral-signals-variants).
- Per garantire che la classificazione intelligente funzioni correttamente per **ricerca**, assicurati che il **Peso di ricerca** per tutti gli attributi utilizzati per la ricerca o il filtraggio (facet) sia pari o inferiore a `5`. Questa guida si applica all’indicizzazione delle ricerche e non ai flussi di merchandising di sola categoria.

Per informazioni sull&#39;impostazione dei pesi di ricerca:

- Per tutte le distribuzioni di Adobe Commerce, vedi [Risultati ricerca](https://experienceleague.adobe.com/it/docs/commerce-admin/catalog/catalog/search/search-results) nella _Guida alla gestione del catalogo_.
- Per le distribuzioni autonome di Adobe Commerce Optimizer, vedere l&#39;[API REST dei metadati](https://developer.adobe.com/commerce/services/reference/rest/#operation/createProductMetadata) nella _Guida per gli sviluppatori di Merchandising Services_.

### Classificazione manuale {#manual-ranking}

**Classificazione manuale** eventi regola l&#39;ordine dei prodotti per **risultati di ricerca** (quando le condizioni della regola sono soddisfatte), per **elenchi di prodotti predefiniti** e per **elenchi di pagine categorie**. Una singola regola può avere fino a 25 eventi.

- **[!UICONTROL Boost]** - Sposta uno SKU più in alto nell&#39;elenco.
- **[!UICONTROL Bury]** - Sposta uno SKU in basso nell&#39;elenco.
- **[!UICONTROL Pin a product]** - Corregge uno SKU nella posizione selezionata nell&#39;elenco.
- **[!UICONTROL Hide a product]** - Esclude uno SKU dai risultati (orientato alla ricerca; comportamento di conferma per le regole di categoria nell&#39;editor).

Il modo più semplice per fissare un prodotto è tramite trascinamento.

1. Fai clic su un prodotto e trascinalo nel riquadro Test. Trascinalo e rilascialo nella posizione desiderata. I campi Prodotto e Posizione vengono compilati automaticamente nel riquadro Eventi.

   Fai clic sull’icona a forma di pin per fissare un prodotto alla posizione corrente. Utilizza il menu di scelta rapida con puntini di sospensione per &quot;Fissa in alto&quot; o &quot;Fissa in basso&quot;.

>[!NOTE]
>
>**Regole di ricerca** - È possibile fissare solo i prodotti visualizzati nei risultati della ricerca per le condizioni della regola e della query configurate. I prodotti devono essere indicizzati, visibili, in magazzino e soddisfare tutti i filtri delle regole per essere idonei al fissaggio. Se un prodotto non viene visualizzato nell’anteprima o nei risultati per la regola, l’operazione di fissaggio non ha alcun effetto.
>
>**Ordinamento predefinito** - Le posizioni manuali vengono applicate quando l&#39;acquirente utilizza l&#39;ordinamento predefinito: **Ordinamento per: Più rilevante** per la ricerca oppure **rilevanza** / **posizione** per gli elenchi delle categorie. Se l’acquirente cambia l’ordinamento, ad esempio per nome, il comportamento fissato, potenziato, nascosto o nascosto potrebbe non corrispondere più all’anteprima.

Gli eventi OR possono essere impostati manualmente:

1. In *Eventi*, scegli l&#39;**Evento** da eseguire quando vengono soddisfatte le condizioni associate.

   Scegliere ad esempio **[!UICONTROL Hide a product]**. Quindi, inserisci la frase che corrisponde alla parte o all’intero nome o SKU del prodotto che desideri nascondere.

1. Per più eventi, scegli qualsiasi altro evento che desideri attivare quando vengono soddisfatte le condizioni.

Quando **[!UICONTROL Hide a product]** è configurato nella **regola di ricerca predefinita**, anche i prodotti esclusi vengono rimossi da **suggerimenti di ricerca e completamento automatico**. Per bloccare un&#39;intera query anziché i prodotti selezionati, utilizzare una [regola di soppressione della ricerca](#search-suppression-rules).

### Classificazione attributi {#attribute-ranking}

>[!AVAILABILITY]
>
>Questa funzionalità è in [beta](https://experienceleague.adobe.com/it/docs/commerce-operations/release/beta#attribute-ranking-public-beta).

**La classificazione degli attributi** applica automaticamente un&#39;azione **[!UICONTROL Boost]**, **[!UICONTROL Bury]** o **[!UICONTROL Hide]** a ogni prodotto che corrisponde a una o più condizioni degli attributi, senza che sia necessario selezionare singoli SKU. La classificazione degli attributi viene visualizzata nell&#39;editor delle regole insieme a [Classificazione intelligente](#intelligent-ranking) e [Classificazione manuale](#manual-ranking) ed è disponibile per le **Regola per tutti i prodotti**, **Regole di ricerca** e **Regole per categorie**. Puoi utilizzarlo per ridimensionare il merchandising in cataloghi di grandi dimensioni, ad esempio per promuovere ogni prodotto di un determinato marchio o per seppellire ogni prodotto in un colore discontinuo.

![Classifica attributi](/help/assets/ccdm-shared/rules/attribute-rank-rule.png){zoomable="yes"}

1. Nell&#39;editor delle regole espandere **[!UICONTROL Attribute ranking]**.
1. Fare clic su **[!UICONTROL Add attribute]** per aggiungere una condizione di attributo.
1. Dal menu a discesa nella parte superiore della condizione, selezionare l&#39;azione da applicare ai prodotti corrispondenti: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** o **[!UICONTROL Hide]**.
1. In **[!UICONTROL Attribute]**, selezionare l&#39;attributo del prodotto da trovare, ad esempio **Marchio**, **Categoria**, **Paese**, **Produttore** o **Modello**. Sono disponibili solo attributi filtrabili basati su testo.
1. In **[!UICONTROL Value]**, digita un valore e premi **Invio** per aggiungerlo. Per aggiungere altri valori, ripetere la procedura. Ogni valore viene visualizzato come tag rimovibile in **[!UICONTROL Selected values]**. Un prodotto corrisponde alla condizione se presenta uno qualsiasi dei valori elencati.

   >[!NOTE]
   >
   >Il campo **[!UICONTROL Value]** accetta testo libero e fa distinzione tra maiuscole e minuscole. Dopo aver aggiunto un valore, controlla il riquadro dei test per verificare che corrisponda ai prodotti previsti.

1. Per impostare la forza con cui l&#39;azione sposta i prodotti corrispondenti, trascinare il cursore **[!UICONTROL Boost strength]** per **[!UICONTROL Boost]** e **[!UICONTROL Bury]**.
1. Per aggiungere un&#39;altra condizione, fare clic su **[!UICONTROL Add attribute]** e ripetere i passaggi precedenti.

Il fissaggio non è disponibile nella classificazione degli attributi, perché assegna un prodotto a una posizione esatta, mentre una condizione di attributo può corrispondere a più prodotti contemporaneamente. Per fissare un prodotto specifico, utilizzare [Classificazione manuale](#manual-ranking) direttamente sullo SKU.

Le condizioni di classificazione degli attributi sono anche denominate **Eventi di merchandising basati su attributi**. Anche i prodotti esclusi da un&#39;azione **[!UICONTROL Hide]** nella **regola di ricerca predefinita** sono esclusi dai **suggerimenti di ricerca e completamento automatico**, proprio come le esclusioni manuali in tale regola. Queste esclusioni a livello di prodotto sono diverse da [soppressione della ricerca](#search-suppression-rules), che blocca tutti i risultati per una query corrispondente.

#### Interazione della classificazione degli attributi con la classificazione intelligente

Quando una regola combina una strategia di classificazione intelligente con una o più condizioni di attributo, l’azione attributo ha priorità per qualsiasi prodotto corrispondente. La classificazione intelligente continua a ordinare i prodotti rimanenti senza corrispondenza.

#### Quando le condizioni dell&#39;attributo sono in conflitto tra loro

Un singolo prodotto può corrispondere a più di una condizione di attributo, sia all’interno della stessa regola che tra regole diverse. Quando le condizioni di corrispondenza specificano azioni in conflitto per lo stesso prodotto, **[!UICONTROL Hide]** ha priorità rispetto a **[!UICONTROL Boost]** e **[!UICONTROL Bury]**.

Ad esempio, una condizione incrementa tutti i prodotti con `season = Christmas` e un&#39;altra nasconde tutti i prodotti con `brand = Nike`. Un prodotto con `season = Christmas` e `brand = Nike` è nascosto, perché **[!UICONTROL Hide]** ha la priorità rispetto a **[!UICONTROL Boost]**.

#### Limiti

Una singola regola può avere fino a 25 condizioni di attributo, lo stesso limite degli eventi di classificazione manuali.

### Finalizzazione della regola {#finalizing-the-rule}

Per le regole di soppressione della ricerca, segui [Pianifica e pubblica una regola di soppressione della ricerca](#schedule-publish-search-suppression). Queste regole non mostrano un’anteprima.

Per la regola di categoria predefinita, segui [Crea e gestisci una regola di categoria predefinita](#default-category-rule), inclusa la verifica sulle pagine delle categorie con e senza una regola specifica.

1. Esaminare i risultati della regola nel riquadro del test.
1. Se la regola dispone di più query, esegui il test di ciascuna che potrebbe essere interessata dalla regola.
1. Al termine, fare clic su **Salva e pubblica**.

   La regola viene aggiunta all&#39;elenco nell&#39;area di lavoro *Rules*.

1. Anche se le regole attive entrano in vigore immediatamente, potrebbe essere necessario attendere fino a 15 minuti prima che i risultati della query memorizzata nella cache vengano aggiornati nella vetrina.

>[!NOTE]
>
>Le regole di classificazione e i prodotti classificati manualmente vengono applicati ai risultati di **ricerca** quando viene selezionato l&#39;ordinamento predefinito &quot;Ordina per: Più rilevante&quot;. Se un acquirente modifica l’ordinamento in modo da ottenere un ordinamento simile a ordina per nome, le regole di classificazione e le classificazioni manuali non sono più attive. Questo comportamento di classificazione non consente a una query bloccata di ignorare l’eliminazione della ricerca. Per le **inserzioni categoria**, il comportamento predefinito è descritto in [Classificazione manuale](#manual-ranking).

## Modificare, visualizzare ed eliminare le regole {#edit-view-and-delete-rules}

Per aggiornare le proprietà delle regole esistenti, segui queste istruzioni. Non è possibile modificare la vista catalogo (ambito) di una regola dopo averla creata; l&#39;ambito viene impostato al momento della creazione della regola. Vedi [Visualizzazione catalogo Select](https://experienceleague.adobe.com/it/docs/commerce/optimizer/merchandising/rules/workspace#select-catalog-view).

### Modifica regola

1. Nell&#39;area di lavoro *Regole di merchandising*, individua la regola nella griglia da modificare e fai clic su **Altro** (...) opzioni.
1. Fai clic su **Modifica** per accedere all&#39;editor di regole.
1. Aggiorna condizioni, operatori ed eventi in base al tipo di regola. Le regole di soppressione della ricerca utilizzano condizioni di query anziché eventi di classificazione.
1. Se necessario, aggiorna i campi nome, data di inizio e di fine e descrizione. Tutti i nomi delle regole devono essere univoci.
1. Se è disponibile un’anteprima, verifica la regola. Per le regole di soppressione della ricerca, controlla invece le condizioni della query e verifica le ricerche nella vetrina dopo che la regola aggiornata diventa attiva.
1. Pubblica le modifiche.
La regola viene aggiunta all&#39;elenco nell&#39;area di lavoro *Rules*. Anche se le regole attive entrano in vigore immediatamente, potrebbero essere necessari fino a 15 minuti perché i risultati delle query memorizzate nella cache vengano aggiornati nella vetrina.

### Visualizza dettagli

Questa opzione consente di visualizzare rapidamente tutti i parametri della regola, mantenendo la tabella *Rules*.

1. Nell&#39;area di lavoro *Regole di merchandising*, individua la regola nella griglia da modificare e fai clic su **Altro** (...) opzioni.
1. Fai clic su **Visualizza dettagli** per visualizzare i parametri della regola.
1. Scegliere **Modifica** o **Elimina** oppure fare clic sulla X per chiudere il pannello.

### Elimina regola

1. Nell&#39;area di lavoro *Regole*, individuare la regola nella griglia che si desidera modificare e fare clic su **Altro** (...) opzioni.
1. Fare clic su **Elimina**.

## Descrizioni dei campi {#field-descriptions}

### Condizioni (if)

| Condizione | Descrizione |
| --- | --- |
| La query di ricerca contiene | Carattere o stringa di testo inclusa nella query dell&#39;acquirente. Per soddisfare questa condizione, la query dell’acquirente deve corrispondere a un solo carattere. |
| Query di ricerca: | Carattere o stringa di testo che corrisponde esattamente alla query dell&#39;acquirente. Non è possibile comporre query complesse con più condizioni quando si utilizza questa condizione. |
| La query di ricerca inizia con | La query del cliente inizia con questo carattere o stringa di testo. |
| La ricerca termina con | La query del cliente termina con questo carattere o stringa di testo. |

### Operatori logici

| Operatore | Descrizione |
| --- | --- |
| OPPURE | Impostazione predefinita. L&#39;operatore logico `OR` confronta due condizioni e soddisfa i requisiti per attivare un evento se almeno una condizione è vera. |
| E | L&#39;operatore logico `AND` confronta due condizioni e soddisfa i requisiti per attivare un evento se entrambe le condizioni sono vere. |

### Operatori di corrispondenza

| Operatore | Descrizione |
| --- | --- |
| Qualsiasi | Modifica tutti gli operatori logici nella regola in `OR` e restituisce il set di prodotti corrispondenti. |
| Tutti | Modifica tutti gli operatori logici nella regola in `AND` e restituisce il set di prodotti corrispondenti. |

### Eventi di classificazione manuale

| Evento | Descrizione |
| --- | --- |
| [!UICONTROL Boost] | Sposta uno SKU o un intervallo di SKU più in alto nell’elenco (ricerca o categoria). Ognuno di essi è contrassegnato da un badge di anteprima &quot;potenziato&quot; nei risultati del test. |
| [!UICONTROL Bury] | Sposta uno SKU o un intervallo di SKU più in basso nell&#39;elenco. Ognuno di essi è contrassegnato da un badge di anteprima &quot;interrato&quot; nei risultati del test. |
| [!UICONTROL Pin a product] | Associa un singolo SKU a una posizione specifica nell&#39;elenco. Nei risultati del test, il prodotto è contrassegnato con un badge di anteprima &quot;fissato&quot;. |
| [!UICONTROL Hide a product] | Esclude uno SKU, o un intervallo di SKU, dai risultati (orientato alla ricerca; conferma per regole di categoria nell’editor). |

### Condizioni di classificazione degli attributi

| Campo | Descrizione |
| --- | --- |
| Azione | Azione applicata a ogni prodotto che soddisfa la condizione: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** o **[!UICONTROL Hide]**. |
| [!UICONTROL Attribute] | Attributo del prodotto filtrabile basato su testo per le destinazioni della condizione, ad esempio **Marchio**, **Categoria**, **Paese**, **Produttore** o **Modello**. |
| [!UICONTROL Value] | Uno o più valori di attributo che un prodotto deve corrispondere alla condizione. Digita un valore e premi Invio per aggiungerlo come tag; un prodotto corrisponde se presenta uno qualsiasi dei valori elencati. |
| [!UICONTROL Boost strength] | Per **[!UICONTROL Boost]** e **[!UICONTROL Bury]**, un dispositivo di scorrimento che controlla con quale intensità l&#39;azione sposta i prodotti corrispondenti. Mostrato solo per **[!UICONTROL Boost]** e **[!UICONTROL Bury]**, non per **[!UICONTROL Hide]**. |

### Controlli di classificazione intelligenti

| Campo | Descrizione |
| --- | --- |
| [!UICONTROL Intelligent Ranking Boost] | Quando è selezionata una strategia intelligente diversa da **Nessuno**, questa impostazione controlla il modo in cui i segnali comportamentali influenzano la classificazione per quella regola. `50` predefinito; intervallo consentito `1`-`1000`. Applicata al momento della query; l’anteprima della regola corrisponde al comportamento live per la regola configurata. |

### Dettagli

| Campo | Descrizione |
| --- | --- |
| Nome | Nome della regola. I nomi delle regole devono essere univoci. |
| Tipo di regola | **Regola di ricerca predefinita**, **Regola di categoria predefinita** (categorie senza una regola specifica), **Regola di ricerca** (condizioni di ricerca specifiche), **Regola di soppressione della ricerca** (blocchi corrispondenti alle query) o **Regola di categoria** (pagine di categorie selezionate), selezionata in **Tipo e condizioni regola**. |
| Data di inizio | Data di inizio della regola, se pianificata. |
| Data di fine | Data di fine della regola, se pianificata. |
| Descrizione | Breve descrizione della regola. |
