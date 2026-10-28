# Procedura: creare una scena, impostare le pose e completarla

Questa procedura descrive il flusso di lavoro per creare o modificare una scena DAZ. La scena finita va in `Scene ABFD/`; gli asset riutilizzabili creati da noi vanno in `Assert ABFD/` e le bozze in `Bozze/`.

## 1. Pianificare la scena con l'utente

Prima di aprire DAZ Studio, fare una breve fase di botta e risposta per concordare il piano.

1. Chiedere o ricevere dall'utente i personaggi e l'environment da usare. Se invia un'immagine di esempio, usarla come riferimento per composizione, azione e inquadratura.
2. Verificare che personaggi ed environment esistano nelle librerie indicate da **DAZ Studio Formats** e controllare le relative pagine in `docs/` nel dettaglio.
3. Riassumere gli asset trovati, le eventuali alternative e gli elementi mancanti.
4. Preparare un piano breve della scena: personaggi, environment, azione, rapporto tra i personaggi, posizione approssimativa e props necessari. Confrontarlo con l'utente prima di costruire la scena.

Per ogni ricerca in DAZ, usare sempre l'elenco attivo di **DAZ Studio Formats** descritto in `AGENTS.md`. Prima di usare MCP, materializzare tutti i file necessari secondo la regola di `AGENTS.md`.

## 2. Cercare pose e props prima di costruire la scena

Quando il piano è chiaro, cercare pose base e props che possano aiutare.

1. Consultare prima le pagine pertinenti in `docs/`, leggendo anche i dettagli e le indicazioni di compatibilità.
2. Per ogni posa candidata, aprire e analizzare la miniatura o immagine di anteprima abbinata. Valutare compatibilità con personaggio e azione prevista; non scegliere basandosi solo sul nome del file.
3. Inviare all'utente l'immagine della posa selezionata insieme al nome e a una breve spiegazione della scelta. Salvare la copia usata per la condivisione in `%TEMP%/DAZ-Scene-Previews/<nome-scena>/`, dove verrà rimossa dalla pulizia automatica.
4. Ripetere la ricerca per i props utili alla scena. Preferire contenuti già presenti e documentati.
5. Dopo aver applicato la posa, verificarla nella viewport. Se è chiaramente sbagliata per l'azione o causa problemi persistenti di compatibilità o sistemazione, rivalutare la scelta: cercare prima un'altra posa installata e analizzarne l'anteprima; se non c'è una buona opzione locale, cercare online pose compatibili e proporre all'utente un'alternativa con link, compatibilità e motivazione.
6. Non installare o acquistare contenuti esterni: proporli all'utente e aspettare che li installi. Dopo l'installazione, controllare che appaiano in DAZ Studio Formats prima di usarli.

Per i flussi basati su un'immagine di riferimento o su un futuro pose solver, completare questa sequenza prima del posing automatico o dettagliato:

1. Scegliere una posa locale oppure individuare una candidata online e inviare all'utente la sua immagine di anteprima o il link.
2. Applicarla solo come posa grezza, sistemando orientamento e posizione generale del personaggio sulla superficie prevista.
3. Impostare una camera che approssimi l'inquadratura della foto di riferimento.
4. Solo dopo questi passaggi iniziare retargeting, calibrazione o rifinitura dettagliata della posa.

Tenere le prove di calibrazione del solver separate dalla scena di lavoro. Non salvare le modifiche di prova nella scena senza richiesta dell'utente.

## 3. Creare la scena e disporre il gruppo dei personaggi

1. Avviare DAZ Studio dal terminale seguendo le istruzioni in `AGENTS.md`.
2. Creare una nuova scena e salvarla subito in `Scene ABFD/` con un nome descrittivo, così da avere un file di lavoro fin dall'inizio.
3. Caricare l'environment, i personaggi scelti e solo i props utili alla scena, dalle directory DAZ Studio Formats.
4. Lasciare i personaggi senza vestiti per mantenere la scena leggera; non aggiungere abiti salvo diversa richiesta dell'utente.
5. Creare un gruppo DAZ che contenga i personaggi e i props associati ai singoli personaggi. Mantenere fuori dal gruppo l'environment e gli elementi che non devono spostarsi insieme a loro.
6. Spostare il gruppo nella posizione approssimativa prevista nell'environment, per esempio sul letto o nella zona pranzo. Usare il gruppo per il posizionamento iniziale, quindi verificare che i piedi, i corpi e i props siano in relazione plausibile con l'ambiente.
7. Salvare dopo il caricamento degli asset e dopo il posizionamento iniziale.

