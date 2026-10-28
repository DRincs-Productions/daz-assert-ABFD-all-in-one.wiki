# Genesis 9 Rig Calibration — Test 1

## Esito

È stato acquisito in sola lettura lo scheletro principale del personaggio **MC** nella scena:

`Scene ABFD/prova_MC_stanza_telefono.duf`

DAZ Studio 4.24 era già aperto. La scena contiene MC come figura `Genesis9`. La cattura include **138 ossa**, dal nodo radice `hip`. Le figure conformate (ciglia, occhi, tear, bocca e sopracciglia) sono state escluse per non duplicare la gerarchia dello scheletro.

File prodotti:

- `genesis9_rig.json`: dati per osso, gerarchia, campi disponibili e limiti.
- `validate_genesis9_rig.py`: esempio di caricamento e controllo strutturale del JSON. Il validatore è preparato, ma non è stato eseguito.

## Dati effettivamente letti

Per ognuna delle 138 ossa sono stati registrati:

- nome interno DAZ, etichetta, `elementID` e osso genitore;
- posizione locale tramite `getLocalPos()`;
- posizione world del pivot tramite `getWSPos()`;
- valori correnti, minimo, massimo, default e stato `isClamped()` dei canali X/Y/Z Rotate;
- ordine restituito da `getRotationOrder()`;
- canali X/Y/Z Scale, quando presenti;
- valori grezzi restituiti da `getOrigin(false/true)`, `getEndPoint(false/true)` e `getOrientation(false/true)`.

La cattura è una fotografia della posa **corrente**, non una posa neutra. Nel JSON le posizioni sono conservate come valori numerici DAZ; l’unità è indicata con prudenza perché non è stata calibrata confrontandola con una misura nota. Le rotazioni sono i valori dei canali DAZ espressi in gradi.

### Gruppi anatomici individuati

Tutti i gruppi richiesti sono stati trovati nel ramo principale:

- bacino: `pelvis`;
- spalle: `l_shoulder`, `r_shoulder`;
- braccia: `l_upperarm`, `r_upperarm`;
- avambracci: `l_forearm`, `r_forearm`;
- mani: `l_hand`, `r_hand`;
- cosce: `l_thigh`, `r_thigh`;
- tibie: `l_shin`, `r_shin`;
- piedi: `l_foot`, `r_foot`;
- collo: `neck1`, `neck2`;
- testa: `head`.

## Strumenti MCP individuati

L’inventario live del server DAZ MCP espone **153 tool**. L’elenco completo letto da Codex è conservato in `mcp_tool_inventory.available_tools` dentro `genesis9_rig.json`. Tra i tool utili alla lettura/diagnostica ci sono `daz_scene_info`, `daz_get_figure_info`, `daz_get_node_hierarchy`, `daz_get_node`, `daz_get_world_position`, `daz_inspect_properties`, `daz_get_property_metadata`, `daz_script_help` e `daz_execute`. Sono stati elencati come strumenti disponibili, ma non tutti sono stati chiamati o verificati sul campo.

## Dati mancanti o non ancora affidabili

- **Trasformazione di riposo/reference**: non letta. La scena è già posata e non è stata resettata.
- **Trasformazione globale completa (matrice/quaternione world)**: non acquisita in modo affidabile. I metodi di matrice/assi esplorati non fornivano valori coerenti con il pivot world.
- **Orientamento articolare e centro articolare**: i metodi restituiscono vettori/quaternioni, ma il significato dei booleani e dei frame locali/world non è stato verificato. I campi sono inclusi come raw e marcati `frame_semantics_confirmed: false`.
- **Interpretazione dell’ordine Euler**: DAZ restituisce una stringa, ad esempio `XYZ`, ma il suo uso per ricostruzioni matematiche va calibrato separatamente.
- **Canali non esposti o non applicabili**: alcuni valori di scala o rotazione possono essere null se il nodo non li fornisce.

Non usare i campi raw per ricostruire il world transform finché i frame non sono verificati con prove controllate.

## Proposta di test di rotazione (non eseguito)

Proposta: sul solo osso **`r_upperarm`** (`elementID: 1061`), il valore XRotate letto è **9,69231°**, con limiti **−95°…80°**. Il test proposto lo porterebbe temporaneamente a **19,69231°**, acquisirebbe nuovamente posizione/orientamento, poi ripristinerebbe esattamente il valore iniziale e verificherebbe il ritorno. Il test deve agire solo in memoria e non salvare il file DUF. Va eseguito solo dopo la sequenza di posa grezza e inquadratura descritta in `Procedure-Scene-Posing-Completion.md`.

Il test **non è stato eseguito**: richiede la tua autorizzazione alla modifica temporanea della posa. Non è stata modificata alcuna proprietà durante questa calibrazione.

## Come caricare e validare i dati

Da PowerShell nella cartella del progetto:

```powershell
python .\validate_genesis9_rig.py .\genesis9_rig.json
```

Il codice Python si limita a caricare il JSON e controllare struttura, unicità degli ID, gerarchia, gruppi anatomici e marcatura read-only. Non scrive nella scena DAZ e non modifica il JSON.

