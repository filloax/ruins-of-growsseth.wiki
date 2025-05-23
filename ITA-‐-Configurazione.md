Qui vanno tutte le info sulle configurazioni applicabili alla mod e cosa fanno nel dettaglio.

Per comodità mostriamo direttamente il file di configurazione generato dalla mod con i commenti tradotti (le traduzioni sono quelle che appaiono nella gui di Resourceful Config).
La categoria 'quest-spoiler' è stata spostata sotto perché contenente spoiler:

```jsonc
{
    "rconfig:version": 0,
    // Scegli tra 'it_it' e 'en_us'. Usata per i dialoghi degli npc, i diari del ricercatore e i libri delle strutture. Preimpostata a 'client', che selezionerà automaticamente la lingua a seconda di quella del client al primo avvio, o andrà di default a en_us nei server. Strutture già generate non saranno influenziate dall'impostazione. Altre lingue aggiungibili via datapack.
    "serverLanguage": "it_it",
    "misc": {
        // Se cambiata ingame farà effetto al ricaricamento del mondo.
        "modLootInVanillaStructures": false,
        /*
         * Velocità di lettura (in parole al minuto) dei messaggi in chat, usata per i dialoghi divisi in più messaggi degli npc. Incrementalo per far 'parlare' gli npc più velocemente, decrementalo per rallentarli. Impostala a 0 per ricevere tutti i messaggi assieme.
         * Type: Integer
         */
        "dialogueWordsPerMinute": 120,
        // Type: Float
        "zombieGuberSpawnChance": 0.2
    },
    "client": {
        // Mostra i nomi dei luoghi che stai visitando quando usi il preset del mondo di Growsseth.
        "enableLocationTitles": true,
        // Valid Values: CHAT_OVERLAY, TITLE
        "locationTitlesMode": "TITLE",
        // Mostra una piccola notifica quando il ricercatore sblocca nuovi scambi. Funziona solo con gli scambi web e a progresso.
        "newTradeNotifications": true,
        "disableNpcDialogues": false,
        "mapCornerIcons": true
    },
    "researcher": {
        // Condivide la memoria tra tutte le entità ricercatore (assumi narrativamente che sia lo 'stesso' ricercatore che si sposta). Si applica al primo spawn o con il comando '/greset'. Influenzerà dialoghi e scambi (ricercatori multipli avranno sempre una offerta casuale di scambi che non cambia). Nel preset del mondo di Growsseth sarà sempre impostata a true.
        "singleResearcher": true,
        /*
         * Ignorato se il ricercatore singolo è disattivato. Se abilitato, il ricercatore venderà inizialmente solo un tipo di mappa, e sbloccherà più strutture man mano che torni da lui dopo aver trovato le precedenti. 
         * In questa modalità la 'quest' del ricercatore progredirà automaticamente (vedi la sezione config della quest). Se disabilitata, ogni istanza del ricercatore avrà fino a N mappe casuali (vedi randomTradeMaxMaps) in vendita, senza progresso della quest. Sempre attiva con un ordine fissato nel preset del mondo di Growsseth.
         */
        "singleResearcherProgress": true,
        // Applica Resistenza V e Rigenerazione V al ricercatore, e gli impedisce di combattere il giocatore.
        "immortalResearcher": false,
        // Quando il giocatore vista una struttura della mod il ricercatore genererà un diario collegato ad essa nel leggio della tenda. Se è già presente un diario sul leggio verrà spostato nella cassa della tenda, e se quest'ultima è piena verrà invece lasciato a terra. Non funziona se l'impostazione ricercatore singolo è disattivata.
        "researcherWritesDiaries": true,
        /*
         * Moltiplicatore del prezzo degli scambi per quando si prende l'asino del ricercatore in prestito. Influenza solo gli smeraldi.
         * Type: Float
         */
        "researcherBorrowPenalty": 2.0,
        // Il ricercatore si teletrasporta alla sua posizione originale dopo 5 minuti passati lontano da essa (o dopo che passa 3 secondi soffocando dentro un muro), e non interagisce con i portali del Nether e dell'End per impedire cheese.
        "researcherTeleports": true,
        // Se il giocatore cerca di barare nell'affrontare il ricercatore, egli berrà una pozione del maestro delle tartarughe e attiverà una regen passiva per impedirgli di morire. Inoltre gli impedisce di soffocare quando ha poca vita.
        "researcherAntiCheat": true,
        // Impedisce ai creeper di esplodere quando sono nei pressi della tenda del Ricercatore (e un ricercatore è nei paraggi), per prevenire danni accidentali e possibili problemi con la quest del Ricercatore.
        "noCreeperExplosionsInResearcherTent": true,
        // Zombi, scheletri, raider e vex saranno ostili verso il ricercatore, e lui reagirà a loro e ad altri mob che lo attaccano. Se cambiata ingame farà effetto al ricaricamento del mondo.
        "researcherInteractsWithMobs": true,
        // Il ricercatore attaccherà i mob menzionati nell'opzione precedente (se attiva) anche quando non sono ostili verso di lui. Se cambiata ingame farà effetto al ricaricamento del mondo.
        "researcherStrikesFirst": false,
        // Se applicare o meno gli scambi controllati dal gamemaster quando la sincronizzazione web è attiva.
        "webTrades": true,
        /*
         * Se >0, il tempo (in frazione di giorni ingame) che serve al ricercatore per aggiornare gli utilizzi dei suoi scambi.
         * Type: Float
         */
        "tradesRestockTime": 1.0,
        // Il numero massimo di mappe che vende il ricercatore. Usato solo quando l'opzione ricercatore singolo (o il corrispondente progresso degli scambi) è disattivata.
        "randomTradeNumMaps": {
            // Type: Integer
            "min": 2,
            // Type: Integer
            "max": 2
        },
        // Il numero massimo di oggetti vari che vende il ricercatore. Usato per gli scambi casuali inclusi in tutte le modalità di scambio eccetto quella web (limitata dal progresso per le modalità di progresso).
        "randomTradeNumItems": {
            // Type: Integer
            "min": 2,
            // Type: Integer
            "max": 2
        },
        /*
         * Se >0, il tempo (in frazione di giorni ingame) che serve al ricercatore per cambiare i suoi scambi quando l'opzione ricercatore singolo (o il corrispondente progresso degli scambi) è disattivata.
         * Type: Float
         */
        "randomTradesRefreshTime": 0.0
    },
    "web": {
        // ATTENZIONE: controlla la Wiki su GitHub per sapere come usarlo. Attiva modalità game-master, permettendo al giocatore a cui ti connetti di controllare elementi della mod e non. Richiede ricaricare il mondo.
        "webDataSync": false,
        // Connettiti solo a utenti fidati!
        "dataSyncUrl": "http://localhost:5000",
        "dataSyncEndpoint": "server_data",
        "dataSyncApiKey": "",
        /*
         * Quanto tempo (in minuti) deve passare tra ogni richiesta al server. Deve essere almeno pari a 10 secondi.
         * Type: Float
         */
        "dataSyncReloadTime": 5.0,
        // ATTENZIONE: controlla la Wiki su GitHub per sapere come usarlo. Crea una connessione websocket con il game-master, permettendogli di controllare la mod in tempo reale. Richiede ricaricare il mondo.
       // Attualmente solo su Fabric!
        "liveUpdateService": false,
        // Connettiti solo a utenti fidati!
        "liveUpdateUrl": "http://localhost:5000",
        // Type: Integer
        "liveUpdatePort": -1,
        // Permette al gamemaster di eseguire qualsiasi comando del gioco a distanza.
        "remoteCommandExecution": false
    },
    "structures": {
        "researcherTentEnabled": true,
        "caveCampEnabled": true,
        "beekeeperHouseEnabled": true,
        "conduitChurchEnabled": true,
        "enchantTowerEnabled": true,
        "abandonedForgeEnabled": true,
        "noteblockLabEnabled": true,
        // Se cambiata ingame farà effetto al ricaricamento del mondo.
        "golemHouseEnabled": true,
        "conduitRuinsEnabled": true,
        "noteblockShipEnabled": true,
        // Attenzione: con questa versione la quest finale potrebbe non funzionare correttamente. Inoltre è consigliabile non abilitarla insieme alla variante normale.
        "researcherTentSimpleEnabled": false
    },
    "worldpreset": {
        // Si applica solo a preset di mondo Growsseth
        // Ragione: mantenere somiglianza con mondo originale 1.20
        "disableTrialChambers": true,
        "researcherTent": {
            "structureId": "growsseth:cydonia/researcher_tent",
            "enabled": true,
            // Type: Integer
            "x": 1374,
            // Type: Integer
            "y": 74,
            // Type: Integer
            "z": 162,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "CLOCKWISE_180"
        },
        "caveCamp": {
            "structureId": "growsseth:cydonia/cave_camp",
            "enabled": true,
            // Type: Integer
            "x": 934,
            // Type: Integer
            "y": 38,
            // Type: Integer
            "z": 340,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "NONE"
        },
        "caveCampMarker": {
            "structureId": "growsseth:cydonia/marker",
            "enabled": true,
            // Type: Integer
            "x": 940,
            // Type: Integer
            "y": 68,
            // Type: Integer
            "z": 347,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "NONE"
        },
        "enchantTower": {
            "structureId": "growsseth:cydonia/enchant_tower",
            "enabled": true,
            // Type: Integer
            "x": -1276,
            // Type: Integer
            "y": 123,
            // Type: Integer
            "z": 743,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "NONE"
        },
        "golemHouse": {
            "structureId": "growsseth:cydonia/golem_house",
            "enabled": true,
            // Type: Integer
            "x": 171,
            // Type: Integer
            "y": 144,
            // Type: Integer
            "z": 861,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "COUNTERCLOCKWISE_90"
        },
        "beekeeperHouse": {
            "structureId": "growsseth:cydonia/beekeeper_house",
            "enabled": true,
            // Type: Integer
            "x": 3086,
            // Type: Integer
            "y": 72,
            // Type: Integer
            "z": 989,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "COUNTERCLOCKWISE_90"
        },
        "noteblockLab": {
            "structureId": "growsseth:cydonia/noteblock_lab",
            "enabled": true,
            // Type: Integer
            "x": 2260,
            // Type: Integer
            "y": 69,
            // Type: Integer
            "z": -1674,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "NONE"
        },
        "conduitChurch": {
            "structureId": "growsseth:cydonia/conduit_church",
            "enabled": true,
            // Type: Integer
            "x": -1553,
            // Type: Integer
            "y": 39,
            // Type: Integer
            "z": 2527,
            // Valid Values: NONE, CLOCKWISE_90, CLOCKWISE_180, COUNTERCLOCKWISE_90
            "rotation": "CLOCKWISE_180"
        }
    },
    "debug": {
        "debugNpcDialogues": false,
        // Rende le strutture molto più frequenti, per sviluppatori.
        "structuresDebugMode": false,
        "researcherSpeedup": false
    }
}
```


<details>
<summary>Opzioni spoiler</summary>
Nota: l'opzione di sopra "researcherSpeedup" permette di curare istantaneamente il ricercatore una volta zombificato.

```jsonc
    "quest-spoiler": {
        /*
         * Moltiplicatore del prezzo degli scambi del ricercatore una volta curato. Influenza solo gli smeraldi.
         * Type: Float
         */
        "researcherCuredDiscount": 0.5
    },
```
</details>
