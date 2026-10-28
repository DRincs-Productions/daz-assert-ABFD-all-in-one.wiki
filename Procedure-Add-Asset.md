# Aggiungere un asset alla libreria del progetto

## Destinazioni

- `Bozze/`: asset ancora in lavorazione; è ignorata da Git.
- Le altre librerie DAZ Studio Formats: sorgenti e materiali di lavoro usati per creare gli asset.
- `Assert ABFD/`: asset creati da noi e pronti per essere riutilizzati nelle scene, ad esempio personaggi e luoghi.
- `Scene ABFD/`: scene DAZ, non la destinazione degli asset riutilizzabili.

Usa sempre i percorsi attivi restituiti da **DAZ Studio Formats**. Prima di intervenire, cerca nella documentazione `docs/_Sidebar.md` e controlla le pagine pertinenti per evitare duplicati o incoerenze.

## Flusso di inserimento

1. Sviluppa l'asset nella libreria di lavoro appropriata oppure in `Bozze/` se non è pronto.
2. Verifica che il contenuto funzioni in DAZ Studio e che dipendenze, geometrie, texture, materiali e nome siano corretti.
3. Quando è pronto per il riuso, salvalo nella sottocartella appropriata di `Assert ABFD/` usando il tipo di asset DAZ adatto. Il percorso finale deve essere dentro una directory registrata in DAZ Studio Formats.
4. Per un Prop Asset supportato dal server, `daz_save_prop_asset` richiede il nodo e un percorso `.duf` sotto la libreria e crea anche i file di supporto. Per un wearable, `daz_save_wearable_preset` include tutti gli oggetti attualmente fitted/parented alla figura: controlla la selezione e il contenuto prima di salvarlo.
5. Verifica l'asset salvato ricaricandolo in una scena di prova o usando il browser contenuti. Controlla che non dipenda da file rimasti soltanto in `Bozze/` o in percorsi non condivisi.
6. Aggiorna o crea la pagina Markdown dell'asset in `docs/` e aggiungila a `docs/_Sidebar.md` quando serve.

Non usare il flusso Prop Asset per personaggi o ambienti senza aver prima confermato che quel tipo di asset sia adatto: tipologia di salvataggio, sottocartelle e convenzioni di naming specifiche del progetto sono ancora da definire.

