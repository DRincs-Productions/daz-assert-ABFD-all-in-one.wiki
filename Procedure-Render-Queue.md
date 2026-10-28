# Avviare un render o una coda di render

## Prima del render

1. Apri e salva la scena corretta in `Scene ABFD/`.
2. Controlla camera, inquadratura, illuminazione, materiali e figure nella scena.
3. Scegli una cartella di output dedicata alla scena e creala prima del render se non esiste. Organizza gli output per scena; non salvarli nella libreria degli asset `Assert ABFD/`.
4. Verifica le impostazioni correnti con `daz_get_render_settings` se usi MCP. Controlla engine, dimensioni, camera e percorso di output prima di lanciare un render completo.

## Render singolo con MCP

1. Avvia `daz_render_async` con il percorso assoluto del file di output. Se specifichi larghezza e altezza, forniscile entrambe; camera, engine e campioni Iray sono opzionali.
2. Conserva il `request_id` restituito e controlla l'avanzamento con `daz_get_request_status`; recupera il risultato con `daz_get_request_result`.
3. Non modificare la scena mentre il render è in esecuzione: la scena rimane bloccata fino allo stato `completed`, `failed` o `cancelled`.
4. Controlla che il file sia stato prodotto nel percorso atteso e apri/verifica l'immagine.

## Coda di viste/camere con MCP

Per renderizzare più viste della stessa scena, usa `daz_batch_render_cameras_async` con l'elenco delle etichette camera e una cartella di output. La richiesta valida tutte le camere prima di accodare il batch. Segui ogni `request_id` restituito fino al completamento e verifica tutti i file.

Questa coda riguarda più camere della scena corrente; non equivale a una coda multi-scena. Non avviare render di scene diverse in parallelo modificando la scena mentre un render è attivo.

## Note

- `daz_render_async` usa il render engine e i parametri forniti o correnti in DAZ Studio; non presume una qualità di produzione standard.
- Per render con camera specifica usa il parametro `camera` di `daz_render_async`.
- In DAZ Studio 4.24 il percorso `daz_render_with_camera_async` è noto per fallire per una chiamata API non disponibile; usa `daz_render_async` con `camera`.
- Scegliere risoluzione, engine, campioni, formato, naming degli output e criteri di approvazione finale resta una decisione del progetto.