Per una posa supina, verificare l'orientamento del torace prima di sistemare props e camere: il petto deve rivolgersi verso l'alto e la schiena deve appoggiarsi al materasso. Una rotazione Z di 90° applicata da sola a una posa eretta può mettere il personaggio sul fianco. Controllare il bounding box del personaggio rispetto alla superficie del letto e acquisire uno screenshot; la testa deve appoggiarsi ai cuscini senza rimanere coperta.

## 4. Bozzare la posa e aggiungere le camere

1. Applicare la posa base scelta soltanto in modo grezzo. Sistemare rotazione generale e posizione del personaggio sulla superficie corretta; non rifinire ancora articolazioni, mani o espressioni.
2. Aggiungere i rig camera uno alla volta caricando il preset dalla libreria **Lights HDRI**: `D:/DAZ 3D/Lights HDRI/ATK Fantastic Lights 04.duf` (percorso relativo alla libreria: `ATK Fantastic Lights 04.duf`). Non usare le camere incluse nell'environment. Ogni rig è un gruppo che contiene una camera e le luci a tre punti.
3. Mostrare un solo gruppo camera alla volta. Nascondendo il gruppo si nascondono insieme anche le sue luci; attivare il gruppo della camera scelta e nascondere gli altri rig.
4. La prima camera deve approssimare l'inquadratura dell'immagine di riferimento, se fornita. Dopo averla impostata, aggiungere altre viste liberamente.
5. Ogni scena deve avere almeno tre camere, con prospettive diverse della stessa azione. Se c'è una foto di riferimento, assicurarsi che la prima camera ne approssimi l'inquadratura prima di aggiungere le altre. Controllare che ogni camera inquadri tutti gli elementi importanti e non nasconda volti o gesti.
6. Salvare dopo l'aggiunta di ciascun rig e dopo aver sistemato la relativa inquadratura.
7. Per controllare composizione, posa e inquadratura durante il lavoro, acquisire uno screenshot della viewport di DAZ Studio (per esempio catturando la finestra di Windows). Salvarlo fuori dal progetto, in `%TEMP%/DAZ-Scene-Previews/<nome-scena>/`, non in `Bozze/` né accanto ai file della scena. La pulizia pianificata di Windows elimina ogni giorno gli screenshot più vecchi di 14 giorni. Non lanciare render Iray come anteprima intermedia; verificare che ogni screenshot mostri effettivamente la scena.

Le regole generali sui rig e sulla visibilità sono anche in `AGENTS.md`, così valgono per ogni procedura DAZ.

## 5. Rifinire posa, espressioni e sguardi

Dopo aver stabilito le camere e verificato la prima inquadratura rispetto alla foto di riferimento:

1. Rifinire la posa dei corpi e delle mani in modo che l'azione sia chiara da tutte le inquadrature.
2. Sistemare le espressioni facciali e la direzione dello sguardo rispetto agli altri personaggi, ai props o alla camera prevista.
3. Controllare contatti, equilibrio, compenetrazioni tra corpi/props e interazione con l'environment.
4. Passare in rassegna tutte le camere una alla volta; correggere le pose che funzionano da una vista ma risultano poco leggibili dalle altre.
5. Salvare spesso: dopo le modifiche principali alla posa, alle espressioni, agli sguardi e alle camere.

## 6. Completare, consegnare e registrare il lavoro

1. Salvare la scena completata in `Scene ABFD/` e controllare che il file `.duf` sia aggiornato.
2. Acquisire uno screenshot della viewport per ciascuna camera, selezionando ogni prospettiva a turno, e salvarlo nella cartella temporanea indicata sopra. Inviare all'utente gli screenshot in chat, verificare visivamente che ognuno mostri la scena e includere un breve riepilogo delle camere.
3. A lavoro terminato, committare la scena nel repository che la contiene solo se la scena è destinata alla consegna. Se è una prova o l'utente ha chiesto di non committarla, lasciarla non committata. Non includere file temporanei o render per errore; gli asset riutilizzabili seguono la procedura `Procedure-Add-Asset.md`.
4. Avviare render finali o una coda solo se richiesti dall'utente, seguendo `Procedure-Render-Queue.md`.

